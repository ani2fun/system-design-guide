---
title: "Design a Payment System"
summary: "The money canonical: idempotency keys end-to-end, an append-only double-entry ledger where balances are derived views, and reconciliation against a payment network that delivers the truth late."
essential: true
---

# 💳 Design a Payment System

> **Prerequisites:** [Design Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster), [Encoding & Schema Evolution](/synapse/system-design-from-first-principles/data-foundations/encoding-and-evolution) | **You'll be able to:** carry an idempotency key from the merchant's retry all the way to a database uniqueness constraint and explain why nothing short of that end-to-end path prevents a double charge; model money as an append-only double-entry ledger driven by an event-sourced payment state machine, with balances as derived views; design for a payment network that answers late — pending as a first-class state, webhooks as truth arriving asynchronously, and reconciliation as a scheduled job rather than a panic.

---

## 🤷 Why Bother?

Every case study so far had an escape hatch. The [ad-click aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator) could miscount a few clicks and correct the invoice. [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster) could apologize with a refund and an upgrade.

A payment system has no escape hatch. The data *is* money, and every record is a legal fact. *"We lost a little under load"* isn't an incident. It's how a regulator starts a conversation. Here, **at-least-once delivery plus idempotence** stops being a pattern you name in an interview and becomes the entire product.

**The brief:** design a payment system in the style of Stripe, a platform that lets businesses (*merchants*) accept card payments without building payment infrastructure themselves. A customer enters card details on the merchant's checkout page. Our system carries the charge to the card networks and banks, and reports the outcome to the merchant.

**Functional requirements:**

1. Merchants can start a payment: charge a customer a specific amount.
2. Customers can pay with credit or debit cards.
3. Merchants can see a payment's status (pending, succeeded, failed).

Out of scope: saved cards, refunds, reports, other payment methods, subscriptions, and paying out to merchants. We'll still *model* refunds and disputes in the ledger. If you have to redesign your ledger the day the lawyers ask about chargebacks, it was never a ledger.

**Non-functional requirements, with numbers:**

