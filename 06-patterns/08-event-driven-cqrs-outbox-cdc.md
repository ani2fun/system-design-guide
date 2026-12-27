---
title: "Event-driven: CQRS, Outbox & CDC"
summary: "Build systems around a stream of events instead of synchronous calls — event sourcing, CQRS read models, and the dual-write hazard fixed by outbox or CDC."
essential: true
---

# 🔔 Event-driven: CQRS, Outbox & CDC

> **Prerequisites:** [Stream Processing](/synapse/system-design-from-first-principles/building-blocks/stream-processing), [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers) | **You'll be able to:** (1) explain how event-driven systems decouple services and derive read models from an event log; (2) spot the dual-write hazard that silently loses or fabricates events; (3) choose between the outbox pattern and change data capture to emit events atomically.

---

## 🤷 Why Bother?

Two systems must agree on what just happened, and there is no safe moment to tell them both.

A customer places an order. Your service writes the order row to its database. Then it publishes an `OrderPlaced` event, so the warehouse can pick the goods, the email service can send a receipt, and analytics can count the sale. That's two operations, a database commit and a message publish, and they aren't one atomic act. So what happens if the process crashes *between* them?

- **Commit first, then crash:** the order exists, but the warehouse, email, and analytics never hear about it. That's a **lost event**.
- **Publish first, then crash:** an `OrderPlaced` event races through your system for an order that was never saved. That's a **phantom event**, and it's worse.

Either way, nothing raises an error. After a lost event, the order looks fine in the database. The bug surfaces days later as an unshipped package, or a revenue number that doesn't add up.

**This is the dual-write problem, and a whole family of patterns exists because of it.**

Why not skip events and have the order service call the warehouse, the mailer, and analytics directly over HTTP? Then you trade the dual-write hazard for tight coupling. A slow mailer stalls checkout, and any downstream outage takes the whole flow down.

Event-driven architecture, event sourcing, CQRS, the outbox pattern, and change data capture all answer one question. **How do you reliably turn one thing that happened into a stream of facts that many independent systems can consume, without losing events, inventing them, or tying everyone together?**

---

## 💡 Intuition first

Start with one idea: **an event is a fact about something that already happened, written down once and never changed.** *"Seat 14C was booked." "Item X was removed from the cart." "Payment of $30 was captured."* Events are in the past tense, immutable, and self-contained.

Now the trick. Instead of storing *current state* and changing it in place, you store the *sequence of events* and treat that log as the single source of truth. You don't keep current state; you **compute** it by replaying the events from the beginning:

```
state = fold(events)   # apply each event in order to an accumulator
```

(A *fold* combines a list into one value, one item at a time. Summing a column of numbers is a fold.)

Your bank balance works this way. It's the sum of every credit and debit ever applied to your account. The available seats in a theater are the capacity, minus every booking, plus every cancellation.

The [Data Models](/synapse/system-design-from-first-principles/data-foundations/data-models) lesson introduced this as **event sourcing**. A collaborative editor like [Google Docs](/synapse/system-design-from-first-principles/case-studies/google-docs) has the same shape. The document is the result of every editing operation, not a file you overwrite.

**Once the log is the source of truth, a second idea comes free.**

If you can build *one* view by replaying events, you can build *many*. A booking dashboard, a search index, a per-user cache, and a badge printer can each replay the same log and shape it for how they'll read it. You stop asking *"how do I store this data?"* and start asking *"which events happened, and what views do I want from them?"*

That shift is the heart of everything below: emit events, then build views from them. Three hard problems follow from taking it seriously. You have to decouple services, split reads from writes, and get the events out of the database safely.

---

## ⚙️ How it works

### 📢 Event-driven architecture: react, don't call

In a request/response system, service A knows about service B. It calls B's API and waits. In an **event-driven** system, A doesn't know who cares. It writes an event to a durable log, such as Kafka or Kinesis (see [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers)), and moves on.

B, C, and D each subscribe and react on their own schedule. It's the difference between phoning three colleagues and posting a note on the team board.

**The payoff is loose coupling, in two ways.**

