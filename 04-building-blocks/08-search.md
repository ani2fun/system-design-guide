---
title: "Search"
summary: "Finding documents by their content, not their key: the inverted index from first principles, the analysis pipeline that decides recall, relevance scoring, and how Lucene/Elasticsearch keep it all in sync."
essential: true
---

# 🔎 Search

> **Prerequisites:** [Indexing](/synapse/system-design-from-first-principles/data-foundations/indexing), [Data Models](/synapse/system-design-from-first-principles/data-foundations/data-models) | **You'll be able to:** explain why an ordinary B-tree index cannot answer *"which documents contain this word"*; build an inverted index in your head and turn a multi-word query into set operations on posting lists; and reason about analysis, relevance scoring, segment merges, and index-sync lag well enough to decide when Elasticsearch earns its keep.

---

## 🤷 Why Bother?

You have a table of a million product reviews. The `title` column has a B-tree index, so `WHERE title = 'Great sound, terrible battery'` is instant, and `WHERE title LIKE 'Great%'` is fast too. Now the product manager asks for the feature every user actually wants: a search box. Type `battery`, and get every review that *mentions* battery, anywhere in the title or body.

**The index you already have can't do it.**

`WHERE body LIKE '%battery%'` starts with a wildcard, so it cannot use the B-tree at all. A B-tree keeps keys **sorted**. A prefix query like `Great%` works because everything starting with `Great` sits together in that order (see [Indexing](/synapse/system-design-from-first-principles/data-foundations/indexing)). But `%battery%` fixes no prefix. The word could start at character 1 or character 900 of the body, and sorting whole documents doesn't group the ones that contain `battery` somewhere in the middle.

So the database reads every row and scans its text. That's a full table scan with a substring match on top: O(n) in documents times O(m) in document length. It gets worse with every review you add.

**You can't tune your way out of this *with the same kind of index*.** The B-tree answers *"find the document whose key is X."* Search asks the reverse: *"find the documents that contain X."* That needs a different data structure, built from the words and pointing back at the documents. It's called an **inverted index**, and it sits at the heart of full-text search engines, from the one inside your email app to Google.

---

## 💡 Intuition first

Think about the index at the back of a textbook. You don't read all 600 pages hunting for *"mitochondria."* You find the entry `mitochondria` in the index, and it hands you a little list: *pages 88, 141, 142, 301*. The book is organized by page number. The index turns that around: it's organized by **term**, and each term points to the places it appears.

An inverted index is exactly that, for a collection of documents. You store each distinct word once, and next to it the list of document IDs that contain it. That list is called a **posting list**:

```
battery  → [3, 7, 12, 88, 141, ...]
great    → [1, 3, 7, 12, ...]
terrible → [3, 88, 205, ...]
```

Now `battery` isn't a scan of a million documents. It's a single lookup that returns a ready-made list. The name says it all. A normal (forward) index maps document → its words, and we invert that to map word → its documents <abbr title="[p. 146]">[i]</abbr>.

**It gets better when you search for *more than one word*.**

- **Documents with both `great` *and* `battery`?** Fetch the two posting lists and **intersect** them: keep only the IDs present in both.
- **Documents with `great` *or* `terrible`?** Take the **union** of the lists.

A multi-word query has become a set operation over a few lists. To intersect two sorted lists, you walk through both with two pointers and keep the matches. DDIA describes an even faster form.

When document IDs are sequential, you can store posting lists as bitmaps. Then *"find documents with both terms"* is literally a **bitwise AND** of two bitmaps, and it's efficient even when they're run-length encoded <abbr title="[pp. 146–147]">[i]</abbr>.

If you remember one sentence, make it this: *an inverted index maps each word to the documents that contain it, so a query is a set operation on lists instead of a scan of documents.* The rest of the lesson covers the two hard parts that sentence hides: deciding *what counts as a word* (analysis), and deciding *which matches to show first* (relevance). It also covers how real systems store and sync all this.

---

## ⚙️ How it works

### 🧪 Building the index: the analysis pipeline

Before you can index a document, you must chop its text into terms, and *how* you chop decides which searches can ever succeed. This is **analysis**. It runs as a small pipeline on the documents when you index them, and on the query when someone searches. Both must use the *same* pipeline, or they won't match.

A typical pipeline has four stages:

1. **Tokenize.** Split the raw text into words. `"Great sound, terrible battery!"` becomes `["Great", "sound", "terrible", "battery"]`. This depends on the language. Splitting English on spaces is easy, but Chinese has no spaces, and German glues nouns together <abbr title="[p. 146]">[i]</abbr>.
2. **Lowercase (normalize).** `Great` → `great`, so a search for `great` matches a title that shouted `GREAT`. Normalizing also removes accents (`café` → `cafe`) and evens out other quirks of character width and case.
3. **Stem or lemmatize.** Reduce words to a root so related forms match. A stemmer chops endings: `batteries`, `battery` → `batteri`. A lemmatizer uses a dictionary, so it can also map irregular forms: `running`, `ran`, `runs` → `run`. Now a search for `battery` finds a review that wrote `batteries`.
4. **Remove stopwords (optional).** Drop very common words (`the`, `a`, `is`, `and`) that appear in nearly every document and tell you almost nothing. This shrinks the index and speeds up queries. But it breaks phrase queries like `"to be or not to be"`, so modern engines often keep stopwords and rely on scoring instead.

**The key insight: analysis decides recall.** Recall asks whether you found everything you should have. Suppose your pipeline stems `batteries` to `batteri` when indexing, but your query analyzer doesn't. The query looks up `batteries`, finds no such term, and returns nothing, even though the document is right there. You fix your recall the moment you choose the analyzer, long before any scoring runs.

No choice is neutral. An aggressive stemmer finds more but risks false matches, because `university` and `universe` can share a stem. No stemmer at all misses `batteries` when the user typed `battery`.

Here is the whole path in one picture. Documents flow through analysis into the index, and a two-word query fetches two posting lists and intersects them:

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

docs: "Documents" {
  d1: "doc 1: 'Great sound'" {class: client}
  d3: "doc 3: 'Great battery, terrible app'" {class: client}
  d7: "doc 7: 'Batteries last'" {class: client}
}

analysis: "Analysis pipeline\n(tokenize → lowercase → stem → stopwords)" {class: svc}

index: "Inverted index (term → posting list)" {
  t1: "great    → [1, 3]" {class: data}
  t2: "sound    → [1]" {class: data}
  t3: "batteri  → [3, 7]" {class: data}
  t4: "terribl  → [3]" {class: data}
  t5: "app      → [3]" {class: data}
}

query: "Query: 'great battery'\n→ analyze → [great, batteri]" {class: async}
result: "great:[1,3] ∩ batteri:[3,7]\n= [3]" {class: async}

docs.d1 -> analysis
docs.d3 -> analysis
docs.d7 -> analysis
analysis -> index: emit terms

