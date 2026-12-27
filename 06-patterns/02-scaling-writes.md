---
title: "Scaling Writes"
summary: "When the write rate outgrows one machine: spread writes with sharding or defer them with queues and batching — and name the guarantee each move trades away."
essential: true
---

# ✍️ Scaling Writes

> **Prerequisites:** [Sharding & Consistent Hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing), [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers) | **You'll be able to:** decide whether to *spread* or *defer* a write bottleneck, diagnose and relieve a hot shard, and recognize the writes that genuinely cannot be parallelized.

---

## 🤷 Why Bother?

Scaling reads is, at heart, a copying problem. A read touches data that already exists and doesn't change it. So you make more copies (read replicas, caches, CDN edges) and point readers at whichever one is nearest or least busy. Copies are cheap, and they add up: ten replicas serve roughly ten times the read traffic. If a piece of data gets hot, you copy it more.

**Writes break every part of that story.**

A write *changes* state, so you can't satisfy it from a copy. Every copy of the data has to end up reflecting the change, or your copies disagree. That means extra copies make writes *harder*, because the write has to reach all of them.

A single record also lives in exactly one authoritative place. All writes to it funnel through one machine's disk, CPU, and network card. When writes arrive faster than that machine can durably absorb them, you're stuck. You can't copy your way out.

That's why interviewers use write scaling to separate strong candidates from the rest. *"It works for a thousand users. Now how does it handle a hundred million?"* is almost always a write question in disguise. You can usually cache the read side. The write side forces real architecture.

DDIA says sharding is for when there's *"so much data or such a high write throughput that a single node cannot handle it"* <abbr title="[DDIA2 p. 251]">[i]</abbr>. It also notes that if *only* read throughput is the problem, you don't need sharding, because read replicas are enough <abbr title="[DDIA2 p. 253]">[i]</abbr>.

---

## 💡 Intuition first

When one machine can't handle your writes, you have only two basic moves. Everything in this lesson is a version of one of them.

**Spread the writes.** If one disk can absorb 10,000 writes per second and you need 100,000, put the data on ten machines, and send each write to the machine that owns the record. Ten machines give ten times the write capacity, *if* the writes divide evenly. This is sharding, and it succeeds or fails on that "if."

**Defer the writes.** If a write doesn't have to reach the database *right now*, park it somewhere cheap and fast, such as a queue or a log. Acknowledge the client, and apply the write later at a rate the database can sustain. That turns a spiky arrival rate into a smooth drain rate. You aren't doing less work; you're doing it on your own schedule.

Think of a busy restaurant. It can open more kitchens (spread), or it can take orders on tickets and cook them in turn (defer).

Everything else is refinement:

- **Batching** is deferral plus *combining*: hold writes briefly and merge many into one.
- **Write-optimized storage engines** (LSM trees) are batching built into the database itself.
- **Relaxing a durability or consistency setting**, such as asynchronous replication or a write-behind cache, defers the *guarantee* rather than the write.

Hold onto this: **you scale writes by spreading them out or deferring them, and each move quietly trades away a guarantee.**

- Spreading trades away cheap cross-record transactions, because data that used to live together now lives apart.
- Deferring trades away durability or read-your-writes freshness, because the client hears *"OK"* before the write is safely in the database.

A senior answer doesn't stop at naming the technique. It names the guarantee it just spent.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**Definitions.**

- A **shard** (also called a partition) is a subset of the data. Each record belongs to exactly one shard <abbr title="[DDIA2 p. 251]">[i]</abbr>.
- A **hot shard** is a shard carrying a disproportionately high load.
- A **hot key** is a single key with a high load, such as a celebrity in a social network <abbr title="[DDIA2 p. 256]">[i]</abbr>.

</div>

---

## ⚙️ How it works

**Before you spread or defer anything, use up the cheap wins.**

**Check that you really have a bottleneck.** A quick back-of-envelope estimate tells you whether you're limited by disk, CPU, or network. Modern machines with 100+ cores and NVMe disks go much further than most candidates assume.

