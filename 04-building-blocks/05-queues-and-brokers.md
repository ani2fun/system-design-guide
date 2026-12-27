---
title: "Queues & Brokers"
summary: "The async backbone: how message queues and log-based brokers decouple producers from consumers, and how to reason about delivery, ordering, and replay."
essential: true
---

# 📮 Queues & Brokers

> **Prerequisites:** [Replication](/synapse/system-design-from-first-principles/distributed-data/replication), [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) | **You'll be able to:** choose between a traditional message queue and a log-based broker for a given workload; reason honestly about at-most-once, at-least-once, and *"exactly-once"* delivery; and explain how partitioning trades throughput against ordering.

---

## 🤷 Why Bother?

Picture a checkout service. A customer clicks *"Buy,"* and six things need to happen: charge the card, decrement inventory, email a receipt, notify the warehouse, update the recommendation model, and refresh the analytics dashboard.

If the web request does all six itself, the customer stares at a spinner for two seconds. If the email provider is having a bad day, the *purchase itself* fails because a non-critical step timed out. You have tied the customer's experience to the slowest, flakiest thing in the building.

**Worse, load is spiky.**

A flash sale sends ten thousand orders in a minute. Your fraud-scoring service can process two thousand per minute. If every order calls it and waits for an answer, the extra eight thousand requests don't stand politely in line.

They pile up as open connections, exhaust thread pools, and take down the whole tier. A direct call ties the *rate* at which work arrives to the *rate* at which you can do it. When those two numbers disagree, something breaks.

You want a shock absorber between *"something happened"* and *"something processed it."* It's a place to put work, so the producer can move on and the consumer can catch up at its own pace. That shock absorber is a **queue**, and the server that manages it is a **broker**.

---

## 💡 Intuition first

A queue is a buffer with a door on each end. Producers drop messages in one end, and consumers pull them out the other. It works like the order rail in a restaurant kitchen. The waiter clips up a ticket and goes back to the tables. The cooks take tickets when they're ready.

The moment the checkout service hands *"order #4471 placed"* to the broker, it's done. It returns *"success"* to the customer in milliseconds and never waits for the receipt email. The email service reads from the queue whenever it's ready. If it's slow, messages simply accumulate, and nobody upstream notices.

This buys you four things. Interviewers probe each one, so name them separately:

- **Decoupling.** The producer doesn't know who consumes, how many consumers there are, or whether they're even online. You can add a new consumer, say a fraud auditor, without touching the checkout code.
- **Buffering bursts.** The flash-sale spike lands in the queue, not on the consumer's thread pool. The consumer drains it at a steady two thousand a minute, while the queue grows and then shrinks.
- **Load smoothing.** The consumer works at its own pace, so you size it for the *average* rate, not the *peak*. That can be the difference between paying for ten machines and paying for one hundred.
- **Retries and durability.** If a consumer crashes in the middle of a message, a good broker hands that message to someone else rather than dropping it. The broker is a database optimized for streams of messages <abbr title="[p. 491]">[i]</abbr>. It keeps the messages safe, so clients can connect, disconnect, and crash without losing work.

A message here is an **event**: a small, self-contained, immutable record that something happened at a point in time, usually with a timestamp <abbr title="[p. 488]">[i]</abbr>. Producers publish events to a named **topic**, which groups related events, like `orders` or `clicks` <abbr title="[pp. 488–489]">[i]</abbr>. Consumers subscribe to topics.

If you remember one sentence, make it this: *a queue lets the sender move on and the receiver catch up.* Brokers implement that sentence in two very different ways, and the difference decides half your design.

---

## ⚙️ How it works

What happens when a producer outpaces its consumers? A messaging system has exactly three options <abbr title="[p. 489]">[i]</abbr>:

