---
title: "Analytics & Column Stores"
summary: "Why the analytics copy of your data is shaped completely differently — star schemas, column-oriented storage, compression, and the cloud warehouse that separates storage from compute."
essential: true
---

# 📊 Analytics & Column Stores

> **Prerequisites:** [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines), [Data Models](/synapse/system-design-from-first-principles/data-foundations/data-models) | **You'll be able to:** explain why analytics storage is turned on its side into columns; read and design a star schema of facts and dimensions; and reason about column compression, sort order, vectorized execution, and the cloud-warehouse storage/compute split — and say when a row store is still the right call.

---

## 🤷 Why Bother?

A product manager asks a simple question: what was total revenue by product category, for every order in the last year?

The orders live in the checkout database, a well-tuned relational store that serves carts, payments, and inventory thousands of times a second. So the query goes there: `SELECT category, SUM(net_price) FROM orders … GROUP BY category`. The database dutifully begins reading a year of orders.

**Here is what it does under the hood, and why it hurts.**

The database stores each order as a *row*: order ID, customer ID, product ID, timestamp, quantity, price, discount, tax, address, payment method, and more. That's a hundred-odd columns sitting together on disk. It's exactly what checkout wants, because it can fetch one order and get everything in a single read.

But this query needs only two of those columns. To reach `category` and `net_price`, the engine still hauls entire rows off disk, all hundred columns of every one of hundreds of millions of orders, and throws ninety-eight away. **It reads maybe fifty times more data than the answer requires.** Meanwhile, it saturates the disk and buffer cache that checkout depends on, and carts start timing out.

Imagine you want the price of every item in a warehouse, and the only way to get it is to carry each full box to your desk, read the label, and carry it back.

The [foundations lesson](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs) named the fix at the architecture level: analytics gets its own read-only copy, so it can't hurt the transactional system of record. This lesson is about the *shape* of that copy. The fix isn't just *"a second database."* It's a database with a completely different physical layout, where reading two columns of a hundred costs roughly two columns' worth of work. Getting there means turning the table on its side.

---

## 🔄 Intuition first

**The operational/analytical split, in brief.**

- **OLTP** (online transaction processing) is the interactive access pattern. You look up a few records by key, which is a *point query*, and insert, update, or delete based on user input.
- **OLAP** (online analytical processing) is the opposite. One query scans an enormous number of records and computes an aggregate, such as a count, sum, or average. It returns a summary rather than the records themselves <abbr title="[ch. 1 p. 5]">[i]</abbr>.

Operational datasets run gigabytes to terabytes, and analytical ones run terabytes to petabytes. That's because analytics keeps the full *history of events*, while the operational store keeps only the latest *state* <abbr title="[ch. 1 p. 5]">[i]</abbr>.

Analytics gets its data through ETL (extract, transform, load) from the operational systems of record, so by definition it is derived data. That's the whole recap. The [foundations lesson](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs) covers the concept in full.

This lesson adds two structural ideas. Here they are in plain terms, before any detail.

**First, the schema is reorganized around events.**

Analysts don't want your normalized operational tables with their tangle of foreign keys. They want one giant table of *things that happened*, where every sale, click, or page view is its own row. Around it sit small lookup tables that describe the who, what, where, and when. That arrangement is a **star schema**. Analysts deliberately denormalize into it, because it makes their questions easy to write and fast to run.

**Second, the data is stored by column, not by row.**

This one is counterintuitive, so hold the picture in your head. A row store keeps all the values of one row together: order 4711's ID, then its customer, then its product, and so on. A column store keeps all the values of one *column* together: every order's product ID in one place, and every net_price in another.

Think of a stack of paper forms. To total one box on ten thousand forms, you must flip through every form. If someone had copied that one box from all the forms onto a single list, you'd only read the list.

When your query touches five columns out of a hundred, a column store reads those five and ignores the other ninety-five entirely. Everything else in this lesson (compression, sorting, vectorized execution) follows from that one decision paying off.

---

## ⚙️ How it works

### ⭐ Stars and snowflakes: the schema analysts want

Data warehouses are almost always relational. SQL fits analytical queries well, and the graphical BI (business intelligence) tools analysts use generate SQL under the hood <abbr title="[ch. 1 p. 6]">[i]</abbr>. The dominant table layout is the **star schema**, also called dimensional modeling.

At its center sits a **fact table**. Each row is an event that occurred at a particular time: a purchase, a page view, a click <abbr title="[ch. 3 pp. 77–78]">[i]</abbr>. Warehouses record facts as individual events, in as much detail as possible, so analysts can slice them any way they like.