- **Between systems:** the log buffers for a slow or crashed consumer, so a failing analytics job can't stall checkout. A local fault stays local <abbr title="[DDIA2 p. 549]">[i]</abbr>.
- **Between people:** teams own their consumers behind a well-defined event contract, and they can change them independently <abbr title="[DDIA2 p. 550]">[i]</abbr>.

**The price is eventual consistency, and harder debugging.** Consumers lag the producer. For a moment, the warehouse hasn't heard about an order the database already committed. And no single call stack traces a request from end to end. One business action becomes ripples across many asynchronous consumers.

### 🪵 Event sourcing: the log is the source of truth

Event-driven systems *emit* events but often still keep mutable state as their system of record. **Event sourcing** goes further. The append-only event log itself is the source of truth, and you derive all application state from it <abbr title="[DDIA2 p. 102]">[i]</abbr>.

You name events in the past tense and never update or delete them. A cancellation is a *new* event appended after the booking; it doesn't erase the booking <abbr title="[DDIA2 p. 103]">[i]</abbr>.

You get three benefits <abbr title="[DDIA2 pp. 103–104]">[i]</abbr>:

- **You can rebuild.** Delete a buggy view, and recompute it from the log.
- **You have an audit trail**, which regulated industries value.
- **The intent is clear.** *"Booking was canceled"* says more than a changed row.

Mutable state and an append-only log *"are two sides of the same coin."* State is always the result of applying a sequence of events <abbr title="[DDIA2 p. 509]">[i]</abbr>.

### ✂️ CQRS: split the write model from the read models

In [Scaling Reads](/synapse/system-design-from-first-principles/patterns/scaling-reads), you added replicas and caches, then denormalized so reads wouldn't need expensive joins. In [Scaling Writes](/synapse/system-design-from-first-principles/patterns/scaling-writes), you spread and deferred the writes. **CQRS (Command Query Responsibility Segregation) is the natural end of that road.** You stop forcing one representation to serve both writes and every query.

- Store writes in the form that's easy and correct to write: an event log, or a normalized write model.
- Derive one or more **read models**, each optimized for one kind of query, and keep them up to date by consuming the log <abbr title="[DDIA2 p. 102]">[i]</abbr>.

A restaurant does this. The kitchen works from order tickets, the cashier from a bill, and the manager from a daily summary. It's the same facts, shaped for different readers.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**Definitions.**

- A **command** is a request to change state. You must *validate* it before it becomes a fact. Once accepted, it's appended as an event.
- A **read model** (also called a projection or materialized view) is a query-shaped representation derived from those events.

The log contains only valid events, so a consumer that builds a view is never allowed to reject one <abbr title="[DDIA2 pp. 102–103]">[i]</abbr>.

</div>

In the classic diagram, one write model feeds an event log, and several read models fan out from it:

```d2
direction: right
classes: {
  svc:   {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  async: {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
  data:  {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
}
cmd: "Command (validate)" {class: svc}
log: "Event log\n(source of truth)" {class: async}
sql: "Relational read model\n(reporting)" {class: data}
search: "Search index\n(full-text)" {class: data}
cache: "Per-user cache\n(dashboard)" {class: data}
reader: "Query API" {class: client}

cmd -> log: append event
log -> sql: fold
log -> search: fold
log -> cache: fold
reader -> sql: query
reader -> search: query
reader -> cache: query
```

Two cautions apply:

- **Read models update asynchronously**, so they are *eventually consistent* with the write model. A user may not immediately see their own write, which is CQRS's biggest downside <abbr title="[DDIA2 p. 511]">[i]</abbr>.
- **Every view must process events in exactly the same order** as the log, or two views will disagree <abbr title="[DDIA2 p. 105]">[i]</abbr>.

### ⚠️ The dual-write problem, precisely

Back to the hazard from the opening. The naive way to emit events is a **dual write**: the application writes to the database and *separately* publishes to the broker. This fails in two ways:

- **Partial failure.** One write succeeds, the other doesn't, and the two systems now disagree <abbr title="[DDIA2 p. 502]">[i]</abbr>.
- **A race condition.** Two clients' writes can reach the database and the broker in opposite orders. The two systems then stay inconsistent permanently, because nobody is in charge of ordering <abbr title="[DDIA2 pp. 501–502]">[i]</abbr>.