- **Drop messages.** That's legitimate for some data. A metrics agent that sends UDP packets can happily lose the occasional reading, because an approximate counter is fine <abbr title="[pp. 490–491]">[i]</abbr>. For anything you must not lose, it's off the table.
- **Apply backpressure.** Block the producer from sending more until there's room. Unix pipes and TCP do this with a small, fixed buffer.
- **Buffer them in a queue.** Most brokers choose this. They let the queue grow, as far as the disk allows, and let consumers work at their own pace. The producer waits only for the broker to accept the message, not for anyone to process it <abbr title="[p. 491]">[i]</abbr>.

Given that a broker buffers, two design questions remain. How do *multiple* consumers share a topic? And what happens when a consumer *crashes*? The answers split brokers into two families.

### 🔀 Family 1 — traditional message queues (AMQP/JMS style)

This is the classic model behind RabbitMQ, ActiveMQ, IBM MQ, Amazon SQS, and Google Cloud Pub/Sub <abbr title="[pp. 491–492]">[i]</abbr>. The broker tracks the state of **each individual message**. When several consumers subscribe to one topic, you can arrange them in two ways <abbr title="[pp. 492–493]">[i]</abbr>:

- **Load balancing:** each message goes to *one* of the consumers. You spread expensive work across a pool, and more consumers means more throughput. This is the *"competing consumers"* pattern.
- **Fan-out:** each message goes to *every* consumer, so several subsystems each get their own copy of the stream.

To survive crashes, the broker uses **acknowledgments** (acks). It delivers a message, waits for the consumer to say *"done processing,"* and only then deletes it.

If the ack never arrives because the consumer died, the broker delivers that message to another consumer <abbr title="[p. 493]">[i]</abbr>. So **the read is destructive**. Once a message is processed and acked, it's gone, and you can't rewind and read it again.

That has a subtle consequence. Load balancing plus redelivery inevitably **reorders** messages. Suppose consumer 2 takes message m3 and crashes. When m3 is redelivered, it arrives *after* m4, which another consumer already handled <abbr title="[p. 494]">[i]</abbr>.

If the work items don't depend on each other, that's fine. When order matters, you need a separate queue per consumer, which gives up the load balancing.

This family shines for **task queues / asynchronous RPC**: expensive, independent units of work, where parallelism matters and strict order does not <abbr title="[p. 529]">[i]</abbr>. Resize this image, transcode that video, score this transaction for fraud.

### 🪵 Family 2 — log-based brokers (Kafka style)

Kafka and Amazon Kinesis take the opposite stance <abbr title="[p. 497]">[i]</abbr>. (Google Cloud Pub/Sub appears in both families: its architecture is similar to these, but it gives you a JMS-style API rather than a log.) The broker doesn't track each message and delete it on ack.

It keeps an **append-only log**: a sequence of records on disk. A producer appends to the end. A consumer reads in order and, when it reaches the end, waits for more, exactly like `tail -f` on a file <abbr title="[p. 496]">[i]</abbr>. Reading does *not* delete anything.

The first family is a stack of tickets: you take one, and it's gone. The second is a ship's logbook. Many people can read it, each with their own bookmark, and the pages stay.

**A single disk would limit throughput, so the log is sharded.**

Kafka calls a shard a **partition**. A topic is a group of partitions that carry the same kind of message <abbr title="[p. 496]">[i]</abbr>. Within a partition, the broker stamps each message with an ever-increasing number, its **offset**. Two guarantees follow, and the whole model rests on them <abbr title="[pp. 496–497]">[i]</abbr>:

1. **Messages within a partition are totally ordered.**
2. **There is no ordering guarantee across partitions.**

**Consumer groups** combine load balancing and fan-out <abbr title="[p. 493]">[i]</abbr>:

- *Within* one group, the partitions are divided among the consumers, and each partition goes to exactly one consumer. So the group shares the load.
- *Across* groups, every group receives every message. That gives you fan-out.

The unit of parallelism is the *whole partition*, not the individual message. So the number of consumers that can usefully share a topic is capped at the number of partitions <abbr title="[p. 497]">[i]</abbr>.

