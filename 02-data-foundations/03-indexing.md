---
title: "Indexing"
summary: "Why an index is a deliberately redundant, query-shaped copy of your data — and the write tax every one of them charges."
essential: true
---

# 🔖 Indexing

> **Prerequisites:** [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) | **You'll be able to:** decide which columns deserve an index and justify the write cost; read a composite index and predict which queries it can serve via the leftmost-prefix rule; explain to an interviewer what "we'll index `user_id, created_at`" actually buys and costs.

---

## 🤷 Why Bother?

**You have a `users` table with fifty million rows, and your login endpoint runs `SELECT * FROM users WHERE email = ?`.**

The email column is not the primary key. So the database does the only thing it can: it reads the table from the front and checks every row until it finds a match or reaches the end. That is a **full table scan**, and it costs O(n) in the number of rows.

With nothing cached, it might touch every page on disk. At fifty million rows, one login takes seconds. Ten thousand concurrent logins take the database down.

**Asking it to *"go faster"* doesn't help, because the slowness is structural.**

The rows sit on disk in insertion (or primary-key) order. That layout suits one access pattern: *find a row by primary key, or scan them all.* Any query that filters on a different column fights the layout. The table is a phone book sorted by account number, and you have been handed a name.

**You can't sort the table differently to fix it.** You get one primary order, and other queries want other orders.

So you keep a **second, redundant copy** of just enough data, arranged in exactly the shape this query needs: emails, sorted, each paired with a pointer back to its row. That copy is an **index**. DDIA states the mechanism precisely: *an index is an additional structure derived from the primary data; adding or removing one changes query performance but never the database's contents* <abbr title="[p. 116]">[i]</abbr>.

You trade disk space and write speed for read speed. You do it deliberately, and only where a real query pattern justifies it.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **Definition.** An *index* is a data structure, separate from the table, that maps the value of one or more columns to the location(s) of the matching rows. It is redundant by design: everything in it comes from the table, so you could drop it and rebuild it. Its only job is to let a query skip rows it would otherwise have to read.

</div>

---

## 📗 Intuition first

**Think about the back of a textbook.**

The book itself is ordered by chapter. That is the *"table,"* sorted the way the author wanted to present it. But you want every page that mentions *"deadlock,"* and reading all six hundred pages to find them is the full scan.

So the publisher builds a second, redundant structure: the index at the back. It lists terms *alphabetically*, which is a different order from the book, and each term points to the page numbers where it appears. You find *"deadlock"* in seconds, because that structure is sorted for the question you are asking. Each entry hands you a pointer (the page number) instead of the content itself.

Three properties of that index are the whole lesson in miniature:

- **Query-shaped.** It is sorted by *term*, not by page, because the question is *"where is this term?"* An index sorted by page number would be useless for that. The order is where the power comes from, and the index only helps queries that ask in that order.
- **Redundant, so it costs space.** The index adds pages, so the book gets heavier. In a database, an index is extra bytes on disk, sometimes nearly as large as the data it points to.
- **A tax on writes.** Add a paragraph mentioning *"deadlock"* on a new page, and you must update the index entry too, or it lies. In a database, *every* insert, update, and delete must also update *every* index covering an affected column. This is the single most underappreciated fact about indexes.

So the mental model is: **an index is a query-shaped, redundant, always-in-sync copy of a slice of your data.** You are not speeding up the table. You are building a separate structure for one purpose, and you pay to keep it truthful on every write.

> The question is never *"should I index?"* in the abstract. It is "does a real, frequent query justify the write tax and the space, on *this* column, in *this* order?"

---

## ⚙️ How it works

An index must answer two kinds of question fast:

- **Equality:** *"the row where column = X."*
- **Range:** *"all rows where column is between X and Y."*

The data structure you pick decides which it can do. Two families dominate.

### 🔢 Hash indexes: equality only, no order

**The simplest possible index is a hash map from the indexed value to the row's location.**

To look up `email = 'a@b.com'`, you hash the string, jump to the bucket, and follow the pointer. This is the on-disk cousin of the in-memory hash index that DDIA describes for log-structured storage. That one maps each key to the byte offset of its value, and a read needs no disk I/O at all if the data is already in the filesystem cache <abbr title="[p. 117]">[i]</abbr>.

The average lookup is O(1). Nothing is faster for *exact-match* queries.

**But a hash deliberately scatters similar keys into unrelated buckets.** That is what makes it uniform.

A coat check works this way. Your ticket number takes the attendant straight to your coat. But ask for *"all the coats from people named A to C"* and the numbers are no help at all.

