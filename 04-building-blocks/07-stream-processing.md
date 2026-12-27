---
title: "Stream Processing"
summary: "Reacting to unbounded event streams forever: event time vs processing time, windows and watermarks, stream joins, and effectively-once fault tolerance."
essential: true
---

# 🌊 Stream Processing

> **Prerequisites:** [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers), [Distributed Transactions](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions) | **You'll be able to:** explain why unbounded input forces you to reason about *time* rather than *arrival order*; place a late event correctly with event-time windows and watermarks; and argue why *"exactly-once"* really means effectively-once.

---

## 🤷 Why Bother?

A batch job has a comforting property: its input is *finished*. Yesterday's clickstream is a file of known size in object storage. You can sort it, scan it, and join it. When you've read the last record, you know the answer is complete.

[Batch processing](/synapse/system-design-from-first-principles/building-blocks/batch-processing) pays for that certainty with latency. You wait until midnight, then compute over a bounded chunk.

**But most interesting questions are not about yesterday.**

- "How many people are watching this stream *right now*?"
- "Is this credit-card swipe fraudulent, *before* we approve it?"
- "Has this sensor been climbing for the last thirty seconds?"

These questions never have a *"last record."* Events keep arriving, and they will keep arriving tomorrow and the day after. The input is **unbounded**, so you can't wait for it to finish.

That one change breaks almost every batch technique:

- You can't sort an infinite input.
- You can't do a sort-merge join when one side never ends.
- You can't *"restart from the beginning"* after a crash when the beginning was three years ago.
- You can no longer trust arrival order to tell you *when things happened*. A slow network, a backlog, or an offline phone can deliver an event from noon long after events from 12:05 <abbr title="[DDIA2 p. 514]">[i]</abbr>.

Stream processing is the discipline of answering questions over data that never stops. The shift is easy to state and hard to master: **stop processing bounded batches; react to each event as it arrives, forever.** Batch is counting the cars in a parking lot after it closes. Streaming is counting cars on a highway that never closes.

---

## 💡 Intuition first

Start with something you already know: a [log-based broker](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers) like Kafka. A topic partition is an append-only log.

Producers append **events**, and a consumer reads them in order, then waits at the end for the next one, like `tail -f` on a file <abbr title="[DDIA2 p. 496]">[i]</abbr>. An event is a small, immutable record of something that happened at a point in time, usually with a timestamp <abbr title="[DDIA2 p. 488]">[i]</abbr>.

A **stream processor** is just a consumer that does work on each event and appends its results somewhere else, such as another topic, a database, or a dashboard. It has the same shape as a Unix pipe or a MapReduce operator: read input, transform, write output <abbr title="[DDIA2 p. 513]">[i]</abbr>.

If that were the whole story, this would be a footnote. But useful stream jobs are almost never *stateless*. *"Count clicks per video per minute"* has to remember a running count. *"Join each click to the search that produced it"* has to remember recent searches. The moment you keep state, three hard problems appear at once:

1. **Time.** A *"per-minute"* count must define *which minute an event belongs to*. The honest answer is *"the minute it happened,"* which is not the same as *"the minute we processed it."*
2. **State that spans time.** A join or a window must hold events until it has seen everything relevant. It does this on a machine with finite memory, while the stream keeps flowing.
3. **Fault tolerance without a finish line.** A batch job that crashes just runs again. A stream job that crashes after three years can't. It must restore its state and continue as if nothing happened.

Everything technical in this lesson responds to one of those three. Remember that *state + unbounded input = you must reason about time explicitly*, and the rest follows.

---

## ⚙️ How it works

### 🧱 What people actually build

Streams serve four main purposes <abbr title="[DDIA2 pp. 514–517]">[i]</abbr>:

