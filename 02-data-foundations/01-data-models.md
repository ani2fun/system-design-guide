---
title: "Data Models"
summary: "How the shape you give your data — relational, document, graph — decides which operations are cheap and which are painful, and how to drive the 'core entities' step of an interview fast."
essential: true
---

# 🧩 Data Models

> **Prerequisites:** [Thinking in Trade-offs](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs), [API Design](/synapse/system-design-from-first-principles/foundations/api-design) | **You'll be able to:** choose relational vs document from the *shape* of the data rather than by reflex; explain what a join actually buys you and what denormalization costs; drive the *"core entities"* step of an interview in two minutes without freezing.

---

## 🤷 Why Bother?

**You are handed a feature:** *"show each user their home timeline — the recent posts from everyone they follow."*

You have `users`, `posts`, and a `follows` relationship. It sounds like one query: find everyone this user follows, find their recent posts, sort by time, return the top fifty.

**At a thousand users this is instant. At a hundred million, with celebrities followed by tens of millions, the same query melts.**

The problem was never the code. It was a decision you made before writing a line of it: **how the data is shaped**. You have two obvious shapes to choose from:

- **A live join across two giant tables.** Every time someone loads their timeline, you pay for that join.
- **A pre-built list for each user.** Reads get cheap, but now every post has to be *fanned out* into all its followers' timelines. A celebrity's single post triggers thirty million writes.

**Neither answer is "correct."**

They are the *same data* in two shapes, and the shape decides which operation is cheap and which is brutal. That is why **the data model is the most consequential layer you touch.** It affects performance, how you write every piece of code above it, and even how you *think* about the problem.

An application is a stack of models, each expressed in terms of the one below <abbr title="[p. 65]">[i]</abbr>. Pick the wrong shape at the bottom, and every layer above inherits the awkwardness.

This lesson is about picking the shape deliberately. We'll build the two dominant general-purpose models, relational and document, from first principles, with that timeline as the running example. Then we'll place graph, event sourcing, and CQRS around them. By the end you'll choose a model from the *shape of the relationships in your data*, and you'll move through the *"core entities"* step of an interview quickly and with reasons.

---

## 🏙️ Intuition first

Forget databases for a moment. You have a fact, *"Alice lives in Washington, DC,"* and it shows up in a thousand places across your app. You have two honest options for storing it.

**Option one: write it out every time.**

Every record that mentions Alice's city contains the literal string *"Washington, DC."* Reading is trivial, because the answer is right there. But the day Alice moves, you must find and rewrite all thousand copies. Miss one, and your data disagrees with itself.

**Option two: write it once, point to it everywhere.**

Store *"Washington, DC"* in one place, give it an ID, and store just the ID everywhere else. Now moving Alice is a single edit. But reading her city means following the pointer, which is a *lookup*, to turn the ID back into something readable.

**That is the entire tension of data modeling in one example.** It comes with three terms:

- **Normalization** means storing information in exactly one place and referring to it by ID <abbr title="[p. 72]">[i]</abbr>. It's cheaper to write, and the data can never disagree with itself.
- **Denormalization** means duplicating information so it's readable on the spot <abbr title="[p. 72]">[i]</abbr>. It's cheaper to read, because the answer is already assembled.
- **A join** is the lookup that option two forces on you: turning an ID back into the real data. That's what it's called in a relational database <abbr title="[p. 72]">[i]</abbr>.

**Now zoom out. Real data is not one fact; it's facts *related* to other facts.**

A user *has* several jobs. A post *belongs to* a user. A user *follows* many users and *is followed by* many. The relational and document models are two bets about which relationships you'll have most, and which ones you're willing to make expensive:

- **The document model** bets that your data is mostly **tree-shaped**: one thing owns a nested pile of sub-things, and you load them together. It stores each tree as one self-contained document (one JSON object), so reading the whole tree is one cheap fetch. Its default is the *"write it out together"* choice.
- **The relational model** bets that your data is a web of **cross-references**: many things pointing at many others. It gives you the join as a built-in, fairly cheap tool for following those pointers at read time. It makes the *"write it once, point to it"* choice comfortable.

A document is like a folder that holds everything about one person. A relational database is like a well-indexed set of card catalogs, where each card says *"for the address, see card 17."*

