---
title: "Design a URL Shortener"
summary: "The canonical opener, taken seriously: base62 and the birthday problem, why the counter is the real distributed-systems problem, and what a 301 does to your analytics."
essential: true
---

# 🔗 Design a URL Shortener

> **Prerequisites:** [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers), [Indexing](/synapse/system-design-from-first-principles/data-foundations/indexing) | **You'll be able to:** run the full delivery framework end to end on the canonical opener; choose a short-code generation strategy with real collision math and defend it; scale a system with thousands of reads per write using a cache and replicas — and predict what a 301 does to your analytics before the interviewer asks.

---

## 🤷 Why Bother?

*"Let's design a URL shortener — something like Bitly."* That's the whole brief. You paste in `https://example.com/collections/summer-2026?ref=newsletter&utm_campaign=...`, you get back `short.ly/15ftgG`, and anyone who clicks the short link lands on the long one.

This is the classic opening question in system design interviews, and it's aimed at juniors. Don't mistake that for *"easy to do well."* The product fits in one sentence, so *how* you execute decides the interview:

- Are your requirements quantified?
- Does your uniqueness argument survive arithmetic?
- Do you notice that reads vastly outnumber writes, and that this shapes everything?

It's also the cleanest place to practice two ideas this book keeps returning to: scaling reads, and generating unique IDs.

We'll follow [the delivery framework](/synapse/system-design-from-first-principles/foundations/the-interview-at-10000-feet): requirements → core entities → API → high-level design → deep dives. A book has room that a 45-minute interview doesn't. So in places we go beyond any interview answer, into collision arithmetic and DDIA's theory of ID generators. Each of those detours is marked **Going deeper**.

**Functional requirements.** State the top features, and explicitly set the rest aside. [Scoping is a graded skill](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements).

1. Users can submit a long URL and get back a short one, optionally with a custom alias and an expiration date.
2. Anyone who opens a short URL is redirected to the original URL.

*Out of scope:* accounts and authentication, and click analytics. Say so out loud. Setting analytics aside now is what makes the 301-vs-302 decision interesting later.

**Non-functional requirements, with numbers.** There are four:

1. **Uniqueness:** no two long URLs may ever share a short code. It sounds like a throwaway line, and it turns out to be the hardest requirement here.
2. **Latency:** redirects take well under 100 ms. The redirect *is* the product, and it sits in front of every page load it serves.
3. **Availability:** 99.99%, and availability beats consistency on the redirect path. Say the arithmetic aloud: that's ~52 minutes of downtime per *year*. That alone rules out any single machine on the critical path.
4. **Scale:** 1 billion stored URLs and 100 million daily active users (DAU).

Then name the fact hiding inside those numbers: reads dwarf writes. You create a short URL once, and people click it again and again. By this design's own estimates (below), that's roughly 5,000 reads per write. That imbalance is why this question opens the module. It's the purest exercise in [the scaling-reads pattern](/synapse/system-design-from-first-principles/patterns/scaling-reads).

---

## 💡 Intuition first

Start with the simplest thing that works. Knowing precisely *where* it breaks is the design.

**One server, one database table.**

`POST /urls` inserts a row that maps `short_code → long_url`. `GET /{code}` looks up the row and returns a redirect. The short code is the primary key, so [the index comes for free](/synapse/system-design-from-first-principles/data-foundations/indexing), and every lookup reads a single row. This one machine meets both functional requirements. For a hobby project, you'd be done.

It works like a coat check. You hand over a coat (the long URL), you get a numbered ticket (the short code), and anyone with the ticket gets that coat. The questions are who prints the tickets, and what happens when thousands of people show up at once.

Hold it against the non-functional requirements, and three cracks open:

**Crack 1: uniqueness when many servers write.** Where do short codes come from?

- *Cutting the long URL short* fails immediately, because every URL that starts the same way collides.
- *Hashing* looks plausible until you run the collision math at a billion rows (we will).
- *A counter* guarantees uniqueness. But as soon as more than one server issues codes, it quietly becomes the design's only true *distributed-systems* problem.

**Crack 2: read volume.** 100M daily users at ~5 redirects each make ~500M redirects/day, or about 5,800/second on average. Traffic isn't average, though. We size the peak at 100×, or ~600k reads/second. That's deliberately harsh, because a shortener must survive someone else's viral moment. A single database node manages tens of thousands of reads per second. Deep dive #2 closes that gap.

**Crack 3: one machine can't be 99.99% available.** One unlucky kernel upgrade can use up the year's 52 minutes. You need redundancy everywhere on the read path.

**Just as important is the crack that *doesn't* open**, though your instincts will report it. Writes are a rounding error. ~100k new URLs/day is about **1 write per second**, and 1B rows at ~500 bytes is **~500 GB**. One modern database node holds that easily. You have no write bottleneck and no need to shard for size. Reaching for sharding here is [the classic estimation mistake](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers). This is a read-scaling problem dressed up as a simple create-and-read app.

---

## ⚙️ How it works

### 🧱 Core entities

Keep this stage to a spoken list. The detail belongs in the high-level design, and interviewers reward the restraint.

- **Short URL mapping** — short code, original long URL, creation time, optional expiration, optional custom alias, creator.
- **User** — whoever created the link.

One [data-modeling](/synapse/system-design-from-first-principles/data-foundations/data-models) observation is worth saying aloud. The busy path touches exactly one entity: no joins, no transactions across entities, just a key-value lookup. So nearly any storage engine can serve it, and caching will work very well.

### 🔌 The API

You need one endpoint per functional requirement, using [REST with the obvious verbs](/synapse/system-design-from-first-principles/foundations/api-design):

```
POST /urls
{ "longUrl": "https://example.com/very/long/path?with=params",
  "customAlias": "optional", "expirationTime": "optional" }
→ 200 { "shortUrl": "https://short.ly/15ftgG" }

GET /{shortCode}
→ 302 Found, Location: https://example.com/very/long/path?with=params
```

**Two details mark a practiced answer.**

- **The redirect endpoint lives at the domain root**, not under `/api/v1/...`. In a product about short links, every character in the path counts.
- **A `GET` returns no page.** It returns a redirect status and a `Location` header that the browser follows automatically. *Which* status is a real design decision that affects analytics. Flag it now, and settle it in deep dive #2.

### 🗺️ High-level design