- **Real-time analytics.** Rolling counts, rates, and averages over huge event volumes: requests per second, click-through rate, revenue per minute. The [ad-click aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator) works this way.
- **Materialized-view maintenance.** You keep a cache, a search index, or a per-user [news-feed](/synapse/system-design-from-first-principles/case-studies/news-feed) timeline up to date as the source data changes, instead of recomputing it on every read.
- **Complex event processing (CEP).** You search the stream for *patterns*: a sequence of events that together mean *"fraud"* or *"machine about to fail."* This turns a database around. You store the *queries*, and test each arriving event against them <abbr title="[DDIA2 p. 515]">[i]</abbr>.
- **Monitoring and alerting.** Fraud detection, trading signals, factory-floor sensors, and anything else that must react within seconds.

### ⏱️ The deep problem: reasoning about time

**This trap catches everyone.**

A stream processor runs on a machine with a clock. The obvious approach is to look at the clock when an event arrives and put the event in *"the current minute."* That is **processing time**: the time on the processing machine when it handles the event <abbr title="[DDIA2 p. 518]">[i]</abbr>.

The correct approach, almost always, is **event time**: the timestamp inside the event, which records when it actually happened <abbr title="[DDIA2 p. 518]">[i]</abbr>. Batch jobs use event time by default, because they read the timestamp in each record. That's exactly why re-running a batch job gives the same answer.

A postcard shows the difference. The date written on it is event time. The day it lands in your mailbox is processing time.

The two differ because processing *lags* behind events. Network delays, queue backlogs, consumer restarts, and reprocessing after a bug fix all cause lag <abbr title="[DDIA2 pp. 518–519]">[i]</abbr>. The lag isn't constant either, so events arrive **out of order**. An event from 12:02 can show up after one from 12:04.

Here is the classic failure. You measure request rate by processing time, then redeploy the consumer. While it's down, a backlog builds up, and when it restarts, it drains that backlog in a burst.

Your graph shows a huge **spike** in traffic. The true request rate never changed. You just measured with the wrong clock <abbr title="[DDIA2 p. 519]">[i]</abbr>.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**Event time vs processing time.**

- **Event time** = when it happened (the embedded timestamp).
- **Processing time** = when your machine touched it (the wall clock).

They drift apart whenever processing lags, and lag is normal. Business logic such as counts, rates, and billing must use event time, or a redeploy fabricates data.

</div>

### 🪟 Windows: slicing an infinite stream

You can't aggregate an infinite stream, because *"the total forever"* never arrives. So you slice it into **windows** and aggregate within each one <abbr title="[DDIA2 pp. 521–522]">[i]</abbr>:

| Window type | Shape | Example | An event belongs to |
| --- | --- | --- | --- |
| **Tumbling** | Fixed length, no overlap | 1-minute buckets | Exactly one window |
| **Hopping** | Fixed length, overlapping by a smaller hop | 5-min length, 1-min hop | Several windows (smoothing) |
| **Sliding** | All events within an interval *of each other* | "within 5 min of each other" | No fixed boundaries |
| **Session** | Variable length, ended by an inactivity gap | 30-min idle ends a session | One session per active burst |

- **Tumbling and hopping** windows have fixed clock boundaries. You round the event's timestamp down to find its window.
- **Sliding** windows have no fixed edges. They hold every event within a given interval of each other and drop expired ones.
- **Session** windows have no fixed length at all. They group a user's events until a gap of inactivity, say 30 minutes, closes the session. They're the standard tool for website analytics <abbr title="[DDIA2 p. 522]">[i]</abbr>.

### 🌡️ Watermarks: "this window is probably done"

Windows expose the real difficulty of event time. To publish the result for the window `[12:00, 12:05)`, you need to know you've seen *all* the events from that range. But events arrive out of order, so you can never be *certain*. A straggler could always be one more network hop away <abbr title="[DDIA2 p. 520]">[i]</abbr>.