A consumer reads a partition strictly in order, so the broker doesn't need an ack for every message. It periodically records a single **consumer offset**, the position the consumer has processed up to.

Everything below the offset is done, and everything above is unseen <abbr title="[p. 498]">[i]</abbr>. This is really single-leader replication in disguise. The broker is the leader, the consumer is a follower, and the offset is its log sequence number <abbr title="[p. 498]">[i]</abbr>.

Here's the log-based broker in one picture. Three producers write to three partitions by key, and two consumer groups read the same log at independent offsets:

```d2
direction: right
classes: {
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

producers: Producers {
  p1: "order-svc (key=A)" {class: svc}
  p2: "order-svc (key=B)" {class: svc}
  p3: "order-svc (key=C)" {class: svc}
}

topic: "Topic: orders (append-only log)" {
  part0: "Partition 0  [0][1][2][3][4]→" {class: data}
  part1: "Partition 1  [0][1][2]→" {class: data}
  part2: "Partition 2  [0][1][2][3]→" {class: data}
}

groupA: "Consumer group: fulfillment" {
  ca0: "consumer 0  offset=3" {class: async}
  ca1: "consumer 1  offset=2" {class: async}
}

groupB: "Consumer group: analytics" {
  cb0: "consumer 0  offset=0 (replaying)" {class: async}
}

producers.p1 -> topic.part0: hash(key)
producers.p2 -> topic.part1: hash(key)
producers.p3 -> topic.part2: hash(key)

topic.part0 -> groupA.ca0: assigned
topic.part1 -> groupA.ca1: assigned
topic.part2 -> groupA.ca0: assigned

topic.part0 -> groupB.cb0: full topic
topic.part1 -> groupB.cb0
topic.part2 -> groupB.cb0
```

Two groups reading the same partitions at different offsets is the whole point. `fulfillment` is near the head, processing live orders. `analytics` has gone back to offset 0 to recompute yesterday's numbers. Neither disturbs the other.

### 💾 Disk, retention, and replay

The broker splits the log into **segments**, and it deletes or archives old ones according to a retention policy. Kafka's default is roughly seven days. So the log is a large on-disk **circular buffer**: it holds a fixed window of history and discards the oldest when full <abbr title="[p. 498]">[i]</abbr>.

How large is that window? A single 20 TB drive writing sequentially at ~250 MB/s takes about 22 hours to fill. So even one disk buffers most of a day's messages, and real deployments keep days to weeks <abbr title="[p. 499]">[i]</abbr>.

Many brokers now also use **tiered storage**: they serve old messages from cheap object storage, so local disk no longer limits retention <abbr title="[p. 499]">[i]</abbr>.

Retention is what makes **replay** possible, and it is the single biggest practical difference from a traditional queue. The consumer controls the offset, and reads don't delete anything. So you can point a consumer at yesterday's offset and reprocess everything, any number of times, with new code <abbr title="[pp. 499–500]">[i]</abbr>.

You can also start a fresh consumer to debug production traffic without disturbing anyone. If it crashes, it leaves behind nothing but its last offset <abbr title="[p. 499]">[i]</abbr>. The log makes messaging behave like repeatable batch processing.

---

## ⚖️ Trade-offs

The two families don't so much compete as suit different jobs. This is the table to memorize:

| | Traditional message queue (AMQP/JMS) | Log-based broker (Kafka) |
| --- | --- | --- |
| **Message after delivery** | Deleted on ack (destructive read) | Retained until retention expires (non-destructive) |
| **Unit of parallelism** | Individual message → any consumer | Whole partition → one consumer per group |
| **Max useful consumers per topic** | Many (per-message competing consumers) | ≤ number of partitions |
| **Ordering** | Reordered by load-balance + redelivery | Total order *within* a partition; none across |
| **Replay** | Not possible — gone after ack | Trivial — rewind the offset |
| **Slow message** | Redelivered elsewhere; others proceed | Head-of-line blocks the rest of its partition |
| **Best for** | Expensive, independent tasks; async RPC; per-message parallelism | High throughput; ordered, fast-per-message; multiple independent consumers; replay/analytics |