Draw the single-service version, and walk through both flows before you optimize anything. A complete working system by minute 25 beats a perfect fragment.

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
client: "Client\nbrowser or app" {class: client}
server: "Primary server\nvalidate · generate code · look up" {class: svc}
db: "Database\nshort_code (PK) → long_url" {class: data}
client -> server: "POST /urls"
client -> server: "GET /{code}"
server -> db: "insert mapping"
server -> db: "point lookup by PK"
server -> client: "302 · Location: long URL" {style.stroke-dash: 3}
```

**Write path.** The server:

1. validates the long URL with cheap sanity checks;
2. generates a short code (treat this as a magic function for now, and *say that's deliberate*, because it's your first deep dive);
3. handles a custom alias if there is one, after checking that it's free;
4. inserts the row and returns the short URL.

**Read path.** The server looks up the code by primary key, checks expiration, and answers with a redirect or a 404. At small scale, this is already fast: one indexed lookup, a few milliseconds.

**That's a working system.** Everything from here is the interview's second half.

---

## 🤿 Deep dives

There are three, one per requirement under threat: uniqueness, read latency at scale, and uneven load. This is where the interview is decided.

### 🎰 Short-code generation: uniqueness without a bottleneck

Codes must be **unique** (a hard requirement), **short** (it's the product's name), and **cheap to generate**. Work through the strategies in order, with the arithmetic filled in.

**How short is short?** Use base62: digits, uppercase letters, and lowercase letters. (Base64 adds `+` and `/`, which clash with URL syntax.) Six characters give 62⁶ ≈ 56.8 billion codes against a requirement of 1 billion. For example, 1,000,000,000 encodes as `15ftgG`. A seventh character buys 62⁷ ≈ 3.5 trillion. Six is comfortable; seven is forever.

**Strategy A: hash and truncate.** Hash the long URL, encode it in base62, and keep the first 6 characters.

- *What you gain:* it's stateless, and servers don't need to coordinate. The same URL always gives the same code, so duplicates disappear for free. (That works against you if each user wants their own link or expiration date.)
- *What goes wrong:* collisions. The right way to think about them is the birthday problem. In a room of just 23 people, two probably share a birthday, because the number of *pairs* grows much faster than the number of people.

**Going deeper.** In an interview, naming the birthday problem is enough. A book can afford the arithmetic. If you hash n keys into N slots, expect about n²∕2N colliding pairs. With N = 62⁶ ≈ 5.7 × 10¹⁰:

| codes stored (n) | 6-char space | 7-char space | 8-char space |
| --- | --- | --- | --- |
| 1 million | ~9 collisions | ~0.1 | ~0 |
| 100 million | ~88,000 | ~1,400 | ~23 |
| **1 billion (target)** | **~8.8 million** | ~142,000 | ~2,300 |

(These collision *counts* are this lesson's own arithmetic, using the standard birthday approximation.)

The table makes the argument. At target scale, 6-character hashes collide millions of times, so every insert needs a check and a retry. That check must be **atomic**, using a unique constraint or a conditional write. Otherwise, two concurrent inserts can both *"check,"* both find the code free, and both insert it.

DDIA identifies uniqueness at write time as a problem that needs [linearizability](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering): an atomic compare-and-set on the code <abbr title="[ch. 10 p. 409]">[i]</abbr>.

An 8th character gives you more room. But now your *"short"* URL is longer than a counter's, and you still need the atomic check. Purely random codes have the same collision math and don't even remove duplicates.

**Strategy B: a counter.** Take the next integer and encode it in base62. Uniqueness is now true *by construction*, with no collision checks. Codes stay as short as possible, and they gain a character only at each power of 62. Redis is a natural home for the counter. It's single-threaded and `INCR` is atomic, so concurrent requests can't race. This is the right interview answer.

It also just moved the hard problem. Every write, from every server, now depends on one counter agreeing on *"next."*

**Going deeper.** DDIA studies this exact object. A single-node auto-incrementing counter is a *linearizable fetch-and-add*: it returns the next number and advances in one indivisible step <abbr title="[ch. 10 p. 417]">[i]</abbr>. It has the problems you'd expect: a single point of failure, a throughput ceiling, and a round trip from wherever the writers are <abbr title="[ch. 10 pp. 417–418]">[i]</abbr>. Your `INCR` is a tiny *timestamp oracle*, the kind of service TiDB uses to number its transactions <abbr title="[ch. 10 p. 424]">[i]</abbr>.

(At ~1 write/second, be honest: a Postgres sequence would do too. The *strategy* is the decision. Redis just gives you room to grow.)

**Batched ranges relieve the pressure.** Each write server leases a block of 1,000 values (`INCRBY 1000`), issues codes from it locally, and comes back when the block runs out. That's one trip to the counter per thousand writes, like a store buying a roll of 1,000 tickets instead of phoning the printer for each customer.

DDIA describes the general technique: hand out IDs in batches, and save the batch's upper limit (its *high-water mark*) before serving from it <abbr title="[ch. 10 p. 424]">[i]</abbr>.

Giving each node a fixed block in advance belongs to the same family <abbr title="[ch. 10 p. 418]">[i]</abbr>. Interviewers probe two properties:

- **Crashes waste numbers but never repeat them.** A server that dies mid-block abandons the rest of its range and leases a fresh one on restart. Gaps are harmless, because you need uniqueness, not density. Issuing a value twice is *never* acceptable. That's why the counter saves the high-water mark **before** handing out a range, not after <abbr title="[ch. 10 p. 424]">[i]</abbr>.
- **You quietly lose ordering.** With blocks out on several servers, codes no longer follow global creation order. DDIA notes exactly this loss for preallocated blocks <abbr title="[ch. 10 p. 418]">[i]</abbr>. Here it costs *nothing*, because no requirement says codes must reflect creation order.

**Going deeper: the ordering ladder.** DDIA's ID generators form a ladder, where each rung promises more than the last:

1. **Uniqueness only.** Random UUIDs need no coordination and carry no order.
2. **Approximate time order.** Snowflake and UUIDv7 use the wall clock, so clock differences between machines can swap nearby IDs <abbr title="[ch. 10 pp. 418–419]">[i]</abbr>.
3. **Causal order.** With Lamport and hybrid logical clocks, if A influenced B, then A's ID is smaller. Unrelated events can land in any order <abbr title="[ch. 10 pp. 420–422]">[i]</abbr>.
4. **Linearizable order.** If A completed before B began, *anywhere*, then A's ID is smaller. You need a single sequencer, or Spanner waiting out its clock's uncertainty <abbr title="[ch. 10 pp. 423–425]">[i]</abbr>.

A URL shortener lives on the bottom rung. Codes are opaque names that nobody compares, so uniqueness is the entire requirement. Batched ranges give up ordering, which we never needed, and buy throughput. Place the requirement on that ladder without being asked, and you've won this deep dive.

**One genuinely senior failure mode remains: the counter itself.** Suppose its state replicates asynchronously, and it fails over. The replica may have missed the latest `INCRBY`. A stale counter then issues ranges a second time, and you get duplicate codes. It's the async-failover hazard DDIA describes, where writes that were already confirmed are simply lost <abbr title="[ch. 10 p. 411]">[i]</abbr>.

The fixes are ordinary once you name them:

- Save the high-water mark durably *before* releasing a range, so recovery skips numbers rather than repeating them.
- Or keep the counter in a store whose failover can't lose confirmed writes.

This is the only place consensus enters the design: as failover machinery for one integer, not as an architecture. (Fault-tolerant agreement is what consensus is for <abbr title="[ch. 10 p. 425]">[i]</abbr>.) Saying *"Raft"* without saying *what for* is name-dropping, and interviewers can tell.

**Rule of thumb, not from source:** sequential codes can be guessed. If `15ftgG` exists, so does the code just before it, `15ftgF`. Strangers can walk through every link you ever shortened. Teams that care apply a cheap, reversible scramble to the counter value. Either way, treat short links as public.

### ⚡ The read path: redirects in single-digit milliseconds

The target is under 100 ms per redirect, at ~5,800/second on average and up to 600k/second at peak. Build the path in layers, cheapest first.

**Layer 0: the index you already have.** `short_code` is the primary key, so the lookup reads one row, through a B-tree in O(log n) or a hash index in O(1) ([Indexing](/synapse/system-design-from-first-principles/data-foundations/indexing)). It's the cheapest question you can ask a database. The problem is never the *cost* of one read. It's the *count*.

**Layer 1: [a cache](/synapse/system-design-from-first-principles/building-blocks/caching) in front.** The numbers make the argument. Memory takes ~100 ns, SSD ~0.1 ms, and disk ~10 ms, so memory is ~1,000× faster than SSD. A cache node serves 100k+ operations/second where a database node manages tens of thousands.

So put Redis or Memcached in front, using cache-aside. Try the cache first. On a hit, redirect from memory. On a miss, read the database, fill the cache with a TTL (an expiry time), and redirect.

This is a *dream* workload for a cache. A code's target never changes, so you invalidate an entry only when a link expires or is deleted. Caching's hardest problem, staying in step with a changing source, barely exists here. Your hit ratio depends only on cache size and how skewed the traffic is.

Skew is your friend. Clicks concentrate on recent and popular links, so a cache holding a small fraction of 1B mappings absorbs most reads. (That skew is a rule of thumb about traffic, not a sourced figure. The design needs only that some skew exists.)

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant R as Read service
    participant C as Cache (Redis)
    participant D as Database / replica
    participant O as Origin site
    B->>R: GET /15ftgG
    R->>C: GET 15ftgG
    alt cache hit
        C-->>R: long URL
    else cache miss
        C-->>R: nil
        R->>D: SELECT long_url WHERE short_code = '15ftgG'
        D-->>R: long URL
        R->>C: SET 15ftgG → long URL (TTL)
    end
    R-->>B: 302 Found · Location: long URL
    B->>O: GET long URL (browser follows automatically)
```