The mechanism that settles this is the **watermark**. (The term comes from Flink and Beam; DDIA describes the mechanism without the name `[web: Apache Flink docs]`.) A watermark is a marker in the stream that says: *"I do not expect any more events with event-time earlier than T."* When the watermark passes 12:05, the processor declares `[12:00, 12:05)` complete and publishes its result <abbr title="[DDIA2 p. 520]">[i]</abbr>.

**A watermark is a *bet*, not a proof.** A tour bus works the same way. The guide waits ten minutes past departure for latecomers. Leave sooner, and you strand more people. Wait longer, and everyone else sits there.

- **Set it aggressively** (T close to now), and you get low latency but risk dropping stragglers.
- **Set it conservatively** (T well behind now, called *"bounded out-of-orderness"*), and you tolerate late events but delay every result.

Choosing between latency and accuracy is the heart of practical stream tuning.

```mermaid
sequenceDiagram
    autonumber
    participant S as Source (event time)
    participant P as Processor (processing time)
    Note over S,P: Window W = [12:00, 12:05)
    S->>P: e1 event-time 12:01 (arrives 12:01)
    S->>P: e2 event-time 12:04 (arrives 12:03)
    S->>P: e3 event-time 12:02 (arrives 12:06, out of order)
    Note over P: Watermark reaches 12:05 → fire W = sum(e1,e2,e3)
    S-->>P: e4 event-time 12:03 (arrives 12:08) LATE
    Note over P: Straggler after close: drop (count it)<br/>or emit a correction retracting W
```

When a **straggler** arrives after its window closed, you have two honest choices <abbr title="[DDIA2 p. 520]">[i]</abbr>:

- **Ignore it**, and count dropped events as a data-quality metric.
- **Publish a correction**: an updated value for the window, possibly withdrawing the earlier result.

**Whose clock should you trust?** Suppose events sit on an offline phone and upload days later. The true event time comes from the device's clock, but device clocks are often wrong. The standard fix is to log **three timestamps** <abbr title="[DDIA2 pp. 520–521]">[i]</abbr>:

1. when the event happened, by the device clock;
2. when the device sent it, by the device clock;
3. when the server received it, by the server clock.

The offset between the two clocks is roughly `receive − send`. Add that offset to the event time, and you get the event time on the server's clock.

### 🔗 Stream joins need state and time

**Joins are where state and time collide.** There are three kinds <abbr title="[DDIA2 pp. 523–525]">[i]</abbr>.

**Stream–stream (window join).** You join two streams within a time window. For example, you join each search to its click by session ID within one hour, to compute click-through rate (CTR). The processor indexes recent events from each side by join key. Whenever an event arrives, it checks the other side's index. It can't wait forever, so the window limits how much it stores.

(Copying the search details into the click event is *not* a join. It silently misses searches that got no click, which corrupts your CTR <abbr title="[DDIA2 p. 523]">[i]</abbr>.)

**Stream–table (enrichment).** You add data from a table to each event, such as profile fields by user ID. A remote database lookup per event is too slow, so you keep a **local copy** of the table in memory and keep it current through change data capture. In effect, the table's changelog is a window that reaches back to the beginning of time, where newer values overwrite older ones <abbr title="[DDIA2 pp. 523–524]">[i]</abbr>.

**Table–table (materialized-view maintenance).** You maintain a derived view of a join, such as a timeline *"inbox"* for each user. On each new post, you add it to every follower's timeline. On an unfollow, you remove those posts. This is the [news-feed](/synapse/system-design-from-first-principles/case-studies/news-feed) fan-out-on-write pattern, kept live <abbr title="[DDIA2 pp. 524–525]">[i]</abbr>.

**All three keep state from one input and check it against the other, so event order matters.** Follow-then-unfollow is not the same as unfollow-then-follow. Order is preserved within one Kafka partition, but not across partitions or streams <abbr title="[DDIA2 pp. 525–526]">[i]</abbr>.