DDIA's rule of thumb sums it up <abbr title="[p. 497]">[i]</abbr>:

- **JMS/AMQP-style brokers** suit messages that are expensive to process, where you want message-by-message parallelism and ordering isn't critical.
- **Log-based brokers** suit high throughput with fast processing per message, where ordering matters and you want durable, replayable delivery to many subscribers.

---

## 🔢 Numbers that matter

A few figures help in capacity conversations (see [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) for how to use them):

- **How long the log lasts.** One 20 TB drive at ~250 MB/s sequential write fills in ~22 hours <abbr title="[p. 499]">[i]</abbr>. On a single disk under full load, that's how long a consumer can be down before it loses data. It's also why *"keep 7 days"* is comfortable, not heroic.
- **Kafka throughput, order of magnitude.** A single broker handles roughly up to a million messages/second. It stores anywhere from ~1 TB to tens of TB, depending on its disks. Keep messages under ~1 MB, and put big blobs in object storage and pass a pointer. These are rough interview figures, not guarantees, so say so.
- **Replication factor 3** is the common durability default. Each partition has three copies, so two nodes can fail without losing the data. This ties back to [Replication](/synapse/system-design-from-first-principles/distributed-data/replication), because a partition is a single-leader replicated log.
- **Partition count** is the real scaling control, and it's hard to change. It caps consumer parallelism (≤ partitions per group <abbr title="[p. 497]">[i]</abbr>). Changing it later also changes which partition a key hashes to. Size it for peak *and* future growth.

---

## 🏭 In production

**Two systems dominate real event pipelines, and they sit at opposite ends.**

**Kafka** is the default log-based broker. LinkedIn built it, and it now backs order pipelines, activity streams, metrics firehoses, and change-data-capture at countless companies. It wins at scale for a mechanical reason. Sequential disk appends, batching, and compression (Snappy/LZ4/GZIP) push throughput into the millions of messages per second, even though it writes everything to disk. An ordinary Kafka consumer group has *no* built-in dead-letter queue or automatic retry per message. Teams build those in the consumer, and you should name that cost in an interview. (Share groups, production-ready since Kafka 4.2, add acknowledgments and delivery counts per record. See [Kafka](/synapse/system-design-from-first-principles/key-technologies/kafka).)

**Amazon SQS** is a managed traditional queue with built-in visibility timeouts, redelivery, and native dead-letter queues. That's exactly why the [web crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler) design picks SQS over Kafka. It gives up replay and gets retries and poison-message handling out of the box.

**The partition key is often the whole design.** The [ad-click aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator) puts a log-based broker at its core. Clicks land in Kafka partitioned by ad ID, so all events for one ad stay ordered in one partition. A stream processor reads them to keep rolling counts, and it can replay to recompute a window after a bug or a late correction.

Pick the wrong key, and you lose either ordering or parallelism. When one ad goes viral, its partition becomes a **hot partition**: a single overloaded shard while the rest sit idle. The standard remedies are salting the key, using a compound key, or applying backpressure.

**Consumer lag is the metric to watch.** In a log-based broker, a slow consumer doesn't threaten anyone else. It just falls behind. The only risk is falling so far behind that its offset points into a segment that's already been deleted. At that point, it silently *misses* messages <abbr title="[p. 498]">[i]</abbr>.

**Consumer lag** is the head offset minus the committed offset, per partition. It's the single most important metric to alarm on for any Kafka pipeline. Rising lag warns you that a consumer can't keep up, long before it starts losing data.

---

## 🪤 Pitfalls & interview traps

**The *"exactly-once"* myth.** Interviewers set this trap most often. There are three honest delivery guarantees:

- **At-most-once:** fire and forget. The producer sends and never retries, so a lost message is simply lost. You get no duplicates, but you may lose data. It's fine for a metrics reading and fatal for a payment.
- **At-least-once:** retry until acknowledged. No message is ever lost, but one can be delivered *more than once*. In the classic case, the consumer processes a message, then crashes before recording its offset. On restart, it processes that message again <abbr title="[p. 498]">[i]</abbr>. This is the default you should assume.
- **"Exactly-once":** this sounds ideal, but it's *almost always* marketing for **at-least-once delivery plus an idempotent consumer**. The message may arrive several times, and you make reprocessing harmless.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **True end-to-end "exactly-once delivery" is a myth.** DDIA is blunt that "effectively-once" is the more honest term <abbr title="[p. 527]">[i]</abbr>. Records *are* processed multiple times, but the visible effect is as if they weren't.

Frameworks like Flink give exactly-once *for state inside the framework*. But once an effect leaves that boundary (a database write, an email, a call to another service), a retried task performs it **twice** <abbr title="[p. 527]">[i]</abbr>. You can close the gap in two ways:

- **Atomic commit.** The outputs and the offset commit together, all or nothing. It's the two-phase-commit idea, kept efficient by staying inside one framework <abbr title="[pp. 527–528]">[i]</abbr>.
- **Idempotence.** This is far more common in practice: make the operation safe to repeat. Deleting a key is naturally idempotent. Incrementing a counter is not, but you can tag each write with the message's offset and skip any offset you've already applied <abbr title="[p. 528]">[i]</abbr>.

If an interviewer says "exactly-once," ask: *delivery, or effect?* Then design for idempotent effects.

</div>

Here's at-least-once in action: a missed ack, a redelivery, and an idempotent consumer that drops the second copy:

```mermaid
sequenceDiagram
    autonumber
    participant P as Producer
    participant B as Broker
    participant C as Consumer
    participant DB as Store (dedup by msgId)
    P->>B: publish(order-4471, msgId=abc)
    B->>C: deliver(order-4471, msgId=abc)
    C->>DB: has abc been applied?
    DB-->>C: no
    C->>DB: apply effect + record msgId=abc
    Note over C,B: consumer crashes before sending ack
    C--xB: (ack never arrives)
    Note over B: ack timeout → redeliver
    B->>C: re-deliver(order-4471, msgId=abc)
    C->>DB: has abc been applied?
    DB-->>C: yes — already applied
    Note over C: skip effect (idempotent)
    C->>B: ack(abc)
    B->>B: advance offset past abc
```

**Ordering is only within a partition.** This is the second most common trap. Candidates say *"Kafka gives ordered delivery"* and stop. It gives total order *within a partition* and *none* across partitions <abbr title="[pp. 496–497]">[i]</abbr>. If order matters for an entity, such as one user, one account, or one ad, send all its events to the *same* partition. Use a natural key (user ID, account ID) as the **partition key** <abbr title="[p. 498]">[i]</abbr>. Get this wrong, and two events for the same account can land in different partitions and be processed out of order.

**Poison messages and dead-letter queues.** Some messages reliably crash their consumer, like a malformed record or a missing JSON field. The broker redelivers the message, the consumer crashes again, and it loops forever. That burns resources or, under strict ordering, blocks *everything* behind it <abbr title="[pp. 494–495]">[i]</abbr>.

The fix is a **dead-letter queue (DLQ)**. After N failed attempts, you move the message to a separate, monitored queue. An operator can inspect, fix, or drop it while the main flow continues <abbr title="[p. 495]">[i]</abbr>.

It's the post office's undeliverable-mail bin. Traditional brokers like SQS have DLQs built in; with Kafka, you build the retry count and the redirect yourself.

**Head-of-line blocking.** In a log-based broker, one slow message stalls every message behind it in the same partition, because consumers read a partition strictly in order <abbr title="[p. 497]">[i]</abbr>. If a few slow items must not hold up everything else, use a traditional queue, which hands other messages to other consumers. Or use more partitions.

---

## ✅ Check yourself

