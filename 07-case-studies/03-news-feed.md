---
title: "Design a News Feed"
summary: "The fan-out canonical, with the textbook's own arithmetic: pull vs push timelines at 400-million-lookups scale, the celebrity problem and the hybrid that resolves it, and why seeing your own post is a consistency guarantee you design for."
essential: true
---

# 📰 Design a News Feed

> **Prerequisites:** [Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements), [Data Models](/synapse/system-design-from-first-principles/data-foundations/data-models) | **You'll be able to:** run the delivery framework on the classic fan-out problem; do the pull-vs-push arithmetic that decides the architecture, and defend the hybrid this lesson lands on, which is also DDIA's conclusion; name the consistency guarantee behind *"why can't I see my own post?"* and three ways to provide it.

---

## 🤷 Why Bother?

*"Design a news feed — Facebook's, say."* Users create posts and follow other users. Opening the app shows recent posts from the people they follow, newest first. Scrolling shows older ones. That's the entire product.

This is our third run of [the delivery framework](/synapse/system-design-from-first-principles/foundations/the-interview-at-10000-feet) in this module. The [URL shortener](/synapse/system-design-from-first-principles/case-studies/url-shortener) was a read-scaling problem, and [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster) was a contention problem. This one is the classic **fan-out** problem: one action by one user becomes work for millions.

It's also special in one way. DDIA's second edition uses this exact system, a social network with home timelines, as its running case study, with worked load numbers <abbr title="[ch. 2 pp. 33–36]">[i]</abbr>.

Other designs make you invent estimates. Here you can check your arithmetic against the textbook, and this lesson does, with page cites.

**Functional requirements**:

1. Users can create posts.
2. Users can follow other users. A follow goes one way, unlike an early Facebook friendship, which goes both ways.
3. Users can view a feed of posts from the accounts they follow, in chronological order.
4. Users can page through that feed.

*Out of scope:* likes and comments; private or restricted posts. Assume users are already authenticated.

**Non-functional requirements, with numbers**:

1. Highly available, explicitly at the expense of consistency. Posts may be up to **1 minute out of date**.
2. Posting and loading a feed return in **< 500 ms**.
3. Scale to **2 billion users**.
4. **Unlimited follows, unlimited followers.**

Requirement 4 sounds generous. It's a planted trap. *"Unlimited followers"* lets the interviewer ask what happens when an account with a hundred million followers posts. That's the celebrity problem, and it's this design's decisive deep dive.

DDIA's version of the brief adds one more number worth saying out loud: a post should reach followers' feeds within about **five seconds** <abbr title="[ch. 2 p. 35]">[i]</abbr>. We'll judge the delivery pipeline by both numbers, the five-second target and the one-minute limit.

---

## 💡 Intuition first

Start naive, and say that you're doing it. Name the scaling problems you see coming while you sketch the simple version. A mostly complete design that you then deepen beats a perfect fragment.

You need three tables: **users**, **posts**, and **follows**. DDIA opens with exactly this schema (its Figure 2-1) <abbr title="[ch. 2 p. 34]">[i]</abbr>. The feed is a query you run when someone asks:

1. Look up whom the reader follows.
2. Fetch those authors' recent posts.
3. Sort by time, newest first, and return the first page.

In SQL, that's one join across posts and follows, with `ORDER BY timestamp DESC LIMIT` <abbr title="[ch. 2 pp. 34–35]">[i]</abbr>. It meets every functional requirement. For a small product, you'd be done.

**Now run the textbook's numbers at it.** Posts must appear within ~5 seconds. Without a way to push, the client can only **poll**: it runs the feed query again every 5 seconds while the app is open.

- 10 million users online means **2 million feed queries per second** <abbr title="[ch. 2 p. 35]">[i]</abbr>.
- Each query touches every followed account, 200 on average. So the storage layer faces **400 million lookups per second**, and more for users who follow tens of thousands of accounts <abbr title="[ch. 2 p. 35]">[i]</abbr>.

Four hundred million per second isn't a number you fix by adding replicas. And almost all of that work is *waste*. Most polls find nothing new, yet each one computes the same join from scratch.

**One instinct saves the design: do the work when the post is created**, not when someone reads. A post is written once and read by hundreds of followers. Move the join to the write path, and each follower's feed becomes a ready-made answer waiting to be fetched. It's the difference between a newspaper delivered to your door and a trip to every reporter's desk each morning.

That one decision is what this case study is about. *Where does the join between posts and follows happen: at read time (pull), at write time (push), or both?*

**Push isn't free.** Put numbers on it before you celebrate. 5,800 posts arrive per second on average, and each goes to ~200 followers. That's just over **1 million timeline writes per second** <abbr title="[ch. 2 p. 36]">[i]</abbr>. It's a big bill, but roughly 350× smaller than the read-side one.

Requirement 4 is still waiting, though. The *average* post reaches 200 followers, but some accounts have over 100 million <abbr title="[ch. 2 p. 34]">[i]</abbr>.

For them, push turns one tap into a hundred million writes. The deep dives deal with both extremes.

---

## ⚙️ How it works

### 🧱 Core entities

Keep this stage to a spoken list. The detail comes later.

- **User** — an account in the system.
- **Follow** — a one-way link, from follower to followee. You must be able to query this many-to-many relationship in *both* directions. *"Whom does X follow?"* builds X's feed. *"Who follows X?"* drives the fan-out of X's posts. Each direction needs an index. Here, that's a table keyed one way, plus a secondary index for the reverse (see [data modeling](/synapse/system-design-from-first-principles/data-foundations/data-models)).
- **Post** — author, content, creation timestamp.

DDIA's case study uses the same three tables <abbr title="[ch. 2 p. 34]">[i]</abbr>. The data model is settled, so spend your minutes elsewhere.

### 🔌 The API

You need one endpoint per functional requirement, using [REST with the obvious verbs](/synapse/system-design-from-first-principles/foundations/api-design):

```
POST /posts
{ "content": { ... } }
→ 201 { "postId": "..." }

PUT /users/{userId}/followers
→ 200  — idempotent; unfollow is a DELETE

GET /feed?cursor={oldestSeenTimestamp}&limit=20
→ 200 { "posts": [ ... ], "nextCursor": "..." }
```

Two details earn credit when you say them:

- **Follow is a `PUT`**, because following twice must change nothing. You get idempotency for free.
- **The feed uses a cursor**, the timestamp of the oldest post the reader has seen. Each page asks for *"the next N older than T."* Deep dive #2 explains why it isn't an offset.