When the order across streams is undetermined, the join is **nondeterministic**: running it again on the same input may give a different result. Data warehouses call this a *slowly changing dimension*, and they fix it by giving each version of a record a unique ID <abbr title="[DDIA2 p. 526]">[i]</abbr>.

### 🛟 Fault tolerance: effectively-once, not magic

Batch fault tolerance is easy. If a task fails, you discard its output and run it again. The input never changes, and output only becomes visible on success, so the result is the same *"as if nothing had gone wrong"* <abbr title="[DDIA2 p. 526]">[i]</abbr>.

You can't do that on a stream, because a task never finishes <abbr title="[DDIA2 p. 527]">[i]</abbr>. Two mechanisms save progress along the way instead:

- **Microbatching** (Spark Streaming) chops the stream into ~1-second blocks and treats each as a tiny batch job. Smaller blocks mean more overhead; larger ones mean more latency <abbr title="[DDIA2 p. 527]">[i]</abbr>.
- **Checkpointing** (Flink) periodically saves a snapshot of each operator's state to durable storage, triggered by **barriers** that flow through the stream. After a crash, you restart from the last checkpoint and discard everything since <abbr title="[DDIA2 p. 527]">[i]</abbr>. It works like autosave in a video game.

Both give **exactly-once semantics**. Records may be *processed* several times, but the visible effect is as if each was processed once. DDIA says bluntly that "**effectively-once** would be a more descriptive term" <abbr title="[DDIA2 p. 527]">[i]</abbr>. *"Exactly"* describes the *outcome*, never the number of executions.

**The crucial limitation is that this holds only inside the framework.** The moment an effect leaves it (a write to an external database, a message to another broker, an email), a restarted task performs that side effect *twice* <abbr title="[DDIA2 p. 527]">[i]</abbr>. To get effectively-once from end to end, you need one of two additional tools. Both connect to the [distributed-transactions](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions) lesson:

- **Atomic commit.** All outputs *and* the new input offset commit together, or none do. It's the two-phase-commit idea, kept *inside* the framework, where batching many inputs per transaction makes it efficient (Dataflow, Kafka, VoltDB) <abbr title="[DDIA2 pp. 527–528]">[i]</abbr>.
- **Idempotence.** You make the operation harmless to repeat. Deleting a key is idempotent; incrementing a counter is not. But you can *make* it so: store the input's offset with the write, and skip any update whose offset you already applied <abbr title="[DDIA2 p. 528]">[i]</abbr>.

Idempotence comes with assumptions. The same messages must replay in the same order, processing must be deterministic, and nobody else may write at the same time. On failover, you also need [fencing](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) to block a node that is presumed dead <abbr title="[DDIA2 p. 528]">[i]</abbr>.

```mermaid
flowchart TB
    A[Message at offset N] --> B[Operator processes<br/>updates local state]
    B --> C[Write output tagged with offset N]
    C --> D{Commit atomically:<br/>output + offset N+1 + state snapshot}
    D -->|success| E[Offset advances to N+1]
    D -->|crash before commit| F[Restart from last checkpoint<br/>reprocess N, discard partial output]
    F --> B
    E --> G[(Downstream sees the effect once)]
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
    class A,B async;
    class C,E svc;
    class D async;
    class F svc;
    class G data;
```

Finally, stateful operators must **rebuild their state** after a crash. You have three options <abbr title="[DDIA2 p. 528]">[i]</abbr>:

- Query a remote replicated store, which is slow for each message.
- Copy local state periodically. Flink saves snapshots to durable storage. Kafka Streams mirrors state changes to a log-compacted topic.
- Rebuild state from scratch by replaying the input stream.

### 🔁 Databases as streams: CDC and event sourcing

DDIA's deepest idea in this area is that **every write to a database is an event**, and a replication log *is* a stream of those events <abbr title="[DDIA2 p. 500]">[i]</abbr>. That gives you two patterns.

