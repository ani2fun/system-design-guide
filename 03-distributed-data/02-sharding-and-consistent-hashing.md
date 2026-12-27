---
title: "Sharding & Consistent Hashing"
summary: "When one machine can no longer hold the data or absorb the writes, you split the dataset across many — and the whole game becomes spreading load evenly while moving as little as possible when the cluster changes shape."
essential: true
---

# 🧩 Sharding & Consistent Hashing

> **Prerequisites:** [Replication](/synapse/system-design-from-first-principles/distributed-data/replication), [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) | **You'll be able to:** explain from first principles why a dataset gets split across machines and how sharding differs from replication; choose between key-range and hash partitioning and defend the trade-off; derive consistent hashing from the failure of `hash(key) % N`, including virtual nodes; and reason about hot keys, rebalancing, request routing, and secondary indexes well enough to hold a senior-level interview.

---

## 🤷 Why Bother?

You have followed every trick in the book. You added [read replicas](/synapse/system-design-from-first-principles/distributed-data/replication) so reads fan out across copies. You put a cache in front. You bought a bigger machine, then a bigger one. And still, one of two walls is coming.

**The first wall is size.** A single node has a finite disk. Amazon Aurora's cluster volume, for example, tops out at 256 TiB on current engine versions and 128 TiB on older ones <abbr title="[web: AWS Aurora quotas and constraints]">[i]</abbr>. Once your dataset is bigger than one machine can hold, no amount of replication saves you. Replication makes *copies* of the same data, so every replica still has to hold the whole thing. Ten replicas of a 300 TB dataset is not 3 PB of capacity. It is 300 TB, stored ten times.

**The second wall is write throughput.** Replication scales *reads* beautifully: you add followers and spread the read load. But the leader still has to apply every write, and eventually so does every follower. If a single leader can't keep up with incoming writes, more followers only add more machines that also can't keep up. Read scaling has no answer for a write bottleneck <abbr title="(p. 253)">[i]</abbr>.

When you hit either wall, one move is left: stop putting all the data on one machine. Split the dataset into pieces called **shards**, and give each to a different node. Ten nodes then hold ten times the data and absorb ten times the writes of one <abbr title="(p. 255)">[i]</abbr>.

That is sharding. It's the heavyweight tool of last resort, and this lesson is about using it without shooting yourself in the foot.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**Definition.** A **shard** (also called a *partition*) is a subset of the data such that every record belongs to exactly one shard. Each shard is effectively a small database of its own. The word varies by system, but the idea is identical <abbr title="(p. 252)">[i]</abbr>. Kafka calls it a *partition*, HBase and TiDB a *region*, Cassandra a *token-range*, Bigtable a *tablet*, and Riak a *vnode*.

</div>

---

## 💡 Intuition first

Forget databases for a moment. Think about a print encyclopedia.

A single volume can only hold so many pages, so the publisher splits the work across many volumes. The obvious way is **by key range**: volume 1 holds titles A–B, volume 2 holds C–D, and so on.

To find *"Jupiter,"* you reach straight for the J volume. Each volume is alphabetized inside, so you can also pull *all* the J entries in one sweep. That is the great gift of key-range splitting. Things that sort near each other live near each other, so range scans are cheap.

But the ranges are not evenly sized. Far more English words start with S than X, so a naive split gives you one skinny volume and one bloated one.

Now imagine the volumes take *live edits*, and every new entry this month starts with the same letter. That's what happens when you use a timestamp as the key: every write right now lands in the *"2026-July"* volume. One volume is white-hot while the rest sit idle. Splitting by range groups related things together, which is exactly why related writes pile onto the same shard.

The other approach throws that closeness away on purpose. Run every title through a **hash function**, which turns *"Jupiter"* into a seemingly random number. Then give each volume a range of *hash values* instead of a range of *titles*. Similar titles scatter to different volumes, and load spreads out beautifully.

The price is that you destroyed the ordering. *"All titles J–K"* no longer sits in one volume. It's smeared across all of them, so cheap range scans are gone.

That is the central tension of this entire lesson, and it never goes away:

> **Key-range partitioning keeps order (range scans work) but risks hot spots. Hash partitioning spreads keys evenly but destroys order.** Almost every real system's partitioning story is a variation on managing this one trade.

You need two more ideas before the machinery.

**Sharding and replication are independent choices, and you almost always use both.** Sharding decides *which* node owns a record. Replication decides *how many copies* of that record's shard exist, so you can survive a failure. A record belongs to one shard, but that shard is copied across several nodes: one leader and some followers. A single node typically holds a mix, acting as leader for some shards and follower for others <abbr title="(p. 251)">[i]</abbr>. Sharding is about capacity; replication is about survival.

