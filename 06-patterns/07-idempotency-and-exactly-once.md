---
title: "Idempotency & Exactly-once"
summary: "Why retries are mandatory in distributed systems, how to make an operation harmless to repeat, and the honest truth that exactly-once means effect, not delivery."
essential: true
---

# ♻️ Idempotency & Exactly-once

> **Prerequisites:** [Distributed Transactions](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions), [Stream Processing](/synapse/system-design-from-first-principles/building-blocks/stream-processing) | **You'll be able to:** design a client-supplied idempotency-key flow end to end, and explain precisely why *"exactly-once"* means effect-not-delivery.

---

## 🤷 Why Bother?

A user taps **Pay $50**. Your payment service calls the card network, and the charge succeeds. The service starts sending the confirmation back, and right then the response is lost.

Maybe the phone dropped off Wi-Fi, or a load balancer timed out. The user sees a spinner, then an error. What do they do? They tap **Pay $50** again.

Here's the whole difficulty: **the client can't tell *"the request never arrived"* from *"the request succeeded, but the reply got lost."*** From the outside, both look like a timeout.

- If the client gives up, a legitimate payment may be silently dropped.
- If the client retries, it risks charging the customer twice. Yet retrying is the only safe default, because dropping real work is worse.

**You can't wave this away as an edge case.**

It follows directly from the faults in [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time). The network can delay, drop, duplicate, and reorder messages, and you can't tell a very long delay from a loss.

DDIA makes the point with a transaction. A client sends `COMMIT`, then loses its connection before hearing back. Now it can't know whether the transaction committed or aborted <abbr title="[DDIA2 p. 563]">[i]</abbr>.

Retrying an aborted transaction is normally safe. But if the commit succeeded and only the acknowledgment was lost, a retry does the work twice, unless your application removes duplicates <abbr title="[DDIA2 p. 288]">[i]</abbr>.

So retries are mandatory. Any client that gives up on the first timeout will eventually lose real writes. And once retries are mandatory, **duplicates are inevitable.** Idempotency makes them harmless. The second, third, and tenth delivery of *"Pay $50"* all collapse into the single effect the user intended.

---

## 💡 Intuition first

An operation is **idempotent** if doing it many times has the same effect as doing it once. In plain words: *you can retry it for free.* Think of an elevator button. Press it once or five times, and the same elevator comes.

**Some operations are born idempotent:**

- *"Set the thermostat to 20°C."* Send it once or five times, and the thermostat ends at 20°C.
- "Delete key `X`." After the first delete, the key is gone, and deleting a missing key does nothing <abbr title="[DDIA2 p. 528]">[i]</abbr>.
- An HTTP `PUT` that replaces a resource with a specific value. You're stating a final state, not asking for a relative change.

**Others are not, and they're the dangerous ones:**

- *"Add $50 to the balance."* Run it twice, and the balance is $50 too high <abbr title="[DDIA2 p. 528]">[i]</abbr>.
- *"Increment the view counter," "append a row," "send the email," "charge the card."* Each has a cumulative effect, so every duplicate delivery corrupts the result.

DDIA is blunt about the stakes. Processing a message twice is a form of data corruption, like charging a customer twice or incrementing a counter twice <abbr title="[DDIA2 p. 562]">[i]</abbr>.

The engineering move is to take an operation that is *not* naturally idempotent and *make* it so. Every way of doing this is a version of one idea: **give the operation an identity, and remember what you've already done with that identity.**

Say a request carries a unique key, and the server has seen that key before. The server doesn't do the work again. It replays the answer it computed the first time. The second request never reaches the increment. It hits the *"I've seen this already"* check and stops, like a coat-check ticket that has already been redeemed.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The whole lesson in one sentence.** Retries are mandatory, so duplicates are inevitable. You can't prevent the duplicate delivery, so make the *handler* idempotent, and the duplicate has no extra effect.

</div>

---

## ⚙️ How it works

### 🧰 Four ways to make an operation idempotent