**Change data capture (CDC).** You observe all changes written to a database and extract them as a stream. Derived systems, such as a search index, a cache, or a warehouse, then apply the same changes in the same order. The source database becomes the single **leader**, and every derived store becomes a **follower** <abbr title="[DDIA2 pp. 503–504]">[i]</abbr>.

CDC is the disciplined alternative to **dual writes**, where the app writes to two systems independently. With dual writes, a race can leave the two permanently and silently inconsistent <abbr title="[DDIA2 pp. 501–502]">[i]</abbr>. Tools like Debezium expose change streams from MySQL, Postgres, and others <abbr title="[DDIA2 p. 504]">[i]</abbr>.

**Event sourcing.** You don't store the current state and change it. You store the full log of immutable events and *derive* the state from them. In calculus terms, state is the log **integrated over time**, and the change stream is the state **differentiated**: *"two sides of the same coin"* <abbr title="[DDIA2 p. 509]">[i]</abbr>. This buys you three things <abbr title="[DDIA2 pp. 509–511]">[i]</abbr>:

- An audit trail. You fix mistakes with compensating events and never erase anything.
- *Many* read-optimized views from one log.
- Time-travel debugging.

**Both follow the same philosophy** <abbr title="[DDIA2 ch. 13]">[i]</abbr>. Choose a **system of record** and write to it first. Derive everything else (indexes, caches, feeds, even the client UI) through deterministic, idempotent stream processors over an ordered log.

This is more robust than distributed transactions across different stores, because an asynchronous log *contains* a fault. A slow or failed consumer just falls behind and catches up, while a distributed transaction aborts everyone <abbr title="[DDIA2 pp. 544, 549]">[i]</abbr>.

---

## ⚖️ Trade-offs

| Decision | Choose this | Gives you | Costs you | Use when |
| --- | --- | --- | --- | --- |
| Clock for windows | **Event time** | Deterministic, re-runnable, correct history | Must handle out-of-order + stragglers | Almost always (billing, analytics) |
| | **Processing time** | Dead simple, no watermarks | Fabricates artifacts under lag (false spikes) | Only when lag is negligible and approximate is fine |
| Watermark aggressiveness | **Aggressive (near now)** | Low latency | Drops more late events | Latency matters more than a few stragglers |
| | **Conservative (lagging)** | Catches late events | Adds delay to every result | Accuracy matters more than latency |
| Fault-tolerance model | **Microbatching** | Simple; reuses batch engine | ~1s latency floor; implicit processing-time window | Second-scale latency is fine |
| | **Checkpointing** | Low latency; true event-time windows | More complex state machinery | Sub-second, event-time-correct results |
| End-to-end once-ness | **Idempotent writes** | No coordination; cheap | Needs deterministic replay + fencing | You control the sink and can dedupe by key/offset |
| | **Atomic commit** | Works for non-idempotent effects | 2PC overhead (amortized by batching) | Effects can't be made idempotent |
| Keep systems in sync | **CDC / event log** | Fault contained; replayable; loose coupling | Async — no read-your-writes by default | Multiple derived stores from one source |
| | **Dual writes** | No extra infrastructure | Race conditions → silent permanent divergence | Essentially never |

---

## 🔢 Numbers that matter

Carry these figures, from DDIA's own back-of-envelope work, into an interview:

- **Log buffer sizing.** A single 20 TB drive writing sequentially at ~250 MB/s takes ~22 hours to fill, so one disk buffers most of a day of messages. Real Kafka deployments keep days to weeks, which gives consumers enormous slack to fall behind and replay <abbr title="[DDIA2 p. 499]">[i]</abbr>. See [sharding](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing) for how partitions multiply this.
- **Microbatch size.** ~1 second is Spark Streaming's default compromise. It's small enough for near-real-time and large enough to spread the overhead of each batch <abbr title="[DDIA2 p. 527]">[i]</abbr>.
- **Window examples.** A 30-minute gap of inactivity typically ends a session in web analytics. A 1-hour window is a reasonable span for joining a click to its search <abbr title="[DDIA2 pp. 522–523]">[i]</abbr>.
- **Throughput.** Log-based brokers sustain *millions* of messages per second despite writing to disk. They do it by sharding across partitions, and they replicate for fault tolerance <abbr title="[DDIA2 p. 497]">[i]</abbr>.