### 🗺️ High-level design

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
user: "Client" {class: client}
gw: "API gateway / LB" {class: edge}
post: "Post service" {class: svc}
follow: "Follow service" {class: svc}
feed: "Feed service\nnaive: join at read time" {class: svc}
posts: "Posts store\n+ (author, createdAt) index" {class: data}
follows: "Follows store\nindexed in both directions" {class: data}
user -> gw
gw -> post: "POST /posts"
gw -> follow: "PUT /users/{id}/followers"
gw -> feed: "GET /feed"
post -> posts: "insert post"
follow -> follows: "insert edge"
feed -> follows: "1 · whom do I follow?"
feed -> posts: "2 · recent posts by those authors"
```

**Write paths.** Creating a post is an insert through a stateless post service that scales out. Following someone inserts one row. Nothing interesting fails here. Say so, and keep moving.

**Read path, naive on purpose.** The feed service finds the accounts the reader follows, pulls each author's recent posts through an index on author and timestamp, merges them by time, and returns a page. As you draw it, raise three alarms out loud:

- The reader may follow *many* accounts.
- Each account may have *many* posts.
- The merged set can be huge.

You've built the pull design whose arithmetic already failed in *"Intuition first."* That's deliberate. Now the deep dives repair it, and the interviewer watches your reasoning.

---

## 🤿 Deep dives

### 📣 Fan-out: pull, push, and the hybrid that actually ships

**Fan-out** is the multiplier from one incoming request to the work it causes downstream <abbr title="[ch. 2 p. 35]">[i]</abbr>. This design has it on both sides. The architecture question is which one you choose to pay, and the numbers make the comparison honest:

- **Pull (fan-out on read)** spreads *reads*. One feed load touches all ~200 followed accounts. 2M feed queries/sec × 200 accounts = **400M lookups/sec**, mostly computing answers that haven't changed <abbr title="[ch. 2 p. 35]">[i]</abbr>.
- **Push (fan-out on write)** spreads *writes*. One post touches all its followers' feeds. 5,800 posts/sec × 200 followers = **just over 1M timeline writes/sec** <abbr title="[ch. 2 p. 36]">[i]</abbr>.

Push wins by roughly 350×, because people post rarely and read constantly.

**How push works.** You **materialize the timeline**. When someone creates a post, you insert its ID into a precomputed feed for every follower. DDIA compares it to delivering mail to a mailbox <abbr title="[ch. 2 p. 35]">[i]</abbr>. Reading the feed becomes one key lookup. Two properties follow:

- **The timeline is derived data.** It's a materialized view of the join between posts and follows, and you must update it on every write <abbr title="[ch. 2 pp. 35–36]">[i]</abbr>.
- **You can queue the delivery work.** Posting spikes reach 150,000 posts/sec <abbr title="[ch. 2 p. 34]">[i]</abbr>. During a spike, you enqueue the deliveries and accept some lag. Reads stay fast, because they come from the cache <abbr title="[ch. 2 p. 36]">[i]</abbr>. So the five-second target becomes a goal for a background pipeline, not a deadline for the user's request.

Here is the write path, built up in three steps:

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
label: "Step 1 — accept the post, defer the delivery"
author: "Author" {class: client}
post: "Post service" {class: svc}
posts: "Posts store" {class: data}
q: "Fan-out queue" {class: async}
author -> post: "POST /posts"
post -> posts: "1 · write the post"
post -> q: "2 · enqueue {postId, authorId}" {style.stroke-dash: 3}
post -> author: "3 · 201 — returns before any fan-out" {style.stroke-dash: 3}
```

