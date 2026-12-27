---
title: "Fan-out: Push vs Pull"
summary: "Deliver one event to many consumers by precomputing each view on write, gathering it on read, or a hybrid that carves out the hot producers."
essential: true
---

# 📣 Fan-out: Push vs Pull

> **Prerequisites:** [Caching](/synapse/system-design-from-first-principles/building-blocks/caching), [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers) | **You'll be able to:** (1) pick fan-out-on-write, fan-out-on-read, or a hybrid from a read:write ratio and a fan-out factor; (2) justify the celebrity carve-out from write-amplification arithmetic; (3) apply the pattern beyond feeds — to notifications, activity streams, and materialized views.

---

## 🤷 Why Bother?

One thing happens. Many people need to know about it.

- A user posts a message, and 200 followers should see it.
- A price changes, and every open product page should show it.
- An order ships, and the buyer's notifications, the seller's dashboard, and the analytics pipeline all need the event.

In each case, a *single* write has to become visible in *many* independent places. This pattern answers a question that sounds small: **when do you do the work of spreading that event? The moment it happens, or the moment someone asks?**

**Get the answer wrong, and one of two failures shows up.**

- Answer *"at read time"* for a hugely popular reader, and every page load has to gather data from everywhere. The read side melts.
- Answer *"at write time"* for a hugely popular *producer*, and one action explodes into millions of writes. The write side melts.

The classic example is a social network's home timeline, and it comes with real numbers. DDIA models a service like X (Twitter):

- **Posts:** 500 million per day, or about 5,800 posts/second on average, spiking to 150,000/second <abbr title="[DDIA2 p. 34]">[i]</abbr>.
- **Follows:** the average user follows 200 accounts and has 200 followers. The range is enormous. Most people have a handful of followers, while a celebrity like Barack Obama has over 100 million <abbr title="[DDIA2 p. 34]">[i]</abbr>.
- **Timelines:** a user's **home timeline** is the recent posts from everyone they follow. With 10 million users online, each polling every 5 seconds, that's 2 million timeline reads/second <abbr title="[DDIA2 p. 35]">[i]</abbr>.

We're going to decide how to build those timelines, and the decision applies far beyond feeds.

This lesson is about *where the fan-out work happens* and what it costs. It is **not** about how an update travels from the server to a connected client (WebSockets, SSE, long polling). That's the [Real-time delivery](/synapse/system-design-from-first-principles/building-blocks/realtime-delivery) building block. Here, we assume the transport exists and ask what to send through it.

---

## 💡 Intuition first

Imagine an office with a mail room. A memo needs to reach 200 people, and there are two honest ways to do it.

**Push (fan-out on write).** When the memo arrives, the mail room makes 200 copies and drops one in each person's mailbox. When someone checks their mailbox, the memo is already there, so reading is instant. The mail room paid the cost once, up front, whether or not the recipient ever opens the box.

**Pull (fan-out on read).** The mail room keeps a single master copy on a shelf, and nobody's mailbox holds anything. When people want their memos, they walk to the shelf, look up everyone they care about, and assemble their own stack. Writing is trivial: one copy, one shelf. Reading is the expensive part, and you pay for it every time someone asks.

That's the entire trade: **either you prepare everyone's copy in advance, or you build it when they ask.** Push moves work to writes to make reads cheap. Pull keeps writes cheap and pays on every read.

DDIA uses the term **fan-out** for the multiplying factor: how many downstream operations one initial request creates <abbr title="[DDIA2 p. 35]">[i]</abbr>.

- Push does the fan-out at write time: one post → 200 mailbox writes.
- Pull does it at read time: one timeline request → a visit to 200 shelves.

The factor is the same 200. What differs is *who pays it*, and how often. You post once, but your followers read their timelines constantly, so paying at write time is usually the better deal. That one imbalance is why real feeds default to push.

---

## ⚙️ How it works

**Fan-out on write (push).** When an event occurs, the producing service works out who is interested and writes a copy of the event into each consumer's own precomputed view. That view might be a per-user timeline cache, an inbox, or a materialized list.

DDIA describes exactly this: push each new post to followers' timelines, so reading a timeline is a cheap lookup of a ready-made list rather than an expensive query <abbr title="[DDIA2 p. 35]">[i]</abbr>. Each timeline is **derived data**, a [materialized view](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc) that you must update on every relevant write <abbr title="[DDIA2 p. 36]">[i]</abbr>.