**1. Natural idempotency: state the final value, not the change.** The cheapest idempotency comes free when you change the shape of the operation. *"Set balance to $150"* is idempotent; *"add $50"* is not. A `PUT /profile {name: "Ana"}` is idempotent; a `POST` that appends is not.

Wherever you can express an operation as *setting a value* or *deleting a thing* rather than *changing it by an amount*, you get idempotency with no bookkeeping <abbr title="[DDIA2 p. 528]">[i]</abbr>. That's why [API Design](/synapse/system-design-from-first-principles/foundations/api-design) treats `PUT` and `DELETE` as idempotent by contract.

**2. Idempotency keys: the Stripe pattern.** Sometimes the operation really is a cumulative side effect, such as charging a card or placing an order. Then you attach a **unique identifier from the client** to the request:

1. The client generates a fresh key before the *first* attempt. It can be a UUID (a random unique ID) or a hash of the meaningful request fields.
2. It reuses the *same* key on every retry of that same intent.
3. The server keeps a table of keys and looks each one up on arrival.
4. If the server has already processed the key, it skips the work and **replays the stored result**, with the same body and status code.

The card is charged once, and every retry returns the original charge.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Payment service
    participant K as Idempotency store
    participant N as Card network
    C->>S: POST /charge  Idempotency-Key: k-9f3
    S->>K: lookup k-9f3
    K-->>S: not found — reserve k-9f3
    S->>N: charge $50
    N-->>S: charged, id=ch_812
    S->>K: store k-9f3 to result ch_812
    S--xC: 200 OK (response lost in transit)
    Note over C: timeout — client retries same key
    C->>S: POST /charge  Idempotency-Key: k-9f3
    S->>K: lookup k-9f3
    K-->>S: found to result ch_812
    S-->>C: 200 OK (replayed) — no second charge
```

**The *client* must generate the key**, and it must survive across retries. Only the client knows that attempt #2 is *"the same intent"* as attempt #1. If the server made up the ID, every retry would look like a brand-new request. DDIA describes the same scheme: generate a unique request ID (a UUID or a hash of the form fields), carry it through the flow, and pass it to the database, so only one execution happens per ID <abbr title="[DDIA2 p. 564]">[i]</abbr>.

**3. A uniqueness constraint or conditional write.** What if two retries race each other? How does the server enforce *"only once per key"*? It leans on the database. Put a `UNIQUE` constraint on the `request_id` column, and `INSERT` the request row *in the same transaction* as the effect. A duplicate `INSERT` fails and aborts the whole transaction, so the second execution can never commit <abbr title="[DDIA2 p. 564]">[i]</abbr>.

This beats an application-level *"check if it exists, then insert."* That check can itself race under weak isolation (it's the write-skew problem from [Transactions & Isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)). A uniqueness constraint holds even at weak isolation levels <abbr title="[DDIA2 p. 564]">[i]</abbr>.

Stream processing uses the same shape. Keep a table of processed message IDs. In one transaction, check the ID, do the work, and record the ID. A uniqueness constraint stops a racing retry <abbr title="[DDIA2 p. 334]">[i]</abbr>.

**4. Versions and conditional writes.** When the operation *updates* existing state, you can deduplicate by version. There are two common forms:

- The write applies only if the record is still at the version the client read (`UPDATE … WHERE version = 7`).
- You stamp each write with the source message's offset, and skip any offset you've already applied. In DDIA's example, you store the Kafka message offset alongside the database write, so a replayed message is detected and skipped <abbr title="[DDIA2 p. 528]">[i]</abbr>.

This is the compare-and-set idea from [Dealing with Contention](/synapse/system-design-from-first-principles/patterns/dealing-with-contention). Here, it rejects a duplicate instead of a concurrent conflict.

### 🎯 At-least-once delivery + idempotent handler = effectively-once

Now zoom out from a single HTTP call to a whole pipeline: a producer, a broker, and a consumer.

Message brokers give you **at-least-once** delivery. They redeliver until they get an acknowledgment. So a consumer that crashes after processing but before acknowledging will see the message *again*.

A log-based broker does the same on failover. Messages that were processed but not yet covered by the committed offset are processed a second time <abbr title="[DDIA2 p. 498]">[i]</abbr>.

**You don't fight this.** You *pair* it with an idempotent consumer, and together they give you the effect you wanted:

```mermaid
sequenceDiagram
    participant B as Broker (at-least-once)
    participant W as Consumer
    participant D as State + processed-IDs
    B->>W: deliver msg id=42 (increment counter)
    W->>D: seen 42? no — apply, record 42
    D-->>W: committed
    W--xB: ack (lost)
    Note over B: no ack — redeliver
    B->>W: deliver msg id=42 (again)
    W->>D: seen 42? yes — skip
    W->>B: ack
    Note over B,D: message delivered twice, counter incremented once
