---
title: "PostgreSQL"
summary: "Why it should be your default: the write path that makes it fast and durable at once, the specialized indexes that replace whole other databases, and the exact point where one node runs out."
essential: true
---

# 🐘 PostgreSQL

> **Prerequisites:** [Indexing](/synapse/system-design-from-first-principles/data-foundations/indexing), [Transactions & Isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation) | **You'll be able to:** trace a write from client to disk and name what makes it durable; use one database for relational, document, full-text and geospatial work; and say at what write rate a single node stops being enough.

---

## 🤷 Why Bother?

**PostgreSQL should be your default, and "it's <abbr title="Atomicity, Consistency, Isolation, Durability — the four guarantees a transaction provides">ACID</abbr> compliant" is not why.**

Saying that a database has transactions is not a design argument. The real argument is that Postgres covers four jobs (relational, document, search, geospatial) that you might otherwise spread across four systems, and it holds strong guarantees while doing it.

People fail design discussions here in ordinary ways. They name a specialized store for a problem one node would have absorbed. Or they name Postgres and then can't say what happens at 20,000 writes a second.

---

## 💡 Intuition first

**Think of a library that photocopies instead of lending.**

In an ordinary library, the only copy of a book is either on the shelf or in someone's hands, so readers and staff compete for it. Now imagine the librarian hands every reader a photocopy, frozen at the moment they asked. The reader sees a consistent book from start to finish, while the librarian keeps editing the original. Neither waits for the other.

That is <abbr title="Multi-Version Concurrency Control — the database keeps several versions of a row so each transaction reads a consistent snapshot">MVCC</abbr>, and DDIA states the payoff in one line: **readers never block writers, and writers never block readers** <abbr title="(p. 295)">[i]</abbr>. A long analytics query doesn't lock your checkout path out of its rows, which is a property people often assume databases *lack*.

**The second idea is to write down what you intend before you do it.**

Postgres does not update the data files when you commit. It first appends the change to a **<abbr title="Write-Ahead Log — an append-only record of every change, written and flushed before the change is applied to the data files">WAL</abbr>**. The commit is durable the instant that log entry is on disk. The data files catch up later, in the background.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **This trick makes durability cheap.** Appending to a log is a *sequential* disk write. Updating rows scattered across data files is *random*. Postgres makes you wait only for the fast one and puts off the slow one. That's why it can be both durable and quick, and why a crash loses no committed work: recovery replays the log.

</div>

---

## ⚙️ How it works

