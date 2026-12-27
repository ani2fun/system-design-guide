---
title: "Specialized Stores: Geo, Time-series & Vectors"
summary: "Three purpose-built stores whose access pattern breaks a general-purpose index: proximity search (geohash, quadtrees, R-trees), time-series (append-mostly, columnar, rollups), and vector search (embeddings and approximate nearest neighbour)."
essential: true
---

# 🧬 Specialized Stores: Geo, Time-series & Vectors

> **Prerequisites:** [Indexing](/synapse/system-design-from-first-principles/data-foundations/indexing), [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) | **You'll be able to:** recognize the three access patterns — proximity, time-ordered, and similarity — that a B-tree cannot serve efficiently; name the right structure for each (geohash/quadtree/R-tree, columnar+rollups, HNSW/IVF); and decide when a query justifies reaching for a store shaped for it rather than bolting the query onto your primary database.

---

## 🤷 Why Bother?

Your primary database (Postgres, MySQL, DynamoDB) is a magnificent general-purpose machine, and its index is a [B-tree or an LSM-tree](/synapse/system-design-from-first-principles/data-foundations/storage-engines). Both keep keys **sorted in one dimension**. Almost every query you have ever written relies on that: find the row whose key equals X, or falls in the range [X, Y].

Then three questions arrive that a sorted key cannot answer well, no matter how you index:

1. **"Which drivers are within 2 km of this rider?"** This query covers *two* dimensions at once, latitude and longitude.
2. **"What was this server's CPU, averaged per minute, over the last 30 days, across 100,000 machines?"** Here you have a firehose of measurements that you only ever append. The query is almost always *recent* and almost always *aggregated*.
3. **"Which of these ten million documents means roughly the same thing as this sentence?"** You aren't looking for a matching key. You want the *nearest point* in a 1,536-dimensional space of meaning.

Each one breaks the sorted index in a different way, and each has its own category of store. This lesson tours all three. You'll learn enough to recognize the access pattern, name the structure that serves it, and know when the query is worth a specialized store. One idea connects them: **some queries need a store shaped for them.**

---

## 💡 Intuition first

Picture the B-tree as a phone book, with names sorted alphabetically. It's brilliant for *"find Smith"* and *"find everyone from Raa to Rzz,"* because those answers sit together on neighboring pages. It's useless when your question doesn't match a contiguous stretch of that one order.

**Proximity.** Sort restaurants by latitude, and the ones near you in longitude are scattered across the whole book. Sort by longitude, and latitude scatters instead. *"Near me"* needs a structure that keeps things *close on the map* close *in the index*. You can cut the map into a grid whose cells have names (**geohash**), or cut space into regions again and again and hang them off a tree (**quadtrees, R-trees**).

**Time.** Metrics don't behave like customer rows. You only ever *append* them, because nobody updates yesterday's temperature. They arrive roughly in time order. Reads care mostly about the recent past, and they usually want an *aggregate*. A **time-series database** is built around exactly that: columnar layout, heavy compression, pre-computed summaries (**rollups**), and automatic **retention** that throws old raw data away.

**Similarity.** *"Documents like this one"* isn't a keyword match. A review that says *"terrific audio, dreadful battery life"* should match *"great sound, poor battery,"* though they share almost no words. An embedding model turns each text into a **vector**, a point in high-dimensional space, placed so that *similar meaning ⇒ nearby point*. *"Similar to"* becomes *"nearest point,"* and the store's job is **nearest-neighbor search**.

Imagine a bookshop that shelves books by how alike they feel, not by title. To find something like the book in your hand, you look at what's next to it.

---

## ⚙️ How it works

### 🗺️ Geospatial: making "near me" contiguous

**The most common geo mistake in interviews is worth stating precisely.**

Suppose you store `(lat, lng)` and build a **concatenated index** on the pair, just like a phone book sorted by (lastname, firstname). DDIA is blunt about why this fails: such an index *"is not able to answer that kind of query efficiently."* It can narrow by latitude *or* by longitude, but not by both at once <abbr title="[DDIA2 p. 145–146]">[i]</abbr>.

