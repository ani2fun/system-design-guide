---
title: "Linearizability & Ordering"
summary: "What 'strong consistency' precisely means — the recency guarantee of linearizability — its CAP cost, and the deeper problem of ordering: total vs causal order, Lamport clocks, and why consensus comes next."
essential: true
---

# 🧭 Linearizability & Ordering

> **Prerequisites:** [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time), [Replication](/synapse/system-design-from-first-principles/distributed-data/replication) | **You'll be able to:** define linearizability precisely and spot a violation from a timeline, decide when a system genuinely needs it versus when a weaker guarantee suffices, and reason about causal versus total ordering well enough to see why consensus is the next chapter.

---

## 🤷 Why Bother?

You replicate data so a machine can die without taking your service down. But the moment you keep more than one copy, you open a gap between them. A write lands on one replica, and a read a millisecond later hits another that hasn't caught up.

Two clients ask the same question at the same instant and get different answers. Replication buys you fault tolerance and charges you inconsistency in return <abbr title="[p. 401]">[i]</abbr>.

**There are two honest ways to cope.**

- **Expose the gap** to the application, and let developers reason about stale reads and conflicting writes. This is eventual consistency, the world of multi-leader and leaderless replication you met in [Replication](/synapse/system-design-from-first-principles/distributed-data/replication).
- **Hide the gap** entirely, and make the whole cluster behave as if there were just one copy of the data, updated in real time. That second promise is what people mean, usually vaguely, by *"strong consistency"* <abbr title="[p. 401]">[i]</abbr>.

*"Strong consistency"* is a marketing phrase until you pin it down. Does it mean my read never lags? That two writers can't both think they won? That transactions don't interleave in strange ways? These are *different* guarantees, and confusing them is one of the most expensive mistakes in system design.

This lesson pins down the precise one, **linearizability**, and shows what it costs. Then it argues that the real subject underneath is **ordering**: which event came before which. That's the hard problem that consensus exists to solve.

---

## 💡 Intuition first

Forget replicas, quorums, and clocks for a moment. Imagine the data lives in a **single variable on a single machine**. Every read and write touches that one variable, one at a time, instantly. Once you write `x = 2`, the very next read, by you or anyone, returns `2`. Nobody asks *"which copy did I hit?"* or *"is this fresh?"*, because there is only one copy.

**Linearizability is the promise that a distributed system behaves exactly like that imaginary single variable**, even though many replicas and a lossy network sit underneath <abbr title="[pp. 402–403]">[i]</abbr>.

DDIA calls it a **"recency guarantee"**, two words worth memorizing. As soon as one client's write completes, every later read, from *any* client, must return that value or a newer one, and never an older one <abbr title="[p. 403]">[i]</abbr>. There are no stale caches and no lagging replica visible to anyone.

Think of the scoreboard in a stadium. There's one board, and everyone sees the same score. Once the number changes, nobody in the stands can look up and see the old one.

If you're new to this, take away one sentence: **act as if there is one copy of the data, updated in real time.** Everything below is what it takes to keep that illusion alive.

One detail matters later. Linearizability is about a **single object**, which DDIA calls a *register*: one key in a key-value store, one row, or one document <abbr title="[p. 404]">[i]</abbr>. It is *not* about grouping several operations into an all-or-nothing transaction. Confusing the two is the classic interview trap.

---

## ⚙️ How it works

### 📜 What a linearizable history looks like

The network delays messages unpredictably, so a client never knows the exact instant its operation took effect. It only knows that it happened *somewhere* between sending the request and receiving the response <abbr title="[p. 404]">[i]</abbr>. Two rules say which answers are legal:

1. **Reads respect finished writes.** A read that **completes before** a write begins must return the old value. A read that **begins after** the write completed must return the new value. A read that **overlaps** the write may return either, because the write may *"take effect"* anywhere inside its window <abbr title="[pp. 404–405]">[i]</abbr>.
2. **The value flips once.** There is a **single instant** at which the register changes. Once *any* read returns the new value, every later read by any client must too. It may not flip back and forth <abbr title="[p. 405]">[i]</abbr>.

Rule 2 is what makes it a *recency* guarantee, not merely *"eventually consistent."* You can't read `2`, tell a colleague, and have their read a second later return `1`.