The delivery is almost always asynchronous. The service accepts the post, then hands the fan-out writes to a pool of workers through a [queue](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers). A spike in posts then makes the queue longer; users don't have to wait <abbr title="[DDIA2 p. 36]">[i]</abbr>.

**Fan-out on read (pull).** When an event occurs, you do almost nothing. You append it to the producer's own list and stop. The work happens when a consumer asks. Their read visits every producer they follow, gathers the recent items, merges them by timestamp, and returns the result. This is the naive timeline query: join posts, follows, and users, order by time, limit 1000 <abbr title="[DDIA2 p. 34-35]">[i]</abbr>. Writes are cheap, but the read is heavy and repeated.

**The arithmetic makes the default obvious.**

- **Pull:** 2 million timeline reads/second × 200 followed accounts = **400 million lookups/second** <abbr title="[DDIA2 p. 35]">[i]</abbr>.
- **Push:** 5,800 posts/second × 200 followers = **just over 1 million timeline writes/second** <abbr title="[DDIA2 p. 36]">[i]</abbr>.

Both sides have the same fan-out factor of 200. But pull pays it on 2 million reads a second, and push pays it on 5,800 writes a second. Push does roughly 350× fewer operations here, because reads vastly outnumber writes. That's the whole case for precomputing.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**The deciding factor is the read:write ratio, weighted by fan-out.**

- **Push wins when reads dominate writes**, as in feeds and timelines, where a post is read thousands of times.
- **Pull wins when writes dominate reads**, or when most items are never consumed. Think of a chatty producer with few active followers, or an audit log that people rarely query.

Ask yourself: for one event, how many times is the resulting view read before it changes again?

</div>

The diagram contrasts the two shapes. On write, the event pushes outward into many consumer views. On read, the consumer pulls inward from many producers.

```mermaid
flowchart LR
  classDef svc  fill:#dcfce7,stroke:#16a34a,color:#14532d;
  classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
  classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;

  subgraph WRITE["Fan-out on WRITE (push)"]
    direction LR
    P1["Producer posts once"]:::svc --> Q1["Fan-out workers"]:::async
    Q1 --> V1["Consumer A view"]:::data
    Q1 --> V2["Consumer B view"]:::data
    Q1 --> V3["Consumer C view"]:::data
    R1["A reads = cheap lookup"]:::svc -.-> V1
  end

  subgraph READ["Fan-out on READ (pull)"]
    direction LR
    L1["Producer X list"]:::data
    L2["Producer Y list"]:::data
    L3["Producer Z list"]:::data
    G1["Consumer reads = gather + merge"]:::svc --> L1
    G1 --> L2
    G1 --> L3
  end
```

**The hybrid.** Neither pure strategy survives the celebrity:

- **Pure push fails.** Push a celebrity's post to 100 million timelines, and one write becomes 100 million writes. DDIA notes that you can't simply drop those writes, and that handling celebrities *"can require a lot of infrastructure"* <abbr title="[DDIA2 p. 36]">[i]</abbr>.
- **Pure pull fails too.** It brings back the 400 million lookups/second for everyone else.

So mix them: **push for the many, pull for the expensive few.** Ordinary producers fan out on write into their followers' timelines. A small set of hot producers (celebrities) are exempt. You store their posts once, separately, and each reader *merges* them into their precomputed timeline at read time <abbr title="[DDIA2 p. 36]">[i]</abbr>.

A reader's timeline becomes *"my mostly precomputed list, plus a quick pull of the two or three celebrities I follow, merged by timestamp."* Most of the work stays precomputed. Only the pathological producers are pulled.