```mermaid
sequenceDiagram
    participant App
    participant DB as Database
    participant Broker
    Note over App,Broker: Dual write — two operations, not atomic
    App->>DB: 1. INSERT order (COMMIT ok)
    App--xBroker: 2. publish OrderPlaced (crash!)
    Note over Broker: event never sent → LOST EVENT<br/>order exists, nobody downstream knows
```

Everyone's first fix is *"just publish inside the transaction."* It doesn't work, because the message broker is a *different* system that can't join the database transaction. What you *can* do is make both writes land in the **same database**, so one transaction covers them. That's the outbox pattern.

### 📤 The outbox pattern: one transaction, then a relay

Write the event into an **outbox table** in the *same transaction* as the state change. Both rows commit together, so you can never have the order without its event, or the event without its order. You get the atomicity you wanted, entirely inside one database <abbr title="[DDIA2 pp. 507–508]">[i]</abbr>.

A separate **relay** then reads the unpublished outbox rows, pushes them to the broker, and marks them sent. It's the outgoing-mail tray on your desk. You drop the letter in the tray as part of finishing the work, and the mail carrier collects it later.

```mermaid
flowchart LR
    App[Application] -->|BEGIN TXN| T
    subgraph T [Single DB transaction]
      O[(orders row)]
      X[(outbox row:<br/>OrderPlaced)]
    end
    T -->|COMMIT together| DB[(Database)]
    DB -.->|relay tails outbox| R[Relay / publisher]
    R -->|publish, mark sent| B[[Broker]]
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
    class App,R svc;
    class DB,O,X data;
    class B async;
```

The relay guarantees **at-least-once** delivery. If it crashes after publishing but before marking the row sent, it publishes the row again on restart. So consumers must be **idempotent** and deduplicate by event ID, as [Idempotency & Exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once) explains.

The outbox has another quiet benefit. The table has its *own* schema, which separates your internal columns from the public event contract. Rename an internal column, and downstream consumers don't break <abbr title="[DDIA2 pp. 507–508]">[i]</abbr>.

### 🛠️ Hands-on: run the outbox

A runnable implementation lives at `_proof-of-concepts/06-patterns/08-event-driven-cqrs-outbox-cdc/` in the book's repository. It includes:

- a real Postgres, started by `./run`;
- a Unit of Work that writes the order and its event in one transaction;
- a relay that polls the outbox with `FOR UPDATE SKIP LOCKED`;
- an idempotent consumer.

```bash
cd _proof-of-concepts/06-patterns/08-event-driven-cqrs-outbox-cdc
./run            # start Postgres + run the walkthrough
./run test       # mypy --strict + smoke (all three guarantees)
./run stop       # tear down
```

The walkthrough is the diagram above, made to fail on purpose:

1. Five orders write atomically.
2. A rejected order writes *neither* a row nor an event.
3. The relay crashes *after* publishing two events but *before* marking them sent, so the retry publishes them again.

By the end, 7 orders have been placed. The broker holds **9** messages, including **2** duplicates. The idempotent consumer absorbs the duplicates and applies exactly **7** effects.

The atomic write and the `SKIP LOCKED` poll run against real Postgres. The broker and consumer are simulated in the same process, so you can count the duplicates. The README maps exactly what is real and what is simulated.

### 🎣 Change data capture: no dual write at all

**The outbox still asks the application to write an extra row.**

**Change data capture (CDC)** removes even that. A replicated database already keeps a **replication log**, an ordered stream of every committed write that feeds its replicas (see [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)). CDC taps that log. A connector follows the stream of commits and turns each row change into an event <abbr title="[DDIA2 p. 503]">[i]</abbr>. It's like reading the store's receipt roll instead of asking the cashier to report every sale.

The database is the single leader, and its commit order is authoritative. Every derived system becomes a follower that applies changes in that same order <abbr title="[DDIA2 pp. 503–504]">[i]</abbr>. You can't lose the second write, because there isn't one.

