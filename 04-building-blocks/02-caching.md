---
title: "Caching"
summary: "Remember expensive results — the biggest lever for read performance, and the source of its hardest bugs."
essential: true
---

# ⚡ Caching

> **Prerequisites:** [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines), [Latency, Throughput & Percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles) | **You'll be able to:** pick a read/write caching strategy and defend it, choose an eviction policy for a workload, and name a stampede mitigation you could implement.

---

## 🤷 Why Bother?

You launch a social app. The home page shows a user's profile with their follower count, a computed *"trending"* score, and a joined feed. Each page load runs a handful of queries against Postgres, and each query takes 20–50 ms.

At a few hundred users, you never notice. At ten million daily active users generating two hundred million reads a day, the database CPU sits at 80% during peak, p99 latency balloons, and connections queue. One traffic spike will push it over.

**The uncomfortable part is that almost none of this work is new.**

You recompute the same profiles, the same trending scores, and the same feed slices thousands of times per second. The database is a very expensive, very durable calculator that keeps getting the same question. What you want is to **remember the answer**: pay the 50 ms cost once, and serve the next thousand requests from memory in about a millisecond.

That is caching, and it is the biggest single lever you have for read performance. A well-placed cache can turn a 50 ms database read into a roughly 1 ms memory read, a 50× improvement, and cut database load by 70–80% at peak.

It is also the source of some of the nastiest bugs in distributed systems. The moment you keep a second copy of the truth, you take on the problem of keeping it honest.

---

## 💡 Intuition first

A cache is a small, fast store that sits in front of a large, slow one. It holds copies of things you needed recently or need often. It's like the spices you leave on the counter instead of fetching from the pantry every time.

The bet is simple: **most workloads are skewed.** A small fraction of the data gets the overwhelming majority of the reads, such as the popular profile, the hot product, or the front-page article. If you hold that hot fraction in fast memory, you serve most requests without touching the slow store.

Two numbers tell you how well the bet is paying off. The **hit ratio** is the fraction of lookups the cache answers itself. The **miss ratio** is the rest, which fall through to the backing store.

Suppose your cache serves 95% of reads in 1 ms and the other 5% cost 50 ms. Your average read is about `0.95×1 + 0.05×50 ≈ 3.5 ms` instead of 50 ms. The hit ratio is the whole game. A cache with a poor one is just an extra network hop with a memory bill.

**Crucially, caching is not one thing in one place.**

Between a user's eyes and your database, there is a **hierarchy** of places to remember answers. The closer a layer is to the user, the faster it is:

- **Client / browser cache.** The browser holds images, scripts, and API responses locally, guided by HTTP cache headers (`Cache-Control`, `ETag`). A hit here costs zero network round trips, because the fastest request is the one you never send. Strava, for example, caches a user's own activity list on the device.
- **CDN / edge cache.** Servers near the user hold static assets and cacheable responses. A user in India who hits an edge node waits 20–40 ms, instead of the 250–300 ms it takes to reach an origin in Virginia. It has its own lesson: [CDN & Edge](/synapse/system-design-from-first-principles/building-blocks/cdn-and-edge).
- **Application / in-memory cache.** A shared store like Redis or Memcached sits beside your services and holds hot query results, sessions, and computed values. You'll use this one most in a system-design interview, and it's the main subject here.
- **Database buffer pool.** The database itself keeps recently used pages in RAM, so a *"disk"* read is often really a memory read. You don't manage it directly. But it's why a warm database is far faster than a cold one, and it overlaps with the job of your own cache.

You will often use several at once. Think of a funnel: each layer absorbs as much traffic as it can and passes only its misses down to the next, slower, more authoritative layer.

---

## ⚙️ How it works

An application cache stores **key → value** entries in memory. You decide the key (`profile:42`, `feed:user:42:page:1`) and the value (a serialized row, a rendered fragment, a computed number). You also decide how the two stores, cache and database, work together on reads and writes. Those choices are the substance of caching.

### 📖 Read strategies: cache-aside and read-through

**Cache-aside** (also called lazy loading) is the default. Use it unless something argues otherwise. The application owns the logic:

1. Check the cache.
2. On a hit, return the value immediately.
3. On a miss, read the database, write the result into the cache, and return it.

