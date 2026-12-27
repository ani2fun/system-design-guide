---
title: "Consensus & Coordination"
summary: "Getting a group of machines to agree on one value despite failures: why total-order broadcast, linearizable CAS, locks, uniqueness, and atomic commit are all consensus in disguise — and why you reach for ZooKeeper/etcd instead of building it yourself."
essential: true
---

# 🗳️ Consensus & Coordination

> **Prerequisites:** [Linearizability & Ordering](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering), [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) | **You'll be able to:** explain what consensus is and recognize the many everyday problems that are secretly the same problem; state the FLP impossibility result honestly and say how real systems get around it; and decide when to reach for a coordination service like ZooKeeper or etcd — and why you should almost never build consensus yourself.

---

## 🤷 Why Bother?

The [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) lesson pointed at one uncomfortable conclusion: a node can know almost nothing for certain about the other nodes. Silence is ambiguous, clocks disagree, and a process can black out and wake up to find the world has moved on. Yet a huge amount of what we want from a distributed system comes down to one request that only sounds simple:

**Get a set of machines to agree on one value.**

- Which follower becomes the new leader after the old one dies?
- Who holds the lock on this file right now?
- Who claimed this username first, Aaliyah or Bryce?
- Did *every* shard in this transaction agree to commit, or must they all abort?
- In what order did these writes happen, so that every replica applies them identically?

In each case, a group of machines must arrive at one answer and stick to it. Some of them may be slow, crashed, or unreachable at the worst possible moment.

**On a single machine, all of these are trivial: a mutex, an autoincrement column, one `if` statement.**

The difficulty comes *entirely* from wanting fault tolerance <abbr title="[p. 428]">[i]</abbr>. Get it wrong, and you get the split-brain corruption bugs that haunt real systems. Two nodes both think they are the leader, both write, and both overwrite each other.

This lesson is about **consensus**, the mechanism that lets a group agree safely. It is also about why you should reach for an existing implementation rather than building your own.

---

## 💡 Intuition first

Start with no computers. A committee must pick one restaurant for dinner, and people shout suggestions. How do you guarantee that everyone walks out believing the *same* decision, even if a couple of members leave partway through? Two ideas get you most of the way, and they are the heart of every real consensus algorithm.

**Majority rules.** A decision is *"official"* only once **more than half** the members agree to it. This works because any two majorities of the same group must share at least one member. So you can never have two conflicting decisions that are both *"officially"* approved. If Aaliyah's proposal got 3 of 5 votes and Bryce's also claimed 3 of 5, at least one person voted for both, which isn't allowed.

As a bonus, a majority can go ahead even if a minority has left. With 5 members, 2 can walk out and you still have 3 to form a majority <abbr title="[pp. 428–429, 372–373]">[i]</abbr>.

**Have one person run the meeting at a time.** Free-for-all shouting is chaos. It's simpler if one member acts as chair, collects proposals, and announces decisions, while everyone else just agrees or disagrees.

The tricky part is what happens when the chair leaves. You must choose a new chair *without* two people both believing they're in charge. The fix is to number the chairs: #1, then #2, then #3. If the old chair #1 wakes up and tries to run the meeting, everyone sees that #2 is now in charge and ignores them.

That's the intuition. **Getting machines to agree needs a majority vote and a leader**, plus a way to hand off leadership cleanly. If you're new to this, you can stop here and be roughly right.

The rest of the lesson makes those two ideas precise. It shows why even they can't *guarantee* progress in the worst case (FLP), and what a real coordination service gives you on top.

---

## ⚙️ How it works

### 📋 What consensus formally asks for

In the textbook version, one or more nodes **propose** values, and the algorithm **decides** on one of them. Four properties must hold <abbr title="[pp. 427–428]">[i]</abbr>:

- **Uniform agreement:** no two nodes decide differently.
- **Integrity:** once a node has decided, it never changes its mind.
- **Validity:** if a node decides value *v*, then some node proposed *v*. (This rules out the cheat of "always decide `null`.")
- **Termination:** every node that doesn't crash eventually decides.