**Then check whether your *storage engine* fits the workload.** A log-structured store like Cassandra appends sequentially to a commit log instead of updating pages in place. On modest hardware, it can absorb 10,000+ writes/second, versus roughly 1,000 for a comparable B-tree relational database doing the same work. (A well-tuned server does far better than that; see [PostgreSQL](/synapse/system-design-from-first-principles/key-technologies/postgresql).)

That gap is why [storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) matter here. LSM trees turn many small random writes into a few large sequential ones, which is batching built in. Only when you've used up single-machine tuning should you reach for the two structural moves.

### 🌐 Spreading: shard by a key that keeps the load flat

Sharding assigns each record to a shard by its **partition key**. The mechanism is simple; all the design is in the key. You want N nodes to carry N times the data and throughput of one node <abbr title="[DDIA2 p. 255]">[i]</abbr>, and that only happens if writes spread *evenly*. The one-line test is **flat is good**: choose a key that minimizes the variation in writes per shard.

**What works.** Hash an identifier with many distinct values, such as `hash(userId)` or `hash(postId)`. A good hash spreads even skewed inputs almost uniformly <abbr title="[DDIA2 p. 258]">[i]</abbr>.

**What fails.** A *skewed* attribute, or one with few distinct values. Shard by country, and China's shard melts while New Zealand's idles. The formal word is skew: an unfair split, where some shards hold more load than others <abbr title="[DDIA2 pp. 255–256]">[i]</abbr>.

**What candidates miss.** Don't map keys with `hash(key) % N` over the number of nodes. When N changes, almost every key has to move <abbr title="[DDIA2 pp. 258–259]">[i]</abbr>. Real systems use one of two schemes:

- a **fixed, large shard count**, with many shards per node, moving whole shards when you rebalance;
- **consistent hashing**, which keeps keys per shard roughly even and moves as few keys as possible when the node count changes <abbr title="[DDIA2 p. 263]">[i]</abbr>.

The [sharding lesson](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing) covers both. They matter here because a bad scheme turns *"add a shard"* into a cluster-wide data stampede.

**But an even spread of keys does not guarantee an even *load*.**

Consistent hashing spreads *keys* uniformly, not the traffic that hits them. One key, such as a celebrity's post collecting millions of likes, can overload its shard while every other shard idles <abbr title="[DDIA2 p. 263]">[i]</abbr>. Sharding can't fix this, because a single key lives on a single shard by definition. This is the hot-key problem:

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
writers: "Writers hash the partition key" {class: client}
router: "Router and shard map" {class: edge}
writers -> router: "write key value"
shard0: "Shard 0\nnormal load" {class: data}
shard1: "Shard 1\ncelebrity key\nHOT" {class: data}
shard2: "Shard 2\nnormal load" {class: data}
shard3: "Shard 3\nnormal load" {class: data}
router -> shard0
router -> shard1: "every write to the\ncelebrity key lands here"
router -> shard2
router -> shard3
```

The fix is **key salting**. Append a small random suffix to the hot key, so its writes fan out across many derived keys on different shards. Two random digits split one key's writes across 100 derived keys <abbr title="[DDIA2 p. 264]">[i]</abbr>.

A viral tweet taking 100,000 likes/second becomes 100 sub-keys of ~1,000 likes/second each. It's like opening 100 checkout lanes for one very popular product.

You pay for it on reads. To get the true count, you must read all the sub-keys and sum them, so salting relieves *writes* but multiplies *read* work <abbr title="[DDIA2 p. 264]">[i]</abbr>. So salt only the few keys that are actually hot, and keep a record of which keys are split, so readers know.

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
writers: "Writers salt the hot key\ncelebrity-00 .. celebrity-03" {class: client}
router: "Router and shard map" {class: edge}
writers -> router: "write celebrity-rand value"
shard0: "Shard 0\ncelebrity-00" {class: data}
shard1: "Shard 1\ncelebrity-01" {class: data}
shard2: "Shard 2\ncelebrity-02" {class: data}
shard3: "Shard 3\ncelebrity-03" {class: data}
router -> shard0
router -> shard1
router -> shard2
router -> shard3
```