> Everything that follows elaborates that one distinction: *what kind of relationships dominate your data, and which lookups will you pay for?*

---

## ⚙️ How it works

### 🔀 The object-relational mismatch

**Start with why this is annoying at all.**

Most application code is object-oriented: data lives as objects, with other objects and lists nested inside. Relational databases store data as **relations**, which are tables: unordered collections of rows <abbr title="[p. 67]">[i]</abbr>. Codd proposed that model in 1970, and it became the default for structured data by the mid-1980s <abbr title="[p. 67]">[i]</abbr>.

Objects don't slot cleanly into rows, so you need an awkward translation layer between the two. This friction is so well known that it has a name borrowed from electronics: the **impedance mismatch** <abbr title="[p. 68]">[i]</abbr>. It's like flat-pack furniture. You use a table in one piece, but it ships as separate boards, and somebody has to convert between the two every time.

**ORMs help, but they leak.**

Tools called ORMs (object-relational mappers, like Hibernate or ActiveRecord) automate the boilerplate of that translation <abbr title="[p. 68]">[i]</abbr>. But they can't fully hide the two models, and they make it easy to write inefficient queries. The classic one is the **N+1 query problem**.

Suppose you ask an ORM for N posts, then loop over them and touch each post's author. You may silently issue one query for the posts, plus one per post for its author. That's N+1 round trips where a single join would do <abbr title="[p. 68]">[i]</abbr>.

Hold onto that phrase, because it's a favorite interview probe. The *deliberate* version of the same pattern also turns out to be correct sometimes.

### 🌳 One-to-many is a tree, and trees like documents

**Take a résumé, the LinkedIn kind.**

One person has several jobs, schools, and contact methods. Each is a **one-to-many** relationship: one user, many positions.

In a relational schema, you split these into separate tables (`positions`, `education`, `contact_info`). Each one carries a foreign key, meaning a reference back to the `users` row <abbr title="[p. 69]">[i]</abbr>. So assembling a full profile takes several queries or a multi-way join.

**Express the same résumé as a single JSON document and something clicks.**

The positions are a nested array *inside* the user object. Education is another array. The whole profile is one document that you fetch in one shot <abbr title="[p. 69–70]">[i]</abbr>. This helps in two ways:

- **A closer match to your code.** The document maps far more closely to the object in your application.
- **Better locality.** Every piece you need sits in one place, so the read is faster and the code is simpler <abbr title="[p. 71]">[i]</abbr>.

The fit is clean for a structural reason: a one-to-many relationship *is* a tree, and JSON makes the tree explicit <abbr title="[p. 71]">[i]</abbr>.

This is where the document model is strongest. When your data is a tree that you load all at once, it's a genuinely good fit. Shredding that tree across many relational tables produces cumbersome schemas and fiddly code <abbr title="[p. 80]">[i]</abbr>.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**"One-to-many" is really "one-to-few."** Embedding works because a résumé has a *handful* of jobs. Sometimes the "many" is genuinely large, like the thousands of comments under a celebrity's post. Cramming them all into one document becomes unwieldy, and the relational approach wins <abbr title="[p. 71]">[i]</abbr>. The number of related items decides whether embedding is wise. The relationship's name doesn't.

</div>

### 🔗 Normalization, denormalization, and what a join buys you

**Return to the problem of Alice's city, now with vocabulary.**

Storing `region_id` instead of the literal `"Washington, DC"` is a normalization choice, and it buys real things <abbr title="[p. 72]">[i]</abbr>:

- consistent spelling;
- no confusion between two places with the same name;
- updates in one place;
- easier localization (showing the name in another language);
- better search, because the region's record can hold facts like *"Washington is on the East Coast"* that the raw string doesn't carry.

An ID never has to change, precisely because it carries no human meaning. Duplicated readable data is different: you must rewrite it everywhere it appears. That costs more writes and more disk. Worst of all, a missed update leaves the data inconsistent <abbr title="[p. 72]">[i]</abbr>.

The price of normalization is the lookup. To *show* a record, you turn its IDs back into readable values, which in a relational database is a join <abbr title="[p. 72]">[i]</abbr>.

**So a join is not overhead to be feared.** It is what makes normalization affordable. It lets you keep one clean copy of every fact and still assemble a readable view on demand.

