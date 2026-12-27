---
title: "Replication"
summary: "Keeping copies of data on many machines — single-leader, multi-leader, and leaderless — and why asynchronous replication is the honest default, along with everything it quietly forfeits."
essential: true
---

# 🔁 Replication

> **Prerequisites:** [Data Models](/synapse/system-design-from-first-principles/data-foundations/data-models), [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) | **You'll be able to:** reason from first principles about the three replication families (single-leader, multi-leader, leaderless) and the sync-vs-async trade-off at their core; name the anomalies that replication lag introduces and the read guarantees that patch each one; and design conflict handling for concurrent writes using LWW, CRDTs, and version vectors well enough to defend the choice in an interview.

---

## 🤷 Why Bother?

You have one database on one machine, and it works fine until the machine isn't there. A disk dies, a datacenter loses power, or a kernel patch reboots the box. Suddenly your entire service is down, because the only copy of the data was on the thing that just failed.

So you keep a second copy on another machine. That one step buys you three things <abbr title="(p. 197)">[i]</abbr>:

- **Availability:** your data survives a single failure, and the service keeps running.
- **Read scaling:** either copy can serve reads, which doubles your read throughput.
- **Low latency:** push copies out to other continents, and users everywhere read from nearby.

**Here is the catch, and it is the whole subject.**

Copying data that never changes is trivial: you copy it once and you're done. **All the difficulty in replication lies in handling changes** <abbr title="(p. 197)">[i]</abbr>. The moment a write lands on one copy, every other copy is briefly wrong. You have to choose:

- **Make the writer *wait*** until every copy agrees. This is safe but slow, and a single slow copy stalls everyone.
- **Let the write return immediately** and spread the change in the background. This is fast and always available. But different copies briefly disagree, and a reader can see stale data.

**That single choice, wait or don't wait, leads to every hard question in distributed data.**

It is why a user can post a comment, refresh, and watch it vanish. It is why two people editing the same wiki page can each *"win."* It is why a database that accepts writes independently in several regions cannot promise you unique usernames.

The principles have barely changed since the 1970s, because the underlying limits haven't changed either. Networks are slow and unreliable, and machines fail independently <abbr title="(p. 197)">[i]</abbr>. This lesson builds the three standard answers to *"where do writes go,"* from the simplest to the most permissive, and names every simplification along the way.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**Replication is not backup.** Replicas copy every write to every machine within seconds, including the accidental `DELETE FROM users`. A backup is a *frozen snapshot* of an earlier state that you can restore from. You need both: replication for availability, and backups for "undo" <abbr title="(p. 197)">[i]</abbr>.

</div>

---

## 💡 Intuition first

Forget databases for a moment. Imagine three roommates who each keep a copy of a shared shopping list on their phones.

**The single-leader way.** One person, say the roommate who does the shopping, owns the master list. Anyone who wants to add *"milk"* texts *them*, and only they write it down. Then they send the updated list to the others. There is never any confusion about what the list says, because exactly one pen touches the paper. The cost: if that person is asleep or unreachable, nobody can add anything.

**The multi-leader way.** Each roommate keeps their own writable copy and syncs with the others when convenient. Everyone can add items anytime, even offline on the bus. The cost: one of them crosses off *"buy soap"* while another changes it to *"buy two."* Now the copies disagree about soap, and some person or some rule has to settle it.

**The leaderless way.** There is no owner at all. To add an item, you text it to *most* of the group (say two of three) and consider it done. To read the list, you ask *most* of the group and trust the newest-looking answer. As long as the people you told and the people you ask overlap by at least one, someone you ask will have heard the latest. No single copy is authoritative.

Every real replication system is one of these three. The difference is how much *consistency* (everyone agrees right now) you're willing to trade for *availability* (you can always write, even when some copies are unreachable):

- **Single-leader** keeps agreement easy by sending every write through one point.
- **Leaderless** keeps writes always available by never depending on any one point.
- **Multi-leader** sits in between and pays for it in conflicts.

Hold those three pictures; the rest is mechanism. Here are the three families side by side. Notice where each one allows writes to land:

