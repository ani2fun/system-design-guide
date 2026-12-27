---
title: "Kafka"
summary: "An append-only log split into partitions — how that one choice gives you ordering, replay and a hard ceiling on consumer parallelism, and what you must build yourself because Kafka won't."
essential: true
---

# 🪵 Kafka

> **Prerequisites:** [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers), [Sharding & Consistent Hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing) | **You'll be able to:** explain why a consumer group can never have more workers than partitions; choose an `acks` setting and an offset-commit point and defend both; and build the retry path a consumer group does not give you.

---

## 🤷 Why Bother?

**A traditional message queue deletes a message once somebody has read it.**

That single behavior decides a surprising amount:

- A second team can't consume the same stream, because the message is gone.
- You can't fix a bug on Tuesday and replay Monday's data.
- The broker must track an acknowledgment for every single message.

Kafka makes the opposite choice: **reading does not delete**. Replay, independent consumers, the partition limit, and the ordering rules all follow from that one decision.

---

## 💡 Intuition first

**Think of a ship's logbook rather than an inbox.**

An inbox is a pile you work through and empty. Once you've handled an item, it's gone. A logbook is written in order and never erased. Any number of people can read it at once, and each keeps their own bookmark.

Kafka is the logbook. A producer appends to the end. A consumer reads forward and remembers its position. Two teams reading the same log don't interfere, because neither one removes anything.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The bookmark is the whole trick.** The broker doesn't need an acknowledgment for every message. It only records **consumer offsets** from time to time. A consumer reads in order, so everything below the offset is processed and everything above is unseen <abbr title="(p. 498)">[i]</abbr>. One number replaces all that bookkeeping.

</div>

**One logbook is not enough, so Kafka splits it.**

A single log lives on a single disk and can't outgrow it. Kafka shards a topic into **partitions**, each an independent append-only sequence <abbr title="(p. 496)">[i]</abbr>. That's where the throughput comes from, and it's also the source of every constraint below.

---

## ⚙️ How it works

### 🧱 Partitions, offsets and the ordering rule