**Layer 2: replicas, not shards.** Cache misses and cache failures still reach the database, and 99.99% availability forbids a single copy anyway. The tool is [leader–follower replication](/synapse/system-design-from-first-principles/distributed-data/replication), with reads on the followers. DDIA is explicit: when *read* throughput is the bottleneck, use read replicas. Sharding is for data or write rates that exceed one node, and 500 GB at 1 write/second is neither <abbr title="[ch. 7 p. 253]">[i]</abbr>.

Replication brings lag, and users can see it in one way. You create a link and share it instantly. The first click hits a follower that hasn't received the row, and a brand-new link returns a 404.

DDIA opens its consistency chapter with this kind of stale read <abbr title="[ch. 10 p. 401]">[i]</abbr>. The fix is one line in the write path: put the new link in the cache when you create it. Fresh links are the likeliest to be clicked, and now they never need a replica.

**301 or 302: the status code is a caching decision.** Both redirect, but they tell the browser different things:

- **301 Moved Permanently** invites the browser to cache the redirect. That browser's later clicks go straight to the destination and never touch you.
- **302 Found** is temporary, so every click comes back to you.

With 301s, repeat clicks vanish from your analytics. Browsers answer them from their own cache, so your counts are silently too low. You can't fix it afterward, because those redirects sit in a million browsers you don't control. For the same reason, a cached 301 means you can no longer expire or retarget the link for that browser. In 301's favor, redirects cached in browsers are free capacity.