Document databases historically had weak join support. Some have none, which forces your application to do the joins, while MongoDB offers a `$lookup` operator <abbr title="[p. 73]">[i]</abbr>. That's a large part of *why* document data tends to be denormalized. Without a cheap join, staying normalized is inconvenient, so people duplicate instead.

The general principle is worth memorizing:

> Normalized data is usually **faster to write** (one copy) but **slower to query** (needs joins); denormalized data is usually **faster to read** (fewer joins) but **more expensive to write** (more copies to keep in sync) <abbr title="[p. 74]">[i]</abbr>.

**There's a catch: denormalized data is *derived* data.**

The copies don't maintain themselves. You need a process to keep them consistent, and if it crashes in the middle of an update, you can be left with copies that disagree <abbr title="[p. 74]">[i]</abbr>.

Atomic transactions, where either every change happens or none does, make this safer. But not every database offers atomicity across multiple documents, so the burden sometimes lands on you <abbr title="[p. 74]">[i]</abbr>.

### 📰 The X/Twitter timeline: denormalization done right

**Now the running example pays off.**

X's home timeline is the classic case of *deliberate* denormalization. A materialized timeline is nothing more than a **cache of the posts-follows join** from the top of this lesson. It's computed in advance and stored, so reads don't recompute it <abbr title="[p. 74]">[i]</abbr>.

When you post, a fan-out process pushes an entry into your followers' timelines, which keeps the denormalized copies up to date <abbr title="[p. 74]">[i]</abbr>.

**Here's the senior-level detail interviewers love: what does that stored entry contain?**

It does not contain the post text. It holds only the **post ID, the poster's user ID, and a little extra** <abbr title="[p. 74–75]">[i]</abbr>. So reading a timeline still performs *two joins* <abbr title="[p. 74–75]">[i]</abbr>:

1. Turn each post ID into its content and stats.
2. Turn each sender ID into profile details like name and avatar.

Engineers call this *"hydrating the IDs,"* and it's just a join done in application code. It's the exact N+1-shaped pattern from earlier, except here it's the *right* call <abbr title="[p. 75]">[i]</abbr>.

**Why store only IDs when the whole point was to precompute?**

Because the referenced data is **fast-changing**. Like counts and profile photos change constantly. Copying them into thirty million timelines would make them stale at once *and* explode storage <abbr title="[p. 75]">[i]</abbr>.

IDs are stable, so the timeline stores those. The data that changes stays in one place, and you join it at read time.

It's the difference between a playlist and a box of burned CDs. A playlist stores references to songs, so when an artist fixes a track, every playlist gets the new version.

Hydration also parallelizes well, and its cost doesn't depend on follower count. That's why read-time joins are *not* inherently an obstacle to a scalable service <abbr title="[p. 75]">[i]</abbr>.

> The lesson: normalization and denormalization are neither good nor bad. The most scalable design often **denormalizes some things and normalizes others**. Here, you denormalize *which posts* are in your timeline, but keep post content and profile data normalized and join on read <abbr title="[p. 75]">[i]</abbr>.

Here is the same profile-and-timeline data under both shapes:

```d2
direction: right

classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

norm: "Normalized (relational)" {
  users: "users\n(id, name, avatar_url)" {class: data}
  posts: "posts\n(id, author_id, text, likes)" {class: data}
  follows: "follows\n(follower_id, followee_id)" {class: data}
  timeline: "home_timeline\n(user_id, post_id, author_id)" {class: data}

  posts -> users: "author_id → id" {style.stroke: "#ea580c"}
  follows -> users: "follower_id → id" {style.stroke: "#ea580c"}
  timeline -> posts: "hydrate post_id" {style.stroke: "#ea580c"}
  timeline -> users: "hydrate author_id" {style.stroke: "#ea580c"}
}

denorm: "Denormalized (document)" {
  doc: |md
    # one timeline entry, self-contained
    {
      user_id: 251,
      post_id: 8842,
      author_name: "Alice",
      author_avatar: "a.png",
      text: "Hello, world!",
      likes: 40
    }
  | {class: async}
}
```

The normalized side keeps every fact once and pays joins to reassemble a view. You can read the denormalized document in one shot. But `author_name`, `author_avatar`, and `likes` are now *copies*. Each becomes a consistency problem the moment Alice renames herself or the like count ticks up.