**The villain is skew.** The point of sharding is that N nodes do N times the work. If the split is uneven, so that one shard holds far more data or serves far more queries than the others, you have **skew**. In the extreme, all the load lands on one shard while the others idle <abbr title="(pp. 255–256)">[i]</abbr>. A shard with too much of the load is a **hot shard**. A single overloaded key, like a celebrity's user ID, is a **hot key** <abbr title="(p. 256)">[i]</abbr>. Fighting skew is most of the job.

---

## ⚙️ How it works

### 📏 Sharding by key range

Give each shard a contiguous range of partition keys, from min to max, exactly like the encyclopedia volumes <abbr title="(p. 256)">[i]</abbr>. To route a key, find the shard whose range contains it.

The ranges adapt to the data, so the boundaries need not be evenly spaced. An administrator can set them manually (Vitess), or the system can manage them automatically (HBase, MongoDB's range mode, CockroachDB) <abbr title="(p. 257)">[i]</abbr>.

Within each shard, keys are stored **sorted**, in a B-tree or in SSTables (see [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines)). That is what makes range scans efficient. It also lets you use a **compound key as a concatenated index**. Shard by `sensor_id`, sort within the shard by timestamp, and *"all readings from sensor 5 in July"* is one tight scan <abbr title="(p. 257)">[i]</abbr>.

**The failure mode is the timestamp trap.**

If your partition key *is* the timestamp, every write happening right now targets the single *"current"* shard while every other shard idles. That's a textbook hot shard <abbr title="(p. 257)">[i]</abbr>.

The fix is to put something else first in the key. Prefix the timestamp with a sensor ID, and writes spread across sensors. The cost is that a time query over many sensors needs a separate range scan for each one <abbr title="(p. 257)">[i]</abbr>.

Key-range systems rebalance by **splitting** and **merging** <abbr title="(pp. 257–258)">[i]</abbr>:

- When a shard gets too big or too hot, it splits into two sub-ranges that can move to different nodes. HBase splits at a 10 GB default.
- When data is deleted, small neighboring shards merge.

Splitting is expensive, because it rewrites all the shard's data into new files, much like a compaction. The shard being split is often already under load, so the split can make a bad moment worse <abbr title="(p. 258)">[i]</abbr>.

### 🌀 Sharding by hash of key

If you don't need nearby keys to stay together, as with tenant IDs or user IDs, hash the partition key first <abbr title="(p. 258)">[i]</abbr>.

A good hash function maps even highly skewed inputs to a uniform spread. A 32-bit hash sends any string to a seemingly random number in 0…2³²−1, and it always gives the same output for the same input <abbr title="(p. 258)">[i]</abbr>. It need not be cryptographic: MongoDB uses MD5, while Cassandra and ScyllaDB use Murmur3 <abbr title="(p. 258)">[i]</abbr>.

Watch for one trap: do **not** use a language's built-in object hash, such as Java's `Object.hashCode()`. It can return different values in different processes for the same key, which scatters a key's own data across shards <abbr title="(p. 258)">[i]</abbr>.

Here are the two families side by side, with the same six keys partitioned two ways:

```mermaid
flowchart TB
  classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
  classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
  classDef note fill:#f3f4f6,stroke:#6b7280,color:#111827;

  subgraph KR["Key-range partitioning — order preserved"]
    direction TB
    kr0["Shard 0<br/>keys A–H<br/>apple, banana, grape"]:::data
    kr1["Shard 1<br/>keys I–P<br/>mango, orange"]:::data
    kr2["Shard 2<br/>keys Q–Z<br/>watermelon"]:::data
    krNote["✅ range scan 'A–H' = one shard<br/>⚠️ sequential keys pile on one shard"]:::note
  end

  subgraph HP["Hash partitioning — order destroyed"]
    direction TB
    hp0["Shard 0<br/>hash 0–1023<br/>grape, orange"]:::async
    hp1["Shard 1<br/>hash 1024–2047<br/>apple, watermelon"]:::async
    hp2["Shard 2<br/>hash 2048–3071<br/>banana, mango"]:::async
    hpNote["✅ load spreads evenly<br/>⚠️ range scan 'A–H' = every shard"]:::note
  end
```

**Now the crucial question: once you have a hash, how do you map it to a shard?**

The naive answer is where everything goes wrong.

### 💥 Why `hash(key) % N` is a trap

The obvious mapping is `node = hash(key) % N`, where N is the number of nodes. It is trivial to compute, and it distributes keys evenly. But it has one catastrophic property: **when N changes, almost every key moves.**

**Walk through the arithmetic.**

With 3 nodes, a key whose hash is 7 lives on node `7 % 3 = 1`. Add a fourth node, so N becomes 4, and the same key now belongs on `7 % 4 = 3`. It has to move. The same happens across the *entire* dataset, and a key stays put only by luck <abbr title="(pp. 258–259)">[i]</abbr>.

Imagine a school that assigns lockers by dividing student numbers by the number of hallways. Open one new hallway, and nearly every student has to empty their locker and move.

Adding a node is supposed to be routine. A scheme that copies almost all your data across the network every time you scale is unusable <abbr title="(p. 259)">[i]</abbr>. The rest of this section exists to avoid `mod N`.

### 📦 Fixed number of shards

Here is the simplest fix that actually works: **create many more shards than nodes, and never change the shard count.** Make 1,000 shards on a 10-node cluster, which is 100 shards per node. A key lives in shard `hash(key) % 1000`. Since 1000 never changes, that mapping is stable forever. The only thing that changes is *which node holds which shard*, and the system tracks that separately <abbr title="(p. 259)">[i]</abbr>.

It's like packing your belongings into numbered boxes. When you rent another storage unit, you move some whole boxes to it. You never unpack and re-sort what's inside.

To add an 11th node, you reassign roughly 90 whole shards from the existing nodes to the new one until things are even again <abbr title="(p. 259)">[i]</abbr>.

Only entire shards move, and the key→shard math doesn't change. While a shard is being transferred, the old node keeps serving it <abbr title="(p. 260)">[i]</abbr>. Citus, Riak, Elasticsearch, and Couchbase all work this way <abbr title="(p. 260)">[i]</abbr>.

**The catch is picking the count up front.**

- **Shards grow with the dataset**, because each holds a fixed fraction of the data. With too few shards, each becomes unwieldy. With too many, you pay overhead for each one <abbr title="(pp. 260–261)">[i]</abbr>.
- **You can never have more nodes than shards.** If your guess is wrong, you face an expensive **resharding**: splitting every shard and rewriting it, sometimes with downtime <abbr title="(p. 260)">[i]</abbr>.
- **Choose a count with many divisors**, so it splits evenly across many possible node counts. It doesn't have to be a power of 2 <abbr title="(p. 260)">[i]</abbr>.

### 🔄 Consistent hashing, from first principles

A fixed shard count works, but it forces a hard guess up front. **Consistent hashing** is the family of algorithms that lets the number of shards *change* while still moving as few keys as possible. Formally, it guarantees two properties <abbr title="(p. 263)">[i]</abbr>:

1. Each shard gets roughly the same number of keys.
2. When the number of shards changes, as few keys as possible move.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**Naming warning.** "Consistent" here has *nothing* to do with replica consistency or ACID consistency. It describes the tendency of a key to *stay in the same shard* when the cluster changes, which is a completely different use of the word <abbr title="(p. 263)">[i]</abbr>.

</div>

The classic construction is **the ring.** Imagine the entire range of hash values, 0 to 2³²−1, bent into a circle so the largest value wraps around to 0.

1. Hash each *node* to a position on this ring.
2. Hash each *key* to a position too.
3. Assign the key to the **first node you reach walking clockwise** from the key's position.

That is the whole rule. Picture bus stops around a circular road. Wherever you are, you walk clockwise to the next stop.

**Why does this move so little data?**

Open a new bus stop, and only the people just before it change stops. Everyone else keeps walking to the one they always used. In the same way, a new node drops one new point onto the ring. It takes only the keys in the arc between it and the node just before it, because those keys now reach the newcomer first.

**Only that one arc is affected; the rest of the cluster never notices.** Remove a node, and its keys move on to the next node clockwise, while nobody else moves <abbr title="(p. 263)">[i]</abbr>.

**The naive ring has one problem, and you can't skip the fix.**

With only a handful of node points on the ring, the arcs are wildly uneven. One node might own a huge sweep of the circle and another a sliver, so load is lumpy. Worse, when a node dies, *all* its keys land on its single clockwise neighbor and can double that node's load.

The fix is **virtual nodes**. Instead of placing each physical node once, you hash it to many positions: dozens or hundreds of points scattered around the ring. Each physical node now owns many small arcs all over the circle, and that solves both problems:

- **Balance:** the arcs average out, so load is even.
- **Graceful failure:** when a physical node dies, many *different* neighbors inherit its small arcs. The recovered load spreads across the whole cluster instead of landing on one victim.

These are exactly Cassandra's *"vnodes."*

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

title: |md
  # Consistent-hash ring with virtual nodes
  Each physical node hashes to MANY points. A key walks clockwise to the first vnode.
| {near: top-center}

ring: "Hash ring  (0 → 2³²−1, wraps at top)" {
  A1: "A#1\npos 40" {class: svc}
  B1: "B#1\npos 95" {class: data}
  C1: "C#1\npos 150" {class: async}
  A2: "A#2\npos 200" {class: svc}
  B2: "B#2\npos 260" {class: data}
  C2: "C#2\npos 310" {class: async}

  A1 -> B1 -> C1 -> A2 -> B2 -> C2 -> A1: "clockwise" {style.stroke-dash: 3}
}

key: "key = 'user:8123'\nhash → pos 118" {class: client}
key -> ring.C1: "walk clockwise →\nfirst vnode is C#1\n(owned by node C)" {style.stroke: "#16a34a"}

legend: |md
  **A#1, A#2** = two virtual nodes of ONE physical node A.
  Add node D → it drops new points on the ring and steals
  only the small arcs just behind each of its points.
  Nothing else moves.
| {class: client}
```

Cassandra and ScyllaDB use a *variant*. They split the hash space into a number of ranges proportional to the node count (16 and 256 per node respectively), which resembles the original definition of consistent hashing. Other variants exist too, such as **rendezvous hashing** (highest random weight) and **jump consistent hashing**. They give a new node individual keys scattered from all the others, rather than splitting contiguous ranges <abbr title="(pp. 262–263)">[i]</abbr>.

### 🧪 Try it — consistent hashing vs `mod N`

This short simulation tests the core claim: consistent hashing moves far fewer keys than `mod N` when a node joins. It hashes 100,000 keys, adds one node under each scheme, and counts how many keys changed owner.

```python run
import hashlib, bisect

def h(s):
    return int(hashlib.md5(s.encode()).hexdigest(), 16)

keys = [f"user:{i}" for i in range(100_000)]

# --- Scheme 1: hash % N ---
def mod_owner(key, n):
    return h(key) % n

moved_mod = sum(mod_owner(k, 3) != mod_owner(k, 4) for k in keys)

# --- Scheme 2: consistent-hash ring with virtual nodes ---
VN = 150  # virtual nodes per physical node
def build_ring(nodes):
    ring = []
    for node in nodes:
        for v in range(VN):
            ring.append((h(f"{node}#{v}"), node))
    ring.sort()
    return ring

def ring_owner(key, ring):
    positions = [p for p, _ in ring]
    i = bisect.bisect(positions, h(key)) % len(ring)
    return ring[i][1]

ring3 = build_ring(["A", "B", "C"])
ring4 = build_ring(["A", "B", "C", "D"])
moved_ring = sum(ring_owner(k, ring3) != ring_owner(k, ring4) for k in keys)

n = len(keys)
print(f"Adding a 4th node to 3, over {n:,} keys:")
print(f"  hash % N            moved {moved_mod:>7,}  ({moved_mod/n:6.1%})")
print(f"  consistent hashing  moved {moved_ring:>7,}  ({moved_ring/n:6.1%})")
print(f"  ratio: mod N moves {moved_mod/max(moved_ring,1):.1f}x more keys")
```

Expect `mod N` to move roughly 3 out of 4 keys, while the ring moves only about a quarter. That's close to the theoretical ideal of `1/new_N`. Change `VN` to `1` and watch the ring's balance get lumpy: that is *why* virtual nodes exist.

### 🔥 Skew and hot keys — where even hashing fails

**Here is the humbling limit.**

Consistent hashing spreads *keys* uniformly, but not *load* <abbr title="(p. 263)">[i]</abbr>. Hash `celebrity_42`, and it lands on exactly one shard. If that celebrity has ten million followers all hitting that one key, the shard melts, and a perfect hash distribution can't help <abbr title="(p. 263)">[i]</abbr>.

A supermarket can spread its products evenly across every aisle. If everyone wants the same discounted TV, one aisle is still jammed.

You have three ways to respond:

- **Isolate the hot key.** A range-based scheme can put a single hot key on its own dedicated shard, or even its own machine <abbr title="(p. 264)">[i]</abbr>.
- **Salt the key.** Append a random suffix to the hot key. Two random digits turn `celebrity_42` into `celebrity_42_00` … `celebrity_42_99`, which splits its writes across 100 keys that hash to different shards <abbr title="(p. 264)">[i]</abbr>.
- **Use adaptive capacity.** Some managed systems detect and rebalance hot shards automatically. Amazon calls this *"heat management"* or *"adaptive capacity"* <abbr title="(p. 264)">[i]</abbr>.

Salting has a real cost. Every *read* must now query all 100 salted keys and combine them, and you need bookkeeping to remember which keys are split. So salt only the few genuinely hot keys, not everything <abbr title="(p. 264)">[i]</abbr>. Note too that salting splits *write* load; the read volume per shard is a different problem.

Skew also changes over time. A viral post is white-hot for two days and then cools. Some keys are hot for writes, others for reads. So the right response shifts over the key's lifetime <abbr title="(p. 264)">[i]</abbr>.

### 🎚️ Rebalancing: automatic vs manual

**Rebalancing** means moving load between nodes as the cluster changes. All good schemes follow one rule: move as little as possible, so *do not use `mod N`*. A fixed shard count moves whole shards. Hash-range and consistent-hashing schemes split on demand <abbr title="(pp. 259–263)">[i]</abbr>.

The subtler choice is *who pulls the trigger*.

- **Automatic** rebalancing is convenient and can autoscale. DynamoDB adds and removes shards within minutes <abbr title="(p. 265)">[i]</abbr>.
- **Manual** rebalancing keeps a human in the loop, who can also rebalance *ahead* of a known surge like Cyber Monday <abbr title="(p. 265)">[i]</abbr>.
- **A middle ground** exists in Couchbase and Riak: the system suggests an assignment, and an administrator commits it <abbr title="(p. 264)">[i]</abbr>.

**Automation is dangerous when you combine it with automatic failure detection.** An overloaded, slow node can be *mistaken for dead*. That triggers a rebalance, which moves its load onto neighbors that are already busy. They slow down too, and get declared dead in turn. This is a **cascading failure** <abbr title="(p. 265)">[i]</abbr>, and it's why many systems keep the human.

### 🧭 Request routing

One question remains: a client has a key to read, so *which node holds it?* This is **request routing**. With a stateless service behind a load balancer, any instance will do. Here, only a node that holds a replica of that key's shard can serve the request <abbr title="(p. 265)">[i]</abbr>. There are three ways to arrange it <abbr title="(p. 266)">[i]</abbr>:

```mermaid
flowchart TB
  classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
  classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
  classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
  classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;

  C1["Client"]:::client
  C2["Client"]:::client
  C3["Client"]:::client

  subgraph A["1 · Any node forwards"]
    direction TB
    C1 --> N1["Node (any)"]:::svc
    N1 -.forwards if not mine.-> N1b["Owner node"]:::svc
  end
  subgraph B["2 · Routing tier"]
    direction TB
    C2 --> RT["Shard-aware router<br/>(handles no data)"]:::edge
    RT --> N2["Owner node"]:::svc
  end
  subgraph D["3 · Shard-aware client"]
    direction TB
    C3 --> N3["Owner node<br/>(client connects direct)"]:::svc
  end

  ZK["Coordination service<br/>ZooKeeper / etcd — authoritative shard→node map"]:::async
  ZK -.notifies.-> N1
  ZK -.notifies.-> RT
  ZK -.notifies.-> C3
```

All three need the same fact, the current shard→node map, and something must own it authoritatively. A single coordinator is simplest. But it must survive failures and avoid **split-brain**, where two coordinators hand out contradictory maps.

So many systems hand the job to a coordination service backed by consensus, such as **ZooKeeper** or **etcd**. It holds the map and notifies routers and clients when it changes <abbr title="(p. 267)">[i]</abbr>. Real systems differ in the details <abbr title="(p. 267)">[i]</abbr>:

- HBase and SolrCloud use ZooKeeper; Kubernetes uses etcd.
- MongoDB uses config servers plus `mongos` routers.
- Kafka, YugabyteDB, and TiDB use built-in Raft, a consensus algorithm.
- Riak deliberately uses a weaker gossip protocol, where nodes pass updates along to each other. It tolerates occasional disagreement, because its leaderless model already makes weak guarantees <abbr title="(p. 267)">[i]</abbr>.

See [Consensus & Coordination](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination).

### 🗂️ Secondary indexes

Everything so far assumes you look records up by partition key. But real queries also ask for *"all red cars"* or *"all articles containing hogwash."* Those need **secondary indexes**, which search for a value rather than identify one record. They don't map cleanly onto shards, so you have to choose <abbr title="(p. 268)">[i]</abbr>.

**Local (document-partitioned) index.** Each shard indexes only its *own* records.

- **Writes** touch just one shard, so they're cheap and naturally consistent <abbr title="(p. 268)">[i]</abbr>.
- **Reads** are the problem. *"All red cars"* doesn't know which shards hold matches, so it must **scatter/gather**: query every shard and combine the answers <abbr title="(p. 269)">[i]</abbr>. The query is only as fast as the slowest shard (**tail-latency amplification**). It doesn't scale either, because every shard processes every query <abbr title="(pp. 269–270)">[i]</abbr>.
- **Used by** MongoDB, Cassandra, Elasticsearch, and Riak <abbr title="(p. 270)">[i]</abbr>.

**Global (term-partitioned) index.** The index itself is sharded, but by the *indexed value* rather than the record's key. For example, colors a–r live on index-shard 0 and s–z on index-shard 1 <abbr title="(p. 270)">[i]</abbr>.

- **Reads** are fast. *"Red cars"* reads the list of matching records from a single index shard <abbr title="(p. 271)">[i]</abbr>.
- **Writes** pay the cost. One record carries many indexed terms, each possibly on a different index shard, so a single write may update several. That's hard to keep in sync and often done asynchronously, which is why DynamoDB's global-index reads can be **stale** <abbr title="(p. 271)">[i]</abbr>.
- **Used by** CockroachDB, TiDB, YugabyteDB, and DynamoDB <abbr title="(p. 271)">[i]</abbr>.

Think of a library with many branches. If each branch keeps its own catalog, adding a book is easy, but finding a title means calling every branch. With one shared catalog, finding a title takes one call, but every branch must update the shared catalog whenever a book arrives.

The two are mirror images: local indexes make writes cheap and reads expensive, and global indexes do the reverse. It's exactly the read/write tension from [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines), one level up.

---

## ⚖️ Trade-offs

| Decision | Option A | Gives you | Costs you | Use when |
| --- | --- | --- | --- | --- |
| Partition scheme | **Key-range** | Efficient range scans; concatenated-key locality | Hot-spot risk on sequential keys (timestamps) | You query by ranges (time series, sorted scans) |
| Partition scheme | **Hash-of-key** | Even load distribution | Range scans scatter across all shards | Access is by exact key (user/tenant IDs) |
| Hash→shard mapping | **`hash % N`** | Trivial to compute | Changing N reshuffles nearly everything | Never, for a cluster that grows |
| Hash→shard mapping | **Fixed shard count** | Only shard→node assignment moves | Count is a hard up-front guess; nodes ≤ shards | Dataset size is roughly predictable |
| Hash→shard mapping | **Consistent hashing** | Shard count adapts; minimal key movement | More moving parts; still needs vnodes for balance | Cluster size changes often; DHTs, caches |
| Rebalancing trigger | **Automatic** | Less ops toil; autoscales | Can cascade-fail with false death detection | Load swings are large and frequent |
| Rebalancing trigger | **Manual** | Human prevents surprises; preemptive | Slower to react | Stakes are high; surges are predictable |
| Secondary index | **Local** | Cheap writes; consistent | Scatter/gather reads, tail-latency amplification | Writes dominate; queries often know the key |
| Secondary index | **Global** | Cheap single-condition reads | Expensive multi-shard writes; may be stale | Reads dominate; write rate is modest |

---

## 🔢 Numbers that matter

Carry these numbers into an interview (see [Estimation & Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) for the full kit):

- **When to even consider sharding.** A single well-provisioned node handles a lot: roughly up to 50 TiB and 10–20k writes/sec before sharding is justified. Below that, it is usually premature. 500M users × 5 KB ≈ 2.5 TB fits comfortably on one node, so you'd shard for the *write rate*, not the size.
- **The N-node ideal.** The goal is linear: 10 nodes → 10× the data and 10× the read/write throughput of one, ignoring replication <abbr title="(p. 255)">[i]</abbr>. Skew is any deviation from this line.
- **Hash width.** A 32-bit hash gives 0…2³²−1, or ~4.3 billion ring positions <abbr title="(p. 258)">[i]</abbr>. DDIA's 16-bit example gives 0…65,535 <abbr title="(p. 261)">[i]</abbr>.
- **Fixed shard count.** 1,000 shards over 10 nodes = 100 shards/node <abbr title="(p. 259)">[i]</abbr>. Add a node, and ~90 shards migrate.
- **Split thresholds.** HBase auto-splits a key-range shard at a **10 GB** default <abbr title="(p. 258)">[i]</abbr>.
- **Virtual nodes.** Cassandra defaults to **16** vnodes per node, ScyllaDB to **256** <abbr title="(pp. 262–263)">[i]</abbr>. More vnodes give smoother balance.
- **Salting fan-out.** Two random digits split one hot key's *writes* across **100** keys, but they multiply its *reads* by 100 too <abbr title="(p. 264)">[i]</abbr>.

---

## 🏭 In production

**Cassandra / ScyllaDB** are the reference implementation of ring-based partitioning. They hash data with Murmur3 onto a token ring, and each node owns many vnodes (16 / 256 by default). Adding a node is a routine operation. It claims tokens around the ring and streams in only the ranges it now owns, with no full reshuffle. That's why these stores scale out so smoothly <abbr title="(pp. 258, 262–263)">[i]</abbr>.

**DynamoDB** hides all of this. You never see a ring. You pick a partition key, and DynamoDB hash-partitions internally. It splits and merges shards automatically (*"adaptive capacity"*) to follow the load, reportedly within minutes <abbr title="(pp. 262, 265)">[i]</abbr>. Its global secondary indexes (GSIs) are term-partitioned and updated *asynchronously*. So a GSI read can lag the base table, a documented staleness you must design around <abbr title="(p. 271)">[i]</abbr>.

**MongoDB** offers both range and hash sharding. A **balancer** moves chunks between shards to even things out, `mongos` daemons form the routing tier, and config servers hold the authoritative map. It's a textbook *"routing tier + coordination service"* deployment <abbr title="(p. 267)">[i]</abbr>.

**Kafka** shards a topic into partitions, and the partition is the unit of parallelism and ordering. You need a partition key that spreads producers evenly while keeping each entity's events on one partition, in order. It's the same key-range-vs-hash trade, applied to streaming.

**Production keeps teaching the same lesson: shard late, and shard on a key you have stress-tested for skew.** The classic incident is not *"we ran out of capacity."* It's "one hot key (a celebrity, a viral post, a default `null` foreign key) melted one shard while the cluster sat 90% idle." The distribution of your *load*, not your data, decides whether sharding works.

### 🛠️ Hands-on: run the ring

A runnable **consistent-hash ring** lives at `_proof-of-concepts/03-distributed-data/02-sharding-and-consistent-hashing/` in the repo root. It's pure Python and uses only the standard library:

- a `ConsistentHashRing` (SHA-256 positions, virtual nodes, clockwise lookup);
- a `SimulatedCluster` that imitates N machines as N in-process key/value stores. The README spells out what is simulated and what works exactly as it does in production.

```bash
cd _proof-of-concepts/03-distributed-data/02-sharding-and-consistent-hashing
./run            # movement + balance numbers over 100k keys
./run test       # mypy --strict + unit tests + demo
```

The demo puts numbers on this whole lesson:

- Naive `hash % N` relocates ~80% of keys when the cluster grows 4→5. The ring moves only ~19%, very close to the theoretical `1/5`.
- When you remove a node, *only that node's* keys move.
- A sweep of `vnodes = 1 → 10 → 200` shows the load spread collapsing from ~4.8× to ~1.2×. That makes it concrete why virtual nodes are not optional.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The two traps that sink candidates.**

- ***`hash(key) % N`*.** It looks clean on a whiteboard. But the instant the interviewer says "now add a node," you must recognize that it reshuffles nearly the entire dataset. Reach for consistent hashing or a fixed shard count instead.
- ***"Just hash the key and load is even."*** Hashing distributes **keys** evenly, never **load**. A single celebrity key defeats a perfect hash. If you propose hash sharding, name the hot-key problem and a mitigation (salting, dedicated shard) before the interviewer asks.

</div>

More traps:

- **Premature sharding.** Sharding makes cross-shard queries and cross-shard transactions painful, and it adds operational weight. If one node fits the load, *do not shard*. It is a heavyweight tool for large scale only <abbr title="(p. 253)">[i]</abbr>. Show the capacity math that forces your hand.
- **Choosing the partition key carelessly.** The whole design hinges on this one choice, and it is hard to change later. Shard by a key with few distinct values or heavy skew (country, status, a timestamp), and you manufacture hot shards. Interviewers probe this directly: *"what's your shard key, and what's its skew?"*
- **Forgetting cross-shard operations.** A query or transaction that spans shards needs scatter/gather or a slow distributed transaction. Sharding by `user_id` makes per-user queries fast but turns *"top 10 posts globally"* into a fan-out. See [Distributed Transactions](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions).
- **Confusing sharding with replication.** Replication makes copies for fault tolerance; sharding makes splits for capacity. *"We'll add replicas"* is not an answer to a write-throughput wall.
- **Ignoring rebalancing safety.** Fully automatic rebalancing plus automatic failure detection can cascade-fail <abbr title="(p. 265)">[i]</abbr>. At senior level, mention the human-in-the-loop safeguard.

---

## ✅ Check yourself

```quiz
{"prompt": "A cluster uses hash(key) % N with N = 4 nodes. You add a fifth node, making N = 5. Roughly what fraction of keys must move to a different node?", "options": ["About 1/5 — only the new node's share", "About 4/5 — nearly all of them", "None — hashing is stable", "Exactly 1/2"], "answer": "About 4/5 — nearly all of them"}
```

```quiz
{"prompt": "You shard a time-series database by using the raw event timestamp as the partition key. Under load, what happens?", "options": ["Load spreads evenly because timestamps are unique", "One shard (the current time window) is hot while others idle", "Range queries over time become impossible", "Every write fails until you add a hash"], "answer": "One shard (the current time window) is hot while others idle"}
```

```quiz
{"prompt": "A consistent-hash ring holds nodes A, B, C, each with many virtual nodes. You add node D. Which keys move?", "options": ["Every key is rehashed and may move", "Only keys in the arcs immediately behind D's virtual-node points", "All of A's keys, since D is inserted first alphabetically", "Half of every node's keys"], "answer": "Only keys in the arcs immediately behind D's virtual-node points"}
```

```quiz
{"prompt": "Your hash sharding spreads keys perfectly evenly, yet one shard is at 100% CPU while others are near idle. Most likely cause?", "options": ["The hash function is broken", "A single hot key receives a huge share of the traffic", "You have too many shards", "Replication lag on that shard"], "answer": "A single hot key receives a huge share of the traffic"}
```

<details>
<summary>Why are virtual nodes necessary — isn't hashing each node once onto the ring enough?</summary>

No, for two reasons:

- **Balance.** With only a few points on the ring, the arcs between them are wildly uneven, so some nodes own far more of the key space than others. Many virtual points per node average the arcs out.
- **Graceful failure.** If each node sits at one point and a node dies, *all* its keys land on its single clockwise neighbor and can double that neighbor's load. With virtual nodes, many *different* neighbors inherit the dead node's small arcs, which spreads the recovered load across the whole cluster.

</details>

<details>
<summary>Consistent hashing distributes keys evenly. Why doesn't that solve the celebrity/hot-key problem?</summary>

Because it distributes *keys*, not *load*. A celebrity is a single key. It hashes to exactly one position and lands on exactly one shard. If ten million requests hit that one key, they all hit that one shard, no matter how evenly the *other* keys are spread. Hashing solves data skew, not request skew.

You need a different tool. Either isolate the key on a dedicated shard, or salt it to split its writes across many keys, at the cost of fan-out reads.

</details>

<details>
<summary>When would you deliberately choose key-range partitioning despite the hot-spot risk?</summary>

When range scans are core to the workload and you can neutralize the hot spot. Time-series and event logs are the classic case. You want "all readings for sensor 5 in July" to be one efficient scan, which hashing the whole key cannot give you.

To avoid the timestamp hot spot, make the timestamp the *second* part of a compound key (e.g. `sensor_id, timestamp`). Writes then spread across sensors, while each sensor's history stays sorted and easy to scan in one place.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Consistent hashing](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/03-distributed-data/02-sharding-and-consistent-hashing)
is the ring with virtual nodes, in pure Python. Add and remove a node, and watch that only ~1/N of the
keys move, which is the entire point of the scheme. From
`_proof-of-concepts/03-distributed-data/02-sharding-and-consistent-hashing/`, run `./run`.

**Study real implementations.**

- [Amazon's Dynamo](https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html) — the paper that
  put consistent hashing into a production partitioning scheme, virtual nodes and all.
- [Vitess](https://github.com/vitessio/vitess) — how MySQL is actually sharded at scale (YouTube,
  Slack): keyspaces, vindexes and resharding without downtime.
- [Citus](https://github.com/citusdata/citus) — the same problem for PostgreSQL, as an extension:
  distributed tables, shard placement and rebalancing.

---

## 📚 Sources

DDIA2 ch. 7 pp. 251–272 (sharding, key-range vs hash, consistent hashing, hot keys, rebalancing, request routing, secondary indexes)