The first three are **safety** properties. If one is violated, you can point to the specific, irreversible moment when it happened. The fourth, termination, is a **liveness** property: *"something good eventually happens"* <abbr title="[p. 428]">[i]</abbr>.

That split is the whole game. If you didn't need fault tolerance, safety would be trivial, because you could hardcode one node as a dictator that always wins. **All** the difficulty lies in terminating when nodes can crash and stay gone <abbr title="[p. 428]">[i]</abbr>.

### 🎭 The many faces of consensus

This insight makes consensus worth a whole lesson. A family of problems that look unrelated are **exactly equivalent**. If you can solve any one of them, you can mechanically convert that solution into a solution for all the others <abbr title="[pp. 426–427]">[i]</abbr>. That's why they share one name.

| Problem | What it looks like | Why it's consensus |
| --- | --- | --- |
| Single-value agreement | Elect a leader; grant a lock/lease | Nodes propose "me"; one is decided <abbr title="[p. 427]">[i]</abbr> |
| Linearizable compare-and-set | Atomic CAS on a register | Each proposer does `CAS(null → me)`; the winner is decided <abbr title="[p. 429]">[i]</abbr> |
| Uniqueness constraint | First to claim a username/email wins | A CAS on the name — same as above <abbr title="[p. 409]">[i]</abbr> |
| Total order broadcast | A shared append-only log all nodes read in one order | One consensus instance per log slot <abbr title="[pp. 429–431]">[i]</abbr> |
| Atomic commit | All shards in a distributed txn commit, or all abort | Decide "commit" only if none voted abort <abbr title="[p. 432]">[i]</abbr> |
| Fetch-and-add | A linearizable counter / ID generator | Solvable via CAS — *but with a catch, below* <abbr title="[p. 431]">[i]</abbr> |

**The most useful member of the family is the shared log.** Its formal name is **total order broadcast**: a protocol that delivers messages to every node in the same order <abbr title="[p. 430]">[i]</abbr>.

Suppose every entry in the log is a write, and every replica applies the entries in that fixed order with deterministic logic. Then all replicas end up identical. This is **state machine replication**, and it's exactly how a consensus-backed database keeps its copies the same <abbr title="[p. 433]">[i]</abbr>. Give two cooks the same recipe and the same ingredients, have them follow the steps in the same order, and you get the same dish.

The same idea sits underneath [single-leader replication](/synapse/system-design-from-first-principles/distributed-data/replication) and behind the atomic commit in [distributed transactions](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions).

**One member is a near-miss worth knowing: fetch-and-add**, a plain counter. You can build it from CAS, but alone it solves consensus for only **two** proposers. If three nodes race and the winner crashes before announcing itself, the losers can't tell who won, and they can't safely proceed.

So it has a **consensus number of 2**, whereas CAS and shared logs have a consensus number of **∞** <abbr title="[pp. 431–432]">[i]</abbr>. In practice, a bare atomic counter is *not* enough to build leader election on.

### 🚫 The honest bad news: FLP

Before we build anything, we have to be honest about a limit. The **FLP result** (Fischer, Lynch, and Paterson) proves that **no deterministic algorithm can *guarantee* it will always reach consensus if even one node may crash** <abbr title="[p. 426]">[i]</abbr>.

**Read that carefully, because people routinely overstate it.**

FLP does *not* say consensus is impossible. Real systems reach consensus millions of times a day. It says three specific things:

1. It applies to the **fully asynchronous** model: no clocks, no timeouts, and no limit on message delay.
2. It affects only **termination** (liveness). Safety is never at risk.
3. So in that model, you can't promise that consensus will *always finish*.

Real networks give you the way out: **timeouts and randomization**. Once a node may use a clock to *suspect* that another node has died, consensus becomes solvable in practice, even if that suspicion is sometimes wrong <abbr title="[p. 426]">[i]</abbr>.