1. **Never charge twice, and never lose a charge**, even though the card networks are asynchronous.
2. **Durable and auditable forever**: never lose transaction data, and be able to reconstruct the full history of every payment attempt years later.
3. **Highly secure**: handle raw card data under the rules of PCI DSS (the card industry's security standard), and authenticate merchants strongly.
4. **Scale**: ~10,000 transactions per second at peak, with bursts at the holidays.

Notice what's *missing* ([non-functional requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements)): a fast final outcome. Authorizing a card should take seconds, but the money itself moves days later, and everyone accepts that.

DDIA has names for this difference, and we'll lean on them throughout. **Timeliness** asks whether the state is up to date. **Integrity** asks whether it's *true*, with no money lost and none conjured <abbr title="[DDIA2 pp. 571–572]">[i]</abbr>.

Its example is your credit card. It's normal if a purchase takes a day to appear on your statement. A *wrong balance* would be a catastrophe <abbr title="[p. 572]">[i]</abbr>. That gives us the system's contract in one line: **a payment may be slow; it may never be wrong.**

---

## 💡 Intuition first

This is the design every beginner writes first, because it matches how we think about money. You have one table, one row per account, and one column for the balance:

```sql
UPDATE accounts SET balance = balance - 50 WHERE id = 'customer_42';
UPDATE accounts SET balance = balance + 50 WHERE id = 'merchant_7';
```

Wrap it in a database transaction, and it even looks safe: atomic, isolated, durable. It loses money in two different ways within the first week.

**Way #1: it charges twice.** The merchant's server asks us to charge $50. The charge succeeds, but the *response* gets lost. What does the merchant's code see? Nothing that differs from a failure. So it does the only reasonable thing, and retries.

DDIA explains why the transaction didn't save us. You can safely retry a transaction that aborted. But if the commit succeeded and only the acknowledgment was lost, the retry does the writes *twice*, unless your application removes duplicates <abbr title="[DDIA2 p. 288]">[i]</abbr>.

TCP won't help, because it removes duplicates only within a single connection, and the retry is a new one <abbr title="[p. 563]">[i]</abbr>.

DDIA's own example has exactly this shape. Retry a non-idempotent transfer, and you move $22 instead of $11. The book calls such code a standard example of atomicity, and adds that *"it is not correct, and real banks do not work like this"* <abbr title="[p. 563]">[i]</abbr>.

Processing a message twice isn't a hiccup. It's *data corruption*, and DDIA's example is charging a customer twice <abbr title="[pp. 562–563]">[i]</abbr>.

**Way #2: it loses a charge that happened.** Reverse the failure. We ask the card network to authorize the $50. The bank approves and debits the customer. The response gets lost, and our 30-second timeout fires. Our naive code marks the payment **failed**, because a timeout feels like a failure. The merchant tells the customer to try again (hello, way #1), or cancels the order. Either way, the customer paid for goods that never ship.

The bank knows that money moved, and we don't. The `UPDATE` model has no place even to *record* that doubt. The balance column holds one number and no history, so nobody ever wrote down what actually happened.

**And that's the deepest flaw: `UPDATE` destroys history.** It's like keeping your accounts on a whiteboard, erasing the old number each time. When a customer disputes a charge six months later, your only evidence is old server logs. Every fix in this lesson is, in one way or another, a refusal to ever run `UPDATE` on money again.

---

## ⚙️ How it works

### 🧱 Core entities: the split IS the design

This breakdown isn't bookkeeping. It's the architecture, and you win or lose the interview on whether you can say why the pieces are separate.

- **Merchant** — the business that charges customers: identity, bank details, API keys.
- **PaymentIntent** — the merchant's *intention* to collect a specific amount. It owns the payment's lifecycle (created → authorized → captured / canceled / refunded), and it's what an idempotency key leads to. One intent means one *"please collect $50 from this customer,"* however many attempts that takes.
- **Transaction** — an attempt to actually *move money*. It can be a Charge, Refund, Dispute, or Payout, each with an amount, currency, status, timestamps, and a link to its intent. One intent can have many. If a charge fails and you retry, that's a *second* Transaction under the *same* intent. A refund is a new Transaction in the opposite direction, not an edit of the old one.
- **LedgerEntry** — the rows that actually change balances. In an interview, it's tempting to fold these into Transaction. We keep them separate, because deep dive 2 is about them.

Each layer answers a question the others can't:

- PaymentIntent: *"What does the merchant want?"*
- Transaction: *"What did we try, and what did the network say?"*
- LedgerEntry: *"Where is the money, provably?"*

Merge any two, and you can no longer describe some failure. Merge intent and transaction, and you can't represent a retry. Merge transaction and ledger, and you can't represent an attempt that moved no money.

### 🔌 The API

Merchants use REST ([API design](/synapse/system-design-from-first-principles/foundations/api-design)), and there isn't much of it:

```
POST /payment-intents                      — create an intent {amount, currency, ...}
     Idempotency-Key: <merchant-generated key>

POST /payment-intents/{id}/confirm         — attach tokenized payment details, begin charging
     Idempotency-Key: <key>

GET  /payment-intents/{id}                 — current status: created | processing | succeeded | failed

POST /webhook-endpoints                    — register {url, subscribed events}
```

Two details carry the design:

- **The `Idempotency-Key` header** on every call that changes something. The *merchant* generates one unique value per operation and reuses it on retries. Deep dive 1 explains why it must come from the far end of the wire.
- **Card details are never in these requests.** The customer's browser sends them directly to us, through a form we host inside the merchant's page (an *iframe*). The merchant's server only ever sees a meaningless stand-in called a token. (*"In production"* covers this honestly.)

Status flows back in two ways. Merchants can poll with `GET`, or register a URL for signed **webhooks**, which are calls we make to them when something changes. The card networks talk to *us* the same way.

### 🗺️ High-level architecture

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
merchant: "Merchant server\ngenerates idempotency keys,\nretries on timeout" {class: client}
gw: "API Gateway\nHMAC request signing ·\nrate limits" {class: edge}
psvc: "PaymentIntent service\nlifecycle state machine ·\nidempotency-key lookup" {class: svc}
txsvc: "Transaction service\nrecords attempt BEFORE\ncalling the network" {class: svc}
db: "Payments DB (Postgres)\nintents · transactions ·\nidempotency keys ·\nappend-only ledger" {class: data}
cdc: "CDC -> Kafka\nimmutable event stream,\nkeyed by payment_intent_id" {class: async}
recon: "Reconciliation service\nour ledger vs network\nsettlement reports" {class: svc}
hook: "Webhook service\nsigned events, retries\nwith exponential backoff" {class: svc}
psp: "Card networks & banks\n(external: Visa, issuers)" {
  class: client
  style.stroke-dash: 3
}
merchant -> gw: "POST /payment-intents\nIdempotency-Key: k7f3a"
gw -> psvc: "authenticated request"
psvc -> db: "state + key check"
psvc -> txsvc: "charge(intent)"
txsvc -> psp: "authorize / capture"
psp -> txsvc: "async callbacks:\nthe truth, arriving late" {style.stroke-dash: 3}
txsvc -> db: "append attempt,\nledger entries"
db -> cdc: "WAL-level capture"
cdc -> hook: "state-change events"
cdc -> recon: "attempt + timeout events"
psp -> recon: "settlement files\n(daily batch)" {style.stroke-dash: 3}
hook -> merchant: "payment_intent.succeeded" {style.stroke-dash: 3}
```

Walk one $50 charge through it:

1. The merchant creates a PaymentIntent (state `created`). The customer enters card details in our hosted form, and the merchant confirms.
2. The Transaction service **writes down the attempt before it touches the network**: which network, how much, and our reference ID. Whatever happens next, our intention is on disk.
3. It calls the card network.
4. If the network approves, we mark the attempt succeeded, append ledger entries, and move the intent forward.
5. If the call times out, *we guess nothing*. We mark the attempt `pending_verification`, and deep dive 3's machinery takes over.

**Change data capture (CDC)** reads every one of those database changes from the database's own write-ahead log and sends it to **Kafka**. That gives you an ordered, unchanging stream of events. It feeds the webhook service, the reconciliation service, and the audit trail, and it doesn't depend on a programmer remembering to write an audit row.

The dotted lines are the honest part of the diagram. Everything that crosses them is asynchronous, and the truth on the other side arrives late.

---

## 🤿 Deep dives

### ♻️ 1. Idempotency end-to-end — the retry is mandatory, and the retry is lethal

Start with two uncomfortable facts:

- **Retries are not optional.** A timeout tells you nothing about whether the operation happened. ([Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster) met the same doubt when taking payment.) So any client that doesn't want to lose work *must* retry.
- **A blind retry is the worst bug you can ship.** Charging twice is data corruption with a customer attached <abbr title="[DDIA2 pp. 562–563]">[i]</abbr>.

So we must build the system to make retries both *encouraged* and *harmless*. That property is [idempotence](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once): the effect is the same whether you do something once or many times <abbr title="[p. 562]">[i]</abbr>.

**The mechanism is an idempotency key.** The merchant generates a unique value for each operation, such as a UUID or a hash of the order. It sends that value in the `Idempotency-Key` header, and *reuses it* on retries. We store the key with a **uniqueness constraint on (merchant_id, idempotency_key)**, in the *same database transaction* that creates the payment attempt. When a retry tries to `INSERT` the key again, the constraint stops it. Instead of creating a second charge, we return the recorded outcome of the first.

DDIA's Example 13-2 has the same shape. Insert the client's request ID under a uniqueness constraint, in the same transaction as the money writes, so a duplicate aborts cleanly <abbr title="[p. 564]">[i]</abbr>. Relational databases enforce uniqueness correctly even at weak isolation levels.

A homemade *"check, then insert"* would fail there, through write skew and phantoms <abbr title="[p. 564]">[i]</abbr>, the same family of races that allows double-spending <abbr title="[DDIA2 ch. 8 p. 306]">[i]</abbr>.

*"Store the key"* hides three decisions:

- **What it covers.** Scope keys *per merchant*, because two merchants might generate the same value. In practice, scope them per endpoint too, since creating and confirming an intent are different operations. The scope must equal *"one operation, from the client's point of view."*
- **What you store with it.** Not just the key, but the *response*. A retry should get the same status and body as the original. If the original is still running, return `409 processing` or wait briefly.
- **How long you keep it.** You can't keep keys forever at 10k per second. Rule of thumb, not from source: ~24 hours covers realistic retries and keeps the table small enough to prune. After that, a very late retry counts as a new operation.

**Now the theory, because an interviewer who knows this field will probe it. Why isn't a database transaction enough?** Because its guarantees end at the edge of the database, and the operation doesn't.

This is the **end-to-end argument** (Saltzer, Reed & Clark, 1984). A function like removing duplicates *"can completely and correctly be implemented only with the knowledge and help of the application standing at the endpoints"* <abbr title="[DDIA2 p. 565]">[i]</abbr>. Every layer in between sees only its own part:

- **TCP** removes duplicate packets, but only within one connection <abbr title="[p. 563]">[i]</abbr>.
- **The database transaction** is atomic. But a client that loses its connection after `COMMIT` can't know whether it worked, and its retry is a brand-new transaction that the database can't link to the old one <abbr title="[p. 563]">[i]</abbr>.
- **A user who double-clicks** a slow checkout button creates a duplicate that no infrastructure can see.

Only an ID created *where the operation is one thing*, and carried through every step to the uniqueness check, can stop it <abbr title="[pp. 563–565]">[i]</abbr>.

Could a distributed transaction cover both us and the bank? No. Atomic commit across systems needs everyone to speak the same protocol, and card networks don't <abbr title="[DDIA2 ch. 8 pp. 329–330]">[i]</abbr>.

DDIA adds that you don't need it. Record each processed request ID under a uniqueness constraint, and you get exactly-once *effects* from at-least-once *delivery* <abbr title="[p. 334]">[i]</abbr>.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

ℹ️ **The same trick, one layer down.** We're a *client* of the card network, so we apply the same discipline outward. Every call to the network carries our attempt's reference ID, which we record before the call. The idempotency key protects the hop from merchant to us, and the attempt record protects the hop from us to the network.

You don't install exactly-once a single time. You negotiate it again at every boundary between systems, which is the end-to-end argument in other words <abbr title="[DDIA2 p. 565]">[i]</abbr>.

</div>

Here's the whole story: the retry is suppressed, and the truth arrives late.

```mermaid
sequenceDiagram
    autonumber
    participant M as Merchant server
    participant P as Payment service
    participant DB as Payments DB
    participant N as Card network
    M->>P: POST /payment-intents/{id}/confirm<br/>Idempotency-Key: k_7f3a
    P->>DB: INSERT key k_7f3a (UNIQUE) + attempt row, same txn
    P->>N: authorize $50
    Note over P,N: response lost — timeout fires
    P->>DB: attempt → pending_verification (not "failed"!)
    P--xM: 504 — outcome unknown
    M->>P: retry (same request)<br/>Idempotency-Key: k_7f3a
    alt duplicate suppressed by idempotency key
        P->>DB: INSERT k_7f3a → uniqueness violation
        DB-->>P: existing attempt, status = pending
        P-->>M: 200 — intent processing (no second charge)
    end
    N--)P: webhook: charge succeeded (truth, arriving late)
    P->>DB: append ledger entries · intent → succeeded
    P--)M: webhook: payment_intent.succeeded