```

The message was *delivered* twice, and its effect happened *once*. That's what the industry means by *"exactly-once."* DDIA says the name misleads, and that *"effectively-once would be a more descriptive term"* <abbr title="[DDIA2 p. 527]">[i]</abbr>. Records may be *processed* several times, but the visible effect is as if each were processed exactly once <abbr title="[DDIA2 p. 527]">[i]</abbr>.

No magic makes the network deliver a message precisely once. You have at-least-once delivery plus an idempotent handler, and the combination *looks like* exactly-once.

### 🔗 The dedup must be end-to-end, not just at the transport

**This separates a correct design from one that only looks correct.**

It's tempting to think a lower layer already solved the problem:

- **TCP** removes duplicate packets using sequence numbers, but only *within a single TCP connection* <abbr title="[DDIA2 p. 563]">[i]</abbr>. When the client reconnects and retries, that's a new connection, and TCP can't help.
- **A database transaction** protects what's inside *it*, but it can't stop a user from resubmitting a form after a timeout. The browser's `POST` succeeds, the response is lost, and the user hits reload. *"Are you sure you want to submit this form again?"* is exactly this failure. The Post/Redirect/Get trick hides the warning but doesn't help on a timeout <abbr title="[DDIA2 p. 563–564]">[i]</abbr>.

This is the **end-to-end argument** (Saltzer, Reed, and Clark, 1984). Some functions, such as suppressing duplicates, can be implemented completely and correctly only with knowledge held at the *endpoints*: the application on each side.

No layer in between can do it alone <abbr title="[DDIA2 p. 565]">[i]</abbr>. It's like registered mail. The post office can track the envelope, but only the recipient knows whether they've already paid that invoice.

TCP's deduplication and broker-level exactly-once are still useful, because they make problems rarer. They're just *not sufficient* on their own <abbr title="[DDIA2 p. 565–566]">[i]</abbr>.

The complete solution is an identifier that the client generates and that travels, unchanged, all the way to the store that enforces uniqueness <abbr title="[DDIA2 p. 565]">[i]</abbr>. The idempotency key is that identifier. Deduplicate only at the transport, and you've solved the wrong layer.

### 🗝️ Where keys live, how long they're kept, and scoping

An idempotency key is state, so you have to decide where it lives, how long you keep it, and what it covers.

**Where keys live.** Put them in the same transactional store as the effect, so *"record the key"* and *"do the work"* commit together (option 3 above). A separate cache such as Redis is common for a fast first lookup. But the *authoritative* record must commit with the side effect. Otherwise, a crash between *"did the work"* and *"recorded the key"* reopens the window for duplicates.

**What if the effect happens outside your database?** A card charge at an outside processor can't join your transaction. Record the request as *in progress* first, and pass the same idempotency key on to the processor, so its side deduplicates too. Then a retry after a crash is safe at both ends.

**How long you keep them.** Long enough to outlive any retry that could still arrive: client retries, broker redelivery, a human who reloads the page tomorrow. Stripe's classic API keeps idempotency keys for at least 24 hours `[web: stripe.com/docs/api/idempotent_requests]`. After Stripe removes a key, a request that reuses it counts as new. The tension is real. Keep keys forever, and the table grows without limit. Expire them too soon, and a late retry runs again.

**What they cover.** A key means something only within a scope, typically per account and per endpoint. The same key from two different customers must not collide. And reusing a key with a *different* request body should be an error, not a silent replay of the wrong result.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**Definition: idempotency key.** A unique identifier that the *client* generates before the first attempt and reuses unchanged on every retry of that same intent. It lets the server recognize a duplicate and replay the original result instead of running the side effect again.

</div>

---

## ⚖️ Trade-offs

| Technique | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Natural idempotency (PUT / DELETE / set-to-value)** | Free idempotency, no bookkeeping | Only works when the op can be expressed as a final state, not a delta | You control the API shape and the operation is a state assignment |
| **Idempotency key + replay (Stripe pattern)** | Safe retries for genuine side effects; client gets the *same* answer every time | A stored key→result table; storage, TTL, and scoping to manage | Cumulative external effects: payments, orders, "send" actions |
| **Uniqueness constraint / conditional write** | Race-safe dedup enforced by the DB, even under weak isolation | Requires the effect and the ID to share one transaction | You need two concurrent retries to be resolved atomically |
| **Offset / version dedup** | Cheap skip of already-applied updates in a stream | Assumes ordered, deterministic replay; needs per-key state | Stream consumers replaying a log after a crash |

**Idempotency always comes down to "give the work an identity and remember it."**

- Natural idempotency hides the identity in the state itself (the final value).
- Keys make the identity explicit.
- Uniqueness constraints and offsets are how the store *enforces* the remembering.

You choose based on three questions. Do you control the API's shape? Is the effect external? Can concurrent retries race?

---

## 🔢 Numbers that matter

- **A timeout tells you nothing.** After one, the probability that the write succeeded is neither 0 nor 1. No threshold makes *"assume it failed"* safe. So clients retry about as often as requests time out or fail, and every one of those retries is a potential duplicate.
- **Key retention trades storage for safety.** At 10k payments/sec, a 24-hour window means holding ~864M rows of `key → result`. Keep them longer to protect against very late retries; expire them to limit the table. See [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) for sizing a table like this.
- **Deduplication costs one extra lookup on the hot path.** Every write now pays a keyed read (and an insert) against the idempotency store. That's why the first lookup often lives in a cache, while the authoritative record stays transactional.

---

## 🏭 In production

**Stripe** is the best-known implementation. Send an `Idempotency-Key` header on any `POST`, and Stripe stores the first result and replays it for at least 24 hours `[web: stripe.com/docs/api/idempotent_requests]`. A client that retries a charge after a network blip gets the original charge back, not a second one. The [Design a Payment System (Stripe)](/synapse/system-design-from-first-principles/case-studies/stripe-payments) case study builds on this pattern, together with the CDC and outbox techniques in [Event-driven Architecture: CQRS, Outbox & CDC](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc).

**Ad-click aggregation** is the counting version of the same problem. An at-least-once pipeline will deliver some clicks twice, and if you simply `+1` per delivery, your advertisers' bills are wrong. The fix is to deduplicate clicks by a unique event ID before you count them <abbr title="[DDIA2 p. 490, 528]">[i]</abbr>. See [Design an Ad Click Aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator).

**Job schedulers** promise at-least-once execution, so a worker may run the same job twice. A crash after doing the work but before recording success looks identical to a job that never ran. The most robust approach is a job that's harmless to run again, backed by a table of processed IDs when that isn't possible <abbr title="[DDIA2 p. 334]">[i]</abbr>. See [Long-running Tasks](/synapse/system-design-from-first-principles/patterns/long-running-tasks) and [Design a Job Scheduler](/synapse/system-design-from-first-principles/case-studies/job-scheduler).

**Messaging apps like WhatsApp** can use message IDs generated by the client. If a message is sent again after a flaky connection, the receiving side recognizes the ID and doesn't show it twice. See [Design WhatsApp](/synapse/system-design-from-first-principles/case-studies/whatsapp).

**DDIA describes the deeper pattern behind all of these.** Reliable stream processing can preserve *integrity* without distributed transactions. Three things make it work <abbr title="[DDIA2 p. 572–573]">[i]</abbr>:

- Represent each write as a single event, appended atomically.
- Derive every downstream update from it deterministically.
- Pass a **client-generated request ID through every level**, so duplicates are caught end to end.

It's the same toolkit as [Multi-step Processes & Sagas](/synapse/system-design-from-first-principles/patterns/multi-step-processes-and-sagas), where each step must be safe to retry for the saga to make progress.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **"We use a queue with exactly-once delivery, so we're safe" is a red flag.** Exactly-once *delivery* over an unreliable network doesn't exist, because the network can always duplicate or drop. A broker that claims "exactly-once" gets there with retries plus deduplication or transactions behind the scenes <abbr title="[DDIA2 p. 527]">[i]</abbr>.

"TCP already deduplicates, so retries are fine" is equally wrong. TCP's protection lives inside one connection and disappears when the client reconnects to retry <abbr title="[DDIA2 p. 563]">[i]</abbr>.

The correct sentence is: "at-least-once delivery **plus an idempotent handler keyed on a client-supplied ID**, checked at the store. That gives us exactly-once *effect*."

</div>

Three more trip people up:

- **A key protects one intent, not the user's wallet.** Suppose the *client* generates a **new** key for each button press. A double-tap then produces two keys. The server sees two separate intents and charges twice. Protecting against a deliberate or accidental double submission is a different job: disable the button, or issue one token per form.
- **Recording the key and doing the work must be atomic.** Charge the card, crash before writing the key, and the retry charges again. Commit the key and the effect together, in one transaction with a uniqueness constraint <abbr title="[DDIA2 p. 334]">[i]</abbr>. If the effect is external, pass the key along so the other side deduplicates.
- **Idempotent replay has assumptions.** Offset-based deduplication relies on the same messages replaying in the same order, on deterministic processing, and on no *other* node updating the same value at the same time. On failover, you may also need a fencing token to block a node that only seemed dead <abbr title="[DDIA2 p. 528]">[i]</abbr>. *"Just make it idempotent"* quietly assumes all of that, so say it out loud.

---

## ✅ Check yourself

```quiz
{"prompt": "A mobile client charges a card. On the FIRST attempt it generates Idempotency-Key A; the response times out, so on retry it generates a NEW key, B, for the same charge. What happens?", "options": ["The server replays the first result — one charge", "The server sees two distinct keys and charges the card twice", "The retry is rejected because B is newer than A", "TCP deduplicates the second request automatically"], "answer": "The server sees two distinct keys and charges the card twice"}
```

```quiz
{"prompt": "A candidate says: 'I'll use a message broker with exactly-once delivery, so duplicates are impossible.' What's the most accurate correction?", "options": ["Correct — modern brokers guarantee each message is delivered exactly once over the network", "Exactly-once DELIVERY is impossible over an unreliable network; you get at-least-once delivery plus an idempotent handler, which yields exactly-once EFFECT", "Brokers give at-most-once, so you'll actually lose messages", "It's fine as long as the broker uses TCP, which deduplicates packets"], "answer": "Exactly-once DELIVERY is impossible over an unreliable network; you get at-least-once delivery plus an idempotent handler, which yields exactly-once EFFECT"}
```

```quiz
{"prompt": "Why is deduplicating at the TCP layer (packet sequence numbers) insufficient to prevent a double charge from a retried payment?", "options": ["TCP sequence numbers aren't unique enough", "TCP dedup only works within a single connection; a client retry opens a new connection, so the duplicate is invisible to TCP — dedup must be end-to-end", "TCP doesn't guarantee ordering", "Because TCP is slower than UDP for payments"], "answer": "TCP dedup only works within a single connection; a client retry opens a new connection, so the duplicate is invisible to TCP — dedup must be end-to-end"}
```

```quiz
{"prompt": "Which of these operations is naturally idempotent, requiring no dedup bookkeeping to be retry-safe?", "options": ["POST that appends a comment to a thread", "UPDATE balance SET balance = balance + 50", "PUT /thermostat {target: 20} (set the value)", "INCR page_views in Redis"], "answer": "PUT /thermostat {target: 20} (set the value)"}
```

<details>
<summary>Walk through why retries are mandatory in the first place — why can't the client just treat a timeout as "it failed" and give up?</summary>

Because a timeout is ambiguous. It happens when the request never arrived, *and* when the request succeeded but the response was lost <abbr title="[DDIA2 p. 563]">[i]</abbr>.

- **Treat every timeout as failure and give up,** and you abandon work that never arrived. You also report failure for writes that actually succeeded.
- **Treat every timeout as "maybe" and retry,** and you risk duplicates.

Dropping real work is worse than a duplicate you've made harmless, so retrying is the only safe default. That's why the *handler* must be idempotent <abbr title="[DDIA2 p. 288]">[i]</abbr>.
</details>

<details>
<summary>Sketch the end-to-end idempotency-key flow for a payment, and say exactly which store enforces "only once."</summary>

1. The client generates a UUID before the first attempt. It sends the UUID as an `Idempotency-Key` header and reuses the *same* key on every retry.
2. The payment service opens a database transaction, `INSERT`s a row into a `requests` table with a `UNIQUE(request_id)` constraint, records the payment, and commits. The key and the effect are atomic.
3. If an outside processor makes the charge, the service passes the same key along, so the processor deduplicates too.
4. On a retry, the service finds the key and replays the stored result. If two retries race, the duplicate `INSERT` violates the constraint and aborts <abbr title="[DDIA2 p. 564, 334]">[i]</abbr>.

The *database's uniqueness constraint* enforces once-only. It holds under weak isolation, even when two retries race; an application-level check-then-insert would not <abbr title="[DDIA2 p. 564]">[i]</abbr>. The key travels end to end, and you don't trust any layer in between (TCP, the broker) to deduplicate.
</details>

---

## 🔬 PoC — Proof of concepts

*"Exactly-once"* is a lie you make true with idempotency and deduplication. Read how the pros phrase it:

- [Stripe — idempotent requests](https://docs.stripe.com/api/idempotent_requests) — the canonical
  idempotency-key API: send a key, and a retried POST returns the first result instead of charging
  twice. This is the pattern in production form.
- [You Cannot Have Exactly-Once Delivery](https://bravenewgeek.com/you-cannot-have-exactly-once-delivery/)
  — Tyler Treat on why the network can only offer at-least-once, so *processing* must be idempotent;
  the theory behind the key.
- [Apache Kafka](https://github.com/apache/kafka) — its transactions and idempotent producer are the
  most-studied real implementation of *"effectively once"*; read the design to see the dedup machinery.

---

## 📚 Sources


- DDIA2 ch. 8 pp. 288, 329–330, 334 (exactly-once message processing, idempotent dedup by message-ID, retry ambiguity).
- DDIA2 ch. 12 pp. 498, 527–528 (at-least-once redelivery, effectively-once, idempotence, offset-tagged writes).
- DDIA2 ch. 13 pp. 562–565, 572–573 (end-to-end argument, request IDs, uniqueness constraints, TCP dedup scope).
- [web: stripe.com/docs/api/idempotent_requests] (keys are kept for at least 24 hours).
- · Cross-links: [Distributed Transactions](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions), [Stream Processing](/synapse/system-design-from-first-principles/building-blocks/stream-processing), [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time), [Transactions & Isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation), [Dealing with Contention](/synapse/system-design-from-first-principles/patterns/dealing-with-contention), [Multi-step Processes & Sagas](/synapse/system-design-from-first-principles/patterns/multi-step-processes-and-sagas), [Event-driven Architecture: CQRS, Outbox & CDC](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc), [Design a Payment System (Stripe)](/synapse/system-design-from-first-principles/case-studies/stripe-payments), [Design an Ad Click Aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator), [Design a Job Scheduler](/synapse/system-design-from-first-principles/case-studies/job-scheduler), [Design WhatsApp](/synapse/system-design-from-first-principles/case-studies/whatsapp).