Real algorithms assume partially synchronous timing. The network behaves most of the time and only occasionally misbehaves, which is a realistic model of the systems we run. So FLP is not a wall. It's the reason every practical consensus system has a *timeout setting* and sometimes wastes time on an election it didn't need.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**Definition — the non-Byzantine assumption.** All the mainstream algorithms (Raft, Paxos, Viewstamped Replication, Zab) assume nodes are *unreliable but honest*. They may crash, restart, disconnect, or be slow. But if they respond, they follow the protocol and tell the truth <abbr title="[p. 426]">[i]</abbr>. Tolerating nodes that actively *lie* (Byzantine faults) is a harder, more expensive problem. Blockchains need it; it's out of scope here.

</div>

### 🏃 How leader-based consensus actually runs

Nearly every practical algorithm (Raft, Multi-Paxos, Viewstamped Replication, Zab) shares one skeleton. You can reason about all of them without reading the papers <abbr title="[pp. 434–435]">[i]</abbr>:

1. **A quorum elects a leader.** Nodes vote, and a candidate that collects votes from a majority becomes leader.
2. **Every proposal needs a second quorum vote.** Before a value (a log entry) is confirmed, the leader copies it to a majority and waits for their acknowledgment. Only then is it *"committed"* and safe to report to the client.

That's **two rounds of voting**, one to elect and one per proposal. Their quorums must overlap, so a successful proposal always shares a node with the latest election <abbr title="[p. 435]">[i]</abbr>. Each round needs only a *majority*, so the system tolerates a minority being down.

Here is a single proposal flowing through a five-node cluster. One follower misses the round entirely, yet the entry is still committed, and the follower catches up later:

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader (epoch 7)
    participant F1 as Follower 1
    participant F2 as Follower 2
    participant F3 as Follower 3 (lagging)
    C->>L: write x = 42
    Note over L: Append to local log,<br/>not yet committed
    L->>F1: replicate x=42 (epoch 7)
    L->>F2: replicate x=42 (epoch 7)
    L->>F3: replicate x=42 (epoch 7)
    F1-->>L: ack
    F2-->>L: ack
    Note over F3: packet lost —<br/>no ack this round
    Note over L: 3 of 5 acked (leader + F1 + F2)<br/>= majority quorum reached
    L->>C: committed ✓
    L-)F3: retransmit x=42 later
    F3-->>L: ack (catches up)
```

Notice what majority buys you: the write is confirmed **without** waiting for the slow follower. When F3 catches up later, the decision doesn't change. The value was committed the instant a majority held it.

Any future leader is guaranteed to have it, too. A new election also needs a majority, and that majority must overlap the one that committed this write.

### 👑 Electing a leader without two leaders

**The subtle part is handing off leadership.**

It looks like a chicken-and-egg problem: you need consensus to elect a leader, but a leader to run consensus. The way out is not to require a unique leader *at all times*.

Instead, each algorithm defines an **epoch number** and guarantees that the leader is unique **within** one epoch <abbr title="[pp. 434–435]">[i]</abbr>. Raft calls it a *term*, Paxos a *ballot*, and Viewstamped Replication a *view*. It's the chair number from our committee.

Here is how it plays out:

1. A node suspects the leader has died, because its heartbeat timed out. It starts an election with a **higher** epoch number.
2. A node votes for a candidate only if it isn't already aware of a leader with a higher epoch.
3. Suppose the old leader was merely paused and wakes up. Its epoch is now stale. The moment it tries to act, other nodes see that a higher epoch exists and refuse it.

```mermaid
sequenceDiagram
    participant N1 as Node 1 (old leader, epoch 7)
    participant N2 as Node 2 (candidate)
    participant N3 as Node 3
    participant N4 as Node 4
    Note over N1: pauses (GC / VM suspend)
    Note over N2: heartbeat timeout —<br/>suspects leader dead
    N2->>N2: start election, epoch 8
    N2->>N3: request vote (epoch 8)
    N2->>N4: request vote (epoch 8)
    N3-->>N2: vote (my log ≤ yours)
    N4-->>N2: vote
    Note over N2: majority (N2,N3,N4) →<br/>leader for epoch 8
    Note over N1: wakes up, still thinks<br/>it's leader (epoch 7)
    N1->>N3: replicate (epoch 7)
    N3-->>N1: REJECT — I've seen epoch 8
    Note over N1: steps down