So `email = 'a@b.com'` is instant, while `email > 'a@b.com'` or `ORDER BY email` is impossible, because the index has no notion of *"next."* Ranges, sorting, and prefix matches are all out.

That single limitation is why hash indexes are rare on disk. Even where a system offers them (PostgreSQL does), the default is a B-tree. As the PostgreSQL documentation itself notes, B-trees handle equality *almost* as fast as a hash while also serving ranges and sorts. A hash index solves a narrow problem you rarely have on its own.

### 🌲 B-tree indexes: the default, and why

Almost every relational database, and many non-relational ones, indexes with a **B-tree** (or its close variant, the B+ tree). DDIA calls it the standard index, already *"ubiquitous"* within a decade of its 1970 introduction <abbr title="[pp. 125–126]">[i]</abbr>. It earns that place because it does *both* jobs, equality and range, while staying friendly to disk.

**The structure.**

A B-tree keeps keys **sorted** and breaks the structure into fixed-size **pages** (PostgreSQL uses 8 KiB, MySQL's InnoDB 16 KiB) <abbr title="[p. 125]">[i]</abbr>. Each page holds many sorted keys and pointers to child pages. The number of children per page is called the **branching factor**, and it is typically several hundred <abbr title="[p. 126]">[i]</abbr>.

A lookup starts at the root page. At each step, it follows the one child pointer whose key range contains your target. It passes through internal pages down to a **leaf page**, which holds the value inline or a pointer to it <abbr title="[p. 126]">[i]</abbr>.

Each step multiplies the reachable rows by the branching factor, so the tree is shallow. It stays balanced at depth O(log n), and most databases fit in three or four levels. A four-level tree of 4 KiB pages with branching factor 500 can address up to **250 TB** <abbr title="[p. 127]">[i]</abbr>.

**That shallowness is the point.**

A lookup in a fifty-million-row table reads perhaps three or four pages instead of scanning millions.

Sorted keys help with ranges too. A range query (`created_at > '2024-01-01'`) walks to the first qualifying leaf and then scans *sideways* through sorted leaves. Many B-trees add sibling pointers between leaf pages for exactly this reason, so a range scan never has to climb back up to a parent <abbr title="[p. 128]">[i]</abbr>.

Equality, range, and `ORDER BY` (when the order matches the index) all come from the same sorted structure. That versatility, not raw speed on any one operation, is why the default answer to *"which index?"* in an interview is *"a B-tree."*

**The cost side is structural too.**

- **Page splits.** A B-tree updates **in place**. To insert into a full page, it performs a **page split** into two half-full pages and updates the parent, and that can cascade upward <abbr title="[pp. 126–127]">[i]</abbr>.
- **Double writes.** To survive a crash in the middle of a split, B-tree engines write every modification first to a **write-ahead log (WAL)**, an append-only file they replay on recovery. So a single logical write becomes *at least* two physical writes: WAL, then page <abbr title="[pp. 128, 130–131]">[i]</abbr>.

Hold onto that second one. It is the write tax, made concrete.

### 📍 Where the rows live: clustered vs. heap

When the index leaf hands you a *"location,"* where does it point? There are two designs, and the difference shows up in every secondary-index lookup.

- **Heap file + reference.** The table rows sit in a **heap**, an unordered pile in roughly insertion order. Every index, including the primary key's, stores a pointer *into* the heap. This is PostgreSQL's model: one heap, many indexes, each pointing at it <abbr title="[p. 133]">[i]</abbr>.
- **Clustered index.** The table *is* the primary-key B-tree. The full row lives in the leaf, in primary-key order, and there is no separate heap. This is InnoDB's model, where the primary key is always clustered <abbr title="[p. 133]">[i]</abbr>.

**The consequence is an extra step for some secondary-index lookups.**

- **In a clustered world,** there is no heap, so a secondary index stores the *primary key* of the matching row. A lookup costs two traversals: walk the secondary index to get the primary key, then walk the primary-key tree to get the row.
- **In a heap world,** the secondary index points straight at the heap location. That's one trip through the index and one hop to the heap.

Neither is strictly better. It's a trade-off you should be able to name.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **Definition.** A **secondary index** is any index that is not the primary key. You create one with `CREATE INDEX`. Its values need not be unique, because many rows can share an email-domain, a `status`, or a `user_id`. So the engine either stores a **postings list** of row IDs per value or appends a row identifier to make each entry unique <abbr title="[p. 132]">[i]</abbr>.

</div>

### 📞 Composite indexes and the leftmost-prefix rule

**Real queries filter on more than one column:** *this user's posts, newest first.*

You could index `user_id` and `created_at` separately. But then the planner (the part of the database that decides how to run a query) must find all of one user's posts through one index, find all recent posts through another, intersect the two sets, and sort. That's a lot of work.

A **composite** (multicolumn) index does it in one structure, by joining the columns into a single sorted key. DDIA's image is the phone book: a **concatenated index** on `(lastname, firstname)` is sorted by last name, then by first name within each last name <abbr title="[p. 145]">[i]</abbr>.

That ordering dictates exactly which queries the index can serve. This is the **leftmost-prefix rule**. An index on `(a, b, c)` is a B-tree sorted by `a`, then `b`, then `c`. So it can efficiently answer a query that constrains a *prefix* of that column list, in order:

| Query filters on | Can the `(a, b, c)` index help? | Why |
| --- | --- | --- |
| `a` | Yes | `a` is the leading column; seek straight to it |
| `a` and `b` | Yes | `(a, b)` is a prefix; entries for a fixed `a` are sorted by `b` |
| `a`, `b`, and `c` | Yes (fully) | the whole key is pinned |
| `a` and `c` (skipping `b`) | Partially — seek on `a`, then filter `c` | rows for a given `a` are ordered by `b`, not `c`, so `c` can't seek |
| `b`, or `c`, alone | No | the phone book is useless for a first-name-only search |

**The phone book makes the last row obvious.** A book sorted by (last, first) can't find everyone named *"Maria,"* because the Marias are scattered across every last name.

So column order in a composite index is a genuine design decision. The rule of thumb is *"most selective column first,"* meaning the column that narrows the results the most. But the shape of your query often overrides it. If you always sort by `created_at`, putting it in the index skips the sort, even though a timestamp isn't selective. The diagram below traces a composite lookup that honors the rule.

```mermaid
flowchart TD
    Q["Query: WHERE user_id = 42<br/>AND created_at &gt;= '2024-01-01'<br/>ORDER BY created_at"]
    Q --> R["Index root page<br/>sorted by (user_id, created_at)"]
    R -->|"seek user_id = 42<br/>(leftmost column)"| I["Internal page<br/>range containing user_id 42"]
    I -->|"within user_id 42,<br/>seek created_at &gt;= 2024-01-01"| L1["Leaf: (42, 2024-01-02) &rarr; row&bull;"]
    L1 -->|"sibling pointer:<br/>scan sideways, already sorted"| L2["Leaf: (42, 2024-01-05) &rarr; row&bull;"]
    L2 --> L3["Leaf: (42, 2024-03-11) &rarr; row&bull;"]
    L3 --> STOP["stop at next user_id<br/>filter + sort both satisfied by the walk"]

    NO["WHERE created_at &gt;= '2024-01-01'<br/>(no user_id)"]
    NO -.->|"leading column unconstrained &rarr;<br/>index unusable, full scan"| SCAN["Sequential scan"]

    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    class Q,NO client
    class R,I,L1,L2,L3 data
    class STOP,SCAN svc
```

### 🛡️ Covering indexes: answering from the index alone

**Normally an index gets you to the row. Then the engine fetches the full row** from the heap or clustered tree to read the columns you `SELECT`.

If the index already contains *every* column the query touches, the engine skips that second fetch and answers the query **from the index alone**. DDIA calls this a **covering index** (in PostgreSQL, an index with `INCLUDE`d columns). It stores some columns in the index itself, trading extra disk space and slower writes for faster reads <abbr title="[p. 133]">[i]</abbr>.

Say your feed query reads only `(user_id, created_at, like_count)`, and your index covers exactly those three. The like counts then come straight out of the index leaves. It's a textbook index that prints the definition next to the page number, so you never have to turn to the page.

It's the same bargain as before, redundancy for speed, turned up further. You are now copying whole columns into the index, so it grows and writes get heavier.

---

## ⚖️ Trade-offs

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **No index** (scan) | Zero write tax, zero extra space | O(n) reads | Tiny tables; write-only tables (audit logs) rarely queried |
| **Hash index** | O(1) equality | No ranges, no sort, no prefix | In-memory exact-match only (Redis, MySQL MEMORY); almost never on disk |
| **B-tree index** | Equality *and* range *and* `ORDER BY`; predictable O(log n) | WAL + page writes on every mutation; disk space | The default for essentially every disk-based index |
| **Composite index** | One traversal for multi-column filter+sort | Only serves leftmost-prefix queries; order is a commitment | You repeatedly filter/sort on the same column combination |
| **Covering index** | Reads answered from index alone (no table fetch) | Largest footprint; heaviest write tax | A hot read query needs only a few columns from a big table |
| **Clustered storage** | Primary-key range scans read rows sequentially | Secondary lookups need a second traversal (via PK) | PK-ordered access dominates (InnoDB's default) |
| **Heap storage** | Secondary indexes point straight at rows | No inherent row ordering; needs vacuum for dead rows | Many secondary indexes, no single dominant order (PostgreSQL) |

The unifying idea: **every index is the same trade in different clothes.** You spend space and write throughput to buy read latency on one specific query shape.

---

## 🔢 Numbers that matter

The cost of an index is not abstract. You can put figures on it.

- **Reads: scan vs. seek.** A B-tree lookup reads about **3–4 pages** regardless of table size, because the tree is 3–4 levels deep <abbr title="[p. 127]">[i]</abbr>. A full scan reads *every* page. On a 50 M-row table, that is the difference between four page reads and millions, and it's the entire reason indexes exist.
- **The write tax, quantified.** A B-tree write costs **at least two** physical writes (WAL, then page), and a page split writes more <abbr title="[pp. 130–131]">[i]</abbr>. Now multiply by index count. PostgreSQL routes *each* index update through the WAL. A row with five indexes turns one logical insert into one heap write plus five index updates, each WAL-logged. This is why write throughput falls roughly linearly as you add indexes.
- **Throughput, order-of-magnitude.** A well-tuned single PostgreSQL node on decent hardware handles roughly **~5,000 simple inserts/sec/core**, but only **~1,000–2,000 updates/sec/core once index modifications are involved**. The indexes are the difference [rule-of-thumb, hardware-dependent]. Indexed point lookups reach **tens of thousands/sec/core**.
- **Space.** A secondary index can approach the size of the columns it covers. A covering index adds every included column on top.
- **Selectivity.** An index earns its keep by *eliminating* rows. A `user_id` filter that narrows fifty million rows to twelve is fabulous. Compare an index on a `gender` or `is_active` column with two values, where each value matches half the table. It barely beats a scan, and the planner will often skip it, as we'll see next.

For deeper back-of-envelope figures, see [Estimation and Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).

---

## 🏭 In production

An index only helps if the **query planner** decides to use it. That decision is where theory meets the messy reality of production databases.

**The planner is a cost estimator, not a rule-follower.**

PostgreSQL does not blindly use whatever index matches. It estimates the cost of several plans (sequential scan, index scan, index-only or covering scan, bitmap scan, join strategies) and picks the cheapest. It works like a navigation app: the highway isn't always the fastest route, so it compares before it chooses.

Crucially, *the plan is not always the index.* Suppose statistics say a query will match a large fraction of the table. A sequential scan can then be genuinely cheaper. An index scan on a heap jumps to a scattered, random location for every matching row, and random I/O is far slower than reading pages in order.

So an index you carefully created may sit unused. That's not a bug. The planner has correctly judged that your low-selectivity filter isn't worth the random hops.

**Statistics drive that estimate.**

The planner relies on collected statistics: row counts, plus the distribution of values in each column, stored as histograms. It uses them to guess how many rows a filter returns, which is its *selectivity*. PostgreSQL refreshes the statistics through `ANALYZE`, and autovacuum runs that automatically.

After a bulk load or a shift in the data, the statistics can go stale. Then the estimates drift, the planner misjudges selectivity, and it chooses a bad plan. A large share of *"the database got slow overnight and nothing changed"* incidents trace to exactly this.

To check, run `EXPLAIN ANALYZE`. It shows the plan the planner actually chose and compares its *estimated* row counts against the *actual* ones. A big gap is the tell-tale sign of stale statistics.

**Real engines don't fit neatly into the storage families.**

The clean B-tree-vs-hash split is a teaching device.

- **DynamoDB** looks like a giant hash table from the outside: you hand it a partition key, and it finds the item. Inside, each storage node keeps its items in a **B-tree**, protected by a write-ahead log `[web: Amazon DynamoDB, USENIX ATC 2022]`. Don't guess a database's engine from its marketing category.
- **PostgreSQL** ships specialized index types beyond the B-tree. **GIN** (a generalized inverted index) serves full-text search and JSONB. **GiST** (backing PostGIS's R-tree) serves geospatial data. Each is shaped for queries a B-tree can't serve.

PostgreSQL also has a cleanup job to do. Under MVCC (multiversion concurrency control), an update writes a new version of the row and leaves the old one behind as a dead row. **Autovacuum** must reclaim those dead rows. Neglect it, and the heap bloats and scans slow down.

**In-memory stores change the calculation, not the principle.**

When the dataset lives in RAM (Redis, Memcached, VoltDB), B-trees designed for disk lose their reason to exist. DDIA notes a counterintuitive point here. In-memory speed doesn't come from avoiding disk reads, because the OS caches those anyway. It comes from avoiding the work of encoding data into a form that can be written to disk <abbr title="[p. 134]">[i]</abbr>.

Such engines lean on hash tables for O(1) key-value access and offer structures that are awkward on disk, like Redis's sorted sets. But the trade never disappears. Even in RAM, a secondary index is a redundant, query-shaped structure that you update on every write.

### 🛠️ Hands-on: watch the planner choose

A runnable walkthrough lives at `_proof-of-concepts/02-data-foundations/03-indexing/` in the repo root. It seeds a 200k-row Postgres table and runs the *same query before and after* creating an index. Each time, it prints the plan `EXPLAIN (ANALYZE)` actually chose.

```bash
cd _proof-of-concepts/02-data-foundations/03-indexing
./run            # start Postgres, seed, run the walkthrough
./run test       # mypy --strict + assert each plan node
./run stop
```

Three experiments, three lessons:

1. A point lookup flips **Seq Scan → Index Scan** (~250× faster).
2. A query selecting only an `INCLUDE`d column becomes an **Index Only Scan**, with no heap fetch.
3. A filter matching ~90% of rows **keeps its Seq Scan even with an index present**. The planner won't use an index that doesn't narrow the search.

The third is the single most important thing to internalize about when indexes help.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The two classic traps.**

- ***"Just index every column."*** Every index you add taxes every write on that table and consumes disk. The planner may never even choose a low-selectivity index, so you pay the write cost for zero read benefit.
- **Trusting ORM-generated queries and default indexes blindly.** An ORM will happily emit a query your indexes can't serve. It may filter on a non-leading composite column, or force a sort the index doesn't provide, and it won't warn you.

Both traps share a root cause: treating indexes as free. They are a standing write tax. Levy it deliberately, per query pattern, and verify it with `EXPLAIN`.

</div>

People also get it wrong in more specific ways:

- **Redundant composite/single overlap.** If you have a composite index on `(user_id, created_at)`, a separate index on `user_id` alone is usually redundant. The composite already serves `user_id`-only queries through its leftmost prefix, so you are paying the write tax twice for one capability.
- **Wrong column order.** `(created_at, user_id)` cannot serve *"this user's posts, newest first"* efficiently, because `user_id` is not the leading column. Interviewers follow up on exactly this. The leading column should be the one you always filter by equality.
- **Indexing a low-selectivity column and expecting a speedup.** An index on a boolean or a two-value `status` rarely helps, and the planner often prefers a scan. If you *must* target a rare value, use a **partial index**, which indexes only `WHERE status = 'pending'`.
- **Forgetting the write side entirely.** A candidate says "we'll add indexes on `user_id`, `created_at`, `email`, and `status`" and never mentions what that costs on a write-heavy workload. They have revealed that they think indexes are free. The senior signal is naming the cost in the same breath as the benefit.

Here is the interview move to internalize. When you say "we'll index `user_id, created_at`," follow it immediately with this: *"which serves the feed-by-user-newest-first query as a single index traversal — filter and sort both — at the cost of one more structure to update on every post insert. Since this table is read-heavy, that trade is worth it."* That's the difference between naming an index and understanding one.

---

## ✅ Check yourself

```quiz
{"prompt": "You have a composite B-tree index on (country, city, age). Which query can use this index most efficiently (seeking, not just filtering)?", "options": ["WHERE city = 'Paris' AND age = 30", "WHERE country = 'FR' AND city = 'Paris'", "WHERE age = 30", "WHERE city = 'Paris'"], "answer": "WHERE country = 'FR' AND city = 'Paris'"}
```

```quiz
{"prompt": "A table takes 8,000 inserts/second with no secondary indexes. You add four secondary indexes. What is the most likely effect on write throughput, and why?", "options": ["Unchanged — indexes only affect reads", "Roughly unchanged — the planner batches index updates for free", "It drops substantially, because every insert must also update all four indexes (each WAL-logged)", "It increases, because indexes make the table smaller"], "answer": "It drops substantially, because every insert must also update all four indexes (each WAL-logged)"}
```

```quiz
{"prompt": "You created an index on the `is_active` boolean column (about 50% of rows are active), but EXPLAIN shows the query still does a sequential scan. What is the most likely reason?", "options": ["The index is corrupt and must be rebuilt", "The column is low-selectivity, so the planner estimates a scan is cheaper than random index hops for half the table", "PostgreSQL cannot index boolean columns", "The index needs a covering column added"], "answer": "The column is low-selectivity, so the planner estimates a scan is cheaper than random index hops for half the table"}
```

```quiz
{"prompt": "Why is a hash index almost never the default choice for a disk-based database, even though it offers O(1) equality lookups?", "options": ["Hash indexes cannot store pointers to rows", "Hash indexes use more CPU per lookup than B-trees", "Hashing scatters similar keys, so it cannot serve range queries, sorting, or prefix matches — and a B-tree does equality almost as fast while doing all of those too", "Hash indexes are not crash-safe"], "answer": "Hashing scatters similar keys, so it cannot serve range queries, sorting, or prefix matches — and a B-tree does equality almost as fast while doing all of those too"}
```

<details>
<summary>You have a heap-stored table (PostgreSQL). Walk through the disk accesses for a lookup via a <em>secondary</em> index, then explain how a <em>covering</em> index changes that.</summary>

**A normal secondary-index lookup takes two steps:**

1. Traverse the secondary index's B-tree, which is about 3–4 page reads, to reach the leaf. The leaf holds a pointer into the heap.
2. Follow that pointer to fetch the full row from the heap. That's one more page read, and often a random one.

So it takes roughly 4–5 page accesses, and the last one is a random heap hop per matching row.

**A covering index** includes every column the query needs directly in the index leaves, so step (2) disappears entirely. The engine answers the query from the index alone, with no heap fetch.

**The cost** is that the index is now larger, because it stores the extra columns, and every write that touches those columns must update it. That's worth it for a hot read query that needs only a few columns from a large table.

</details>

<details>
<summary>An interviewer says: "You proposed indexing <code>user_id</code> and <code>created_at</code> separately. I'd instead make it a single composite index on <code>(user_id, created_at)</code>. Why might I do that, and what's the risk if I get the column order backwards?"</summary>

**Why composite:** it serves the query *"posts by this user, newest first"* in one B-tree traversal. You seek to `user_id`, then walk the leaves, which are already sorted by `created_at` within that user. That satisfies both the date filter and the `ORDER BY` in a single pass. There's no separate sort, and no set intersection between two indexes. Two separate indexes force the planner to find both result sets and combine them, which is more work.

**The risk of reversing to `(created_at, user_id)`:** `user_id` is no longer the leading column, so a query filtering by a single user can't seek. The users are scattered across every timestamp, and the index becomes nearly useless for that access pattern.

**The rule:** the leading column must be the one you constrain by equality, and the range/sort column comes second.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Indexing walkthrough](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/02-data-foundations/03-indexing)
is a seeded Postgres and a series of `EXPLAIN ANALYZE` runs. They turn *"add an index"* from advice into
a visible change in the query plan (seq scan → index scan → index-only scan). From
`_proof-of-concepts/02-data-foundations/03-indexing/`, run `./run`.

**Study real implementations.**

- [Use The Index, Luke](https://use-the-index-luke.com/) — Markus Winand's free book on SQL indexing
  and tuning across five databases; the best single explanation of *why* a plan chooses what it does.
- [PostgreSQL — Indexes](https://www.postgresql.org/docs/current/indexes.html) — the primary source
  for B-tree, GIN, BRIN, partial, expression and covering indexes, each with when-to-use guidance.
- [pev2](https://github.com/dalibo/pev2) — a visualizer for `EXPLAIN (ANALYZE, FORMAT JSON)` output,
  so a plan tree reads as a picture rather than nested text.

---

## 📚 Sources

- DDIA2 ch. 4 pp. 116–117 (index as derived structure, the read/write trade) · pp. 125–128 (B-trees: pages, branching factor, splits, WAL) · pp. 132–133 (secondary, clustered, covering indexes; heap files) · p. 134 (in-memory stores) · p. 145 (concatenated/multicolumn indexes)
- [web: <a href="https://www.usenix.org/conference/atc22/presentation/elhemali" target="_blank" rel="noopener noreferrer">Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service, USENIX ATC 2022</a>] — storage replicas hold a write-ahead log and a B-tree.