```d2
direction: right
classes: {
  data:  {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async: {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
  svc:   {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
}
db: "Source DB\n(single leader)" {class: data}
wal: "Replication log\n(WAL / binlog)" {class: data}
conn: "CDC connector\n(Debezium)" {class: svc}
stream: "Event stream\n(Kafka topic)" {class: async}
idx: "Search index" {class: data}
dw: "Warehouse" {class: data}

db -> wal: every commit
wal -> conn: tail
conn -> stream: emit change events
stream -> idx: apply in order
stream -> dw: apply in order
```

CDC is usually **asynchronous**. The source database commits without waiting for consumers, so all the usual cautions about replication lag apply <abbr title="[DDIA2 p. 504]">[i]</abbr>.

A brand-new consumer needs an **initial snapshot** that matches a known position in the log. After that, it applies the ongoing stream. Debezium uses Netflix's DBLog watermarking to take that snapshot without stopping writes <abbr title="[DDIA2 pp. 504–505]">[i]</abbr>.

**People often confuse CDC with event sourcing.**

- **CDC** extracts *low-level* row changes from the replication log after the fact. The application may not even know it's happening, so CDC is easy to add to an existing database <abbr title="[DDIA2 p. 507]">[i]</abbr>.
- **Event sourcing** captures *what the application meant* (*"SeatBooked,"* not *"row 14C updated"*). It's a deliberate architectural commitment, where the log is the system of record <abbr title="[DDIA2 pp. 506–507]">[i]</abbr>.

---

## ⚖️ Trade-offs

You'll face the same decision repeatedly: **how do you get events out of the database**, with an outbox or with CDC? Both fix the dual-write problem. They differ in effort, coupling, and how faithfully they capture changes.

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Outbox pattern** | Atomic write + event in one DB transaction; a stable public event schema decoupled from internal tables; explicit, application-authored events | App must write an extra row and run a relay; extra write load; events limited to what the app remembers to emit | You control the application code and want clean, intentful events with a curated contract |
| **Change data capture** | No dual write and no app change — taps the existing replication log; captures *every* committed change in true commit order | Events mirror low-level table structure; a schema change can ripple to consumers; connector infra (Debezium/Kafka Connect) to operate | You must integrate an existing or third-party database, or want every change with zero app modification |
| **Naive dual write** *(anti-pattern)* | Nothing safe | Silent lost/phantom events and permanent inconsistency | Never — this is the hazard the other two exist to fix |

A second choice sits underneath the whole family: **event-driven vs request/response**.

- **Asynchronous events** give you loose coupling, buffering, and replay. They cost you eventual consistency and harder debugging.
- **Synchronous calls** let you read your own write immediately and are simple to reason about. They cost you tight coupling and cascading failures.

Neither wins outright. You pick for each interaction.

---

## 🔢 Numbers that matter

- **Log throughput.** Log-based brokers achieve millions of messages/second by sharding, despite writing every message to disk, and they get durability from replication <abbr title="[DDIA2 p. 497]">[i]</abbr>. Appends are sequential, so an event log absorbs bursts of writes better than a database doing random access. Downstream views catch up at their own pace <abbr title="[DDIA2 p. 104]">[i]</abbr>.
- **How much history the log buffers.** A single 20 TB hard drive writing sequentially at ~250 MB/s takes about **22 hours** to fill <abbr title="[DDIA2 p. 499]">[i]</abbr>. So even at full speed, one disk holds most of a day of events. Real deployments keep days to weeks. That's also how long a consumer can be down before it misses data.
- **Replication and consumer lag.** CDC and CQRS read models are asynchronous. Expect lag of milliseconds to seconds when things are healthy, and much more while a consumer catches up after an outage. Never assume a read model is current the instant a write commits.
- **End-to-end freshness.** A state change can travel from one device, through logs and processors, to another device's screen in **under one second** <abbr title="[DDIA2 p. 559]">[i]</abbr>. That's the yardstick for a *"real-time"* event-driven experience.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Rule of thumb, not from source:** keep log data for at least your worst realistic consumer outage, plus the time it takes to rebuild from a snapshot. If a consumer can be offline for a weekend, a 22-hour buffer will silently drop its data.

