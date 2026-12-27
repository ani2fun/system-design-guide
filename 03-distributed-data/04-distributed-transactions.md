---
title: "Distributed Transactions"
summary: "What it takes to make a transaction span machines — two-phase commit step by step, the in-doubt blocking problem, XA, and why the industry mostly routes around 2PC with idempotency and sagas."
essential: true
---

# 🤝 Distributed Transactions

> **Prerequisites:** [Transactions & Isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation), [Replication](/synapse/system-design-from-first-principles/distributed-data/replication) | **You'll be able to:** trace two-phase commit prepare→commit and name the exact *"points of no return"*; explain why a crashed coordinator strands participants in-doubt holding locks; and decide when 2PC is acceptable versus reaching for idempotency, the outbox, or a saga.

---

## 🤷 Why Bother?

On a single node, *"commit"* is a physical event you can point at. The storage engine writes your data durably to the write-ahead log, then appends a **commit record**. The deciding moment is when the disk finishes writing that record <abbr title="[p. 323]">[i]</abbr>:

- **Before it,** a crash aborts the transaction and discards the writes.
- **After it,** the transaction is committed and its effects are permanent.

The outcome is all-or-nothing because the decision lives in exactly one place: one disk controller on one machine.

**Now split the write across two machines.**

An order goes to the `orders` database, and the matching payment goes to the `payments` database. You want both or neither. An order with no payment is free product; a payment with no order is theft.

The obvious approach is to send each machine its own commit request. It doesn't work, because one can succeed while the other fails <abbr title="[p. 323]">[i]</abbr>.

A constraint fires on `payments`. The network drops the request to `orders`. Or a node crashes after committing but before you hear back.

Worse, once one node has committed, you **cannot take it back**. Under read-committed-or-stronger isolation, other transactions can already see that data, so there is no *"undo"* <abbr title="[p. 323–324]">[i]</abbr>.

This is the **atomic commitment problem**: getting every participant to agree on a single outcome, where all commit or all abort, and never a mixture <abbr title="[p. 324]">[i]</abbr>. It is genuinely hard. That's the first reason to be suspicious of any design that casually reaches for a transaction spanning machines.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**Definition.** A **distributed transaction** touches more than one node. It may span several shards, or a global secondary index whose entry lives on a different node from the row it points at. Concurrency control (2PL, serial execution, distributed conflict checkers) carries over to many nodes fairly directly. The genuinely new problem is atomicity <abbr title="[p. 323]">[i]</abbr>.

</div>

---

## 💡 Intuition first

Picture a wedding. The officiant asks each partner, separately, *"do you take this person?"* Crucially, they ask *both before declaring anyone married*. If either says no, nobody is married and everyone goes home. Only once **both** have said *"I do"* does the officiant pronounce them married. After that, neither can walk it back.

**That is exactly two-phase commit (2PC).**

1. **Prepare.** A **coordinator** (the officiant) asks every **participant** (each partner), *"can you commit?"*, and collects the answers.
2. **Commit.** Only if everyone says yes does the coordinator tell everyone *"commit."*

The magic is entirely in the ordering. Nobody may commit on their own during the questioning. And once a participant has said *"I do,"* it has given up the right to change its mind <abbr title="[p. 326]">[i]</abbr>.

**The wedding also shows where the protocol breaks, and that break is the whole lesson.**

What if the officiant collects two "I do"s and then collapses before pronouncing anything? The two partners are standing at the altar. Each has given a binding promise, and neither knows whether they are married.

They can't decide for themselves. If one guesses *"married"* and the other guesses *"not married,"* you get the split outcome the whole ceremony existed to prevent. All they can do is **wait** for the officiant to wake up. In a database, that waiting happens with locks held the entire time. It's the flaw that pushes most of the industry to avoid 2PC whenever it can.

---

## ⚙️ How it works

### 🎭 The cast: coordinator and participants

2PC introduces a **coordinator**, also called a transaction manager. It is often not a separate server but a library running inside your application process.

Narayana, JOTM, and MSDTC are real examples <abbr title="[p. 325]">[i]</abbr>. The database nodes doing the actual work are the **participants**. Here is the flow in DDIA's precise form <abbr title="[p. 326]">[i]</abbr>:

1. The application asks the coordinator for a **globally unique transaction ID**.
2. The application runs an ordinary single-node transaction on each participant and tags each with that global ID. If anything fails here, nothing is committed yet, so it's safe to abort.
3. When the app is ready to commit, the coordinator sends a **prepare** request to every participant, tagged with the global ID (phase 1).
4. On receiving prepare, each participant must make sure it can commit **under all circumstances**. It writes all the transaction's data to disk and checks every constraint and conflict. By replying **"yes,"** it **surrenders the right to abort**, but it has not committed yet <abbr title="[p. 326]">[i]</abbr>.
5. Once the coordinator has all the responses, it makes a definitive decision. It commits if every vote was yes, and aborts if any vote was no or timed out. Then it **writes that decision to its own on-disk log**. This is the **commit point** <abbr title="[p. 326]">[i]</abbr>.
6. The coordinator sends the decision to every participant (phase 2) and **retries forever** until each one acknowledges <abbr title="[p. 326]">[i]</abbr>.

Here is the happy path end to end:

```mermaid
sequenceDiagram
    participant App as App / Coordinator
    participant DB1 as Participant A (orders)
    participant DB2 as Participant B (payments)
    Note over App: Phase 1 — Prepare
    App->>DB1: prepare (txid 42)
    App->>DB2: prepare (txid 42)
    DB1->>DB1: write all data to disk,<br/>check constraints
    DB2->>DB2: write all data to disk,<br/>check constraints
    DB1-->>App: YES (surrender right to abort)
    DB2-->>App: YES (surrender right to abort)
    Note over App: Coordinator logs COMMIT<br/>= the commit point (no return)
    Note over App: Phase 2 — Commit
    App->>DB1: commit (txid 42)
    App->>DB2: commit (txid 42)
    DB1-->>App: ack
    DB2-->>App: ack
    Note over DB1,DB2: Locks held from prepare<br/>until commit ack
```

### 🚦 The two points of no return

What makes 2PC atomic is a pair of irreversible commitments. Interviewers probe exactly here, so name them precisely:

- **A participant's *"yes"* vote.** Once a participant votes yes, it can no longer refuse to commit. Even if it crashes and restarts, it must honor that yes. It has promised to commit *if asked*, whatever happens.
- **The coordinator's logged decision.** Once the coordinator has written *"commit"* to its log, that decision is irrevocable. Even if it crashes immediately afterward, it reads the log on restart and drives the commit to completion.

On a single node, both of these are one event: writing the commit record to disk <abbr title="[p. 326–327]">[i]</abbr>. 2PC splits that one event into two separate promises across machines, arranged so that the *combination* is still all-or-nothing.

Notice the asymmetry. A participant that has voted yes is trusting the coordinator to eventually tell it the outcome. That trust is the weak spot.

### 💀 When the coordinator crashes: the in-doubt problem

**Take a participant that has voted yes and is waiting.**

The coordinator crashes before phase 2 reaches it. The participant is now **in doubt** (or *uncertain*), and neither move is safe <abbr title="[p. 327]">[i]</abbr>:

- **Aborting on its own is unsafe.** The coordinator may have decided to commit and told another participant, which has already committed.
- **Committing on its own is unsafe too.** The coordinator may have decided to abort.

Guessing wrong breaks atomicity, the exact thing 2PC exists to protect. So it can only **wait**, holding its locks.

```mermaid
sequenceDiagram
    participant App as App / Coordinator
    participant DB1 as Participant A
    participant DB2 as Participant B
    App->>DB1: prepare (txid 77)
    App->>DB2: prepare (txid 77)
    DB1-->>App: YES
    DB2-->>App: YES
    Note over DB1,DB2: both voted YES —<br/>locks now held
    App-->>App: logs COMMIT, then CRASHES<br/>before sending phase 2
    Note over DB1,DB2: IN DOUBT: voted yes,<br/>never heard the outcome
    DB1->>DB1: cannot commit or abort alone<br/>— keeps holding locks
    DB2->>DB2: cannot commit or abort alone<br/>— keeps holding locks
    Note over App,DB2: other transactions on these rows block<br/>until the coordinator restarts and reads its log
```

Could the participants just talk to each other? No. Negotiation between participants is explicitly **not** part of 2PC <abbr title="[p. 327]">[i]</abbr>, and it doesn't help anyway. Even if A and B compare notes, neither knows what the coordinator decided, or whether a third participant already acted on it.

The **only** way to finish is for the coordinator to recover. On restart it reads its log. It drives any transaction with a logged commit decision to commit, and it aborts any without one. In this sense, the whole protocol's commit point comes down to a single-node atomic commit on the coordinator's disk <abbr title="[p. 327]">[i]</abbr>.

