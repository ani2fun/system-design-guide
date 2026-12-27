---
title: "Storage Engines"
summary: "What actually happens when a database stores a byte — the two great families, LSM-trees and B-trees, and the amplification trade-offs that decide which one fits your workload."
essential: true
---

# 💾 Storage Engines

> **Prerequisites:** [Data Models](/synapse/system-design-from-first-principles/data-foundations/data-models) | **You'll be able to:** explain from first principles how log-structured (LSM) and page-oriented (B-tree) engines physically store and retrieve a record; trace the write and read paths through memtables, SSTables, compaction, and Bloom filters versus pages, splits, and a WAL; and reason about write, read, and space amplification well enough to pick the right engine for a given workload and defend it.

---

## 🤷 Why Bother?

**Here is a database you can build in two lines of shell.**

To store a key, append `key,value` to a text file. To read a key, `grep` the file and take the *last* line that matches, because the newest write wins <abbr title="(p. 115)">[i]</abbr>. It works. It is genuinely durable, because the data is on disk, and writes are as fast as your disk can append.

**Then you put a million keys in it, and a read has to scan the entire file.**

The cost is `O(n)`: it doubles every time the data doubles <abbr title="(p. 116)">[i]</abbr>. So you add an index, which is an extra structure derived from the data that lets you find a record without scanning everything.

The moment you do, you've made a trade that never goes away. **A well-chosen index speeds up reads, but every index consumes disk space and slows down writes**, because each write now has to update the index too <abbr title="(p. 117)">[i]</abbr>. You can't escape by saying *"just index everything."* That is why databases make *you* declare indexes, based on what you know about your queries.

**One tension splits the entire world of storage engines into two families: reads want structure, and writes want to be left alone.**

- **Log-structured** engines say: *never modify data in place; only ever append, and clean up later.* This **log-structured** approach powers Cassandra, RocksDB, ScyllaDB, and HBase.
- **Page-oriented** engines say: *keep data in a fixed, navigable structure on disk, and overwrite it carefully in place.* This **page-oriented** approach is the **B-tree**. It is the standard index in almost every relational database, PostgreSQL and MySQL's InnoDB included <abbr title="(pp. 121, 125–126)">[i]</abbr>.

Every database conversation eventually reaches this fork in the road. Learn these two mechanisms well, and the rest of the database world (replication, transactions, tuning) has something solid to stand on.

---

## 📒 Intuition first

Picture two ways of keeping a growing address book.

**The B-tree way is the paper address book.**

It has a fixed structure: tabbed sections A–Z, each a page. To find *"Nguyen"* you flip to the N tab, with no scanning from the front. To *add* someone, you find their page and write them in place.

Looking things up is fast, because the structure is easy to navigate. Adding is fiddly. When a page fills up, you have to physically split it into two and update the tab index. You are also always modifying the book *in place*. If someone knocks it out of your hands in the middle of an edit (a crash), you can be left with a half-written page and a corrupted index.

**The LSM way is a running notebook plus a nightly re-copy.**

You never hunt for the right page. You scribble every change on the next blank line, whether it's an add, an update, or a delete: *"Nguyen, new number,"* *"Delete Smith."* Writing is trivially fast, because you only ever append.

The cost shows up later, in reads and in housekeeping:

- **Reads.** To look someone up, you check your most recent notes first, then older notebooks, because a newer note overrides an older one.
- **Housekeeping.** Periodically, say each night, you recopy everything into a fresh, tidy, alphabetized notebook. You keep only the latest version of each contact, and you leave out the ones marked *"delete."*

That nightly recopy is **compaction**. It's the price the log-structured family pays to keep reads from getting slower forever.

**Notice the symmetry.**

- The B-tree does its work at write time. It keeps the structure sorted *now* to make reads cheap and predictable.
- The LSM puts the work off. It makes writes trivial *now* and pays later, in reads and background compaction.

> Neither is free; they just put the bill in different places. The rest of this lesson is about reading that bill precisely.

---

## ⚙️ How it works

### 📝 Family 1 — Log-structured storage (LSM-trees)

Start from the two-line shell database. It has three real problems:

- overwritten keys keep their space forever;
- a lookup is `O(n)`;
- a crash can leave it in a mess.