```

Algorithms differ only in how they make sure the new leader doesn't lose entries the old one already committed <abbr title="[pp. 435–436]">[i]</abbr>:

- **Raft** lets a node become leader only if its log is at least as up to date as those of a majority of nodes.
- **Paxos** lets any node become leader but forces it to catch up first.

Both keep the golden rule: **a committed entry is never lost, and two nodes never both act as leader in a way that corrupts data.**

**How is this different from two-phase commit?** The two voting rounds look similar, but they differ in one crucial way <abbr title="[p. 435]">[i]</abbr>. In consensus, *any* node can start an election, and it needs only a **quorum** to respond. [2PC](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions) has a single coordinator that needs a *"yes"* from *every* participant. That's why 2PC can block when a node dies, and consensus doesn't.

### 🏢 Coordination services: consensus you rent

**You now understand consensus well enough to see why almost nobody implements it from scratch.**

Instead, they use a **coordination service**: ZooKeeper, etcd, or Consul, all modeled on Google's Chubby <abbr title="[pp. 437–438]">[i]</abbr>. These services hold a small amount of data in memory and replicate it durably across a fixed set of nodes with a proven algorithm. ZooKeeper uses Zab, and etcd uses Raft. They package the raw agreement into features you actually want <abbr title="[p. 438]">[i]</abbr>:

- **Locks and leases.** A fault-tolerant atomic CAS means only one client acquires a lock at a time <abbr title="[p. 438]">[i]</abbr>.
- **Fencing tokens.** Each lock comes with an ID that only ever increases (ZooKeeper's `zxid`, etcd's revision). Storage uses it to reject a stale write from a paused zombie <abbr title="[p. 438]">[i]</abbr>. It's the exact fix from the [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) lesson, now built in.
- **Failure detection.** Clients keep a session alive with heartbeats. If a client stops sending them for longer than the timeout, the service releases its lease automatically (ZooKeeper's **ephemeral nodes**) <abbr title="[p. 438]">[i]</abbr>.
- **Change notifications.** Clients subscribe to a key and hear when it changes, so they learn that a peer joined or died without polling.

A dedicated coordination service runs on a **fixed, small group of nodes, usually 3 or 5, regardless of how large the cluster it coordinates is** <abbr title="[pp. 439–440]">[i]</abbr>. It's built for small, slow-changing facts, like *"IP 10.1.1.23 is the leader for shard 7,"* which change over minutes or hours. It isn't built for high write volume.

This is the standard way to elect a leader for a [single-leader database](/synapse/system-design-from-first-principles/distributed-data/replication), assign shards to nodes, or pick a primary among workers. A [distributed job scheduler](/synapse/system-design-from-first-principles/case-studies/job-scheduler) uses the pattern to pick one active scheduler. [Uber](/synapse/system-design-from-first-principles/case-studies/uber) and [Google Docs](/synapse/system-design-from-first-principles/case-studies/google-docs) use it to coordinate stateful components.

**Not every *read* needs full consensus.** Service discovery (*"where is service X right now?"*) usually doesn't need linearizability. It's better served from a cache with a TTL, as DNS does, or from ZooKeeper **observers**. Observers receive the log and serve reads that may be stale but are highly available, without joining the vote <abbr title="[p. 440]">[i]</abbr>.

```d2
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

app1: "App node A\n(wants the shard-7 lease)" {class: svc}
app2: "App node B\n(standby)" {class: svc}
app3: "App node C\n(standby)" {class: svc}

ensemble: "Coordination ensemble (consensus over Raft/Zab)" {
  style: {fill: "#fff7ed"; stroke: "#ea580c"}
  z1: "Node 1 (leader)" {class: data}
  z2: "Node 2 (follower)" {class: data}
  z3: "Node 3 (follower)" {class: data}
  z1 <-> z2: "replicate\n+ quorum vote" {class: async}
  z1 <-> z3: "replicate\n+ quorum vote" {class: async}
}