```d2
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

single: "Single-leader" {
  L: "Leader\n(all writes)" {class: svc}
  F1: "Follower" {class: data}
  F2: "Follower" {class: data}
  L -> F1: "replication log"
  L -> F2: "replication log"
}

multi: "Multi-leader" {
  A: "Leader\nregion A" {class: svc}
  B: "Leader\nregion B" {class: svc}
  C: "Leader\nregion C" {class: svc}
  A <-> B: "async"
  B <-> C: "async"
  A <-> C: "async"
}

leaderless: "Leaderless" {
  cl: "Client" {class: client}
  R1: "Replica" {class: data}
  R2: "Replica" {class: data}
  R3: "Replica" {class: data}
  cl -> R1: "w=2"
  cl -> R2: "w=2"
  cl -> R3: "(missed)" {style.stroke-dash: 4}
}
```

---

## ⚙️ How it works

### 👑 Single-leader replication

Pick one replica as the **leader** (also called primary or active). Every write goes to the leader, which applies it locally. The leader then ships the change to every **follower** (read replica, secondary, hot standby) as an ordered stream called the **replication log**. Followers apply the log in the same order the leader did.

Clients may read from the leader or any follower, but writes go *only* to the leader <abbr title="(pp. 198–199)">[i]</abbr>.

This model is built into PostgreSQL, MySQL, Oracle Data Guard, and SQL Server. MongoDB uses it too. So does the modern DynamoDB, even though its name comes from the leaderless Dynamo <abbr title="(pp. 199, 229)">[i]</abbr>. [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) covers how a single node produces the log that feeds all this.

**Synchronous vs asynchronous: the decision that defines everything.**

When the leader gets a write, does it wait for followers before telling the client *"done"*?

- **Synchronous:** the leader waits for the follower's acknowledgment. The follower is then guaranteed to be current, so the write survives even if the leader dies the next instant. But if that follower hangs (a garbage-collection pause, a network blip, overload), it blocks *all* writes until it recovers <abbr title="(pp. 200–201)">[i]</abbr>.
- **Asynchronous:** the leader sends the change and returns immediately, without waiting. It keeps accepting writes even when every follower lags. But if the leader dies and can't be recovered, its unreplicated writes die with it, and the client was already told they succeeded <abbr title="(p. 201)">[i]</abbr>.

It's the difference between a phone call and a letter. On a call, you wait until the other person says *"got it."* With a letter, you drop it in the box and get on with your day, trusting that it will arrive.

Making *all* followers synchronous is impractical, because any one outage halts the whole system. The usual compromise is **semisynchronous**: exactly one follower is synchronous and the rest are asynchronous. If the synchronous one stalls, an asynchronous one takes its place <abbr title="(p. 201)">[i]</abbr>.

Most real deployments run fully async and accept the durability risk, especially with many followers or distant ones. The alternative, where writes block on the slowest replica on another continent, is worse <abbr title="(p. 201)">[i]</abbr>. This is why **asynchronous is the honest default**. It is what you actually get in production, and pretending otherwise is how teams get surprised.

**Setting up a new follower**

You can't just copy the files, because the data is changing underneath you. Locking the database to freeze it would destroy availability <abbr title="(pp. 201–202)">[i]</abbr>. The standard way avoids downtime <abbr title="(p. 202)">[i]</abbr>:

1. Take a consistent snapshot at a known position in the replication log.
2. Copy it to the new follower.
3. Have the follower request all changes *since* that position.
4. Let it catch up until it's streaming live.

Each database has its own name for that log position. PostgreSQL calls it the log sequence number; MySQL uses binlog coordinates or GTIDs <abbr title="(p. 202)">[i]</abbr>.

**Handling outages**

A failed *follower* is easy. On restart, it reads its local log to find the last transaction it processed, asks the leader for everything since, and resumes. This is **catch-up recovery** <abbr title="(p. 204)">[i]</abbr>.

