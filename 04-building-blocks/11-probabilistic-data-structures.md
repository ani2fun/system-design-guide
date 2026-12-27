---
title: "Probabilistic Data Structures"
summary: "Four sublinear-memory structures that answer big-data questions approximately — Bloom filter (membership), HyperLogLog (cardinality), Count-Min sketch (frequency), t-digest (quantiles) — trading a small, tunable error for enormous space savings."
essential: true
---

# 🎲 Probabilistic Data Structures

> **Prerequisites:** [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines), [Estimation & Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) | **You'll be able to:** recognize the four big-data questions — *have I seen this?*, *how many distinct?*, *how often?*, *what's the p99?* — whose exact answer needs memory proportional to the data; name the probabilistic structure that answers each in tiny, bounded space (Bloom filter, HyperLogLog, Count-Min sketch, t-digest); and decide when a small, one-sided, tunable error is a bargain and when it's a silent correctness bug.

---

## 🤷 Why Bother?

Some questions look trivial until you attach a scale to them.

- ***Have I crawled this URL before?*** Keep a set of the URLs you've seen. At ten billion URLs of ~80 bytes each, that set is **800 GB**. It no longer fits in memory on an ordinary machine, and the whole point of the check was to be fast.
- ***How many distinct users visited today?*** To be exact, `COUNT(DISTINCT user_id)` must remember every user it has already counted. Memory grows with the number of *distinct* users, into gigabytes for a large site. You pay again for each time bucket and each way you slice the data.
- ***Which URLs are requested most often right now?*** Keep a counter per URL. Across hundreds of millions of distinct URLs, that's gigabytes again, most of it counting things you don't care about.
- ***What is the p99 latency of this service?*** The textbook answer sorts every sample. That means *storing every sample*, and a busy service emits millions per minute.

Each question has an exact answer, and each exact answer needs memory proportional to the data. At scale, it doesn't fit, or it costs more than the answer is worth.

The escape is the same each time: **give up exactness for a small, bounded, tunable error, and the memory collapses.** Think of guessing the number of jellybeans in a jar. You don't count every bean. You take a clever measurement and get close enough.

This lesson tours the four classic structures that make this trade, one per question. One idea connects them: **when memory is your limit, an approximate answer in kilobytes beats an exact answer in gigabytes.**

---

## 💡 Intuition first

You already met the idea in passing. An [LSM storage engine](/synapse/system-design-from-first-principles/data-foundations/storage-engines) wants to know whether a key might live in a particular SSTable. It doesn't read the file.

It asks a tiny **Bloom filter**, which answers *"definitely not here"* or *"probably here"* using a handful of bits per key <abbr title="[DDIA2 pp. 122–123]">[i]</abbr>. That's the whole genre in miniature: a structure far smaller than the data, answering one specific question with an error you can measure.

All four use the same two moves:

1. **Hash the input.** Once you hash an item, you no longer store *what it was*, only a fixed-size fingerprint. Fingerprints collide in predictable ways that you can describe with math.
2. **Summarize the fingerprints, not the items.** You keep a small sketch (an array of bits, a set of registers, a grid of counters) and update it from the fingerprints. You choose its size up front for a target error.

For three of the four, the sketch stays the same size however much data flows through. The Bloom filter still grows with the number of items, but it needs only about ten bits for each one, whatever the item's size.

The structures differ in *which question* they answer and *which way* the error leans:

| Question | Structure | Memory | Error shape |
| --- | --- | --- | --- |
| Have I seen X? (membership) | **Bloom filter** | ~bits per item | Only false *positives* — never a false negative |
| How many distinct? (cardinality) | **HyperLogLog** | fixed (KBs) | ~±0.8% of the true count |
| How often is X? (frequency) | **Count-Min sketch** | fixed (grid) | Only *over*-counts — never under |
| What's the p99? (quantiles) | **t-digest** | small, bounded | Tightest at the tails (p99, p999) |

Notice that the error is often **one-sided**. A Bloom filter never says *"not seen"* about something it saw. A Count-Min sketch never *undercounts*. When you know the only direction an error can lean, you can design around it.

---

## ⚙️ How it works

### 🧽 Bloom filter — "have I seen this?" (membership)