```

### 📒 2. The ledger and the payment state machine — money is never UPDATEd

The real villain earlier was the balance column that changes in place. The fix is centuries older than computers: a **double-entry ledger**. You record every movement of money as a set of entries that add up to zero. A $50 capture debits the customer-funds account by $50 and credits the merchant's pending balance by $50. (In the full model, a third part carves out our fee.)

**You only ever append entries.**

- A refund isn't an edit. It's *new* entries in the opposite direction, linked to a new Refund transaction.
- Correcting an operator's mistake is also a new, reversing entry.
- The table has no `UPDATE` or `DELETE` at all. You can enforce that with database permissions that allow only inserts.

**This is event sourcing in an accountant's clothes.** Event sourcing means that events are the source of truth, and you express every change as a new, unchanging event <abbr title="[DDIA2 ch. 3 p. 102]">[i]</abbr>. You name events in the past tense, because each records that something *happened*. If someone cancels later, that's a separate event, and it's still true that the first thing happened <abbr title="[p. 103]">[i]</abbr>.

DDIA's list of benefits reads like a payment system's compliance checklist <abbr title="[pp. 103–104]">[i]</abbr>:

- Events say what you meant, not just what changed.
- You can delete a view and compute it again.
- You fix a wrong event with a later, compensating one.
- **The event log doubles as an audit log**, which matters in regulated industries.

Append-only logs also take more writes per second than tables you update in place, and views catch up later <abbr title="[p. 104]">[i]</abbr>. That's exactly the shape of Black Friday traffic.

**So where does a balance live?** Nowhere authoritative. A balance is a **derived view**: `SUM(entries WHERE account = X)`. That's [CQRS](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc), with truth in a form that's good for writing, and views in forms that are good for reading <abbr title="[DDIA2 ch. 3 pp. 101–102]">[i]</abbr>.

At scale, you *materialize* the sum. A consumer of the CDC stream keeps a running balance, because adding up years of entries on every read would be absurd. But that running balance is a cache, never the truth.

If a bug corrupts it, you delete it and compute it again <abbr title="[p. 103]">[i]</abbr>. In the naive design, the corrupted balance *was* the record, and the damage is permanent.

One rule matters. Every view must process events in the order of the log <abbr title="[p. 105]">[i]</abbr>. That's why we key the Kafka stream by `payment_intent_id`, which keeps each payment's events in order.

**The PaymentIntent state machine is the same idea for a payment's lifecycle.** Each change (created, authorized, captured, settled, refunded, disputed) is an appended event. The *"status"* column just shows the latest result of that history:

```mermaid
stateDiagram-v2
    [*] --> created: merchant creates intent
    created --> processing: confirm — charge attempted
    processing --> authorized: network approves hold
    processing --> failed: network declines
    processing --> pending_verification: timeout — outcome unknown
    pending_verification --> authorized: reconciliation finds the charge
    pending_verification --> failed: reconciliation finds none
    authorized --> captured: merchant captures
    authorized --> canceled: hold released / expired
    captured --> settled: funds actually move (days later)
    settled --> refunded: new opposite ledger entries
    settled --> disputed: chargeback opened
    failed --> [*]