A failed *leader* is where it gets dangerous. **Failover** means promoting a follower to leader, redirecting writes to it, and pointing the other followers at it <abbr title="(p. 204)">[i]</abbr>. Automatic failover has three steps <abbr title="(pp. 204–205)">[i]</abbr>:

1. Detect the death, usually with a timeout, such as 30 seconds of silence.
2. Elect the most up-to-date follower as the new leader. Getting nodes to agree on this is itself a consensus problem (see [Consensus and Coordination](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination)).
3. Reconfigure the system, so that the old leader steps down if it returns.

**Failover is a minefield.**

- **Lost writes.** With async replication, the promoted follower may be missing the old leader's last writes. The common *"fix"* is to *discard* them, which means committed writes weren't durable after all <abbr title="(p. 205)">[i]</abbr>.
- **Damage to other systems.** In a real GitHub incident, a stale MySQL follower was promoted. Its autoincrement counter had fallen behind, so it reused primary keys that a Redis cache still mapped to *other* users. Private data leaked to the wrong accounts <abbr title="(p. 205)">[i]</abbr>.
- **Split brain.** This is the worst one. Two nodes both believe they're the leader, both accept writes, and they silently diverge <abbr title="(pp. 205–206)">[i]</abbr>. The guard against it is to forcibly shut down the old leader, which is called **fencing** <abbr title="(p. 206)">[i]</abbr>.
- **The timeout dilemma.** Too long means slow recovery. Too short means a load spike can trigger a needless failover, which piles more load on a system that is already struggling <abbr title="(p. 206)">[i]</abbr>.

**What the replication log actually contains** decides how tightly your leader and followers depend on each other:

| Method | Coupling to storage engine | Cross-version leader/follower? | Breaks on |
| --- | --- | --- | --- |
| Statement-based | low | possible | nondeterminism (`NOW()`, `RAND()`), autoincrement order, triggers/UDFs <abbr title="(pp. 206–207)">[i]</abbr> |
| WAL shipping | very tight (byte/block-level) | usually no — blocks zero-downtime upgrades | storage-format version mismatch <abbr title="(pp. 207–208)">[i]</abbr> |
| Logical (row-based) | decoupled | yes — enables CDC + rolling upgrades | little; the modern default <abbr title="(p. 208)">[i]</abbr> |

**Statement-based replication** ships each SQL statement so followers can run it again. It's compact, but it breaks on anything nondeterministic, meaning anything that can give a different result each time <abbr title="(p. 206)">[i]</abbr>. If the statement says *"use the current time,"* each follower writes a different time.

**WAL shipping** sends the storage engine's byte-level write-ahead log, so followers rebuild identical files. It's simple. But it ties the two sides together so tightly that the leader and follower usually can't even run different database versions, which blocks rolling upgrades <abbr title="(pp. 207–208)">[i]</abbr>.

**Logical (row-based) log** replication describes changes at the row level: full new values for inserts, and the primary key plus changed columns for updates. The log no longer depends on the storage format, so it survives version differences. External systems can parse it easily too. That is exactly why it's the foundation of **change data capture**, which feeds search indexes and warehouses <abbr title="(p. 208)">[i]</abbr>.

### 👥 Multi-leader replication

**Single-leader has one serious limitation.** Every write goes through one node, so if you lose the connection to the leader, you lose the ability to write <abbr title="(p. 215)">[i]</abbr>.

**Multi-leader** (active/active) lets more than one node accept writes, and each one also acts as a follower to the others. If you made it synchronous, a network break would block writes, and you'd be back to single-leader. So multi-leader is *always asynchronous*: any leader keeps accepting writes even when it's cut off from the rest <abbr title="(pp. 215–216)">[i]</abbr>.

**Inside a single datacenter, multi-leader's complexity rarely pays off.** It shines with **geo-distribution**, where each region has its own leader <abbr title="(p. 216)">[i]</abbr>. Compared with a single leader in one region, you gain three things <abbr title="(pp. 216–217)">[i]</abbr>:

- Each region processes its own writes locally, with no trip across the ocean.
- Every region keeps running on its own during another region's outage.
- A flaky link between regions is tolerable, because each region just catches up when the connection returns.