Salting only helps with counters and aggregates, things you can sum back together. It works for likes and views. It doesn't work for data that must stay a single atomic record. Some cloud databases automate the whole detect-and-split loop; Amazon calls it **heat management** or **adaptive capacity** <abbr title="[DDIA2 p. 264]">[i]</abbr>.

### 🛟 Deferring: absorb the burst, drain at a steady rate

**Real write traffic is bursty.**

If you must handle 4× your normal volume at peak, buying enough capacity for the peak means running at 25% utilization the rest of the time. That's usually too expensive. Autoscaling a stateful database in the middle of a spike is slow, and it often reduces throughput exactly when you need more.

So don't scale the database to the burst. Put a buffer in front of it: a durable [queue or log](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers). Producers append and get a fast acknowledgment. Workers pull from the queue and apply writes at whatever steady rate the database can sustain.

```mermaid
flowchart LR
  classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
  classDef edge   fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
  classDef svc    fill:#dcfce7,stroke:#16a34a,color:#14532d;
  classDef data   fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
  classDef async  fill:#f3e8ff,stroke:#9333ea,color:#581c87;

  P["Producers\nbursty: 50k writes/s at peak"]:::client
  Q["Durable log / queue\nabsorbs the spike"]:::async
  W["Write workers\nsteady: 10k writes/s"]:::svc
  DB[("Database\nsteady drain")]:::data

  P -->|append and ack fast| Q
  Q -->|pull in batches| W
  W -->|batched insert| DB
  W -.->|lag grows if inflow exceeds drain| Q
```

The queue absorbs bursts, and it spends a guarantee to do so. The client hears *"recorded"* when the write is in the queue, not when it's in the database. That's fine for many systems and unacceptable for some. The write is now asynchronous, so a client that needs to read its own write immediately needs a callback or a poll to learn that it landed.

**A queue only smooths *temporary* bursts.** If the steady inflow exceeds the drain rate, the backlog grows without limit, and every write takes longer and longer to apply. That's the dashed edge in the diagram. A queue in front of a database that can't keep up isn't a solution. It's a slow-motion outage, like a bathtub filling faster than it drains.

**When even deferral isn't enough, shed load.** Drop the least valuable writes rather than let the whole system fall over. It sounds like cheating, but it's a precision tool. If an Uber or Strava client reports its location every few seconds, dropping one update costs almost nothing, because a fresher one is seconds behind it. Shedding turns a hard failure, where everything breaks, into a graceful one, where some data gets thinner.

**The last refinement is batching**, which is deferral plus combining. A *"like batcher"* reads a minute's worth of like events, adds them up per post, and writes one update per post instead of one per like. A hundred likes in a window become a single database write. That shares the overhead of each write (network round trips, transaction setup, index maintenance) across many logical writes. An LSM engine does the same thing internally; here you do it in your application.

At the extreme, high-volume analytics uses **hierarchical aggregation**. Write processors gather writes *in*, combining them by key over a window, and broadcast nodes send updates *out*. This turns an all-to-all O(N×M) problem into O(N+M). It's how live-comment counters work with millions of viewers.

### 🧗 The hard case: writes that cannot be spread

Spreading and deferring both assume writes are *independent*: it doesn't matter which order they apply in, or which machine handles them. Some writes aren't independent:

- A username must be globally unique.
- An account balance must never go negative.
- An event log may need a strict total order.

You can't salt a uniqueness check across 100 sub-keys, because every candidate must be compared against one authority. And a write that must update related records on several shards at once needs a **distributed transaction** to stay consistent. That's much slower than a single-node transaction and can become its own bottleneck <abbr title="[DDIA2 p. 253]">[i]</abbr>.