### ✍️ The write path, in four steps

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
app: "Client\nCOMMIT" {class: client}
wal: "1 · WAL on disk\nsequential append\ncommit is durable HERE" {class: data}
buf: "2 · Shared buffer cache\npages modified in memory,\nmarked dirty" {class: svc}
idx: "3 · Index updates\nevery index also writes WAL" {class: svc}
files: "4 · Data files on disk\nbackground writer,\nbatched, asynchronous" {class: data}
app -> wal: "flush, then acknowledge"
app -> buf: "apply change"
buf -> idx: "one update per index"
buf -> files: "written later, in batches" {style.stroke-dash: 3}
```

Read the diagram as a claim about *where the time goes*:

- **Step 1 buys durability**, with one sequential write.
- **Steps 2 and 4** are memory work and batching for later.
- **Step 3** grows with your schema, not your traffic.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Every index you add is a tax on every write.** Each one needs its own update *and* its own log entry. People usually discuss indexes as a way to speed up reads, so nobody mentions the write cost. Then a table with nine indexes writes at a fraction of the rate the same hardware managed with two.

</div>

### 🔍 Indexes that replace other databases

The default index is a B-tree, which handles equality and ranges. The specialized types matter more in a design discussion, because each one removes a reason to add another system.

| Index | What it makes fast | Replaces |
| --- | --- | --- |
| B-tree | equality, ranges, sorting | — (the default) |
| <abbr title="Generalized Inverted Index — stores the mapping the other way round, from each term to every row containing it">GIN</abbr> | full-text search; keys inside <abbr title="JSON Binary — JSON stored in a parsed binary form, so individual fields can be indexed and queried">JSONB</abbr> documents | a search cluster, a document store |
| <abbr title="Generalized Search Tree — an index framework for data with no natural linear order, such as shapes and coordinates">GiST</abbr> + PostGIS | geospatial containment and distance | a dedicated geospatial database |

**Full-text search** uses <abbr title="Generalized Inverted Index">GIN</abbr>, which turns the table around. A normal index helps you find a row by its value. An inverted one answers *"which rows contain this word?"*, the question search actually asks.

It handles stemming, relevance ranking, and boolean queries, which is enough that many applications never need a separate search cluster. Reach for [Elasticsearch](/synapse/system-design-from-first-principles/building-blocks/search) when you need sophisticated relevance tuning, faceting, fuzzy "search-as-you-type," or search across more data than one node can hold.

**Documents** live in <abbr title="JSON Binary — JSON stored parsed, so fields can be indexed">JSONB</abbr> columns, which give you a flexible schema inside a relational database. Attributes that vary per row (tags, mentions, arbitrary metadata) go in one column, indexed by <abbr title="Generalized Inverted Index">GIN</abbr>. You need no second store and no migration for each new field.

**Geospatial** support comes from the PostGIS extension. It indexes coordinates with <abbr title="Generalized Search Tree — R-tree-style indexing for geometric data">GiST</abbr>, which is R-tree indexing underneath. *"Everything within 5 km"* becomes an index lookup instead of a full scan. Companies have run real location products on it.

**The strongest argument is that these combine.** One query can filter relationally, match text, and limit by distance at the same time. It's one system, one transaction, and one thing to operate, like a Swiss Army knife that happens to have good blades.

### 🔗 Replication: read scaling and staying up

Replication does two jobs, scaling reads and surviving failures, and confusing them causes trouble. It comes in two forms:

- **Asynchronous:** the primary acknowledges the write immediately and ships changes afterwards. It's fast, and replicas trail behind.
- **Synchronous:** the primary waits for a replica to acknowledge before confirming. It's safer, and every write pays for the round trip.

Many deployments mix them: one or two synchronous replicas for safety, and more asynchronous ones for read capacity. Reads scale almost linearly with the number of replicas, so a read-heavy product gets a long way on one primary.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Replication lag breaks the most basic thing users expect: seeing their own edit.** A user saves their profile, the next read goes to a replica that hasn't caught up, and the change appears to have vanished.

This is the **read-your-writes** problem, and you fix it with routing. Send a user's reads to the primary for a short window after they write, or pin them to a replica you know is current.

</div>

For availability, a replica takes over when the primary fails: detect, promote, and repoint connections. Managed services handle this. In a design discussion, know three things: failover exists, it takes seconds rather than milliseconds, and an asynchronous replica may be missing the last few writes when it's promoted.

### 🔐 Consistency you have to actually use

Postgres gives you genuine <abbr title="Atomicity, Consistency, Isolation, Durability">ACID</abbr> transactions. The default isolation level is **Read Committed**, where each statement sees only data committed before that statement began.

Not every database that says `SERIALIZABLE` means it. DDIA's example is Oracle, whose *"serializable"* level actually implements snapshot isolation, a weaker guarantee <abbr title="(p. 281)">[i]</abbr>. Postgres is the honest case. Its `SERIALIZABLE` really does prevent the anomalies that serializability forbids, at the cost of aborted transactions under contention.

In practice, choosing Postgres does not give you consistency. Using its tools deliberately does:

- `SELECT … FOR UPDATE` for a row you are about to modify;
- a unique constraint to make a race impossible;
- an explicit isolation level when Read Committed is not enough.

See [Transactions & Isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation) for which anomaly each level actually stops.

---

## ⚖️ Trade-offs

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Single primary** | Strong guarantees, no coordination, simplest thing that works | One node's write ceiling; one failure domain | The default, up to a few thousand writes/second |
| **+ read replicas** | Read throughput multiplied by replica count | Replication lag and read-your-writes problems | Read-heavy, which is most products |
| **+ synchronous replica** | No data loss on failover | Every write pays a network round trip | Losing seconds of writes is unacceptable |
| **<abbr title="JSON Binary — JSON stored parsed and indexable">JSONB</abbr> instead of a document store** | Flexible fields inside <abbr title="Atomicity, Consistency, Isolation, Durability">ACID</abbr> transactions | Weaker schema discipline; awkward for deeply nested access | Attributes vary per row and still need transactions |
| **<abbr title="Generalized Inverted Index">GIN</abbr> search instead of a search cluster** | One less system to run and keep in sync | No faceting or advanced relevance tuning | Search is a feature, not the product |
| **Sharding** | Writes beyond one node | Cross-shard queries and transactions get hard | You have measured past the single-node ceiling |

---

## 🔢 Numbers that matter

These figures assume a well-tuned instance on ordinary hardware, at the default Read Committed isolation:

| Operation | Throughput |
| --- | --- |
| Simple inserts | ~5,000/second per core |
| Updates that touch indexes | ~1,000–2,000/second per core |
| Complex multi-table transactions | hundreds/second |
| Bulk load | tens of thousands of rows/second |
| Storage per node | ~64 TiB; managed engines reach 128–256 TiB |
| Concurrent connections | ~5k–20k, and far fewer without pooling |

They are `industry practice` figures, not DDIA claims (see [Numbers Quick Reference](/synapse/system-design-from-first-principles/reference/numbers-quick-reference)). Four things move them: disk speed for the <abbr title="Write-Ahead Log">WAL</abbr>, the number of indexes, synchronous replication, and how many tables a transaction touches.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **Exceeding 5,000 writes/second does not rule Postgres out.** It rules out neither the database nor, on a multi-core machine, a single node. When one node does run out, work through the options in order:

1. Batch writes.
2. Move to a bigger machine.
3. Move non-critical writes off the hot path.
4. Only then, shard.

Reaching for a distributed store at the first sign of load is [the classic estimation mistake](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).

</div>

---

## 🏭 In production

**Connections are scarcer than people expect.** Each one is a server process with its own memory, so a few thousand idle connections cost real capacity. A connection pooler in front is standard. Without one, an application fleet can scale out and use up the database's connection limit. It looks like a database outage, but it's an architecture problem.

**Vacuum is the maintenance that <abbr title="Multi-Version Concurrency Control — old row versions are kept until nothing can still see them">MVCC</abbr> forces on you.** Old row versions stay until no transaction can still see them. Then autovacuum reclaims the space. Those photocopies pile up, and somebody has to take out the recycling.

On a write-heavy table, vacuum can fall behind and leave **bloat**: a table far bigger on disk than its live rows justify, with slower queries to match. Long-running transactions make it worse. Postgres must keep every old version that the oldest open transaction might still need.

**Where it sits in this book.** Postgres is the system of record in [the URL shortener](/synapse/system-design-from-first-principles/case-studies/url-shortener) and the orders database in [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster). It's also the whole subject of [Inventory Reservations in PostgreSQL](/synapse/system-design-from-first-principles/reference/inventory-reservations-postgres), where every SQL block was run against a live instance.

---

## 🪤 Pitfalls & interview traps

- **"We'll use Postgres because it's ACID."** Say which anomaly you are preventing, and with what: a row lock, a unique constraint, or a stricter isolation level.
- **Adding indexes without naming the write cost.** Every index means another log entry per write.
- **Forgetting read-your-writes.** The moment you add a replica, a user can fail to see their own change. Say how you route around it.
- **Assuming failover is free.** Promotion takes seconds, and an asynchronous replica may be missing the newest writes.
- **Reaching for a specialized store too early.** Full-text search is built in, and geospatial is one extension away. Justify the extra system against what Postgres already does.
- **Sharding before measuring.** Batching, a bigger machine, and offloading writes all come first.

---

## ✅ Check yourself

```quiz
{"prompt": "A COMMIT returns successfully and the server loses power one millisecond later, before the data files were updated. What happens to that transaction?", "options": ["It is lost — the change never reached the data files", "It survives; the change was already flushed to the write-ahead log and is replayed during recovery", "It survives only if a synchronous replica had acknowledged it", "It is partially applied, leaving the table inconsistent"], "answer": "It survives; the change was already flushed to the write-ahead log and is replayed during recovery"}
```

```quiz
{"prompt": "An analytics query scans a large table for 40 seconds. What does it do to concurrent checkout writes on that table?", "options": ["It blocks them until the scan completes", "Nothing — under MVCC readers never block writers, and writers never block readers", "It forces them to a lower isolation level", "It blocks writes only to rows the scan has already read"], "answer": "Nothing — under MVCC readers never block writers, and writers never block readers"}
```

```quiz
{"prompt": "A user updates their profile, is redirected, and their old name appears. Reads are load-balanced across replicas. What is happening?", "options": ["The write was lost because replication is asynchronous", "Replication lag — the read hit a replica that had not yet applied the change", "The transaction was never committed", "The primary rejected the write and returned success anyway"], "answer": "Replication lag — the read hit a replica that had not yet applied the change"}
```

```quiz
{"prompt": "A product needs relational data, per-row flexible attributes, keyword search, and 'within 5 km' queries. Traffic is ~2,000 writes/second. What is the strongest first design?", "options": ["Postgres for relations, MongoDB for attributes, Elasticsearch for search, and a geo database for distance", "One Postgres instance using JSONB with GIN, full-text GIN, and PostGIS with GiST, plus read replicas", "A distributed NoSQL store, since four access patterns imply four systems", "Postgres sharded from day one, since four features on one node will not scale"], "answer": "One Postgres instance using JSONB with GIN, full-text GIN, and PostGIS with GiST, plus read replicas"}
```

<details>
<summary>Why is writing to the log first <em>faster</em> than writing the data pages, when it is strictly more work?</summary>

Because the two writes have very different costs.

- **The log** is append-only, so writing it is **sequential**. The disk writes one contiguous run with no seeking, which is what storage hardware does best.
- **The rows** live on pages scattered across the data files, so updating them means **random** writes, which are far slower per byte.

Postgres makes the commit wait only for the log flush. It leaves the expensive write to the background writer, which batches many changes into fewer, larger, better-ordered writes. Total work goes up, but the work *you wait for* goes down.

The same reasoning explains why [Kafka](/synapse/system-design-from-first-principles/key-technologies/kafka) writes everything to disk and is still fast, and why LSM-tree engines buffer in memory before flushing.

</details>

<details>
<summary>Your table is 400 GB on disk but holds only 40 GB of live rows, and queries have slowed. What happened?</summary>

**Table bloat from MVCC.** Every update writes a new row version and leaves the old one behind. Postgres can only reclaim old versions once no transaction could still need them. Autovacuum normally does this continuously, but it can fall behind on a heavily updated table. A single long-running transaction also blocks it: *nothing* that became dead after that transaction started can be reclaimed while it stays open.

**Why queries slow down.** Queries read pages, and most of the pages now hold dead rows.

**The immediate fix** is to help vacuum keep up. Tune autovacuum to run more aggressively on that table, and hunt for long transactions. **The lasting fix** is not to leave transactions open across slow work such as network calls.

</details>

<details>
<summary>When should you genuinely reach past PostgreSQL?</summary>

There are three honest cases:

- **Write volume beyond one node plus the options above.** Sustained tens of thousands of writes per second push you toward a store built for horizontal write scaling, such as Cassandra (see [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) for why its design suits writes).
- **Pure key-value access at enormous scale**, where a relational engine's features are overhead.
- **Search as the product rather than a feature.** Faceting, tuned relevance, and fuzzy matching are a search engine's job.

Notice what is not on the list: "we have JSON," "we need geospatial," or "we might scale one day." Those are Postgres features or premature optimization. The strong move is to start here and justify each departure.

</details>

---

## 🔬 PoC — Proof of concepts

- **Run it yourself.** [Inventory Reservations in PostgreSQL](/synapse/system-design-from-first-principles/reference/inventory-reservations-postgres) is this book's deepest Postgres piece. It covers row locks, `SKIP LOCKED`, bloat and connection attribution. Every SQL block was executed against PostgreSQL 17.10, and that turned up three real defects.
- [postgres/postgres](https://github.com/postgres/postgres) — the source; `src/backend/access/transam/README` is a readable account of the write-ahead log.
- [PostgreSQL documentation: Write-Ahead Logging](https://www.postgresql.org/docs/current/wal-intro.html) — the authoritative statement of what a commit guarantees.
- [PostGIS](https://postgis.net/) — the geospatial extension, with worked examples of GiST-indexed distance and containment queries.

---

## 📚 Sources

- DDIA2 ch. 8 p. 281 — many databases use isolation weaker than serializability; Oracle's "serializable" is actually snapshot isolation.
- DDIA2 ch. 8 p. 295 — the MVCC principle: readers never block writers, and writers never block readers.
- DDIA2 ch. 4 pp. 115–132 — the write-ahead log and why sequential writes outperform random ones.
- DDIA2 ch. 6 pp. 197–213 — synchronous versus asynchronous replication, replication lag, and read-your-writes consistency.
- `[web: PostgreSQL documentation — Write-Ahead Logging, Routine Vacuuming, Textsearch, PostGIS]` — the write path, autovacuum, GIN full-text search and GiST spatial indexing.
- Write-throughput and connection figures are `industry practice` rungs from [Numbers Quick Reference](/synapse/system-design-from-first-principles/reference/numbers-quick-reference), measured at the default Read Committed isolation level.