We choose 302. It keeps click tracking possible (*"out of scope"* today doesn't mean ruled out forever), and it keeps links revocable. Rule of thumb, not from source: production systems set explicit `Cache-Control` headers rather than trusting the defaults of a status code.

**Layer 3, mentioned but not built: the edge.** The last step answers popular codes from CDN locations near users, with edge functions such as Cloudflare Workers, and never touches your servers. The latency gains are real, and so are the costs: invalidation across locations, cold caches, debugging, and money. At our scale, a cache plus replicas already meets the target. Name the option, and decline it with reasons. That's a senior move.

### 🔥 Hot keys: what a viral link does to your design

A celebrity posts one short link, and for an hour it takes hundreds of thousands of clicks per second. This is the *hot key* problem: one key whose load rivals the rest of your system's <abbr title="[ch. 7 p. 256]">[i]</abbr>. Interviewers raise it to see whether you know where your own design breaks.

**The honest first answer is that this design *mostly* handles it already.** Say so, rather than adding machinery by reflex. One viral code is one cache entry. Reads hit the cache, and the database barely notices. Recognizing a problem your design already solves is itself a good signal. It really hurts in two places.

**The cold start.** The instant a link goes viral, it might not be cached yet. Thousands of concurrent requests miss at the same time and stampede the database for one row. The general fix is request coalescing, where one request fetches and the rest wait. (This is a rule of thumb about caching, not from DDIA.) We've already softened the common case: links go viral young, and we cache young links when they're created.

**The single-node ceiling.** Hashing gives each *key* one home, whether you spread keys over cache nodes or database shards. DDIA's warning is precise: consistent hashing spreads keys evenly, **not load** <abbr title="[ch. 7 p. 263]">[i]</abbr>. So a 10-node cache cluster does not serve a viral key at 10× the speed of one node. The node that owns the key serves all of it, up to its own limit, while nine neighbors idle. When one entry outgrows one node:

- **Replicate the hot entry.** Several cache nodes each hold the viral mapping, and readers spread out among them. It's safe, because the value never changes. This is the answer for a key that's hot with *reads*. See [hot-key mitigation](/synapse/system-design-from-first-principles/patterns/scaling-writes) for the general version.
- **Isolate it.** Some schemes can give a hot key a shard, or even a machine, of its own. Managed stores automate this; Amazon calls it *heat management* or *adaptive capacity* <abbr title="[ch. 7 p. 264]">[i]</abbr>.
- **Don't salt the key.** DDIA's salting trick appends two random digits, which splits one key into 100. It spreads *writes*, and every read must then fetch and combine all 100 keys <abbr title="[ch. 7 p. 264]">[i]</abbr>. Our viral key is hot with reads and holds one unchanging value, so salting adds work and helps nothing. Keys that are hot with writes and keys that are hot with reads need different strategies <abbr title="[ch. 7 p. 264]">[i]</abbr>.

Wouldn't 301s absorb viral load? Barely. Viral traffic is overwhelmingly *first* clicks from *different* browsers, and each must reach you once. Browser caching only removes repeats.

The final whiteboard:

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
client: "Client" {class: client}
lb: "Load balancer" {class: edge}
read: "Read service\nstateless · scale horizontally" {class: svc}
write: "Write service\nvalidate · encode · insert" {class: svc}
cache: "Cache\ncode → long URL" {class: data}
counter: "Counter\nleases ranges of 1,000" {class: data}
db: "Primary DB\n~500 GB · one node" {class: data}
replica: "Read replicas" {class: data}
clicks: "Click event stream\noff the hot path" {class: async}
client -> lb: "GET /{code} · POST /urls"
lb -> read: "reads"
lb -> write: "writes"
read -> cache: "1 · get"
read -> replica: "2 · on miss"
read -> clicks: "fire and forget" {style.stroke-dash: 3}
write -> counter: "lease range"
write -> db: "insert"
write -> cache: "populate on create" {style.stroke-dash: 3}
db -> replica: "async replication" {style.stroke-dash: 3}
```

Here is the whole design as a **walkthrough**, in three boards rather than one picture: the system in
context, its containers, and the code level inside the API service. Click any box with a link
badge to go down a level. The ◀ ▶ ⌂ controls and the board menu take you back out.

```d2 boards name="c4-url-shortener" root="System Context"
direction: right

classes: {
  async:  { style: { fill: "#f3e8ff"; stroke: "#9333ea"; font-color: "#581c87" } }
  client: { style: { fill: "#f3f4f6"; stroke: "#6b7280"; font-color: "#111827" } }
  data:   { style: { fill: "#ffedd5"; stroke: "#ea580c"; font-color: "#7c2d12" } }
  svc:    { style: { fill: "#dcfce7"; stroke: "#16a34a"; font-color: "#14532d" } }
}

user: "User\n[Person]" {
  class: client
  shape: person
}

sys: "URL Shortener\n[Software System]" {
  class: svc
  link: layers.container
}

user -> sys: "HTTPS: create links, follow short codes"

layers: {
  container: {
    direction: right

    user: "User\n[Person]" {
      class: client
      shape: person
    }

    api: "API service\n[Python · FastAPI]" {
      class: svc
      link: _.layers.code
    }

    cache: "Redirect cache\n[Redis]" {
      class: data
      shape: cylinder
    }

    db: "Link store\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    range: "ID range allocator\n[PostgreSQL (sequence table)]" {
      class: data
      shape: cylinder
    }

    clicks: "Click stream\n[Redis Stream]" {
      class: async
      shape: queue
    }

    api -> cache: "GET code (hit path, ~µs–ms)"
    api -> db: "miss path reads · new-link writes"
    api -> range: "lease code range (rare, amortized)"
    api -> clicks: "click event (fire-and-forget)"
  }

  code: {
    direction: down

    api: "API service\n[Python · FastAPI]" {
      class: svc

      link_creator: "LinkCreator" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/01-url-shortener/domain/link_creator.py"
      }
      base62_codec: "Base62Codec" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/01-url-shortener/domain/base62_codec.py"
      }
      range_lease: "RangeLease" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/01-url-shortener/domain/range_lease.py"
      }
      redirect_handler: "RedirectHandler" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/01-url-shortener/domain/redirect_handler.py"
      }
    }

    cache: "Redirect cache\n[Redis]" {
      class: data
      shape: cylinder
    }

    db: "Link store\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    range: "ID range allocator\n[PostgreSQL (sequence table)]" {
      class: data
      shape: cylinder
    }

    clicks: "Click stream\n[Redis Stream]" {
      class: async
      shape: queue
    }

    api.link_creator -> api.range_lease: "next id"
    api.link_creator -> api.base62_codec: "encode(id)"
    api.redirect_handler -> cache: "lookup"
    api.redirect_handler -> clicks: "click event"
    api.range_lease -> range: "lease [from, to)"
    api.link_creator -> db: "INSERT link"
  }
}
```

### 🛠️ Hands-on: run this design

A **runnable implementation** of this design lives at `_proof-of-concepts/07-case-studies/01-url-shortener/` in the book's repository. It uses FastAPI, Postgres, and Redis through docker-compose. Its four classes (`LinkCreator`, `Base62Codec`, `RangeLease`, `RedirectHandler`) match the code board above one for one. Start it, and watch the design's claims become concrete:

```bash
cd _proof-of-concepts/07-case-studies/01-url-shortener
./run            # frees ports 8310–8312, builds, starts, waits healthy
./run test       # pure unit tests + end-to-end smoke
```

Then try three things:

- **Create five links and open `/stats`.** `ranges_leased` stays at **1** while `ids_issued` climbs. The app touches the allocator row once per *thousand* writes, not once per write.
- **Hammer one code.** `redirect.hit_ratio` climbs toward 1.0 as Redis absorbs the reads.
- **Restart the API.** The next code jumps forward by a whole batch. You can see the crash-safety property: **leased but unused IDs are lost, never issued again**.

`./run stop` tears it down.

---

## 🧱 Component reference

<details>
<summary>11 components — what each one owns, the invariant it protects, and where it breaks</summary>

### 👤 User
`Actor` · `Browser or mobile app`

The **User** is anyone on either side of a short link: the person who creates one, and the far more numerous people who click it. That imbalance is the whole system in miniature. A link is created once and clicked forever, so almost everything behind this box exists to serve reads.

**Responsibilities**

- Create short links: `POST /links` with a long URL, and optionally a custom alias and an expiration date.
- Follow short links: `GET /{code}`, which returns a `302 Found`. The browser follows its `Location` header automatically, so the user never sees a page from this system.

The user's browser is quietly part of the design. The redirect is a `302` (temporary), so every click comes back to the system, first or repeat. That keeps click analytics possible and links revocable. A `301` would invite the browser to cache the redirect. That's free capacity, but repeat clicks would vanish from view permanently.

**Where it grows.** One of these users is eventually a celebrity, and one link gets hundreds of thousands of clicks per second. Viral traffic is overwhelmingly *first* clicks from *different* browsers, so browser caching can't absorb it. That moment shapes everything downstream.

### 🏢 URL Shortener
`System` · `HTTPS · read-optimized web service`

The **URL Shortener** turns a long URL into a code like `15ftgG` and redirects anyone who opens it. The product fits in one sentence. Two facts hiding inside that sentence decide the design.

**Responsibilities**

- Accept a long URL (optionally with a custom alias and expiration) and return a short one.
- Redirect every `GET /{code}` to the original URL in well under 100 ms, at 99.99% availability.
- Never let two long URLs share a short code. Uniqueness is the hardest requirement here.

**Fact one: reads dwarf writes.** At 100M daily users, there are ~5,800 redirects/second on average, with far higher spikes, while new links arrive at roughly *one per second*. So this is a read-scaling problem dressed up as a simple app. It needs a cache and read replicas, not shards. 1B rows is only ~500 GB, which one database node holds easily.

**Fact two: uniqueness across many writers is the only true distributed-systems problem here.** Hashing collides at scale (~8.8M expected collisions at 1B codes of 6 base62 characters). A counter is unique by construction, but every writer then depends on one shared object. The answer is to hand out counter ranges in batches; see the ID range allocator.

**Where it breaks.** In two places. The first is the counter's failover: a stale counter issues ranges again, and duplicate codes are the one unforgivable event. The second is hot keys: one viral link lands on one cache node, because hashing spreads keys, not load.

### ⚙️ API service
`Service` · `Python · FastAPI`

The **API service** is the only compute in the system. It owns both endpoints and stays deliberately **stateless**: any node can serve any request, so you scale by adding nodes behind the load balancer. Each node does hold one piece of state, a leased counter range. It's designed to be safe to *lose*, because a crash abandons the range and leaves gaps, never duplicates.

**Responsibilities**

- `POST /links`: validate the long URL, create a unique short code, and insert the mapping into the link store.
- `GET /{code}`: look up the code, in the cache first and then in the store, and answer `302 Found`.
- Emit a click event per redirect without waiting for it, so analytics never adds latency to the busy path.

Inside, it's four classes with one-way dependencies. The write path (`LinkCreator → RangeLease → Base62Codec`) and the read path (`RedirectHandler`) share nothing. That's what makes *"no coordination on the read path"* literally true:

```mermaid
classDiagram
    class LinkCreator {
        +create(long_url, alias) Link
    }
    class RangeLease {
        -lo: int
        -hi: int
        +next_id() int
    }
    class Base62Codec {
        +encode(id) str
        +decode(code) int
    }
    class RedirectHandler {
        +resolve(code) str
    }
    LinkCreator --> RangeLease : next id
    LinkCreator --> Base62Codec : encode(id)