A Bloom filter is an array of `m` bits, all zero to start, plus `k` independent hash functions <abbr title="[DDIA2 pp. 122–123]">[i]</abbr>.

- **To add an item,** hash it `k` ways and set those `k` bits to 1.
- **To test an item,** hash it the same `k` ways and look at those bits:
  - If *any* bit is 0, the item was **definitely never added**, because adding it would have set that bit.
  - If *all* `k` bits are 1, the item is **probably present**.

```d2
direction: right
classes: {
  edge:  {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:   {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:  {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
add: "add('/page-A')\nhash -> bits 2, 5, 9" {class: edge}
bits: "bit array m bits\n[.. 1 .. 1 .. 1 ..]\n(bits 2,5,9 now set)" {class: data}
q1: "test('/page-A')\nbits 2,5,9 all 1" {class: svc}
q2: "test('/page-B')\nbit 7 is 0" {class: svc}
add -> bits: "set k bits"
bits -> q1: "all 1 -> PROBABLY seen"
bits -> q2: "any 0 -> DEFINITELY NOT seen"
```

**The asymmetry is the entire value.** **False negatives are impossible**, and **false positives are possible**. An item you never added can land on `k` bits that other items happened to set, and the filter says *"probably present."* As the array fills up, false positives become more likely.

The beautiful part is that you can tune this exactly. For `n` items and `m` bits, the best number of hash functions is `k = (m/n)·ln 2`.

The practical rule of thumb: **~10 bits per item gives ~1% false positives, and every extra ~5 bits per item cuts that by roughly 10×** <abbr title="[DDIA2 p. 123]">[i]</abbr>. That's ten bits, not ten bytes, for an item of any size. The 800 GB URL set becomes **~12 GB at 1% error**, or ~18 GB at 0.1%.

It has two limits:

- **You can't delete from a standard Bloom filter.** Clearing bits could clear one that another item shares, which would create a false negative. A **counting Bloom filter** replaces each bit with a small counter to allow deletes, at several times the space.
- **You must size `m` for your expected `n` up front.** Add more items than planned, and the false-positive rate gets worse. **Scalable Bloom filters** chain larger and larger filters together to grow gracefully.

A modern cousin, the **cuckoo filter**, supports deletion natively and often uses less space at low false-positive rates [web: Fan et al., *"Cuckoo Filter"*, CoNEXT 2014].

### 🔭 HyperLogLog — "how many distinct?" (cardinality)

HyperLogLog answers *"roughly how many distinct?"* in **fixed memory that never grows**, using one strange and lovely observation.

Imagine a friend who flips coins all afternoon and tells you only their longest run of heads. If the longest run was 3, they probably didn't flip for long. If it was 20, they've been at it for ages. The rarest thing you saw hints at how many tries there were.

HyperLogLog does this with hashes. Hash each item to random-looking bits. A run of `p` leading zeros appears about once every `2^p` values. If the longest run you've *ever seen* is 3, you've probably seen on the order of `2^3 = 8` distinct values.

If it's 20, you've probably seen ~`2^20` ≈ a million. Seeing the same item twice changes nothing, because it hashes to the same bits. Tracking *"the longest run so far"* takes a single small number [web: Flajolet, Fusy, Gandouet, Meunier, *"HyperLogLog"*, 2007].

One estimate from one run is wildly noisy, so HyperLogLog averages many:

1. It uses the first few hash bits to split items into many buckets, called registers.
2. It tracks the longest run *per bucket*.
3. It combines the buckets with a harmonic mean.

More buckets give a tighter estimate. The error is `≈ 1.04/√m` for `m` registers.

```d2
direction: right
classes: {
  edge:  {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:   {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:  {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
stream: "stream of user_ids\n(billions, with repeats)" {class: edge}
hash: "hash each id\nroute by top bits -> bucket\ntrack max leading zeros" {class: svc}
regs: "16384 registers x 6 bits\n= 12 KB, FIXED\n(never grows)" {class: data}
est: "harmonic-mean combine\n-> ~distinct count\n±0.81% error" {class: edge}
stream -> hash
hash -> regs: "update one register"
regs -> est
```

**Redis** has the best-known implementation (`PFADD`/`PFCOUNT`). It uses 16,384 registers of 6 bits ≈ **12 KB**, with a standard error of **0.81%** for counts up to billions [web: Redis HyperLogLog documentation, redis.io]. You can count distinct visitors in twelve kilobytes when the exact set would take gigabytes.