DDIA's example is a sports website. The match ends, and a write sets the final score. Aaliyah refreshes, sees it, and tells Bryce out loud, *"it's over, 2–1."* Bryce reloads. His request lands on a replica that is still catching up, and it shows the game in progress.

Aaliyah's read *completed* before Bryce's *began*, so linearizability demands that he see a value at least as fresh. He didn't. They only noticed because a second channel, Aaliyah's voice, carried the information faster than replication did <abbr title="[pp. 403–404]">[i]</abbr>.

```mermaid
sequenceDiagram
    autonumber
    participant A as Aaliyah
    participant L as Leader replica
    participant R as Lagging replica
    participant B as Bryce
    Note over L: Full-time whistle<br/>WRITE score = 2-1 COMPLETES
    A->>L: read score
    L-->>A: 2-1 (final)
    Note over A,B: out-of-band channel (she tells him)
    A-)B: "It's over, 2-1!"
    B->>R: reload (read score)
    R-->>B: 1-0 (still catching up)
    Note over B,R: Read BEGAN after the write COMPLETED,<br/>yet returned a stale value = linearizability VIOLATION
```

If the system *were* linearizable, Bryce's read, which began strictly after Aaliyah's completed, would have to return `2-1` or newer, no matter which replica it touched.

### 🔐 A third operation: compare-and-set

Reads and writes alone don't capture everything. The decisive primitive is **compare-and-set**. `CAS(x, expected, new)` atomically sets `x` to `new` **only if** `x` currently equals `expected`, and otherwise fails <abbr title="[p. 406]">[i]</abbr>.

CAS says *"I want to be the one who changes this, but only if nobody beat me to it."* Locks, leader election, and uniqueness are all built from it. A linearizable CAS is strictly harder than linearizable reads and writes. You can't build it on quorums alone; it needs consensus <abbr title="[p. 413]">[i]</abbr>.

### 🔎 What makes a real system linearizable — or not

Go through the replication strategies from [Replication](/synapse/system-design-from-first-principles/distributed-data/replication):

- **Single-leader replication** *can* be linearizable, if reads and writes go to the leader **and you actually know who the leader is**. A *"delusional"* former leader that still serves requests violates it, and asynchronous failover can lose a committed write <abbr title="[p. 411]">[i]</abbr>. Knowing who the true leader is itself requires consensus.
- **Consensus algorithms** (Raft and others) are single-leader replication with automatic, safe leader election added. So they *can* be linearizable. But reads can be stale if the leader serves them without confirming again that it is still the leader <abbr title="[pp. 411–412]">[i]</abbr>.
- **Multi-leader replication** is never linearizable, because concurrent writes on different leaders conflict <abbr title="[p. 412]">[i]</abbr>.
- **Leaderless / quorum replication** is *probably not* linearizable, which surprises people.

**Why quorums fall short.** The condition `w + r > n` supposedly guarantees that readers and writers overlap. Even so, variable network delay can produce a nonlinearizable history. A read that begins after another completed can still return an *older* value <abbr title="[p. 412]">[i]</abbr>.

Last-write-wins on time-of-day clocks (Cassandra, ScyllaDB) is almost certainly nonlinearizable, because clock skew puts writes in the wrong order <abbr title="[p. 412]">[i]</abbr>. You can add linearizability to Dynamo-style quorums with synchronous read repair, at a cost, but you never get a linearizable CAS <abbr title="[pp. 412–413]">[i]</abbr>.

In short, `w + r > n` guarantees that you *overlap* with the latest write, not that your *order* matches real time. Overlap is not recency.

### 🎯 When you actually need it

Linearizability is expensive. Spend it only where correctness genuinely depends on a single, agreed, up-to-date value <abbr title="[pp. 408–409]">[i]</abbr>.

- **Locking and leader election.** A single-leader system must have exactly one leader; two is **split brain**. The lease that elects the leader must be linearizable, or two nodes can hold it at once. This is what ZooKeeper and etcd are *for*.
- **Uniqueness constraints.** One account per email, one username, one booking per seat: each is an atomic CAS on that name at write time. Without linearizability, two concurrent requests both *"win."*
- **Cross-channel timing dependencies.** These occur when two parts of a system are connected by two different paths. DDIA's example is a video transcoder. A web server writes the raw file to storage, then queues a *"transcode this"* message. If the file store isn't linearizable, the message can arrive before internal replication finishes. The worker then fetches a file that isn't there yet, and the job is permanently corrupted <abbr title="[p. 410]">[i]</abbr>.

