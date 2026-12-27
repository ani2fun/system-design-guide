---
title: "Scaling Reads"
summary: "The ladder for read-heavy systems — cache, replicas, precomputed read models, edge, shards — and the freshness tax each rung charges."
essential: true
---

# 📖 Scaling Reads

> **Prerequisites:** [Caching](/synapse/system-design-from-first-principles/building-blocks/caching), [Replication](/synapse/system-design-from-first-principles/distributed-data/replication) | **You'll be able to:** sequence the read-scaling ladder from cheapest to most invasive, name the consistency or freshness tax each rung charges, and pick the right rung for a given scenario in an interview.

---

## 🤷 Why Bother?

Most systems you'll ever design are read-heavy. Think of a social feed, a product catalog, a news site, or a URL shortener. For every write, there are ten, a hundred, sometimes a thousand reads. The ratio starts around 10:1 for a normal app and climbs past 100:1 for anything content-heavy.

That imbalance is the most important fact about the workload, because it tells you where to spend your effort. Making reads cheap is worth almost any amount of extra work on the write path.

Here's the failure it prevents:

- You launch, and everything runs off one primary database. Then traffic grows.
- Every page load turns into a handful of queries (a profile lookup, a follower count, a joined feed), and each costs the primary 20–50 ms.
- At a few thousand users, nobody notices.
- At ten million daily users and hundreds of millions of reads a day, the primary's CPU is pinned at peak. Queries queue behind each other, p99 latency balloons, and connections pile up until the pool runs out.

You are one traffic spike away from an outage.

**A beginner's instinct is to buy a bigger database.**

That works for a while, and then there are no bigger machines to buy. An expert's instinct is different: *stop recomputing the same answers.* The primary is a very expensive, very durable calculator, and it's being asked the same questions thousands of times per second.

Scaling reads means making **copies** and **precomputations**, so that something cheaper than the primary answers those questions. The skill lies in knowing exactly what each copy costs you in freshness, storage, or extra write work.

---

## 💡 Intuition first

Every read-scaling technique is a version of one idea: **serve the read from somewhere other than the authoritative primary.**

That *"somewhere else"* is always a copy of the truth, or something precomputed from it. And a copy is never free. The moment you keep a second version of the data, it can disagree with the first. It's like photocopying a price list: handy for everyone, until a price changes.

So don't ask *"how do I make reads faster?"* Picture a ladder of moves, ordered from cheapest and least invasive to most powerful and most disruptive. **Every rung trades some property of the data for read speed.**

From bottom to top:

1. **Cache aggressively.** Remember answers in fast memory, so the read never touches the database. This is by far the biggest lever, and it has its own lesson: [Caching](/synapse/system-design-from-first-principles/building-blocks/caching). *Tax: staleness, and the invalidation problem.*
2. **Add read replicas.** Keep full copies of the database that only serve reads, and send the read traffic there. *Tax: replication lag. Reads can be stale, and you lose read-your-writes.*
3. **Denormalize and precompute read models.** Store the data in the shape the read wants, so the read is one lookup instead of many joins and aggregations. *Tax: write cost, storage, and a read model that can drift from the source.*
4. **Push static-ish content to the edge.** Let CDNs serve cacheable responses from locations near the user, which cuts both latency and load on your origin. *Tax: staleness up to the TTL (time to live), and slow invalidation across the edge.*
5. **Shard for read throughput.** Split the data across machines, so no single node carries all the reads. *Tax: the biggest one. You take on cross-shard queries, hot partitions, and operational complexity.*

Climb this ladder **in order**, and stop as soon as the numbers work. Caching a hot read can be a one-line change; sharding is a multi-quarter migration. A senior engineer uses up the cheap rungs before touching the expensive ones, and can name the tax at every step.

The rest of this lesson climbs the ladder rung by rung.

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
user: "Client" {class: client}
cdn: "CDN / Edge\n(static-ish content)" {class: edge}
cache: "Cache\n(Redis / Memcached)" {class: edge}
app: "App servers" {class: svc}
replicas: "Read replicas\n(followers)" {class: data}
primary: "Primary\n(all writes)" {class: data}