You can also **merge** two HyperLogLogs by taking the larger value in each register (`PFMERGE`). So you can count daily uniques per shard and combine them into a site-wide total without scanning anything again. That's why it's the standard tool for unique-count dashboards.

### 📊 Count-Min sketch — "how often?" (frequency & heavy hitters)

Now the question is frequency. How many times has *this* item appeared, and which items are the *"heavy hitters"*? An exact answer needs one counter per distinct item. Count-Min gives approximate counts in a **fixed grid**.

The grid has `d` rows and `w` columns of counters, with one hash function per row [web: Cormode & Muthukrishnan, *"Count-Min Sketch"*, 2005].

- **To record an item,** hash it once per row and add 1 to the counter at `(row, hash_row(item) mod w)`. That's `d` increments.
- **To query its count,** hash it the same way and return the **minimum** of those `d` counters.

**Why the minimum?** Different items share counters, so every counter is an **over**-estimate, inflated by whatever else landed there. But the collisions differ from row to row. The *smallest* of an item's counters is the one least polluted by others.

So the sketch **never undercounts**, and it overcounts by a limited amount. With `w = ⌈e/ε⌉` and `d = ⌈ln(1/δ)⌉`, the error is at most `ε·N` (N = total events) with probability `1−δ`. In words: a wider grid makes the error smaller, and more rows make you more certain of that limit.

```d2
direction: right
classes: {
  edge:  {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:   {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:  {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
ev: "event: hit('/hot-url')" {class: edge}
grid: "d rows x w cols of counters\nrow1: hash1 -> col, +1\nrow2: hash2 -> col, +1\nrow3: hash3 -> col, +1" {class: data}
q: "count('/hot-url')\n= MIN(its d counters)\n(least collision-polluted)" {class: svc}
ev -> grid: "d increments"
grid -> q: "never under, bounded over"
```

The sketch can't tell you *which* keys are heavy, because it only answers "how often is *this* key?" To find heavy hitters, you pair it with a small **top-K heap**. On every update, you look up the item's estimated count, and if it beats the smallest in the heap, you insert it.

That gives you *"the ~K most frequent items"*: trending URLs, hottest products, or the source IPs flooding you. The space depends on `w`, `d`, and `K`, not on the number of distinct items.

### 📐 t-digest — "what's the p99?" (quantiles)

The last question is percentiles: p50, p99, p999. As you saw in [Latency, Throughput & Percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles), these numbers describe what users actually experience. Sorting every sample means storing every sample, and that's the cost you can't pay.

A **t-digest** summarizes the distribution with a small, limited set of **centroids**. Each is a `(mean, count)` pair that stands in for a cluster of nearby samples. The clever part is that it keeps centroids **small near the tails and larger in the middle** [web: Dunning & Ertl, *"Computing Extremely Accurate Quantiles Using t-Digests"*, 2019]:

- **Near p50,** one centroid can absorb many samples. You don't care whether the median is the 500,000th or the 500,010th value.
- **Near p99 and p999,** centroids stay tiny, so tail estimates stay sharp exactly where you need precision.

To estimate a quantile, you walk through the centroids and add up counts until you reach the target rank.

The benefits match the others. You need a few kilobytes, you can update it as data arrives, and you can **merge** digests from many nodes. So you get a fleet-wide p99 without shipping raw samples. This is why it powers the percentile aggregations in **Elasticsearch** and many streaming-metrics systems.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**What they share: you can merge them.** All four can be **combined across shards**, as long as the sketches use the same size and hash functions:

- **Bloom filter:** OR the bit arrays together.
- **HyperLogLog:** take the maximum of each register.
- **Count-Min:** add the grids cell by cell.
- **t-digest:** merge the sets of centroids.

That makes them a natural fit for [stream processing](/synapse/system-design-from-first-principles/building-blocks/stream-processing) and map-reduce. Each node sketches its own slice, and a reducer merges the sketches into a global answer without scanning the raw data again. Exact `COUNT(DISTINCT)` has no such shortcut.

</div>

---

## ⚖️ Trade-offs