This is the model behind global write-heavy systems. It's also behind collaborative apps like [Google Docs](/synapse/system-design-from-first-principles/case-studies/google-docs), where each open browser tab is effectively a leader editing a local replica <abbr title="(pp. 220–221)">[i]</abbr>.

**The bill for all this arrives as write conflicts.**

Suppose two leaders update the same record concurrently. User A renames a wiki page to "B" in region 1, while user B renames it to "C" in region 2. The async streams cross, and now the two regions disagree.

*"Concurrent"* here does *not* mean literally simultaneous. Two writes are concurrent if **neither was aware of the other** when it was made <abbr title="(p. 222)">[i]</abbr>. Two people can reply to the same email hours apart, and the replies are still concurrent if neither had seen the other's. Single-leader never has this problem, because the leader puts every write in one order.

**Multi-leader topologies**

A topology is the path writes follow between leaders, and it affects both fault tolerance and correctness <abbr title="(pp. 218–219)">[i]</abbr>:

- **All-to-all** sends from every leader to every other. It's the most robust, but messages can overtake each other. An update can arrive before the insert it depends on, which violates causality (effects should come after causes).
- **Circular** and **star** topologies forward writes from node to node. Each write is tagged with the IDs of the nodes it has passed, so it isn't replayed forever. But a single failed node breaks the chain until someone reconfigures it.

**The deepest limitation is about consistency: multi-leader cannot enforce global constraints.** You cannot guarantee a unique username or a bank balance that never goes negative. Two leaders may each accept a write that is fine locally but illegal when combined <abbr title="(p. 217)">[i]</abbr>. You can't fix that like a bug. It's a fundamental property of allowing independent writers.

### 🕸️ Leaderless replication

**The third family abandons the leader entirely.** Any replica accepts writes directly from clients, and no node enforces an order <abbr title="(p. 229)">[i]</abbr>. Amazon's in-house **Dynamo** (2007) revived the idea and inspired the *"Dynamo-style"* datastores **Cassandra**, **Riak**, and **ScyllaDB** <abbr title="(p. 229)">[i]</abbr>. (Confusingly, AWS's *DynamoDB* product is single-leader. The two share only the name.)

Suppose you have three replicas and one is down. There is no failover, because all replicas are equal. The client writes to all three in parallel. If two acknowledge, it calls the write a success and ignores the one that missed it <abbr title="(pp. 229–230)">[i]</abbr>.

When that node returns, it holds stale data. So the client also *reads* from several nodes in parallel. It takes the value with the newest version number, even if only one replica returned it <abbr title="(p. 230)">[i]</abbr>.

Three mechanisms then repair the stale copies <abbr title="(p. 230)">[i]</abbr>:

- **Read repair:** when a client notices a stale replica during a read, it writes the fresh value back. This works well for keys that are read often.
- **Anti-entropy:** a background process continuously copies differences between replicas. It reaches even keys that nobody reads.
- **Hinted handoff:** a reachable node temporarily stores writes for an unavailable one and forwards them when it recovers, like a neighbor who takes in your packages while you're away <abbr title="(p. 230)">[i]</abbr>.

**The math that makes this work is the quorum.** You have `n` replicas. Every write must be acknowledged by `w` nodes, and every read must query `r` nodes. If **`w + r > n`**, the nodes you wrote to and the nodes you read from must overlap by at least one. So at least one replica the reader contacts has the latest write <abbr title="(pp. 231–232)">[i]</abbr>.

A common choice is an odd `n` (3 or 5) with `w = r = (n+1)/2` rounded up <abbr title="(p. 232)">[i]</abbr>:

- `n=3, w=2, r=2` tolerates one node down.
- `n=5, w=3, r=3` tolerates two.