That is exactly why fact tables become enormous. A big enterprise's warehouse may hold many petabytes of transaction history, mostly in fact tables <abbr title="[ch. 3 p. 78]">[i]</abbr>.

**Each column of the fact table is one of two things** <abbr title="[ch. 3 p. 78]">[i]</abbr>:

- an **attribute**, which is a numeric measurement like sale price or quantity;
- a **foreign-key reference** to a **dimension table**.

The dimensions capture the *who, what, where, when, how, and why* of the event: which product, customer, store, and date. Even the date usually gets its own dimension table rather than being stored inline. That way you can record extra facts about a day, such as a public holiday or a promotion period, and join them in <abbr title="[ch. 3 p. 79]">[i]</abbr>.

A receipt works the same way. The receipt is the fact: this item, this price, this moment. The product catalog, the store directory, and the calendar are the dimensions you look things up in.

The name is literal. The fact table sits in the middle, dimension tables surround it, and the foreign keys radiate out like a star's rays <abbr title="[ch. 3 p. 79]">[i]</abbr>. Here is the shape for a grocery retailer's sales warehouse:

```d2
direction: right

classes: {
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
}

fact: "fact_sales  (the fact table)\n———————————\ndate_key       →\nproduct_sk     →\nstore_sk       →\ncustomer_sk    →\npromotion_sk   →\nquantity     (attr)\nnet_price    (attr)\ndiscount     (attr)" {class: svc}

dim_date: "dim_date\n———————\ndate_key\nday_of_week\nis_holiday\nquarter" {class: data}
dim_product: "dim_product\n—————————\nproduct_sk\nname\ncategory\nbrand" {class: data}
dim_store: "dim_store\n————————\nstore_sk\ncity\nregion\nsize_sqft" {class: data}
dim_customer: "dim_customer\n——————————\ncustomer_sk\nsegment\nsignup_date" {class: data}
dim_promotion: "dim_promotion\n———————————\npromotion_sk\nname\nchannel" {class: data}

fact -> dim_date: date_key
fact -> dim_product: product_sk
fact -> dim_store: store_sk
fact -> dim_customer: customer_sk
fact -> dim_promotion: promotion_sk
```

A star schema is made almost entirely of many-to-one relationships: many sales point to one product, one store, one date <abbr title="[ch. 3 p. 79]">[i]</abbr>.

It doesn't represent a multi-item purchase explicitly, either. The fact table simply has one row per product, and each row shares the same customer, store, and timestamp <abbr title="[ch. 3 p. 79]">[i]</abbr>. That's the price of the flat, event-per-row design, and analysts happily pay it.

**The snowflake schema normalizes the dimensions further.** It might break `dim_product` into separate `brand` and `category` sub-tables, for example. It's more normalized than a star, but most teams prefer stars simply because they're *simpler for analysts to work with* <abbr title="[ch. 3 p. 79]">[i]</abbr>.

Warehouse tables run very wide either way. Fact tables frequently exceed a hundred columns, and dimension tables carry every scrap of metadata that might one day be useful <abbr title="[ch. 3 p. 79]">[i]</abbr>.

**Why denormalize at all, when [data-models](/synapse/system-design-from-first-principles/data-foundations/data-models) taught normalization as the disciplined default?**

Because the trade-off flips for analytics. Normalized data is faster to write but slower to read, since references need joins. Denormalized data is faster to read but more expensive to write <abbr title="[ch. 3 p. 74]">[i]</abbr>.

- **Operational systems** are write-heavy and update data in place, so normalization wins there.
- **Analytics** mostly reads, over a log that rarely changes. The write cost barely matters, and the faster reads are pure profit <abbr title="[ch. 3 p. 74]">[i]</abbr>.

Some warehouses push this all the way to **one big table (OBT)**. They fold the dimension columns directly into the fact table, which precomputes every join. That takes more storage and sometimes gives faster queries, and it causes no trouble, because the data doesn't change <abbr title="[ch. 3 p. 79]">[i]</abbr>.

### 🔃 Turning the table on its side: column-oriented storage

The star schema tells us *how the tables relate*. Column storage is about *how one table's bytes sit on disk*, and it's the heart of the lesson.

The motivation is simple: a fact table is often over a hundred columns wide, but a typical analytics query reads only four or five of them, and `SELECT *` is rare in analytics <abbr title="[ch. 3 p. 79; ch. 4 p. 136]">[i]</abbr>.