```d2
direction: right
classes: {
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
label: "Step 2 — workers materialize follower timelines"
q: "Fan-out queue" {class: async}
workers: "Fan-out workers\nhorizontally scaled" {class: svc}
follows: "Follows store\nwho follows the author?" {class: data}
tl: "Timeline store\nuserId → capped list of post IDs" {class: data}
q -> workers: "consume, at-least-once"
workers -> follows: "1 · look up followers"
workers -> tl: "2 · prepend postId into each\nfollower's timeline (~200 avg)"
```

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
label: "Step 3 — the celebrity bypass: merge at read time"
reader: "Reader" {class: client}
feed: "Feed service" {class: svc}
tl: "Timeline store\nprecomputed IDs — ordinary accounts" {class: data}
posts: "Posts store\ncelebrity posts + hydration" {class: data}
reader -> feed: "GET /feed"
feed -> tl: "1 · read precomputed post IDs"
feed -> posts: "2 · pull recent posts from\nflagged celebrity follows"
feed -> feed: "3 · merge two\ntime-sorted streams"
feed -> posts: "4 · hydrate IDs → content"
```

The queue needs only at-least-once delivery and high scale (SQS fits). Watch for one operational wrinkle: the work per message varies enormously. One message might mean 200 timeline writes, and another a million. Split large jobs, or they'll overload some workers while others idle.

**The celebrity problem.** The average fan-out is 200, but the *distribution* is the trap. Some accounts have over 100 million followers <abbr title="[ch. 2 p. 34]">[i]</abbr>. One post from them is 100M+ timeline writes. To hit the five-second target, you'd need ~20 million writes per second for a single post. (That's our arithmetic from the case study's numbers.) The obvious answers fail:

- **Write to everyone directly from the post service.** You hit connection limits, and one server does millions of writes while its neighbors idle.
- **Use the async queue.** That only moves the problem into one monstrous message.
- **Drop some deliveries.** That's not acceptable here. A celebrity's followers must see the post <abbr title="[ch. 2 p. 36]">[i]</abbr>.

**The hybrid.** DDIA's solution is to handle celebrities *separately*. Store their posts apart from the materialized timelines, and merge them in when each user reads their feed <abbr title="[ch. 2 p. 36]">[i]</abbr>. In practice:

1. Mark the follow links to very popular accounts as *not precomputed*.
2. Have the fan-out workers skip them.
3. At read time, have the feed service merge the precomputed timeline with a live query of those few accounts.

**Push for the many, pull for the huge.** Every feed read becomes a small merge of two lists sorted by time: the materialized one, plus fresh posts from the handful of celebrities the reader follows. The threshold between them is a dial you can tune. Raise it, and more accounts are pushed, so the write pipeline carries more load. Lower it, and more accounts are pulled, so reads do more merging.

**Going deeper: the other extreme.** Some users *follow* thousands of busy accounts, so their own timeline receives a torrent of writes. DDIA's answer is blunt. They can't possibly read it all, so it's acceptable to **drop some of their timeline writes** and show a sample <abbr title="[ch. 2 p. 36]">[i]</abbr>.

Say that plainly. The materialized feed is not a ledger. It's a best-effort view that promises freshness, not completeness. For someone who follows a huge number of accounts, some posts will never arrive, by design.

You can get to the same place by changing the product. Facebook caps friendships at 5,000. And a user who follows 100k accounts won't notice posts arriving minutes late. Asking *"can the product bend?"* is itself a senior move.

**Going deeper: the crash.** A fan-out worker dies after delivering a post to 60,000 of 100,000 followers. Nothing downstream repairs a materialized timeline. A missed delivery isn't fixed *"eventually"*; it's permanently invisible. So another worker must take over **without missing or duplicating posts**. DDIA says exactly this scenario requires [exactly-once semantics](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once) <abbr title="[ch. 2 pp. 43–44]">[i]</abbr>.

The practical approach (rule of thumb, not from source) combines two things: a queue that redelivers after a crash, and a timeline insert that's idempotent. Insert the same post ID twice, and you still have one entry. Together, they behave like exactly-once.

### 🗂️ Feed storage & pagination: what a timeline physically is

*"Precomputed feed"* sounds abstract until you ask what's actually stored. DDIA's chapter 3 answers precisely. The materialized timeline is **a cache of the join** between posts and follows, and the fan-out process keeps that copy consistent <abbr title="[ch. 3 p. 74]">[i]</abbr>. Denormalization always comes with an obligation: some process must update every copy when the source changes <abbr title="[ch. 3 p. 74]">[i]</abbr>.

**Store IDs, not post text.** X's materialized timeline stores only the post ID, the poster's user ID, and a little extra, not the content <abbr title="[ch. 3 pp. 74–75]">[i]</abbr>. So reading a feed performs two joins *in application code*. It turns post IDs into content and stats, and sender IDs into names and avatars. DDIA calls this *"hydrating the IDs"* <abbr title="[ch. 3 pp. 74–75]">[i]</abbr>.

Why accept joins at read time in a design that exists to avoid them?

- **The referenced data changes fast.** Like counts and profile photos change constantly, so copies would be out of date the moment you wrote them.
- **Copies would be huge.** You'd duplicate the text into every follower's timeline.
- **Hydration scales.** It runs well in parallel, and its cost doesn't depend on how many followers the author has. Joins at read time aren't inherently a barrier to scale <abbr title="[ch. 3 p. 75]">[i]</abbr>.

To be honest about it, hydration works because the posts store sits behind heavy caching. A post is written once and read an enormous number of times, which is ideal for a cache. [Caching](/synapse/system-design-from-first-principles/building-blocks/caching) has a full lesson. For now, read *"hydrate"* as *"read a record that's very easy to cache."*

**How big is it?** Cap each materialized timeline at ~200 entries. At ~10 bytes per post ID, that's ~2 KB per user, or ~4 TB across 2B users. That's easily affordable, which is the point.

The cap has a consequence. Page back far enough, and the materialized feed simply ends. The answer is the design's own history: fall back to the pull path, and query follows and posts directly. Almost nobody pages that deep, just as almost nobody reaches page 30 of search results. So the fallback is allowed to be slow.

**What shape is the store?** It maps a user ID to a capped list of IDs in time order, and it absorbs ~1.16M small inserts per second across all its machines. [Log-structured storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) are built for that kind of write-heavy load. In-memory lists with persistence work too. Name the shape, not a brand.

**Cursor pagination.** The cursor is the timestamp of the oldest post the reader has seen, and each page requests *"the next N older than T."* Offsets would break a feed in two ways:

- New posts arriving between pages shift every position, so page 2 repeats the end of page 1.
- `OFFSET 100000` forces the store to produce and throw away 100k rows.

A cursor names a *record*, not a position. It's a bookmark in the text rather than "page 47," which moves when someone inserts pages. New posts can't shift it, and the store can seek straight to it. [The API-design lesson](/synapse/system-design-from-first-principles/foundations/api-design) covers the mechanics. That includes the tie-breaker: timestamps can collide, so production cursors are effectively `(timestamp, postId)`.

One more elegant point is worth saying in the room. The cursor works perfectly with the hybrid read. The feed service is already merging two lists sorted by time, and the cursor is the point both lists start from.

### 👀 Seeing your own post: read-your-writes, made concrete

This bug report never stops coming: *"I posted, refreshed, and my post was gone. So I posted it again."* Now it's up twice, and the user thinks your product is haunted.

This architecture has two separate async gaps that can cause it:

- **Replication lag.** The posts store uses [leader-based replication](/synapse/system-design-from-first-principles/distributed-data/replication), with reads on followers. The refresh hit a replica that hasn't applied the write yet. This is eventual consistency, and *"eventually"* is deliberately vague. It's normally under a second, but near capacity it can stretch to seconds or minutes <abbr title="[ch. 6 p. 209]">[i]</abbr>.
- **The fan-out pipeline itself.** Your own timeline entry waits in the same queue as everyone else's, seconds behind by design.

Both are comfortably inside the one-minute limit, and that's the trap. A minute's delay is fine for posts from *others*, because you don't know what you haven't seen. It's disastrous for your *own*, because you know exactly what should be there.

```mermaid
sequenceDiagram
    autonumber
    participant U as You
    participant W as Write path (leader)
    participant R as Feed read (lagging replica)
    U->>W: POST /posts — "big news!"
    W-->>U: 201 Created
    Note over W,R: replication + fan-out still in flight
    U->>R: GET /feed  (reflex refresh)
    R-->>U: feed without "big news!"
    Note over U: "did it fail?" → post again → duplicate
```

Ask for the guarantee by name: **[read-after-write (read-your-writes) consistency](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering)**. Users always see their *own* updates; it promises nothing about anyone else's <abbr title="[ch. 6 p. 210]">[i]</abbr>.

That narrow scope keeps it cheap. You aren't making the feed strongly consistent, just consistent for the person who posted. DDIA gives three techniques <abbr title="[ch. 6 pp. 210–211]">[i]</abbr>:

1. **Send self-reads to the leader.** Read anything the user might have changed (their own posts, their profile) from the leader, and everyone else's data from replicas.
2. **Route by time.** For one minute after a user's last write, serve their reads from the leader. Separately, stop reading from any replica that lags more than a minute.
3. **Have the client remember.** The client keeps the (logical) timestamp of its latest write. The system serves its reads only from a replica that has caught up to that point, and otherwise waits or goes elsewhere.

For this feed, a layered answer works well in production. (Rule of thumb, not from source: the techniques above are DDIA's, and this combination is engineering.)

- Let the client show the new post at the top of the feed immediately.
- Have the write path insert the author's post into *their own* timeline synchronously. It's a fan-out of exactly one that never touches the queue.
- Rely on technique 3 for anything the first two miss.

**The cross-device wrinkle** <abbr title="[ch. 6 p. 211]">[i]</abbr>. Post from your phone, and refresh on your laptop. The laptop never made the write, so *its* remembered timestamp knows nothing about it. The last-write timestamp has to live on the server, shared across the user's devices. Worse, different devices may be routed to different regions. So you may have to send all of a user's requests to one region.

**Going deeper: the feed shouldn't travel back in time either.** Refresh twice, and the second read may land on a replica that's *further* behind than the first. A post you just saw vanishes. The guarantee that forbids this is **monotonic reads**, which is weaker than strong consistency but stronger than eventual. The classic implementation sends each user's reads to the same replica, chosen by a hash of the user ID <abbr title="[ch. 6 pp. 212–213]">[i]</abbr>.

Take DDIA's design rule with you too. Decide *now* how the app behaves if lag grows to minutes. If the answer is *"badly,"* design the guarantee in, rather than pretending that asynchronous replication is synchronous <abbr title="[ch. 6 p. 214]">[i]</abbr>.

Here is the whole design as a **walkthrough**, in three boards rather than one picture: the system in
context, its containers, and the code level inside the decisive service. Click any box with a link badge to go
down a level. The ◀ ▶ ⌂ controls and the board menu take you back out.

```d2 boards name="c4-news-feed" root="System Context"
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