**The threshold between push and pull is a setting you tune.** You classify a producer as *"hot"* when their follower count crosses some line, say 100k–1M followers. (That's a rule of thumb, not from source; the exact cut is a capacity decision.) You push for everyone below the line. The line can move as your write budget changes, and producers can cross it in either direction as they gain or lose followers.

```mermaid
flowchart TB
  classDef svc  fill:#dcfce7,stroke:#16a34a,color:#14532d;
  classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
  classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
  classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;

  NP["Normal producer<br/>(≤ threshold followers)"]:::svc -->|push on write| FO["Fan-out workers"]:::async
  FO --> T1["Follower timeline 1"]:::data
  FO --> T2["Follower timeline 2"]:::data

  CEL["Celebrity producer<br/>(> threshold followers)"]:::svc -->|append once, no fan-out| CS["Celebrity post store"]:::data

  RD["Reader requests timeline"]:::edge --> MRG["Merge by timestamp"]:::svc
  T1 -.precomputed.-> MRG
  CS -.pulled + merged at read.-> MRG
  MRG --> OUT["Assembled home timeline"]:::edge
```

**There's a second safety valve, for the opposite problem.**

Some users follow tens of thousands of busy accounts, so their timeline receives a punishing rate of *writes*. They can't possibly read it all. DDIA notes that it's fine to **drop** some of those timeline writes and show only a sample <abbr title="[DDIA2 p. 36]">[i]</abbr>. Push doesn't have to be complete to be useful.

**Ordering and delivery guarantees.** Push fan-out is asynchronous and parallel, so two things need care:

- **Order isn't free.** If two of a producer's posts race through the worker pool, they can land in a follower's timeline out of order. Real systems sort by the item's own timestamp or sequence number at read time, rather than trusting insertion order.
- **Delivery is typically at-least-once.** A worker can crash after writing to some timelines but before acknowledging, and the retry delivers again to the ones it already reached. So the fan-out write must be **idempotent**: writing the same post to the same timeline twice must change nothing. You deduplicate on the post ID.

[Idempotency & exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once) covers that contract in full, and fan-out is one of its most common homes. DDIA raises this exact case. If the machine updating timelines dies partway, another must take over without missing any posts and without duplicating any. That is exactly-once semantics <abbr title="[DDIA2 p. 43-44]">[i]</abbr>.

---

## ⚖️ Trade-offs

| Strategy | Write cost | Read cost | Freshness | Use when |
| --- | --- | --- | --- | --- |
| **Push** (fan-out on write) | High — one event × fan-out writes; amplifies with follower count | Very low — read is a single precomputed lookup | Near-real-time for pushed items; bounded by worker lag | Reads ≫ writes; moderate, bounded fan-out; most consumers active |
| **Pull** (fan-out on read) | Very low — append once to producer's list | High — every read gathers + merges from N producers | Always current (built from source on demand) | Writes ≫ reads, or most produced items never read; huge/unbounded fan-out; inactive consumers |
| **Hybrid** (push + celebrity pull) | Bounded — normal producers pushed; hot producers exempt from fan-out | Low — precomputed base + small pull of hot producers, merged | Near-real-time; hot-producer items as fresh as the read | Skewed producer popularity — a few huge accounts among many small ones (the realistic case) |

The hybrid isn't a compromise you settle for. It's what production systems actually run. Producer popularity is heavily skewed in real life, and neither pure strategy survives that skew.

---

## 🔢 Numbers that matter

Everything here comes from the home-timeline case <abbr title="[DDIA2 p. 34-36]">[i]</abbr>:

- **Workload:** 500M posts/day → 5,800 posts/s average, 150,000/s peak. Average 200 follows and 200 followers per user. 10M concurrent users polling every 5s → 2M timeline reads/s.
- **Pull cost:** 2M reads/s × 200 followed accounts = **400M lookups/s.** This is the number push exists to avoid.
- **Push cost:** 5,800 posts/s × 200 followers = **~1M timeline writes/s.** That's large, but ~350× cheaper than pull, because writes (5,800/s) are far rarer than reads (2M/s).
- **The skew:** average fan-out is 200, but a celebrity's is >100M. One celebrity post under pure push = >100M writes. That single number forces the hybrid.
- **The read:write ratio decides.** The [scaling-reads](/synapse/system-design-from-first-principles/patterns/scaling-reads) lesson notes that content apps commonly run 100:1 reads to writes or higher, which is squarely push territory. Flip the ratio (many writes, few reads), and pull wins; see [scaling-writes](/synapse/system-design-from-first-principles/patterns/scaling-writes).

**Storage is the bill for push.** Precomputed timelines use memory or disk that pull doesn't need. Suppose you cap each timeline at ~1,000 entries of ~100 bytes. That's ~100 KB per user, and across hundreds of millions of users, it adds up to tens of terabytes. It's a real line in the budget.

---

## 🏭 In production

**X (Twitter)** is the best-known example of the hybrid. Accounts of its architecture describe ordinary posts being pushed into per-user timeline caches on write, while posts from very-high-follower accounts are merged in at read time. That's the same split DDIA describes in general terms <abbr title="[DDIA2 p. 36]">[i]</abbr>. Treat any specific follower threshold you read online as illustrative.

**Instagram- and Facebook-style feeds** follow the same shape, and they're the subject of the [News feed](/synapse/system-design-from-first-principles/case-studies/news-feed) case study. That case study is a full worked design; this lesson is the reusable pattern behind it.

**Beyond feeds, the same pattern appears constantly:**

- **Notifications and activity streams.** *"Someone commented on your photo"* fans out to interested users. Push into per-user inboxes for instant badges. Pull and merge for accounts that millions follow.
- **Materialized views and CQRS.** Precomputing a read model from a write model *is* fan-out on write. The event updates a derived view, so queries stay cheap. See [Event-driven, CQRS, outbox & CDC](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc).
- **Chat.** Pushing a group message to each member's device or inbox is fan-out on write. The [WhatsApp](/synapse/system-design-from-first-principles/case-studies/whatsapp) case study deals with exactly this for large groups, where a naive push to every member is the write explosion.
- **Cache warming.** You can precompute a popular result and push it into caches before anyone asks, or compute it on the first request. It's the same trade in different clothes.

**Three things are hard to operate in production:**

- **Keeping the workers from falling behind at peak.** Alarm on queue depth, not CPU. See [Long-running tasks](/synapse/system-design-from-first-principles/patterns/long-running-tasks).
- **Repairing timelines after a worker crash**, which needs writes you can safely replay.
- **Rebuilding a timeline when someone follows or unfollows**, because that changes what should already have been pushed.

None of these exist under pure pull. They're the price of precomputing, and you pay it because reads dominate.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The two explosions, stated plainly.**

- Fan-out on write for a *celebrity producer* is a **write explosion**. One action becomes 100M writes and saturates the fan-out workers.
- Fan-out on read for a *hot consumer* is a **read explosion**. So is a pull-only system at scale, even for normal users. Every request gathers again from hundreds of sources, and the read side melts.

An interviewer probes both ends. The senior answer is the hybrid plus the tunable threshold, not "just pick push."

</div>

Other traps:

- **Confusing the transport with the strategy.** *"I'll use WebSockets"* answers *how the bytes reach the client*, not *where the fan-out work happens*. Push vs pull and WebSocket vs SSE vs polling are separate choices, and you make both. Keep [Real-time delivery](/synapse/system-design-from-first-principles/building-blocks/realtime-delivery) and this pattern in separate boxes.
- **Forgetting that follows change.** Push works from *today's* followers. When someone follows a new account, their timeline should include some recent history, but you already pushed those posts to whoever was following *then*. New follows usually pull that history and backfill it.
- **Assuming push means synchronous.** If push blocks the producer's write until all N copies land, a viral post becomes a request timeout. Real push goes through a queue. The producer's write returns immediately, and delivery drains behind it <abbr title="[DDIA2 p. 36]">[i]</abbr>.
- **Ignoring wasted work for inactive consumers.** Push pays whether or not the recipient ever logs in. If most users are dormant, you've precomputed millions of timelines nobody reads. That's a real argument for pull, or for pushing only to followers who are online <abbr title="[DDIA2 p. 35]">[i]</abbr>.
- **Treating the threshold as fixed.** A rising creator crosses the celebrity line, and a faded one should cross back. Define a celebrity as *"follower count > threshold,"* not *"has a verified badge."* A badge puts people on the wrong side, and you either explode writes or pull for no reason.

---

## ✅ Check yourself

```quiz
{"prompt": "A product feed has a 200:1 read-to-write ratio, an average fan-out of ~150 consumers per event, and most consumers are active daily. Which strategy is the natural default?", "options": ["Fan-out on read (pull) — writes are rare so keep them cheap", "Fan-out on write (push) — reads dominate, so precompute each view", "Neither — the fan-out is too small to matter", "Always pull, then add a cache in front of the read"], "answer": "Fan-out on write (push) — reads dominate, so precompute each view"}
```

```quiz
{"prompt": "In a timeline system that pushes on write, an account with 90 million followers posts. Under pure push, what breaks, and what is the standard fix?", "options": ["Reads break; fix by adding read replicas", "One write fans out to 90M timeline writes (write explosion); fix by exempting the account and pulling+merging its posts at read time", "Nothing breaks; push scales linearly with followers", "Storage breaks; fix by deleting old posts"], "answer": "One write fans out to 90M timeline writes (write explosion); fix by exempting the account and pulling+merging its posts at read time"}
```

```quiz
{"prompt": "Fan-out workers deliver at-least-once, so a crashed-and-retried worker may write the same post to a follower's timeline twice. What property must the fan-out write have?", "options": ["Strong consistency across all timelines", "Idempotency — writing the same post id to the same timeline twice is a no-op", "Synchronous delivery to avoid retries", "Exactly-once network delivery from the queue"], "answer": "Idempotency — writing the same post id to the same timeline twice is a no-op"}
```

```quiz
{"prompt": "A user follows 40,000 extremely high-volume accounts. Their pushed timeline receives writes faster than they could ever read. What does DDIA suggest is acceptable here?", "options": ["Switch the whole system to pull for everyone", "Reject the user's follows beyond a limit", "Drop some of the timeline writes and show only a sample, since they can't read it all", "Store every write forever in cold storage"], "answer": "Drop some of the timeline writes and show only a sample, since they can't read it all"}
```

<details>
<summary>Why is the hybrid the production default rather than a fallback you settle for?</summary>

Because producer popularity is heavily *skewed*, not uniform. Average fan-out is ~200, but the distribution has a long tail that reaches >100M followers <abbr title="[DDIA2 p. 34]">[i]</abbr>.

- Pure push dies on that tail: a write explosion.
- Pure pull dies on the common case: 400M lookups/s.

Only the hybrid matches the actual shape of the data. It precomputes for the many small producers, and pulls and merges for the few enormous ones.

</details>

<details>
<summary>You're told fan-out and real-time delivery are "the same thing." How do you separate them?</summary>

**Fan-out is the *data-delivery strategy*.** It decides when you spread one event into many views: at write time (precompute) or at read time (gather).

**Real-time delivery is the *transport*.** It decides how an update crosses the last hop to a connected client: WebSocket, SSE, long polling, or client polling.

The two are independent. You can push on write and deliver over polling, or pull on read and deliver over WebSocket. Deciding one tells you nothing about the other, so answer both explicitly in an interview.

</details>

<details>
<summary>When would you deliberately choose fan-out on read for the whole system?</summary>

When writes dominate reads, or when most items are never consumed. For example:

- **An audit or event log** that is written constantly but queried rarely. Precomputing a view per viewer would be enormous wasted work. Build the view on the rare read.
- **A brand-new social app where most accounts are dormant.** Pushing to millions of timelines nobody opens burns capacity. Pull until you see real read pressure, then precompute.
- **Fan-out with no upper limit**, where no threshold keeps push affordable.

</details>

---

## 🔬 PoC — Proof of concepts

Fan-out on write vs on read is easiest to believe when you can run it:

- [Our News Feed POC](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/07-case-studies/03-news-feed)
  — the case study's hybrid fan-out implemented end to end (push for normal users, pull for
  celebrities); from `_proof-of-concepts/07-case-studies/03-news-feed/`, `./run`.
- [Redis](https://github.com/redis/redis) — sorted sets (`ZADD`/`ZREVRANGE`) are how push-model
  timelines are actually materialized per user; the data structure this pattern leans on.
- [System Design Primer — fan-out](https://github.com/donnemartin/system-design-primer) — the
  push/pull/hybrid trade-off with the celebrity-follower problem that forces the hybrid.

---

## 📚 Sources


- DDIA2 ch. 2 pp. 34–36 (home-timeline fan-out: materializing/updating timelines, fan-out factor, celebrity carve-out, dropping writes for heavy-follow users) and p. 43–44 (crash-mid-fan-out → exactly-once).
- · Cross-links: [News feed](/synapse/system-design-from-first-principles/case-studies/news-feed) case study (the worked design this pattern generalizes), [Real-time delivery](/synapse/system-design-from-first-principles/building-blocks/realtime-delivery) (transport), [Idempotency & exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once), [Event-driven, CQRS, outbox & CDC](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc).