The log-structured merge-tree (**LSM-tree**, published under that name in 1996) fixes all three <abbr title="(p. 121)">[i]</abbr>. Here is the machinery.

**The SSTable.**

Instead of one ever-growing log in arbitrary order, we write **SSTables**, or Sorted String Tables. These are immutable files of key-value pairs, *sorted by key*, with each key appearing at most once <abbr title="(p. 119)">[i]</abbr>. Sorting buys two things.

**Cheap merging.** To merge two sorted files, you walk through both and always take the smaller key next. It's like combining two alphabetized stacks of paper.

**A smaller index.** You no longer need an in-memory index entry for *every* key. You can keep a **sparse index**, which holds only the first key of every few-kilobyte block. Suppose you want the key `handiwork` <abbr title="(p. 119)">[i]</abbr>:

1. Binary-search the sparse index for the closest indexed key before it (`handbag`).
2. Jump to that spot in the file.
3. Scan the one small block up to the next indexed key (`handsome`).

This works like the guide words at the top of a dictionary page. They don't list every word, but they get you to the right page, and scanning one page is quick. A block of a few KB scans in microseconds. You can also compress each block before writing, which saves disk space and I/O bandwidth for a little CPU <abbr title="(p. 119)">[i]</abbr>.

**The memtable and the write path.**

Writes arrive in random key order, but SSTables must be sorted, so we buffer:

1. Incoming writes go into an in-memory ordered structure (a red-black tree, skip list, or trie) called the **memtable**. It keeps them sorted as they arrive.
2. When the memtable grows past a threshold, typically a few megabytes, the engine flushes it to disk in one sequential pass as a new immutable SSTable.
3. Meanwhile, a fresh memtable takes over new writes <abbr title="(p. 120)">[i]</abbr>.

The memtable lives in RAM, so a crash would lose it. To prevent that, the engine *first* appends every write to a separate log on disk, called a write-ahead log. That log doesn't need to be sorted, and the engine simply discards it once the matching memtable has been flushed <abbr title="(p. 120)">[i]</abbr>.

Here is that write path, built up in three steps: memory, then the flush, then the background merge that keeps it all from bloating:

```d2
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

title: |md
  # Step 1 — the write lands in memory (durably)
| {near: top-center}

writer: "Client write\nSET dog=3" {class: client}

wal: "① Write-ahead log (on disk)\nappend-only, unsorted\ndog=3" {class: async}

memtable: "② Memtable (in RAM)\nsorted by key\ncat=1  dog=3  emu=7" {class: svc}

disk: "SSTables on disk\n(none yet)" {class: data}

writer -> wal: "append first\n(survives a crash)"
writer -> memtable: "then insert\n(kept sorted)"
memtable -> disk: "not yet —\nstill filling" {style.stroke-dash: 4}
```

```d2
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

title: |md
  # Step 2 — the memtable fills, then flushes to an SSTable
| {near: top-center}

writer: "Client write\nSET fox=9" {class: client}

wal: "① Write-ahead log\ndog=3 ... fox=9\n(WAL segment discarded\nafter flush)" {class: async}

memtable: "② Memtable full (~few MB)\nfrozen, a fresh one\ntakes new writes" {class: svc}

sst1: "③ SSTable-1 (immutable)\nsorted, one entry per key\ncat=1  dog=3  emu=7  fox=9\n+ sparse index + Bloom filter" {class: data}

disk: "Older SSTables\n(previous flushes)" {class: data}

writer -> wal: "append"
writer -> memtable: "insert"
memtable -> sst1: "③ flush:\nwrite sorted, once,\nsequentially"
sst1 -> disk: "joins the newest\non-disk level (L0)"
```

```d2
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

title: |md
  # Step 3 — compaction merges levels and reclaims space
| {near: top-center}

l0: "L0 — recent flushes\nSSTable-A: dog=3  emu=7\nSSTable-B: dog=8  emu=DEL" {class: data}

compactor: "Compaction\n(background merge-sort)\nkeep newest value per key\ndrop overwrites + tombstones" {class: svc}

l1: "L1 — merged, larger, sorted\ncat=1  dog=8  fox=9\n(emu deleted; dog=3 gone)" {class: data}

l0 -> compactor: "read overlapping\nSSTables in parallel"
compactor -> l1: "write one\nnew immutable file"
l0 -> l0: "old inputs deleted\nafter merge completes" {style.stroke-dash: 4}
```