user -> cdn: "1. edge hit?"
cdn -> app: "miss"
app -> cache: "2. cache hit?"
cache -> replicas: "3. read from follower"
replicas -> primary: "async replication"
app -> primary: "reads that must be fresh"
```

Read that diagram as a funnel. Each layer absorbs as much traffic as it can and passes only its misses down to the next one, which is slower and more authoritative. The primary is the one machine that must be correct, so it should see the smallest possible trickle of reads.

---

## ⚙️ How it works

### 🟢 Rung 1: cache aggressively

**The first and largest lever is to not read from the database at all.**

A cache holds `key → value` copies of hot data in memory. A read checks the cache first and only goes to the database on a miss.

This works so well because real workloads are heavily skewed: a small fraction of the data serves most of the reads. So a modest cache can absorb most of the read traffic. It turns a 50 ms database read into a sub-millisecond memory read, and it can cut database load by 70–80% at peak.

This lesson doesn't repeat how caching works. The strategies (cache-aside, read-through, write-through), eviction policies, and hard problems (invalidation, stampedes, hot keys) are all in [Caching](/synapse/system-design-from-first-principles/building-blocks/caching). What matters here is its place on the ladder. It's rung one because it's the cheapest to add and does the most good, so always reach for it first.

**The tax** is staleness, limited by your TTL, plus the constant difficulty of invalidating entries when the underlying data changes.

### 🟡 Rung 2: read replicas

When the cache misses, or the data is too varied to cache well, the read still has to hit a database. Rung two makes sure that database isn't your primary.

In single-leader replication, one node (the **leader**, or primary) accepts all writes and streams its change log to a set of **followers** (read replicas). The followers apply the same writes in the same order and serve only reads <abbr title="(p. 198)">[i]</abbr>.

You send reads to the followers and keep the primary for writes. Add followers, spread the reads across them, and read throughput grows almost linearly. This is the standard read-scaling architecture <abbr title="(p. 209)">[i]</abbr>.

**The catch: followers run behind.** Read scaling realistically needs **asynchronous** replication, where the leader reports a write as successful without waiting for followers to confirm. If it waited for all of them, a single slow follower would stall every write <abbr title="(p. 209)">[i]</abbr>.

So a follower is always a little behind the leader. The gap is usually under a second, but it has no upper limit. Under load or network trouble, a follower can lag by seconds or minutes <abbr title="(p. 209)">[i]</abbr>.

A read from a lagging follower returns **stale data**. This is eventual consistency: if you stop writing, the followers eventually catch up <abbr title="(p. 209)">[i]</abbr>.

Most of the time, a few hundred milliseconds of staleness is harmless. But one case hurts immediately: **a user reading their own writes.**

A user posts a comment, and the write lands on the leader. They refresh, and the read hits a follower that hasn't received it yet. The comment is gone. To the user, it looks like the write failed.

The guarantee that prevents this is **read-your-writes (read-after-write) consistency**. Users always see their own submitted updates, though it promises nothing about anyone else's <abbr title="(p. 210)">[i]</abbr>.

```mermaid
sequenceDiagram
    participant U as User
    participant L as Leader (primary)
    participant F as Follower (lagging)
    U->>L: POST /comment "Hello!"
    L-->>U: 200 OK (write committed)
    Note over L,F: async replication in flight — follower not yet updated
    U->>F: GET /comments (refresh)
    F-->>U: (no "Hello!") — STALE read
    Note over U,F: To the user, their own comment vanished