**The senior move isn't to coordinate harder. It's to *make the invariant fit inside one shard*.** (An invariant is a rule that must always hold.) Ordering within a single shard is free, because one leader owns the shard and handles its writes one at a time. So choose the partition key so that everything a rule touches lives on the same shard:

- Shard chat messages by conversation ID, and ordering within a conversation is automatic.
- Shard a ledger by account ID, and balance checks on one account stay on one shard.

A transfer between two accounts on different shards does span shards, and it really does cost a distributed transaction. A good design pushes as few operations as possible into that category.

DDIA observes that every shard operates mostly independently, and *"that's what allows a sharded database to scale to multiple machines"* <abbr title="[DDIA2 p. 272]">[i]</abbr>. The writes that refuse to be independent are exactly the ones that resist scaling. Beyond that boundary, [CQRS and the outbox/CDC family](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc) split the write model from the read model, so each can scale on its own terms.

---

## ⚖️ Trade-offs

| Move | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Shard by hashed key | Linear write scale-out; independent shards | Cross-shard transactions get expensive; range scans scatter | Write volume exceeds one node and records are mostly independent |
| Salt a hot key | Relieves a single overloaded key/shard | Reads must fan out and recombine; only works for aggregatable data | One key dominates load despite a good partition key |
| Queue + async apply | Burst absorption; smooth database load | Loses read-your-writes; unbounded backlog if steady-state exceeds drain | Bursts are short-lived and writes tolerate delay |
| Load shedding | Survival under overload | Dropped/less-fresh data | Writes are frequent, replaceable, and low individual value |
| Batching / aggregation | Amortizes per-write overhead 5–100× | Added latency; possible loss of in-flight batch on crash | High volume of small, combinable writes |
| Write-optimized store (LSM) | High sequential write throughput | Slower, multi-file reads | Write-heavy workload where read latency is negotiable |

One idea unifies the table: every technique **reduces the load on each component**. Spreading divides it across shards. Deferral and batching flatten it over time. And every row spends a guarantee in the *"costs you"* column. That column is the interview.

---

## 🔢 Numbers that matter

Compare these against the [estimation reference](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers):

- **The write-optimization gap.** `Rule of thumb, not from source:` on the same modest hardware, expect **~1,000 writes/s** from a general-purpose relational database doing in-place updates, and **10,000+ writes/s** from a log-structured store (Cassandra). Remember the gap, not the digits. A well-equipped relational server handles 10–20k writes/s.
- **4× peak → 25% baseline utilization.** Buying capacity for a 4× burst leaves 75% of it idle outside the peak. That's the economic case for queues.
- **100,000 likes/s → 100 sub-keys × ~1,000/s** each. This is the arithmetic of salting a viral key down to what one shard can handle.
- **Batching 100 → 1.** A one-minute like window collapses 100 writes into a single database write, but only if posts really receive many likes per window. Batch a post that gets one like an hour, and you save nothing.

`Rule of thumb, not from source:` treat ~10k writes/s per commodity node as the rough line where single-node tuning gives way to sharding. Real numbers vary widely by engine, row size, and durability settings, so always redo the estimate for your design.

---

## 🏭 In production

**Cassandra and DynamoDB** are the best-known write-scaled stores. Both hash the partition key to place data. Their engines differ: Cassandra is log-structured, while DynamoDB's storage nodes keep a B-tree behind a write-ahead log `[web: Amazon DynamoDB, USENIX ATC 2022]`. DynamoDB also relieves hot shards automatically, adding or removing shards to follow load swings *"within a matter of minutes"* <abbr title="[DDIA2 pp. 264–265]">[i]</abbr>.

**That automation cuts both ways.** DDIA warns that automatic rebalancing combined with automatic failure detection can trigger a **cascading failure**. An overloaded node is wrongly declared dead. Its load shifts onto peers that are already strained, and then they look dead too <abbr title="[DDIA2 p. 265]">[i]</abbr>. That's why serious operators keep a human in the loop for rebalancing, and split shards ahead of known surges like a product launch or a ticket sale <abbr title="[DDIA2 pp. 257, 265]">[i]</abbr>.