| Structure | Question | Memory | Error direction | Reach for it when | Don't, when |
| --- | --- | --- | --- | --- | --- |
| Bloom filter | Membership: seen X? | ~10 bits/item for 1% FP | False positive only (never false negative) | The set is too big for memory and a false "yes" is cheap to tolerate or double-check | A false positive causes silent data loss, or you need deletes/counts |
| HyperLogLog | Cardinality: how many distinct? | Fixed ~12 KB | ±~0.8% (two-sided) | Unique counts at scale, sliced/merged many ways | You need the exact number, or the actual set of items |
| Count-Min sketch | Frequency / heavy hitters | Fixed grid | Over-count only (never under) | Top-K, trending, rate-limiting over huge key spaces | Rare items matter (their estimates are noisiest), or exact counts are required |
| t-digest | Quantiles (p50–p999) | Small, bounded | Approximate, tightest at tails | Streaming/merged percentile dashboards | You need exact order statistics on a small dataset (just sort) |

In every case, you spend **correctness that you can bound** to buy **memory you otherwise can't afford**. Two habits keep it safe:

1. Know which *direction* the error leans, and design so that direction is harmless.
2. Size the structure so the error is acceptable *before* you ship. A crash tells you something went wrong. An over-count or a false positive doesn't; you just get a quietly wrong number.

---

## 🔢 Numbers that matter

Carry these figures into an interview (estimation method in [Estimation & Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers)):

- **Bloom filter:** ~**10 bits/item ⇒ ~1% false positives**; each **+5 bits/item ⇒ ~10× fewer** <abbr title="[DDIA2 p. 123]">[i]</abbr>. The best hash count `k = (m/n)·ln 2` ≈ **7** at 10 bits/item. A 10-billion-item set takes **~12 GB at 1%**, vs. ~800 GB for the exact set.
- **HyperLogLog:** Redis uses **~12 KB** (16,384 × 6-bit registers) for a **0.81%** standard error at counts into the billions. Error scales as **1.04/√m** [web: redis.io]. The size is fixed and does not grow with the data.
- **Count-Min sketch:** width `w = ⌈e/ε⌉`, depth `d = ⌈ln(1/δ)⌉`; error `≤ ε·N` with probability `1−δ`. A `2048 × 5` grid of 32-bit counters ≈ **40 KB** and never grows with the number of keys.
- **t-digest:** typically a **few KB** of centroids (compression parameter ~100–200) for sub-percent quantile error, sharpest at p99/p999.
- **The shared win:** HyperLogLog, Count-Min, and t-digest use **a small amount of memory that you choose up front**. A Bloom filter still grows with the items, but at ~10 bits each. That's why they show up wherever you *count, deduplicate, or rank a firehose*.

---

## 🏭 In production

**Bloom filters** are everywhere a lookup costs far more than a few bits.

- [LSM engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) (Cassandra, RocksDB, HBase) keep a Bloom filter per SSTable. A point read skips files that can't hold the key, which turns *"read from disk to discover the key is absent"* into an in-memory *"no"* <abbr title="[DDIA2 p. 122]">[i]</abbr>.
- [CDNs and caches](/synapse/system-design-from-first-principles/building-blocks/caching) use them against **cache penetration**, where requests for keys that don't exist go straight past the cache to the database. A filter of *"keys that exist"* rejects those requests early.
- Google Chrome's Safe Browsing historically checked URLs against a local Bloom filter of known-malicious sites, and called the server only on a *"probably."*
- The [web crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler) can use one to avoid crawling a URL twice, with the crucial caveat below.

**HyperLogLog** backs approximate distinct counts in Redis (`PFADD`/`PFCOUNT`), Presto/Trino (`approx_distinct`), Redshift/BigQuery (`APPROX_COUNT_DISTINCT`), and many analytics products. *"Unique users per campaign per hour"* in the [ad-click aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator) is a textbook fit. You merge per-shard HyperLogLogs into a campaign total for a few kilobytes of memory.

**Count-Min sketch** drives heavy-hitter workloads: the top talkers in network and DDoS monitoring, trending topics in large feeds, frequency capping in ad serving, and frequency estimates inside database query planners.

**t-digest** is the quiet workhorse of [observability](/synapse/system-design-from-first-principles/production-engineering/observability). Elasticsearch percentile aggregations use it, and many metrics pipelines that report p99/p999 use it or HDR-histograms. Each node keeps a few KB, and a reducer merges them into a fleet-wide tail latency. Shipping every raw sample to one place to sort isn't realistic at those volumes.