**Row-oriented storage** is what the OLTP engines from [storage-engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) use. It stores all the values from one row next to each other. So an analytical query must load every row in full, all hundred-plus attributes, and discard what it doesn't need <abbr title="[ch. 4 p. 137]">[i]</abbr>.

**Column-oriented (columnar) storage** does the obvious opposite. DDIA introduces it in one sentence: *"instead of storing all the values from one row together, store all the values from each column together instead"* <abbr title="[ch. 4 p. 137]">[i]</abbr>. Every product ID lands in one file, every net_price in another, every date in a third. A query reads and parses only the columns it references. It doesn't read the rest and filter them out. It never reads them from disk at all.

```mermaid
flowchart TB
  subgraph ROW["Row-oriented — one row's fields stored together"]
    direction LR
    R1["<b>row 1</b><br/>2024-01-01 · P37 · S4 · 3 · $12.00"]
    R2["<b>row 2</b><br/>2024-01-01 · P37 · S9 · 1 · $12.00"]
    R3["<b>row 3</b><br/>2024-01-02 · P88 · S4 · 5 · $ 4.00"]
    R1 --> R2 --> R3
  end
  subgraph COL["Column-oriented — one column's values stored together"]
    direction LR
    C1["<b>date</b><br/>2024-01-01<br/>2024-01-01<br/>2024-01-02"]
    C2["<b>product</b><br/>P37<br/>P37<br/>P88"]
    C3["<b>store</b><br/>S4<br/>S9<br/>S4"]
    C4["<b>qty</b><br/>3<br/>1<br/>5"]
    C5["<b>price</b><br/>$12.00<br/>$12.00<br/>$4.00"]
  end
  ROW -. "same table,<br/>rotated 90°" .-> COL
  classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
  classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
  class R1,R2,R3 data;
  class C1,C2,C3,C4,C5 svc;
```

**The layout rests on one rule: every column stores its rows in the same order** <abbr title="[ch. 4 pp. 137–138]">[i]</abbr>.

Take the 23rd entry of the date column, of the product column, and of the price column. Together they rebuild the 23rd row. No row identifiers tie the columns together, only position. It's like several numbered lists that all describe the same guests: line 23 on each list is the same person.

Real engines don't store a column as one giant petabyte file. They break the table into blocks of thousands to millions of rows and store columns separately *within each block*. Often each block covers a range of timestamps, so a query that filters by date can skip whole blocks before it even looks at columns <abbr title="[ch. 4 p. 138]">[i]</abbr>.

Parquet is the widely used file format that puts this idea on disk. It even supports nested, document-style data through a technique borrowed from Google's Dremel <abbr title="[ch. 4 p. 137]">[i]</abbr>.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**Not to be confused with "wide-column."** Cassandra, HBase, and Bigtable are sometimes called "column-family" or "wide-column" stores, but they are *row-oriented*. They store all of a row's values together. The row can just have thousands of columns, and those columns can vary between rows <abbr title="[ch. 4 p. 140]">[i]</abbr>. That's an idea about the data model, not the column-*oriented* physical layout described here. The names sound alike, but the concepts are unrelated.

</div>

### 🗜️ Why columns compress, and why compression makes scans fast

Splitting data into columns makes something easy that a row store struggles with. **The values in one column are often extremely repetitive**, and repetitive data compresses beautifully <abbr title="[ch. 4 p. 139]">[i]</abbr>.

A retailer might have a hundred thousand distinct products but sell billions of units. So the product column holds billions of entries drawn from a vocabulary of a hundred thousand values <abbr title="[ch. 4 p. 139]">[i]</abbr>.

**Bitmap encoding** is the technique DDIA highlights for warehouses. Take a column with *n* distinct values and turn it into *n* bitmaps, one per distinct value. Each bitmap has one bit per row, set to 1 where that row holds that value <abbr title="[ch. 4 p. 139]">[i]</abbr>. When there are few distinct values relative to the number of rows, this is remarkably compact.

**Run-length encoding** goes further when a bitmap is *sparse*, meaning mostly zeros, as it will be when a value is rare. Instead of `0,0,0,0,0,0,0,0,1,0,…`, you store the run lengths: *"eight zeros, one, …"* <abbr title="[ch. 4 pp. 139–140]">[i]</abbr>. (Roaring bitmaps go further still, and switch representations to pick whichever is smallest for each chunk <abbr title="[ch. 4 p. 140]">[i]</abbr>.)

Two payoffs follow, and people often miss the second:

1. **You save space.** This is the obvious one.
2. **Bitmap-encoded columns turn analytical filters into bitwise operations.** A `WHERE product_sk IN (30, 68, 69)` becomes a bitwise OR of three bitmaps. A `WHERE a AND b` becomes a bitwise AND of two. The *k*th bit of every column's bitmap refers to the same row *k*, so those ANDs and ORs line up for free <abbr title="[ch. 4 p. 140]">[i]</abbr>.

Picture two punched cards with a hole for each matching row. Stack them and hold them up to the light, and the light shines only through rows that match both.

Bitwise AND/OR over packed bits is about the cheapest thing a CPU can do, and it handles many rows per instruction. So compression here does more than save disk. It turns filtering into work the processor does extremely fast.

That flips the usual relationship, and it's worth stating outright. **In a row store, compression fights the CPU, because you decompress before you can use the data. In a columnar analytics engine, compression *helps* the CPU.** Scans read less off disk *and* run their filters directly on the compact encoded form.

### 🔤 Sort order as a (free) index

Rows in a column store don't have to be in any particular order, and insertion order is easiest <abbr title="[ch. 4 p. 140]">[i]</abbr>. But an administrator can *choose* to sort the whole table by one or more columns, and this acts as a kind of index.

There is one subtlety. You can't sort each column independently, because that would scramble the shared positions that rebuild the rows. You sort the table as a whole, and every column gets reordered together <abbr title="[ch. 4 p. 140]">[i]</abbr>.

Sorting buys you two things:

- **Faster range scans.** Pick `date_key` as the first sort key, and a query for *"last month's sales"* scans only the relevant contiguous stretch of rows instead of the whole table <abbr title="[ch. 4 pp. 140–141]">[i]</abbr>. Add a second sort key like `product_sk`, and rows sharing a date are further grouped by product.
- **Much better compression.** A first sort key with few distinct values produces long runs of identical values. Sort by date, and every row for a given day is adjacent. Run-length encoding then crushes that column to a few kilobytes, even across billions of rows <abbr title="[ch. 4 p. 141]">[i]</abbr>. The effect is strongest on the first sort key and fades for later columns, which are only locally ordered <abbr title="[ch. 4 p. 141]">[i]</abbr>.

Choosing the sort order is therefore a genuine design decision, and you tune it to your most common queries.

### ✍️ How writes get into a column store

All this compression and sorting seems to make writes impossible, and for single-row writes, it nearly does. Insert one row into a sorted, compressed columnar table, and you'd rewrite every column from that position onward <abbr title="[ch. 4 p. 141]">[i]</abbr>.

So column stores don't do that. Warehouse writes are typically bulk ETL loads, which spread the cost of the rewrite across millions of rows at once <abbr title="[ch. 4 p. 141]">[i]</abbr>.

For the writes that do trickle in, column stores borrow the exact trick from [storage-engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines), a **log-structured** approach <abbr title="[ch. 4 p. 141]">[i]</abbr>:

1. Incoming writes go first to a row-oriented, sorted, in-memory store. It's an LSM-tree's memtable by another name.
2. Periodically, the engine merges that store in bulk with the on-disk column files to produce new immutable column files. Object storage suits this, because you only ever write whole new files and never change one in place.
3. Queries read *both* the on-disk columns and the recent in-memory writes. So an insert, update, or delete takes effect immediately, even though the compressed on-disk columns are untouched.

Snowflake, Vertica, Pinot, and Druid all work this way <abbr title="[ch. 4 p. 141]">[i]</abbr>. If the mechanism feels familiar, that's the point. Analytics reuses the write machinery you already met and adds a columnar layout on top to speed up reads.

### 🏎️ Making the scan CPU-bound: vectorization and compilation (expert)

Once columns are compressed and the right blocks are loaded, the bottleneck shifts. For a query scanning millions of rows, CPU time matters as much as disk reads, and a naive engine wastes it badly <abbr title="[ch. 4 p. 142]">[i]</abbr>.

A SQL query compiles into a plan of **operators** (stages), possibly spread across machines to run in parallel. The naive operator interprets the query row by row and decides again what to do at every single value. That's far too slow across millions of them <abbr title="[ch. 4 p. 142]">[i]</abbr>.

It's like a cook who re-reads the whole recipe before chopping each carrot.

DDIA presents two techniques that fix this:

- **Vectorized processing** keeps interpreting the query, but it processes column values in *batches* through predefined operators. Hand a chunk of a column plus a constant to an equality operator, and you get back a bitmap. AND two bitmaps, and you get their intersection <abbr title="[ch. 4 pp. 142–143]">[i]</abbr>.
- **Query compilation** generates custom code for the specific query and compiles it to machine code, often through LLVM (a compiler toolkit) and just in time, as the JVM does. It then runs that code over the in-memory columns <abbr title="[ch. 4 p. 142]">[i]</abbr>.

The implementations differ, and both are used in production. They win by exploiting the same CPU properties <abbr title="[ch. 4 p. 143]">[i]</abbr>:

- sequential memory access, so there are few cache misses;
- tight inner loops, so there are few branch mispredictions;
- parallelism across threads and through SIMD, where one instruction works on many values at once;
- most critically, the ability to **operate directly on compressed column data without decoding it first**.

That last point is where *"compression helps the CPU"* pays off, down at the level of single instructions.

### 🧊 Precomputing answers: materialized views and data cubes

The last optimization trades storage for speed by computing results in advance. There are two kinds of view <abbr title="[ch. 4 p. 143]">[i]</abbr>:

- A **virtual view** is just a query shortcut, which the database expands when you read it.
- A **materialized view** is an actual copy of the query's results, written to disk.

You must refresh a materialized view when the underlying data changes. That's more write work in exchange for much faster repeated reads. Some databases update them automatically, and specialized systems like Materialize exist to do exactly that <abbr title="[ch. 4 pp. 143–144]">[i]</abbr>.

A **data cube** (OLAP cube) is the classic case: a materialized grid of aggregates grouped by dimensions <abbr title="[ch. 4 p. 144]">[i]</abbr>.

Picture a spreadsheet with dates down one side and products across the top, where each cell holds the SUM of net_price for that combination. Sum along a row or a column to summarize by date alone, or by product alone. With the totals computed in advance, *"total sales per store yesterday"* needs no row scan, because the answer sits in a cell <abbr title="[ch. 4 p. 144]">[i]</abbr>.

The catch is flexibility. A cube only answers along the dimensions you chose. Ask something it didn't anticipate, like *"total sales for items over \$100,"* where price isn't a dimension, and it can't help <abbr title="[ch. 4 pp. 144–145]">[i]</abbr>.

So warehouses keep the raw fact data as the source of truth and use cubes only as a *boost* for common, expensive queries <abbr title="[ch. 4 pp. 144–145]">[i]</abbr>.

### ☁️ The cloud warehouse: separating storage from compute

Everything above describes the *engine*. The modern deployment wraps it in a cloud architecture that is a design lesson of its own.

- **Traditional on-premises warehouses** (Teradata, Vertica, SAP HANA) bundled storage and query processing on the same machines.
- **Cloud-only warehouses** (BigQuery, Amazon Redshift, Snowflake) use object storage and serverless compute instead. Their defining move is to **decouple query compute from storage**. The data lives in object storage, so storage and compute scale independently <abbr title="[ch. 4 p. 135]">[i]</abbr>.

This is the same pattern the [foundations lesson](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs) introduced, applied to analytics. It's why cloud warehouses are so much more elastic than the on-prem generation. Bursty analytics, with a heavy parallel query followed by idle time, is the ideal fit. You start a large compute fleet for a big scan and return it when done, and you never move the underlying data.

The same forces broke the monolithic warehouse into swappable layers, especially in the open-source data-lake world <abbr title="[ch. 4 p. 135]">[i]</abbr>:

| Layer | What it does | Examples |
| --- | --- | --- |
| Query engine | Parses SQL, optimizes into a plan, executes (often distributed) | Trino, Presto, DataFusion, Spark, Flink |
| Storage format | Encodes table rows as bytes in a file, usually in object storage | Parquet, ORC, Lance, Nimble |
| Table format | Since those files are immutable, defines which files make up a table (plus schema, time travel, GC, transactions) | Apache Iceberg, Delta Lake |
| Data catalog | Defines which tables a database contains (create/rename/drop) | Snowflake Polaris, Databricks Unity Catalog |

Splitting these layers isn't only about elasticity. If you run the catalog as a standalone REST service, for instance, governance tools can reach the metadata directly <abbr title="[ch. 4 p. 136]">[i]</abbr>.

People call this layered stack on object storage *"the modern data lakehouse."* A table format like Iceberg or Delta Lake adds transactions and *time travel* (querying the table as it existed earlier) on top of immutable files. The whole thing is a direct descendant of the column-store ideas in this lesson.

---