Ask for everything in a rectangle on the map. The index finds the band of latitudes fast, then hands you a strip that wraps around the entire planet, which you must scan and filter. The second dimension buys you nothing.

DDIA names two families of fix <abbr title="[DDIA2 p. 146]">[i]</abbr>:

- **Encoded keys:** turn the two dimensions into one key with a **space-filling curve**, so it fits into an ordinary B-tree.
- **Custom spatial trees:** use a **specialized spatial index**, such as an R-tree or Bkd-tree, which *"groups nearby points in the same subtree."*

**Encoded keys: geohash.** A geohash interleaves the bits of latitude and longitude into a single string. Because the bits alternate, a **shared prefix means the points are close**: two geohashes that start with the same characters sit in the same grid cell. So a proximity query becomes a *prefix* query, which a plain B-tree (or a Redis sorted set) handles beautifully. It works a little like postal codes, where codes that start the same way are in the same area.

Longer geohashes are more precise. A 5-character geohash is a ~5 km cell, and a 9-character one is a ~5 m cell [web: geohash precision ladder, en.wikipedia.org/wiki/Geohash]. Redis's `GEOADD`/`GEOSEARCH` work exactly this way, storing a 52-bit geohash as the score in a sorted set. Each extra character narrows the box:

```d2
direction: right
classes: {
  data:  {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  edge:  {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:   {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
}
world: "geohash prefix 'gc' (~1200 km cell)" {class: edge}
region: "'gcpv' (~40 km cell)" {class: svc}
cell: "'gcpvj' (~5 km cell)" {class: data}
neighbour: "'gcpvn' (~5 km, adjacent)" {class: data}
world -> region: "add chars -> smaller box"
region -> cell: "add chars -> smaller box"
cell -> neighbour: "shared prefix 'gcpv' = nearby"
```

Geohash has one flaw, and interviewers ask about it. If your query point is near a cell **boundary**, its true neighbors may sit in the *next* cell, with a different prefix. Production searches fix this by also querying the **eight surrounding cells** (the *"3×3 trick"*) and merging the results.

**Custom spatial trees.** A geohash imposes a fixed grid on the whole world. Trees adapt to the data instead.

- **A quadtree** splits a square region into four, again and again, but only where points are dense. A busy city gets fine cells, and empty ocean stays one coarse cell. A *"find everything in this box"* query walks down only the quadrants that touch the box.
- **An R-tree** extends the B-tree to 2-D. Instead of a key range, each node holds a **minimum bounding rectangle** around its children, and a query descends only into rectangles that overlap its window. **PostGIS** uses one, through PostgreSQL's GiST, and it's DDIA's main example <abbr title="[DDIA2 p. 146]">[i]</abbr>. **Elasticsearch** uses a Bkd-tree for its geo fields.

All of them share one idea: **carve space into regions, index the regions, and visit only the regions that could contain an answer.**

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**When to reach for it.** Below a few thousand rows, computing the distance to every point is genuinely fine. Don't build a spatial index for a farmers-market app. Spatial indexes start paying off at "hundreds of thousands or millions of items."

The [Uber](/synapse/system-design-from-first-principles/case-studies/uber) driver-matching problem is the classic case. Uber's own answer is the H3 hexagonal grid, an encoded-key scheme with ~200 m dispatch cells [web: H3, h3geo.org].

</div>

### 📈 Time-series: shaped for the firehose

Start with the scale that justifies a separate store. Monitor 100,000 servers, five metrics each, one sample every 10 seconds. You're writing 50,000 points per second, about 4.3 billion points per day.

Push that into a general-purpose OLTP database, and its B-tree fights you. Every insert scatters a small random write across pages. Yesterday's data is mixed in with today's, so a *"last 24 hours"* scan touches far more of the table than it needs.

The access pattern is unusually forgiving, though, and every design choice takes advantage of it:

- **Append-mostly.** You never update a past measurement, so the storage engine can simply append. This is the [LSM-tree](/synapse/system-design-from-first-principles/data-foundations/storage-engines) idea: buffer writes in memory, flush sorted immutable segments, and write sequentially at full disk speed instead of dribbling out random page updates <abbr title="[DDIA2 p. 120]">[i]</abbr>.
- **Partitioned by time.** You write and query data by time, so you split it into time chunks, such as one block per day. A *"last 30 days"* query then loads only the ~30 relevant blocks and ignores the rest of history.
- **Columnar.** Metrics queries read *one column over a long time range* (*"CPU for the last week"*), never `SELECT *`. Storing each column together means the query reads only the bytes it needs, and columns of similar numbers compress very well <abbr title="[DDIA2 pp. 137–138]">[i]</abbr>. TimescaleDB and InfluxDB's IOx engine are explicitly columnar <abbr title="[DDIA2 p. 138]">[i]</abbr>.
- **Rollups and retention.** Nobody needs a reading every 10 seconds from a year ago. A **rollup** job summarizes older data into coarser buckets (1-minute averages, then 5-minute, then hourly), and a **retention** policy deletes raw data once it's past its window.

A typical policy keeps raw data for a day, 1-minute data for a week, 5-minute data for a month, and hourly data for a year. It's how you remember your own life: this morning in detail, last month in outline. You store dramatically less, and every dashboard stays fast.

```d2
direction: right
classes: {
  edge:  {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:   {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:  {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async: {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
ingest: "metrics firehose\n50k points/sec" {class: edge}
hot: "hot tier: raw points\n(last 24h, in-memory + recent segments)" {class: data}
roll: "rollup job\ndownsample to coarser buckets" {class: async}
warm: "warm tier: 1-min averages\n(last 7 days, columnar)" {class: data}
cold: "cold tier: hourly averages\n(last 1 year, compressed)" {class: data}
retention: "retention: drop raw\npast its window" {class: svc}
ingest -> hot: "append-only"
hot -> roll
roll -> warm: "1-min rollup"
warm -> cold: "hourly rollup"
hot -> retention: "expire raw"
```

Three names are worth knowing:

- **Prometheus** is the de facto standard for infrastructure metrics. It *pulls* metrics by scraping your services.
- **InfluxDB** is a purpose-built time-series database (TSDB).
- **TimescaleDB** adds a time-series layer on top of Postgres, so you keep SQL and joins.

This kind of store sits behind the [Ad Click Aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator) and any design for metrics or observability.

### 🧲 Vectors: turning "similar to" into "nearest to"

DDIA's motivation is semantic search: search that tries *"to understand document concepts and user intentions."* It's now central to AI applications like retrieval-augmented generation (RAG), which feed retrieved documents into an LLM <abbr title="[DDIA2 p. 147]">[i]</abbr>. It takes two steps:

1. **Embed.** An **embedding model**, usually a neural network, turns each document into a **vector embedding**: an array of numbers, often 1,000+ of them. The array locates the document as a point in high-dimensional space, placed so that documents with similar meaning land near each other <abbr title="[DDIA2 pp. 147–148]">[i]</abbr>.
2. **Measure closeness.** A distance function compares two vectors. **Cosine similarity** uses the angle between them; **Euclidean distance** uses the straight line between them <abbr title="[DDIA2 p. 148]">[i]</abbr>.

So *"find similar documents"* becomes *"find the vectors nearest to the query's vector."*

The obvious way is a **flat index**: compare the query to *every* stored vector and keep the closest. DDIA calls it *"accurate but slow"* <abbr title="[DDIA2 p. 148]">[i]</abbr>. The answer is exact, but the cost is brutal.

One million 1,536-dimension vectors takes roughly 3 billion floating-point operations *per query*: one multiplication and one addition per dimension. At ten million documents and real query rates, exact search collapses.

The way out is **approximate** nearest neighbor (ANN) search. You give up the guarantee of the *exact* closest results and find *almost* the closest, orders of magnitude faster. The measure of quality is **recall**: the fraction of the true nearest neighbors that your search actually returned. Production systems target 95%+ and tune latency against it. Two families of index dominate:

- **IVF (inverted file).** You group the vectors into clusters around **centroids** ahead of time. At query time, you search only the few clusters nearest the query. The more clusters you *probe*, the better the accuracy and the slower the query <abbr title="[DDIA2 pp. 148–149]">[i]</abbr>. To find a certain kind of restaurant, you check the two or three likeliest neighborhoods, not the whole city.
- **HNSW (Hierarchical Navigable Small World).** You build a graph with several layers: a sparse top layer for big jumps, and denser layers below. A query enters at the top, hops toward closer vectors, and descends layer by layer <abbr title="[DDIA2 p. 149]">[i]</abbr>. It's how you drive across a country: highway first, then main roads, then side streets. HNSW is the most widely deployed ANN index. For how it builds its layers and what its `ef`/`M` settings do, see the original paper [web: HNSW, Malkov & Yashunin 2016, arxiv.org/abs/1603.09320].

Both trade a little accuracy for a lot of speed by **not looking at most of the vectors**:

```d2
direction: right
classes: {
  edge:  {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:   {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:  {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
query: "query vector\n(embed the question)" {class: edge}
flat: "flat / exact KNN:\ncompare to ALL vectors\n~3B ops for 1M vectors" {class: data}
ivf: "IVF: probe only the\nfew nearest partitions" {class: svc}
hnsw: "HNSW: hop the graph\ntoward closer vectors" {class: svc}
result: "approx nearest neighbours\n(recall ~95%+)" {class: edge}
query -> flat: "accurate, slow"
query -> ivf: "approximate, fast"
query -> hnsw: "approximate, fast"
ivf -> result
hnsw -> result
```

Your options span a range:

- **Vector extensions to databases you already run:** **pgvector** (Postgres), Elasticsearch kNN, Redis vector search. DDIA notes that pgvector supports both IVF and HNSW <abbr title="[DDIA2 p. 149]">[i]</abbr>.
- **Purpose-built vector databases:** **Pinecone** (managed), Weaviate, Milvus, Qdrant. **FAISS**, Facebook's library, does the heavy lifting inside some of these systems.

The rule of thumb for moving from an extension to a dedicated store is around **100 million vectors**.

---

## ⚖️ Trade-offs

| Store | Access pattern it serves | Structure | Reach for it when | Costs you |
| --- | --- | --- | --- | --- |
| Geospatial | "within X of here" (2-D proximity) | Geohash / quadtree / R-tree | 100k+ points, live proximity queries | Boundary edge cases; a second index to keep in sync |
| Time-series | Append-only, time-ordered, recent-hot, aggregated reads | Columnar + LSM + rollups + retention | High-rate metrics/events, dashboards over time | Not for updates or ad-hoc non-time queries; cardinality traps |
| Vector | "similar to this" (nearest neighbour in high-dim space) | HNSW / IVF (ANN) | Semantic search / RAG / recommendations at scale | Approximate (recall < 100%); memory-hungry; re-embed on model change |

One deeper trade-off cuts across all three. A specialized store is **a second system to run, replicate, and keep consistent** with your source of truth. You rarely make it the primary. You feed it from your primary, often through [change data capture or a stream](/synapse/system-design-from-first-principles/building-blocks/stream-processing), and treat it as a derived, query-optimized view. It's the same *"secondary index in a different engine"* pattern you saw with [search](/synapse/system-design-from-first-principles/building-blocks/search) and Elasticsearch.

---

## 🔢 Numbers that matter

Keep these figures for the interview (full estimation method in [Estimation & Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers)):