### 🛠️ Hands-on: run the sketches

A runnable set of these sketches lives at `_proof-of-concepts/04-building-blocks/11-probabilistic-data-structures/` in the repo root. It's pure Python and uses only the standard library: a `BloomFilter` (double-hashed bit array), a `HyperLogLog` (14-bit precision, linear-counting correction), and a `CountMinSketch`.

```bash
cd _proof-of-concepts/04-building-blocks/11-probabilistic-data-structures
./run            # accuracy/memory + merge-across-shards demo
./run test       # mypy --strict + unit tests + demo
```

The demo puts numbers on the claims above:

- The Bloom filter holds 50k items in ~60 KB, with **zero** false negatives and a ~0.8% false-positive rate.
- HyperLogLog counts **1,000,000** distinct visitors within ~0.2% in a flat **16 KB**.
- Count-Min recovers the frequencies of heavy hitters from a noisy stream.

Then it shows merging. Four *simulated shards* each sketch a separate quarter of a 1.2M-event stream. Merging the four reproduces the whole-stream answer exactly (register maximum for HyperLogLog, cell-by-cell addition for Count-Min). The README explains what is simulated (the shards, as in-process objects) and what works as it does in production (the sketches and their merges).

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Using the wrong error direction.** The most dangerous mistake is using one of these structures where its error causes *silent* harm.

A Bloom filter's false positive says "seen" about something new. For a [web crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler) that skips URLs it has seen, that means a genuinely new page is **silently skipped**. You lose data, and no error alerts you. When a false "yes" is unacceptable, use the filter only as a *fast pre-check* backed by an exact lookup, or don't use it at all.

Always ask: *which way can this error lean, and is that direction safe here?*

</div>

Three more points separate a confident answer from a buzzword:

- **Reaching for the fancy structure when exact fits.** These structures earn their keep only when memory is the limit. If you have a few million distinct items, an exact hash set or an indexed `COUNT(DISTINCT)` is simpler and correct. Knowing *when the exact answer stops fitting* impresses more than naming HyperLogLog by reflex. (The [web crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler) reaches the same verdict: at that scale, the exact indexed lookup beats the Bloom filter.)
- **Forgetting that you can't list the items.** A Bloom filter can't list what's in it. Count-Min can't tell you *which* keys are heavy without a heap beside it. HyperLogLog gives a count, never the set. If the design later needs the actual members, a sketch was the wrong choice.
- **Deletes and Bloom filters.** A standard Bloom filter can't delete. If items expire (a sliding window, a TTL), you need a counting Bloom filter, a cuckoo filter, or a scheme that rebuilds the filter on a rotation.

Interviewers' favorite follow-up is *"what's the failure mode if the estimate is wrong?"* A strong answer names three things:

- **the direction:** false positive, over-count, or ±%;
- **the concrete consequence:** a skipped page, an inflated trend, or a slightly-off dashboard;
- **the mitigation:** an exact check behind it, sizing for the target error, or a structure whose error is harmless here.

---

## ✅ Check yourself

```quiz
{"prompt": "A Bloom filter answers test('/page-X') with 'probably present'. What can you correctly conclude?", "options": ["/page-X was definitely added before", "/page-X was probably added, but it may be a false positive — it might never have been added", "/page-X was definitely never added", "The filter is full and must be resized"], "answer": "/page-X was probably added, but it may be a false positive — it might never have been added"}
```

```quiz
{"prompt": "You need 'unique visitors today' for a site with hundreds of millions of users, sliced by country, and you want to merge per-shard results into a global total cheaply. Which structure fits best?", "options": ["A Bloom filter of user IDs", "A Count-Min sketch keyed by user ID", "HyperLogLog — fixed ~12 KB, ~0.8% error, and mergeable across shards by per-register max", "An exact COUNT(DISTINCT) per shard, summed"], "answer": "HyperLogLog — fixed ~12 KB, ~0.8% error, and mergeable across shards by per-register max"}
```