**This is also why the coordinator's log is as precious as the databases themselves** <abbr title="[p. 327–328]">[i]</abbr>.

- **If the coordinator's disk is lost,** nobody can resolve the in-doubt transactions without a human.
- **If only the *recent end* of the log is lost,** the result is subtly worse. The coordinator may wrongly abort transactions it had actually committed, which silently violates atomicity.

**A natural question: can't we design a commit protocol that doesn't block?**

**Three-phase commit (3PC)** tries. It inserts an extra *"pre-commit"* round so participants can finish without the coordinator. But it only works if you assume a limit on network delay and response times. In the real world, network delays are unbounded and processes pause arbitrarily (see [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time)), so 3PC cannot guarantee atomicity <abbr title="[p. 328]">[i]</abbr>.

The practical fix is different. Replace the single fragile coordinator with a replicated one, backed by a [consensus](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination) protocol, so the coordinator itself survives crashes.

### 🔌 XA and heterogeneous transactions

What if the two systems aren't even the same database? One might be a PostgreSQL table and the other a message broker. That is a **heterogeneous** distributed transaction, and the standard for it is **XA** (X/Open eXtended Architecture), introduced in 1991 <abbr title="[p. 330]">[i]</abbr>.

XA is not a network protocol. It is a **C API** for talking to a transaction coordinator, exposed in Java as JTA over JDBC and JMS drivers. Support is broad: PostgreSQL, MySQL, Db2, SQL Server, Oracle, and brokers like ActiveMQ and IBM MQ <abbr title="[p. 330]">[i]</abbr>.

The classic use is **exactly-once message processing**. You want to commit two things atomically: the broker's acknowledgment of a message, *and* the database writes that the message triggered. If either fails, both abort, and the broker safely redelivers <abbr title="[p. 329–330]">[i]</abbr>.

It works only if every affected system speaks the same atomic-commit protocol. An email server with no 2PC support could still send the email twice on a retry, because it never took part in the transaction <abbr title="[p. 330]">[i]</abbr>.

**XA turns your application server into a weak point.** The coordinator is usually a **library inside the application process**, and it keeps its commit/abort log on that server's local disk <abbr title="[p. 330–331]">[i]</abbr>. If the process or machine dies, participants that have prepared but not committed are stuck in doubt. Someone must restart *that specific server* to recover them. The databases can't contact the coordinator directly, because all communication flows through the client library <abbr title="[p. 331]">[i]</abbr>. Its local log is now as critical as the databases.

### 🏠 Why database-internal distributed transactions are less bad

DDIA is careful to separate two things people conflate <abbr title="[p. 329]">[i]</abbr>:

- **Database-internal** distributed transactions. Every participating node runs the *same* database software (CockroachDB, TiDB, Spanner, FoundationDB, YugabyteDB; Kafka too). Many of these use 2PC internally for atomicity across shards <abbr title="[p. 333]">[i]</abbr>.
- **Heterogeneous** ones. The participants are different technologies or vendors, or aren't databases at all. This is XA territory, and it is far harder.

Internal distributed transactions escape XA's worst traps, because they aren't limited to features that every vendor shares <abbr title="[p. 333]">[i]</abbr>. They can:

- replicate the coordinator with automatic failover, so a crash doesn't strand anyone;
- let the coordinator and shards communicate **directly**, with no application code in between;
- replicate the participating shards, which reduces aborts caused by faults;
- couple atomic commit with real distributed concurrency control, which supports deadlock detection and consistent reads across shards <abbr title="[p. 333]">[i]</abbr>.

Consensus algorithms typically back both the coordinator and the shards, and fail over automatically. This is exactly how NewSQL systems deliver strong ACID guarantees at scale <abbr title="[p. 333]">[i]</abbr>. See [Sharding & Consistent Hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing) for how the data gets split in the first place.

### 🧭 The honest modern answer: route around 2PC

**Here is the part interviewers actually want to hear.**

**You do not need distributed transactions for exactly-once semantics.** You can do it with just the database, by keeping a table of processed message IDs <abbr title="[p. 334]">[i]</abbr>. When a message arrives:

1. Begin an ordinary single-node database transaction.
2. Check whether the message's ID is already in the table. If so, acknowledge the message to the broker and drop it.
3. If not, insert the ID and do the processing, with all writes in the *same* transaction.
4. Commit.
5. Acknowledge the message to the broker.