- **Geohash precision:** ~5 characters ≈ 5 km cell; ~9 characters ≈ 5 m cell [web: en.wikipedia.org/wiki/Geohash]. Query the **3×3** neighborhood to stay correct at boundaries.
- **Spatial-index threshold:** brute force is fine below a few thousand points. Spatial indexes pay off from *"hundreds of thousands or millions."*
- **Time-series firehose:** 100k servers × 5 metrics ÷ 10 s ≈ **50k points/sec ≈ 4.3 B points/day**. That's the number that justifies a TSDB.
- **Vector memory:** 4 bytes/dimension (float32), so a 1,536-dim vector ≈ **6 KB**, and 1 M vectors ≈ **~6 GB raw**. An HNSW index adds its graph links on top. For vectors this long, vendors' sizing guides put the extra at a few percent to about 30% [web: Neo4j and Apache Doris sizing guides].
- **Exact-NN cost:** ~3 B floating-point ops per query for 1 M × 1,536-dim vectors. That's the wall that forces ANN.
- **When to move to a vector database:** ~**100 M vectors** is the rule-of-thumb line between *"extension on your existing DB"* and *"purpose-built vector store."* *(Rule of thumb, not a hard limit.)*

---

## 🏭 In production

**Geospatial.** Ride-hailing companies match drivers and riders on grids, not raw distance math. Uber built and open-sourced **H3**, a hexagonal hierarchical grid. Hexagons have uniform neighbors: every adjacent cell's center is equally far away, unlike the diagonal neighbors in a square grid [web: h3geo.org]. Redis GEO commands power countless *"nearby"* features, because they're a thin, fast layer over a sorted set. PostGIS is the default when geo data lives next to relational data and you want SQL.

**Time-series.** Prometheus is the observability backbone of the Kubernetes world. It scrapes metrics and stores them in its own local TSDB. At scale, teams pair it with long-term stores (Thanos, Cortex, Mimir) that push old blocks to object storage. InfluxDB and TimescaleDB support IoT and application-metrics workloads. The operational win is always **retention plus rollups**. Dashboards stay fast because they read summaries, and storage stays bounded because raw data expires on a schedule.

**Vectors.** The 2023–2026 RAG boom made vector stores mainstream. An LLM app embeds your documents once and stores the vectors. At query time, it embeds the user's question, retrieves the nearest chunks, and puts them in the prompt <abbr title="[DDIA2 p. 147]">[i]</abbr>. Teams often start with **pgvector**, because it runs in their existing Postgres. They move to Pinecone/Milvus/Qdrant only when scale or query rate demands it.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The three classic traps.**

- **Bolting geo onto a B-tree.** Proposing a `(lat, lng)` index for "drivers near me" is the most common geospatial mistake. It narrows one dimension and scans a planet-wide strip on the other. Name a spatial index (geohash, quadtree, R-tree) instead <abbr title="[DDIA2 p. 146]">[i]</abbr>.
- **Unbounded time-series cardinality.** A TSDB keeps one series for each distinct **combination of tags**. Put something with many distinct values in a tag, like a user ID or a request ID, and the number of series explodes. Memory blows up, and ingestion grinds to a halt. This is *the* production failure of TSDBs.
- **Exact nearest neighbor at scale.** Exact search over millions of vectors costs billions of operations per query. Reach for ANN (HNSW/IVF) and discuss the trade between recall and latency explicitly <abbr title="[DDIA2 p. 148]">[i]</abbr>.

</div>

Three more are worth a sentence each:

- **Geohash boundaries.** If you forget the 3×3 query, you silently drop results near cell edges. That's a correctness bug, not a performance one.
- **Stale embeddings.** If you change your embedding model, *every stored vector is now in a different space*, and you must embed everything again. Treat the choice of model like a migration.
- **Fast isn't the same as right.** If recall is low, users get subtly worse matches, and no error alerts you.

Interviewers' favorite follow-up is *"why not just use your main database?"* The answer always has the same shape. The access pattern (2-D proximity, time-ordered aggregation, or high-dimensional similarity) doesn't fit a one-dimensional sorted index. So you either pay O(n) per query or adopt a store shaped for it.

---

## ✅ Check yourself

```quiz
{"prompt": "You store restaurants with a concatenated B-tree index on (latitude, longitude). A user asks for everything within a small map rectangle. Why is this slow?", "options": ["The B-tree can't do range queries at all", "It narrows on latitude efficiently but must then scan a full longitude strip and filter", "Latitude and longitude can't be stored as numbers", "B-trees only support exact-match lookups, never ranges"], "answer": "It narrows on latitude efficiently but must then scan a full longitude strip and filter"}
```

