---
title: "Redis"
summary: "The single-threaded loop that makes Redis atomic for free, the seven things you can build with its data structures, and the asynchronous replication that will lose your writes."
essential: true
---

# 🧰 Redis

> **Prerequisites:** [Caching](/synapse/system-design-from-first-principles/building-blocks/caching), [Data Models](/synapse/system-design-from-first-principles/data-foundations/data-models) | **You'll be able to:** explain why Redis commands are atomic without locks; pick the right data structure for locks, leaderboards, rate limits, geo search and queues; size a Redis deployment and name what breaks first.

---

## 🤷 Why Bother?

**"We'll put Redis in front of it" is the most-said sentence in system design, and the least examined.**

Naming a technology only earns marks if you can say what it buys and what it costs. Redis is the extreme case. It's so easy to add that people don't notice what they've done: they now have a second place where data lives, and it's less durable than the first.

This lesson answers four questions, and every later technology lesson answers the same four:

- What is it really, underneath the word *"cache"*?
- Which mechanisms are worth knowing?
- What does it cost you?
- When should you name it, and when is naming it wrong?

---

## 💡 Intuition first

**Think of a bank with exactly one teller and no queue-jumping.**

The teller serves every customer from start to finish before the next one begins. Nobody needs a rulebook for two people touching the same account at once, because that can't happen. The teller is the bottleneck *and* the safety mechanism.

That is Redis. Commands from thousands of connections arrive at a **single-threaded** loop, which runs them one at a time, to completion. That's why `INCR` is atomic and why `SET NX` works as a lock. It's also why Redis needs no row locks and no deadlock detector.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Nobody had to build atomicity into Redis. It comes from the design.** One teller means one operation at a time. The answer to every *"how does Redis handle concurrent writes to the same key?"* question is *"it doesn't have concurrent writes."*

</div>

**The second surprise is where the speed comes from.**

The obvious answer, *"it avoids disk,"* is wrong, and DDIA says so plainly. A disk-based engine with enough <abbr title="Random-Access Memory — the machine's main working memory">RAM</abbr> may never read from disk either, because the operating system caches recently used blocks <abbr title="(p. 134)">[i]</abbr>.

The real advantage is that Redis never pays to **encode its in-memory structures into a form that can be written to disk** <abbr title="(p. 134)">[i]</abbr>. A hash map stays a hash map.

---

## ⚙️ How it works

### 🔁 One loop, many connections