```quiz
{"prompt": "You're designing a pipeline that must (a) let an analytics job reprocess the last 3 days of events after a logic fix, and (b) guarantee all events for a given account are processed in order. Which broker model fits, and how?", "options": ["Traditional message queue; rely on ack ordering", "Log-based broker; partition by account ID", "Traditional message queue with a dead-letter queue", "Log-based broker with a single partition for the whole topic"], "answer": "Log-based broker; partition by account ID"}
```

```quiz
{"prompt": "A consumer processes a message, performs a database write, then crashes before its offset is recorded. On restart it processes the same message again. Which delivery semantic is this, and what makes the duplicate harmless?", "options": ["At-most-once; nothing needed", "At-least-once; an idempotent consumer (e.g. dedupe by message ID)", "Exactly-once, guaranteed by the broker", "At-least-once; increasing the ack timeout"], "answer": "At-least-once; an idempotent consumer (e.g. dedupe by message ID)"}
```

```quiz
{"prompt": "In a Kafka topic with 6 partitions, what is the maximum number of consumers in a single consumer group that can actively share the load?", "options": ["Unlimited", "6", "3", "1"], "answer": "6"}
```

```quiz
{"prompt": "Which statement about ordering in a log-based broker is correct?", "options": ["All messages in a topic are globally ordered", "Messages are ordered within a partition, but not across partitions", "Ordering is guaranteed only after log compaction", "Consumer groups guarantee cross-partition ordering"], "answer": "Messages are ordered within a partition, but not across partitions"}
```

<details>
<summary>Why does a log-based broker let you run a throwaway debugging consumer against production traffic without risk, when a traditional queue does not?</summary>

**In a log-based broker,** reads are **non-destructive**, and each consumer group tracks its **own** offset. A new debug consumer joins as its own group, reads from whatever offset it likes (even offset 0), and advances only its own position. It never removes messages or affects other consumers. If it crashes, it leaves behind only its offset <abbr title="[p. 499]">[i]</abbr>.

**In a traditional queue,** reading and acking a message *deletes* it. A second consumer on the same queue would steal messages from the real one, and you can't re-read what's already gone <abbr title="[p. 495]">[i]</abbr>.

</details>

<details>
<summary>Your consumer's lag on one partition is climbing steadily while the others stay flat. What's likely happening, and what are your levers?</summary>

One partition is receiving far more traffic than the rest: a **hot partition**. The usual cause is a skewed partition key, such as one viral ad or one huge account. The consumer assigned to it can't keep up, so its committed offset falls further behind the head.

You have four levers:

- Change the partition key to spread the hot entity (salting, or a compound key).
- Add partitions and rebalance. That's costly, and it changes which partition each key maps to from then on.
- Give the single overloaded consumer more resources.
- Apply backpressure upstream.

What you *cannot* do is add more consumers to the same group to help with that one partition. Exactly one consumer per group reads each partition <abbr title="[p. 497]">[i]</abbr>.

</details>

---

## 🔬 PoC — Proof of concepts

The three broker designs, in code you can read: log, queue, and lightweight bus:

- [Apache Kafka](https://github.com/apache/kafka) — the partitioned, replicated *log*: consumer
  groups, offsets and retention, which is why it doubles as a stream-processing substrate.
- [RabbitMQ](https://github.com/rabbitmq/rabbitmq-server) — the classic *queue* broker (AMQP):
  exchanges, bindings, acknowledgements and dead-letter queues, the work-distribution model.
- [NATS](https://github.com/nats-io/nats-server) — the lightweight end: subject-based pub/sub with an
  optional persistent log (JetStream); useful for seeing how little a broker can be.

---

## 📚 Sources

DDIA2 ch. 12 pp. 488–500 (messaging systems, acknowledgments & redelivery, log-based brokers, consumer offsets, replay), pp. 527–528 (delivery semantics, atomic commit, idempotence) · Related: [Stream Processing](/synapse/system-design-from-first-principles/building-blocks/stream-processing), [Ad-Click Aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator), [Web Crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler)