**Deletion by tombstone.**

You can't delete a record from an immutable file. So a delete is itself a write: you append a special marker called a **tombstone** to the log <abbr title="(p. 121)">[i]</abbr>.

During compaction, the merge sees the tombstone and discards every older value for that key. Once the tombstone has worked its way to the oldest segment, the engine can finally drop it too <abbr title="(p. 121)">[i]</abbr>. So *"delete"* in an LSM engine really means *"write a note that says deleted, and forget the data later."* That has sharp consequences, and we'll return to them.

**Compaction, and the read path.**

Left alone, flushes would pile up thousands of SSTables, and every read would consult all of them.

**Compaction** is the background process that merge-sorts segments together (DDIA's Fig. 4-3). It keeps only the most recent value per key and discards overwritten and deleted values <abbr title="(p. 120)">[i]</abbr>. It's the nightly recopy from our intuition.

A **read** checks the memtable first, then the newest on-disk segment, then progressively older ones. It stops when it finds the key or runs out of segments <abbr title="(p. 120)">[i]</abbr>. Running out is the expensive case: a key that *doesn't exist* forces a check of every segment.

**The Bloom filter.**

A **Bloom filter** fixes that expensive case. It is a small, probabilistic membership test kept per segment <abbr title="(p. 122)">[i]</abbr>. When the engine stores a key, it hashes the key to several positions in an array of bits and sets those bits to 1. To test a key, it hashes the key the same way and looks at those positions <abbr title="(pp. 122–123)">[i]</abbr>:

- **If *any* bit is 0,** the key is *definitely absent*, so the engine skips that SSTable entirely.
- **If all bits are 1,** the key is *probably present*. The filter can be wrong here at a rate you can tune (a false positive), but it never misses a key that is there (no false negatives).

Think of a doorman who remembers faces imperfectly. *"I've never seen that person"* is always true. *"They look familiar"* is worth checking.

This is what lets an LSM engine answer *"no such key"* fast. It's why Cassandra uses a Bloom filter to work out which SSTables might hold the data before touching disk at all.

**Compaction strategies.** How you schedule those merges is a real tuning choice, with two main families <abbr title="(p. 124)">[i]</abbr>:

- **Size-tiered:** merge newer, smaller SSTables into older, larger ones as they accumulate. This is simple and absorbs high write throughput well. But several overlapping tiers can hold copies of the same key, which costs extra reading and space.
- **Leveled:** organize fixed-size SSTables into levels L0, L1, L2, and so on. Within each level beyond L0, every file covers its own key range with no overlap, and each level holds roughly an order of magnitude more data than the one above. Compaction is more incremental, uses less spare disk space, and gives better read performance. The cost is more compaction work.

RocksDB and modern Cassandra let you choose per table. Your choice directly trades writes, reads, and space against each other, which is exactly the amplification story in *Trade-offs*.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The one idea to keep.** Everything in the LSM family follows from a single decision: *never modify a file in place — only append immutable segments and merge them later.* Immutability gives you three things <abbr title="(pp. 121–122, 132)">[i]</abbr>:

- writes are sequential;
- crash recovery is trivial: delete the half-written SSTable and restart;
- point-in-time snapshots are nearly free: just remember which segment files existed.

</div>

### 📖 Family 2 — Page-oriented storage (B-trees)

The B-tree was introduced in 1970 and called *"ubiquitous"* within a decade. It takes the opposite stance <abbr title="(pp. 125–126)">[i]</abbr>.

Like SSTables, it keeps keys sorted, so it supports both point lookups (find one key) and range queries (find everything between two keys). But it never appends and merges. Instead it breaks the database into fixed-size **pages** and may **overwrite a page in place** <abbr title="(p. 125)">[i]</abbr>. Pages are traditionally 4 KiB; PostgreSQL uses 8 KiB, and MySQL uses 16 KiB.

**The structure and the lookup.**

Pages refer to each other by page number, which acts as a disk pointer: page number × page size gives the byte offset. Together they form a tree of pages <abbr title="(p. 126)">[i]</abbr>.

Every lookup starts at the single **root page**, whose entries carry key ranges and child pointers. You pick the child whose range contains your key, follow it down, and repeat until you reach a **leaf page**. The leaf holds the value itself, or a reference to where the value is stored <abbr title="(p. 126)">[i]</abbr>. It's like finding a room in a large building: the lobby sign sends you to a floor, the floor sign to a corridor, and the corridor sign to a door.

**Why the tree stays shallow.**

The number of child references packed into one page is called the **branching factor**, and it is typically several hundred <abbr title="(p. 126)">[i]</abbr>. A high branching factor means a shallow tree.

Depth is `O(log n)`, so most databases fit in a three- or four-level tree. A four-level tree of 4 KiB pages with branching factor 500 can address up to **250 TB** <abbr title="(p. 127)">[i]</abbr>.

A lookup touches only about one page per level. That's a handful of page reads for a quarter-petabyte of data.

**Insertion and the page split.**

To add a key, you walk to the leaf page where it belongs and write it in. If the page still has room, you're done.

If the page is full, it must **split** into two half-full pages, and the parent page is updated to reference both <abbr title="(Fig. 4-6, pp. 126–127)">[i]</abbr>.

A split can cascade upward. If the parent is also full, it splits too. If the split reaches the root, a new root is created above it, which is how the tree grows a level and stays balanced.

(Deletion is the more complex mirror image, because it may *merge* pages that are too empty.)

```mermaid
flowchart TB
    subgraph before["Before: leaf page for keys 330–350 is full"]
        R1["Root / interior page<br/>…| ptr≥330 |…"]:::data
        L1["Leaf page (full)<br/>331 333 337 340 350"]:::data
        R1 --> L1
    end

    subgraph after["After: insert 336 splits the leaf on 337"]
        R2["Interior page updated<br/>…| ptr≥330 | 337 | ptr≥337 |…"]:::data
        LA["Leaf (half)<br/>331 333 336"]:::data
        LB["Leaf (half)<br/>337 340 350"]:::data
        R2 -->|"keys < 337"| LA
        R2 -->|"keys ≥ 337"| LB
    end

    before -.->|"page split:<br/>one full page becomes two<br/>half-full, parent gains a key"| after

    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
```

**Why in-place is dangerous, and the WAL.**

This catch shapes everything about B-tree reliability. A split overwrites *several* pages: the full page, its new sibling, and the parent. If the machine crashes partway through, you can end up with orphaned pages and a corrupted tree.

Some hardware can't write a full page atomically, either. It can leave a **torn page**, half old and half new <abbr title="(p. 128)">[i]</abbr>.

The whole scheme assumes each page's location stays fixed and valid. That makes a partial write catastrophic in a way it never is for append-only logs.

**The standard defense is a write-ahead log (WAL)**, also called a redo log. It's an append-only file where the engine records *every* modification *before* applying it to the tree pages <abbr title="(p. 128)">[i]</abbr>. It's like writing down a recipe change before you touch the pot. If you're interrupted, the note tells you exactly what you were doing.

After a crash, the engine replays the WAL to restore the tree to a consistent state. (Filesystems do the same thing and call it journaling.) For performance, the engine buffers modified pages in memory and writes them back later. So a change is durable exactly when it is safely in the WAL and flushed to disk with `fsync` <abbr title="(p. 128)">[i]</abbr>.

This is exactly PostgreSQL's write path:

1. It writes a change to the Write-Ahead Log (WAL) on disk. At that point the transaction is considered durable.
2. The modified pages wait in the shared buffer cache, marked *"dirty."*
3. A background writer flushes them to the data files later.

**Two consequences are worth noting.**

- **Double writing.** The B-tree writes every piece of data **at least twice**, once to the WAL and once to the tree page. It often writes a whole page even for a few changed bytes <abbr title="(pp. 130–131)">[i]</abbr>.
- **Not every B-tree engine uses a WAL.** LMDB uses *copy-on-write* instead. It writes a modified page to a new location and points a fresh version of the parent at it. That also gives it a clean mechanism for concurrency and snapshots <abbr title="(p. 128)">[i]</abbr>.

---

## ⚖️ Trade-offs

DDIA gives the rule of thumb directly: **"LSM-trees are better suited for write-heavy applications, whereas B-trees are faster for reads"** <abbr title="(p. 129)">[i]</abbr>.

But a senior answer explains *why*. The *"why"* is three distinct kinds of **amplification**, which are the ways one logical operation turns into more physical work.

| Dimension | LSM-tree (log-structured) | B-tree (page-oriented) |
| --- | --- | --- |
| On-disk mutation | Append immutable segments; never modify in place | Overwrite fixed-size pages in place |
| Write pattern to disk | **Sequential** (whole segment files at once) | **Random** (scattered individual pages) |
| **Write amplification** | Lower: no full-page writes, and SSTables compress; but re-written repeatedly across compaction levels | Higher: WAL + page, and a whole page rewritten for a few bytes (≥2× minimum) |
| **Read amplification** | Higher: may consult memtable + several SSTables; Bloom filters cut disk I/O for point reads | Lower: ~one page per level, fast and predictable |
| **Space amplification** | Lower: compaction rewrites files, compression shrinks them; but multiple copies exist until compacted | Higher: pages fragment over time (stranded free space needs a vacuum) |
| Range queries | Must scan/merge all segments; Bloom filters *don't help* | Fast: walk the sorted tree; leaves often linked |
| Crash recovery | Delete the unfinished SSTable and restart | Replay the WAL to restore consistency |
| Snapshots | Cheap (immutable segments never change) | Harder (in-place overwrite) |
| Latency profile | Risk of spikes if compaction falls behind writes → backpressure | More uniform and predictable |
| Best fit | Write-heavy: ingestion, time-series, event logs | Read-heavy, range-heavy, strong-consistency OLTP |

**Write amplification**

This has a precise definition: *bytes actually written to disk ÷ bytes a plain append-only log would have written* <abbr title="(p. 131)">[i]</abbr>.

- **The LSM engine** writes a value to the WAL, again when the memtable flushes, and yet again on every compaction that touches it. Over its life, it is written many times.
- **The B-tree** writes each item at least twice (WAL + page) and may write a full 4–16 KiB page to change a few bytes.

For typical workloads, LSM-trees have *lower* write amplification overall, because they avoid full-page writes and compress their SSTables. Lower write amplification means more useful writes per second within a fixed disk bandwidth <abbr title="(p. 131)">[i]</abbr>.

**Sequential versus random writes**

This is why write amplification matters on real hardware. B-trees scatter small, random page writes across the disk. LSM engines write whole segment files, far larger than a page, sequentially <abbr title="(pp. 129–130)">[i]</abbr>.

Disks strongly favor sequential writing. The effect is dramatic for HDDs, but it holds for SSDs too. Flash reads and writes a ~4 KiB page, but it *erases* a ~512 KiB block. So random writes force more garbage collection inside the drive and wear it out faster than sequential writes <abbr title="(p. 130)">[i]</abbr>.

On the same hardware, the LSM engine can generally sustain a higher write throughput.

**Read amplification** cuts the other way.

- **A B-tree lookup** reads about one page per level, which is a small and predictable number of I/Os.
- **An LSM point lookup** may have to check the memtable and several SSTables. Bloom filters rescue it by skipping segments that can't contain the key.
- **An LSM range query gets no help from Bloom filters.** The engine must scan and merge every segment in parallel, so ranges cost noticeably more than point queries <abbr title="(p. 129)">[i]</abbr>.

**Space amplification** favors LSM on average, but with a twist.

- **B-trees fragment.** Pages get freed in the middle of the file, which strands space and requires a background vacuum. PostgreSQL's `VACUUM` is exactly this <abbr title="(p. 131)">[i]</abbr>.
- **LSM engines fragment less.** Compaction continuously rewrites files, and compression shrinks them. But for a while, the same key can exist in several segments that haven't been compacted yet. So space usage is lower on average, yet spikier.

The honest summary is that the rule of thumb is real, but benchmarks depend heavily on the workload. The choice isn't strictly either/or, because engines increasingly blend both ideas <abbr title="(pp. 128–129)">[i]</abbr>.

---

## 🔢 Numbers that matter

Every figure in this table is page-cited to DDIA ch. 4. Treat them as orders of magnitude, not guarantees.

| Quantity | Value | Why it matters | Source |
| --- | --- | --- | --- |
| Naive log lookup | `O(n)` | Full scan per read → forces an index | p. 116 |
| Memtable flush threshold | ~a few MB | When the in-memory buffer becomes an SSTable | p. 120 |
| SSTable block size | ~a few KiB | Granularity of the sparse index and compression | p. 119 |
| Bloom filter space | ~10 bits/key → ~1% false positives; +5 bits/key → ~10× fewer | Tunes the "is this key here?" test | p. 123 |
| B-tree page size | 4 KiB traditional; PostgreSQL 8 KiB; MySQL 16 KiB | The unit of in-place overwrite | p. 125 |
| B-tree branching factor | typically several hundred | High fan-out → shallow tree | p. 126 |
| B-tree depth | `O(log n)`; usually 3–4 levels | ~one page read per level on lookup | p. 127 |
| B-tree capacity | up to 250 TB | 4 levels, 4 KiB pages, branching factor 500 | p. 127 |
| B-tree minimum writes | ≥ 2× per item | WAL + tree page (write amplification floor) | pp. 130–131 |
| SSD page vs. erase block | ~4 KiB read/write page; ~512 KiB erase block | Why sequential writes beat random on flash | p. 130 |

For the engine-level throughput you'd actually quote in an interview, here is a reasonable reference point for a *B-tree* OLTP engine on decent hardware:

- roughly ~5,000 simple inserts/sec/core;
- roughly ~1,000–2,000 updates-with-index/sec/core.

The main limits are WAL disk I/O and the number of indexes each write must update. Teams choose the write-optimized LSM engine (Cassandra) precisely when those per-node write ceilings become the bottleneck. Cross-check the shared figures against [Estimation and Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).

---

## 🏭 In production

**RocksDB and LevelDB** are the classic embeddable LSM engines. They are libraries you link into your process, rather than a server you talk to over a socket <abbr title="(p. 125)">[i]</abbr>.

RocksDB sits underneath a remarkable amount of infrastructure, including Kafka Streams state stores. CockroachDB also ran on it until version 20.2, when it switched by default to Pebble, its own RocksDB-inspired engine [web: Cockroach Labs — Introducing Pebble].

RocksDB is also where you'll actually meet the tuning options from this lesson:

- choosing size-tiered vs. leveled compaction;
- sizing memtables and Bloom filters;
- applying **backpressure**. RocksDB deliberately throttles writes when the memtable fills faster than compaction can drain it. It accepts a latency spike now so that it doesn't fall permanently behind <abbr title="(p. 129)">[i]</abbr>.

**Cassandra (and ScyllaDB)** put the LSM model at cluster scale. Cassandra's storage engine is a textbook LSM with three parts:

- a **commit log**, which is its write-ahead log for durability;
- a **memtable**, sorted by primary key;
- immutable **SSTables** on disk.

**Writes** hit the commit log, then the memtable. The memtable flushes to an SSTable on a size or time threshold, and Cassandra then discards the matching commit-log entries. **Reads** check the memtable, use a Bloom filter to narrow down which SSTables to touch, and read from newest to oldest. **Compaction** consolidates SSTables and drops tombstoned rows.

This is why Cassandra is the go-to pick for **write-heavy, high-ingest** workloads: message stores, time-series, activity feeds. That's where its per-node write throughput and horizontal scalability shine. It explicitly gives up JOINs and ad-hoc queries to get there. **HBase** and Google's **Bigtable** (which coined *"SSTable"* and *"memtable"*) come from the same lineage <abbr title="(p. 121)">[i]</abbr>.

**PostgreSQL and MySQL/InnoDB** are the leading B-tree examples.

Every default primary-key index in either is a B-tree, made crash-safe by the WAL exactly as described above <abbr title="(p. 125)">[i]</abbr>. That buys predictable reads and strong range-query performance. It's what makes PostgreSQL the sensible default for relational OLTP where consistency matters.

It also explains what Postgres operators spend their time talking about: WAL disk I/O, the buffer-cache hit rate, and `VACUUM` reclaiming the space that updates and deletes leave behind.

**Object storage as the disk.**

A newer production pattern drops the assumption that SSTables live on local disk. SSTables are immutable, so they sit naturally in object storage (S3). That separates storage from compute and lets each scale independently. SlateDB and Delta Lake take this approach <abbr title="(p. 122)">[i]</abbr>.

The same immutability that makes crash recovery trivial also makes this cloud-native storage practical. The log-structured idea is aging remarkably well.

### 🛠️ Hands-on: build the LSM

A runnable **toy LSM engine** lives at `_proof-of-concepts/02-data-foundations/02-storage-engines/` in the repo root. It's ~200 lines of pure Python with no external services: a `Memtable`, immutable `SSTable`s (each with a Bloom filter and sparse index), a `Compactor`, and the `LsmEngine` that ties them together.

```bash
cd _proof-of-concepts/02-data-foundations/02-storage-engines
./run            # the demonstration
./run test       # mypy --strict + unit tests + demo
```

The demo makes every idea in this lesson concrete:

- Writes buffer in the memtable and flush to `segment-*.dat` files at a threshold.
- A key that you overwrite repeatedly physically exists in *five* segments (write amplification), while a read returns the newest.
- For an absent key, each segment's Bloom filter answers the `get` *without a scan*.
- A delete writes a tombstone.
- Compaction merges eight segments into one, which reclaims the space that overwrites and deletes had cost.

Watch the segment files appear and then collapse.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **"LSM is always faster for writes, so it's always the better choice."** This is the single most common oversimplification, and it's wrong on both halves.

- **Write *throughput* is not write *latency*.** On the same hardware, throughput usually does favor LSM (sequential writes, lower write amplification). But latency can be **worse and spikier**. When writes outrun compaction, the memtable backs up and the engine applies backpressure, stalling reads and writes until it catches up <abbr title="(p. 129)">[i]</abbr>.
- **"Faster for writes" says nothing about reads.** B-trees are more predictable there, and range queries are cheaper because Bloom filters don't help ranges <abbr title="(p. 129)">[i]</abbr>.

The correct interview answer names the workload first (read/write ratio, point vs. range, latency-sensitivity) and *then* picks. "Write-heavy" earns LSM. "Read-heavy with range scans and strong consistency" earns a B-tree.

</div>

Interviewers probe three more traps:

- **"Deletes free space immediately."** In an LSM engine, a delete is a *tombstone*: a write, not an erasure. The old data physically persists, potentially across higher compaction levels, until the tombstone works through every level <abbr title="(pp. 121, 132)">[i]</abbr>. That's a genuine problem for data-protection compliance, because a *"deleted"* record can linger. It's also why an LSM store can *grow* while you delete, under a workload with many deletes or overwrites. This is the classic *"why is disk usage climbing when we're deleting rows?"* incident.
- **Confusing the WAL with the LSM log.** Both are append-only logs, and both provide durability, but they serve different roles. The B-tree's WAL is a *recovery* log: the engine replays it after a crash to fix the in-place tree, then truncates it. The LSM's segments *are the database itself*, merged forever by compaction. Cassandra has both. Its commit log is a WAL in the B-tree sense (durability for the memtable), and its SSTables are the LSM store.
- **Assuming a B-tree writes only what you changed.** It writes at least twice (WAL + page), and often a full page for a few bytes. That amplification makes very high write rates expensive on a B-tree and pushes you toward an LSM engine or sharding <abbr title="(pp. 130–131)">[i]</abbr>.

---

## ✅ Check yourself

```quiz
{"prompt": "You point-read a key that does NOT exist in a RocksDB (LSM) store with many SSTables and a Bloom filter per segment. What most likely happens on disk?", "options": ["Every SSTable is read from disk in full before concluding the key is absent", "The Bloom filters let the engine skip nearly all SSTables, so little or no disk I/O occurs", "The B-tree root page is consulted to rule out the key", "Compaction is triggered synchronously to resolve the missing key"], "answer": "The Bloom filters let the engine skip nearly all SSTables, so little or no disk I/O occurs"}
```

```quiz
{"prompt": "A workload issues a huge, sustained burst of writes to an LSM engine — far faster than compaction can merge segments. Predict the behavior.", "options": ["Write latency stays flat; LSM writes are always O(1)", "The memtable fills faster than it can drain, so the engine applies backpressure and read/write latency spikes", "The Bloom filter false-positive rate drops to zero", "The B-tree splits cascade to the root"], "answer": "The memtable fills faster than it can drain, so the engine applies backpressure and read/write latency spikes"}
```

```quiz
{"prompt": "You change a single 20-byte field in one row, repeatedly, in a B-tree engine using 8 KiB pages and a WAL. Roughly how does the physical write cost compare to the 20 bytes of logical change, and why?", "options": ["About 20 bytes, because B-trees write only the changed bytes", "Far more than 20 bytes: the change is written to the WAL AND a whole ~8 KiB page is rewritten — write amplification", "Less than 20 bytes, because the WAL compresses every write", "Exactly 40 bytes: 20 to the WAL and 20 to the page"], "answer": "Far more than 20 bytes: the change is written to the WAL AND a whole ~8 KiB page is rewritten — write amplification"}
```

```quiz
{"prompt": "Which single property of SSTables most directly explains why LSM crash recovery is simple, snapshots are cheap, AND writes are sequential?", "options": ["Their sparse index", "Their per-segment Bloom filter", "Their immutability — segments are never modified in place", "Their sort order by key"], "answer": "Their immutability — segments are never modified in place"}
```

<details>
<summary>Your team ingests 200k sensor readings/second, mostly recent-time-window reads, occasional deletes for GDPR. LSM or B-tree, and what's the one operational risk you'd call out?</summary>

**LSM (e.g. Cassandra/RocksDB).** The workload is write-heavy, with nearly sequential keys and rare range reads over recent data. That's exactly where LSM does best: sequential writes, low write amplification, and high per-node throughput.

**The operational risk to name is tombstones from the GDPR deletes.** Deleted readings persist until compaction moves the tombstone through every level. So disk usage can climb despite deletes, and tombstone-heavy partitions can slow reads.

**Mitigations** <abbr title="(pp. 121, 129, 132)">[i]</abbr>:

- Tune compaction (and TTLs) so tombstones are reclaimed promptly.
- Avoid deleting and then reinserting the same keys over and over.

</details>

<details>
<summary>Both an LSM engine and a B-tree engine use an append-only "log." Are they the same thing? Explain the difference in one or two sentences.</summary>

No. The B-tree's **write-ahead log** is a *recovery* mechanism: the engine appends every change there before the in-place page write, replays it after a crash, then truncates it, so the log is not the data. The LSM's **segments (SSTables)** *are* the database: durable, immutable, and merged forever by compaction.

Cassandra makes this concrete. Its commit log is a WAL (durability for the memtable), while its SSTables are the actual store <abbr title="(pp. 120, 128)">[i]</abbr>.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Toy LSM engine](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/02-data-foundations/02-storage-engines)
is a from-scratch log-structured merge tree in pure Python. Watch the write path, an overwrite, a
Bloom-filter skip, a delete tombstone, compaction and a scan happen step by step. From
`_proof-of-concepts/02-data-foundations/02-storage-engines/`, run `./run`.

**Study real implementations.**

- [LevelDB](https://github.com/google/leveldb) — Google's compact, readable LSM key-value store. It's
  the classic codebase to read *after* the toy, and it's small enough to follow end to end.
- [RocksDB](https://github.com/facebook/rocksdb) — the same design taken to production scale
  (leveled compaction, column families, tuning knobs); what the toy grows up into.
- [The Architecture of SQLite](https://www.sqlite.org/arch.html) — the other family: a B-tree engine
  laid out file by file, so you can compare update-in-place against the log-structured approach.

---

## 📚 Sources

DDIA2 ch. 4 pp. 115–132 (log-structured storage, SSTables, memtables, compaction, Bloom filters, B-trees, WAL, and the LSM-vs-B-tree comparison; specific figures cited inline). All numeric figures are DDIA ch. 4 page-cited in *Numbers that matter*; engine throughput figures are rule-of-thumb estimates flagged as such.

- [web: <a href="https://www.cockroachlabs.com/blog/pebble-rocksdb-kv-store/" target="_blank" rel="noopener noreferrer">Cockroach Labs — Introducing Pebble</a>] — CockroachDB's move from RocksDB to Pebble as the default engine in 20.2.