You saw a close relative of that last bug, fencing a paused leader, in [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time).

**When you *don't* need it:** constraints you can enforce loosely. Overselling a flight is recoverable, because the airline can rebook you and apologize <abbr title="[pp. 409–410]">[i]</abbr>. Foreign-key and many attribute constraints don't need it either. Ask: *"does correctness break, or is this just untidy and fixable after the fact?"*

### 💸 The cost: CAP, and latency even without faults

**Here's the bill.**

Picture two datacenters with a client near each, and the link between them is cut. That is a **network partition**. What happens next depends on how you replicate <abbr title="[pp. 413–414]">[i]</abbr>:

- **Multi-leader:** each side keeps taking writes and reconciles later. It's available, but not linearizable.
- **Single-leader (or consensus):** the side *without* the leader can't do writes or linearizable reads at all. Those clients have an outage until the link heals <abbr title="[pp. 413–414]">[i]</abbr>.

That fork is the entire content of the **CAP theorem**. When partitioned, a system must choose <abbr title="[pp. 414–415]">[i]</abbr>:

- **CP:** stay consistent, and become unavailable on the cut-off side.
- **AP:** stay available, and give up linearizability.

DDIA endorses a better phrasing: "**consistent *or* available when partitioned**." You don't *"pick two of three,"* because a partition is a fault that happens *to* you, not a property you choose <abbr title="[p. 416]">[i]</abbr>.

Formal CAP is too narrow to be much use in design. It covers one consistency model (linearizability) and one fault (partitions), which Google's data puts at **under 8%** of incidents <abbr title="[p. 415]">[i]</abbr>. Real work needs the fuller PACELC framing (*Else, Latency vs Consistency*), which we develop later in this module.

**People miss this part: linearizability costs you even when nothing is broken.** The Attiya–Welch result says that if you insist on linearizability, the response time of reads and writes is *at least proportional to the uncertainty in network delay*. On a jittery network, linearizable operations are inescapably slow, and no cleverer algorithm rescues you <abbr title="[p. 417]">[i]</abbr>.

Even RAM on a multi-core CPU isn't linearizable without a memory barrier, because each core has its own cache and store buffer. CPU designers dropped it purely for **performance, not fault tolerance** <abbr title="[pp. 416–417]">[i]</abbr>. Most systems give up linearizability for everyday speed too, not just to survive partitions.

### 🧩 The deeper idea: ordering

Ask *why* linearizability is hard, and you reach something more fundamental: **ordering**. Linearizability is really the demand for a single, total, real-time order that every node agrees on. Much of its cost is the cost of agreeing on that order.

**Total order** means you can compare any two operations. For every pair, everyone agrees which came first. A linearizable register imposes a total order that matches real time. It's expensive because it forces a decision even between operations that never interacted.

**Causal order** is weaker, cheaper, and often *sufficient*. It orders only related operations. If A *could have influenced* B, because you read a value and then wrote something based on it, everyone must agree A came first. Truly concurrent operations, where neither could have seen the other, stay unordered.

A family history works like this. A parent was clearly born before their child, so the order is fixed. Two distant cousins who never met can be listed in either order, and nothing breaks.

Causal consistency is, in fact, the **strongest model that stays available under a partition**, so it doesn't force the CAP choice. For many requirements, it's all you need:

- *"Don't show the reply before the comment."*
- *"Don't show the photo before the privacy setting meant to hide it."*

So the real design question is rarely *"linearizable or not?"* It's "do I need *total* order here, or does *causal* order suffice?" Total order, and so linearizability, is what you pay consensus for. Causal order is often far cheaper.

### 🔢 Capturing order without a global clock: logical clocks

How do you establish order across machines? [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) showed that you must **never** order events by wall-clock time, because every clock drifts and NTP skew silently puts events in the wrong order.

The answer is a **logical clock**: an algorithm that *counts events* instead of *measuring time* <abbr title="[pp. 419–420]">[i]</abbr>. Its timestamps don't tell you what o'clock it is. They only tell you which of two events is earlier, like numbered tickets at a deli counter.

The classic is a **Lamport clock** (Lamport, 1978). Each node keeps a counter and follows two rules <abbr title="[pp. 420–421]">[i]</abbr>:

- When you generate any event, increment your counter.
- When you receive a message with a counter greater than your own, jump yours up to match. Then increment on your next event.

The timestamp is the pair **(counter, node ID)**. You compare counters first, and the node ID breaks ties, so every timestamp is globally unique. For example, `(1,"A") < (1,"C") < (2,"B")` <abbr title="[p. 421]">[i]</abbr>.

The jump-forward rule makes the clock *causal*: if A happened before B, A's timestamp is less than B's. So you get a **total order consistent with causality**. Crucially, you do **not** get linearizability <abbr title="[p. 420]">[i]</abbr>.

```mermaid
sequenceDiagram
    autonumber
    participant A as Node A (ctr=0)
    participant B as Node B (ctr=0)
    Note over A: local event -> ctr 1 -> stamp (1,A)
    Note over B: local event -> ctr 1 -> stamp (1,B)
    Note over B: local event -> ctr 2 -> stamp (2,B)
    B->>A: message tagged ts=(2,B)
    Note over A: max(local 1, incoming 2)=2, then +1<br/>-> ctr 3 -> stamp (3,A)
    Note over A,B: (1,A) & (1,B): concurrent, same counter,<br/>tie-broken arbitrarily by node id
    Note over A,B: (2,B) -> (3,A): causal link preserved<br/>because the message pulled A's clock forward
```

Lamport clocks have two limits.

**1. They have no relation to physical time.** You can't ask *"what happened Tuesday"* without storing wall time separately, and nodes that never talk drift to wildly different counters <abbr title="[p. 421]">[i]</abbr>. **Hybrid logical clocks (HLC)** fix this. They base the counter on physical-clock units but keep the jump-forward rule. The timestamp reads almost like wall time, yet it stays causally consistent and never goes backward, even when NTP does. CockroachDB uses this <abbr title="[pp. 421–422]">[i]</abbr>.

**2. They hide concurrency.** Given two Lamport or HLC timestamps, you can't tell whether the events were causally ordered or concurrent. To *detect* concurrency, so you can surface a conflict instead of silently picking a winner, use a **vector clock**. It keeps one counter per node, stored with each write. It can tell apart *"A before B,"* *"B before A,"* and *"concurrent."* The cost is that timestamps grow with the number of nodes <abbr title="[p. 422]">[i]</abbr>. This is the machinery behind sibling detection in leaderless replication.

### 🚧 Why logical clocks still aren't enough — linearizable ID generators

This is the wall that pushes us toward consensus. Consider a distributed **ID generator**.

A counter on a single node is simple, fits in 64 bits, and encodes creation order. It is even linearizable, because it adds and returns in one atomic step. But it's a single point of failure, a throughput bottleneck, and brutally slow for a client on the other side of the planet <abbr title="[pp. 417–418]">[i]</abbr>.

Every alternative gives up some order <abbr title="[pp. 418–419]">[i]</abbr>:

- Sharded ranges and preallocated blocks lose the ordering.
- Random UUIDv4 has none.
- Schemes with a wall-clock prefix (Snowflake, UUIDv7, ULID) give only *approximate* order. An earlier write from a node with a fast clock can get a higher ID than a later write from a node with a slow clock.

**Surely a Lamport/HLC generator fixes it?**

Not quite, and the gap is the whole point. Linearizability demands that **if A completed before B began, B gets the higher ID, even if A and B ran on nodes that never communicated** <abbr title="[p. 423]">[i]</abbr>. A Lamport clock only promises that a node's timestamp exceeds the ones it has *actually seen*. If two nodes never exchanged a message, their counters can stand in any relation.

DDIA's example makes this concrete. You set your account to private on your laptop, then upload a photo from your phone. The two actions hit different databases, and the ID generator isn't linearizable. The photo can get a *lower* timestamp than the privacy change.

So a viewer's snapshot can include the photo while the account still reads as public <abbr title="[pp. 423–424]">[i]</abbr>. Causal order didn't save you, because the devices never talked. Only *real-time* recency would have.

**The fix is a genuinely linearizable ID generator.** A single node atomically increments and returns a counter. It persists the counter so a crash can't hand out duplicates, and it replicates it for fault tolerance. TiDB/TiKV's **timestamp oracle** works this way, after Google's Percolator <abbr title="[p. 424]">[i]</abbr>.