```d2
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

title: |md
  # n = 5, w = 3, r = 3  →  w + r > n  →  read set must overlap write set
| {near: top-center}

writer: "Writer" {class: client}
reader: "Reader" {class: client}

n1: "Replica 1\nv7 (new)" {class: svc}
n2: "Replica 2\nv7 (new)" {class: svc}
n3: "Replica 3\nv7 (new)" {class: svc}
n4: "Replica 4\nv6 (stale)" {class: data}
n5: "Replica 5\nv6 (stale)" {class: data}

writer -> n1: "write"
writer -> n2: "write"
writer -> n3: "write"

reader -> n3: "read" {style.stroke: "#9333ea"}
reader -> n4: "read" {style.stroke: "#9333ea"}
reader -> n5: "read" {style.stroke: "#9333ea"}

note: "Overlap = Replica 3.\nReader sees v7 (max version wins)." {class: async}
```

**The catch is a favorite interview trap: quorums tune the *probability* of a fresh read. They are not an absolute guarantee** <abbr title="(p. 234)">[i]</abbr>. Even with `w + r > n`, several edge cases get in the way <abbr title="(pp. 233–234)">[i]</abbr>:

- **Sloppy quorums** accept writes on any reachable node, not just the value's designated `n`. That breaks the overlap.
- **Concurrent rebalancing** can leave the read and write sets without a common node.
- **A read racing a write** may or may not see the new value, and a later read can even go back to the old one.
- **Real-time-clock timestamps** (used by Cassandra) can silently drop a write, if a node with a faster clock wrote the same key.

Dynamo-style stores are built for workloads that *tolerate* eventual consistency. Changing `w` and `r` shifts the odds, but it doesn't buy linearizability, which is the guarantee that the system behaves as if there were one copy (see [Linearizability and Ordering](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering)).

---

## ⚖️ Trade-offs

| Dimension | Single-leader | Multi-leader (async) | Leaderless |
| --- | --- | --- | --- |
| Where writes go | one leader | any of several leaders | several replicas in parallel |
| Consistency achievable | strong (linearizable/serializable) possible | much weaker; conflicts inherent | tunable via quorum; eventual |
| Enforce uniqueness / balances | yes | **no** (fundamental limit) | no |
| Write availability under partition | poor (leader unreachable → no writes) | good (each leader independent) | good (quorum of reachable nodes) |
| Failover | required, disruptive | none (regions independent) | none (all replicas equal) |
| Multi-region fit | leader region is a bottleneck | strong (leader per region) | strong (coordinator + per-region quorum) |
| Conflict resolution | not needed | LWW / manual / CRDT / OT | LWW / manual / CRDT + version vectors |

Sources: synthesized from pp. 216–217, 235–236, 243.

One idea runs through the whole table. As you move left to right, you give up the ability to enforce rules and reason simply, and you gain the ability to keep writing when the network misbehaves.

- **Single-leader** gives you a database you can mostly treat like one node, until the leader dies.
- **Leaderless** never stops taking writes, but it hands you the job of reconciling them.

There is no free lunch. Pick the corner of the [trade-off space](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs) your workload actually needs.

---

## 🔢 Numbers that matter

Carry these figures into a design discussion. All are rules of thumb from DDIA, not hard guarantees, and replication lag has *no* upper bound.

| Figure | Value | Context |
| --- | --- | --- |
| Follower apply latency | usually < 1 second | typical, but can stretch to minutes under load or recovery <abbr title="(p. 200)">[i]</abbr> |
| Failover detection timeout | ~30 seconds of silence | common leader-death threshold; tuning it is a genuine dilemma <abbr title="(p. 204)">[i]</abbr> |
| Read-your-writes window | ~1 minute after last update | read from leader for this long after a user's write <abbr title="(p. 211)">[i]</abbr> |
| Stale-follower cutoff | > 1 minute behind | bar queries against followers lagging more than this <abbr title="(p. 211)">[i]</abbr> |
| Sync-engine frame budget | 16 ms | one frame at 60 Hz — why local-first apps read/write locally, not over RPC <abbr title="(p. 221)">[i]</abbr> |
| Typical quorum | `n`=3 or 5, `w`=`r`=(n+1)/2 | Dynamo-style default <abbr title="(p. 232)">[i]</abbr> |
| Practical quorum ceiling | rarely above 4-of-7 or 5-of-9 | larger quorums wait on more (likely-slow) responses <abbr title="(p. 236)">[i]</abbr> |