## ⚖️ Trade-offs

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Column-oriented storage | Reads only the columns a query touches; excellent compression; CPU-friendly scans | Terrible at single-row point access and single-row writes; whole-row fetches are scattered | Analytical scans over a few of many columns — OLAP |
| Row-oriented storage | Fetch a whole record in one read; cheap in-place single-row writes | Analytical scans haul entire rows and discard most columns | Point queries and record-level CRUD — OLTP |
| Star schema (denormalized) | Simple for analysts; fast reads; the join is mostly precomputed by design | More storage; the fact table restates dimension keys on every row | Standard warehouse modeling; analyst-facing BI (snowflake only when dimension duplication genuinely hurts) |
| Sort order on a column | Skip-scan by the sort key; dramatically better compression via long runs | You get *one* physical sort order per table; must match your dominant query | A dominant filter/range column (usually a timestamp) |
| Materialized view / data cube | Common expensive queries answered with no scan | Extra storage; refresh cost on every underlying change; cube fixes its dimensions | A handful of hot, predictable aggregations over stable data |
| Cloud warehouse (storage/compute split) | Independent elastic scaling; pay compute only when querying | Network between compute and object storage; per-query billing to watch | Bursty analytics; large history; elastic demand |

---

## 🔢 Numbers that matter

These figures make the case for columnar storage obvious. Carry them into any analytics design:

- **A fact table runs to trillions of rows and petabytes; dimension tables are millions of rows.** Fact tables are often **100+ columns wide** <abbr title="[ch. 3 pp. 78–79; ch. 4 p. 136]">[i]</abbr>. That imbalance is the whole reason the star schema and column storage exist.
- **A typical analytics query reads only about four or five columns** of that 100+ column table <abbr title="[ch. 4 p. 136]">[i]</abbr>. That ratio, ~5 of 100, is the entire economic argument for columnar storage. A row store pays for the full 100 every time.
- **~100,000 distinct products vs. billions of sales.** Few distinct values in a huge column is exactly what makes bitmap and run-length encoding so effective <abbr title="[ch. 4 p. 139]">[i]</abbr>.
- **Operational datasets: GB–TB. Analytical datasets: TB–PB** <abbr title="[ch. 1 p. 5]">[i]</abbr>. That's three orders of magnitude more history on the analytical side, because it keeps events, not just current state.

To practice estimating data volume and query load before you choose a layout, see [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).

---

## 🏭 In production

**The column-store idea is everywhere analytics runs** <abbr title="[ch. 4 p. 138]">[i]</abbr>:

- **Engines:** Snowflake, DuckDB, Apache Pinot, and Druid.
- **On-disk formats:** Parquet, ORC, Lance, and Nimble.
- **In memory:** Apache Arrow (and, informally, Pandas/NumPy).
- **Time-series systems:** InfluxDB's IOx and TimescaleDB lean on it too.

*"Parquet on S3 queried by Trino"* is exactly the layered, object-storage-backed column store this lesson described.

**The cloud-native generation is where the storage/compute split shows its commercial value.**

Snowflake, BigQuery, and Redshift store the bytes in object storage and rent out compute separately. A team can run a monster quarter-end query on a huge cluster and pay for those minutes only. Then it drops back to a small warehouse for daily dashboards <abbr title="[ch. 4 p. 135]">[i]</abbr>.

The open-source world rebuilt the same capabilities from the swappable layers above (Trino, Parquet, Iceberg, a standalone catalog). That's what people now call the *"lakehouse,"* and it's the current center of gravity for analytics engineering. Immutable columnar files plus a thin metadata layer turned out to beat a monolithic warehouse box.

**Not all analytics is batch and high-throughput.**

- **Real-time / product-analytics** systems (Pinot, Druid, ClickHouse) run aggregating workloads *inside* user-facing products. They ingest continuously and optimize for low-latency responses rather than overnight throughput <abbr title="[ch. 1 p. 6]">[i]</abbr>. They still use columnar storage and the same write path of an in-memory buffer plus immutable files. They're just tuned for data that is seconds old and feeds a live dashboard.
- **HTAP** systems (SAP HANA, SingleStore, SQL Server) promise OLTP and OLAP in one product. But even these typically turn out to be a row-oriented engine and a column-oriented engine behind a shared SQL interface. That's the clearest evidence that the two workloads genuinely want different physical layouts <abbr title="[ch. 4 p. 135]">[i]</abbr>.

---

## 🪤 Pitfalls & interview traps