It hands out IDs in **batches** to spread the cost of persisting and replicating. A crash may then *skip* IDs, but it never duplicates or reorders them <abbr title="[p. 424]">[i]</abbr>. You can't shard it without breaking the order, so every request goes to one region. That's tolerable, because one node can do this simple job at high throughput.

Spanner takes the other road. Its physical clocks return a time *range*, and it *waits out the uncertainty* to get linearizable order with no communication. It pays by buying synchronized clock hardware <abbr title="[pp. 424–425]">[i]</abbr>.

**Notice what the linearizable generator quietly required:** a single node that everyone agrees is *the* generator, with safe failover. That is consensus.

A logical clock alone can't enforce a lock or a uniqueness constraint. A node can never *know* its timestamp is the lowest without hearing from every node that might have generated one. If one is unreachable, the scheme stalls, so it isn't fault-tolerant <abbr title="[p. 425]">[i]</abbr>. Fault-tolerant agreement on a single value needs something stronger: **consensus**, the next lesson.

---

## ⚖️ Trade-offs

| Guarantee | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Linearizability (total order) | Recency: reads never stale; safe CAS, locks, uniqueness | Latency ∝ network-delay uncertainty *always*; unavailable on the cut-off side under a partition (CP) | Leader election, uniqueness, seat/inventory booking, cross-channel handoffs |
| Causal consistency | Agreement on cause→effect order; stays available under partition | Concurrent ops unordered; needs metadata (vector clocks) to track dependencies | Comments/replies, collaborative editing, "hide-before-reveal" ordering |
| Eventual consistency | Highest availability, lowest latency | Stale reads, conflicts surfaced to the app | Caches, feeds, counters where "off by a bit, briefly" is fine |
| Single-node autoincrement ID | Linearizable, ordered, compact (64-bit) | SPOF, throughput bottleneck, bad for remote regions | Small/regional systems; the mental baseline |
| Wall-clock-prefixed ID (Snowflake/UUIDv7) | Local generation, no coordination, roughly time-ordered | Only *approximate* order (clock skew inverts pairs); not linearizable | Distributed ID at scale where exact order isn't required |
| Linearizable ID oracle (timestamp oracle) | Exact order + fault tolerance | Single region; every request funnels through it | MVCC/transaction IDs needing true recency |

---

## 📐 Numbers that matter

- **Autoincrement ID width:** 64 bits comfortably; 32 bits is risky above ~4 billion records <abbr title="[p. 417]">[i]</abbr>. Random UUIDv4 is 128 bits with no ordering <abbr title="[pp. 418–419]">[i]</abbr>.
- **Linearizable latency floor:** response time is *at least proportional to the uncertainty of network delay* (Attiya–Welch), and no faster linearizable algorithm exists <abbr title="[p. 417]">[i]</abbr>. So your network jitter [percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles) directly limit how low your linearizable p99 can go.
- **Partitions as a fault source:** under 8% of incidents in Google's data. CAP optimizes for a rare case <abbr title="[p. 415]">[i]</abbr>.
- **Lamport timestamp size:** a compact `(counter, node ID)` pair. A vector clock is ~one integer *per node*, so reach for it only when you must *detect* concurrency <abbr title="[p. 422]">[i]</abbr>.

For back-of-envelope ID throughput and cross-region round trips, see [Estimation & Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).

---

## 🏭 In production

**etcd and ZooKeeper** are the industry's workhorses for linearizability. They exist precisely because it's too hard to build yourself. Both provide linearizable writes through consensus. Reads differ, though: **ZooKeeper's reads may be stale**, because they aren't guaranteed to come from the current leader, while **etcd since v3 gives linearizable reads by default** <abbr title="[pp. 408, 436]">[i]</abbr>.

Kubernetes stores all cluster state in etcd for exactly this reason: one agreed, up-to-date view of *"what should be running."* A service that does leader election *"using ZooKeeper"* is buying a linearizable lease plus an increasing fencing token, which protects it from the paused-zombie problem in the faults lesson.