sys: "News Feed\n[Software System]" {
  class: svc
  link: layers.container
}

user -> sys: "HTTPS: post, follow, read feed"

layers: {
  container: {
    direction: down

    user: "User\n[Person]" {
      class: client
      shape: person
    }

    api: "Feed API\n[Python · FastAPI]" {
      class: svc
      link: _.layers.code
    }

    posts: "Post store\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    graph: "Follow graph store\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    queue: "Fan-out queue\n[Redis Stream]" {
      class: async
      shape: queue
    }

    workers: "Fan-out workers\n[Python worker]" {
      class: svc
      link: _.layers.code
    }

    timelines: "Timeline cache\n[Redis]" {
      class: data
      shape: cylinder
    }

    api -> posts: "write post · hydrate ids"
    api -> queue: "post event (async)"
    queue -> workers: "deliver post events"
    workers -> graph: "read follower lists"
    workers -> timelines: "insert post id per follower"
    api -> timelines: "read timeline ids (+ celebrity merge)"
  }

  code: {
    direction: down

    api: "Feed API\n[Python · FastAPI]" {
      class: svc

      timeline_reader: "TimelineReader" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/03-news-feed/domain/timeline_reader.py"
      }
      celebrity_merger: "CelebrityMerger" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/03-news-feed/domain/celebrity_merger.py"
      }
    }

    workers: "Fan-out workers\n[Python worker]" {
      class: svc

      fanout_consumer: "FanoutConsumer" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/03-news-feed/domain/fanout_consumer.py"
      }
      timeline_fanout: "TimelineFanout" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/03-news-feed/domain/timeline_fanout.py"
      }
    }

    queue: "Fan-out queue\n[Redis Stream]" {
      class: async
      shape: queue
    }

    timelines: "Timeline cache\n[Redis]" {
      class: data
      shape: cylinder
    }

    graph: "Follow graph store\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    posts: "Post store\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    api.timeline_reader -> api.celebrity_merger: "merge streams"
    workers.fanout_consumer -> workers.timeline_fanout: "fan out(post)"
    api -> queue: "post event (async)"
    queue -> workers: "deliver post events"
    api.timeline_reader -> timelines: "LRANGE ids"
    api.timeline_reader -> posts: "hydrate"
    api.celebrity_merger -> posts: "recent celebrity posts"
    workers.timeline_fanout -> graph: "followers(author)"
    workers.timeline_fanout -> timelines: "idempotent insert"
  }
}
```

### 🛠️ Hands-on: run this design

A **runnable implementation** lives at `_proof-of-concepts/07-case-studies/03-news-feed/` in the book's repository. It has a FastAPI feed API and a **separate fan-out worker**, over Postgres and Redis (a stream for the queue, plus the timeline cache). Its four classes (`TimelineReader`, `CelebrityMerger`, `FanoutConsumer`, `TimelineFanout`) match the code board above one for one.

```bash
cd _proof-of-concepts/07-case-studies/03-news-feed
./run            # frees ports 8330–8332, builds, starts api + worker, waits healthy
./run test       # smoke + the hybrid fan-out demonstration
./run stop
```

`./run test` makes the hybrid concrete:

- A **normal** author's post is pushed on write into a follower's materialized timeline. You can see it at `GET /timeline/{id}`.
- The worker *skips* a **celebrity** author's post, so it's absent from the materialized timeline. It still appears in `GET /feed`, tagged `"source": "celebrity-merge"`, because the reader pulls it in and merges it by time.

Push for the many, pull for the few. That's the whole design.

---

## 🧱 Component reference

<details>
<summary>12 components — what each one owns, the invariant it protects, and where it breaks</summary>

### 👤 User
`Actor` · `Human · HTTPS`

The **User** is the only actor in the model, and creates both sides of the fan-out arithmetic. Users *post* rarely: 5,800 posts/s across the whole system. They *read their feed* constantly: 2 million feed queries/s when 10M concurrent users poll every 5 seconds. That's roughly 345 feed reads for every post, and it's why the system does its expensive work at write time.

**Responsibilities**

- Create posts (`POST /posts`). Each one becomes ~200 timeline writes downstream, on average.
- Follow other users. Each follow is a one-way link that decides whose posts land in their feed.
- Read the home timeline (`GET /feed`), paging back with a cursor.

Everything reaches the system over HTTPS through the **Feed API**. The user never sees the queue, the workers, or the caches behind it.

**Where it breaks.** Users are also the ones who notice inconsistency. The anomaly they reliably spot is *their own* post missing after a refresh, which is the read-your-writes gap in the third deep dive. And the extreme accounts, with 100M+ followers, are what force the hybrid. Designing for the *average* user is the trap.

### 🏢 News Feed
`System` · `Hybrid fan-out (push + read-time merge)`

The **News Feed** system answers one question fast, for 2 billion users: *"what did the people I follow post, newest first?"* One piece of arithmetic rules every box inside it:

- Computing the feed at read time costs **400M lookups/s** (2M polling queries × ~200 followed accounts).
- Precomputing it at write time costs **~1M timeline writes/s** (5,800 posts/s × ~200 followers).

Push wins by roughly 350×. So the system builds every user's timeline in advance, *except* where fan-out explodes.

**Responsibilities**

- Accept posts and follows. Store posts durably in the **Post store** and follow links in the **Follow graph store**.
- Fan each post out asynchronously (**Feed API** → **Fan-out queue** → **Fan-out workers** → **Timeline cache**), with a target of ~5 seconds.
- Serve `GET /feed` as a cheap read: precomputed IDs, turned into content, merged with live celebrity posts.

The defining decision is the **hybrid**. Push for the many (~200 followers). Pull for the huge (100M+ followers), whose posts skip fan-out and merge in at read time.

**Where it breaks.** Nothing checks the timeline against its source later, so a worker that crashes mid-fan-out would silently lose deliveries. That's why the pipeline pairs at-least-once redelivery with idempotent inserts. Staleness lives in the queue: fan-out lag *is* what users feel.

### ⚙️ Feed API
`Service` · `Python · FastAPI`

The **Feed API** is the system's only synchronous part. It handles post creation and timeline reads, both within the &lt;500 ms budget.

**Responsibilities**

- `POST /posts` writes the post to the **Post store**, enqueues `{postId, authorId}` on the **Fan-out queue**, and returns `201`. The response never waits for fan-out. The queue is where the request ends and the background pipeline begins.
- `GET /feed` works in two stages: **IDs, then hydrate**. It reads the precomputed ID list from the **Timeline cache** and merges in live posts from any celebrities the reader follows. Then it turns the IDs into content from the Post store. It pages by cursor (the oldest timestamp seen), not by offset.

Two classes carry the read path:

```mermaid
classDiagram
    class TimelineReader {
        +read(user, cursor) FeedPage
    }
    class CelebrityMerger {
        +merge(precomputed, live) list
    }
    TimelineReader --> CelebrityMerger : merge streams
    TimelineReader --> TimelineCache : LRANGE ids
    TimelineReader --> PostStore : hydrate
    CelebrityMerger --> PostStore : recent celebrity posts