A nightclub uses the same trick with hand stamps. If your hand is already stamped, you've been processed, and nobody charges you twice.

Recording the ID makes the processing **idempotent**, so retries can't duplicate side effects. Kafka Streams uses the same idea for exactly-once <abbr title="[p. 334]">[i]</abbr>. Walk through the crash cases, and it holds up <abbr title="[p. 334]">[i]</abbr>:

- **Crash before commit** → the transaction aborts, and the broker redelivers.
- **Crash after commit, before the acknowledgment** → the redelivery sees the ID and drops the message.
- **Crash after the acknowledgment** → a harmless leftover ID.
- **A retry races in before the original aborts** → a **uniqueness constraint** on the message-ID table stops it.

There's no coordinator, no in-doubt window, and no lock across systems.

Two dominant patterns build on this idea. Each gets its own lesson later, but in brief:

**The outbox pattern.** You don't write to the database *and* publish to a broker in one distributed transaction. Instead, you write the event into an `outbox` table in the *same* local transaction as your business data. A separate relay reads the outbox and publishes to the broker, retrying idempotently. One local commit replaces the fragile 2PC. It's like an office out-tray: you put the letter there when you finish the paperwork, and the mail person makes sure it goes out.

**The saga pattern.** For a workflow spanning several services (create order → charge payment → reserve stock), each step is its own **local** transaction. Each step also has a **compensating action** (refund, cancel) that undoes its effect if a later step fails. There is no global lock and no in-doubt window. The trade-off is that a saga is not isolated. Others can see the intermediate states, so you design for that.

```mermaid
flowchart TB
    subgraph TPC["2PC — atomic, synchronous"]
        direction TB
        C[Coordinator] -->|prepare| P1[Order DB]
        C -->|prepare| P2[Payment DB]
        P1 -.->|locks held<br/>while in doubt| C
        P2 -.->|locks held<br/>while in doubt| C
    end
    subgraph SAGA["Saga / Outbox — no global lock"]
        direction TB
        S1[Create order] -->|local txn + event| S2[Charge payment]
        S2 -->|local txn + event| S3[Reserve stock]
        S3 -. failure .-> Comp[Run compensating actions:<br/>refund, cancel order]
    end
    TPC ~~~ SAGA
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
    class C,S1,S2,S3 svc;
    class P1,P2 data;
    class Comp async;
```

---

## ⚖️ Trade-offs

| Approach | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **2PC across heterogeneous systems (XA)** | True atomic commit across different technologies | In-doubt blocking, coordinator as SPOF, extra `fsync`s + round trips, no cross-system deadlock detection, no SSI <abbr title="[p. 332–333]">[i]</abbr> | Almost never in new designs; legacy enterprise integration |
| **Database-internal 2PC (NewSQL)** | Strong ACID across shards, automatic coordinator failover | Cross-shard commit is slower than single-shard; you buy into one vendor's stack | Cross-shard invariants that truly must be atomic (Spanner, CockroachDB) |
| **Idempotency + message-ID dedup** | Exactly-once effects with only local transactions | You must design idempotent operations and store dedup keys | Consuming a message stream, processing payments/webhooks |
| **Outbox pattern** | Atomic "update DB + emit event" via one local commit | Eventual (not instant) delivery; a relay to operate | Reliably publishing events after a DB write |
| **Saga** | Multi-service workflows without global locks | No isolation — intermediate states visible; you write compensations | Long-running business processes across service boundaries |

People blame distributed transactions for operational pain and poor performance, which is why many cloud services decline to implement XA at all <abbr title="[p. 328–329]">[i]</abbr>. The default has shifted from *"make the commit atomic"* to *"make the operation idempotent and let it retry."*

---

## 🔢 Numbers that matter

- **Extra durability cost.** Each participant in a distributed transaction pays for extra `fsync`s for crash recovery and extra network round trips, beyond a single-node commit <abbr title="[p. 328–329]">[i]</abbr>. That's the concrete reason 2PC is slower, not just riskier.
- **In-doubt window = coordinator recovery time.** Locks are held for as long as the coordinator is down. If it takes 20 minutes to restart, those locks are held for 20 minutes. If its log is lost, they're held **forever**, until an administrator intervenes <abbr title="[p. 331]">[i]</abbr>. The protocol itself sets no limit.
- **Cross-shard commit is far slower than single-shard.** VoltDB reports on the order of **~1,000 cross-shard writes/second**. That's orders of magnitude below single-shard throughput, and adding machines doesn't improve it <abbr title="[p. 312–313]">[i]</abbr>. Budget for this cost in [estimation](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).
- **XA vintage.** The standard dates to **1991** <abbr title="[p. 330]">[i]</abbr>. Treat *"we'll just use XA"* as a sign of enterprise legacy, not a modern default.