</div>

---

## 🏭 In production

**CDC tooling.** [Debezium](https://debezium.io) is the most widely used open-source CDC platform. It has connectors for MySQL, PostgreSQL, Oracle, SQL Server, Cassandra, and more. It reads each database's replication log and emits change events, typically onto Kafka through Kafka Connect <abbr title="[DDIA2 p. 504]">[i]</abbr>. Kafka's protocol has become a de facto standard for event streams, and Kafka Connect can export the stream into search indexes, caches, and warehouses <abbr title="[DDIA2 pp. 504, 550]">[i]</abbr>.

**Event logs as a product feature.** [Stripe](https://stripe.com) exposes events in its public API. State changes to things like charges and subscriptions produce `Event` objects, which merchants consume through webhooks. It's the same idea used to keep external systems in sync, and it matters in the [Stripe payments](/synapse/system-design-from-first-principles/case-studies/stripe-payments) design. Two other case studies use events heavily:

- The [ad-click aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator) streams clicks as events into windowed counts.
- In a [news feed](/synapse/system-design-from-first-principles/case-studies/news-feed), change events drive cache invalidation and timeline updates. One post event fans out to every follower's read model.

**Engines that maintain views for you.** Keeping CQRS read models current means maintaining materialized views, and several systems now automate it:

- Kafka Streams and ksqlDB maintain views from Kafka topics.
- **Incremental view maintenance** engines (Materialize, RisingWave, ClickHouse, Feldera) turn SQL queries into operators that recompute only what changed, instead of rebuilding the whole view on a schedule <abbr title="[DDIA2 pp. 516–517]">[i]</abbr>.
- Dedicated event-sourcing stores exist too (EventStoreDB, Marten on PostgreSQL, Axon), and you can also store events in Kafka and build views with stream processors <abbr title="[DDIA2 p. 105]">[i]</abbr>.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The dual write drops events silently.** Write to the database and *then* publish to the broker as two separate operations, and a crash between them will eventually lose an event or emit a phantom one, with **no error raised**. The larger your system, the more often you land in that window.

If you say "then we publish the event," expect the follow-up: "what if that publish fails after the commit?" The correct answer is outbox or CDC, never "add a retry."

</div>

- **Reading your own write from a lagging read model.** Right after a command commits, the CQRS read model has *not* caught up. A UI that re-queries it immediately shows old data, and users think their action failed <abbr title="[DDIA2 p. 511]">[i]</abbr>. You can read the write model for what the user just changed, show the command's result directly, or wait until the read model passes the event's offset.
- **Ordering only holds within a shard.** A log-based broker guarantees total order *within a partition*, not across partitions <abbr title="[DDIA2 pp. 496–497]">[i]</abbr>. If one account's events land on different partitions, consumers can apply them out of order. Send related events to the same partition by using a natural key, such as a user or account ID <abbr title="[DDIA2 p. 498]">[i]</abbr>.
- **Reprocessing replays side effects.** Rebuilding a read model from the log is a superpower, until an event handler sends an email or charges a card. The replay then resends every confirmation and charges everyone twice. Keep visible side effects out of code that builds views, or guard them with idempotency keys <abbr title="[DDIA2 p. 104]">[i]</abbr>.
- **Immutable logs collide with the right to be forgotten.** Event sourcing's *"never delete"* conflicts with privacy laws like GDPR. You can drop a per-user log as a whole, but not a mixed one. The usual escapes are to store personal data outside the event, or to **crypto-shred** it (encrypt it, then discard the key). Both complicate recomputing state later <abbr title="[DDIA2 pp. 104, 512]">[i]</abbr>.
- **At-least-once needs idempotent consumers.** Outbox relays and CDC connectors both redeliver after a failure, so every consumer must deduplicate. A common way is to store the processed event's offset or ID alongside its write, and skip anything already seen <abbr title="[DDIA2 p. 528]">[i]</abbr>.

---

## ✅ Check yourself

```quiz
{"prompt": "An order service commits the order row, then publishes an OrderPlaced event to Kafka as a separate step. The process crashes immediately after the commit but before the publish. What is the result?", "options": ["The database rolls back the order because the event failed", "The order exists but no consumer ever learns of it — a lost event", "Kafka detects the missing event and requests a retry from the database", "Nothing is lost because the commit and publish are one atomic operation"], "answer": "The order exists but no consumer ever learns of it — a lost event"}
```

```quiz
{"prompt": "You must emit events from a third-party database whose application code you cannot modify, and you want every committed change captured in true commit order. Which approach fits best?", "options": ["The outbox pattern", "Change data capture (CDC)", "A naive dual write with retries", "Synchronous request/response calls"], "answer": "Change data capture (CDC)"}
```

```quiz
{"prompt": "In a CQRS design, a user submits a command that commits successfully, then the UI immediately re-queries the read model and shows the OLD value. Why?", "options": ["The command was silently rejected by the write model", "The read model is updated asynchronously and is only eventually consistent with the write model", "CQRS forbids reading after writing", "The event log lost the event"], "answer": "The read model is updated asynchronously and is only eventually consistent with the write model"}
```

```quiz
{"prompt": "What is the primary advantage the outbox pattern has over change data capture?", "options": ["It requires no application code changes", "It captures every low-level row change automatically", "The application authors explicit, intentful events with a public schema decoupled from internal tables", "It guarantees exactly-once delivery with no idempotent consumers needed"], "answer": "The application authors explicit, intentful events with a public schema decoupled from internal tables"}
```

<details>
<summary>Why doesn't "wrap the DB write and the Kafka publish in a transaction" solve the dual-write problem?</summary>

Because your database transaction covers only the database. Kafka is a separate system that can't join it, so no single commit point covers both. (Transactions that span different systems, using a standard called XA, do exist. Their performance and fault tolerance are poor, so people rarely use them for this.)

The outbox pattern sidesteps the problem by making *both* writes land in the same database. The order row and the outbox row commit together. Then a relay moves the event to Kafka with at-least-once delivery.

</details>

<details>
<summary>Event sourcing and CDC both produce a log of changes. What's the real difference, and when would you pick each?</summary>

**CDC** extracts **low-level row changes** from the database's replication log *after* they happen. The application often doesn't know, so CDC is easy to add to an existing or third-party system. But the events mirror your tables, so schema changes ripple downstream.

**Event sourcing** makes the **application emit events that describe intent** ("SeatBooked"), and treats the log as the system of record. You get richer meaning, better auditability, and views you can rebuild. But it's a deliberate commitment that touches all your write logic.

- Pick CDC to integrate systems you don't control, or to avoid changing application code.
- Pick event sourcing when intent, audit trails, and reprocessing are core requirements.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Transactional outbox](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/06-patterns/08-event-driven-cqrs-outbox-cdc)
is a real Postgres where the business row and the outbox row commit in one transaction. A relay then
publishes the events and marks them sent. Watch it stay consistent across a simulated crash in the middle
of publishing. From `_proof-of-concepts/06-patterns/08-event-driven-cqrs-outbox-cdc/`, run `./run`.

**Study real implementations.**

- [Transactional Outbox pattern](https://microservices.io/patterns/data/transactional-outbox.html) —
  Chris Richardson's canonical description of exactly this pattern and why it beats a dual write.
- [Debezium](https://github.com/debezium/debezium) — production change-data-capture: tail the
  database log and emit change events, the CDC half of this lesson, used to drive the outbox at scale.
- [Apache Kafka](https://github.com/apache/kafka) — the log these events flow onto, and (with Kafka
  Connect) the standard transport from a Debezium source to downstream read models.

---

## 📚 Sources


- DDIA2 ch. 12 pp. 500–508 (CDC, event sourcing, dual writes, outbox).
- pp. 495–499 (log-based brokers, retention).
- DDIA2 ch. 13 pp. 541–559 (derived data, systems of record, write/read paths).
- DDIA2 ch. 3 pp. 101–105 (event sourcing & CQRS).
- [web: debezium.io], [web: stripe.com] (tooling references).