```

**TimelineReader** owns the lookup, the hydration, and the cursor. **CelebrityMerger** is the read-time half of the hybrid. Celebrity posts never went through the write path, so the reader merges two lists sorted by time on every request.

**Where it grows.** The API is stateless and scales out, so its ceiling is the stores behind it. Hydration survives at scale only because posts are written once and read an enormous number of times, which suits a cache perfectly.

### 🧩 TimelineReader
`Code` · `Python`

**TimelineReader** owns `GET /feed`, a read that must finish in under 500 ms, 2M times a second. It stays fast by doing almost no work, because the fan-out pipeline already did it.

**Responsibilities**

- Read the materialized ID list from the **timeline cache** (`LRANGE` on the reader's key). That's one lookup, not a query across 200 accounts.
- Hand that list to **CelebrityMerger**, which folds in live posts from any celebrities the reader follows.
- **Hydrate** the merged IDs into content from the post store. The design accepts this read-time join, because posts cache so well and the cost doesn't depend on follower counts.
- Page by **cursor**: *"the next N older than T,"* with `(timestamp, postId)` as the tie-breaker, because timestamps can collide.

The cursor matters. Offsets break in a feed: new posts shift every position, so page 2 repeats the end of page 1, and `OFFSET 100000` produces and discards 100k entries. A cursor names a *record*, not a position. It also fits the hybrid read, because both lists start from the same point.

**The invariant it protects:** a page stays stable while new posts arrive. No entry is repeated or skipped at the page boundary, because the cursor points at a record that inserts can't shift.

**Where it grows.** Past the ~200-entry cap, the materialized feed ends, and the reader falls back to the pull path, which is allowed to be slow. See `_proof-of-concepts/07-case-studies/03-news-feed/domain/timeline_reader.py`.

### 🧩 CelebrityMerger
`Code` · `Python`

**CelebrityMerger** is the read-time half of the hybrid. It exists because one post from an account with 100M+ followers would mean ~20M timeline writes per second, and no write path survives that.

**Responsibilities**

- Identify the few celebrity accounts that *this reader* follows, the ones the fan-out workers deliberately skipped.
- Query their recent posts live from the **post store**, a lookup that caches very well.
- Merge two lists sorted by time (the materialized timeline and the live celebrity posts), both starting from the caller's cursor.

The merge is cheap. Both lists arrive sorted, so you walk down them side by side for a page's worth of entries. The cost depends on how many celebrities the *reader* follows (a handful), not on how many followers the *celebrity* has (the number that killed the write path). That's the whole hybrid: push for the many, pull for the huge.

**The invariant it protects:** every celebrity post appears in every follower's feed **without ever going through the fan-out pipeline**. Skipping a post at write time never means missing it at read time.

**Where it grows.** The celebrity threshold is a dial. Raise it, and the write pipeline carries more load. Lower it, and reads do more merging. See `_proof-of-concepts/07-case-studies/03-news-feed/domain/celebrity_merger.py`.

### 🗄️ Post store
`Relational database` · `PostgreSQL`

The **Post store** is the system of record for posts: `id → author, content, timestamp`. Everything else that holds post data, including every entry in every timeline, is a derived copy of this table.

**Responsibilities**

- Accept new posts from the **Feed API**. Write volume is the easy part of this design. 5,800 posts/s on average is a modest load for a partitioned relational store.
- Serve **hydration**. Timelines store only post IDs, so every feed read comes back here to turn them into content. This is deliberate. Like counts and author profiles change too fast to copy into 200 follower timelines each.
- Serve **CelebrityMerger**'s live queries. Celebrity posts live *only* here, and are never fanned out.

Why fetch content separately? The cost of hydration is limited: about a page's worth of lookups, which run in parallel and don't depend on anyone's follower count. The join it replaced, across all followed accounts, had no limit.

**Where it breaks.** Every feed read lands here, so the store lives or dies by its cache hit rate, and a hot celebrity post is the classic hot key. It's also the root of recovery. You can rebuild a lost timeline from posts and follows, but a lost post is gone.

### 🗄️ Follow graph store
`Relational database` · `PostgreSQL`

The **Follow graph store** holds the links between followers and the accounts they follow. The system must query this many-to-many relationship in *both* directions, and that's the whole subtlety of this box.

**Responsibilities**

- Store one row per follow, inserted when a user follows someone. It's an idempotent `PUT`, so following twice changes nothing.
- Answer **"who follows X?"** for the **Fan-out workers**. Every post triggers this read, and the list *is* the fan-out. Its length (~200 on average, 100M+ at the extreme) decides how much work one post becomes.
- Answer **"whom does X follow?"** for the read-path fallback and the celebrity merge. The reader's own list shows which celebrity accounts to query live.

Both directions need an index. The lesson uses a table keyed one way, plus a secondary index for the reverse. The *distribution* stored here shapes the design. The hybrid exists because a few accounts have enormous follower counts, and the celebrity flag is effectively an attribute of an account here.

**Where it breaks.** Every fan-out job needs the follower list, so a slow read here delays delivery directly. New follows also affect only *future* posts. Follow someone today, and your timeline knows nothing about their older posts until a backfill or a read-time patch adds them.

### 🌊 Fan-out queue
`Event stream` · `Redis Stream`

The **Fan-out queue** buffers post events between the API and the workers. It's the design's **async boundary**, the line where *"handle it before returning 201"* ends and *"handle it within the freshness target"* begins.

**Responsibilities**

- Accept a small `{postId, authorId}` event from the **Feed API** as soon as a post is stored. The author's `201` never waits for delivery.
- Hold events through spikes. Posting peaks reach ~26× the average (150k posts/s vs 5,800/s). The queue turns that burst into *lag*, not into blocked writes or a melted timeline store.
- Deliver events to the **Fan-out workers** **at least once**. If processing crashes, the queue delivers the event again and never drops it.

Why have a queue at all? The fan-out (~200 timeline writes per post, ~1M/s in total) is too much work for the user's request. But it can wait a little. The goal is for a post to reach followers within ~5 seconds, which is a target for this pipeline, not a deadline for the request.

**Where it breaks.** At-least-once means duplicates by design. They're safe only because the insert downstream is idempotent. Queue *depth* is also misleading: one celebrity-sized job can starve everything behind it while the depth looks fine. Watch the age of the oldest undelivered post instead. The queue turns overload into staleness, which is exactly the trade that the one-minute limit allows.

### 🛠️ Fan-out workers
`Worker` · `Python worker`

The **Fan-out workers** are the async half of the design. They turn one post event into ~200 timeline writes, or ~1M+ writes/second in total. They work outside the user's request, against a freshness target (~5 seconds) instead of a deadline.

**Responsibilities**

- Consume post events from the **fan-out queue**, at least once each.
- Look up the author's followers in the **follow graph store**.
- Insert the post ID into each follower's timeline in the **timeline cache**, idempotently.
- **Skip celebrity authors** entirely. The feed API merges their posts at read time, because no sane write path handles a 100M-follower fan-out (~20M writes/second to hit the target).

Two classes carry the pipeline:

```mermaid
classDiagram
    class FanoutConsumer {
        +run()
        +handle(event)
    }
    class TimelineFanout {
        +fan_out(post)
        +is_celebrity(author) bool
    }
    FanoutConsumer --> TimelineFanout : fan_out(post)