```

Two states deserve a defense:

- **`pending_verification`** exists because a timeout is *not* a failure. It means we don't know. The state machine must be able to say *"I don't know yet"* without lying in either direction.
- **`settled`** is separate from `captured`. Authorization and capture are messages. Settlement is *money*, moving between banks in a batch, days later. Merge the two, and one day you'll report money as arrived when a network still owes it to you.

**CDC makes this automatic, instead of a matter of discipline.** The main database stays an ordinary Postgres. Change data capture reads its write-ahead log and publishes every committed change to Kafka. A developer can't forget to write the audit row, because if a change committed, it's in the stream. Kafka keeps three copies, and an archive in object storage serves audits years later.

### 🏦 3. Living with external money-movers — pending states, webhooks, and reconciliation

So far, we've assumed that we eventually learn the truth. This dive is about *how*. We don't control the card networks and banks. They have their own queues, batches, and retries.

A charge we gave up on may still be going through, and one that succeeded instantly may have lost its reply. So treat these networks as asynchronous partners, not as services that answer on the spot. Three consequences shape the design.

**Pending is a normal state, not an error.** An honest system admits that a payment can be *unknown* for minutes (we lost the reply) or *in flight* for days (waiting for settlement). The state machine has states for this, and the merchant simply sees `processing`.

DDIA observes that in most applications, integrity matters much more than timeliness. Old data is annoying and fixes itself. Corrupted data is a catastrophe that doesn't <abbr title="[DDIA2 pp. 571–572]">[i]</abbr>.

Banks work this way. They settle asynchronously, and statements come late, but the amounts are exact <abbr title="[p. 572]">[i]</abbr>. Merchants tolerate a `processing` badge. Nobody tolerates a wrong charge.

**Webhooks are the truth arriving late, in both directions.**

- *Inbound,* the networks call *us* as charges move through settlement, chargebacks, and reversals. Those calls, not our hopeful bookkeeping at request time, turn `pending_verification` into a real outcome.
- *Outbound,* we owe merchants the same. A webhook service reads the CDC stream. For each change, it sends a **signed** message to the merchant's URL, and retries with growing waits (5s, 25s, 125s…) until it gets a `2xx`.

The signature proves that the message came from us. The retries mean that merchants receive webhooks *at least once*, so a careful merchant removes duplicates by event ID. That's deep dive 1's lesson moving outward. Our merchants need idempotency for the same reason we did.

**Reconciliation is a job, not an emergency.** However good our code is, our ledger and the network's records *will* drift apart. A callback gets lost, someone has a bug, a settlement never lands. DDIA's advice is *"trust, but verify."* At a large enough scale, even very unlikely corruption happens, so you must *check* integrity rather than assume it. That's auditing, and finance values it because everyone knows mistakes happen and must be found and fixed <abbr title="[DDIA2 pp. 575–576]">[i]</abbr>.

Mature storage systems already behave this way. HDFS and S3 keep reading their copies back and comparing them, instead of trusting disks <abbr title="[p. 576]">[i]</abbr>.

The best check is **end to end**. Verify the whole pipeline, and you've also verified every disk, network hop, and service along it <abbr title="[p. 578]">[i]</abbr>.

Card networks give you two tools: an API to ask about one payment, and regular **settlement files** that list everything they processed in a period. The files are the definitive account of what happened. Our reconciliation service:

1. reads our attempts from the CDC stream;
2. asks the network about anything stuck in `pending_verification`;
3. compares each settlement file with our ledger, line by line.

A match confirms integrity. A mismatch opens a case. And every fix is, of course, a new correcting entry, never an edit.

**Event sourcing makes this audit *possible*.** DDIA notes that such systems are easier to audit, because replaying the same log through the same deterministic code gives the same state <abbr title="[DDIA2 p. 577]">[i]</abbr>. Someone can tell a system with a mutable balance that it's wrong. Only a ledger can *prove* what right is.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The expert framing.** DDIA sums up this whole deep dive: eventual consistency allows violations of timeliness, but a violation of integrity leaves you inconsistent *permanently* <abbr title="[DDIA2 p. 572]">[i]</abbr>.

A payment system deliberately spends timeliness (pending states, settlement days later, checks in batches) to buy absolute integrity. Interviewers reward candidates who name that trade, instead of promising "strong consistency" for a system whose other half is asynchronous by nature.

</div>

Here is the whole design as a **walkthrough**, in three boards rather than one picture: the system in
context, its containers, and the code level inside the payment API. Click any box with a link badge to go
down a level. The ◀ ▶ ⌂ controls and the board menu take you back out.

```d2 boards name="c4-stripe-payments" root="System Context"
direction: right

classes: {
  client: { style: { fill: "#f3f4f6"; stroke: "#6b7280"; font-color: "#111827" } }
  data:   { style: { fill: "#ffedd5"; stroke: "#ea580c"; font-color: "#7c2d12" } }
  external: { style: { fill: "#f8fafc"; stroke: "#94a3b8"; font-color: "#475569"; stroke-dash: 3 } }
  svc:    { style: { fill: "#dcfce7"; stroke: "#16a34a"; font-color: "#14532d" } }
}

merchant: "Merchant\n[Person]" {
  class: client
  shape: person
}

psp: "PSP / card rails\n[External System]" {
  class: external
}

sys: "Payment System\n[Software System]" {
  class: svc
  link: layers.container
}

merchant -> sys: "charge (with idempotency key) · query status"