**Running analytics on the OLTP primary "just this once."** This is the opening story, and it's the single most common self-inflicted outage in this space. It seems harmless, because it's one query. But a full-table aggregate on a row store reads every column of every row, and it saturates the disk and buffer cache the transactional workload depends on.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **"I'll just run the report against production — it's read-only, it can't hurt anything."** Read-only doesn't mean resource-free. A heavy OLAP scan on a row-oriented OLTP database competes for exactly the I/O bandwidth and cache that live traffic needs. The row layout also forces it to read far more than it uses.

The fix is never "add another index" or "ask the analyst to be careful." It's a *separate, differently shaped copy*: a warehouse, or a read replica feeding one.

If an interviewer floats "can't we just query the primary for the dashboard?", the senior answer names this failure mode and the columnar copy that resolves it.

</div>

**Confusing *"column-family"* (wide-column) with "column-oriented."** Cassandra and HBase are wide-column stores, and they are *row-oriented*. Mixing these up is a beginner trap that reads as sloppiness in an interview <abbr title="[ch. 4 p. 140]">[i]</abbr>. *"Wide-column"* is a flexible data model; *"column-oriented"* is a physical disk layout for scans. If someone asks *"is Cassandra a column store?"*, the precise answer is *"it's wide-column — a row-oriented model, not the columnar analytics layout."*

**Expecting a column store to serve point lookups.** To fetch one complete row, it must seek into every column file and reassemble the pieces. A row store does that in a single read. Column stores are built for wide scans over few columns, not *"give me this one order in full."* Using one as an operational database is the mirror image of running analytics on OLTP.

**Assuming denormalization is always wrong.** [Data-models](/synapse/system-design-from-first-principles/data-foundations/data-models) rightly teaches normalization as the operational default, and a candidate who parrots *"always normalize"* gets caught here. In analytics the trade-off flips, because the log rarely changes, writes come in bulk, and reads dominate. So the star schema (and even one-big-table) denormalizes *on purpose*, and it's the correct call <abbr title="[ch. 3 pp. 74, 79]">[i]</abbr>.

**Forgetting a materialized view or cube must be refreshed.** A precomputed aggregate is derived data that you must keep in sync, exactly like a cache. It speeds up reads but adds write cost and staleness. A cube also answers only along its chosen dimensions, so it's a boost over raw data, never a replacement <abbr title="[ch. 4 pp. 143–145]">[i]</abbr>.

---

## ✅ Check yourself

```quiz
{"prompt": "A fact table has 120 columns and billions of rows. An analytics query reads just 4 of those columns and aggregates them. Why does column-oriented storage make this dramatically cheaper than a row store?", "options": ["The column store reads only the 4 columns the query references and never touches the other 116, whereas a row store must load every full row and discard the unused columns", "The column store has fewer rows because columns are deduplicated across the table", "The column store keeps the entire table in RAM, so no disk reads are needed", "The column store automatically converts the query to a point lookup by primary key"], "answer": "The column store reads only the 4 columns the query references and never touches the other 116, whereas a row store must load every full row and discard the unused columns"}
```

```quiz
{"prompt": "In a star schema, which statement is correct?", "options": ["The fact table holds one row per event and references small dimension tables via foreign keys; it's denormalized on purpose because analytics is read-heavy over near-immutable data", "The dimension tables hold the events and the fact table holds descriptive metadata", "A star schema is more normalized than a snowflake schema", "Star schemas forbid storing any numeric attributes directly in the fact table"], "answer": "The fact table holds one row per event and references small dimension tables via foreign keys; it's denormalized on purpose because analytics is read-heavy over near-immutable data"}
```

```quiz
{"prompt": "Why does choosing a low-cardinality first sort key (e.g. date) both speed up range scans AND improve compression in a column store?", "options": ["Sorting groups equal values into long contiguous runs, so range queries scan only the relevant stretch and run-length encoding crushes those runs to a few KB", "Sorting removes duplicate rows, shrinking the table before it is stored", "Sorting lets each column be ordered independently, so every column compresses separately", "Sorting converts the column store into a row store, which compresses better"], "answer": "Sorting groups equal values into long contiguous runs, so range queries scan only the relevant stretch and run-length encoding crushes those runs to a few KB"}
```

```quiz
{"prompt": "A cloud warehouse like Snowflake or BigQuery 'separates storage from compute.' What concrete advantage does that give an analytics team with bursty query load?", "options": ["Data sits in object storage, so a large compute cluster can be spun up for a heavy query and released afterward — paying for that compute only while it runs — without moving the data", "It eliminates the need for a query engine, since object storage runs the SQL itself", "It makes single-row OLTP writes as fast as a relational database", "It guarantees every query result is precomputed, so no scanning ever happens"], "answer": "Data sits in object storage, so a large compute cluster can be spun up for a heavy query and released afterward — paying for that compute only while it runs — without moving the data"}
```