**Snowflake-style ID generators** (X/Twitter, now echoed by UUIDv7, ULID, Hazelcast Flake, MongoDB ObjectIDs) are the pragmatic answer when you *don't* need exact order. They put a wall-clock prefix in the high bits, with machine and sequence bits below. Each node generates IDs locally with zero coordination <abbr title="[pp. 418–419]">[i]</abbr>. The trade is that IDs are only *roughly* sorted by time. That's fine for a URL shortener key or a tweet ID, and unacceptable for a transaction commit order.

**CockroachDB and Google Spanner** solve the same problem, ordering without a trustworthy global clock, in two ways:

- **CockroachDB** uses hybrid logical clocks to timestamp transactions with causal consistency and no special hardware <abbr title="[p. 422]">[i]</abbr>.
- **Spanner** took the capital-intensive path. GPS and atomic clocks in every datacenter (TrueTime) limit the clock uncertainty, and Spanner *waits it out*. That buys linearizable ordering across continents with no communication between nodes <abbr title="[pp. 424–425]">[i]</abbr>.

**Riak and Cassandra** sit on the other side. Riak skips synchronous read repair for performance. Cassandra waits for it on quorum reads, but it *still* loses linearizability, because its last-write-wins uses time-of-day clocks <abbr title="[pp. 412–413]">[i]</abbr>. So don't use Cassandra as a lock service or to enforce uniqueness, which is a common mistake.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Linearizability ≠ serializability.** They sound alike and get swapped constantly, but they answer different questions <abbr title="[pp. 407–408]">[i]</abbr>.

- **Serializability** is a *transaction isolation* level. Multi-object transactions behave as if they ran one at a time in *some* serial order. That order **need not match real time**, so stale reads are allowed.
- **Linearizability** is a *recency* guarantee on *single-object* reads and writes. It has no transactions and no protection against write skew across objects. But any later operation must observe a state at least as new as any earlier completed one <abbr title="[pp. 407–408]">[i]</abbr>.

Providing **both** is **strict serializability** (strong-1SR). Spanner and FoundationDB offer it. CockroachDB gives serializability with only *some* recency, because it skips the expensive coordination between transactions that strict serializability needs <abbr title="[p. 408]">[i]</abbr>.

In an interview: *linearizability is about a single register being fresh; serializability is about a group of operations not interleaving badly.* You can choose the two largely independently <abbr title="[p. 408]">[i]</abbr>.

</div>

Other traps that catch people:

- **"Quorum reads (`w + r > n`) are linearizable."** No. Overlapping with the latest write is not the same as a consistent real-time order. DDIA shows a nonlinearizable execution even at `n=3, w=3, r=2` <abbr title="[p. 412]">[i]</abbr>. So Dynamo-style replication is not strongly consistent by default, and it never gives you CAS.
- **"Everything should be linearizable to be safe."** It's a *latency tax you pay all the time*, not just under partition <abbr title="[p. 417]">[i]</abbr>. Reserve it for the operations where correctness truly breaks, and use causal or eventual consistency elsewhere.
- **"We'll order events by timestamp."** Wall-clock ordering across nodes is a bug, as [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) showed. Use logical/HLC clocks for causal order, and a linearizable oracle for real-time recency.
- **"CAP means pick two of three."** The honest framing is *consistent or available **when partitioned***. In normal operation, availability and consistency don't conflict the way the triangle implies <abbr title="[p. 416]">[i]</abbr>.

---

## ✅ Check yourself

```quiz
{"prompt": "A read that BEGINS strictly after another client's write has COMPLETED returns the value from before that write. Which guarantee is violated?", "options": ["Serializability", "Linearizability", "Causal consistency", "Read-your-writes"], "answer": "Linearizability"}
```

```quiz
{"prompt": "Which statement correctly distinguishes linearizability from serializability?", "options": ["Linearizability groups operations into transactions; serializability is per-object", "Linearizability is a recency guarantee on a single object; serializability is an isolation level over multi-object transactions whose serial order need not match real time", "They are two names for the same guarantee", "Serializability guarantees reads are never stale; linearizability allows stale reads"], "answer": "Linearizability is a recency guarantee on a single object; serializability is an isolation level over multi-object transactions whose serial order need not match real time"}
```

```quiz
{"prompt": "You need a distributed ID generator whose IDs are EXACTLY ordered by real time — if A finished before B started, A must get the smaller ID, even if the two nodes never communicated. Which approach delivers this?", "options": ["Lamport/hybrid-logical-clock timestamps generated per node", "Random UUIDv4 generated locally", "A linearizable single-node timestamp oracle (or Spanner-style clock-uncertainty wait)", "Snowflake IDs with a wall-clock prefix"], "answer": "A linearizable single-node timestamp oracle (or Spanner-style clock-uncertainty wait)"}
```