The cache fills lazily, only with data that someone actually requested.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App server
    participant R as Redis (cache)
    participant D as Postgres (DB)
    Note over C,D: First request — MISS, then populate
    C->>A: GET /profile/42
    A->>R: GET profile:42
    R-->>A: (nil)  ── miss
    A->>D: SELECT ... WHERE id = 42
    D-->>A: row  (~50 ms)
    A->>R: SET profile:42 = row  EX 300
    A-->>C: 200 profile
    Note over C,D: Next request — HIT
    C->>A: GET /profile/42
    A->>R: GET profile:42
    R-->>A: row  (~1 ms)
    A-->>C: 200 profile
```

Three properties make it the default:

- **It's resilient.** If the cache is down, reads still work by falling through to the database. They're slower, but correct.
- **It caches only what is used**, so cold data never wastes memory.
- **It's simple to reason about.**

It has two costs. Every entry pays a penalty on its first miss. And because the application writes the cache, the cache and database can drift apart if you don't handle writes carefully.

**Read-through** moves the miss logic out of your application and into the cache layer. The application always asks the cache. On a miss, the cache itself fetches from the database (through a loader function or a caching library), stores the value, and returns it. The application never sees the database when it reads.

This keeps the loading logic in one place, which helps when many services share the same cache. The cost is a cache that must be able to reach the database and understand your loading logic.

### ✍️ Write strategies: keeping the copy honest

**Reads are the easy half.**

The hard question is what happens on a **write**. You now have two copies, cache and database, and you must decide how they stay consistent. There are three standard strategies:

- **Write-through.** Every write goes to the cache *and* the database before it is acknowledged. The two always agree, and a read after a write always sees fresh data. The price is write latency, because every write pays for both stores. You may also cache data that nobody reads again.
- **Write-back (write-behind).** The write goes to the cache and is acknowledged immediately. The cache flushes to the database later, often in batches. This gives the lowest write latency and can absorb enormous bursts. The danger is durability: an acknowledged write lives only in memory until it is flushed, so a crash loses it. The database also lags behind the cache.
- **Write-around.** The write goes straight to the database and skips the cache, which fills later on a read miss. This keeps write-heavy, rarely read data out of the cache. The cost is that the first read of a just-written value is always a miss.

Write-back is like jotting orders on a notepad and entering them in the ledger at the end of the shift. It's fast, until someone spills coffee on the notepad.

In practice, the most common combination is **cache-aside reads paired with a write that updates the database and then invalidates (deletes) the cache entry.** Deleting rather than updating is deliberate. The next read repopulates the entry from the source of truth, which is simpler and less prone to bugs than keeping the cached copy perfectly in step. The Pitfalls section returns to why.

### 🗑️ Eviction: what to forget

**A cache has limited space, and that's the whole point. When it fills, it must evict something to make room.**

The policy decides what goes:

- **LRU (Least Recently Used)** evicts whatever hasn't been touched for the longest. It's the sensible default, because it assumes that what you used recently, you'll use again. Its weakness is a one-time sweep over cold data, which can flush out your hot set.
- **LFU (Least Frequently Used)** evicts whatever has been accessed the fewest times. It stops bursts of one-off accesses from pushing out a stable popular set. The cost is tracking frequencies and reacting more slowly when popularity shifts.
- **TTL (time to live)** is separate from both. Every entry carries an expiry time, after which it's evicted regardless of use. TTL is less about space and more about **freshness**. It limits how stale a cached value can be, so it's your simplest tool against the consistency problem below.

Real systems combine these. An entry might have a TTL for freshness *and* live under LRU/LFU for space. Redis, for instance, offers `allkeys-lru`, `allkeys-lfu`, `volatile-ttl`, and several other modes that you select per deployment.

### 🧰 Redis: the canonical in-memory store

When an interviewer hears *"add a cache,"* they assume you mean **Redis** (or Memcached for a simpler, pure cache). Redis is an in-memory, **single-threaded** data-structure server, and both of those words matter.

***In-memory* is why it is fast, but not for the reason people assume.** According to DDIA, the advantage comes less from avoiding the disk, because the OS already keeps hot disk blocks in RAM. It comes more from **avoiding the work of encoding in-memory structures into a form that can be written to disk** <abbr title="[DDIA2 ch. 4 pp. 133–134]">[i]</abbr>.

Redis can add durability through append-only logging and periodic snapshots. But its guarantees are weak by default. DDIA puts it plainly: Redis provides *"weak durability by writing to disk asynchronously"* <abbr title="[DDIA2 ch. 4 pp. 133–134]">[i]</abbr>.

***Single-threaded* is why its behavior is so clean.** Redis executes commands one at a time on a single core, so each command is effectively atomic. An `INCR` or a `SET` can't interleave with another client's command. That property lets Redis serve not just as a cache but also as a distributed lock, a rate-limiter counter, a leaderboard, and a lightweight queue.

The trade-off is that one slow command, like a big `KEYS` scan or a large sorted-set operation, blocks *everyone*. A single node also has a ceiling, roughly O(100k) operations per second with read latencies often in the microsecond range. Beyond that, you must shard across a cluster.

Redis's data structures are why it is more than a key-value box:

- **Strings** hold cached blobs and counters.
- **Hashes** hold structured objects.
- **Sorted sets** power leaderboards and time-ordered data.
- **Sets** answer membership questions.
- **Streams** work as lightweight queues.

A cached feed slice, a session hash, and a `top-N` leaderboard can all live in the same Redis, without a second technology.

---

## ⚖️ Trade-offs

The central design decision is the **write strategy**, because that's where you trade consistency against latency. Read this table as *"what do I give up to get what."*

| Strategy | Cache/DB consistency | Write latency | Read latency | Use when |
| --- | --- | --- | --- | --- |
| Cache-aside + invalidate | Good (read repopulates from source of truth) | DB write + cache delete | Fast on hit; first read after write is a miss | The default: read-heavy, occasional writes, resilience matters |
| Write-through | Strong (cache always matches DB) | Slow (DB **and** cache, synchronous) | Fast, always fresh | Reads must never see a value older than the last write |
| Write-back (write-behind) | Weak (DB lags cache; loss on crash) | Fastest (cache only, async flush) | Fast | Write-heavy bursts you can flush later; some loss tolerable |
| Write-around | DB authoritative; cache may lag | DB write only | First read after write is a miss | Write-heavy data that is rarely read back |

Three broader trade-offs sit underneath the table:

- **More caching layers means more places to be wrong.** Every copy can go stale.
- **Freshness costs hit ratio.** A short TTL keeps data fresh but forces more misses and more database load. A long TTL is cheap but serves staler data.
- **Memory is finite, and skew is your friend.** Caching pays off because the hot set is small compared with the whole. If access were uniform, no affordable cache could hold enough to help.

---

## 🔢 Numbers that matter

You should be able to recall and defend these order-of-magnitude figures in a design discussion:

- **Read latency.** A Postgres disk read takes ≈ 20–50 ms. The same value from Redis takes ≈ 1 ms, and often microseconds for small values. That's a 50× improvement.
- **CDN edge vs origin.** An edge hit takes ≈ 20–40 ms; an origin miss across a continent takes ≈ 250–300 ms. See [CDN & Edge](/synapse/system-design-from-first-principles/building-blocks/cdn-and-edge).
- **Redis throughput.** ~100k operations/sec/instance with sub-millisecond reads. Treat ~1 TB of memory or ~100k ops/sec as the trigger to shard across a cluster. See [Estimation & Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) for the full sheet.
- **Load shed.** A cache in front of a hot query commonly cuts database CPU by 70–80% at peak.
- **Hit ratio math.** With a 95% hit ratio, the average read ≈ `0.95×1 ms + 0.05×50 ms ≈ 3.5 ms`. Push the hit ratio to 99%, and it drops to ≈ 1.5 ms. The last few percent are worth a surprising amount.

Here is a quick sizing check. If the hot working set is a few million profiles at ~5 KB each, that's on the order of tens of gigabytes. It fits comfortably in a single Redis node's memory, so you don't need sharding for capacity. Always check the hot-set size against the ~1 TB single-node ceiling before you propose a cluster.

---

## 🏭 In production

Real systems run caches at a scale where the failures below stop being theoretical.

**Facebook / Meta** run one of the largest known deployments of **Memcached**, a vast fleet of cache servers in front of their databases. Their published engineering `[web: Nishtala et al., "Scaling Memcache at Facebook", NSDI 2013]` describes exactly the problems this lesson names. It covers thundering herds when a hot key expires and the *"look-aside"* (cache-aside) pattern with careful invalidation. It also describes the leases and coordination they added to tame them.

The lesson is that at scale, the cache is not a convenience on the side. It *is* the read path. The database is a fallback that must never be allowed to take full traffic.

**CDNs** (Cloudflare, Fastly, Akamai) sell caching as a product: a global fleet of edge caches with configurable TTLs and invalidation APIs. They absorb static and cacheable dynamic traffic before it ever reaches your origin.

**Hot keys** are the production failure that surprises people. A cache cluster spreads keys across nodes by hashing, but a single key can only live on one node. If one key is wildly popular (a celebrity's profile, a viral post), all its traffic lands on one node while the other 99 stay cool. The cluster looks under-used while one shard melts. You have three standard fixes:

- Copy the hot key to several nodes, and read from a random one.
- Add an in-process (local) cache in front of the shared cache, so most hot-key reads never leave the app server.
- Split the key into several sub-keys.

This connects directly to the [News Feed](/synapse/system-design-from-first-principles/case-studies/news-feed) case study, where a handful of celebrity accounts dominate read traffic.

**Rate limiting** is a case where the *"cache"* is really Redis used as a shared atomic counter. `INCR` plus `EXPIRE` gives you a fixed-window limiter, built on the single-threaded atomicity described above. See the [Rate Limiter](/synapse/system-design-from-first-principles/case-studies/rate-limiter) case study.

---

## 🪤 Pitfalls & interview traps

**Invalidation is the hard problem.** People quote the old joke, *"there are only two hard things in computer science: cache invalidation and naming things,"* because it is true. A cache is a *copy*, and the moment the source of truth changes, every copy may be wrong. You have three families of invalidation, in increasing precision and effort:

- **TTL (time-based):** let entries expire after N seconds. It's dead simple and needs no coordination, but data can be stale for up to N seconds. It's the right default for data that can be a little old, like a follower count or a trending list.
- **Explicit (write-driven):** on every write, delete or update the affected cache keys. It's precise, but only if you can list *every* key a write affects. Miss one derived key, and it serves stale data until something else removes it.
- **Event-driven:** publish change events, often from the database's change stream, and let subscribers invalidate. It scales to many caches and derived views, but it needs real infrastructure (a change-data-capture pipeline, a message broker).

The common bug is choosing *"explicit"* and then forgetting a derived key. A cached feed that includes a username won't update when the username changes, unless you remember to clear the feed key too. This is exactly why the cache-aside default is *delete on write, repopulate on read*. You need to identify the affected keys, but you don't have to rebuild their new values correctly.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The stampede / dogpile trap.** A single very popular key expires. In the same millisecond, thousands of requests all miss, and each one runs the same expensive query against the database.

The cache was the only thing protecting the database from that hot query, and it just vanished for a few milliseconds. This *thundering herd* can knock over a database that was comfortable a moment earlier. Interviewers love it as a follow-up, because the naive cache design invites it.

</div>

You should be able to name at least one way to prevent a stampede:

```mermaid
flowchart TB
    subgraph Stampede["Without coalescing — thundering herd"]
        direction TB
        R1["~5000 concurrent requests"]:::client
        K1["Hot key TTL expires"]:::async
        DB1[("Database<br/>5000 identical queries")]:::data
        R1 --> K1 --> DB1
    end
    subgraph Fix["With single-flight coalescing"]
        direction TB
        R2["~5000 concurrent requests"]:::client
        L["In-flight registry / lock"]:::edge
        DB2[("Database<br/>1 query")]:::data
        W["~4,999 wait on shared result"]:::svc
        P["Populate cache once"]:::async
        R2 --> L
        L -->|"1 winner recomputes"| DB2
        L -->|"others wait"| W
        DB2 --> P --> W
    end
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
```

- **Request coalescing / single-flight.** Only the first request to miss recomputes the value. Every other request for the same key waits for that result and shares it. A thousand misses become one database query. This is the most direct fix, so reach for it first.
- **Locking / leases.** A request that misses takes a short lock (a Redis `SETNX`) before recomputing. Others that fail to get the lock wait briefly and retry the cache. Facebook's memcache leases `[web: Nishtala et al., NSDI 2013]` are an industrial version of this.
- **Early / probabilistic recompute.** Refresh a hot key *before* it expires, either on a schedule or at random as it nears its TTL. Then it is never both popular and absent.

Coalescing is what a good office does when the printer breaks. One person calls support, and everyone else waits for the answer, instead of fifty people calling at once.

**Other traps worth a sentence each:**

- **Stale reads after a write.** If you update the cache in place, a race between two writers can leave the older value cached. Prefer delete-on-write.
- **Caching failures.** If you cache a database error or an empty result with a long TTL, you turn a brief blip into a lasting outage. Cache negative results only briefly, if at all.
- **Treating the cache as durable.** It is not the source of truth. Any design that can't survive a cold cache, where every key misses at once, is a design that will page you.

---

## ✅ Check yourself

```quiz
{"prompt": "A balance-display service must never show a number that disagrees with the ledger database, and writes are infrequent while reads are constant. Which write strategy fits best?", "options": ["Write-back (write-behind)", "Write-through", "Write-around, never caching balances", "Cache-aside with a 24-hour TTL"], "answer": "Write-through"}
```

```quiz
{"prompt": "One extremely popular key expires and ~5,000 requests arrive within the same millisecond, all miss, and all hit the database at once. What is the most direct mitigation?", "options": ["Switch the eviction policy from LRU to LFU", "Request coalescing / single-flight: one request recomputes while the rest wait on its result", "Shorten the TTL so the key expires more often", "Replace Redis with Memcached"], "answer": "Request coalescing / single-flight: one request recomputes while the rest wait on its result"}
```

```quiz
{"prompt": "Your working set exceeds cache memory. Access is a stable set of popular keys plus frequent one-off scans over cold data. Which eviction policy best protects the hit rate for the popular keys?", "options": ["FIFO", "LRU", "LFU", "Random"], "answer": "LFU"}
```

<details>
<summary>Why does the common cache-aside pattern <em>delete</em> the cache entry on a write instead of updating it with the new value?</summary>

Deleting is simpler and more robust.

- **Updating in place** means rebuilding the exact new value for every affected key. Two concurrent writers can also race, so that the *older* write's value ends up cached last. That's a silent staleness bug that persists.
- **Deleting** only requires you to identify which keys a write affects. The next read repopulates each one from the source of truth.

You accept one guaranteed cache miss, the first read after the write, and you eliminate a whole class of consistency races.

</details>

<details>
<summary>You add a Redis cluster and hit ratio is great, but during a viral event one node's CPU pins at 100% while the others idle. What's happening and what do you do?</summary>

It's a **hot key**. The cluster shards by hashing keys across nodes, but a single key lives on exactly one node. So a viral post's traffic all lands there while the rest stay cool.

You have three remedies:

- Replicate the hot key across several nodes, and read a random replica.
- Put an in-process (local) cache in front of the shared cache, so most hot-key reads never reach Redis.
- Split the key into sub-keys spread across nodes.

A few keys carrying most of the traffic is the same skew that makes caching work in the first place. Here, it's turned against you.

</details>

---

## 🔬 PoC — Proof of concepts

The caches this lesson's strategies are implemented on top of:

- [Redis](https://github.com/redis/redis) — the data-structure server most application caches are
  built on; read it for eviction policies (LRU/LFU), TTLs and the single-threaded execution model.
- [Memcached](https://github.com/memcached/memcached) — the deliberately simpler multithreaded
  key/value cache; the classic contrast to Redis and the subject of this lesson's Facebook source.
- [MDN — HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) — the *other*
  cache: `Cache-Control`, `ETag`, freshness and validation, which is how caching works above the
  application entirely.

---

## 📚 Sources

- DDIA2 ch. 4 pp. 133–134 (in-memory databases) · [web: Nishtala et al., *"Scaling Memcache at Facebook"*, NSDI 2013] · Cross-links: [CDN & Edge](/synapse/system-design-from-first-principles/building-blocks/cdn-and-edge), [News Feed](/synapse/system-design-from-first-principles/case-studies/news-feed), [Rate Limiter](/synapse/system-design-from-first-principles/case-studies/rate-limiter), [Estimation & Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).