### 🕸️ Many-to-one and many-to-many: the pressure back toward relations

**The document model shines on trees, but not everything is a tree.**

`region_id` was a **many-to-one** relationship: many people live in one region <abbr title="[p. 75]">[i]</abbr>.

Now add organizations and schools that many people reference, and you get **many-to-many**. A person works at several organizations, and an organization has many employees <abbr title="[p. 75]">[i]</abbr>. These do *not* fit neatly inside one self-contained document, and they push you back toward a normalized, relational shape <abbr title="[p. 76]">[i]</abbr>.

**In the relational model, a many-to-many relationship is an associative table (join table).**

Each row pairs one user ID with one organization ID <abbr title="[p. 75]">[i]</abbr>. The document model forces you to store *references* to other documents instead of nesting them, which re-invents the relational approach inside JSON <abbr title="[p. 76]">[i]</abbr>.

You usually need to query such relationships **in both directions**: *"who works here?"* and *"where does this person work?"* You have two ways to support that <abbr title="[p. 76]">[i]</abbr>:

- **Store the reference on both sides.** That denormalizes it. The fact now lives in two places, and the two can drift apart.
- **Store it once, in a normalized form.** Secondary indexes (extra lookup structures on other columns) then answer both directions efficiently.

This is where the relational model is strongest, and it's why *"just use a document database"* collapses for richly interconnected data. The more your data is a web of many-to-many links rather than independent trees, the more the join earns its place, along with the model that makes it cheap.

### 📐 Schema-on-read vs schema-on-write, honestly

People often overstate one advantage of document databases: being *"schemaless."* The word is misleading, because the code that reads a document *always* assumes some structure. There is an implicit schema; the database just doesn't enforce it <abbr title="[p. 80]">[i]</abbr>.

The honest contrast is about *when* the schema applies <abbr title="[p. 80]">[i]</abbr>:

- **Schema-on-write** is explicit. The database enforces it when you write, which is the relational default. It's like static (compile-time) type checking <abbr title="[p. 80–81]">[i]</abbr>.
- **Schema-on-read** is implicit. Your code interprets the structure only when it reads the data, which is the document default. It's like dynamic (runtime) type checking <abbr title="[p. 80–81]">[i]</abbr>.

Think of airport security. Schema-on-write checks every bag before it gets on the plane. Schema-on-read lets every bag on, and whoever opens one had better be ready for what's inside.

**Neither wins outright; it's genuinely contested <abbr title="[p. 81]">[i]</abbr>.**

The difference bites hardest when you *change* the data's shape:

- **In a document database**, you just start writing the new field. You then teach your reading code to cope with old documents that lack it <abbr title="[p. 81]">[i]</abbr>.
- **In a schema-on-write database**, you run a migration. `ALTER TABLE` adds the column, which is usually fast. To fill in old rows, an `UPDATE` then rewrites every row. That is slow on a large table, and it's delicate to run without downtime <abbr title="[p. 81]">[i]</abbr>.

**The honest guidance:**

- **Schema-on-read genuinely helps when data is heterogeneous**, meaning records differ a lot from each other. Perhaps you have so many object types that giving each its own table is impractical, or external systems you don't control dictate the structure <abbr title="[p. 81]">[i]</abbr>.
- **An enforced schema is a *feature* when all records share one structure.** It documents and guarantees that structure for everyone <abbr title="[p. 81]">[i]</abbr>.

This matters in interviews. Functional requirements are usually scoped tightly enough that *"the schema keeps changing"* rarely applies, which removes the main reason to reach for a document store.

### 📍 Data locality — the real, narrow benefit

**The performance argument for documents is locality.**