---

## 🏭 In production

The reference stream engine for interviews is **Apache Flink**. Its architecture makes the concepts above concrete:

- **Job structure.** A Flink job is a graph of operators connected by streams. It reads from **sources** (usually Kafka) and writes to **sinks**. Operators hold typed **state** (value, list, map, aggregating, reducing). For example, a `ValueState` can hold a running click count per key.
- **Watermarks are built in.** You configure a strategy, which makes the choice between latency and accuracy explicit. The most common is *bounded out-of-orderness*, which allows lateness up to a fixed limit. The alternative is *no watermarks*, which means pure processing time.
- **Windows** come as tumbling, sliding, session, and global.
- **Checkpointing** uses Chandy–Lamport-style barriers to save operator state to a **state backend**: in memory, on a filesystem, or in RocksDB for terabytes of state that exceed RAM.
- **Recovery** follows a fixed sequence. Flink detects the failure, pauses, restores state from the last checkpoint, rewinds the sources to the saved offsets, and resumes.
- **The exactly-once limit is explicit.** The guarantee covers Flink's *internal* state. Extending it to external sinks needs idempotent writes or a transactional sink, which is exactly the choice above.

The classic case study is the [ad-click aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator), which counts ad clicks per minute for billing. Late clicks and watermarks force an honest decision about lateness. A nightly batch *"true-up"* job then checks the approximate real-time numbers against the complete event log.

That setup is a practical example of a known architecture debate. A *lambda* architecture runs a batch layer next to the stream layer and combines the two. A *kappa* architecture keeps only the stream and replays the log when it needs to recompute.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Two traps that sink interviews.**

- **Using processing time for business logic.** If you bucket events by the wall clock, your very next deploy or backlog drain fabricates a traffic spike that never happened. Bill and alert on **event time**.
- **Believing "exactly-once" means a side effect happens once.** Checkpointing guarantees that only *inside* the framework. An external database write or email from a restarted task happens **twice**, unless you add idempotent writes or commit the offset and output atomically. Say "effectively-once" and name the mechanism.

</div>

Other classics:

- **Replacing a stream–stream join with a copied field.** Copying search fields into the click event silently drops searches with no click. Your click-through rate is wrong, and you won't notice.
- **Ignoring order across partitions.** Order holds *within* a partition, not across. If two related events land in different partitions, your join is nondeterministic. Send them to the same partition with a shared key.
- **Unbounded state.** A sliding window or a stream–stream join holds events until the window closes. With large windows on a high-throughput stream, you will run out of memory <abbr title="[DDIA2 p. 522]">[i]</abbr>.
- **The follow-up interviewers love:** *"A click arrives 20 minutes late — where does it go?"* The senior answer covers three things: bucketing by event time, the watermark that already closed the window, and the explicit choice to drop or correct.

---

## ✅ Check yourself

```quiz
{"prompt": "A window covers event-time [12:00, 12:05). The watermark has already advanced past 12:05 and the window fired. An event with event-time 12:03 now arrives (processing time 12:08). Under event-time windowing with watermarks, what happens to it?", "options": ["It is placed in the currently-open window because it arrived now", "It is a straggler for the already-closed [12:00,12:05) window; it is dropped (and counted) or triggers a correction", "It is silently added to [12:00,12:05) with no other effect, since event time is authoritative", "It resets the watermark back to 12:03"], "answer": "It is a straggler for the already-closed [12:00,12:05) window; it is dropped (and counted) or triggers a correction"}
```