**1.** Bitmap encoding turns a column with *n* distinct values into *n* bitmaps of one bit per row. Explain why this makes a filter like `WHERE product_sk IN (30, 68, 69)` fast — and what property of the bitmaps makes combining conditions across *different* columns work.

<details><summary>Answer</summary>

**Why the filter is fast.** Each distinct value of `product_sk` has its own bitmap, with one bit per row, set where that row holds that value. To answer `IN (30, 68, 69)`, the engine takes the bitmaps for 30, 68, and 69 and ORs them together. A bitwise OR over packed bits is one of the cheapest and most parallel operations a CPU can perform. The result is a bitmap marking every matching row.

**Why combining columns works.** The bitmaps are aligned by position: the *k*th bit of *every* column's bitmap refers to the same row *k*. So a `product_sk IN (…) AND store_sk = 4` is a bitwise OR (within product) followed by a bitwise AND (against the store bitmap). The bits line up without any join or row identifier.

Sparse bitmaps are run-length encoded as well, and AND/OR still work efficiently on the encoded form <abbr title="[ch. 4 p. 140]">[i]</abbr>.

</details>

**2.** Column stores are famously hostile to single-row inserts, yet Snowflake and Druid let you insert a row and see it in query results immediately. How is that reconciled?

<details><summary>Answer</summary>

Inserting one row directly into sorted, compressed column files would force a rewrite of every column from that position onward, so column stores don't do it. Instead they use a log-structured write path, exactly like an LSM-tree's memtable:

1. Incoming writes go to a row-oriented, sorted, in-memory store first.
2. The engine periodically merges that buffer in bulk with the on-disk column files, producing new immutable column files. That suits object storage, since you only ever write whole new files.
3. Queries read *both* the on-disk columns and the recent in-memory writes, and combine them.

So the new row appears immediately, even though the compressed on-disk columns stay untouched until the next bulk merge <abbr title="[ch. 4 p. 141]">[i]</abbr>.

</details>

**3.** Your team wants sub-second *"total sales per store, per day"* on a dashboard, refreshed continuously. Would you reach for a data cube, and what's the catch you'd flag?

<details><summary>Answer</summary>

Yes. That query is a fixed aggregation along two dimensions (store × day), which is exactly what a data cube precomputes. The answer sits in a cell and needs no row scan, so sub-second response is easy <abbr title="[ch. 4 p. 144]">[i]</abbr>.

There are two catches to flag:

- **Refresh cost.** A cube is derived data, so every underlying change means recomputing the affected cells. "Continuously refreshed" is therefore a real write cost. A materialized-view/real-time system, or a Pinot/Druid-style engine, may fit better than a batch cube.
- **Fixed dimensions.** A cube can only answer along its chosen dimensions. The moment someone asks for a variant it didn't anticipate, like "sales of items over \$100," where price isn't a dimension, it can't help. So you keep the raw fact data as the source of truth and treat the cube as a boost, not a replacement <abbr title="[ch. 4 pp. 144–145]">[i]</abbr>.

</details>

---

## 🔬 PoC — Proof of concepts

The column-oriented storage and analytical engines this lesson describes, in open source you can run:

- [Apache Parquet](https://github.com/apache/parquet-format) — the format specification itself:
  column chunks, row groups, encodings and page statistics, which is where the analytics speed
  actually comes from.
- [DuckDB](https://github.com/duckdb/duckdb) — an embeddable column store you can `pip install` and
  point at a Parquet file. It's the fastest way to *feel* the difference from a row store on your own
  laptop.
- [ClickHouse](https://github.com/ClickHouse/ClickHouse) — a production column-oriented DBMS built for
  real-time analytics over billions of rows; the scale end of the same idea.

---

## 📚 Sources

- DDIA2 ch. 4 pp. 134–146 (cloud data warehouses & storage/compute separation; column-oriented storage; bitmap & run-length compression; sort order; log-structured writes to column stores; query compilation & vectorization; materialized views & data cubes; wide-column vs column-oriented)
- DDIA2 ch. 3 pp. 77–80 (star & snowflake schemas; fact vs dimension tables; one big table; normalization/denormalization trade-off for analytics)
- DDIA2 ch. 1 pp. 3–10 (OLTP vs OLAP recap; data warehousing, ETL, and data lakes; real-time analytics; HTAP)