---

## 🏭 In production

**Real systems overwhelmingly avoid heterogeneous 2PC.**

Payment platforms like [Stripe](/synapse/system-design-from-first-principles/case-studies/stripe-payments) are built around **idempotency keys**. The client attaches a unique key to a charge request, and the server records it.

A retried request returns the original result instead of charging twice. It's the message-ID pattern applied to payments, and it's the same mechanism DDIA describes for exactly-once <abbr title="[p. 334]">[i]</abbr>. This is why you can safely retry a payment call whose response got lost.

**Event-driven systems reach for the outbox pattern** rather than trying to write to a database and a broker atomically. Debezium-style change data capture and Kafka Connect popularized reading a database's log or outbox and republishing reliably, which sidesteps XA entirely.

**When teams *do* need atomicity across partitions, they buy it inside a single system.** **Google Spanner** and **CockroachDB** run 2PC internally. Their coordinator and shards are replicated through consensus, so a crash fails over automatically instead of stranding locks <abbr title="[p. 333]">[i]</abbr>. That is the crucial distinction:

- 2PC is **acceptable** when the coordinator is fault-tolerant and lives *inside* one well-engineered database.
- 2PC is **dangerous** when the coordinator is a library on one app server, bridging unrelated systems.

**Multi-step business workflows are typically modeled as sagas.** Examples are an [Uber](/synapse/system-design-from-first-principles/case-studies/uber) trip that touches pricing, dispatch, and payments, or a [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster) booking that reserves a seat and then charges a card. If the charge fails, a compensating action releases the seat. Nobody can hold distributed locks across a workflow that moves at human speed.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **2PC holds locks across the entire in-doubt window.** A participant that voted yes keeps its exclusive locks until it hears the outcome (and, under serializable 2PL, its shared locks too). If the coordinator is slow to restart, those rows stay blocked for other transactions the whole time. If the coordinator's log is lost, they can be blocked *indefinitely* <abbr title="[p. 331]">[i]</abbr>.

A distributed transaction is not a free upgrade of a local one. It turns a coordinator outage into an availability outage for the whole application.

</div>

- **2PC is not 2PL.** They share *"two-phase"* and nothing else. **2PL** (two-phase locking) provides *serializable isolation on one node*; **2PC** provides *atomic commit across nodes* <abbr title="[p. 313]">[i]</abbr>. An interviewer who hears you blur them will dig.
- **"Heuristic decisions" are a euphemism.** Many XA implementations let an operator force an in-doubt participant to commit or abort on its own. DDIA is blunt: *"heuristic here is a euphemism for probably breaking atomicity"* <abbr title="[p. 332]">[i]</abbr>. It exists only as an escape hatch in a catastrophe, never for routine use.
- **Orphaned in-doubt transactions really happen.** A lost or corrupted coordinator log, or a software bug, can leave in-doubt transactions that survive database restarts. (A correct 2PC *must* preserve their locks across restarts.) An administrator then has to reconcile each participant by hand, usually under stress in the middle of an outage <abbr title="[p. 331–332]">[i]</abbr>.
- **Exactly-once needs idempotency, not necessarily 2PC.** The strongest answer to *"how do you process each message exactly once?"* is not *"distributed transaction."* It is *"make the consumer idempotent with a dedup key and a uniqueness constraint, so retries are safe"* <abbr title="[p. 334]">[i]</abbr>. Reach for 2PC only when you genuinely cannot make the operation idempotent.
- **The coordinator is a single point of failure unless it's replicated.** Under XA, the coordinator and the app code fail together. Even replicating the coordinator doesn't fully help, because XA gives it no way to reach participants except through the app <abbr title="[p. 332–333]">[i]</abbr>. This is the biggest reason internal, consensus-backed distributed transactions are *"less bad"* than XA.

---

## ✅ Check yourself

```quiz
{"prompt": "In a 2PC transaction, a participant has replied YES to the prepare request. The coordinator then crashes before sending phase 2. What must the participant do?", "options": ["Commit the transaction, since it already agreed", "Abort the transaction to release its locks quickly", "Wait for the coordinator to recover, holding its locks", "Ask the other participants what they decided and follow the majority"], "answer": "Wait for the coordinator to recover, holding its locks"}
```