To work out how many read replicas a read-heavy service needs, see [Estimation and Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) and [Latency, Throughput, Percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles).

---

## 🏭 In production

**Read-scaling with single-leader async followers** is the workhorse pattern behind almost every read-heavy service: a [news feed](/synapse/system-design-from-first-principles/case-studies/news-feed), a timeline, a product page. You add followers and spread reads across them, which takes load off the leader <abbr title="(p. 209)">[i]</abbr>.

This realistically *requires* async replication. With synchronous replication to every follower, one node's failure would halt all writes <abbr title="(p. 209)">[i]</abbr>. PostgreSQL and MySQL deployments do exactly this. They run one primary and a fleet of read replicas, and application code routes reads to the replicas and writes to the primary.

**Cassandra and ScyllaDB** run the leaderless quorum model in the wild <abbr title="(pp. 236–237)">[i]</abbr>:

- Each write carries a timestamp per column, and conflicts resolve last-write-wins.
- You tune consistency per query, from `ONE` to `QUORUM` to `ALL`.
- Multi-region writes go to a local coordinator, which forwards one copy to each remote region.

Reach for this design when write throughput and always-on availability matter more than strict consistency.

**DynamoDB** inherited the Dynamo name and paper but actually uses single-leader replication over Multi-Paxos internally. You choose per request between eventually consistent reads (any replica) and strongly consistent reads (routed to the leader) <abbr title="(p. 229)">[i]</abbr>. It's a clear illustration that a database's *marketing lineage* tells you little about how it actually replicates. Always check the mechanism.

**Collaborative and offline-first apps** take multi-leader to the extreme. Think of Google Docs, Figma, Linear, or a calendar that syncs across your phone and laptop. Each device or browser tab is a leader with an extremely unreliable link <abbr title="(pp. 220–222)">[i]</abbr>.

These apps lean on a **sync engine** that captures local edits, queues them, and merges incoming ones. They respond within the 16 ms frame budget because reads and writes hit the *local* replica and never wait for a server <abbr title="(pp. 221–222)">[i]</abbr>. This is where CRDTs and operational transformation (both explained below) earn their keep.

---

## 🪤 Pitfalls & interview traps

Replication lag isn't just a nuisance. It produces three specific anomalies, each with a name and a fix. Interviewers probe this more reliably than anything else in the topic.

**Reading your own writes.** You post a comment, and the write commits on the leader. But your immediate re-read hits a follower that hasn't caught up, and your comment is gone. That's terrifying for a user.