```quiz
{"prompt": "You measure requests/second by processing time. You redeploy the consumer; it was down for two minutes and drains its backlog on restart. What do you see, and why?", "options": ["A flat line, because event time and processing time always agree", "A dip during the outage only, then normal", "A large false spike as the backlog drains, because processing time mismeasures when events actually happened", "Nothing unusual, because watermarks correct for it automatically"], "answer": "A large false spike as the backlog drains, because processing time mismeasures when events actually happened"}
```

```quiz
{"prompt": "Your Flink job has exactly-once checkpointing enabled and writes a row to an external SQL database per event. A task crashes and restarts from the last checkpoint. Without any extra measures, what is the risk?", "options": ["No risk: exactly-once covers the external database write automatically", "The external write may be applied twice, because framework exactly-once only covers internal state", "The database write is skipped entirely on restart", "The checkpoint is corrupted and the job cannot restart"], "answer": "The external write may be applied twice, because framework exactly-once only covers internal state"}
```

```quiz
{"prompt": "You must compute click-through rate = clicks joined to their originating searches. Why is embedding the search details inside each click event NOT a valid substitute for a stream-stream join?", "options": ["It uses too much memory", "It would miss searches that produced no click, so the denominator is wrong", "Embedded fields cannot be serialized in Kafka", "It forces processing-time windows"], "answer": "It would miss searches that produced no click, so the denominator is wrong"}
```

<details>
<summary>Why is "exactly-once" better described as "effectively-once"?</summary>

Because records genuinely *are* processed more than once. A task that crashes and restarts reads and runs every message since its last checkpoint again. The system guarantees only that the *visible effect* is as if each record were processed a single time. "Exactly-once" describes the outcome, not the number of executions, so DDIA prefers "effectively-once" as the more honest term <abbr title="[DDIA2 p. 527]">[i]</abbr>.

</details>

<details>
<summary>Why does keeping heterogeneous stores in sync with CDC beat dual writes?</summary>

**Dual writes** let each store decide its own ordering. Two concurrent writes can land in opposite orders and leave the stores permanently and *silently* inconsistent, with no error raised <abbr title="[DDIA2 pp. 501–502]">[i]</abbr>.

**CDC** makes the source database the single leader, and its replication log fixes the commit order. Every derived store is a follower that applies the same changes in the same order.

The log also contains faults. A slow follower just lags and catches up, whereas a distributed transaction across the stores would abort everyone on any single failure <abbr title="[DDIA2 pp. 503–504, 544]">[i]</abbr>.

</details>

<details>
<summary>When would you deliberately choose processing time over event time?</summary>

When lag is reliably negligible and the answer only needs to be approximate. A coarse operations dashboard is a good example: a rough "events in the last minute we saw" is good enough, and you avoid the complexity of watermarks.

The moment the number feeds billing, alert thresholds, or anything you re-run over historical data, switch to event time. Processing time isn't reproducible, and it misbehaves under any backlog <abbr title="[DDIA2 pp. 518–519]">[i]</abbr>.

</details>

---

## 🔬 PoC — Proof of concepts

Watermarks, windows and exactly-once are easiest to believe once you see the engines that implement
them:

- [Apache Flink](https://github.com/apache/flink) — the reference stateful stream processor: event
  time, watermarks, windowing and checkpointed exactly-once, all first-class.
- [Apache Beam](https://github.com/apache/beam) — the Dataflow model in code (windowing, triggers,
  allowed lateness); the clearest expression of the concepts this lesson names.
- [Apache Kafka](https://github.com/apache/kafka) — the log that most streams flow through, and (via
  Kafka Streams) a lighter processing model worth contrasting with Flink's.

---

## 📚 Sources

DDIA2 ch. 12 pp. 487–529 · DDIA2 ch. 13 pp. 539–579 · [web: Apache Flink docs] (the term *"watermark"*; DDIA describes the mechanism without naming it)