```

Each class matches a file in the runnable demo, under `_proof-of-concepts/07-case-studies/01-url-shortener/domain/`.

**Where it grows.** A stateless service never becomes the bottleneck itself. Pressure always lands downstream: on the cache (hot keys), the store (misses), or the allocator (failover). If reads and writes ever need to scale separately, the four classes split cleanly into a read service and a write service.

### 🧩 LinkCreator
`Code` · `Python`

**LinkCreator** is the write path in one class: everything `POST /links` does between receiving a long URL and returning a short one.

**Responsibilities**

- Validate the long URL, and the custom alias if there is one.
- Take the **next ID** from the node's **RangeLease**. This happens in local memory, with no trip to the allocator.
- Turn the ID into a code with **Base62Codec**, and `INSERT` the `code → long URL` row into the link store. A unique index on `code` is the backup safety net.

The class puts this lesson's strategy into practice: *uniqueness by construction*. It never hashes, never generates and checks, and never retries on collision. The ID came from a range no other node holds, so the code is unique before the database ever sees it.

**The invariant it protects:** every code comes from the leased range and is used exactly once. Two concurrent creates, on this node or any other, can never produce the same code.

**Where it grows.** At ~1 write/second, this class is nowhere near a bottleneck. Its natural next step is to fill the redirect cache on create, which removes the 404 that replication lag can cause on brand-new links. See `_proof-of-concepts/07-case-studies/01-url-shortener/domain/link_creator.py`.

### 🧩 Base62Codec
`Code` · `Python`

**Base62Codec** is the smallest class in the system, and the one that puts the *short* in short URL. It turns counter IDs into codes.

**Responsibilities**

- `encode(id)`: integer → base62 string, using digits and both cases of letters. (Base64's `+` and `/` clash with URL syntax.)
- `decode(code)`: the exact inverse, used wherever a code must map back to its ID.

The arithmetic shows why 62 symbols are enough. Six characters give 62⁶ ≈ 56.8 billion codes against a requirement of 1 billion links. Codes gain a character only at each power of 62, so they stay as short as possible.

**The order of the symbols matters.** With digits, then uppercase, then lowercase, `1,000,000,000` encodes as `15ftgG`, as in this lesson. The runnable demo puts lowercase before uppercase, so it gives `15FTGg` for the same number. Either order works. Just never change it once you've issued links.

This is deliberately a **pure pair of functions**: no I/O, no state, no clock. That makes it trivial to test. You encode and decode every boundary value, and you're done.

**The invariant it protects:** `decode(encode(n)) == n` for every ID, and different IDs never encode to the same code. Codes are unique exactly when the IDs passed in are unique. The codec can neither create nor destroy uniqueness.

**Where it grows.** Sequential inputs make codes guessable (`15ftgG` implies `15ftgF` exists). Teams that care insert a cheap, reversible scramble between the counter and the codec. See `_proof-of-concepts/07-case-studies/01-url-shortener/domain/base62_codec.py`.

### 🧩 RangeLease
`Code` · `Python`

**RangeLease** removes the global counter from the write path. Instead of asking the allocator once per link, it leases a *block* of IDs, `[from, to)`, with a single request to the **ID range allocator**. Then it serves `next_id()` from local memory until the block runs dry.

**Responsibilities**

- Lease a fresh, separate range when it holds none. Renew **before it runs out**, so no user's request has to wait for a lease.
- Serve `next_id()` locally. It's an increment, not a network call, so writes never collide and API nodes never coordinate.
- Hold nothing after a restart. A new node simply leases a new range.

Two deliberate consequences live here. A node that crashes mid-range abandons the rest, so the sequence has gaps. Gaps are harmless, because you need uniqueness, not density. And global creation order is gone once several nodes hold ranges. That costs nothing, because codes are opaque names that nobody compares.

**The invariant it protects:** a crash produces **gaps, never duplicates**. RangeLease never saves its position and never resumes an old range. The allocator advanced its high-water mark *before* releasing the lease, so recovery skips numbers rather than repeating them.

**Where it breaks.** Only through its supplier. If the allocator fails over to stale state, it can issue a range again, and duplicate IDs become duplicate codes. This class can't detect that; the defense is the allocator's durability. See `_proof-of-concepts/07-case-studies/01-url-shortener/domain/range_lease.py`.

### 🧩 RedirectHandler
`Code` · `Python`

**RedirectHandler** is the busy path: `GET /{code}`, with thousands of reads per write, inside a 100 ms budget. That budget shapes everything about the class.

**Responsibilities**

- Look up the code in the **redirect cache** first. A hit answers from memory.
- On a miss, read the **link store** by primary key, fill the cache with a TTL, and continue.
- Answer `302 Found` with the long URL. It's a `302`, not a `301`, so clicks stay visible and links stay revocable.
- Emit a click event onto the **click stream**, without waiting, *after* the redirect is already decided.

Notice what the class does **not** touch: the range allocator, the codec, or the write path. Its only collaborators are the cache, the store, and the stream. Reads coordinate with nothing, so more redirect capacity just means *"add nodes."*

**The invariant it protects:** the redirect never waits on anything but the lookup itself. No click write, analytics call, or cross-node chatter sits between the request and the `302`.

**Where it breaks.** Cold viral links. The instant a code goes hot, it might not be cached, and thousands of concurrent misses stampede the store for one row. Filling the cache on create softens the common case, because links go viral young. Request coalescing is the general fix. See `_proof-of-concepts/07-case-studies/01-url-shortener/domain/redirect_handler.py`.

### ⚡ Redirect cache
`Cache` · `Redis`

The **Redirect cache** holds hot `code → long URL` entries in memory, so most redirects never touch the database. Arithmetic justifies it. Memory answers in ~100 ns versus ~0.1 ms for SSD. A single cache node serves 100k+ operations/second where a database node manages tens of thousands. And this system reads far more than it writes.

**Responsibilities**

- Answer `GET /{code}` from memory on a hit.
- On a miss, let the request go to the link store. The handler fills the entry with a TTL on the way back (cache-aside).
- Hold entries filled at *creation* time. Fresh links are the likeliest to be clicked. This also avoids the 404 that replication lag can cause on a brand-new link.

This is a dream workload for a cache. A code's target never changes, so staying in step with the source barely matters. Entries change only when a link expires or is deleted. Hit ratio depends on cache size and traffic skew, and skew helps: clicks concentrate on recent and popular links. In operation, hit ratio is *the* metric to watch, because it moves before p99 does.

**Where it breaks.** Hot keys. Hashing across a cache cluster spreads *keys* evenly, not *load*. One viral code lives on one node, which takes all of its traffic while its neighbors idle. The value never changes, so the fix is safe: copy the hot entry to several nodes and spread the reads among them.

### 🗄️ Link store
`Relational database` · `PostgreSQL`

The **Link store** is the system of record. It's one table of `code → long URL` rows (plus creation time, optional expiration and alias, and creator), with a unique index on the code. The busy path touches exactly one entity, with no joins and no transactions across entities. Every lookup reads one row by primary key, the cheapest question you can ask a database.

**Responsibilities**

- Store every mapping durably, and act as the source of truth that fills the cache.
- Serve the *misses*: the small fraction of redirects the cache doesn't absorb.
- Accept new links. The unique index on `code` is the last line of defense for uniqueness.

The numbers here are the design's most surprising lesson. One billion rows at ~500 bytes is **~500 GB**, which one modern node holds easily, and writes arrive at roughly **one per second**. So there's no sharding and no write-scaling machinery. Proposing them is the classic mistake on this problem. What the store *does* need is redundancy and room for reads, which means leader–follower replication with reads on the followers. 99.99% availability forbids a single copy, and misses still have to land somewhere.

**Where it breaks.** Replication lag, in one way users can see. Create a link, share it instantly, and the first click may hit a follower that hasn't seen the row. A brand-new link returns a 404. The one-line fix is upstream: fill the redirect cache at creation time. The other pressure point is a cold viral key stampeding the store, and the same fill at creation softens that too.

### 🗄️ ID range allocator
`Relational database` · `PostgreSQL (sequence table)`

The **ID range allocator** is one integer with strong opinions. It's a single row that hands out separate counter ranges, `[from, to)`, to API nodes.

Why does it exist? Uniqueness by construction beats checking for collisions (~8.8M expected at 1B codes of 6 base62 characters). But a global counter hit on *every write* would add a round trip, a throughput ceiling, and a single point of failure to every insert. Batching relieves that. Lease ~1,000 IDs at a time, and API nodes contact the allocator once per thousand writes.

**Responsibilities**

- Advance the counter atomically by the batch size, and return the leased range. Because ranges never overlap, API nodes never collide and never coordinate.
- Save the new high-water mark durably **before** releasing the range, so recovery skips numbers rather than repeating them.

Two consequences are deliberate. Crashed API nodes abandon the rest of their range, so the sequence has gaps. They're harmless, and even useful, because they reveal your crash rate. And global creation order is gone once several nodes hold ranges, which costs nothing, because nobody compares codes.

**Where it breaks.** Failover. Suppose the allocator's state replicates asynchronously, and it fails over. The replica may have missed the latest advance, so a stale counter issues a range again. That means **duplicate codes**, the one unforgivable event in this system. The fix isn't *"add Raft"* as a slogan. It's one sentence: this tiny state must survive failover without losing confirmed increments. Raise an alarm if any range is ever issued twice.

### 🌊 Click stream
`Event stream` · `Redis Stream`

The **Click stream** is where the design goes asynchronous. It's a queue that carries one small event per redirect into the analytics pipeline, so counting clicks never slows down serving them. We chose `302` over `301` precisely to *keep* click data, so now we must make that data free on the busy path.

**Responsibilities**

- Accept a click event from the **RedirectHandler**, which sends it **without waiting**. The redirect is already decided, and it never waits on a click write.
- Absorb bursts as *lag* in the stream, not as latency on redirects. A viral link can mean hundreds of thousands of clicks per second on one code.
- Feed analytics consumers at their own pace.

The two halves have different needs. Redirects have a 100 ms budget and a 99.99% target; click counts have neither. Splitting them means the analytics pipeline can fall behind, restart, or be rebuilt, and the redirect path never notices.

**Where it breaks.** Nobody waits for the event, so an API node that crashes between sending the `302` and emitting the event loses that click, and nobody will reconcile it. That's a deliberate trade: approximate analytics for an untouched busy path. Say it out loud, because if *"clicks"* quietly becomes *"billing,"* the trade no longer holds. Watch the age of the consumer's lag, not the depth of the stream. A stalled consumer with a short stream is still an outage for analytics.

</details>

## ⚖️ Trade-offs

Two decisions define this design.

**Short-code generation** (deep dive #1):

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Hash long URL, truncate | Stateless, no coordination; same URL → same code (dedupe) | Birthday collisions (~8.8M expected at 1B in 6 chars) → atomic check-and-retry per insert; longer codes for headroom | Writers must stay coordination-free; dedupe desired |
| Random 6-char code | Stateless, no coordination | Same collision math, no dedupe | Rarely, at this scale |
| Single global counter + base62 | Uniqueness by construction; shortest codes; no collision checks | Every write round-trips one counter: SPOF, throughput ceiling, cross-region latency <abbr title="[ch. 10 pp. 417–418]">[i]</abbr> | Single region, modest write rate — or as the base the next row fixes |
| Counter + **batched ranges** | Counter contact per ~1,000 writes; crash-safe if high-water mark persists before issue <abbr title="[ch. 10 p. 424]">[i]</abbr> | Global creation order lost <abbr title="[ch. 10 p. 418]">[i]</abbr> — irrelevant here; counter failover needs care | The recommended design at our scale |

**Redirect status** (deep dive #2):

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| 301 Moved Permanently | Browsers cache the redirect → repeat clicks cost you nothing | Analytics silently undercount; cached redirects are irrevocable — no expiry or retargeting for that browser | Mappings truly permanent and click data worthless |
| 302 Found (our choice) | Every click observed → analytics possible; links stay expirable and retargetable | Every repeat click is a request you serve | Analytics or link lifecycle matter at all |

---

## 🔢 Numbers that matter

These are the estimates that changed decisions. The [estimation lesson's](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) test is that each one ends in a verb.

| Estimate | Value | Decision it bought | Source |
| --- | --- | --- | --- |
| Storage: 1B rows × ~500 B | ~500 GB | One database node; **don't shard** | Estimation |
| Write rate: ~100k URLs/day | ~1/sec | Any database works; no write-scaling design | Estimation |
| Read rate: 100M DAU × 5 | ~5,800/sec avg | Beyond one node's comfort once spiky → **cache + replicas** | Estimation |
| Peak sizing: avg × 100 | ~600k/sec | Cache is load-bearing, not garnish | Estimation — deliberately harsh; typical diurnal peaks are far smaller (rule of thumb); viral tails are the point |
| Code space: 62⁶ | ~56.8 billion | 6-char codes cover 1B ~57× over; 62⁷ ≈ 3.5T is forever | Arithmetic; `15ftgG` and the 3.5T figure |
| Hash collisions at 1B into 62⁶ | ~8.8 million expected | Hash-truncation needs atomic check-and-retry → **counter wins** | Derived here (birthday approximation) |
| Access speed: RAM / SSD / HDD | ~100 ns / ~0.1 ms / ~10 ms | Cache hits make the <100 ms budget trivial | Estimation |
| Availability: 99.99% | ~52 min downtime/year | No single box on the read path | Arithmetic |

---

## 🏭 In production

These are the parts no interview asks about.

**The metric to watch is cache hit ratio.** A hit is a memory read one network hop away. A miss adds a trip to the database. At ~5,800 requests/second, a 99% hit ratio means ~58 database reads per second, and 90% means ~580. In the first case, your replicas are coasting. In the second, they matter. Watch the ratio as well as p99, because the ratio moves *first*. (This is reasoning from the access-speed numbers above, not a sourced operational figure.)

**The counter's gaps reveal your crashes.** Deep dive #1 leads to two operational habits:

- Raise an alarm if any range is issued twice. It's a uniqueness catastrophe in progress, and the one alert here that can't wait.
- Expect gaps in the code sequence in proportion to write-server restarts. Gaps are normal; duplicates never are.

**Link rot runs in both directions.** Destinations die, so your table fills with codes that point at 404s. And every code *you* expire creates a dead link in someone else's document. Expiration is a *product* decision with an infrastructure bill. *"Links live forever"* means the table only grows, which is fine at ~1 row/second. Aggressive expiry breaks the pages that embedded you. There's no universally right answer, so raise the question rather than inventing one.

**Abuse is the unglamorous half of the job.** A shortener is a machine for hiding destinations, which makes it a ready-made tool for phishing and malware. We didn't scope malicious-URL filtering, but production can't leave it out. The standard approach is industry practice, not from DDIA:

- Screen destinations at creation against threat feeds such as Google Safe Browsing.
- Screen them again periodically, because attackers change the destination *after* shortening to get past the first check.
- Add warning pages and limits on how fast one user can create links.

**Analytics rides on the 302, asynchronously.** With 302s, every click passes through you. When someone funds analytics, the read service emits a click event (code, timestamp, rough client info) onto a queue or stream and *never waits on it*. The redirect returns immediately, and the counting happens downstream, in [the event-driven pipeline pattern](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc). The production sin is letting redirect latency depend on the health of the analytics pipeline.

To be clear, this section describes how to operate *this* design. It's not an account of how Bitly runs its systems.

---

## 🪤 Pitfalls & interview traps

**Sharding 500 gigabytes.** The most common failure on this question is proposing sharding for data that one node holds easily. Those were 2015's limits, and this is a 2026 interview. Do the storage math aloud and *decline* to shard, naming read replicas as the way to scale reads <abbr title="[ch. 7 p. 253]">[i]</abbr>.

**"Hashes are unique."** If you cut a hash to 6 characters and call it collision-free, you've missed the birthday arithmetic by roughly seven orders of magnitude at 1B keys. Expect ~8.8 million collisions, not *"a couple."* The senior version knows that count, knows it forces an atomic check and retry, and chooses the counter *because* of the arithmetic.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The 301 "optimization."** "Use 301, it saves a request" sounds like a performance win, and interviewers will let you walk into it. A cached 301 lives in browsers you will never control again. Your click counts are silently too low from day one. Expiration and retargeting stop working for that browser, permanently.

The follow-up is always "so how do you count clicks?", asked after you've made counting impossible. Default to 302. Adopt 301 only while *stating* that you're trading away analytics and control forever.

</div>

**A counter with no failover story.** If you say *"Redis INCR"* and stop, expect the obvious question: what happens when Redis fails over? Your answer must include the saved high-water mark <abbr title="[ch. 10 p. 424]">[i]</abbr>, and the risk that a stale counter issues ranges again after an async failover <abbr title="[ch. 10 p. 411]">[i]</abbr>. The reverse is just as bad: *"we'll use Raft or ZooKeeper"* with no *what for*. The real claim is one sentence. The counter's tiny state must survive failover without losing confirmed increments.

**The leveling bar.** This question is aimed at juniors, and that changes what each answer is worth:

- **A junior pass** runs the framework with some prompting and arrives at a counter plus a cache.
- **A senior** *leads*. They put numbers on the requirements unasked, rule out sharding with arithmetic, run the collision math, raise the counter's failover problem first, and choose 302 with the analytics reason attached.

On the easiest question of all, what sets you apart is depth nobody had to ask for.

---

## ✅ Check yourself

```quiz
{"prompt": "You ship 301 redirects to reduce server load. Weeks later, reported click counts look impossibly low. What happened?", "options": ["Browsers cached the redirects, so repeat clicks never reach your servers to be counted", "301 responses are slower, so users abandon before the redirect completes", "301 redirects strip query parameters from the destination URL", "Nothing — 301 and 302 produce identical analytics"], "answer": "Browsers cached the redirects, so repeat clicks never reach your servers to be counted"}
```

```quiz
{"prompt": "A write server leases counter range 41,000–41,999, issues 412 codes, then crashes. What should happen next?", "options": ["Its replacement leases a fresh range; the rest of the old range is abandoned — gaps are harmless, duplicates are not", "Its replacement resumes at 41,412 by scanning the database for the highest issued code", "The counter service rolls back to 41,000 and the range is re-issued", "All codes from the dead range are recalled and re-generated"], "answer": "Its replacement leases a fresh range; the rest of the old range is abandoned — gaps are harmless, duplicates are not"}
```

```quiz
{"prompt": "A short link goes viral: 500k reads/sec for one code. Your cache layer hashes keys across 10 nodes. What actually happens?", "options": ["The single node that owns the key takes all 500k reads/sec — hashing spreads keys evenly, not load", "Load spreads evenly at ~50k reads/sec per node", "The cache evicts the hot key because its access frequency exceeds the LRU threshold", "The load balancer detects the hot key and shards it automatically"], "answer": "The single node that owns the key takes all 500k reads/sec — hashing spreads keys evenly, not load"}
```

<details>
<summary><strong>Q:</strong> When would batched ranges NOT be good enough — when would you need a true linearizable ID generator?</summary>

**A:** When IDs must reflect *real-time order across the whole system*, not just uniqueness.

DDIA's example: a user sets their account to private from a laptop, then uploads a photo from a phone. If the photo's ID can sort *before* the privacy change's ID, a snapshot read shows the photo under the old public setting <abbr title="[ch. 10 pp. 423–424]">[i]</abbr>.

To guarantee "A completed before B began ⇒ A's ID < B's ID," you need a linearizable generator. That's either a single sequencer (a timestamp oracle, which can work in batches <abbr title="[ch. 10 p. 424]">[i]</abbr>) or Spanner waiting out its clock's uncertainty <abbr title="[ch. 10 pp. 424–425]">[i]</abbr>.

A URL shortener needs none of this. Nobody compares codes for order, so uniqueness, the weakest rung, is the whole requirement. Match the guarantee to the requirement; don't maximize it.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [URL shortener](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/07-case-studies/01-url-shortener)
is the full design running: FastAPI, Postgres, and Redis, with range-leased IDs, Base62 encoding, and a
fire-and-forget click stream. From `_proof-of-concepts/07-case-studies/01-url-shortener/`, run `./run`.

**Study real implementations.**

- [Redis](https://github.com/redis/redis) — the redirect cache and the atomic counter this design
  leans on (`INCR`, `INCRBY`); the hot path of every shortener.
- [System Design Primer — Pastebin / URL shortener](https://github.com/donnemartin/system-design-primer)
  — the canonical exercise, with the key-generation and read-heavy trade-offs written out.

---

## 📚 Sources

- `DDIA2 ch. 10 pp. 409–425 (ID generators)` — uniqueness as linearizability (p. 409); async-failover write loss (p. 411); the single-node counter as linearizable fetch-and-add and its limits (pp. 417–418); the ordering ladder — preallocated blocks, wall-clock IDs, Lamport/hybrid clocks (pp. 418–422); linearizable generators, the timestamp oracle, batching, persist-before-issue, Spanner's alternative (pp. 423–425); fault-tolerant agreement as consensus (p. 425).
- `DDIA2 ch. 7 pp. 253–264 (hash sharding, hot keys)` — read scaling via replicas vs sharding (p. 253); hot shard / hot key definitions (p. 256); consistent hashing spreads keys, not load (p. 263); dedicated shards, key salting and its read cost, read-hot vs write-hot strategies, heat management / adaptive capacity (p. 264).
- Derived here, flagged inline: birthday collision counts (n²∕2N); 99.99% ≈ 52 min/year; 62⁶ ≈ 56.8B. Rules of thumb, flagged inline: enumerability, peak factors, fresh-link skew, stampede coalescing, `Cache-Control` pinning, abuse screening.