Redis runs every client connection through one event loop. It reads a command, runs it to completion, queues the reply, and moves to the next.

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
c1: "Client A" {class: client}
c2: "Client B" {class: client}
c3: "Client C" {class: client}
loop: "Single-threaded command loop\none command runs to completion,\nthen the next" {class: svc}
ds: "In-memory data structures\nstrings, hashes, lists,\nsets, sorted sets, streams" {class: data}
persist: "RDB snapshots / AOF log\nfsync policy decides what survives" {class: data}
repl: "Replica\nasynchronous — never waited on" {class: async}
c1 -> loop: "INCR counter"
c2 -> loop: "SET NX lock"
c3 -> loop: "ZADD leaderboard"
loop -> ds: "mutate in place"
ds -> persist: "persist (configurable)" {style.stroke-dash: 3}
ds -> repl: "replicate" {style.stroke-dash: 3}
```

Two consequences follow, and both come up in design discussions:

- **Any slow command stalls everything.** `KEYS *` on a large dataset, a big `SORT`, or deleting a huge collection blocks every other client until it finishes. There is no other thread to make progress.
- **Round trips are cheap enough to change your instincts.** Firing 100 queries at a relational database to build one list is a mistake; you write one query instead. With Redis, each command costs so little that the same pattern is inelegant rather than fatal. Pipelining also collapses those 100 round trips into one.

### 🧱 The data structures are the product

If you treat Redis as a map from strings to strings, you waste most of it. DDIA makes the same point: keeping data in memory makes some data models practical that are awkward on disk. It names **Redis's priority queues and sets** as the example <abbr title="(p. 134)">[i]</abbr>.

| Structure | The operation it makes cheap | Representative commands |
| --- | --- | --- |
| String | atomic increment, set-if-absent with expiry | `INCR`, `SET NX PX` |
| Hash | update one field of an object | `HSET`, `HGET` |
| List | push/pop at either end | `LPUSH`, `RPOP` |
| Set | membership, union, intersection | `SADD`, `SISMEMBER`, `SCARD` |
| Sorted set | rank and range by score, in log time | `ZADD`, `ZRANGE`, `ZRANGEBYSCORE` |
| Stream | append-only log with consumer groups | `XADD`, `XREADGROUP`, `XCLAIM` |
| Geospatial | radius and box search over coordinates | `GEOADD`, `GEOSEARCH` |

Glance at the command names, because they are unusually honest. The set commands, for instance, closely match the set type in most programming languages.

### 🧩 Seven things you can actually build

This section turns *"Redis is a cache"* into a usable toolbox.

**1. Cache.** This is the default use. It sits in front of a database as read-through or cache-aside, with a <abbr title="Time To Live — how long a key survives before Redis deletes it automatically">TTL</abbr> per key.

**2. Distributed lock.** `SET key value NX PX 30000` sets the key only if it's absent, and expires it after 30 seconds. The expiry is the important half, because it releases a lock whose holder crashed. Read the warning about failover below before you rely on this for correctness.

**3. Leaderboard.** A sorted set keeps members ordered by score and answers rank and range queries in logarithmic time. *"Top 100 of five million players"* becomes one command. The same idea solves *"most-liked posts containing this keyword."* You keep a sorted set per keyword and trim the tail now and then to limit memory.

**4. Rate limiter.** A fixed-window limiter takes two commands. `INCR` the counter for this caller, and `EXPIRE` it after the window so it resets. If the returned value exceeds the limit, reject the request. The loop is single-threaded, so the increment is atomic without a transaction. [The rate limiter case study](/synapse/system-design-from-first-principles/case-studies/rate-limiter) builds on this.

**5. Proximity search.** `GEOADD` stores coordinates, and `GEOSEARCH` returns everything inside a radius or box. The [Uber](/synapse/system-design-from-first-principles/case-studies/uber) case study finds nearby drivers this way, without a specialized spatial database.

**6. Work queue and event log.** Streams are append-only logs with consumer groups, deliberately similar to [Kafka](/synapse/system-design-from-first-principles/key-technologies/kafka) topics. Producers `XADD`, and a consumer group tracks which entries it has handed out. When a worker dies in the middle of a message, another worker can `XCLAIM` it and finish the job. That's what makes a stream a real queue rather than a list you pop from.

**7. Pub/Sub.** Publishers send to a channel, and every connected subscriber receives the message. It's ideal for chat and live notifications. It is also **at-most-once**: Redis never stores the messages, so a subscriber that is offline misses them permanently.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **Get the difference between Streams and Pub/Sub right.**

- **Pub/Sub** is a radio broadcast. Whoever is listening *now* hears it, and it remembers nothing.
- **Streams** are a voicemail box. They store entries, track progress per group, and let a replacement worker claim an abandoned message.

If losing a message is unacceptable, you want a stream, or a broker built for retention.

</div>

One practical note on Pub/Sub: a client uses one connection per *node*, not per channel. A million channels does not mean a million connections.

### 💾 Persistence: RDB and AOF

Redis writes to disk in two ways, and the acronyms hide what they are.

- **<abbr title="Redis Database file — a compact point-in-time binary snapshot of the whole keyspace">RDB</abbr>** takes snapshots of the entire dataset. The file is compact and loads fast on restart. But a crash loses everything written since the last snapshot.
- **<abbr title="Append-Only File — a log of every write command, replayed on restart to rebuild the dataset">AOF</abbr>** appends every write command to a log and replays it at startup. You can lose far less, and the `fsync` policy decides how much. Syncing on every write is the safest and slowest; once per second is the usual default.

RDB is a photograph of your desk at noon. AOF is a diary of everything you moved since.

Many deployments run both: <abbr title="Redis Database file — a compact point-in-time binary snapshot">RDB</abbr> for fast restarts, and <abbr title="Append-Only File — a log of every write command">AOF</abbr> to lose less. DDIA puts Redis among the in-memory stores that provide **weak durability by writing to disk asynchronously** <abbr title="(p. 134)">[i]</abbr>. That's a description, not a criticism. It's the trade that buys the speed.

### 🖧 Deployment: single node, replica, or cluster

You have three options, and the jumps between them are bigger than they look.

| Topology | What it gives you | What it costs |
| --- | --- | --- |
| Single node | Simplest thing that works; no coordination at all | One process is the whole availability story |
| Primary + <abbr title="High Availability — a standby replica that can be promoted when the primary fails">HA</abbr> replica | Automatic failover; reads can be served from the replica | Failover can lose recent writes (see below) |
| Cluster | Capacity and throughput beyond one machine | Multi-key operations must stay on one node |

A cluster splits the keys into **16,384 hash slots**, and each node owns a range of them. Clients keep a copy of the slot map, so they connect straight to the node that holds the key. If a request reaches the wrong node, that node redirects it, but the goal is to hit the right one first.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **A Redis cluster is deliberately basic, and that pushes work onto you.** With few exceptions, all the data for one request must live on a single node. An operation on several keys in different slots simply fails.

Redis gives you building blocks, not a distributed query planner. **Planning capacity here means planning your key layout.** Deciding which values must sit together is a design job that the cluster will never do for you.

</div>

### 🔗 Replication is asynchronous, and that is the whole risk

By default, a primary does not wait for replicas to acknowledge a write before it replies to the client. So this can happen:

1. The primary acknowledges a write.
2. The primary dies before the write reaches a replica.
3. A replica that never saw the write is promoted.

That's fine for a cache, where the fallback is a slower read from the database. It is not fine for anything you can't reconstruct. If Redis is the only record of a payment, a booking, or a lock you rely on for correctness, your design has a problem. If two clients can believe they hold the same lock after a failover, you need [consensus](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination), not a <abbr title="Time To Live — the automatic expiry on the lock key">TTL</abbr>.

---

## ⚖️ Trade-offs

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Cache** | Sub-millisecond reads; removes most load from the database | A second system; invalidation and staleness questions | The default, and what it is best at |
| **Data-structure server** | Leaderboards, rate limiters, geo search, dedup sets | Memory is the hard ceiling; weak durability | The structure fits and the data is reconstructable |
| **Distributed lock** | One-line mutual exclusion (`SET NX PX`) | Failover can hand the same lock to two holders | Losing the lock occasionally is survivable |
| **Streams as a queue** | Consumer groups, `XCLAIM` recovery, at-least-once | Weaker retention and tooling than a log broker | The workload is modest and already inside Redis |
| **Pub/Sub** | Trivial real-time fan-out | **At-most-once** — offline subscribers miss messages | Loss is acceptable: presence, live counters, chat relay |
| **System of record** | — | Asynchronous replication can drop acknowledged writes | **Don't.** Put the truth in a durable store |

---

## 🔢 Numbers that matter

| Quantity | Value |
| --- | --- |
| Throughput, single node | ~100k operations/second |
| Read latency | microseconds to well under 1 ms |
| Practical memory per node | up to ~1 TB |
| Shard when | ~1 TB, or 100k+ operations/second |
| Hash slots in a cluster | 16,384 `[web: Redis cluster specification]` |
| Sorted-set rank/range cost | O(log N) |
| Replication acknowledgement | none — the primary never waits |

The capacity figures are this book's standard cache numbers. They are `industry practice` rather than sourced (see [Numbers Quick Reference](/synapse/system-design-from-first-principles/reference/numbers-quick-reference)). You memorize them for the *comparison*. At 20k operations/second, you are nowhere near one node's limit, and proposing a cluster is over-engineering.

---

## 🏭 In production

### 🔥 The hot key problem

Imagine product details cached across a 100-node cluster, evenly spread. One item goes viral, and traffic for that single item matches the traffic for everything else combined.

Sharding does not help. That key lives in one hash slot on **one node**. That node now carries half the fleet's load while ninety-nine others idle. Unless every node had a lot of spare capacity, it starts failing.

You have three remedies, and each has a real cost:

- **Cache the hot key in the client**, so most requests never reach Redis. This is the cheapest. You get a second place where data can be stale.
- **Write the same value under several key names**, and have clients pick one at random, which spreads it across slots. It's effective, but every write must now update every copy.
- **Add read replicas and scale them with load.** It's straightforward, and it only helps reads.

In a design discussion, spot the risk *before* you're asked, and name a remedy with its trade-off.

### 💣 Eviction is the failure people actually hit

When Redis reaches `maxmemory`, it applies an eviction policy. The default in many deployments evicts nothing and starts refusing writes. Two others are worth knowing:

- `allkeys-<abbr title="Least Recently Used — evicts whatever has gone longest without access">lru</abbr>` can evict anything. Use it for a pure cache.
- `volatile-lru` evicts only keys that carry a <abbr title="Time To Live — an expiry set on the key">TTL</abbr>.

Suppose you choose a `volatile-*` policy but write keys without an expiry. The cache fills up and then rejects writes. It's a slow-motion outage that looks like an application bug.

### 🛠️ Two habits that separate operators from readers

- **Never run `KEYS` in production.** It scans every key on the single thread. `SCAN` exists for this reason: it returns results in batches, and other clients get a turn in between.
- **Watch the slow log.** One command can block every client, so your *slowest* command sets the tail latency of the whole server.

**Where it sits in this book.** Redis is the concrete example behind [Caching](/synapse/system-design-from-first-principles/building-blocks/caching). It's also the seat-hold store in [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster), the counter in [the rate limiter](/synapse/system-design-from-first-principles/case-studies/rate-limiter), and the geospatial index in [Uber](/synapse/system-design-from-first-principles/case-studies/uber). That's four lessons and four different uses, which is why you shouldn't think of it as one thing.

---

## 🪤 Pitfalls & interview traps

- **Calling it "just a cache."** It is a data-structure server whose most common use is caching. The sorted set and the geospatial index let it solve problems that a simpler store like Memcached can't.
- **Claiming Redis is atomic *because* it is fast.** It is atomic because it is single-threaded. That same property makes one slow command catastrophic.
- **Relying on a Redis lock for correctness.** Replication is asynchronous, so two clients can hold the same lock after a failover.
- **Using Pub/Sub where you needed a stream.** At-most-once delivery loses messages for anyone offline. If that matters, use streams or a real broker.
- **Forgetting that one operation can't span slots in a cluster.** Multi-key commands need their keys on the same node. That's a key-design problem, not a configuration flag.
- **Reaching for a cluster too early.** Below roughly 1 TB or 100k operations/second, one node with a replica is simpler and easier to reason about.

---

## ✅ Check yourself

```quiz
{"prompt": "Two clients issue INCR on the same key at the same instant. What does Redis do?", "options": ["Takes a row lock on the key, so one waits for the other", "Runs them one after the other on its single command loop — no lock exists or is needed", "Rejects the second with a contention error the client must retry", "Applies both concurrently and resolves the conflict with a vector clock"], "answer": "Runs them one after the other on its single command loop — no lock exists or is needed"}
```

```quiz
{"prompt": "A notification service uses Redis Pub/Sub. A subscriber is restarted for 30 seconds. What happens to messages published during that window?", "options": ["They are queued and delivered when the subscriber reconnects", "They are lost — Pub/Sub is at-most-once and stores nothing", "They are written to the AOF and replayed on reconnect", "Redis blocks publishers until every subscriber is back"], "answer": "They are lost — Pub/Sub is at-most-once and stores nothing"}
```

```quiz
{"prompt": "One product goes viral and its cache key now serves half of all traffic across a 100-node cluster. Why does adding nodes not fix it?", "options": ["It does — resharding spreads the hot key across the new nodes", "A single key maps to one hash slot on one node, so only that node's capacity matters", "The cluster gossip protocol rebalances hot keys automatically", "Redis splits hot keys across slots once they exceed a size threshold"], "answer": "A single key maps to one hash slot on one node, so only that node's capacity matters"}
```

```quiz
{"prompt": "You need a work queue where a crashed worker's in-flight message is picked up by another worker. Which Redis feature fits?", "options": ["Pub/Sub, because subscribers all receive the message", "A list with LPUSH and RPOP", "Streams with a consumer group, using XCLAIM to take over an abandoned message", "A sorted set keyed by timestamp"], "answer": "Streams with a consumer group, using XCLAIM to take over an abandoned message"}
```

<details>
<summary>What is the practical difference between RDB and AOF, and why do many deployments run both?</summary>

**RDB** (Redis Database file) is a periodic binary snapshot of the whole dataset. It is compact and restores quickly, but a crash loses everything written since the last snapshot, potentially minutes of data.

**AOF** (Append-Only File) logs every write command and replays it at startup. The `fsync` policy, not the snapshot interval, decides how much you can lose. `everysec` loses about a second. `always` loses essentially nothing but costs a disk sync per write.

Running both gives you fast restarts and a small loss window. Neither makes Redis a system of record, because replication to other nodes stays asynchronous no matter how carefully you write the local disk.

</details>

<details>
<summary>Your cache is configured <code>volatile-lru</code> and writes start failing with out-of-memory errors, even though it is "just a cache." What happened?</summary>

`volatile-lru` evicts only keys that carry a TTL. If the application writes keys without an expiry, which is easy to do by accident, Redis can never evict them. It fills to `maxmemory`, finds nothing it's allowed to evict, and starts rejecting writes.

You have two fixes: use `allkeys-lru`, so Redis can evict anything, or make sure every key you write gets a TTL. The symptom (write errors) points at the application, while the cause is one word of configuration.

</details>

<details>
<summary>When is "use Redis" the wrong answer to a caching question?</summary>

In three cases:

- **The data is small, unchanging, and per-process.** An in-process map is faster and adds no network hop and no extra system.
- **The database already handles the read volume comfortably.** A well-tuned Postgres node serves tens of thousands of reads per second. A cache would give you headroom you already had, plus an invalidation problem.
- **You actually need durability, retention, or ordering.** A log broker is the right choice. Forcing Redis into that role trades correctness for familiarity.

</details>

---

## 🔬 PoC — Proof of concepts

- [redis/redis](https://github.com/redis/redis) — the implementation. `t_zset.c` and `t_string.c` are short enough to read, and the single-threaded loop is easier to follow in source than in prose.
- [Redis persistence documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) — the authoritative statement of what RDB and AOF each guarantee and what the `fsync` settings cost.
- [Redis command reference](https://redis.io/commands/) — grouped by data structure; skimming the sorted-set and stream groups is the fastest way to see what the toolbox actually contains.
- [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) — collects "write your own Redis" walkthroughs; implementing `SET`, `GET`, `EXPIRE` and the wire protocol makes the event loop concrete.

---

## 📚 Sources

- DDIA2 ch. 4 p. 134 — in-memory databases: the performance advantage comes from avoiding the encoding of in-memory structures for disk, not from avoiding disk reads; Redis and Couchbase provide weak durability via asynchronous disk writes; in-memory storage enables data models such as Redis's priority queues and sets.
- DDIA2 ch. 6 pp. 197–213 — asynchronous replication and what a leader failover can lose.
- `[web: Redis cluster specification]` — the 16,384 hash-slot scheme and client-side slot caching.
- `[web: Redis persistence documentation]` — RDB versus AOF and the `fsync` policies.
- Throughput, latency and capacity rungs are `industry practice` figures carried from [Numbers Quick Reference](/synapse/system-design-from-first-principles/reference/numbers-quick-reference), not sourced from DDIA.