**Kafka** absorbs writes for high-volume ingestion. Producers append to a partitioned, durable log at very high throughput, and consumers drain it at their own pace. It's the queue pattern above, turned into a product, and the foundation for [stream processing](/synapse/system-design-from-first-principles/building-blocks/stream-processing) and CDC pipelines.

**Redis** shows the durability trade directly. With its append-only file turned on, the default is to flush to disk once per second `[web: Redis persistence docs]`. So 1,000 writes within that second reach the disk in one flush instead of 1,000. It's faster, and a crash can lose up to about a second of writes. That's durability traded for throughput in a single line of configuration.

[Asynchronous replication](/synapse/system-design-from-first-principles/distributed-data/replication) makes the same trade at the cluster level. You acknowledge the write before the followers have it. You gain throughput and risk a small window of loss on failover.

**Resharding under live traffic** is the operational nightmare:

- Splitting a shard means rewriting all its data into new files. A shard hot enough to need splitting is often already overloaded, so the split makes things temporarily worse <abbr title="[DDIA2 p. 258]">[i]</abbr>.
- Some systems can't reshard while serving writes at all, which turns *"add capacity"* into *"schedule downtime"* <abbr title="[DDIA2 p. 260]">[i]</abbr>.

To avoid that downtime, production teams migrate gradually with dual writes. They write to both the old and new shard, read from the new one first, and then cut over.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Sharding does not relieve a single hot key, and a queue does not fix a slow database.**

- **A key lives on one shard by definition.** No amount of resharding spreads one celebrity's writes. You need salting or a dedicated split.
- **A queue only absorbs *temporary* bursts.** Put one in front of a database that can't handle the steady load, and you've built a backlog that grows without limit.
- **Asynchronous writes *defer durability*.** The client hears "OK" before the write reaches the database, so anything that needs read-your-writes must add a callback.

</div>

Interviewers spring these traps, in rough order of frequency:

- **Optimizing a bottleneck that isn't there.** The most common mistake is adding write-scaling machinery when a quick estimate shows one node is fine. Do the arithmetic before you shard.
- **Naming the technique but not the guarantee.** *"We'll add a queue"* is a junior answer. A senior one says: *"We'll add a queue, which makes writes asynchronous. So profile edits need a callback to confirm, and location pings can be shed instead."*
- **"Add a shard" as if it's free.** The follow-up is always *how do you rebalance without moving all the data and without downtime?* The answer is consistent hashing or a fixed shard count, plus dual-write migration. It is not `hash % N` <abbr title="[DDIA2 pp. 259, 263]">[i]</abbr>.
- **Salting a key and forgetting the read cost.** The interviewer will ask how you read the true value back. Readers fetch all the sub-keys and sum them, which is why you salt only genuinely hot keys that you can add up <abbr title="[DDIA2 p. 264]">[i]</abbr>.
- **Trying to spread a write that can't be spread.** When a write enforces uniqueness or a total order, keep the invariant on one shard rather than coordinating across shards. If it genuinely spans shards, say *"distributed transaction"* and admit the cost <abbr title="[DDIA2 p. 253]">[i]</abbr>.

---

## ✅ Check yourself

```quiz
{"prompt": "You shard a social graph by hash(userId) and it distributes users perfectly evenly. A celebrity with 50M followers starts posting, and one shard's write load spikes while the others stay idle. What went wrong?", "options": ["The hash function is broken and needs re-seeding", "Even key distribution does not guarantee even load — one hot key overloads its single shard", "You should switch from hash sharding to key-range sharding", "The shard needs a bigger disk"], "answer": "Even key distribution does not guarantee even load — one hot key overloads its single shard"}
```

```quiz
{"prompt": "Your write path is: producer -> Kafka queue -> workers -> database. Steady-state incoming write rate is 30k/s; the workers can drain to the database at 20k/s. What happens?", "options": ["The queue absorbs it indefinitely; this is exactly what queues are for", "The backlog grows without bound and effective write latency climbs until something breaks", "Kafka automatically speeds up the database", "Writes are silently dropped to keep the queue small"], "answer": "The backlog grows without bound and effective write latency climbs until something breaks"}
```