layers: {
  container: {
    direction: down

    merchant: "Merchant\n[Person]" {
      class: client
      shape: person
    }

    api: "Payment API\n[Python · FastAPI]" {
      class: svc
      link: _.layers.code
    }

    keys: "Idempotency key store\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    intents: "Payment intents DB\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    ledger: "Ledger\n[PostgreSQL (append-only)]" {
      class: data
      shape: cylinder
    }

    webhooks: "Webhook receiver\n[Python · FastAPI]" {
      class: svc
    }

    recon: "Reconciliation job\n[Batch job]" {
      class: svc
    }

    psp: "PSP / card rails\n[External System]" {
      class: external
    }

    api -> keys: "check / store idempotency key"
    api -> intents: "append state events"
    api -> ledger: "append postings"
    webhooks -> intents: "flip pending states"
    webhooks -> ledger: "settlement postings"
    recon -> ledger: "our numbers"
    api -> psp: "authorize · capture"
    psp -> webhooks: "async events (signed)"
    recon -> psp: "settlement reports"
  }

  code: {
    direction: down

    api: "Payment API\n[Python · FastAPI]" {
      class: svc

      idempotency_guard: "IdempotencyGuard" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/12-stripe-payments/domain/idempotency_guard.py"
      }
      payment_intent_machine: "PaymentIntentMachine" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/12-stripe-payments/domain/payment_intent_machine.py"
      }
      ledger_writer: "LedgerWriter" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/12-stripe-payments/domain/ledger_writer.py"
      }
    }

    keys: "Idempotency key store\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    intents: "Payment intents DB\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    ledger: "Ledger\n[PostgreSQL (append-only)]" {
      class: data
      shape: cylinder
    }

    psp: "PSP / card rails\n[External System]" {
      class: external
    }

    api.idempotency_guard -> api.payment_intent_machine: "first attempt only"
    api.payment_intent_machine -> api.ledger_writer: "transition → postings"
    api -> keys: "check / store idempotency key"
    api -> intents: "append state events"
    api -> ledger: "append postings"
    api -> psp: "authorize · capture"
  }
}
```

### 🛠️ Hands-on: run this design

A **runnable implementation** lives at `_proof-of-concepts/07-case-studies/12-stripe-payments/` in the book's repository. It has the three classes from the code board (`IdempotencyGuard`, `PaymentIntentMachine`, `LedgerWriter`) over Postgres. The demo has no real card network, so it runs the whole charge in one database transaction. A real system commits the attempt before it calls the network.

```bash
cd _proof-of-concepts/07-case-studies/12-stripe-payments
./run            # build + start api (8420) + Postgres (8421)
./run test       # mypy --strict + smoke
./run stop
```

`./run test` proves the money rules:

- Charge twice with the same idempotency key, and you get the same payment, and the merchant is credited **once**.
- Send **10 concurrent** charges with one key, and you still get a single payment. The second insert waits on the unique constraint until the first commits, then replays its result.
- An illegal step (`created → capture`) returns a 409.
- Every movement is two entries that cancel out, so **the whole ledger sums to 0**.

---

## 🧱 Component reference

<details>
<summary>12 components — what each one owns, the invariant it protects, and where it breaks</summary>

### 👤 Merchant
`Actor` · `Business backend · REST + webhooks`

The **Merchant** is a business's server that calls our API to charge its customers. The design's first hard truth lives on their side. When a call times out, the merchant learns *nothing* about whether the charge happened, so a correct client **must retry**. In a payment system, that retry could be the worst bug you ship. Our job is to make it harmless.

**Responsibilities**

- Generate a unique **idempotency key** per operation (a UUID or a hash of the order), and send it in the `Idempotency-Key` header on every call that changes something: `POST /payment-intents`, `POST /payment-intents/{id}/confirm`.
- **Reuse the same key on every retry**, so we can recognize the operation and replay the first outcome.
- Never touch raw card data. The customer's browser sends it to our hosted form, and the merchant's server handles only a token.
- Learn outcomes in two ways: polling `GET /payment-intents/{id}`, and receiving our **signed webhooks**. Remove duplicate webhooks by event ID, because we deliver at least once.

The habit that matters is patience. `processing` isn't an error. The truth from the card networks arrives late by design.

**Where it breaks.** A merchant that generates a *fresh* key for each retry defeats all of our duplicate suppression. The ID must come from where the operation is one thing, and that place is the merchant's code.

### 🌐 PSP / card rails
`External system` · `External — card networks, issuing & acquiring banks`

The **PSP / card rails** box is everything we don't control: the card networks and the banks behind them. Treat them as **asynchronous partners, not services that answer on the spot**. They have their own queues, batches, and retries. A charge we gave up on may still be going through, and one that succeeded instantly may have lost its reply.

**Responsibilities** (as seen from our side)

- Answer `authorize` and `capture` calls, usually in seconds, and sometimes not before our timeout.
- Send **signed callbacks** as charges move through settlement, chargebacks, and reversals. That's the truth arriving late, sometimes more than once, so our receiver must be idempotent.
- Move actual money at **settlement**, in a batch days after capture. That's why we keep `settled` separate from `captured`.
- Publish regular **settlement files** that list everything processed in a period. The reconciliation job compares our ledger with them.

The whole architecture bends around this boundary. We make pending a normal state, and give up some timeliness to buy absolute integrity.

**Where it breaks.** It doesn't have to break to hurt us. One lost callback, or a settlement that never lands, and our ledger silently differs from theirs. That's why reconciliation is a permanent job: trust, but verify.

### 🏢 Payment System
`System` · `At-least-once + idempotent · event-sourced ledger`

In the **Payment System**, the escape hatches run out. The data *is* money, and every record is a legal fact. Its contract fits in one line: **a payment may be slow; it may never be wrong.** Notice what the requirements *don't* ask for: a fast final outcome. The system deliberately spends timeliness (pending states, settlement days later, checks in batches) to buy absolute integrity.

**Responsibilities**

- **Never charge twice.** Retries are mandatory *and* lethal, so every call that changes something is idempotent end to end, through keys from the merchant.
- **Never lose a charge.** A timeout isn't a failure. It means we don't know, and we say so honestly with `pending_verification` until the truth arrives.
- **Never UPDATE money.** Every movement is a set of appended double-entry postings. Balances are views you can delete and compute again. Refunds and corrections are new, opposite entries.
- **Trust, but verify.** A reconciliation job compares our ledger with the networks' settlement files, and reports every difference instead of absorbing it.
- Handle ~10,000 transactions per second at peak, with holiday bursts, and stay auditable forever.

**Where it grows.** The append-only core helps with scale. Logs absorb bursts of writes better than tables you update in place, and every view is a cache you can rebuild. The bottleneck that remains is outside. The card networks answer at their own pace, whatever hardware we buy.

### ⚙️ Payment API
`Service` · `Python · FastAPI`

The **Payment API** is the only way to write money, and the order of its steps *is* the design: check idempotency, then run the state machine, then write the ledger. Always in that order. Duplicate suppression must come before anything else, because retries are mandatory and lethal. And money is never UPDATEd, so what the state machine decides lands as appended events and balanced entries.

**Responsibilities**

- Check the merchant's `Idempotency-Key` *inside the same transaction* that records the attempt. A retry hits the uniqueness constraint and gets the stored outcome, not a second charge.
- Move the PaymentIntent forward by appending events. Record the attempt **before** calling the PSP (the payment provider), so our intention is on disk whatever happens.
- On a timeout, guess nothing. Mark the attempt `pending_verification`.
- Append double-entry postings for every movement of money. Balances are computed elsewhere.

Three classes carry that work, and the runnable demo has the same three:

```mermaid
classDiagram
    class IdempotencyGuard {
        +run(key, request, fn) Result
    }
    class PaymentIntentMachine {
        +transition(intent_id, event) State
    }
    class LedgerWriter {
        +post(entries)
    }
    IdempotencyGuard --> PaymentIntentMachine : first attempt only
    PaymentIntentMachine --> LedgerWriter : transition becomes postings
    note for IdempotencyGuard "same key, same outcome —\nstores the first result and replays it to retries"
    note for PaymentIntentMachine "illegal transitions impossible —\nstate = fold(appended events)"
    note for LedgerWriter "postings always sum to zero —\nappend-only, never UPDATE"