app1 -> ensemble.z1: "acquire lease → token 34" {class: edge}
app2 -> ensemble.z1: "watch: notify me on change" {class: edge}
app3 -> ensemble.z1: "watch: notify me on change" {class: edge}

storage: "Shard 7 storage\n(rejects writes with token < highest seen)" {class: data}
app1 -> storage: "write with fencing token 34" {class: svc}
```

---

## ⚖️ Trade-offs

| Approach | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Single-leader, **manual** failover | Simplicity; no election machinery | Human-in-the-loop downtime; no termination guarantee; ad hoc split-brain risk | Small systems where minutes of downtime is acceptable |
| **Consensus** (Raft/Paxos), self-built | Automatic failover, no lost writes, no split brain | Extremely hard to get right; subtle safety bugs | Essentially never — the risk isn't worth it |
| **Coordination service** (ZooKeeper/etcd) | Proven consensus + locks, leases, fencing, failure detection, notifications | Extra system to operate; not for high write volume | You need fault-tolerant leader election, locks, or config — the default answer |
| **Leaderless / eventual** (no consensus) | High availability, low latency, scales with nodes | No linearizability; conflicts to resolve; no single agreed value | The problem tolerates staleness (discovery, caches, feeds) |

The deeper trade-off comes from [CAP & PACELC](/synapse/system-design-from-first-principles/distributed-data/cap-and-pacelc-honestly): consensus is a **CP** choice. During a network partition, only the majority side makes progress. The minority must stop rather than risk disagreement.

So you pay for correctness with availability during partitions. You also pay with latency all the time, because every decision needs a round trip to a quorum.

---

## 🔢 Numbers that matter

A few figures are worth committing to memory (see the [estimation lesson](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) for how to use back-of-envelope numbers in an interview):

- **Fault tolerance is `⌊(n−1)/2⌋`.** A cluster of *n* nodes tolerates a failing **minority**: 3 tolerate 1, 5 tolerate 2, 7 tolerate 3 <abbr title="[p. 437]">[i]</abbr>. You need a strict *majority* alive to make progress. That's why 5 tolerate **2, not 4**: with 4 down, the last node can't form a majority of 5.
- **Odd sizes are the sweet spot.** 5 and 6 nodes both tolerate exactly 2 failures, because a majority of 6 is 4. But 6 costs more and is slower, so these clusters are almost always **3, 5, or 7** nodes.
- **Adding nodes does *not* add throughput.** Every operation needs a quorum round trip, so more voters means *more* communication per decision. A consensus cluster gets slower, not faster, as it grows <abbr title="[p. 437]">[i]</abbr>. That's why a small fixed group coordinates a large cluster <abbr title="[pp. 439–440]">[i]</abbr>.
- **Byzantine tolerance is stricter.** Tolerating *lying* nodes needs more than two-thirds of them to be honest (4 to tolerate 1). That's far more expensive, and unnecessary inside a trusted datacenter <abbr title="[pp. 426, 379]">[i]</abbr>.

---

## 🏭 In production

**etcd runs Kubernetes.** A Kubernetes cluster stores its entire desired state (every pod, service, and secret) in etcd, which uses Raft to keep a 3- or 5-node group consistent <abbr title="[pp. 437–438]">[i]</abbr>. When you `kubectl apply`, you're writing to a Raft log. That's consensus as literal infrastructure.

**ZooKeeper coordinated Kafka for a decade.** It handled broker registration, topic metadata, partition-leader election, and consumer-group membership. Newer Kafka replaces it with KRaft, its own Raft implementation. That's a sign that even Kafka wanted consensus *built in*, not that building it is a casual job. Spark and Flink also elect their master through ZooKeeper in high-availability mode.

**The fencing token is the reason to prefer a coordination-service lock over a naive one.** Take a [distributed job scheduler](/synapse/system-design-from-first-principles/case-studies/job-scheduler) that elects one active scheduler through an ephemeral node. It gets automatic failover *and* an ever-increasing token. If a long GC pauses the scheduler and it wrongly thinks it's still active, storage rejects its late writes <abbr title="[pp. 375, 438]">[i]</abbr>. Without that token, the paused zombie from the [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) lesson corrupts data.

**You don't always need to pay the full cost.** This book's Ticketmaster and Uber designs use **Redis** locks rather than ZooKeeper on hot paths. They trade strict correctness for speed where granting a lock twice, on rare occasions, is tolerable. Interviewers probe for exactly this judgment: knowing *when* strict consensus is worth its latency, and when a cheaper, weaker lock is fine.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Never hand-roll consensus, and never build automatic failover on a naive lock.** DDIA is blunt: any automatic-failover system *not* using a proven consensus algorithm is likely unsafe <abbr title="[pp. 436–437]">[i]</abbr>. These failures corrupt data silently:

- a stale leader that never learned it was replaced;
- an even-sized cluster split into two halves, with no majority on either side;
- a "lock" with no fencing token, which a paused zombie violates.

If you say "I'll elect a leader by grabbing a database row-lock," a senior interviewer expects you to correct yourself: use ZooKeeper/etcd, and make the lock hand out a fencing token.

</div>

Here are the common traps, and the follow-ups to expect:

- **"5 nodes tolerate 4 failures, right?"** No. A majority (3) must survive, so 5 tolerate **2**. Confusing *"how many nodes"* with *"how many failures"* is the classic slip.
- **Even-sized clusters.** A 4-node cluster tolerates only 1 failure, the same as *3* nodes but slower. A 2-2 partition leaves *neither* side with a majority. Always pick odd (3, 5, 7).
- **"Just add nodes to make it faster."** That's backwards. More voters means more messages per decision, so consensus throughput *drops* as the group grows <abbr title="[p. 437]">[i]</abbr>. Scale by sharding into independent consensus groups.
- **Reads look free but aren't.** A linearizable read must *also* confirm through a quorum that the leader is still current. Otherwise it may return stale data from a leader that has been replaced <abbr title="[p. 436]">[i]</abbr>. For cheap reads, explicitly opt into staleness (observers, caches).
- **Treating FLP as "consensus is impossible."** It only says you can't *guarantee* termination in a fully asynchronous model. Real systems get around it with timeouts.

---

## ✅ Check yourself

```quiz
{"prompt": "A consensus cluster has 5 nodes. What is the maximum number of node failures it can tolerate while still making progress?", "options": ["1", "2", "4", "5"], "answer": "2"}
```

```quiz
{"prompt": "Why can a majority-based consensus system never make two conflicting decisions at once?", "options": ["Because the leader serializes all writes by itself", "Because any two majorities of the same node set must share at least one node, and that node won't approve both", "Because network partitions are impossible in practice", "Because each node has a synchronized clock that breaks ties"], "answer": "Because any two majorities of the same node set must share at least one node, and that node won't approve both"}
```

```quiz
{"prompt": "The FLP result proves which of the following?", "options": ["Consensus is impossible in any real distributed system", "No deterministic algorithm can guarantee consensus terminates in a fully asynchronous model if a node may crash — but timeouts/randomization sidestep it", "Consensus can violate safety if the network is slow enough", "You need synchronized clocks to reach consensus"], "answer": "No deterministic algorithm can guarantee consensus terminates in a fully asynchronous model if a node may crash — but timeouts/randomization sidestep it"}
```

```quiz
{"prompt": "You need one-and-only-one active leader for a job scheduler, with automatic failover. What's the recommended production approach?", "options": ["Hand-roll a Raft implementation in the scheduler", "Use a coordination service (ZooKeeper/etcd) for leader election, and use its fencing token on downstream writes", "Have each node grab a row-lock in the primary database, no token needed", "Rely on each node's wall-clock to decide who is oldest and therefore leader"], "answer": "Use a coordination service (ZooKeeper/etcd) for leader election, and use its fencing token on downstream writes"}
```

<details>
<summary>Total-order broadcast, a linearizable compare-and-set, a distributed lock, and atomic commit are described as "the same problem." In what precise sense?</summary>

They are **equivalent** to consensus: you can mechanically transform a solution to any one of them into a solution for any of the others <abbr title="[pp. 426–427]">[i]</abbr>. Two examples show both directions <abbr title="[pp. 429–431]">[i]</abbr>:

- **From CAS to consensus.** Each proposer does `CAS(null → its value)`. The decided value is whatever the register ends up holding.
- **From consensus to a shared log.** Run one consensus instance per log slot, and you have total order broadcast.

So if you can build one of them fault-tolerantly, you can build them all. And if you can't build one without a proven consensus algorithm, you can't build any of them safely.

</details>

<details>
<summary>Why do coordination services run on a small fixed ensemble (3 or 5) rather than one node per member of the cluster they coordinate?</summary>

Because every consensus decision requires a quorum round trip, adding voting members makes the algorithm *slower*, not faster. Throughput does not scale by adding nodes <abbr title="[p. 437]">[i]</abbr>.

A coordination service only needs enough nodes for the fault tolerance you want: 3 tolerates 1 failure, and 5 tolerates 2. From that fixed base, it can coordinate an arbitrarily large cluster <abbr title="[pp. 439–440]">[i]</abbr>. Its data is small and changes slowly ("who is leader for shard 7"), so a tiny group is plenty. Running consensus across thousands of nodes would be far slower for no benefit.

</details>

<details>
<summary>A node was the leader in epoch 7, got paused for 20 seconds by a GC, and wakes up still believing it's the leader. Why can't it corrupt the system?</summary>

**The other nodes have moved on.** While it was paused, they timed out, started an election with a *higher* epoch number (say 8), and elected a new leader by majority <abbr title="[pp. 434–435]">[i]</abbr>. When the old leader tries to replicate an entry tagged epoch 7, a majority of nodes have already seen epoch 8 and reject the request. The old leader can't commit anything, and it steps down.

**Storage protects itself too.** If the paused node writes to shared storage directly, the fencing token does the work. The token increased when the new leader was elected, so storage rejects the old leader's lower-numbered write <abbr title="[pp. 375, 438]">[i]</abbr>.

The epoch number and the fencing token are the same idea: a counter that only goes up, which makes zombies harmless.

</details>

---

## 🔬 PoC — Proof of concepts

Consensus is the one algorithm you should watch run before you trust it:

- [The Raft site](https://raft.github.io/) — the paper ("In Search of an Understandable Consensus
  Algorithm"), the TLA+ spec, and a table of implementations in every language.
- [Raft, visualized](https://thesecretlivesofdata.com/raft/) — an animation of leader election and log
  replication; the fastest way to build the right mental model before reading code.
- [etcd](https://github.com/etcd-io/etcd) — a production Raft key-value store (it backs Kubernetes);
  the reference for how leader election and a replicated log are used in practice.
- [Apache ZooKeeper](https://github.com/apache/zookeeper) — the older coordination service (ZAB, not
  Raft) still under countless systems; useful for seeing how coordination primitives are exposed.

---

## 📚 Sources

- DDIA2 ch. 10 pp. 425–429 (consensus intro; FLP; non-Byzantine assumption; the four properties; majority quorums)
- DDIA2 ch. 10 pp. 426–433 (the many faces of consensus; CAS/uniqueness/shared log/atomic commit equivalence; consensus numbers; total order broadcast; state machine replication)
- DDIA2 ch. 10 pp. 434–437 (from single-leader to consensus; epochs/terms; two-round voting; consensus vs 2PC; Raft vs Paxos recovery; pros and cons; fault tolerance of a strict majority)
- DDIA2 ch. 10 pp. 437–440 (coordination services; ZooKeeper/etcd/Consul; locks, leases, fencing, failure detection, notifications; fixed 3/5-node ensemble; observers; service discovery)
- DDIA2 ch. 9 pp. 372–377 (majority quorum safety; leases; zombies; fencing tokens; epoch/ballot/term as fencing)