```

The standard fixes, in rough order of cost <abbr title="(p. 210–211)">[i]</abbr>:

- **Read from the leader for data the user may have just changed.** For example, always serve a user's own profile from the leader and everyone else's from a follower.
- **Read from the leader for a short window**, say one minute, after the user's last write. Also refuse to read from followers that lag more than a threshold. This suits apps where users can edit most of the data.
- **Remember the timestamp of the user's last write** (a log sequence number). The client sends it along, and the replica must have caught up at least that far. If not, the read waits or goes elsewhere. This is the most precise option.

Lag causes other oddities too. *Monotonic reads* means a user's successive reads never go backward in time. *Consistent prefix reads* means you see writes in the order they happened. [Replication](/synapse/system-design-from-first-principles/distributed-data/replication) covers both, along with their fixes.

**The tax of rung two is replication lag**, plus every guarantee you have to bolt on to hide it.

### 🟠 Rung 3: denormalize and precompute read models

Rungs one and two make an expensive read faster or move it off the primary. They don't change the *shape* of the work. Suppose rendering a feed means joining five tables and gathering posts from everyone the user follows. That expensive query runs on every cache miss, no matter which replica serves it.

Rung three changes the shape: **store the data already joined and aggregated, in exactly the form the read wants**. The read becomes a single key lookup. It's like a restaurant chopping vegetables before the dinner rush instead of after each order.

This is denormalization. Its more structured cousin is the **materialized read model**: a derived copy of the data, kept separately from the source of truth and optimized for one read pattern. Instead of computing a user's home feed at read time, you keep a precomputed feed row, and a background process updates it whenever a followed user posts. The read becomes trivial. The *write* now does more work, because it must update every read model it feeds.

You'll meet a pattern built on this trade later: **CQRS** (Command Query Responsibility Segregation), which deliberately splits the write model from the read model. Writes update a normalized source of truth, and a separate pipeline turns that into denormalized read models. Those updates are asynchronous, so once again you pay in freshness. See [Event-Driven, CQRS, Outbox & CDC](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc) for the full treatment, and the [News Feed](/synapse/system-design-from-first-principles/case-studies/news-feed) case study for precomputed feeds at work.

**The tax of rung three** is extra write cost, extra storage for the redundant copies, and a read model that can fall out of sync with its source.

### 🔴 Rung 4: push static-ish content to the edge

**Some reads don't need your servers at all.**

A **CDN** (content delivery network) is a network of locations near users that cache your content. It can serve static assets such as images, video, and scripts, plus any response that is the same for many users and changes slowly.

A user in Mumbai reaches an edge location 20–40 ms away instead of an origin 250 ms across an ocean, and your origin never sees the request. Edge caching can cut origin load by 90%+ and drop response times from hundreds of milliseconds to single digits for the users closest to an edge location.

The edge is a cache, so it charges the cache tax with a geographic twist. Content is stale up to its TTL, and **invalidating it is slow**, because a purge has to reach every location. That suits content that tolerates some staleness: product images, a mostly static profile page, a video segment. It's a poor fit for per-user data that must be fresh. [CDN & Edge](/synapse/system-design-from-first-principles/building-blocks/cdn-and-edge) covers edge caching, cache-control headers, and purge strategies.

### 🟣 Rung 5: shard for read throughput

Suppose you have cached, replicated, denormalized, and pushed to the edge, and reads *still* overwhelm you. The last rung splits the data itself. **Sharding** spreads the dataset across many machines, so each holds only a slice. Reads for a key go only to the shard that owns it, and total read throughput grows with the number of shards. Giving each shard read replicas multiplies this further.

Sharding is mainly a technique for scaling *writes* and dataset size. You reach for it when the data no longer fits, or when the write volume exceeds one machine. But it also raises the read ceiling, because reads spread across shards instead of competing for one node.

It comes last because it is the most invasive:

- A query that used to be a single lookup may now go to every shard.
- A badly chosen partition key creates **hot shards** that concentrate load.
- Resharding, rebalancing, and cross-shard transactions are far harder to operate than a cache.

[Sharding & Consistent Hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing) covers how to choose a partition key (*"a good key spreads load flat"*) and consistent hashing. The companion lesson [Scaling Writes](/synapse/system-design-from-first-principles/patterns/scaling-writes) covers the write side.

**The tax of rung five** is cross-shard complexity, hot-partition risk, and real operational cost.

---

## ⚖️ Trade-offs

| Rung | Gives you | Costs you (the tax) | Use when |
| --- | --- | --- | --- |
| Cache | Sub-ms reads, 70–80% less DB load; cheapest to add | Staleness (TTL-bounded); invalidation is hard | Almost always — reach first, especially for hot, skewed reads |
| Read replicas | Near-linear read throughput; offloads the primary | Replication lag → stale reads, lost read-your-writes | Read-heavy on data too varied to cache; can tolerate ~sub-second staleness |
| Denormalize / read models | Turns an expensive fan-out into one lookup | Extra write cost + storage; read model drifts from source | The read query is intrinsically expensive and runs constantly |
| CDN / edge | Cuts latency and origin load 90%+ for static-ish content | TTL staleness; slow cross-edge invalidation | Content is cacheable, shared across users, changes slowly |
| Shard | Raises the read (and write) ceiling past one machine | Cross-shard queries, hot partitions, ops burden | Data won't fit or all cheaper rungs are exhausted |

One idea runs through the whole table: **every rung trades consistency, freshness, storage, or extra write work for read speed.** There is no free read. If you can't answer *"what does this cost me?"* for a move you're proposing, you don't understand the move yet.

---

## 🔢 Numbers that matter

- **Read:write ratio.** It starts around 10:1 for a typical app and reaches 100:1+ for content-heavy systems. The higher it is, the more read scaling pays off.
- **Cache impact.** A good cache serves most reads in under a millisecond and cuts database load 70–80% at peak. That's why it's rung one.
- **Replication lag.** Usually under 1 second, but *unbounded*. A follower can fall seconds or minutes behind under load or network trouble <abbr title="(p. 200, p. 209)">[i]</abbr>. Design read-your-writes for the bad case.
- **Read-from-leader window.** A common tactic serves a user's reads from the leader for ~1 minute after their last write, and bars reads from followers lagging more than ~1 minute <abbr title="(p. 211)">[i]</abbr>.
- **Edge caching.** Can cut origin load 90%+ and drop response times from ~200 ms to <10 ms for cacheable content.
- **Rough capacity ceiling.** *Rule of thumb, not from source:* beyond roughly 50,000–100,000 read requests/second on a well-indexed single database, you need replicas and caches.

To check whether a design fits its read budget, see [Estimation & Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) and [Latency, Throughput & Percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles).

---

## 🏭 In production

Real systems run several rungs at once, and the interesting engineering is in how they combine.

**Read replicas are standard infrastructure.** Single-leader replication with async followers is built into PostgreSQL, MySQL, Oracle, and SQL Server, and it's how MongoDB and DynamoDB scale reads <abbr title="(p. 199)">[i]</abbr>. A typical production setup has three parts:

- the primary in one availability zone;
- synchronous or semi-synchronous replicas nearby, for durability;
- a fleet of asynchronous read replicas, sometimes in other regions, serving read traffic.

Operators watch **replication lag** closely, and it's cheap to measure. Every follower applies writes in the same order, so lag is simply the difference between the follower's log position and the leader's <abbr title="(p. 234)">[i]</abbr>. A lag alarm warns you early that reads are going stale.

**Read-your-writes is a routing decision, not a database feature.** It usually lives in the application or a routing layer. You either send a user's reads to the primary for a short window after they write, or track a per-session *"read at least this position"* marker and route by it. Get it wrong, and you collect *"my edit didn't save"* support tickets. The edit saved. The read just hit a lagging follower.

**Precomputed read models power the systems you use daily.** At scale, home feeds, timelines, and *"trending"* lists are almost never computed at read time. Background pipelines build them, and the read is a single lookup. This is the fan-out-on-write model from [News Feed](/synapse/system-design-from-first-principles/case-studies/news-feed), and it's the read side of the [Fan-out: Push vs Pull](/synapse/system-design-from-first-principles/patterns/fan-out-push-vs-pull) decision.

The [URL Shortener](/synapse/system-design-from-first-principles/case-studies/url-shortener) is the purest read-scaling case study in the book. A redirect is a read, the ratio is well past 100:1, and the entire design is cache plus replica over an immutable mapping. That makes it unusually forgiving, because an immutable value is never stale.

**Know when to stop.** You can scale reads *"too far."* Over-caching invites the [stampede](/synapse/system-design-from-first-principles/building-blocks/caching), when a hot key expires and thousands of requests hit the database at once to rebuild it. Leaning too hard on replicas shows lag to your users. Every rung has a point where it stops helping and starts hurting. The senior skill is recognizing which bottleneck you actually have before you add another rung.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Reading from a replica silently breaks read-your-writes.** Once you move reads to asynchronous followers, a user can write to the leader and then read stale data from a lagging follower. Their own change appears to vanish. This isn't a rare edge case. It's the *default* behavior of the architecture you just built.

If your design sends reads to replicas, say how you preserve read-your-writes for the writer, before anyone asks: a read-from-leader window, or a per-session log position. Interviewers wait for candidates to add replicas and then ask, "what happens when the user who just posted refreshes?"

</div>

A few more traps separate a working answer from a senior one:

- **Reaching for the expensive rung first.** Proposing sharding when a cache would do is the classic sign of over-engineering. Climb in order, and justify each rung with numbers before moving up.
- **Treating replication lag as zero.** *"Just add read replicas"* is incomplete if you don't name the staleness tax. Lag has no upper limit, so design for the bad case, not the median.
- **Caching data that must be fresh.** Caches and edges both introduce staleness. Account balances, seat availability, and anything else with a hard freshness requirement should skip these rungs or get explicit, aggressive invalidation. Workloads that are write-heavy or need strong consistency (a live location tracker, a collaborative editor) don't fit this ladder at all.
- **Forgetting the read model can drift.** A read model updated asynchronously is a form of eventual consistency. If its pipeline stalls, reads go stale, and it's harder to notice than replica lag. There's no built-in *"lag"* metric unless you build one.

---

## ✅ Check yourself

```quiz
{"prompt": "Your API is read-heavy (roughly 200:1 reads to writes), the hot data is small and highly skewed, and a few hundred milliseconds of staleness is acceptable. Which move do you make FIRST?", "options": ["Shard the database by user ID", "Add an in-memory cache in front of the database", "Introduce CQRS with a separate read model", "Switch to multi-leader replication"], "answer": "Add an in-memory cache in front of the database"}
```

```quiz
{"prompt": "You add read replicas and route all reads to followers. A user posts a comment and immediately refreshes, but their comment is missing. What is the direct cause?", "options": ["The write to the leader failed silently", "Asynchronous replication lag — the follower hasn't received the write yet, breaking read-your-writes", "The cache returned a stale entry", "The comment was written to the wrong shard"], "answer": "Asynchronous replication lag — the follower hasn't received the write yet, breaking read-your-writes"}
```

```quiz
{"prompt": "Which statement best captures the through-line of the read-scaling ladder?", "options": ["Each rung is strictly better than the one below it", "Every rung trades some consistency, freshness, storage, or write cost for read speed", "Sharding should always be done before caching", "Read replicas eliminate the need for a primary database"], "answer": "Every rung trades some consistency, freshness, storage, or write cost for read speed"}
```

```quiz
{"prompt": "For which content is a CDN/edge cache the STRONGEST fit?", "options": ["A user's per-request account balance", "A live collaborative document being edited in real time", "Product images and mostly-static profile pages shared across many users", "Ticket-seat availability during a flash sale"], "answer": "Product images and mostly-static profile pages shared across many users"}
```

<details>
<summary>Why is caching rung one and sharding rung five, rather than the other way around?</summary>

Because caching has the best return for the least risk.

- **Caching a hot read** is a small, reversible change with the biggest single impact on read load. It can absorb most reads and cut database load 70–80%.
- **Sharding** rewrites how data is stored and queried. It brings cross-shard queries, hot-partition risk, resharding, and a multi-quarter operational commitment.

Climb the ladder in order and stop as soon as the numbers work. That way, you don't pay the sharding tax for a problem a cache would have solved.

</details>

<details>
<summary>You must scale reads but also guarantee that a user always sees their own latest write. What do you do?</summary>

Keep the read replicas for throughput, and add read-your-writes routing for the writer. You have three practical options:

- Read data the user may have changed from the leader.
- Read from the leader for a short window (for example, one minute) after that user's last write, and bar reads from followers that lag beyond a threshold.
- Most precisely, have the client carry the log sequence number of its last write. The replica must have caught up to at least that position; otherwise, wait or go elsewhere.

The guarantee covers only the writer's own updates. It says nothing about other users' writes.

</details>

---

## 🔬 PoC — Proof of concepts

Here are the three levers this lesson pulls for reads (replicas, pooling, and a cache) in real tooling:

- [PostgreSQL — High Availability & Replication](https://www.postgresql.org/docs/current/high-availability.html)
  — read replicas and hot standby: how you get more read capacity without touching the write path.
- [PgBouncer](https://github.com/pgbouncer/pgbouncer) — connection pooling, the unglamorous fix that
  keeps many parallel reads from exhausting the database's connection slots.
- [Redis](https://github.com/redis/redis) — the cache tier in front of it all; the fastest read is
  the one that never reaches the database.

---

## 📚 Sources


- DDIA2 ch. 6 pp. 209–214 (replication lag: eventual consistency, read-your-writes, monotonic and consistent-prefix reads).
- DDIA2 ch. 6 pp. 198–200 (single-leader leader/follower model, sync vs async, lag figures).
- DDIA2 ch. 6 p. 234 (measuring replication lag).
- Related lessons: [Caching](/synapse/system-design-from-first-principles/building-blocks/caching), [Replication](/synapse/system-design-from-first-principles/distributed-data/replication), [CDN & Edge](/synapse/system-design-from-first-principles/building-blocks/cdn-and-edge), [Sharding & Consistent Hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing), [Scaling Writes](/synapse/system-design-from-first-principles/patterns/scaling-writes), [Event-Driven, CQRS, Outbox & CDC](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc), [News Feed](/synapse/system-design-from-first-principles/case-studies/news-feed), [URL Shortener](/synapse/system-design-from-first-principles/case-studies/url-shortener).