Within one partition, the broker gives each message an ever-increasing **offset**, and messages are **totally ordered**. Across partitions, there is **no ordering guarantee at all** <abbr title="(pp. 496–497)">[i]</abbr>.

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
prod: "Producer\npartition key decides the partition" {class: client}
topic: "Topic: orders  ·  replication factor 3" {
  style: {stroke: "#9333ea"; stroke-dash: 4; fill: "#faf5ff"}
  p0: "partition 0  (leader)\n0 1 2 3 4 ->" {class: async}
  p1: "partition 1  (leader)\n0 1 2 ->" {class: async}
  p2: "partition 2  (leader)\n0 1 2 3 ->" {class: async}
}
foll: "Follower replicas\non other brokers" {class: async}
cg1: "Consumer group: billing\nat most 3 workers" {class: svc}
cg2: "Consumer group: analytics\nits own offsets, reads everything" {class: svc}
prod -> topic.p0: "key hash"
prod -> topic.p1
prod -> topic.p2
topic.p0 -> foll: "replicate; acks=all waits for these" {style.stroke-dash: 3}
topic.p0 -> cg1: "offset 4"
topic.p1 -> cg1
topic.p2 -> cg1
topic.p0 -> cg2: "offset 1 — its own bookmark"
```

People miss the consequence: **you buy ordering with the partition key**. The topic doesn't give it to you. To keep a user's events in order, make the user ID the partition key <abbr title="(p. 498)">[i]</abbr>. Choose a random key, and you have thrown ordering away.

The key is also your biggest performance lever. Even distribution turns partitions into real parallelism. A skewed key piles traffic onto one partition while the rest idle.

### 👥 Consumer groups, and the ceiling they carry

A consumer group shares a topic among its members. Two different groups each receive **every** message <abbr title="(p. 493)">[i]</abbr>. So one mechanism covers both *"share the work"* and *"send it to independent teams."*

The sharing is coarse, though. Kafka assigns whole partitions to members, so **a group can have at most as many working members as the topic has partitions** <abbr title="(p. 497)">[i]</abbr>. It's like a supermarket with six checkout lanes. A seventh cashier has nowhere to stand.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **You choose the partition count early and regret it late.** A consumer group can never put more than 6 workers on a topic with 6 partitions, however far behind it falls.

You can add partitions later, but that changes which partition a key lands in. It breaks the per-key ordering that you chose the partition key to protect.

</div>

**Newer Kafka offers another option: share groups.** They have been production-ready since Kafka 4.2. Several consumers can read the same partition, each record is acknowledged individually, and Kafka counts delivery attempts [web: Apache Kafka 4.2.0 release announcement]. A share group can have more workers than partitions, but it gives up the strict ordering of a consumer group. It turns a Kafka topic into something closer to a traditional queue. The rest of this lesson describes ordinary consumer groups.

### 🛡️ Durability: replication and the `acks` setting

Kafka replicates each partition across brokers. One **leader** takes writes, and **followers** copy them. A replication factor of 3 is the common choice. With two followers, one broker can die, and a follower takes over with the data intact.

The producer's `acks` setting decides how much of that replication you wait for. It trades latency directly against durability:

| `acks` | The producer waits for | You lose a message when |
| --- | --- | --- |
| `0` | nothing — fire and forget | anything goes wrong at all |
| `1` | the leader's own write | the leader dies before followers copy it |
| `all` | every in-sync replica | you would need to lose every replica |

When people say Kafka has strong durability, they mean `acks=all` with replication factor 3. Two details earn you credit in an interview:

- **`acks=all` has been the producer's default only since Kafka 3.0** [web: KIP-679]. Before that, the default was `acks=1`, and plenty of older code and advice still assumes it.
- **"All" means all *in-sync* replicas.** If followers fall behind, that set can shrink to the leader alone. Set `min.insync.replicas=2`, so that Kafka refuses a write unless at least two replicas have it.

Kafka is built to stay up, and a replicated partition survives the loss of a broker. So *"what if the cluster goes down?"* is the least interesting question about it. **A failing consumer is far more likely**, and that's where the real design decisions are.

### 📍 When to commit the offset — the decision people get wrong

When a consumer commits an offset, it says *"I have processed this."* On restart, it resumes from the last committed offset. Offsets are recorded periodically, so **any work done after the last commit is repeated** <abbr title="(p. 498)">[i]</abbr>.

That makes *when* you commit a real design choice:

- **Commit before doing the work,** and a crash loses the message entirely. Nobody will process it again.
- **Commit after the work is durable,** and a crash merely repeats it. That's safe if the consumer is idempotent.

The second is almost always right. It's like crossing an item off your list *after* you've done it. It also teaches a useful rule: **keep consumer work small**. The more a consumer does between commits, the more it repeats after a failure.

[The web crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler) splits fetching from parsing for exactly this reason. A crash while parsing doesn't download the page again.

### 🔁 Retries: the part a consumer group does not give you

This gap surprises people.

**On the producer side, Kafka helps.** Producers retry automatically on brief network or broker errors. **Idempotent producer mode** stops a retry from writing the message twice when the first attempt succeeded but looked like a failure. It has also been on by default since Kafka 3.0 [web: KIP-679].

**On the consumer side, a consumer group gives you nothing.** There is no built-in redelivery or backoff for a failed message. <abbr title="Amazon Simple Queue Service — a managed queue that ships redelivery and dead-lettering as features">SQS</abbr>, by contrast, redelivers failed messages and supports dead-letter queues. With Kafka, you build the standard pattern yourself:

1. The main consumer fails to process a message.
2. It publishes that message to a **retry topic**, which a separate worker reads with backoff.
3. After N attempts, the message moves to a **<abbr title="Dead Letter Queue — a holding topic for messages that failed every retry, kept for inspection rather than dropped">DLQ</abbr>**, where an operator can inspect, fix, or replay it.

DDIA describes the same idea. Dead letter queues unblock consumers by moving the poison message aside, where someone can drop, fix, or reprocess it <abbr title="(p. 495)">[i]</abbr>. This is a legitimate reason to pick a managed queue instead. If redelivery and a dead-letter path are most of what you need, <abbr title="Amazon Simple Queue Service">SQS</abbr> gives you both with no code to write.

### ♻️ Retention makes replay possible — and bounded

Kafka splits the log into **segments** and deletes or archives old ones. So the log is a bounded buffer on disk that discards old messages when full <abbr title="(p. 498)">[i]</abbr>. The default retention is **7 days**, and you can tune it by time or by bytes.

Two things follow:

- **You can replay for as long as retention holds.** That's what lets you fix a consumer and run it again over history.
- **A consumer that falls behind by more than the retention window skips data permanently.** Those messages are simply gone.

### 📦 Message size, and the blob anti-pattern

You can configure the maximum message size, but the practical advice is to stay **under about 1 MB** for the sake of memory and network.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Never put large blobs in Kafka.** In a tempting version of [YouTube](/synapse/system-design-from-first-principles/case-studies/youtube), you push uploaded videos into a topic so transcoding workers can pull them. Don't.

Put the video in object storage, and publish a **pointer** (the object key) as the message. It's like handing someone a coat-check ticket instead of the coat. The message stays small, the log stays fast, and the video lives where big files belong.

</div>

Two more throughput levers are worth naming. With **batching**, the producer collects records and sends them as one request. **Compression** (GZIP, Snappy, or LZ4) shrinks them. Both trade a little latency and CPU for much better use of the network.

---

## ⚖️ Trade-offs

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Log broker (Kafka)** | Replay, many independent consumers, high throughput, per-partition ordering | Partition count caps parallelism; retention windows; you build retry yourself | High throughput, ordering matters, more than one consumer |
| **Traditional queue (SQS, JMS/AMQP)** | Per-message acknowledgement, redelivery and dead-lettering out of the box, parallelism unbounded by shards | No replay; a message is gone once consumed | Expensive per-message work, retry semantics matter more than ordering |
| **`acks=all`, replication 3** | Survives a broker loss with no data loss | Higher write latency | Anything you cannot reconstruct |
| **`acks=1`** | Lower latency | A leader failure loses recent writes | Telemetry and metrics where some loss is tolerable |
| **More partitions** | A higher ceiling on consumer parallelism | More open file handles; slower rebalances | You expect consumer count to grow |

DDIA states the broader choice as a rule of thumb <abbr title="(p. 497)">[i]</abbr>:

- **JMS/AMQP-style queues** suit messages that are expensive to process, where ordering matters less.
- **Log-based brokers** suit high throughput with fast processing, where ordering is important.

---

## 🔢 Numbers that matter

| Quantity | Value |
| --- | --- |
| Log-broker throughput | millions of messages/second, despite writing everything to disk <abbr title="(p. 497)">[i]</abbr> |
| Per-broker throughput | up to ~1M messages/second |
| End-to-end latency | 1–5 ms |
| Recommended message size | under ~1 MB |
| Default retention | 7 days |
| Common replication factor | 3 |
| Retention per broker | up to ~50 TB |
| Shard the cluster when | ~800k messages/second, or ~200k partitions |
| Max consumers in a group | **exactly the partition count** |

The per-broker figures are `industry practice`, from [Numbers Quick Reference](/synapse/system-design-from-first-principles/reference/numbers-quick-reference). The throughput claim is DDIA's. It surprises people because they expect the disk to be the bottleneck, but appending to a disk sequentially is fast.

---

## 🏭 In production

**The failure that actually pages people is consumer lag.**

Lag is the gap between the newest offset and the consumer's offset. It's the most important Kafka metric, because it can become two different problems. A small lag is latency.

A lag that exceeds the retention window is **silent data loss**. Alert on lag as a *duration*. "40 minutes behind" means something to everyone; "12 million messages" means nothing without context.

**Rebalances are the other recurring pain.** When a consumer joins or leaves, Kafka reassigns partitions across the group, and naive configurations stop all work while that happens.

A consumer that takes too long between polls is declared dead, which triggers a rebalance. That makes it slower, which triggers another. The loop looks like a broker failure, but the real cause is a slow message handler.

**Where it sits in this book.** Kafka is the concrete example behind [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers) and [Stream Processing](/synapse/system-design-from-first-principles/building-blocks/stream-processing). It carries change data in [Event-Driven, CQRS, Outbox & CDC](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc), and it takes in the clicks in [the ad-click aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator).

---

## 🪤 Pitfalls & interview traps

- **Claiming Kafka gives you global ordering.** It gives ordering per partition. Saying so before you're asked is one of the cheapest senior signals available.
- **Assuming durability needs no thought.** Strong durability needs `acks=all`, a replication factor above 1, and `min.insync.replicas` above 1. Recent producers default to the first; you still have to choose the other two.
- **Assuming consumer retries exist.** In a consumer group, they don't. If you need redelivery and a dead-letter path, build a retry topic, use a share group, or pick a queue that ships one.
- **Putting blobs in the log.** Store the object, and publish the pointer.
- **Adding partitions to fix lag without naming the cost.** It raises the ceiling *and* moves keys to new partitions, which breaks the ordering the partition key was there to protect.
- **Committing offsets before the work is durable.** That turns at-least-once into at-most-once, and the loss is silent.
- **Reaching for Kafka at low volume.** Below roughly 50k writes/second, a database table or a simple queue is less machinery. It's the same over-engineering trap as sharding too early.

---

## ✅ Check yourself

```quiz
{"prompt": "A topic has 6 partitions. You add a 10th worker to the consumer group to clear a backlog faster. What happens?", "options": ["All 10 workers share the load evenly, each taking part of every partition", "Only 6 workers get partitions; the other 4 sit idle", "Kafka automatically splits partitions to match the worker count", "The group rebalances into 10 partitions and throughput rises"], "answer": "Only 6 workers get partitions; the other 4 sit idle"}
```

```quiz
{"prompt": "A producer uses acks=1 with replication factor 3. The partition leader accepts a write, acknowledges it, then crashes before any follower copies it. What is the outcome?", "options": ["No loss — a follower is promoted and already has the message", "The message is lost, because the producer was told it succeeded before replication happened", "The producer automatically resends it when the new leader is elected", "The message is duplicated across the two surviving replicas"], "answer": "The message is lost, because the producer was told it succeeded before replication happened"}
```

```quiz
{"prompt": "A consumer fails to process a message because a downstream API is down. What does Kafka do about the retry?", "options": ["It redelivers the message with exponential backoff automatically", "Nothing — Kafka has no consumer retry; you publish to a retry topic and eventually a DLQ yourself", "It moves the message to a built-in dead letter queue after 3 attempts", "It pauses the partition until the consumer reports success"], "answer": "Nothing — Kafka has no consumer retry; you publish to a retry topic and eventually a DLQ yourself"}
```

```quiz
{"prompt": "You are designing video upload processing. Where should the video bytes go?", "options": ["Into a Kafka topic, so transcoding workers can consume them asynchronously", "Into object storage, with a Kafka message carrying the object key as a pointer", "Split into 1 MB chunks across multiple Kafka partitions", "Into a Kafka topic with compression enabled to keep messages small"], "answer": "Into object storage, with a Kafka message carrying the object key as a pointer"}
```

<details>
<summary>Retention is 7 days and a consumer group has been down for 9 days. What exactly is lost, and what should you do?</summary>

Roughly two days of messages are gone. Kafka has deleted the segments that held them, and restarting the consumer won't bring them back. On restart, the consumer's stored offset points to a range that no longer exists. The `auto.offset.reset` setting then sends it either to the earliest surviving message or to the newest.

Think of retention as a *recovery budget*, not an archive. If a consumer being down for a week must not lose data, you have two options:

- make retention longer than your worst realistic outage;
- have another consumer write the data to object storage, so it also lives somewhere durable.

</details>

<details>
<summary>Why can a log broker write everything to disk and still be faster than an in-memory queue?</summary>

Because it reads and writes sequentially, not randomly. A producer appends to the end of a segment file, and a consumer reads forward. The disk never has to seek, and the operating system's read-ahead works perfectly. Sequential disk throughput is orders of magnitude better than random.

Kafka also avoids copying data through user space when it serves reads, and the producer batches and compresses. DDIA records the outcome: log-based brokers achieve millions of messages per second *despite* writing all messages to disk <abbr title="(p. 497)">[i]</abbr>.

The lesson applies widely: "disk is slow" is mostly true for random access.

</details>

<details>
<summary>When is a traditional queue the better answer, even at scale?</summary>

When each message is expensive and independent, and retries matter more than ordering.

Suppose a job takes 30 seconds of CPU and order is irrelevant. A queue lets you run 500 workers and acknowledge messages one by one. A Kafka consumer group caps you at the partition count, so you'd have to create far too many partitions to compensate. A managed queue also gives you redelivery and dead-lettering, which you'd otherwise write yourself.

DDIA's rule of thumb is the same. Expensive work with weak ordering needs favors the traditional broker. High-throughput, fast, ordering-sensitive work favors the log <abbr title="(p. 497)">[i]</abbr>.

</details>

---

## 🔬 PoC — Proof of concepts

- [apache/kafka](https://github.com/apache/kafka) — the implementation; the on-disk log and index files are simpler than the documentation suggests.
- [Kafka design documentation](https://kafka.apache.org/documentation/#design) — the authoritative statement of the log, partition and consumer-group model, including why sequential disk access carries the throughput.
- [Kafka producer configuration reference](https://kafka.apache.org/documentation/#producerconfigs) — `acks`, `enable.idempotence`, batching and compression settings, in one place.
- [redpanda-data/redpanda](https://github.com/redpanda-data/redpanda) — a wire-compatible reimplementation; a second take on the same protocol makes clear which parts are essential and which are Kafka's history.

---

## 📚 Sources

- DDIA2 ch. 12 pp. 493–498 — consumer groups combining load balancing and fan-out (p. 493); dead letter queues (p. 495); the log as an append-only sequence (p. 496); partitions and per-partition total ordering with no cross-partition guarantee (pp. 496–497); millions of messages/second and the consumer-count ceiling equal to the shard count (p. 497); partition key for ordering, periodic offset recording, reprocessing after failover, and segment-based retention as a bounded ring buffer (p. 498).
- `[web: Apache Kafka design documentation]` — sequential I/O and the on-disk segment layout.
- `[web: Apache Kafka producer configuration]` — `acks` semantics, idempotent producer mode, batching and compression.
- Per-broker throughput, latency and retention rungs are `industry practice` figures from [Numbers Quick Reference](/synapse/system-design-from-first-principles/reference/numbers-quick-reference). The ~1 MB message-size guidance and the 7-day default retention are Kafka's documented defaults and common practice rather than DDIA claims.
- [web: <a href="https://cwiki.apache.org/confluence/spaces/KAFKA/pages/165221843/KIP-679+Producer+will+enable+the+strongest+delivery+guarantee+by+default" target="_blank" rel="noopener noreferrer">KIP-679</a>] — `acks=all` and `enable.idempotence=true` became the producer defaults in Kafka 3.0 (3.0.1 and 3.1.1 fixed a bug that left idempotence off).
- [web: <a href="https://kafka.apache.org/blog/2026/02/17/apache-kafka-4.2.0-release-announcement/" target="_blank" rel="noopener noreferrer">Apache Kafka 4.2.0 release announcement</a>] — share groups (KIP-932) are production-ready.