A database typically stores a document as one continuous string (JSON, or a binary form like MongoDB's BSON). If you need the *whole* document at once, one contiguous read beats collecting the same data from many tables and index lookups <abbr title="[p. 82]">[i]</abbr>.

But the benefit is narrow, and it cuts both ways:

- **Reads** only benefit when you need large parts of the document together. Loading a big document to read one field is wasteful.
- **Updates** usually rewrite the *entire* document, so large documents with frequent small updates are a bad fit.

The standing advice is to keep documents fairly small <abbr title="[p. 82]">[i]</abbr>.

Locality isn't unique to documents, either. Spanner can interleave related rows inside a parent table. Bigtable-style wide-column stores (HBase, Cassandra) use column families for the same effect <abbr title="[p. 82]">[i]</abbr>.

### 🤝 The convergence: the two models are growing together

**Here's a reason not to pick a side.**

The relational and document models started far apart and have steadily converged <abbr title="[p. 83]">[i]</abbr>. Each side borrowed from the other:

- **Most relational databases added JSON.** They have JSON column types, operators, and the ability to index values *inside* a JSON document. So you can store a document-shaped tree in a relational database and query into it.
- **Document databases (MongoDB, Couchbase, RethinkDB) added relational features:** joins, secondary indexes, and declarative query languages <abbr title="[p. 83]">[i]</abbr>.

A relational-document *hybrid* is a powerful combination: normalized tables for interconnected data, and JSON columns for the parts that really are tree-shaped and loaded together <abbr title="[p. 83]">[i]</abbr>. Codd's original 1970 model even allowed something JSON-like, through *"nonsimple domains."* So this is arguably the model returning to an old idea <abbr title="[p. 83]">[i]</abbr>.

In practice, *"SQL vs NoSQL"* is a false choice. A modern PostgreSQL gives you both shapes in one database.

### 🗺️ One honest paragraph on graphs

**Sometimes many-to-many connections don't just exist but *dominate*.** Your data is mostly relationships, and you follow them many hops deep. Then even the join starts to strain, and it becomes natural to model the data as a **graph** <abbr title="[p. 84]">[i]</abbr>.

A graph has two kinds of object: **vertices** (people, places, pages) and **edges** (relationships between them) <abbr title="[p. 84]">[i]</abbr>. The classic examples are social graphs, the web's link graph, and road networks. They are home to algorithms like shortest-path and PageRank <abbr title="[p. 84]">[i]</abbr>.

The dominant kind is the **property graph** (Neo4j, Amazon Neptune). Each vertex and edge carries a label and key-value properties. Any vertex can connect to any other, and you can traverse forward *and* backward efficiently <abbr title="[p. 86–87]">[i]</abbr>.

**How to tell you want one:** your queries traverse a **variable** number of hops, like *"everyone within N degrees of this person."* SQL expresses that clumsily, with recursive CTEs (queries that refer to themselves). A graph language does it in a line <abbr title="[p. 90–91]">[i]</abbr>. (Cypher, SPARQL, and Datalog are examples, and they're out of scope here.)

**Reality check:** even relationship-heavy companies often run their core social data on relational stores. Name the graph option, but don't reach for it by reflex.

### 📜 A different answer entirely: event sourcing & CQRS

**Every model so far shares an assumption: you query data in roughly the same shape you wrote it. Event sourcing rejects that <abbr title="[p. 101]">[i]</abbr>.**

Instead of storing the current state, you store the *log of everything that happened*. It's an append-only sequence of immutable, past-tense events: *"seats were booked,"* *"booking was cancelled."* A later cancellation is a *new* event, not an edit <abbr title="[p. 101, 103]">[i]</abbr>.

Accountants have worked this way for centuries. A ledger never erases an entry. If you made a mistake, you add a correcting entry, and the balance is whatever the entries add up to.

That log is optimized for writing. From it, you derive whatever read-optimized views you need. Each one is a **materialized view**, also called a projection or read model <abbr title="[p. 102]">[i]</abbr>. The two ideas have separate names <abbr title="[p. 102]">[i]</abbr>:

- **Event sourcing** means keeping the events as the source of truth.
- **CQRS** (command query responsibility segregation) means maintaining separate read representations derived from them.

**The payoff is real <abbr title="[p. 103–104]">[i]</abbr>:**

- Events capture *intent*. *"Booking cancelled"* tells you more than a raw row change.
- The log doubles as an audit trail.
- You can delete a view and recompute it to fix a bug, or build a new one in any data model from the same events.

**So are the costs <abbr title="[p. 104]">[i]</abbr>:**

- Processing must be deterministic, meaning the same events always give the same result. So you store an outside fact like an exchange rate *in* the event, instead of looking up a live one later.
- Immutability collides with right-to-be-forgotten deletion when one log mixes many users' data.

This is only an introduction, and a later patterns lesson develops it properly. For now, remember it as a genuinely *different* answer to *"what is the data?"* It isn't a snapshot of the present. It's the full history that produced it.

---

## ⚖️ Trade-offs

| Model / choice | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Relational** | Cheap joins; strong many-to-one and many-to-many support; enforced schema | Impedance mismatch with objects; join cost can bite at extreme scale | Data is a web of cross-references queried in multiple directions (the default choice) |
| **Document** | Tree-shaped data as one self-contained read; locality; closeness to app objects; flexible schema | Weak joins; many-to-many is awkward; whole-document rewrites; easy stale duplication | Data is a load-together tree of one-to-few relationships with few inter-document links |
| **Graph (property graph)** | Any-to-any connections; efficient forward/backward, variable-hop traversal | Operational complexity; specialized query languages; overkill for most cases | Data is *dominated* by many-to-many links traversed many hops deep |
| **Normalize ↔ denormalize** | Normalize: one copy, cheap writes, no self-contradiction. Denormalize: pre-assembled, fast reads | Normalize: reads pay joins. Denormalize: copies must stay in sync; more storage; write amplification | Normalize for OLTP / write-heavy / changing facts; denormalize for read-heavy hot paths and analytics |
| **Schema-on-write ↔ on-read** | On-write: enforced, self-documenting structure. On-read: change shape by just writing new fields | On-write: migrations to change shape. On-read: no read-time guarantees; reading code carries the burden | On-write for uniform records; on-read for heterogeneous or externally-dictated data |
| **Event sourcing + CQRS** | Full history; intent captured; audit log; recomputable, multiple read views | Deterministic-processing discipline; deletion/GDPR friction; more moving parts | Auditability, temporal queries, or many divergent read shapes over one write stream |

---

## 🔢 Numbers that matter

Data modeling is more about shapes than arithmetic, but a few figures help you judge the trade-offs:

- **N+1 queries.** If you fetch N items and then issue one follow-up per item, you make N+1 round trips instead of a single join <abbr title="[p. 68]">[i]</abbr>. The cost is N extra network round trips, which can be the gap between one request and fifty. (See [Latency, Throughput, and Percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles) for why serial round trips hurt.)
- **Fan-out cost.** Say a user with F followers writes one post. With a live join, that's one write. With materialized timelines, it's F writes, and for a celebrity F is in the *tens of millions*. That's why the largest accounts get a hybrid: fanned-out timelines for normal users, and a read-time join for the mega-accounts. *Rule of thumb, not from source:* the line between fan-out-on-write and fan-out-on-read sits around follower counts in the high thousands to millions, tuned per system.
- **Timeline entry size.** X stores a post ID + user ID + a little extra per entry, *not* the post text <abbr title="[p. 74–75]">[i]</abbr>. An ID is a handful of bytes, while a post with media metadata is orders of magnitude larger. Multiplied across every follower's timeline, that's the difference between gigabytes and petabytes.
- **Celebrity comments.** Embedding is fine for a résumé's handful of jobs but breaks at *"thousands of comments on a celebrity's post."* That's a concrete marker for when one-to-few stops being few <abbr title="[p. 71]">[i]</abbr>.

To turn these into capacity estimates, see [Estimation and Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).

---

## 🏭 In production

**The default is relational, and that's not a cop-out.**

In real systems and in interviews, the right first answer is almost always a relational database, and PostgreSQL specifically. Reach for something exotic only when a requirement clearly calls for it.

The tired complaint that relational databases *"don't scale"* is largely exaggerated. Read replicas, sharding, connection pooling, and caching take them very far, and some of the largest companies in the world run on relational foundations. Scaling is about how you architect *around* the database, not just which one you pick.

**Denormalization is how production systems go fast, carefully.**

One pattern keeps it sane: *keep your source of truth clean and normalized, and push denormalization into a cache or derived view.*

For example, put a Redis layer that holds pre-computed joins in front of a normalized PostgreSQL. You get fast reads without corrupting your system of record. When the derived copy drifts, you rebuild it from the clean source, rather than untangling a corrupted primary. X's materialized timeline is exactly this at scale: a precomputed join that fan-out keeps consistent, storing only IDs <abbr title="[p. 74–75]">[i]</abbr>.

**Foreign keys are a trade-off at scale, not a law.**

They enforce referential integrity, which means no post can point at a deleted user. But the database checks them on every insert and update. So at very large scale, some companies drop database-level foreign keys and enforce integrity in application code to buy write performance. Mentioning that trade-off, rather than treating foreign keys as sacred, is a senior signal.

**Mixing the two models is routine.** Because they have converged, production systems use both in one database: normalized tables for the interconnected core, and JSON columns for the tree-shaped parts <abbr title="[p. 83]">[i]</abbr>. You choose per piece of data, not per camp.

---

## 🪤 Pitfalls & interview traps

**Reaching for a graph or document database to sound sophisticated.** This is the most common self-inflicted wound. Graph and document stores *sound* advanced, but they add operational complexity. Relational stores handle the primary access patterns of most systems just fine, even social ones. Name the specialized option to show you know it exists, then justify why you're *not* using it.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **"NoSQL scales, SQL doesn't" is a false dichotomy, and it's a yellow flag when stated as fact.** The *shape and access patterns* of your data should drive the choice, not a scaling myth. Interviewers accept reasons like these:

- "Document, because this profile is a load-together tree with few cross-references."
- "Relational, because I'll query these relationships in both directions."

If your data is richly interconnected, reaching for a document store *purely* to scale trades a manageable performance problem for a much nastier consistency problem.

</div>

**Denormalizing by reflex, then eating the consistency bug.** Duplicating a value into a hot read path feels free until the value changes and the copies disagree. Denormalized data is *derived* data, and it needs a process to keep it in sync <abbr title="[p. 74]">[i]</abbr>. Three habits help:

- Start normalized, and denormalize only where a real access pattern demands it.
- Copy only *stable* values. Copy an ID, never a fast-changing like counter. That's why X denormalizes IDs but not counts <abbr title="[p. 75]">[i]</abbr>.
- Be explicit about how copies stay consistent: a transaction, a stream processor, or a rebuildable cache <abbr title="[p. 74]">[i]</abbr>.

**Calling document databases "schemaless."** They aren't. The schema is implicit, and your reading code enforces it instead of the database <abbr title="[p. 80]">[i]</abbr>. Say **schema-on-read vs schema-on-write**, and you signal that you understand the trade-off rather than parroting a marketing word <abbr title="[p. 80]">[i]</abbr>.

**Freezing on the *"core entities"* step.** This should take about two minutes:

1. Name the nouns from the problem domain. For a Twitter-like system, that's `users`, `tweets`, `follows`, not abstract *"entities."*
2. Give each a system-generated ID, not an email or other business data, which can change.
3. Sketch the foreign keys, and move on.

Then tie any indexing or denormalization choice to a specific access pattern from your API. For example: *"since we load feeds by follower and likes can be eventually consistent, I'll denormalize the like count into a derived view."* That shows reasoning rather than pattern-matching. (It also fits the rule above: you keep one derived count per post, not a copy in every timeline.)

---

## ✅ Check yourself

```quiz
{"prompt": "You're modeling user profiles for a résumé site. Each profile has a handful of jobs and schools, and you almost always load the whole profile at once. Profiles rarely reference each other. Which model fits most naturally?", "options": ["Document — the profile is a load-together tree of one-to-few relationships", "Relational with heavy normalization — split jobs and schools into separate tables joined on every read", "Graph — jobs and schools are relationships, so a graph database is the natural home", "Key-value — store each profile blob under the user ID and never query into it"], "answer": "Document — the profile is a load-together tree of one-to-few relationships"}
```

```quiz
{"prompt": "X stores only the post ID and poster's user ID in each materialized home-timeline entry, not the post text or the author's current avatar. Why store just the IDs?", "options": ["Because the referenced data (like counts, avatars) changes fast, so denormalizing it into millions of timelines would be instantly stale and explode storage", "Because relational databases cannot store text inside a timeline table", "Because IDs are the only thing a join is allowed to use", "Because storing text would violate the schema-on-read model"], "answer": "Because the referenced data (like counts, avatars) changes fast, so denormalizing it into millions of timelines would be instantly stale and explode storage"}
```

```quiz
{"prompt": "Your data is a set of independent profile trees today, but a new feature needs to query 'which users work at organization X' AND 'which organizations does user Y work at' — the same relationship, both directions. What does this pressure push you toward?", "options": ["A normalized relational representation storing the relationship once, with secondary indexes to query it efficiently in both directions", "Embedding the full organization document inside every user document that references it", "Denormalizing the relationship onto both sides so each is readable without a lookup", "A key-value store keyed by user ID only"], "answer": "A normalized relational representation storing the relationship once, with secondary indexes to query it efficiently in both directions"}
```

```quiz
{"prompt": "An interviewer asks why you'd choose schema-on-write (an enforced relational schema) over calling MongoDB 'schemaless.' What is the most accurate reasoning?", "options": ["When all records share one structure, an enforced schema documents and guarantees it — and 'schemaless' is misleading anyway, since the reading code always assumes a structure", "Schema-on-write is always faster than schema-on-read for every workload", "Document databases genuinely have no schema, so there is nothing to reason about", "Schema-on-write removes the need for any application-side validation ever"], "answer": "When all records share one structure, an enforced schema documents and guarantees it — and 'schemaless' is misleading anyway, since the reading code always assumes a structure"}
```

<details>
<summary>Answer: A junior engineer duplicates each user's display name into every one of their posts "to avoid the join." What breaks, and what's the disciplined alternative?</summary>

**What breaks:** denormalized data is **derived** data. The moment the user renames themselves, someone must rewrite every copied name, and any missed update leaves the data contradicting itself <abbr title="[p. 72, 74]">[i]</abbr>. The join they avoided was cheap; the consistency bug isn't.

**The alternative:** keep the source of truth **normalized**, so the name lives once in `users`. If reads genuinely need to be faster, push a denormalized copy into a **cache or derived view** that you can rebuild from the clean source when it drifts <abbr title="[p. 75]">[i]</abbr>. Do it only where a real access pattern demands it, and only for values that don't change often.

</details>

<details>
<summary>Answer: What single question should you ask about your data before choosing between the relational and document models?</summary>

*What kind of relationships dominate my data?*

- **Mostly one-to-many, tree-shaped, load-together** data with few links between records → document, for locality <abbr title="[p. 71, 80]">[i]</abbr>.
- **A web of many-to-one and many-to-many** cross-references that you query in multiple directions → relational. It makes those joins cheap and keeps one clean copy of each fact <abbr title="[p. 75–76]">[i]</abbr>.

The model follows the shape of the relationships. And thanks to convergence, a modern relational database can serve both shapes if needed <abbr title="[p. 83]">[i]</abbr>.

</details>

---

## 🔬 PoC — Proof of concepts

The three data models this lesson contrasts, in the systems that made each one's case:

- [PostgreSQL — JSON types](https://www.postgresql.org/docs/current/datatype-json.html) — the
  relational model *and* the document model in one engine (`jsonb`, containment, GIN indexes), which
  is exactly the *"why choose?"* this lesson raises.
- [Neo4j](https://github.com/neo4j/neo4j) — the reference property-graph database. Read its Cypher
  examples to see relationship-first modeling that a join table only approximates.
- [System Design Primer — SQL vs NoSQL](https://github.com/donnemartin/system-design-primer) — the
  decision table, with the access patterns that push you toward one shape or the other.

---

## 📚 Sources

- DDIA2 ch. 3 pp. 65–67 (data models as the most consequential layer; the stack of models; relational model origins)
- DDIA2 ch. 3 pp. 68–71 (object-relational impedance mismatch; N+1 query problem; one-to-many résumé as a tree; document locality; one-to-few limit)
- DDIA2 ch. 3 pp. 72–75 (normalization vs denormalization; what a join buys; the read/write trade-off principle; X/Twitter timeline as a cached join; ID hydration; denormalize-some/normalize-some)
- DDIA2 ch. 3 pp. 75–76 (many-to-one and many-to-many; associative/join tables; document references; querying both directions)
- DDIA2 ch. 3 pp. 80–82 (when to use which model; *"schemaless"* is misleading; schema-on-read vs schema-on-write; data locality and its limits)
- DDIA2 ch. 3 p. 83 (convergence of relational and document; JSON columns; Codd's nonsimple domains)
- DDIA2 ch. 3 pp. 84–90 (graph-like data models; vertices and edges; property graphs; variable-hop traversal and why SQL is clumsy at it)
- DDIA2 ch. 3 pp. 101–104 (event sourcing and CQRS; append-only event log; materialized views/projections; past-tense events; benefits and deletion/determinism costs)