```quiz
{"prompt": "What is the 'commit point' in two-phase commit — the moment after which the outcome is irrevocable?", "options": ["When the first participant replies YES to prepare", "When the coordinator writes its commit decision to its own on-disk log", "When the last participant acknowledges the phase-2 commit", "When the application requests the global transaction ID"], "answer": "When the coordinator writes its commit decision to its own on-disk log"}
```

```quiz
{"prompt": "A team needs each payment webhook processed exactly once despite retries. Which approach best matches how production systems actually do this?", "options": ["Wrap the broker ack and the DB write in an XA distributed transaction", "Store a processed-message ID with a uniqueness constraint and make processing idempotent", "Use three-phase commit so no coordinator is needed", "Disable retries so a message is never delivered twice"], "answer": "Store a processed-message ID with a uniqueness constraint and make processing idempotent"}
```

```quiz
{"prompt": "Why are database-internal distributed transactions (e.g. Spanner, CockroachDB) considered 'less bad' than heterogeneous XA transactions?", "options": ["They avoid two-phase commit entirely", "They never hold locks", "They can replicate the coordinator with automatic failover and let it talk to shards directly, without app-code intermediaries", "They run on a single node so atomicity is trivial"], "answer": "They can replicate the coordinator with automatic failover and let it talk to shards directly, without app-code intermediaries"}
```

<details>
<summary>Two participants have both voted YES and are in doubt because the coordinator crashed. Why can't they just talk to each other to resolve the outcome, and what actually resolves it?</summary>

Negotiation between participants is not part of 2PC, and it wouldn't help even if it were. Neither participant knows what decision the coordinator wrote to its log, and a *third* participant might already have committed based on that decision. Guessing risks a split outcome, exactly what 2PC exists to prevent.

The only safe resolution is coordinator recovery. On restart, it reads its log. It drives any transaction with a logged commit to commit, and any without a commit record to abort <abbr title="[p. 327]">[i]</abbr>. That is why the coordinator's log is as critical as the databases themselves.

</details>

<details>
<summary>Your service must "update the orders table and publish an order-created event to Kafka." Why is an outbox usually preferable to a distributed transaction across Postgres and Kafka?</summary>

**What the distributed transaction costs you.** An XA transaction across the two introduces an in-doubt window with locks held. It also makes your app process a single point of failure, and its local coordinator log becomes as critical as both systems <abbr title="[p. 330–331]">[i]</abbr>.

**What the outbox does instead.** You write the event row into an `outbox` table in the *same local Postgres transaction* as the order. The two commit atomically with no coordination between systems. A separate relay then reads the outbox and publishes to Kafka, retrying idempotently.

You trade instant delivery for eventual delivery. In return, you eliminate the entire class of distributed-commit failures.

</details>

---

## 🔬 PoC — Proof of concepts

How the industry actually coordinates a transaction across services, and the school of thought that
says don't:

- [Spanner: Google's Globally-Distributed Database](https://research.google/pubs/spanner-googles-globally-distributed-database-2/)
  — externally consistent distributed transactions at global scale, paid for with TrueTime; the
  strong-consistency end of the spectrum.
- [Apache Seata](https://github.com/apache/incubator-seata) — a production framework implementing AT,
  TCC and Saga modes, so you can read what two-phase commit and compensation look like in code.
- [Saga pattern](https://microservices.io/patterns/data/saga.html) — Chris Richardson's canonical
  write-up of the alternative: a sequence of local transactions with compensations, and the isolation
  you give up to get it.

---

## 📚 Sources

- DDIA2 ch. 8 pp. 323–324 (single-node commit; the atomic commitment problem; why independent commits are unsafe)
- DDIA2 ch. 8 pp. 324–328 (two-phase commit mechanics; coordinator & participants; the two points of no return; in-doubt; coordinator recovery; 3PC)
- DDIA2 ch. 8 pp. 328–333 (distributed transactions in practice; XA; holding locks while in doubt; heuristic decisions; orphaned in-doubt txns; internal vs heterogeneous)
- DDIA2 ch. 8 pp. 333–334 (database-internal distributed transactions; consensus-backed coordinators; exactly-once via idempotent message-ID dedup)
- DDIA2 ch. 8 pp. 312–313 (cross-shard write throughput cost, VoltDB figure)
- DDIA2 ch. 8 p. 313 (2PL ≠ 2PC)