```

Each class matches a file under `_proof-of-concepts/07-case-studies/12-stripe-payments/domain/`.

**Where it breaks.** Skip or reorder a step, and a specific failure follows. Check idempotency after the charge, and the retry pays twice. Call the PSP before recording the attempt, and a crash erases the evidence that money may have moved.

### 🧩 IdempotencyGuard
`Code` · `Python`

**IdempotencyGuard** owns `run(key, request, fn) Result`, the front door of the write path. It wraps every operation that changes something. If the key is new, it records the key and runs `fn`, the real work. If it has seen the key, it runs nothing and **replays the stored result**. It comes first, because retries are mandatory and a second charge is data corruption with a customer attached.

**Responsibilities**

- Insert the key under a **uniqueness constraint on (merchant_id, key)**, in the *same transaction* that records the attempt. A duplicate aborts cleanly, with no check-then-insert race.
- Store the key with its **outcome** (status and body), so a retry gets exactly what the original produced. If the original is still running, the honest answer is `409 processing`.
- Fingerprint the request. The same key with *different* contents is a client bug, so reject it.

**The invariant it maintains:** **same key ⇒ same outcome, end to end.** This is the end-to-end argument in code. TCP removes duplicates within one connection. A database transaction can't link a client's retry to a commit the client never heard about. Only an ID from the client, carried through every step to a uniqueness check, stops the duplicate, including someone double-clicking checkout.

**Where it breaks.** When keys expire. A retry that arrives after the retention period is a new operation. See `_proof-of-concepts/07-case-studies/12-stripe-payments/domain/idempotency_guard.py`.

### 🧩 PaymentIntentMachine
`Code` · `Python`

**PaymentIntentMachine** owns `transition(intent_id, event) State`, the only legal way to move a payment forward: created → processing → authorized → captured → settled, with exits to failed, canceled, refunded, and disputed. It also has `processing → pending_verification` for a timeout, because a timeout is *not* a failure. The machine must be able to say *"I don't know yet"* without lying. Only a first attempt that passes IdempotencyGuard gets here. Retries never do.

**Responsibilities**

- Check every requested step against a table of legal ones, and **reject the rest**. `settled` can't come from `created`, and a decline can't follow a capture.
- **Append an event for each step**, in the past tense. The *"current status"* is only ever derived.
- Keep `settled` separate from `captured`. Capture is a message; settlement is money moving days later.
- Hand each step that moves money to LedgerWriter as balanced entries.

**The invariant it maintains:** **illegal steps are impossible, not just discouraged, and state = fold(events).** Anyone who applies the same events gets the same status. No bug or operator can flip a column behind the history's back. When the PSP's late truth arrives, it's one more appended event, never an edit.

**Where it breaks.** If anything else can write the status, the guarantee is gone. The machine protects only the steps that go through it. See `_proof-of-concepts/07-case-studies/12-stripe-payments/domain/payment_intent_machine.py`.

### 🧩 LedgerWriter
`Code` · `Python`

**LedgerWriter** owns `post(entries)`. It's the only code allowed to touch the ledger, and it's deliberately tiny. It receives the entries that a step implies and appends them atomically. (A $50 capture debits customer funds by $50 and credits the merchant's pending balance by $50; in the full model, a third part carves out the fee.) This is the lesson's deepest fix, in code: `UPDATE` destroys history, so money is never UPDATEd again.

**Responsibilities**

- **Reject any set of entries that doesn't sum to zero**, before writing it.
- **Only ever append.** A refund is new entries in the opposite direction. A correction is a new reversing entry. No update or delete exists, and you can enforce that below the application with insert-only permissions.
- Leave balances to the readers. A balance is `SUM(entries WHERE account = X)`. At scale, keep a running total from the CDC stream, but treat it as a cache you can delete and rebuild.

**The invariant it maintains:** **entries always balance, and nobody ever UPDATEs the ledger.** No money lost, none conjured. That's what makes an audit possible. You can replay an append-only log to *prove* what right is.

**Where it breaks.** It doesn't remove duplicates or check the order of steps. It trusts that IdempotencyGuard and PaymentIntentMachine ran first. Call it out of order, and it will faithfully append a perfectly balanced double charge. See `_proof-of-concepts/07-case-studies/12-stripe-payments/domain/ledger_writer.py`.

### 🗄️ Idempotency key store
`Relational database` · `PostgreSQL`

The **Idempotency key store** is the memory that makes retries safe: `key → (request fingerprint, stored result)`. A timeout tells the merchant nothing, so they must retry. A blind retry is the worst bug you can ship. This table is where we make retries both encouraged *and* harmless.

**Responsibilities**

- Hold a **uniqueness constraint on (merchant_id, idempotency_key)**, inserted in the *same transaction* that creates the payment attempt. A retry's `INSERT` breaks the constraint and aborts instead of charging again. This holds even at weak isolation levels, where a homemade check-then-insert fails.
- Scope keys **per merchant** and per endpoint. The scope must equal *"one operation, from the client's point of view."*
- Store the **response**, not just the key, so a retry gets the same status and body, or `409 processing` if the first is still running.
- Expire keys after a set period (rule of thumb: ~24 hours), because the table can't grow forever at 10k per second.

**Where it breaks.** At the edges of its guarantee. A retry *after* expiry looks like a new operation. And this store protects only the hop from the merchant to us. The hop from us to the network needs its own attempt records.

### 🗄️ Payment intents DB
`Relational database` · `PostgreSQL`

The **Payment intents DB** holds the event log of each payment. Every step (created, authorized, captured, settled, refunded, disputed) is an appended event, and the current *"status"* is just the result of applying them. A PaymentIntent answers *"what does the merchant want?"* Each attempt is a separate Transaction row that points back to it, and that's what lets us represent a retry at all.

**Responsibilities**

- Append events; never rewrite them. This record of what happened is the audit trail that regulators read.
- Treat `pending_verification` as a **normal state**. A timeout means we don't know. The truth arrives later, from a webhook or from reconciliation, and only then does the state change.
- Keep `settled` separate from `captured`. Merge them, and you report money as arrived when a network still owes it to you.
- Feed CDC. It reads every committed change from the write-ahead log and sends it to Kafka, keyed by `payment_intent_id`, so each payment's events stay in order.

**Where it breaks.** If application code could change a status column directly, illegal steps would only be discouraged. PaymentIntentMachine exists to make them impossible. This store is only as trustworthy as that single way in.

### 🗄️ Ledger
`Relational database` · `PostgreSQL (append-only)`

The **Ledger** is the financial truth that auditors read. It's double-entry: every movement of money is a set of unchanging entries that add up to zero. A $50 capture debits customer funds by $50 and credits the merchant's pending balance by $50. The naive design's villain was a balance column whose `UPDATE` destroys history. This table refuses to ever do that, and insert-only permissions can enforce it.

**Responsibilities**

- Accept **appends only**. A refund is new entries in the opposite direction, under a new Refund transaction. A correction is a new reversing entry. There's no `UPDATE` or `DELETE`.
- Reject entries that don't balance. Every transaction must sum to zero, which is what *"no money lost, none conjured"* means mechanically.
- Serve as the base for **derived balances**. A balance is `SUM(entries WHERE account = X)`. At scale, keep a running total from the CDC stream, and treat it as a cache. If a bug corrupts it, delete it and compute it again.
- Double as the audit log. Replay the same log, and you get the same state, so the system can *prove* what right is.

**Where it grows.** Append-only logs absorb bursts of writes well, which suits Black Friday, while the views catch up at their own pace.

### ⚙️ Webhook receiver
`Service` · `Python · FastAPI`

The **Webhook receiver** is where the PSP's truth arrives: late, asynchronously, and more than once. A charge we gave up on may still be going through, and we learn its outcome from a signed callback, not from the original response. Thanks to this container, `pending_verification` is an honest state rather than a dead end.

**Responsibilities**

- **Check the signature** on every callback. The message claims that money moved, and only the signature shows that the claim is real.
- **Resolve pending payments.** The callback, not our hopeful bookkeeping, moves `pending_verification` to `authorized` or `failed`, and `captured` to `settled`.
- **Append settlement entries** to the ledger as money actually moves. New entries, never edits.
- Stay **idempotent**. The networks deliver at least once, so remove duplicates by event ID, exactly as we ask merchants to do with *our* webhooks.

Old data is annoying and fixes itself. Corrupted data doesn't. Merchants tolerate a `processing` badge, and nobody tolerates a wrong charge.

**Where it breaks.** A lost callback is silent. Nothing fails; an intent just stays pending, and the two ledgers quietly drift apart. This container handles the truth that arrives. Reconciliation hunts for the truth that didn't.

### 🏗️ Reconciliation job
`Batch job` · `Batch job`

The **Reconciliation job** puts *"trust, but verify"* into practice. However good our code is, our ledger and the networks' records *will* drift apart: a lost callback, a bug on either side, a settlement that never lands. So you must **check integrity, not assume it**. This is a permanent job, not an emergency.

**Responsibilities**

- Read attempts and timeouts from the CDC stream, and **ask the network** about anything stuck in `pending_verification`.
- **Compare each settlement file** (the networks' complete record of what they processed) with our ledger. Matches confirm integrity, and mismatches open cases.
- Report every difference instead of absorbing it. Each fix is a new correcting entry, never an edit.

The check is deliberately **end to end**. Compare the whole pipeline with the other side's definitive account, and you've also checked every disk, network hop, and service along it. Event sourcing makes this *possible*. Replay the same log through the same code, and you get the same state.

**Where it breaks.** It trades speed for integrity. Settlement files often arrive once a day, so a difference can go unnoticed for hours. We accept that. Money may be slow, never wrong.

</details>

## ⚖️ Trade-offs

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Synchronous outcome at the API (block until network answers) | Simple merchant integration; one round trip | Lies on timeout — must guess failed/succeeded; the guess loses money both ways | Never alone; acceptable only for the fast-path *authorization* response |
| Async webhook truth + pending states | Correctness under network ambiguity; timeout means "unknown," not "failed" | Merchant must handle `processing`, dedupe webhooks; more moving parts | Always, for money — the outcome is genuinely asynchronous |
| Idempotency key scoped per merchant + endpoint | Retries safe end-to-end; no cross-merchant collisions | Merchant must generate and persist keys; key storage at 10k TPS | Every mutating endpoint; the client is the only place "one operation" is defined <abbr title="[DDIA2 p. 565]">[i]</abbr> |
| Idempotency at one internal hop only (e.g. dedupe inside the queue) | Cheap; no client changes | Duplicates from client retries and double-clicks sail through — dedup below the endpoints is incomplete <abbr title="[DDIA2 p. 565]">[i]</abbr> | As an *additional* layer, never the only one |
| Mutable balance column | One-row reads; trivially fast | History destroyed; bugs corrupt permanently; audits become archaeology | Never for the system of record; fine as a materialized cache of the ledger |
| Full double-entry ledger, balances derived | Provable integrity; audit log for free; recomputable views <abbr title="[DDIA2 ch. 3 pp. 103–104]">[i]</abbr> | More rows per payment; balance reads need materialization; strict append discipline | The system of record for any real money movement |
| Coarse ledger (one entry per payment) | Fewer rows, simpler queries | Fees, partial refunds, and multi-leg flows become unrepresentable; auditors ask where the fee went | Prototypes only; granularity should match every distinct account money touches |

---

## 🔢 Numbers that matter

These figures are estimates for this design.

- **Peak load: ~10,000 transactions/second.** That's within reach of a well-tuned, [sharded](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing) Postgres (shard by `merchant_id`), with read replicas for the many status checks.
- **Kafka**: a single partition handles roughly 5,000–10,000 messages/second in normal conditions. So **3–5 partitions**, keyed by `payment_intent_id`, give you throughput, headroom, and order within each payment. Keep three copies for durability.
- **Storage**: payments differ from other systems, because you never delete anything. At ~500 bytes per row, 10k per second is ~5 MB/s. If that peak lasted all day, you'd store **~430 GB/day, or ~160 TB/year**. So keep recent months in the main database and archive the rest to object storage, where audits can still query it years later.
- **Time to a final answer**: authorization takes a few seconds. Settlement, when banks actually move the money, happens in daily batches. Rule of thumb, not from source: it lands one or two business days after capture, and settlement files arrive daily or hourly. So any balance you show before settlement is a *projection*.
- **Reconciliation volume**: up to **864 million transactions/day** at peak rates. To check them in 4 quiet hours, you need ~60k comparisons/second. That splits easily across machines, because each payment is checked on its own ([estimation](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers)).

---

## 🏭 In production

The gap between this design on a whiteboard and in production is mostly *operational*, and senior interviewers probe exactly here.

**Plan for reconciliation storms.** The automated job handles the steady drizzle of mismatches. Production adds the storm. When a settlement file is late, malformed, or contradicts yesterday's (all of which happen; rule of thumb, not from source), thousands of payments pile up in `pending_verification`. At a peak like Black Friday, people can't review them all by hand. Prepare for that in advance:

- a dashboard of unreconciled payments, by age and by network;
- a tool that replays a settlement file, or asks the network again about a whole batch;
- the comfort that every fix is an append, so no emergency action can silently destroy history.

One more habit helps. Write a *"created"* event before the network call and a *"completed"* event after it. Then operators can tell *"we never asked the network"* from *"we asked, and lost the answer."*

**Disputes and chargebacks.** A cardholder can dispute a charge months after settlement. The bank takes the money back *first* and asks questions later. In the ledger, this is clean: a Dispute transaction, reversing entries, and an account for money in limbo. Operationally, it's a workflow, with evidence to gather, deadlines to meet, and a final ruling. DDIA describes compensating transactions, where a business breaks a constraint and makes up for it later. Here the roles are reversed: the *network* undoes our settled state, and the apology flows through us <abbr title="[DDIA2 pp. 573–574]">[i]</abbr>. So you must be able to find months-old payment history quickly, with every step intact.

**Watch for payments that never finish.** The scariest failure here is silent. Nothing returns an error, but payments stop *completing*. Track the age of payments that haven't reached a final state. Alert when the number in `processing` or `pending_verification` for more than N minutes is unusual, and page someone when CDC falls behind. Webhooks, reconciliation, and audit all starve together when it stalls. To protect CDC, run independent instances into separate clusters, alert within seconds, and be ready to replay from the database's logs. Rule of thumb, not from source: treat the p99 *time to a final state* as seriously as API latency, because it's what your users feel.

**Card data, honestly.** Any system that touches raw card numbers falls under PCI DSS audits. So the entire design works to keep them out of the merchant's servers, and out of most of ours:

- The browser sends card data directly to a form we host, encrypted with our public key before it leaves the device.
- We decrypt it only inside special hardware, in a small, isolated, heavily audited zone.
- Everything else (merchant, gateway, payment service, ledger) handles only tokens.
- We reach the networks over private links with specialized protocols, not public REST.

An interviewer doesn't want the acronym. They want the instinct for where to draw the line: *let as little as possible ever see a card number, and make that part somebody's full-time job*.

Auditors rarely start with the cryptography. They start with the ledger. Show every entry for this account. Prove that entries are append-only, and that balances can be computed from them.

Show the reconciliation reports. (DDIA explains why such systems can be audited <abbr title="[DDIA2 pp. 576–577]">[i]</abbr>; what a given audit asks for is a rule of thumb.)

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The trap that fails the interview: "timeout means failed."** Marking a timed-out charge as failed is the most expensive line of code in this field. The bank may have approved it, and your "failure" triggers the retry that charges twice. A $50 order becomes $100.

Say "if the network times out, we return an error," and a good interviewer hears both money-losing bugs at once. After a timeout, only three verbs are correct: *record*, *wait*, and *verify*.

</div>

**Believing the idempotency key is a force field.** It stops duplicates *of the same key*. It does nothing in these cases:

- The merchant's buggy client makes a fresh key for each retry. Two keys, two charges, both *"correct"* from our side.
- The retry arrives after the key expires.
- *We* call the card network twice. That hop needs its own attempt IDs.

Expect the follow-up: *"where exactly does your idempotency guarantee end?"* Describe the key's scope and lifetime, then name the next boundary out.

**Putting the balance in a column because "we need fast reads."** The right move is a *materialized view over the ledger*. Reads are just as fast, the truth stays append-only, and you can always compute the view again <abbr title="[DDIA2 ch. 3 p. 103]">[i]</abbr>. Say *"denormalize the balance"* without adding *"as a derived view,"* and you've told the interviewer that you'd corrupt permanently what should be a cache refresh.

**Trusting your webhook over the settlement file.** Webhooks are delivery, not truth. They arrive late, more than once, and sometimes out of order. If a webhook and a settlement file disagree, the file wins, and your ledger gets a correcting entry. Make webhook handlers move *only forward* through the state machine, so a `settled` payment ignores an old `authorized` event. Apply events blindly, and you won't survive this follow-up.

**Promising exactly-once with a distributed transaction to the bank.** There is no two-phase commit with Visa. Atomic commit across different systems needs everyone to share the protocol <abbr title="[DDIA2 ch. 8 pp. 329–330]">[i]</abbr>, and card networks don't. What you can have is at-least-once messaging with end-to-end idempotence, and DDIA shows that it's *sufficient* <abbr title="[pp. 334, 564–565]">[i]</abbr>. Interviewers use *"exactly-once"* as bait. The strong answer is "exactly-once *effects*, from at-least-once delivery plus removing duplicates at every boundary."

---

## ✅ Check yourself

```quiz
{"prompt": "A merchant's server POSTs a $50 confirm with Idempotency-Key k_9. The charge succeeds, but the HTTP response is lost. The merchant retries with the same key. What should the payment system do?", "options": ["Create a second Transaction under the same PaymentIntent and refund one later", "Return the recorded outcome of the original request without charging again", "Reject the request with an error because the key was already used", "Queue the retry until the original request's outcome is verified with the bank"], "answer": "Return the recorded outcome of the original request without charging again"}
```

```quiz
{"prompt": "Which duplicate-charge scenario does the idempotency key NOT protect against?", "options": ["The merchant's HTTP client times out and retries the same request", "A customer double-clicks Pay and the merchant reuses the stored key for the order", "The merchant's retry logic has a bug and generates a fresh key for each retry", "Our load balancer replays the request to a second payment-service instance"], "answer": "The merchant's retry logic has a bug and generates a fresh key for each retry"}
```

```quiz
{"prompt": "A customer's successful payment doesn't appear in the merchant's dashboard for 90 seconds because the CDC consumer lags. Per the timeliness/integrity distinction, how should the designer classify this?", "options": ["An integrity violation — payment data was corrupted and must be repaired", "A timeliness violation — temporarily stale, self-resolving, and acceptable", "An atomicity violation — the transaction partially committed", "A durability violation — the write was acknowledged but lost"], "answer": "A timeliness violation — temporarily stale, self-resolving, and acceptable"}
```

```quiz
{"prompt": "The daily settlement file shows a captured charge that our ledger has marked failed. What is the correct repair?", "options": ["UPDATE the ledger entries for that payment to match the settlement file", "Append correcting ledger entries and advance the intent's state, keeping the original entries intact", "Delete the failed attempt and re-run the charge against the card network", "Ignore the file — our database is the system of record for our own payments"], "answer": "Append correcting ledger entries and advance the intent's state, keeping the original entries intact"}
```

<details>
<summary><strong>Q: Why doesn't wrapping the charge in a serializable database transaction give exactly-once payment processing?</strong></summary>

Because the operation starts and ends outside the transaction. The transaction makes our *database writes* atomic. Two hops that create duplicates are beyond its reach:

- **The merchant's retry.** After a lost response, it arrives as a brand-new transaction that the database can't link to the old one <abbr title="[DDIA2 p. 288, p. 563]">[i]</abbr>.
- **Our call to the card network.** It's an outside side effect that no isolation level can undo or deduplicate, and we share no commit protocol with the bank <abbr title="[DDIA2 ch. 8 pp. 329–330]">[i]</abbr>.

This is the end-to-end argument. You can only suppress duplicates completely at the endpoints, with an ID from the client that's checked against a uniqueness constraint where the effect happens <abbr title="[DDIA2 pp. 564–565]">[i]</abbr>.

The transaction is still a necessary building block, because it makes storing the key and recording the attempt atomic. But you assemble the guarantee end to end. Isolation doesn't conjure it.

</details>

<details>
<summary><strong>Q: An auditor asks you to prove that no money was lost or invented last quarter. What does your design let you actually show them?</strong></summary>

Three things, each impossible in the naive UPDATE design:

1. **The append-only, double-entry ledger.** Every transaction's entries sum to zero, and permissions allow only inserts. So an account's history fully explains its total, and nothing was overwritten <abbr title="[DDIA2 ch. 3 pp. 103–104]">[i]</abbr>.
2. **Balances computed again, live.** The auditor can watch us compute any balance from raw entries and match it to what we reported. Such systems can be audited precisely because replaying the log reproduces the state <abbr title="[DDIA2 p. 577]">[i]</abbr>.
3. **Reconciliation with the outside world.** We show the comparison of our ledger with the card networks' settlement files. It's an end-to-end check that also verifies every service and disk in between <abbr title="[DDIA2 p. 578]">[i]</abbr>. It proves not just that we agree with ourselves, but that we agree with whoever actually moved the money.

That last one is "trust, but verify" <abbr title="[DDIA2 pp. 575–576]">[i]</abbr>. We don't ask the auditor to trust our software. We show the checks that we run against it continuously.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Payment system — Stripe-style](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/07-case-studies/12-stripe-payments)
is an idempotent charge flow over a double-entry ledger, so a retried payment never charges twice and
the books always balance. From `_proof-of-concepts/07-case-studies/12-stripe-payments/`, run `./run`.

**Study real implementations.**

- [Stripe — idempotent requests](https://docs.stripe.com/api/idempotent_requests) — the production
  idempotency-key contract this demo imitates; the definitive statement of *"retry safely"*.
- [TigerBeetle](https://github.com/tigerbeetle/tigerbeetle) — a database built specifically for
  double-entry accounting at high throughput; the ledger this design needs, done seriously.
- [Temporal](https://github.com/temporalio/temporal) — durable orchestration for the multi-step
  authorize → capture → settle flow, so a payment survives a crash mid-way without losing money.

---

## 📚 Sources


- DDIA2 ch. 8 pp. 288, 306, 329–334 (exactly-once: retry duplicates, double-spend write skew, why heterogeneous atomic commit fails, message-ID dedup under a uniqueness constraint).
- DDIA2 ch. 13 pp. 562–578 (end-to-end argument and operation identifiers pp. 562–566; enforcing constraints pp. 566–568; timeliness vs integrity pp. 571–572; compensating transactions pp. 573–574; trust-but-verify and auditability pp. 575–578).
- DDIA2 ch. 3 pp. 101–105 (event sourcing: immutable events as source of truth, derived recomputable views, audit-log value, single processing order).