query -> index: look up each term
index.t1 -> result: "fetch [1,3]"
index.t3 -> result: "fetch [3,7]"
```

The intersection `[1,3] ∩ [3,7] = [3]` is the answer: only document 3 contains both words. Notice that `battery` matched document 7 (`Batteries last`) *only because* both were stemmed to `batteri`. Analysis, not scoring, decided the recall.

### 🏅 Ranking the matches: relevance scoring

Intersection tells you *which* documents match. It doesn't tell you which to show first, and for a search box, that order is the product. A query for `battery life` might match ten thousand reviews, and the user reads three.

Relevance scoring rests on two ideas you already believe:

- **Term frequency (TF).** A review that says `battery` five times is probably more about batteries than one that says it once. More occurrences mean a higher score, but each extra one adds less.
- **Inverse document frequency (IDF).** A **rare** term tells you more than a common one. In `battery life`, the word `battery` narrows things down far more than `life`, which appears everywhere. IDF weights each term by how rare it is across the whole collection. This is why stopwords barely affect scores even if you keep them: `the` has an IDF near zero.

If you describe a stranger to a friend, *"she has two arms"* doesn't help, but *"she has a parrot on her shoulder"* does. That's IDF.

Combine the two, and you have the classic **TF-IDF** family of scoring. The modern default in Lucene and Elasticsearch is **BM25**, which refines TF-IDF in two ways `[web: Lucene BM25Similarity docs, lucene.apache.org]`:

- **Saturation:** repeated terms add less and less, so the 20th occurrence barely beats the 10th.
- **Length normalization:** the score adjusts for document length, so a 10,000-word article doesn't outrank a tight 50-word review just because it has more room to repeat the term.

You don't need the exact formula or its `k1`/`b` settings. Remember the *shape*: **rarer terms matter more, repeated terms matter with diminishing returns, and longer documents are penalized for length.**

> DDIA covers the inverted-index *data structure* thoroughly but leaves relevance ranking out, treating it as a specialty of information retrieval <abbr title="[p. 146]">[i]</abbr>. The TF-IDF and BM25 material here is well-established consensus from web sources, not from DDIA.

### 🗄️ How Lucene and Elasticsearch actually store this

An inverted index sounds like a hash map, but you can't just change a live hash map on disk under a flood of reads and writes. Lucene, the library inside Elasticsearch and Solr, borrows the exact trick from the [storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) lesson. It stores terms and posting lists in **SSTable-like sorted files and merges them with the log-structured (LSM) approach** <abbr title="[p. 147]">[i]</abbr>.

Concretely, Lucene writes **immutable segments**. It analyzes a batch of new documents and writes them out as a new, self-contained mini-index: sorted, compressed, and never modified again. You get the LSM benefits: sequential writes, no changes in place, easy crash recovery (just discard a half-written segment), and cheap snapshots. Interviewers love three consequences:

- **A search must consult every segment.** Each segment is its own little inverted index, so a query runs against all of them and merges the results, like an LSM read checking every SSTable. More segments mean slower reads.
- **Background merges keep the number of segments down.** A process periodically combines many small segments into fewer large ones. It's Lucene's version of LSM **compaction**. This is when deleted and updated documents finally get cleaned up.
- **Deletes and updates don't change anything in place.** A **delete** just marks the document dead with a tombstone, and a later merge reclaims the space. An **update** marks the old version dead and writes a new copy into a new segment. That's why **updates cost more than fresh inserts** in Elasticsearch.

Elasticsearch wraps Lucene in a distributed cluster. It splits an index into **shards**, and each shard is a full Lucene index. It replicates shards for availability and read throughput. A query runs in two phases:

1. The *query phase* asks every shard for its top-ranked document IDs.
2. The *fetch phase* retrieves the actual documents for the winners.

Hold the nesting in your head: **index → shards → Lucene segments → inverted index + posting lists.**

### 🔄 Keeping the index in sync with the source of truth

This fact trips up more designs than any detail of scoring: **Elasticsearch is almost never your source of truth.** Your authoritative data lives in Postgres or DynamoDB. Elasticsearch is a derived, query-optimized *copy*. So every write to the primary store must also reach the search index, and you have a synchronization problem.

There are two ways to do it, and one of them is a trap.

**The trap is a dual write.** Your application writes to Postgres *and* to Elasticsearch in the same request. It works in the demo and fails in production, because the two writes are not atomic. Suppose the Postgres commit succeeds and the Elasticsearch call times out. The two stores now disagree. A document exists in your database that search will never find, and there's no transaction to roll either back.

**The robust way is change data capture (CDC).** The primary database already writes a change log (Postgres's write-ahead log, DynamoDB Streams). You treat that log as the single, ordered source of truth. A stream processor reads the changes and applies each one to the search index:

1. The primary commits once, atomically.
2. CDC reads the change from the log.
3. The indexer applies the changes to Elasticsearch in order.

If the indexer falls behind or crashes, it resumes from its last offset and catches up. Nothing is lost, because the log is the truth.

```mermaid
flowchart LR
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge   fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc    fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data   fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef async  fill:#f3e8ff,stroke:#9333ea,color:#581c87;

    APP[Application: writes once]:::svc -->|commit| DB[(Primary store<br/>Postgres / DynamoDB<br/>source of truth)]:::data
    DB -->|change log<br/>WAL / Streams| CDC[CDC connector]:::async
    CDC -->|ordered change events| IDX[Indexer<br/>analyze + build terms]:::svc
    IDX -->|upsert / tombstone| ES[(Elasticsearch<br/>derived search index)]:::data
    USER[User query]:::client -->|search| ES

    DB -.->|"dual write (avoid):<br/>non-atomic, drifts"| ES