```

`FanoutConsumer` handles the queue: consume, hand off, acknowledge. `TimelineFanout` decides who gets the post and who is skipped, and does the idempotent insert. Together, they behave like exactly-once: events are redelivered after a crash, and duplicates collapse into one entry. Each class matches a file in the runnable demo, under `_proof-of-concepts/07-case-studies/03-news-feed/domain/`.

**Where it breaks.** The work per message varies enormously: one event means 200 writes, and another means a million. A single huge job overloads one worker and starves everything behind it while queue depth looks fine. Split large jobs, and watch the age of the oldest undelivered post, not the depth.

### 🧩 FanoutConsumer
`Code` · `Python`

**FanoutConsumer** is the loop that turns *"there's an event on the stream"* into *"TimelineFanout has fully handled it,"* without ever losing a post.

**Responsibilities**

- `run()`: consume `{postId, authorId}` events from the **fan-out queue** (a Redis Stream consumer group) in a long-lived loop.
- `handle(event)`: pass each event to **TimelineFanout**, and acknowledge it only *after* the fan-out completes.
- On a crash or timeout, let the queue deliver the event again to another consumer.

Acknowledging *after* the work is the entire point of this class.

- **Acknowledge first,** and a crash mid-fan-out silently loses deliveries. Nothing ever repairs a timeline, so some followers *permanently* never see that post.
- **Acknowledge after,** and a crash means the event is processed again. You get duplicates instead of holes.

The design chooses duplicates on purpose. The insert downstream is idempotent, so a repeated delivery ends in the same timeline.

**The invariant it protects:** no post event is ever dropped. Every event is either fully fanned out or delivered again. Duplicates are allowed; holes are not.

**Where it breaks.** A poison event that fails every time blocks its consumer forever, unless you have a dead-letter queue. And a slow, celebrity-sized job can hold its event unacknowledged for so long that the worker looks dead. See `_proof-of-concepts/07-case-studies/03-news-feed/domain/fanout_consumer.py`.

### 🧩 TimelineFanout
`Code` · `Python`

**TimelineFanout** does the multiplication: one post event in, ~200 timeline writes out. It's the mail delivery that makes every follower's feed a single lookup.

**Responsibilities**

- `is_celebrity(author)`: the hybrid's dial. It **skips** authors with huge followings, because `CelebrityMerger` merges their posts at read time.
- `fan_out(post)`: read the author's followers from the **follow graph store**, then insert the post ID into each one's capped timeline in the **timeline cache**.
- Make every insert **idempotent**. Inserting the same post ID twice leaves one entry.

Idempotency isn't an optimization here. It's what makes the delivery promise honest. The queue delivers again after a crash, so every insert must tolerate being replayed: same post, same follower, same final timeline. That's how the pipeline handles a worker that dies 60,000 followers into a 100,000-follower job.

**The invariant it protects:** redelivery is safe. A replayed event can never duplicate a post in anyone's feed, so retrying is always the right call.

**Where it breaks.** The follower list is a snapshot of one moment. If someone follows or unfollows mid-fan-out, they may or may not get the post. That's acceptable, because the feed is best-effort derived data. See `_proof-of-concepts/07-case-studies/03-news-feed/domain/timeline_fanout.py`.

### ⚡ Timeline cache
`Cache` · `Redis`

The **Timeline cache** is what a *"precomputed feed"* physically is: a capped list of **post IDs** per user, in time order. It's a materialized view of the join between posts and follows, and the fan-out pipeline keeps it current. Thanks to it, a feed read is one key lookup instead of a query across 200 accounts.

**Responsibilities**

- Absorb ~1.16M small inserts/second from the **fan-out workers**.
- Serve `userId → id list` to the **feed API** for every `GET /feed`. The API turns IDs into content separately.
- Cap each timeline at ~200 entries. At ~10 bytes per ID, that's ~2 KB per user and ~4 TB across 2B users, which is easily affordable. Storing content instead would take far more space and go out of date instantly.

The cap has an honest consequence. Page back far enough, and the materialized feed simply *ends*. The fallback is the pull path, querying follows and posts directly. It can be slow, because almost nobody pages that deep.

**Where it breaks.** This store is **not a ledger**. It's best-effort derived data that promises freshness, not completeness. A delivery that's missed and never repeated is permanently invisible. For users who follow a huge number of accounts, the design deliberately drops writes and shows a sample. So correctness lives in the pipeline that feeds this store, not in the store itself. If you lose a node, you rebuild its timelines from the pull path; you don't restore a backup.

</details>

## ⚖️ Trade-offs

This decision defines the design. Here are both extremes and the production answer:

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Pull** — fan-out on read | Cheap writes; always-fresh reads; no derived state to maintain or repair | The join on every read: 400M lookups/sec at case-study scale <abbr title="[ch. 2 p. 35]">[i]</abbr>; latency paid while the user waits; work repeated even when nothing changed | Celebrity accounts (via the merge); rarely-read feeds; paging past the materialized cap |
| **Push** — fan-out on write | Feed read = one key lookup + hydration; freshness work moved off the request path and queueable through spikes <abbr title="[ch. 2 p. 36]">[i]</abbr> | ~1M timeline writes/sec <abbr title="[ch. 2 p. 36]">[i]</abbr>; a celebrity post = 100M+ writes; derived state that a crashed worker can silently corrupt | The default for ordinary accounts (~200 followers) |
| **Hybrid** — push for most, pull for flagged accounts | Push economics where fan-out is small, pull correctness where it's huge; a tunable threshold between them | A merge (two time-sorted streams) on every read; two delivery paths to operate and monitor | The production answer, matching DDIA's own conclusion independently <abbr title="[ch. 2 p. 36]">[i]</abbr> |

Carry one sentence about [push vs pull](/synapse/system-design-from-first-principles/patterns/fan-out-push-vs-pull) to other systems: **push moves work from the frequent operation to the rare one.** Here, reads are constant and posts are rare, so push wins by roughly 350×. Then one post reaches 100M followers, push explodes, and you bring back pull for just those accounts.

One caution comes with push. DDIA describes delivering to the timelines of followers who are *online* <abbr title="[ch. 2 p. 35]">[i]</abbr>.

Fanning out to accounts that haven't logged in for a year is pure waste. You can skip dormant users and rebuild their feed when they return (rule of thumb, not from source).

---

## 🔢 Numbers that matter

For once, you can cite the numbers instead of inventing them. They come from DDIA's home-timeline workload <abbr title="[ch. 2 pp. 34–36]">[i]</abbr>. By the [estimation lesson's](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) test, each number ends in a decision.

| Quantity | Value | What it decides | Source |
| --- | --- | --- | --- |
| Posts per day | 500M (5,800/sec avg) | Write volume is modest — the *posts* store is easy | DDIA2 [p. 34] |
| Posting peak | 150,000/sec | Fan-out must queue, not block <abbr title="[p. 36]">[i]</abbr> | DDIA2 [p. 34] |
| Avg follows / followers | 200 / 200 | The fan-out multiplier for both arithmetic runs | DDIA2 [p. 34] |
| Celebrity followers | >100M | Uniform push is impossible → hybrid | DDIA2 [p. 34] |
| Freshness target | ~5 seconds | The async pipeline's SLO | DDIA2 [p. 35] |
| Concurrent users | 10M, polling per 5 s | 2M feed queries/sec | DDIA2 [p. 35] |
| Pull cost | **400M lookups/sec** | Kills fan-out on read as the default | DDIA2 [p. 35] |
| Push cost | **just over 1M timeline writes/sec** | The ~350× saving that justifies materialization | DDIA2 [p. 36] |
| Feed entry | ~200 post IDs ≈ 2 KB/user | Timelines are cheap enough to keep for everyone | Rule of thumb, not from source |
| Total timeline storage | ~4 TB for 2B users | Small enough to keep a timeline for everyone | Derived here (2 KB × 2B) |
| Celebrity burst | 100M writes in 5 s ≈ 20M writes/sec | Even async push can't honor freshness for whales | Derived here from DDIA2's figures |

Memorize one comparison, because it *is* the design: **400 million read lookups/sec vs ~1.16 million timeline writes/sec** <abbr title="[ch. 2 pp. 35–36]">[i]</abbr>.

---

## 🏭 In production

**Fan-out lag is what you page someone for.** The queue is the design's shock absorber. In a spike, you enqueue deliveries and accept that they take longer <abbr title="[ch. 2 p. 36]">[i]</abbr>. So the state of the queue *is* your staleness. Measure the lag from post created to timeline delivered at p99, against the five-second target and the one-minute limit. Alert on the *age of the oldest undelivered post*, not just queue depth. Depth can look fine while one massive job starves everything behind it. (The targets are sourced; the choice of metrics is a rule of thumb.)

**New follows need a backfill.** Fan-out only writes *forward*. Follow someone today, and your feed contains none of their existing posts until they post again. You have two options:

- Patch at read time, by merging a live query for recent follows. The hybrid machinery already does this.
- Run a small backfill job that inserts their recent post IDs into your timeline.

Unfollowing is the mirror image. Their IDs stay in your list until they age out, so filter them at read time or purge them on unfollow. (This follows from the timeline being a materialized view whose query just changed. The mechanisms are our engineering, not DDIA's.)

**Ranking is a separate concern.** This design keeps the feed chronological. Feeds at this scale are often *ranked* by relevance models instead. That changes the read side, which must score and reorder posts before showing them. It leaves the delivery machinery alone: fan-out, stored lists of candidates, and hydration all survive underneath a ranker. DDIA doesn't cover ranking, so treat this as orientation, and don't present claims about how any company ranks as fact.

**Timelines can be rebuilt, so use that.** Losing a timeline-store node makes things worse for a while, but it isn't data loss. You can always recompute the view from posts and follows. The catch is *how*. Rebuild millions of feeds at once, and you stampede the posts store. Rebuild each user's feed on their first read instead, or slow the bulk job down. (Rule of thumb, not from source.)

**Make deliberate drops look different from failures.** Sampling timeline writes for users who follow a huge number of accounts is policy <abbr title="[ch. 2 p. 36]">[i]</abbr>. A worker that silently loses deliveries is an incident. If both look the same in your metrics, you can't detect the second. Label deliberate drops explicitly. (Rule of thumb, not from source.)

This section describes how to operate *this* design. It's not a description of how Meta runs News Feed.

---

## 🪤 Pitfalls & interview traps

**Designing for the average.** The average fan-out is 200, and the account that breaks your design has 100 million followers <abbr title="[ch. 2 p. 34]">[i]</abbr>. Size the pipeline for the average, and the interviewer's first follow-up will sink it. The distribution, and especially its extreme, is the real input to the design. The *"unlimited followers"* requirement told you so in advance.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **"What happens when Justin Bieber posts?" is not an edge case. The interview was built around it.** Have these steps ready:

1. Writing to everyone directly from the post service dies on connection limits and wildly uneven load.
2. Async workers help, but one queue message now means 100M writes, so you must split jobs.
3. The best answer stops fanning out for such accounts entirely. Store their posts separately, and merge at read time <abbr title="[ch. 2 p. 36]">[i]</abbr>.

If your whiteboard shows a single delivery path for all accounts, expect this follow-up. Answer with the threshold, not a patch.

</div>

**Push or pull as religion.** Commit completely to either, and you lose. Pure pull brings back the 400M lookups. Pure push melts on celebrities. The senior move is to choose per account: precompute for the many, merge at read time for the few. It's a useful principle in general, because different classes of a problem can deserve different solutions, combined.

**Forgetting the feed is derived data.** Without a recovery story, a worker that crashes mid-fan-out leaves 40,000 followers permanently missing a post. Nothing repairs a materialized timeline afterward. The requirement has a name, exactly-once effect on delivery <abbr title="[ch. 2 pp. 43–44]">[i]</abbr>. When the interviewer asks *"what if a fan-out worker dies?"*, they're checking whether you know your precomputed state doesn't heal itself.

**Waving your hands with "it's eventually consistent."** Accepting eventual consistency is fine, and the requirements literally do. But the phrase isn't a design. The senior version names the two problems users can see, and the guarantee that fixes each:

- Your own post is missing → read-your-writes <abbr title="[ch. 6 p. 210]">[i]</abbr>.
- Posts vanish between refreshes → monotonic reads <abbr title="[ch. 6 p. 212]">[i]</abbr>.

Get a bonus point for knowing that both guarantees apply *per user*, which is why they're affordable.

**The leveling bar:**

- **Mid-level:** a clean API and data model, a working high-level design, and some scaling solutions with prompting. Nobody expects you to cover every edge.
- **Senior:** move quickly through the basics, and spend the time on at least two deep dives. Raise the fan-out problems before you're asked.
- **Staff+:** all the deep dives, including ones the prompt didn't mention, plus an instinct for performance tuning.

At any level, you must be able to do the fan-out arithmetic. It's the reason this question gets asked.

---

## ✅ Check yourself

```quiz
{"prompt": "The workload runs 5,800 posts/second on average, and the average poster has 200 followers. Under full fan-out-on-write, roughly how many timeline writes per second does the pipeline perform?", "options": ["About 5,800 — one write per post", "About 29,000 — one write per post per online device", "About 1.2 million — 5,800 posts × 200 followers", "About 400 million — 2 million reads × 200 follows"], "answer": "About 1.2 million — 5,800 posts × 200 followers"}
```

```quiz
{"prompt": "An account with 100 million followers publishes a post. What does this lesson's design do with it?", "options": ["Fan out as usual — the async queue will absorb the burst eventually", "Skip fan-out for this account: store its posts normally and merge them into followers' feeds at read time", "Drop the deliveries for most followers and show the post to a random sample", "Write all 100M timeline entries synchronously before returning 201 to the author"], "answer": "Skip fan-out for this account: store its posts normally and merge them into followers' feeds at read time"}
```

```quiz
{"prompt": "A user posts, immediately refreshes their feed, sees no post, and posts a duplicate. Which consistency guarantee was missing?", "options": ["Linearizability across the entire feed", "Read-your-writes — a user must always see their own submitted updates", "Monotonic reads — a user's reads must never move backward in time", "Consistent prefix reads — writes must be observed in causal order"], "answer": "Read-your-writes — a user must always see their own submitted updates"}
```

```quiz
{"prompt": "A user follows 20,000 high-volume accounts, producing an enormous write rate into their one timeline. Per the DDIA case study, what is the accepted engineering response?", "options": ["Drop some of their timeline writes and show a sample — they cannot read it all anyway", "Move their timeline to a dedicated high-throughput node", "Switch the entire system to fan-out-on-read", "Pause their feed updates until the backlog drains"], "answer": "Drop some of their timeline writes and show a sample — they cannot read it all anyway"}
```

<details>
<summary><strong>Q:</strong> The materialized timeline stores only post IDs — forcing a read-time join to fetch content. Isn't the whole point of materialization to avoid read-time joins?</summary>

**A:** You materialize to avoid the *expensive* join, the one across all followed accounts. Hydration is a different, cheap join. Given a page of IDs, you fetch that many records in parallel, and the cost doesn't depend on anyone's follower count <abbr title="[ch. 3 p. 75]">[i]</abbr>.

Storing content inline would fail twice <abbr title="[ch. 3 pp. 74–75]">[i]</abbr>:

- Like counts and profile photos change fast, so the copies would always be out of date.
- Duplicating text into every follower's timeline would multiply storage enormously.

DDIA's conclusion is worth repeating in an interview: joins at read time aren't inherently a barrier to scale <abbr title="[ch. 3 p. 75]">[i]</abbr>. The problem is joins with no upper limit. Materialize the join whose fan-out has no limit. Leave the limited one at read time, where caching absorbs it.

</details>

<details>
<summary><strong>Q:</strong> A fan-out worker crashes after delivering a post to 60,000 of 100,000 followers. What must the system guarantee, and how would you achieve it?</summary>

**A:** It must guarantee an exactly-once *effect*. Another worker takes over without missing any of the remaining 40,000 followers and without posting twice to the first 60,000. DDIA says this exact scenario requires exactly-once semantics <abbr title="[ch. 2 pp. 43–44]">[i]</abbr>. It matters because nothing checks the timeline later. A missed entry isn't fixed "eventually"; it's invisible forever.

To build it in practice (rule of thumb, not from source), use two parts:

- The queue delivers the job again (at-least-once).
- The timeline insert is idempotent, so adding a post ID that's already there changes nothing.

The trap inside the question is answering "the queue guarantees exactly-once." Off-the-shelf queues generally guarantee at-least-once, and idempotence is yours to build.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [News feed — hybrid fan-out](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/07-case-studies/03-news-feed)
pushes for ordinary users, pulls for celebrities, and merges at read time. Watch where the system chooses each
path, and why the hybrid exists. From `_proof-of-concepts/07-case-studies/03-news-feed/`, run
`./run`.

**Study real implementations.**

- [Redis](https://github.com/redis/redis) — sorted sets (`ZADD`/`ZREVRANGE`) are a common way to store and page a materialized
  per-user timeline; the push-model data structure.
- [System Design Primer — designing a news feed](https://github.com/donnemartin/system-design-primer)
  — the fan-out-on-write vs on-read trade-off and the celebrity problem that forces the hybrid.

---

## 📚 Sources

- `DDIA2 ch. 2 pp. 33–36 (home-timeline case study)` — the workload numbers (500M posts/day, 5,800/sec avg, 150k/sec peak, 200 avg fan-out, >100M celebrity followers, 5 s target); the polling-vs-materialized comparison (2M queries/sec, 400M lookups/sec vs just over 1M timeline writes/sec); materialized views and derived data; queueing deliveries through spikes; dropping timeline writes for hyper-followers; celebrities stored separately and merged at read. Plus pp. 43–44 — the crash-mid-fan-out example and its exactly-once requirement.
- `DDIA2 ch. 6 pp. 209–214 (replication lag)` — eventual consistency and the vagueness of *"eventually"*; read-your-writes and its three implementation techniques; the cross-device and cross-region wrinkles; monotonic reads and replica-pinning; the design-for-lag principle.
- `DDIA2 ch. 3 pp. 74–75 (timeline denormalization)` — the materialized timeline as a cache of the posts⋈follows join maintained by fan-out; IDs-only storage and read-time hydration; why fast-changing referenced data shouldn't be denormalized.
- Derived or flagged inline: the 20M writes/sec celebrity-burst arithmetic; the idempotent-insert exactly-once construction; the synchronous self-insert + optimistic echo composition; dormant-user delivery skipping; backfill-on-follow, rebuild, and monitoring mechanics — all marked as rules of thumb or derived where they appear.