```quiz
{"prompt": "You need to relieve a hot key holding a like counter taking 100k writes/s. Which technique fits, and what does it cost?", "options": ["Read replicas — they cost extra storage", "Key salting — cheap to read, expensive to write", "Key salting — splits writes across sub-keys, but reads must now fan out and sum them", "A distributed transaction across all shards — it costs latency"], "answer": "Key salting — splits writes across sub-keys, but reads must now fan out and sum them"}
```

```quiz
{"prompt": "Which write genuinely resists both sharding and queueing, forcing coordination?", "options": ["Recording a page-view impression", "Appending a like to a viral post", "Reserving a globally-unique username at signup", "Storing a user's latest GPS location"], "answer": "Reserving a globally-unique username at signup"}
```

<details>
<summary>Why is scaling writes fundamentally harder than scaling reads?</summary>

A read doesn't change state, so any of many copies can serve it: replicas, caches, CDN edges. Copies add up.

A write changes state, so a copy can't serve it. Every copy must eventually reflect the change, and the authoritative record for any key lives on exactly one machine. Adding copies makes writes *harder*, because there are more places to update.

So you can't copy your way to write scale. You must either spread writes across shards or defer them in time.
</details>

<details>
<summary>You've decided to absorb a write burst with a queue. What must you check about your requirements before this is safe?</summary>

Check two things:

1. **The burst must be *temporary*.** The steady inflow must stay below the rate at which workers can drain to the database, or the backlog grows without limit. A queue smooths spikes; it doesn't add capacity.
2. **The system must tolerate an *asynchronous* write.** The client is acknowledged when the write reaches the queue, not the database. Any flow that must immediately read its own write needs a callback or poll. You must also decide what you promise if the queue loses its contents before they're applied.
</details>

<details>
<summary>When is making the invariant shard-local not possible, and what do you do then?</summary>

It's impossible when the invariant spans records that can't all share a partition key. Two examples are a money transfer between accounts that hash to different shards, and a uniqueness rule over a whole namespace.

Then you pay for coordination, in one of two ways:

- a distributed transaction that updates the shards atomically, which is slower and a potential bottleneck;
- a design that sends those specific operations through a single authority that handles them one at a time.

Keep that expensive category as small as you can. Most operations should be shard-local and fast.
</details>

---

## 🔬 PoC — Proof of concepts

Writes scale by partitioning, and here is how three systems make that automatic:

- [Vitess](https://github.com/vitessio/vitess) — MySQL sharded horizontally with online resharding;
  the write-scaling story behind YouTube and Slack.
- [Citus](https://github.com/citusdata/citus) — distributed tables on PostgreSQL, so a single logical
  table absorbs writes across many nodes.
- [CockroachDB](https://github.com/cockroachdb/cockroach) — distributed SQL that shards and rebalances
  ranges for you (Raft per range); write scaling without hand-managing shards.

---

## 📚 Sources


- DDIA2 ch. 7 pp. 251–272 (sharding, skew/hot shards, hot keys pp. 255–256, hash vs. consistent hashing pp. 258–263, key salting & heat management p. 264, rebalancing & cascading failure pp. 257–265, cross-shard transactions pp. 253, 272).
- · cross-refs: [storage-engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines), [replication](/synapse/system-design-from-first-principles/distributed-data/replication), [event-driven-cqrs-outbox-cdc](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc).
- `[web: Redis persistence docs]` — the append-only file's default flush policy is once per second: <a href="https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/" target="_blank" rel="noopener noreferrer">redis.io</a>.
- `[web: Amazon DynamoDB, USENIX ATC 2022]` — storage replicas hold a write-ahead log and a B-tree: <a href="https://www.usenix.org/conference/atc22/presentation/elhemali" target="_blank" rel="noopener noreferrer">usenix.org</a>.