```quiz
{"prompt": "A Count-Min sketch reports that key '/hot' has been seen 5,000 times. What is the relationship between this estimate and the true count?", "options": ["It may be higher or lower than the true count by a bounded amount", "It is exactly the true count", "It is never less than the true count, and overshoots by a bounded amount due to collisions", "It is never more than the true count, and undershoots due to collisions"], "answer": "It is never less than the true count, and overshoots by a bounded amount due to collisions"}
```

```quiz
{"prompt": "Why does a t-digest keep small centroids near p99/p999 but larger ones near the median?", "options": ["The median is stored exactly and the tails are approximated", "Tail percentiles need high precision (they describe worst-case user experience), while a few positions of slack around the median don't matter", "Centroids near the median are cheaper to compute", "It reduces the total number of centroids to exactly 100"], "answer": "Tail percentiles need high precision (they describe worst-case user experience), while a few positions of slack around the median don't matter"}
```

<details>
<summary>You're deduping URLs in a web crawler with a Bloom filter to save memory. Your product manager asks, "could this cause us to miss pages?" What's the honest answer, and how would you make the design safe?</summary>

Yes. A Bloom filter never produces a false negative, but it *can* produce a **false positive**: it can say "probably seen" about a URL you've never crawled. In a crawler, "seen" means "skip." So a false positive means a **genuinely new page is silently dropped**, with no error raised.

You have two ways to make it safe:

1. **Use the filter as a fast pre-check.** On a "probably seen" hit, confirm against an exact store (the indexed URL table) before you skip. The filter then saves you the exact lookup only on the common "definitely new" path.
2. **Skip the filter and use the exact indexed lookup outright**, if you can afford it at your scale. That's often the more practical choice when quiet loss is unacceptable.

</details>

<details>
<summary>An interviewer says: "Count the number of distinct search queries per hour, and also show me the top 10 most frequent queries." Can one structure do both? What do you actually reach for?</summary>

No single sketch does both, because they answer different questions.

- **Distinct count ⇒ HyperLogLog.** It tells you how many different queries there were, in a fixed ~12 KB, and it merges across shards.
- **Top 10 most frequent ⇒ Count-Min sketch + a top-K min-heap.** You estimate each query's count as it streams past and keep the K highest in a small heap. The sketch alone can't list the heavy hitters.

They run side by side over the same stream, and every query updates both.

There are two common wrong answers. One tries to get frequencies out of a HyperLogLog, which only counts distinct values. The other tries to get the *list* of heavy hitters from a bare Count-Min, which answers "how often is *this* key," not "which keys are hot."

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Probabilistic data structures](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/04-building-blocks/11-probabilistic-data-structures)
builds a Bloom filter, HyperLogLog and Count-Min sketch from scratch. It measures the real trade
between accuracy and memory, and merges sketches across shards. From
`_proof-of-concepts/04-building-blocks/11-probabilistic-data-structures/`, run `./run`.

**Study real implementations.**

- [RedisBloom](https://github.com/RedisBloom/RedisBloom) — production Bloom, Cuckoo, Count-Min, Top-K
  and t-digest as Redis commands; the same structures this POC builds, hardened.
- [Apache DataSketches](https://github.com/apache/datasketches-java) — the rigorous, mergeable
  streaming-sketch library (quantiles, distinct counts, frequent items) with error bounds you can cite.
- [Redis](https://github.com/redis/redis) — has HyperLogLog built in (`PFADD`/`PFCOUNT`); read that
  implementation to see the register/bias-correction machinery in a widely deployed system.

---

## 📚 Sources

- DDIA2 ch. 4 pp. 122–123 (Bloom filters: mechanism, one-sided error, ~10 bits/item ≈ 1% FP), p. 129 (Bloom filters cut LSM point-read I/O) · [web: Flajolet, Fusy, Gandouet, Meunier, *"HyperLogLog: the analysis of a near-optimal cardinality estimation algorithm"*, 2007] · [web: redis.io — HyperLogLog (~12 KB, 0.81% error)] · [web: Cormode & Muthukrishnan, *"An Improved Data Stream Summary: The Count-Min Sketch and its Applications"*, 2005] · [web: Dunning & Ertl, *"Computing Extremely Accurate Quantiles Using t-Digests"*, 2019] · [web: Fan, Andersen, Kaminsky, Mitzenmacher, *"Cuckoo Filter: Practically Better Than Bloom"*, CoNEXT 2014]