```quiz
{"prompt": "A team pushes 50,000 metric points per second into Postgres and finds writes and 'last 24h' scans both degrade badly over time. Which property of a purpose-built time-series database most directly fixes the write problem?", "options": ["It stores data as JSON documents", "Append-only, time-partitioned, LSM-style sequential writes instead of scattered random-page updates", "It uses a B-tree with a larger branching factor", "It keeps every row in a single sorted file forever"], "answer": "Append-only, time-partitioned, LSM-style sequential writes instead of scattered random-page updates"}
```

```quiz
{"prompt": "Exact nearest-neighbour search over 10 million 1,536-dimension vectors is too slow for live queries. What does switching to an approximate (ANN) index like HNSW or IVF give up, and what does it gain?", "options": ["Gives up nothing; it is exact but faster", "Gives up some recall (may miss a few true neighbours) in exchange for far lower query cost", "Gives up the ability to store vectors, gaining compression", "Gives up cosine similarity, forcing Euclidean distance only"], "answer": "Gives up some recall (may miss a few true neighbours) in exchange for far lower query cost"}
```

<details>
<summary>Your metrics dashboard was fast for months, then ingestion suddenly collapsed after a deploy. The deploy added a <code>request_id</code> tag to every metric. What happened?</summary>

You created a **cardinality explosion**. A time-series database creates one series per distinct combination of tag values and indexes them in memory. Every request has its own `request_id`. So instead of a limited set of series (one per host × metric), you now create a *new series on essentially every write*. The index fills memory, and ingestion grinds to a halt.

The fix is to use tags only for **low-cardinality** dimensions that you group or filter by, such as host, region, or status_code. Unbounded identifiers belong in logs or a wide event store.

</details>

<details>
<summary>You're designing "find drivers within 2 km." A colleague suggests just computing the distance from the rider to every driver and keeping the closest. When is that actually the right call — and when does it break?</summary>

**It's right when the candidate set is small.** With a few hundred or a few thousand drivers in one city zone, brute force is correct and simpler. You avoid maintaining a whole spatial index.

**It breaks at scale.** Distance-to-everyone is O(n) per query. With hundreds of thousands or millions of points, or a high query rate, you can't afford it. Then you switch to a spatial index (geohash prefix lookup, quadtree, or R-tree), so each query examines only the few cells or rectangles that could contain an answer.

The judgment is about scale and query frequency, not correctness.

</details>

---

## 🔬 PoC — Proof of concepts

Each specialized store this lesson surveys, available as a Postgres extension you can add and query:

- [PostGIS](https://github.com/postgis/postgis) — geospatial types and indexes (R-tree/GiST) on
  PostgreSQL; the standard for *"find things near a point"* without a custom geo database.
- [TimescaleDB](https://github.com/timescale/timescaledb) — time-series on PostgreSQL: hypertables,
  automatic partitioning by time and continuous aggregates.
- [pgvector](https://github.com/pgvector/pgvector) — vector similarity search (HNSW/IVFFlat) in
  Postgres; the embeddings store this lesson describes, without leaving SQL.

---

## 📚 Sources

- DDIA2 ch. 4 pp. 137–138, 145–149 (columnar storage, multidimensional & vector indexes) · DDIA2 p. 120 (LSM append-only write path) · [web: en.wikipedia.org/wiki/Geohash] (geohash precision ladder) · [web: h3geo.org] (Uber H3 hexagonal grid) · [web: arxiv.org/abs/1603.09320] (HNSW, Malkov & Yashunin 2016)
- [web: Neo4j and Apache Doris sizing guides] — <a href="https://neo4j.com/docs/operations-manual/current/performance/vector-index-memory-configuration/" target="_blank" rel="noopener noreferrer">Neo4j</a> (4 bytes × dimensions, plus 8 bytes × M, per vector) and <a href="https://doris.apache.org/docs/4.x/ai/vector-search/resource-estimation" target="_blank" rel="noopener noreferrer">Apache Doris</a> (about 1.3× the raw vectors).