```

The dashed arrow is the dual write; you should be able to name it and reject it. The solid path (primary → change log → CDC → indexer → search index) is the answer.

Even done right, it costs you **lag**. The search index is *eventually* consistent with the primary, usually sub-second to seconds behind. A document you just wrote may not be findable for a moment. That's usually fine, but sometimes you have to design around it (*"why didn't my new post show up in search immediately?"*).

### 🫥 Fuzzy matching for typos

Users misspell things. A search for `battriy` should still find batteries, but the inverted index looks up exact terms, so it finds nothing.

The fix is **fuzzy matching within an edit distance**. Two terms match if you can turn one into the other with at most *k* single-character edits (insert, delete, substitute). Lucene does this efficiently.

It compiles the query term into a **Levenshtein automaton**, a small state machine that accepts exactly the terms within edit distance *k*. It then runs that against the sorted term dictionary to find all close terms at once <abbr title="[p. 147]">[i]</abbr>.

A related tool for substring and regex search is **n-grams**. You index every substring of length *n*; the trigrams of `hello` are `hel`, `ell`, `llo`. You can then match any substring, at the cost of a much larger index <abbr title="[p. 147]">[i]</abbr>. Both are recall tricks on top of the same inverted index.

### 🛠️ Hands-on: build the index and shard it

A runnable search engine lives at `_proof-of-concepts/04-building-blocks/08-search/` in the repo root. It's pure Python and uses only the standard library: a tokenizer, an `InvertedIndex`, TF-IDF and BM25 scorers behind one port, and a `SearchCluster` that queries across shards and combines the results.

```bash
cd _proof-of-concepts/04-building-blocks/08-search
./run            # ranking + scatter-gather demonstration
./run test       # mypy --strict + unit tests + demo
```

**First, the demo makes ranking real.** A `raft leader log` query returns the Raft document first, and a rare term outweighs a common one through IDF.

**Then it shows a subtle problem with *distributed* search.** It splits the documents across 4 simulated shards and merges each shard's top results. That reproduces the single-index ranking *only* when every shard scores against **global** statistics (the number of documents, document frequency, average length).

If each shard uses its own local IDF, the merged ranking drifts, because a term that's rare globally can look common on one shard. This is exactly why Elasticsearch offers a `dfs_query_then_fetch` search type, which gathers global term statistics before ranking. The README explains what is simulated (shards as in-process objects) and what works as it does in production (the index, the scoring, and the global-statistics problem).

---

## ⚖️ Trade-offs

The central decision is whether to introduce a dedicated search engine at all, or use your primary database's own search features. A second stateful cluster plus a sync pipeline is a real, permanent cost.

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **`LIKE '%term%'` in the primary DB** | Zero new infrastructure; always consistent | Full scan, O(n·m); no relevance ranking, no analysis | Tiny tables, admin tools, exact-substring lookups |
| **Postgres full-text (GIN inverted index)** | Real inverted index *inside* your ACID store; no sync, no second cluster | Weaker relevance tuning, faceting, and scale ceiling than Elasticsearch | Search is a feature, not the product; up to ~tens of millions of docs |
| **Dedicated Elasticsearch cluster** | Best-in-class relevance (BM25), analysis, faceting, fuzzy, huge scale | A second stateful cluster to run **plus** a CDC sync pipeline and eventual-consistency lag | Search is core; ranking/faceting/scale exceed what the primary DB can do |

Candidates often forget that the middle row exists. PostgreSQL ships a genuine inverted index. Its GIN index type backs full-text and JSON search, with posting lists just like Lucene's <abbr title="[p. 147]">[i]</abbr>.

For many *"add a search box"* features, Postgres full-text is the right answer, and Elasticsearch is over-engineering. Reach for the dedicated cluster when your *search* needs (relevance quality, faceted navigation, typo tolerance, scale) outgrow what a general-purpose database can do.

---

## 🔢 Numbers that matter

Search sizing runs on rules of thumb, not hard guarantees, so say so in an interview (and see [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) for how to use them):

- **The *"skip Elasticsearch under ~100k documents"* heuristic.** Below roughly a hundred thousand documents, a dedicated search cluster is usually not worth running. Your primary database's indexes or full-text extension will serve.
- **Segment count sets read latency.** A query touches *every segment*. Merging costs write and CPU time now for faster reads later, the same LSM tension from [storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines).
- **Intersecting two sorted posting lists** takes time proportional to their combined length if you walk both. Engines that can skip ahead in the longer list get closer to the length of the shorter one. That's why query planners start with the **rarest** term, which has the shortest list, and shrink the candidates before touching a common term's long list.
- **Index size** roughly tracks the number of distinct terms times the average posting-list length, plus position data if you support phrase queries. Stemming and stopword removal shrink it; n-grams and position data inflate it.

---

## 🏭 In production

**Elasticsearch (and OpenSearch, its fork) is the default dedicated search engine.** Lucene is the library beneath both, and beneath Solr. (Postgres's GIN is a separate implementation of the same idea.) When a company says *"we run Elasticsearch,"* it operates a cluster of shards. Each is a Lucene index of immutable segments, always merging in the background, fed by a sync pipeline from an authoritative store.

**One pairing recurs in real architectures: Postgres (or DynamoDB) as the source of truth, with CDC into Elasticsearch as the query layer.** The primary store owns writes and correctness, and Elasticsearch owns the search box. DynamoDB Streams, or Debezium reading the Postgres WAL, carries every write across in order. You'll see it anywhere a design must both *"store this reliably"* and *"let users search it"*: product catalogs, message history, listings, logs.

**Two realities dominate running it:**

- **Reindexing is a fact of life.** Analysis is baked into the index when you write it. To change the analyzer (a new stemmer, a new language), you must rebuild the index from scratch. So mature teams treat the search index as disposable and rebuild it from the primary store when they need to.
- **Index-sync lag is the metric to watch.** It's the search equivalent of Kafka consumer lag from [queues & brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers). Rising lag means users are searching stale data. If the indexer dies silently, search drifts away from reality with no error at all.

Search also underpins case studies you'll build later. The [ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster) design uses Elasticsearch to search events by name, city, or performer, over data that lives in a relational store. The [web crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler) feeds crawled pages into an inverted index. In both, the search engine is a *derived* view, never the primary.

---

## 🪤 Pitfalls & interview traps

**"Just add an index to the text column."** This is the most common beginner move, and this whole lesson exists to correct it. A B-tree on the text column speeds up equality and *prefix* queries, but it does nothing for `%contains%`. If an interviewer asks how you'd support keyword search, don't reach for a normal secondary index. Say *"inverted index"* and explain that search looks up documents by word, not words by document.

**Mismatched analyzers between index and query.** This class of bug is silent and maddening. You stem and lowercase documents when indexing but look up the query raw. `Batteries` was indexed as `batteri`, so a search for `Batteries` finds nothing, and no error fires. The rule: **the query must pass through the same analysis pipeline as the documents.**

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Never treat Elasticsearch as your source of truth, and never sync to it with a dual write.** Elasticsearch is a derived, eventually consistent copy optimized for search. It has no ACID transactions across documents.

If you write to your database and to Elasticsearch as two separate calls, the writes are **not atomic**. A crash or timeout between them leaves the two stores permanently disagreeing. Keep the authoritative data in Postgres/DynamoDB, propagate changes through **CDC**, and accept sub-second-to-seconds **index-sync lag** as the price.

When an interviewer asks "how does the search index stay current?", the wrong answer is "we write to both." The right answer names CDC and the lag it implies.

</div>

**Forgetting relevance entirely.** Returning *all* matches in no particular order is technically a search and practically useless. If you describe the inverted index and stop, expect the follow-up: *"and how do you rank them?"* Have the *shape* of TF-IDF/BM25 ready: rarer terms count more, repeated terms count with diminishing returns, and longer documents are penalized.

**Over-reaching for Elasticsearch.** This is the opposite failure. A second stateful cluster plus a CDC pipeline is a large, permanent commitment. For a small collection or a simple feature, Postgres full-text or even `LIKE` is the proportionate choice. The interview-grade instinct is to *name* the cost of a dedicated cluster and justify paying it.

---

## ✅ Check yourself

```quiz
{"prompt": "Your `documents` table has a B-tree index on the `body` text column. Why can it still not efficiently answer \"find all rows whose body contains the word 'battery' somewhere\"?", "options": ["B-tree indexes only work on integer columns", "A leading wildcard (%battery%) fixes no prefix, so the index's sorted order can't cluster the matching rows — it degrades to a full scan", "The index would work if you rebuilt it with more memory", "B-trees can't store text longer than 255 characters"], "answer": "A leading wildcard (%battery%) fixes no prefix, so the index's sorted order can't cluster the matching rows — it degrades to a full scan"}
```

```quiz
{"prompt": "At index time your pipeline stems words (batteries → batteri) and lowercases them, but your query analyzer does neither. A user searches for \"Batteries\". What happens, and why?", "options": ["It works fine — Elasticsearch normalizes queries automatically", "It returns zero results, because the query looks up the term 'Batteries' while the index stored 'batteri' — analysis mismatch destroys recall", "It returns every document, because unanalyzed queries match everything", "It throws an error about the missing analyzer"], "answer": "It returns zero results, because the query looks up the term 'Batteries' while the index stored 'batteri' — analysis mismatch destroys recall"}
```

```quiz
{"prompt": "In a query for \"quantum battery\", the term 'battery' appears in 400 documents and 'quantum' in 12. Why should the ranking weight a match on 'quantum' more heavily?", "options": ["Because 'quantum' has more letters", "Because rarer terms are more informative (inverse document frequency) — matching a term that appears in few documents narrows the result far more than matching a common one", "Because it comes first alphabetically", "Because term frequency always outweighs document frequency"], "answer": "Because rarer terms are more informative (inverse document frequency) — matching a term that appears in few documents narrows the result far more than matching a common one"}
```

```quiz
{"prompt": "Why are document updates more expensive than fresh inserts in Elasticsearch/Lucene?", "options": ["Updates lock the entire index", "Lucene segments are immutable, so an update is a tombstone-plus-reinsert (soft-delete the old copy, append a new one, clean up during a later merge), whereas an insert is a single append", "Updates require a full cluster restart", "Inserts are throttled by default while updates are not"], "answer": "Lucene segments are immutable, so an update is a tombstone-plus-reinsert (soft-delete the old copy, append a new one, clean up during a later merge), whereas an insert is a single append"}
```

<details>
<summary>You need to keep an Elasticsearch index in sync with a Postgres source of truth. Walk through why a dual write is fragile and what you'd do instead.</summary>

**Why a dual write is fragile.** The application writes to Postgres and to Elasticsearch as two separate operations, and they aren't atomic. If Postgres commits and the Elasticsearch call then times out, the two stores disagree permanently. Postgres has a row that search can't find (or the reverse), and no transaction spans both.

**What to do instead: change data capture.**

1. Postgres commits once, atomically, to its own write-ahead log.
2. A CDC connector (e.g. Debezium) reads that log as an ordered stream of change events.
3. An indexer consumes those events and applies each upsert or delete to Elasticsearch.

The database's log becomes the single source of truth for the sync. If the indexer crashes, it resumes from its last offset and catches up.

**The cost is eventual consistency.** The index trails the primary by the pipeline's lag, usually sub-second to seconds, so a just-written document may briefly be unsearchable. <abbr title="[p. 147]">[i]</abbr>

</details>

<details>
<summary>Elasticsearch stores its inverted index in immutable Lucene segments. Name two consequences of that immutability for how queries and deletes behave.</summary>

Immutability is the same bargain the LSM storage engine makes, and the consequences follow directly <abbr title="[p. 147]">[i]</abbr>:

1. **Queries run against all segments.** Each segment is its own inverted index, so a search must consult every one and merge the results. More segments mean slower reads, which is why a **background merge** process periodically combines small segments into fewer large ones.
2. **Deletes and updates don't change anything in place.** A delete writes a tombstone, and the next merge reclaims the space. An update is a tombstone plus a new copy, which is why updates cost more than inserts.

Immutability also makes snapshots cheap (record which segments exist) and crash recovery simple (discard a half-written segment).

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Inverted index & ranked search](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/04-building-blocks/08-search)
builds an inverted index, ranks with TF-IDF/BM25, and queries across sharded in-process indexes. It
makes the tokenize → post → score → merge pipeline concrete. From
`_proof-of-concepts/04-building-blocks/08-search/`, run `./run`.

**Study real implementations.**

- [Apache Lucene](https://github.com/apache/lucene) — the inverted-index library under Elasticsearch,
  Solr and much else; the canonical implementation of postings, scoring and segment merges.
- [Elasticsearch](https://github.com/elastic/elasticsearch) — Lucene turned into a distributed engine:
  sharding, the query DSL and the scatter-gather this POC imitates, at scale.
- [Tantivy](https://github.com/quickwit-oss/tantivy) — a Lucene-inspired engine in Rust, small and
  readable enough to follow the index format end to end.

---

## 📚 Sources

DDIA2 ch. 4 pp. 146–147 (full-text search, inverted index, postings lists, bitwise-AND intersection, Lucene's SSTable-like log-structured storage, n-grams, Levenshtein-automaton fuzzy matching), p. 132 (secondary indexes as postings lists) · `[web: Lucene BM25Similarity docs, lucene.apache.org]` (BM25 as the modern TF-IDF refinement — term-frequency saturation and length normalization; scoring is out of scope in DDIA) · Related: [Indexing](/synapse/system-design-from-first-principles/data-foundations/indexing), [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines), [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers), [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster), [Web Crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler)