```quiz
{"prompt": "Under a network partition, a linearizable single-leader database on the side WITHOUT the leader will:", "options": ["Keep accepting writes and reconcile later", "Serve writes and linearizable reads normally", "Refuse writes and linearizable reads until the link heals (CP)", "Silently return stale data as if nothing happened"], "answer": "Refuse writes and linearizable reads until the link heals (CP)"}
```

<details>
<summary>Why does a Lamport clock give total order consistent with causality, yet still fail to provide a linearizable ID generator?</summary>

**What Lamport gives you.** The jump-forward rule guarantees that if A *happened before* B, meaning a chain of messages links them, then A's timestamp is smaller. That's causal order, and the `(counter, node ID)` tie-break turns it into a total order.

**What linearizability adds.** If A *completed in real time* before B *began*, B must get the larger ID, **even if the two never exchanged a message**. Nodes that never communicate can have counters in any relation. So an event that is later in real time can get a smaller Lamport timestamp.

Lamport captures *causal* precedence, not *real-time* recency, and recency is what linearizability adds <abbr title="[pp. 420, 423]">[i]</abbr>.

</details>

<details>
<summary>Your team wants to enforce "one account per email address" across a sharded, multi-region user service. Which consistency guarantee do you need, and why can't a Snowflake-style ID generator or a Lamport clock provide it?</summary>

You need **linearizability** on the check: an atomic compare-and-set on the email key, so two concurrent signups can't both succeed <abbr title="[p. 409]">[i]</abbr>.

- **A Snowflake/UUID generator** only hands out *distinct* identifiers. It says nothing about whether two requests for the *same* email raced.
- **A Lamport clock** can order events it has seen. But a node can't *know* its proposal is the winner without hearing from every node that might have proposed the same email. If one is unreachable, it stalls, so it isn't fault-tolerant <abbr title="[p. 425]">[i]</abbr>.

Fault-tolerant agreement on a single winner is the definition of **consensus**. That is why uniqueness constraints go through a consensus-backed store (etcd/ZooKeeper) or a linearizable database, not a bare ID generator.

</details>

---

## 🔬 PoC — Proof of concepts

The consistency hierarchy this lesson formalizes, mapped and stress-tested:

- [Jepsen — consistency models](https://jepsen.io/consistency) — the definitive map from linearizable
  down through causal to eventual, with the phenomena that separate each level.
- [Please stop calling databases CP or AP](https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html)
  — Kleppmann on why linearizability (not *"consistency"* in the vague sense) is the property CAP is
  actually about.
- [Jepsen analyses](https://jepsen.io/analyses) — real systems caught violating the ordering they
  claimed to provide; where the theory meets an actual failing test.

---

## 📚 Sources

- DDIA2 ch. 10 pp. 401–402 (eventual vs strong consistency; two philosophies)
- DDIA2 ch. 10 pp. 402–407 (linearizability defined; recency guarantee; register; read/write/CAS rules; vs weaker models)
- DDIA2 ch. 10 pp. 407–408 (linearizability vs serializability; strict serializability / strong-1SR)
- DDIA2 ch. 10 pp. 408–411 (relying on linearizability: locks/leader election, uniqueness, cross-channel race; implementing it across replication strategies)
- DDIA2 ch. 10 pp. 412–413 (quorums not linearizable; Dynamo-style; CAS needs consensus)
- DDIA2 ch. 10 pp. 413–417 (cost of linearizability; CAP; PACELC; performance-not-fault-tolerance; Attiya–Welch bound)
- DDIA2 ch. 10 pp. 417–422 (ID generators; single-node autoincrement; distributed alternatives; logical clocks; Lamport; hybrid logical; vector clocks)
- DDIA2 ch. 10 pp. 423–425 (linearizable ID generators; timestamp oracle; Spanner clock-uncertainty wait; why logical clocks can't enforce constraints → consensus)
- DDIA2 ch. 9 pp. 358, 367–369 (clock drift, NTP skew, process pauses — why wall-clock ordering across nodes is unsafe; carried via the Faults, Clocks & Time lesson)