The fix is **read-your-writes (read-after-write) consistency**: guarantee that users always see their *own* updates. (It says nothing about other people's.) You have three ways to do it <abbr title="(pp. 210–211)">[i]</abbr>:

- Read a user's own editable data from the leader.
- Read from the leader for ~1 minute after the user's last write.
- Have the client remember the timestamp of its last write, and only accept a replica that has caught up to it.

```mermaid
sequenceDiagram
    actor U as User
    participant L as Leader
    participant F1 as Follower (fresh)
    participant F2 as Follower (lagging)

    Note over U,F2: Anomaly — the write seems to vanish
    U->>L: POST comment "Hi!"
    L-->>U: 200 OK (write committed)
    L->>F1: replicate (fast)
    L-->>F2: replicate (lagging, not yet applied)
    U->>F2: GET my comments
    F2-->>U: (empty) — comment missing!

    Note over U,F2: Fix — read-your-writes routing
    U->>L: POST comment "Hi!"
    L-->>U: 200 OK + write timestamp t
    U->>L: GET my comments (within window / t not yet on follower)
    L-->>U: shows "Hi!" — user sees own write
```

**Time moving backward.** Your first read hits a fresh follower and shows a comment. Your next read hits a laggier follower, and the comment is gone again, as if time had reversed. The fix is **monotonic reads**: route each user's reads to the *same* replica, chosen by a hash of the user ID rather than at random. Then their view never rewinds <abbr title="(pp. 212–213)">[i]</abbr>.

**Causality violation.** On a sharded database with no global ordering, an observer can see an *answer* before the *question* it responds to. The two live on different shards that replicate at different speeds.

The fix is **consistent prefix reads**: guarantee that readers see writes in the order they happened. You do that by keeping causally related writes on one shard, or by tracking dependencies explicitly <abbr title="(pp. 213–214)">[i]</abbr>. This connects directly to [Sharding and Consistent Hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing).

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The LWW trap.** "We'll just resolve conflicts last-write-wins" sounds safe, and it is the default in Cassandra. But here is what last-write-wins (LWW) really means: *when two writes are concurrent, one is randomly chosen as the winner and the other is silently discarded* <abbr title="(p. 224)">[i]</abbr>.

With real-time-clock timestamps, it's worse. A node with a fast clock can make a genuinely later write lose to an earlier one <abbr title="(pp. 224–225)">[i]</abbr>. LWW is safe only when keys are written once and never updated. If an interviewer proposes LWW for anything mutable, name the silent data loss.

</div>

**Resolving concurrent writes properly.** When you can't avoid conflicts (multi-leader, leaderless), you have two honest options:

- **Keep all conflicting values as siblings** and let the app merge them, as CouchDB does. The merge needs care. Amazon's shopping cart famously merged by taking the union of the items, which brought deleted items back <abbr title="(p. 225)">[i]</abbr>.
- **Merge automatically** with a **CRDT** (conflict-free replicated datatype) or **operational transformation (OT)**. Every replica converges to the same state, regardless of the order in which edits arrive. This property is called *strong eventual consistency* <abbr title="(pp. 226–228)">[i]</abbr>.

A simple CRDT shows the idea. To count votes, each replica keeps its own tally, and the total is the sum of the tallies. The order in which tallies arrive doesn't matter, because the sum comes out the same.

**Detecting concurrency correctly.** To resolve a conflict, you first have to notice it. You need the **happens-before** relation: A happens before B if B builds on A. If neither knows of the other, they're concurrent <abbr title="(p. 238)">[i]</abbr>.

On one replica, a single version number captures this. With multiple writable replicas, you need a **version vector**: one version number per replica, per key. It lets the database tell a genuine overwrite from a concurrent conflict. It also makes it safe to read from one replica and write back to another <abbr title="(pp. 242)">[i]</abbr>.

Reaching for version vectors in a leaderless-store design signals real depth.

---

## ✅ Check yourself

```quiz
{"prompt": "A team runs single-leader PostgreSQL with async read replicas. Users complain that right after posting a comment, refreshing sometimes shows the comment missing. Which guarantee fixes THIS specific complaint?", "options": ["Monotonic reads", "Read-your-writes consistency", "Consistent prefix reads", "Synchronous replication to all followers"], "answer": "Read-your-writes consistency"}
```

```quiz
{"prompt": "A leaderless store has n = 5 replicas. The team wants reads to stay available even when 2 nodes are down, while still guaranteeing a read overlaps the latest write. Which (w, r) works?", "options": ["w = 2, r = 2", "w = 3, r = 3", "w = 5, r = 1", "w = 1, r = 1"], "answer": "w = 3, r = 3"}
```

```quiz
{"prompt": "Why is multi-leader replication treated as always asynchronous in practice?", "options": ["Synchronous multi-leader is impossible to implement", "Synchronous multi-leader degenerates to single-leader — a network break between leaders would block writes, defeating the point", "Asynchronous replication guarantees stronger consistency", "Followers cannot apply logs synchronously"], "answer": "Synchronous multi-leader degenerates to single-leader — a network break between leaders would block writes, defeating the point"}
```

```quiz
{"prompt": "An interviewer proposes last-write-wins to resolve concurrent writes on a mutable counter in a multi-leader system. What is the strongest objection?", "options": ["LWW is slower than CRDTs", "LWW silently discards all but one concurrent write, losing increments; clock skew can even pick the earlier write as winner", "LWW requires a leader, which multi-leader lacks", "LWW cannot store timestamps"], "answer": "LWW silently discards all but one concurrent write, losing increments; clock skew can even pick the earlier write as winner"}
```

<details>
<summary>Why is asynchronous replication called "the honest default," and what exactly does it forfeit?</summary>

**Why it's the default:** it is what production systems overwhelmingly use. Synchronous replication to all followers is impractical, because one slow follower halts every write. Even semisynchronous keeps only one follower current. Async lets the leader keep accepting writes no matter how far followers lag, which is what you need at scale and across regions.

**What it forfeits** <abbr title="(pp. 201, 205, 209–214)">[i]</abbr>:

- **Durability of the most recent writes when the leader fails.** Unreplicated writes are lost, and failover often *discards* them, so a "committed" write wasn't durable.
- **Freshness of follower reads.** They can be arbitrarily stale, which produces the read-your-writes, monotonic-read, and consistent-prefix anomalies.

The dishonest move is to run async but reason as though it were synchronous. The honest move is to name the lag and design guarantees around it.

</details>

<details>
<summary>You need globally-unique usernames. Can a multi-leader geo-distributed database enforce that constraint? Why or why not?</summary>

No. Uniqueness is a global rule, and multi-leader lets two regions independently accept writes that are each valid locally but illegal together. Both regions register "alice" at the same time, neither aware of the other, and the async streams collide later. You can't tune this away. It's a fundamental limitation of allowing independent writers <abbr title="(p. 217)">[i]</abbr>.

You have two ways forward:

- **Serialize the check through a single point.** Use single-leader for that data, or route all username registrations to one designated leader.
- **Detect and repair later.** Flag the collision after the fact and force one user to rename.

The interview-grade answer names the fundamental limit rather than waving at a merge.

</details>

---

## 🔬 PoC — Proof of concepts

Replication is one of the most-tested areas in distributed systems. Read what people found:

- [PostgreSQL — High Availability & Replication](https://www.postgresql.org/docs/current/high-availability.html)
  — streaming vs logical replication, synchronous vs asynchronous, replication slots and failover, in
  primary-source detail rather than diagram form.
- [Jepsen analyses](https://jepsen.io/analyses) — real replica-divergence, lost-update and stale-read
  bugs found in shipping databases; the empirical counterweight to *"replication just works"*.
- [System Design Primer — replication](https://github.com/donnemartin/system-design-primer) — the
  master-slave vs master-master trade-offs summarized with their failure modes.

---

## 📚 Sources

- DDIA2 ch. 6 pp. 197–199 (motivations for replication; single-leader model; backup vs replication)
- DDIA2 ch. 6 pp. 200–202 (synchronous vs asynchronous; semisynchronous; setting up new followers)
- DDIA2 ch. 6 pp. 203–206 (handling node outages; catch-up recovery; failover hazards — lost writes, GitHub incident, split brain, fencing, timeout tuning)
- DDIA2 ch. 6 pp. 206–208 (replication-log implementations — statement-based, WAL shipping, logical/row-based, CDC)
- DDIA2 ch. 6 pp. 209–214 (replication lag; eventual consistency; read-your-writes, monotonic reads, consistent prefix reads)
- DDIA2 ch. 6 pp. 215–222 (multi-leader; geo-distribution; topologies; sync engines / local-first; concurrent writes)
- DDIA2 ch. 6 pp. 222–228 (conflict resolution — LWW, siblings, CRDTs, OT, strong eventual consistency)
- DDIA2 ch. 6 pp. 229–237 (leaderless; quorums w+r>n; read repair, hinted handoff, anti-entropy; sloppy quorums; multi-region)
- DDIA2 ch. 6 pp. 238–242 (happens-before; detecting concurrent writes; version vectors)

Figures are original D2/Mermaid drawings based on DDIA's Fig 6-1, 6-3, and 6-13. All numeric figures are DDIA rules of thumb (p. cited); replication lag has no guaranteed upper bound.
