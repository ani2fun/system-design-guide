---
title: "Design an Ad-Click Aggregator"
summary: "The streaming-analytics canonical: count ten thousand clicks a second correctly enough to bill against — a partitioned log, event-time windows with watermarks, and an honest account of what exactly-once actually promises."
essential: true
---

# 📊 Design an Ad-Click Aggregator

> **Prerequisites:** [Design a News Feed](/synapse/system-design-from-first-principles/case-studies/news-feed), [Analytics & Column Stores](/synapse/system-design-from-first-principles/data-foundations/analytics-and-column-stores) | **You'll be able to:** design a click pipeline that survives a viral ad without melting one shard; place a late-arriving click in the right window using event time and watermarks, and say what happens to the ones that arrive too late; explain — precisely — what *"exactly-once"* does and does not promise, and back a billing-grade count with a reconciliation path.

---

## 🤷 Why Bother?

Every case study so far served a *user*. This one serves a *number*, and the number is money.

An ad-click aggregator sits between two groups: users who click ads on a platform, and advertisers who pay per click. Its whole job is to count. But try to *"count things"* at 10,000 events per second, across machines that crash, retry, and redeliver, while an advertiser refreshes a dashboard and expects answers about the last minute in under a second. That's the classic streaming-analytics interview.

It's a data-processing question, not a product question. So the weight shifts from entities that users see to the **system interface** (what goes in, what comes out) and the **data flow** between them.

What makes it more than analytics is that **clicks are billed**. Count one too many, and you overcharge an advertiser. Count one too few, and you silently lose revenue. DDIA has a name for this. It's an **integrity** requirement, not a timeliness one.

A dashboard that lags a few seconds is annoying and fixes itself. A count that's *wrong* stays wrong forever, unless something detects and repairs it <abbr title="[DDIA2 pp. 571–572]">[i]</abbr>. That distinction is the spine of this whole design.

**The brief**: ads appear on a website or app at Facebook-like scale. Choosing and serving ads, detecting fraud, and tracking people across devices or tracking purchases are all out of scope.

**Functional requirements**:

1. Users click an ad and are redirected to the advertiser's site.
2. Advertisers query click counts over time, down to **1 minute** of detail.

**Non-functional requirements, with numbers**:

1. **Scale**: 10M active ads, a peak of **10k clicks/second**, and ~**100M clicks/day**.
2. **Query latency**: advertisers get answers in under a second.
3. **Fault-tolerant and accurate**: no lost clicks, because the counts feed billing.
4. **As real-time as possible**: you can query a click soon after it happens.
5. **Idempotent tracking**: the same click is never counted twice.

Read those together ([non-functional requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements)). Requirements 3 and 5 say *"never lose, never double-count,"* which wants careful bookkeeping. Requirement 4 says *"as real-time as possible,"* which wants to fling events through the pipe.

Most of this design is about refusing to choose. You build a fast path that's *almost* always right, plus a slow path that makes it *provably* right. A shop does the same. The register shows a running total all day, and someone counts the drawer at closing.

---

## 💡 Intuition first

The naive design is one table and two queries. Every click is an INSERT:

```sql
INSERT INTO clicks (event_id, ad_id, user_id, ts) VALUES (...);
```

And every dashboard load is a GROUP BY:

```sql
SELECT date_trunc('minute', ts) AS minute, COUNT(*)
FROM clicks
WHERE ad_id = 913 AND ts BETWEEN :from AND :to
GROUP BY minute;
```

This is genuinely correct. Every click is stored durably, and every query computes from the raw truth. Arithmetic kills it, twice.

**The write side.** At peak, you need 10k inserts/second into one transactional table. A single Postgres that sustains that while maintaining indexes is already at the edge of what's reasonable. Add read traffic, and it tips over. You can buy time with a store built for writes, such as Cassandra, whose LSM-tree engine ([storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines)) absorbs floods of them. But that makes the *read* side worse, because such stores are built to look up keys, not to add up ranges.

**The read side is what really kills it.** Take one popular ad with 50M clicks in a week. *"Show me clicks per minute for the last 7 days"* must touch all 50M rows to produce 10,080 numbers. It happens on every refresh, for every advertiser, at the same time. The database computes the same answer from scratch each time, while someone waits. You won't get that under a second. Even a [column store](/synapse/system-design-from-first-principles/data-foundations/analytics-and-column-stores) makes the scan cheaper without removing it.

**So do the counting once, ahead of the query. Move the work from reads to writes.** Store raw clicks somewhere cheap where you only append. Keep a separate table of ready-made counts, keyed by `(ad_id, minute)`, that queries read directly.

The first version of this runs in batches. Every few minutes, a Spark job reads new clicks, counts them, and writes the results to an OLAP store (a database built for analytics). It works, and its two flaws shape the rest of the design:

- **Latency.** Advertisers always see data that's minutes old, and you can't realistically start a Spark job every few seconds.
- **Spikes.** Nothing between the click endpoint and the database absorbs a surge.

One component fixes both: a durable, partitioned **log**, with a **stream processor** (such as Flink) reading from it. That's the design.

---

## ⚙️ How it works

### 🧱 Core entities

Three pieces of state anchor everything:

- **Click event** — small, complete in itself, immutable, and timestamped: `{impression_id, ad_id, ts, ...}`. An event records that something *happened*, so you never update it; you only append. That isn't a matter of style. It's exactly what lets you replay and audit the raw log later <abbr title="[DDIA2 p. 488, pp. 509–510]">[i]</abbr>.
- **Impression ID** — a unique ID for each *time* an ad is shown to a user. The Ad Placement Service creates it and **signs it with a secret key** before sending it to the browser. It travels with the click and serves as the idempotency key. Notice what it identifies: not the user, and not the ad, but the *showing*. If the same user sees the same ad twice and clicks both times, that's legitimately two clicks.
- **Aggregate window** — the row that advertisers actually query: `(ad_id, minute_bucket) → click_count`. Everything else exists to compute these rows correctly and quickly.

### 🔌 The API

There are two endpoints, one for each side:

```
POST /click  {impression_id, ad_id, ...}   → 302 Location: <advertiser URL>
GET  /ads/{adId}/metrics?granularity=minute&from=...&to=...   → [{minute, clicks}, ...]
```

The `/click` endpoint does two jobs: record the click, then redirect. You could redirect in the browser instead. It would go straight to the advertiser and send us the click in parallel. That's simple, but a clever user or a browser extension can skip the tracking entirely.

With a **server-side 302 redirect**, users reach the advertiser *only through us*. We track every click, at the cost of one extra hop. The same status code that powered the [URL shortener](/synapse/system-design-from-first-principles/case-studies/url-shortener) is a data-integrity decision here.

Notice what the metrics endpoint *doesn't* offer ([API design](/synapse/system-design-from-first-principles/foundations/api-design)): arbitrary queries. It reads ready-made rows, and that's precisely why it can promise answers in under a second.

### 🗺️ High-level architecture

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
browser: "Browser\nclick with signed\nimpression ID" {class: client}
cp: "Click Processor fleet\nverify signature · dedup · 302" {class: svc}
dedup: "Redis Cluster\nimpression-ID cache" {class: data}
log: "Kafka / Kinesis\nclick log, sharded by AdId\n(retention ~7 days)" {class: async}
flink: "Flink job\ntumbling 1-min event-time\nwindows per AdId" {class: svc}
olap: "OLAP store\n(ad_id, minute) → count" {class: data}
lake: "S3 data lake\nraw click events" {class: data}
spark: "Spark reconciliation\nhourly / daily re-aggregation" {class: svc}
adv: "Advertiser\ndashboard" {class: client}
browser -> cp: "POST /click"
cp -> dedup: "seen this\nimpression ID?"
cp -> browser: "302 redirect" {style.stroke-dash: 3}
cp -> log: "append event"
log -> flink: "consume"
flink -> olap: "flush window counts"
flink -> lake: "dump raw events" {style.stroke-dash: 3}
spark -> lake: "read raw"
spark -> olap: "correct discrepancies" {style.stroke-dash: 3}
adv -> olap: "GET metrics\n(sub-second)"
```

Walk one click through it:

1. The browser POSTs the click with its signed impression ID.
2. The Click Processor checks the signature and rejects made-up IDs. It looks up the impression ID in a Redis cache, and a duplicate turns around right here.
3. It appends the event to the log and redirects the user onward with a 302.
4. A Flink job reads each ad's events, keeps running counts in one-minute windows, and writes each finished window to the OLAP store.
5. The advertiser's dashboard reads those ready-made rows.
6. Quietly, in the background, raw events also land in S3. A periodic Spark job recomputes the same counts from scratch. That's the safety net, and the third deep dive explains why it exists.

**The log in the middle does more than buffer.** It's an **append-only, sharded sequence of records** ([queues and brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers)), and each shard keeps its messages in strict order <abbr title="[DDIA2 pp. 496–497]">[i]</abbr>. That gives you three things:

- *It separates speeds.* If Flink hiccups, clicks aren't dropped. They wait, durably.
- *It keeps events after you read them,* so you can **read them again**. A classic message queue deletes them <abbr title="[p. 495]">[i]</abbr>.
- *It's the recent system of record,* if you keep, say, 7 days.

This is DDIA's idea of derived data in miniature. You write raw events once, to a log. Everything downstream (Flink's counts, the OLAP rows, the S3 archive) is a **derived view** that you can compute again <abbr title="[DDIA2 pp. 541, 544]">[i]</abbr>.

---

## 🤿 Deep dives

### 🔥 1. The write path at scale — sharding by AdId and the viral-ad problem

10k clicks/second is more than one log shard will take. Kinesis, for instance, caps a shard at 1 MB/s or 1,000 records/s. So you must split the log, and [the shard key is a real decision](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing).

**Shard by AdId.** All events for an ad land in one shard. Each Flink task then handles its own set of ads and keeps their running counts in local memory, with no coordination between shards. Within a shard, events also arrive in strict order <abbr title="[DDIA2 pp. 496–498]">[i]</abbr>. That's exactly what DDIA says a partition key is for: sending everything that must be processed together to the same place <abbr title="[p. 498]">[i]</abbr>.

**But spreading keys evenly isn't spreading load evenly.** Hashing divides the 10M ad IDs evenly across shards. The *traffic* isn't attached evenly to those IDs <abbr title="[DDIA2 p. 263]">[i]</abbr>. Suppose Nike launches an ad with LeBron James, and it goes viral. Every click on it goes to the *same* shard. That's a **hot shard** <abbr title="[DDIA2 pp. 255–256]">[i]</abbr>, a cousin of the celebrity problem in the [news feed](/synapse/system-design-from-first-principles/case-studies/news-feed). That shard's limit becomes the ad's ceiling. Latency climbs, and in the worst case events get dropped. You lose data precisely on the ad that earns the most.

**The fix is key salting.** For hot ads only, add a random suffix to the partition key, `AdId:0` through `AdId:N`. One hot key becomes several keys on several shards <abbr title="[DDIA2 p. 264]">[i]</abbr>. DDIA attaches a warning. Salting splits the *writes* and taxes the reads. Anything that wants the total must now **read and combine all the sub-keys**, and someone must track which keys are salted <abbr title="[p. 264]">[i]</abbr>. That's why you salt a few hot keys, not everything.

Here, the *"reads"* are the counting stage. Several Flink tasks each hold a partial count for the ad, so you must merge the per-minute totals later, in a second counting stage or when someone queries the OLAP store.

How do you know which ads to salt? Choose by ad spend or by the clicks you observe. Detecting heat and changing the salting live is genuinely hard, so many teams salt in advance anything *capable* of going viral. (Rule of thumb, not from source.)

**Before the log, scaling is simpler.** The Click Processors are stateless. Checking a signature needs only the secret key, and the duplicate check lives in Redis. So you add more behind a load balancer. The cache is small too: 100M clicks/day × 16 bytes per impression ID ≈ **1.6 GB** of IDs. Run it as a replicated Redis Cluster with persistence anyway, because if you lose the set, you can count clicks twice.

### 🪟 2. Windowed streaming aggregation — event time, watermarks, and the tumbling window

The Flink job sounds trivial: keep a counter per `(ad_id, minute)`, and write it out when the minute ends. Then you ask a question that DDIA calls *"surprisingly tricky"* <abbr title="[p. 518]">[i]</abbr>: *which* minute? A click has two timestamps:

- **Event time** is when the click happened.
- **Processing time** is when Flink gets around to it.

They drift apart whenever anything queues, retries, falls behind, or restarts <abbr title="[DDIA2 pp. 518–519]">[i]</abbr>. It's like mail: the postmark says when someone sent a letter, and the day you open it says something about you.

In this design, the Click Processor sets the event time when the click arrives. That's a server clock, so we avoid the problem of device clocks you can't trust.

(If a mobile app stores clicks while offline, you'd need DDIA's fix, which logs three timestamps to estimate how wrong the device's clock is <abbr title="[p. 521]">[i]</abbr>. Name it as out of scope.) The gap between that stamp and Flink's processing is still real. A Flink restart means working through minutes of backlog in a rush.

**Window by processing time, and that rush *looks like traffic*.** DDIA illustrates this in Figure 12-8 <abbr title="[p. 519]">[i]</abbr>. Restart a consumer that has fallen behind, and its backlog shows up as a fake spike of clicks in the current window, while the minutes of the outage look eerily quiet. On a dashboard, that's misleading. In *billing*, it charges Nike for a pattern of clicks that never happened.

**So always window by event time.** A click counts toward the minute when it occurred, no matter when you process it. This has a second advantage. When you *reprocess* old events, the processing time is *"now,"* but the event times are still true <abbr title="[DDIA2 p. 546]">[i]</abbr>. Deep dive 3 depends on that.

**We use a tumbling window**: a fixed length of one minute, with every event in exactly one window. You find the window by rounding the timestamp down <abbr title="[DDIA2 pp. 521–522]">[i]</abbr>. It matches the 1-minute detail we promised, and each click adds to exactly one counter. Hours and days add up from minutes in the OLAP store. The state stays small: a counter per ad per open window, not a pile of events <abbr title="[p. 522]">[i]</abbr>.

Flink can also write *provisional* counts every few seconds while a window is still open. So the current minute appears on dashboards incomplete but live. That's streaming's real advantage over batch. You can't run a Spark job every few seconds, but how often Flink writes is just a setting.

**Event time forces one honest complication.** Clicks can arrive **out of order**. One stamped 12:00:59 can show up after one stamped 12:01:02. So you can never be *certain* that the window `[12:00, 12:01)` has seen everything <abbr title="[DDIA2 p. 520]">[i]</abbr>. When do you close it?

The mechanism is a **watermark**: a signal in the stream that says "no more events earlier than *t* are coming." DDIA describes exactly this kind of message, along with its catch. With several producers, each has its own idea of *t*, so the consumer must use the smallest <abbr title="[p. 520]">[i]</abbr>.

(Watermark is Flink's word for it. It trails the event times seen so far by an amount you configure. `[web: Apache Flink docs, "Timely Stream Processing"]`) When the watermark passes 12:01, the window closes, and Flink writes out its count.

**Some clicks still arrive after that.** They're called **stragglers**, and you have exactly two options <abbr title="[DDIA2 p. 520]">[i]</abbr>. Naming both is the senior move:

- **Ignore them**, and count how many you dropped, so you know how much money you're quietly not counting.
- **Send a correction**, an updated count for the window you already wrote. The OLAP store must then *replace* the row rather than add a new one.

For billing, corrections beat silent drops. They come with a requirement, though. The store must tolerate the same row being written twice. That's idempotence, and it's the subject of deep dive 3.

Watch one click travel the pipeline:

```d2
direction: right
classes: {
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
step: "STEP 1 — 12:00:58 · a click lands in the log and the open window" {shape: text}
shard: "Kafka shard for AdId 913\n… | 41868 | 41869 | 41870 ← click(ad 913, et 12:00:58)" {class: async}
flink: "Flink · open window [12:00, 12:01)\ncount(ad 913): 4,181 → 4,182\nwatermark: 12:00:55" {class: svc}
olap: "OLAP row (ad 913, 12:00)\nprovisional flush: 4,182 (incomplete)" {
  class: data
  style.stroke-dash: 3
}
shard -> flink: "consume, offset 41870"
flink -> olap: "early flush every few seconds" {style.stroke-dash: 3}
```

```d2
direction: right
classes: {
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
step: "STEP 2 — watermark passes 12:01 · the window closes and flushes" {shape: text}
shard: "Kafka shard for AdId 913\n… | 41902 | 41903 ← watermark advances past 12:01" {class: async}
flink: "Flink · window [12:00, 12:01) CLOSED\nfinal count(ad 913): 4,205\nnew open window [12:01, 12:02)" {class: svc}
olap: "OLAP row (ad 913, 12:00)\nfinal: 4,205" {class: data}
shard -> flink: "consume"
flink -> olap: "flush final count"
```

```d2
direction: right
classes: {
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
step: "STEP 3 — 12:01:07 · a straggler stamped 12:00:59 arrives after the close" {shape: text}
late: "Late click\nevent time 12:00:59\nprocessing time 12:01:07" {class: async}
flink: "Flink · window [12:00, 12:01) already closed\ntwo options, pick one deliberately" {class: svc}
dropped: "Option A — ignore\nincrement dropped-late-events metric\n(count stays 4,205)" {
  class: data
  style.stroke-dash: 3
}
corrected: "Option B — emit correction\nupsert OLAP row (ad 913, 12:00) → 4,206\n(sink must be idempotent)" {class: data}
late -> flink: "arrives after watermark"
flink -> dropped: "A" {style.stroke-dash: 3}
flink -> corrected: "B"
```

### 🎯 3. Exactly-once counting, honestly

Requirement 5 says a click is never counted twice ([idempotency and exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once) covers the general problem). Yet clicks *want* to be counted twice, because every reliability mechanism here works by **retrying**, and a retry is a duplicate in disguise:

- A browser retries a POST whose response got lost. We recorded the click, but the user's network dropped the 302.
- A consumer restarts from its last *recorded* offset and processes again whatever it had handled since. DDIA is explicit that this is how consumer offsets work <abbr title="[p. 498]">[i]</abbr>.

You either drop or retry. Dropping loses data, so you retry, and everything after that is about making the duplicates harmless <abbr title="[DDIA2 p. 562]">[i]</abbr>. The defenses come in layers.

**Layer 1: remove duplicates at the door, using the impression ID.** The key insight is *where* to do it: **before the stream**, not inside Flink. A windowed operator sees only its own window. If the same impression is clicked at 12:00:59 and again at 12:01:01, the two land in different windows, pass any check inside a window, and count twice. So the Click Processor checks the impression ID in Redis as each click arrives. If it has been seen, drop it. If it's new, record it and append the event.

The ID must also be **signed**. Otherwise a malicious script can invent fresh impression IDs that are all *"unique"* and all counted. Check the signature before you check the cache.

Step back, and this is DDIA's **end-to-end argument**. TCP removes duplicate packets. Kafka can remove a producer's duplicates. Flink can give you exactly-once *inside* the framework.

None of them can see that a *user's browser* retried, because that happened above all of them. Only an identifier created at the true source and carried the whole way can remove duplicates end to end <abbr title="[DDIA2 pp. 563–565]">[i]</abbr>.

**Mind the gap between the two writes.** Recording the ID and appending the event are separate steps, and a crash can fall between them. Record first, and the retry looks like a duplicate, so you lose a real click. Append first, and the retry gets appended again. Prefer the second. The raw log still holds both events with the same impression ID, so the batch job below can remove the extra. Nothing can recover a click that never reached the log. (This is our engineering, not from source.)

**Layer 2: checkpoints, to recover from a crash without recounting.** Every so often, Flink saves a snapshot to durable storage: every open window's counters, plus the input offsets they correspond to <abbr title="[DDIA2 p. 527]">[i]</abbr>. After a crash, it restores the last snapshot and goes back to those offsets. The counts and the position move *together*, so no click is skipped or added twice to the state.

Here's a contrarian point worth making, because it shows seniority. With one-minute windows, checkpointing is arguably *optional*. A crashed job has at most a minute of counts in progress, and the log keeps the events, so it can simply read that minute again. Checkpoints earn their keep when windows are long or state is large. Know the mechanism, and question whether you need it.

**Layer 3: the honest asterisk on *"exactly-once."*** DDIA explains that the *visible effect* is as if each record were processed once, and that *"effectively-once would be a more descriptive term"* <abbr title="[p. 527]">[i]</abbr>. It holds **inside the framework**. When output leaves, as a write to the OLAP store or a message to another system, a restarted task does it *again* <abbr title="[p. 527]">[i]</abbr>. Checkpoints restore Flink's counters perfectly. They can't un-write the rows that Flink wrote between the checkpoint and the crash. You have two ways out <abbr title="[DDIA2 pp. 527–528]">[i]</abbr>:

- **Atomic commit** inside the framework. Kafka's transactions commit the output and the consumer's offsets together, all or nothing.
- **Idempotent writes**, which suit this design. We write each row by key, `(ad_id, minute_bucket) → count`, replacing whatever is there (an *upsert*). Write the same final count twice, and you still have one correct row.

(Idempotence has fine print. Replays must give the same results in the same order. And after a failover, you may need fencing, so a task that only seemed dead can't keep writing <abbr title="[p. 528]">[i]</abbr>.) The expert one-liner is: *exactly-once state inside, idempotent effects outside*. Be wary of anyone who claims unconditional exactly-once side effects from a distributed pipeline.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant CP as Click Processor
    participant R as Redis (impression IDs)
    participant K as Kafka shard
    participant F as Flink
    participant S3 as Checkpoint store
    participant O as OLAP (idempotent upserts)
    B->>CP: POST /click (signed impression i-77)
    CP->>CP: verify signature
    CP->>R: seen i-77?
    R-->>CP: no — recorded
    CP->>K: append click (offset 41870)
    CP-->>B: 302 redirect
    Note over B,CP: response lost — browser retries
    B->>CP: POST /click (i-77 again)
    CP->>R: seen i-77?
    R-->>CP: yes — duplicate
    CP-->>B: 302 redirect (no second append)
    K->>F: consume up to offset 41870
    F->>S3: checkpoint {window counts, offset 41870}
    K->>F: consume 41871…41905
    Note over F: crash before next checkpoint
    F->>S3: restore checkpoint (offset 41870)
    K->>F: re-consume 41871…41905 (reprocessed, state consistent)
    F->>O: upsert (ad 913, 12:00) = 4205
    F->>O: upsert (ad 913, 12:00) = 4205 (replayed flush — same row, same value)
```

**The safety net: checking everything again in batch.** After all that, we still add a second path, and it's principled rather than paranoid. All that machinery defends against *infrastructure* failures. *Software* errors slip through: a bug in the stream job, a bad deploy, an odd case with late events. So:

1. Copy raw click events from the stream into S3.
2. Every hour or every night, run a Spark job that recomputes the counts from the raw events, from scratch, removing any repeated impression IDs.
3. Compare them with what the stream wrote.
4. Investigate the differences and correct them.

This works because batch output is pure **derived data**. You create it from input that never changes, so a corrected job corrects the numbers.

DDIA calls the ability to recover from buggy code by running it again *"human fault tolerance"* <abbr title="[DDIA2 pp. 451–452]">[i]</abbr>. It also describes reprocessing the log as the way to rebuild derived views when logic changes <abbr title="[pp. 545–546]">[i]</abbr>.

A fast stream plus a correct batch over the same data is called the *lambda architecture*. A modern refinement, *kappa*, uses one engine for both, by replaying history through the same event-time logic <abbr title="[p. 546]">[i]</abbr>.

**The dashboards run on the stream, and the invoices trust the batch.** One quiet requirement sits underneath. The check is only as good as the raw log, so nothing is allowed to bypass that append-only record. Disputes about counts end at the log, or they don't end.

Here is the whole design as a **walkthrough**, in three boards rather than one picture: the system in
context, its containers, and the code level inside the stream aggregator. Click any box with a link badge to go
down a level. The ◀ ▶ ⌂ controls and the board menu take you back out.

```d2 boards name="c4-ad-click-aggregator" root="System Context"
direction: right

classes: {
  async:  { style: { fill: "#f3e8ff"; stroke: "#9333ea"; font-color: "#581c87" } }
  client: { style: { fill: "#f3f4f6"; stroke: "#6b7280"; font-color: "#111827" } }
  data:   { style: { fill: "#ffedd5"; stroke: "#ea580c"; font-color: "#7c2d12" } }
  svc:    { style: { fill: "#dcfce7"; stroke: "#16a34a"; font-color: "#14532d" } }
}

viewer: "Ad viewer\n[Person]" {
  class: client
  shape: person
}

advertiser: "Advertiser\n[Person]" {
  class: client
  shape: person
}

sys: "Ad-Click Aggregator\n[Software System]" {
  class: svc
  link: layers.container
}

viewer -> sys: "clicks"
advertiser -> sys: "metrics queries"

layers: {
  container: {
    direction: down

    viewer: "Ad viewer\n[Person]" {
      class: client
      shape: person
    }

    advertiser: "Advertiser\n[Person]" {
      class: client
      shape: person
    }

    ingest: "Click ingest\n[Python · FastAPI]" {
      class: svc
    }

    log: "Click log\n[Kafka]" {
      class: async
      shape: queue
    }

    stream: "Stream aggregator\n[Flink-style worker]" {
      class: svc
      link: _.layers.code
    }

    olap: "Aggregates store\n[OLAP store]" {
      class: data
      shape: cylinder
    }

    archive: "Raw archive\n[S3-style object store]" {
      class: data
      shape: cylinder
    }

    batch: "Reconciliation job\n[Batch (Spark-style)]" {
      class: svc
    }

    query: "Metrics API\n[Python · FastAPI]" {
      class: svc
    }

    ingest -> log: "append click event"
    log -> stream: "consume (offsets + checkpoints)"
    log -> archive: "archive raw events"
    batch -> archive: "read raw"
    batch -> olap: "corrections"
    query -> olap: "aggregate queries"
  }

  code: {
    direction: down

    stream: "Stream aggregator\n[Flink-style worker]" {
      class: svc

      impression_deduper: "ImpressionDeduper" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/10-ad-click-aggregator/domain/impression_deduper.py"
      }
      window_aggregator: "WindowAggregator" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/10-ad-click-aggregator/domain/window_aggregator.py"
      }
      idempotent_sink: "IdempotentSink" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/10-ad-click-aggregator/domain/idempotent_sink.py"
      }
    }

    log: "Click log\n[Kafka]" {
      class: async
      shape: queue
    }

    olap: "Aggregates store\n[OLAP store]" {
      class: data
      shape: cylinder
    }

    stream.impression_deduper -> stream.window_aggregator: "unique clicks"
    stream.window_aggregator -> stream.idempotent_sink: "closed windows"
    log -> stream: "consume (offsets + checkpoints)"
    stream.idempotent_sink -> olap: "UPSERT (ad, window)"
  }
}
```

### 🛠️ Hands-on: run this design

A **runnable implementation** of the stream aggregator lives at `_proof-of-concepts/07-case-studies/10-ad-click-aggregator/` in the book's repository. It has the three classes from the code board (`ImpressionDeduper`, `WindowAggregator`, `IdempotentSink`), over Postgres.

```bash
cd _proof-of-concepts/07-case-studies/10-ad-click-aggregator
./run            # build + start api (8410) + Postgres (8411)
./run test       # mypy --strict + smoke
./run stop
```

`./run test` feeds in clicks with explicit event times and shows how the stream behaves:

- Clicks go into **event-time windows**, which come out only once the **watermark** passes their end.
- A replayed impression ID is **removed as a duplicate**.
- A click for a window that's already out becomes a **correction**. The count is recomputed and replaced (2 → 3), never lost.

Writing by the key (ad, window) is what makes replays and late data safe to bill on.

---

## 🧱 Component reference

<details>
<summary>13 components — what each one owns, the invariant it protects, and where it breaks</summary>

### 👤 Ad viewer
`Actor` · `Browser · mobile app`

The **Ad viewer** is whoever clicks the ad. That includes someone who double-clicks, a flaky network that retries a lost request, and a malicious script that fakes clicks for profit. All of them produce a request that looks like a click, and only one is a billable event. So the viewer is also where the pipeline's hardest requirement begins. Idempotency must hold **end to end**, from the browser down, because a browser's retry happens *above* every guarantee that Kafka or Flink can make.

**Responsibilities**

- Send back the **signed impression ID** created when the ad was shown. That's the click's identity. We count by *impression*, not by user and ad, because the same user clicking the same ad on two showings is two billable clicks.
- Reach the advertiser only through our **302 redirect**, so no click escapes counting.
- Retry freely. We promise that a repeated POST counts once. We don't rely on the viewer behaving.

**Where it breaks.** With click fraud. If impression IDs were *unsigned*, a script could invent endless new ones, each unique and each counted. The signature check closes that hole. Wider fraud detection (bots, click farms) is deliberately out of scope.

### 👤 Advertiser
`Actor` · `Analytics dashboard`

The **Advertiser** is who the numbers are *for*, and who pays based on them. That turns analytics into a question of integrity. A dashboard that lags fixes itself. An invoice based on a wrong count stays wrong until something repairs it.

Advertisers make two demands that pull in opposite directions: answers about the last minute in under a second (speed), and counts they can trust on a bill (truth). The design refuses to pick one. The stream serves the dashboard, and the batch check backs the invoice.

**Responsibilities**

- Query click counts through the Metrics API, down to **1 minute** of detail, and expect answers in under a second. That works only because the rows are counted in advance.
- Accept that the current minute is **provisional**. Open windows appear early and incomplete, and late clicks can revise a number that was already published.
- Dispute invoices. *"The dashboard says so"* isn't an answer. The unchanging raw log turns a dispute into a procedure (replay and compare) instead of a negotiation.

**Where it grows.** Today, you get counts per ad. The pressure is toward more detail: region, device, campaign totals. Each one multiplies the number of rows you count in advance, and pushes the OLAP store toward a true real-time analytics engine.

### 🏢 Ad-Click Aggregator
`System` · `Log + stream + OLAP + batch reconciliation`

The **Ad-Click Aggregator** counts clicks, at 10k events/second, across machines that crash, retry, and redeliver, correctly enough to bill on. That last part is the whole design. Too high a count overcharges an advertiser, too low a count loses revenue, and a wrong count is *permanent* until something repairs it. So it has two paths over one unchanging log:

- a **stream** path (log → event-time windows → OLAP) that's fast and almost always right;
- a **batch** path (raw archive → periodic recount) that makes it provably right.

**Responsibilities**

- Take in every click exactly once *in effect*. Check the signature, remove duplicates at the door, and append to a partitioned log. Salt viral ads, so one hot key can't melt a shard.
- Count by **event time**, not processing time, with a watermark that decides when a window is complete enough. A restart then never bills a fake spike.
- Serve ready-made `(ad, minute)` rows in under a second, and keep them honest with idempotent writes and batch corrections.

**Where it breaks.** Every guarantee inside the pipeline has an edge. *"Exactly-once"* covers *state* within the framework, and side effects that leave it repeat after a failure. The system survives by layering defenses (impression IDs, checkpoints, idempotent writes), plus the batch audit for whatever slips through.

### ⚙️ Click ingest
`Service` · `Python · FastAPI`

**Click ingest** is the door, and the design's key insight is how much of the correctness belongs *at* the door. A windowed operator can only remove duplicates within its window, so a repeat at 12:00:59 and 12:01:01 counts twice. So we do it here, before the stream. Check the impression ID's **signature** first, because unsigned IDs invite fraud. Then check the ID in Redis: drop it if it's been seen; otherwise, record it and append the event.

This is the end-to-end argument in practice. Only an identifier created at the true source (the ad's *showing*) and carried the whole way can catch duplicates that the frameworks below can't see.

**Responsibilities**

- `POST /click`: check the signature → check for a duplicate → append to the click log → **302 redirect** to the advertiser. The redirect is on the server, so every click passes through us.
- Stay **stateless**. The signature needs only the secret key, and the duplicate set lives in Redis. So you can add servers behind a load balancer to absorb the 10k/s peak.
- Stamp the **event time** on arrival, from a clock you can trust. Every window downstream uses it.

**Where it breaks.** At the duplicate cache. A day of impression IDs is only ~1.6 GB, but if you lose it, you can count clicks twice. So replicate it, and turn on persistence.

### 🌊 Click log
`Event stream` · `Kafka`

Nothing is allowed to bypass the **Click log**. It's an append-only, partitioned sequence of unchanging click events, in strict order within each shard. It does three jobs:

- *It buffers.* A spike or a slow consumer makes the lag grow instead of dropping data. The peak is ~8× the average, so consumers can be sized closer to the average.
- *It remembers,* for ~7 days. Reading doesn't delete anything, so a crashed job goes back to its offset and reads again.
- *It's the recent system of record.* Flink's counters, the OLAP rows, and the S3 archive are all views you can compute again from it.

**Responsibilities**

- Shard by **AdId**. Each ad's events land in one shard, in order, and each stream task counts its ads in local memory.
- **Salt hot keys.** All of a viral ad's clicks go to one shard, whose limit becomes the ad's ceiling. For hot ads only, use `AdId:0…N` across several shards. That splits the writes and creates partial counts that someone must merge. Salt the few, not the many.
- Feed two consumers: the stream aggregator (the fast path) and the raw archive (the truth).

**Where it breaks.** Retention is your outage budget. A consumer that falls behind by more than the retention period misses events *permanently*. *"7 days"* really means *"we can survive a long weekend of failure and still recount."*

### 🛠️ Stream aggregator
`Worker` · `Flink-style worker`

The **Stream aggregator** is the fast path from click to count. It's also where *"which minute does this click belong to?"* gets its honest answer. **Event time** (when it happened) and **processing time** (when this worker gets to it) drift apart whenever anything queues, retries, or restarts. Window by processing time, and a restart's backlog becomes a fake spike on someone's bill.

So this container always windows by **event time**. A **watermark**, the signal that "nothing earlier than *t* is coming," decides when a one-minute window can close. Clicks that arrive later become corrections, not silent drops.

**Responsibilities**

- Read the log shard by shard, and keep a counter per open `(ad, minute)` window. The state is small, and it's saved together with its input offsets, so both recover *together*.
- Close windows when the watermark passes. Write provisional counts early, so the current minute is live but incomplete on dashboards.
- Write finished windows to an idempotent sink. *"Exactly-once"* covers only *state inside the framework*, and the framework can't un-write a row.

Three classes carry that flow, and the runnable demo has the same three:

```mermaid
classDiagram
    class ImpressionDeduper {
        +seen(impression_id) bool
    }
    class WindowAggregator {
        +ingest(click)
        +on_watermark(ts) list~WindowCount~
    }
    class IdempotentSink {
        +flush(window_counts)
    }
    ImpressionDeduper --> WindowAggregator : unique clicks
    WindowAggregator --> IdempotentSink : closed windows
    note for ImpressionDeduper "one impression, one count —\ndedup upstream of windowing"
    note for WindowAggregator "watermark closes windows;\nlate clicks fork to correction"
    note for IdempotentSink "UPSERT keyed (ad, window) —\nreplay-safe by construction"
```

Each class matches a file under `_proof-of-concepts/07-case-studies/10-ad-click-aggregator/domain/`.

**Where it breaks.** With a salted ad, several tasks each hold a partial count, so someone must merge the totals downstream. And with one-minute windows, checkpoints are arguably optional, because a crashed job can read its lost minute again from the log. Make that point before you install every feature the framework offers.

### 🧩 ImpressionDeduper
`Code` · `Python + Redis set`

**ImpressionDeduper** exists because every reliability mechanism here works by retrying, and a retry is a duplicate in disguise. A browser sends a POST again because its 302 got lost. A consumer resumes from its last committed offset and repeats some work. The design retries freely and makes the duplicates harmless *here*, using the one identifier that survives the whole journey: the **signed impression ID**. It identifies the *showing*, not the user or the ad. The same user clicking the same ad on two showings is two counts, which is why `(user_id, ad_id)` is the classic wrong key.

**Responsibilities**

- `seen(impression_id) → bool`: check the ID against the set of seen IDs (~1.6 GB per day of 100M clicks). Drop it if it's there. Otherwise, record it and pass the click on.
- Sit **before the windows**. A windowed operator sees duplicates only within one window, and a pair at 12:00:59 and 12:01:01 crosses the boundary.
- Assume the signature was already checked. An unsigned *"unique"* ID is fraud's front door.

**The invariant it protects:** *one impression, one count*, end to end, from the browser down. No framework's exactly-once can see that far.

**Where it breaks.** If you lose the set, you can count twice for everything it covered. Rebuild it from the raw log if you must, and let the batch job catch the rest. See `_proof-of-concepts/07-case-studies/10-ad-click-aggregator/domain/impression_deduper.py`.

### 🧩 WindowAggregator
`Code` · `Python (event-time windowing)`

**WindowAggregator** answers a question that sounds trivial and isn't: *which minute does this click belong to?* Use the wrong timestamp, and a restart's backlog becomes a fake spike on a bill, while the outage looks eerily quiet. So it uses **event time**, with one-minute tumbling windows. Each has a fixed length, and every click lands in exactly one and adds to one counter. The state is small, with no pile of events. Event time also keeps *replays* meaningful. On a replay, *"now"* is wrong, but the event times are still true.

**Responsibilities**

- `ingest(click)`: round the event time down to its minute, and add one to that ad's window. Write provisional values while the window is open.
- `on_watermark(ts) → list~WindowCount~`: when the watermark passes the end of a window, close it and output its final counts.
- Handle stragglers on purpose. A click that arrives after its window closed becomes a **correction** that replaces the row already written, not a silent drop.

**The invariant it protects:** *the watermark closes windows, and late clicks become corrections.* No window is final because of the wall clock, only because of evidence.

**Where it breaks.** The watermark is an educated guess, not an oracle. Set it tight, and you get many corrections. Set it loose, and final numbers come late. See `_proof-of-concepts/07-case-studies/10-ad-click-aggregator/domain/window_aggregator.py`.

### 🧩 IdempotentSink
`Code` · `Python (OLAP upsert writer)`

**IdempotentSink** deals with the honest asterisk on *"exactly-once."* Checkpoints restore the counters perfectly. They can't un-write rows that went to the OLAP store between the last checkpoint and a crash. The guarantee holds **inside the framework**, and a restarted task writes *again*. You can commit atomically inside the framework, or make the writes idempotent. Our output is rows with keys, so idempotent writes are the natural fit.

**Responsibilities**

- `flush(window_counts)`: write every finished window as an **UPSERT keyed by (ad, window)**, never an INSERT. A replay then replaces the row with the same value.
- Serve three kinds of writes with one rule: final counts, late corrections, and fixes from the batch job. Each row has one identity and can safely be rewritten any number of times.
- Respect the fine print. Replays must give the same results in the same order. After a failover, use fencing, so a task that only seemed dead can't overwrite fresh values with old ones.

**The invariant it protects:** *writes keyed by (ad, window) are safe to replay.* Effectively-once state inside, idempotent effects outside.

**Where it breaks.** It removes duplicate *writes*, not duplicate *clicks*. A click counted twice is already inside the number by the time it gets here. That's why the deduper sits upstream. See `_proof-of-concepts/07-case-studies/10-ad-click-aggregator/domain/idempotent_sink.py`.

### 📊 Aggregates store
`Data warehouse` · `OLAP store`

The **Aggregates store** holds the rows that the whole system exists to compute: `(ad_id, minute_bucket) → click_count`. The dashboard reads answers instead of computing them. The naive GROUP BY scans millions of rows per refresh. Here the counting happened once, upstream, and a week's query reads ~10,080 ready-made rows. Speed comes from the *shape* of the data, not from clever query tuning.

**Responsibilities**

- Serve the Metrics API's queries by minute, with summary tables by day and week for longer ranges.
- Accept writes as **upserts keyed by (ad, window)**, never plain inserts. Replays, late corrections, and batch fixes then all end in the same row.
- Hold provisional values for open windows, which later writes replace with final ones.

**Where it breaks.** At two edges. Salted ads arrive as several sub-rows, and someone must add them up. And batch corrections must come in through controlled loading, not a storm of single-row updates. Batch jobs that write straight into a live store run slowly and hurt everyone's queries.

### 🪣 Raw archive
`Object storage` · `S3-style object store`

The **Raw archive** keeps every click, untouched and cheaply, forever. It's the source of truth for the batch path. Its power comes from one property: click events are **immutable**. An event records that something *happened*, so you only append. That's what makes the archive possible to replay and audit. Everything downstream is a derived view, and you can trust it because you can derive it *again*. The archive keeps that ability alive beyond the log's 7 days.

**Responsibilities**

- Receive raw events from the stream and keep them, append-only. At 100M clicks a day, that's ~10 GB/day, a rounding error next to its value.
- Feed the regular recount, and any special replay. A bad deploy becomes a rerun instead of an apology.
- Settle billing disputes. Replay Tuesday's events, count again, and compare. The signed impression IDs let you check for duplicates, fakes, and gaps in time after the fact.

**Where it breaks.** It's only as good as what reaches it. It can prove or disprove anything about events it holds, and nothing about clicks you never captured. That's why this design never compromises on the append-only log.

### 🏗️ Reconciliation job
`Batch job` · `Batch (Spark-style)`

The **Reconciliation job** is why you can bill on the stream's numbers. Checkpoints and idempotent writes defend against *infrastructure* failures. What slips through is *software*: a stream bug, a bad deploy, an odd case with late events. That kind of wrongness is permanent until something repairs it. So this job recomputes the counts from the raw archive, from scratch, and compares them with what the stream wrote.

It works because batch output is pure derived data, made from input that never changes. Fix the code, run it again, and the numbers correct themselves.

**Responsibilities**

- Read raw events from the archive every hour or every night, remove repeated impression IDs, and count `(ad, minute)` again from end to end. The load is small: ~300 MB for 5 minutes at peak. The value is that it doesn't depend on the stream's code.
- Compare with the OLAP store, report the differences, and write corrections through the same idempotent upserts as everyone else.
- Act as a continuous audit. Run on a schedule, not just when an advertiser complains.

**Where it breaks.** It costs you in two ways: a second system to run, and the work of investigating differences. We accept that knowingly, because the alternative is billing with no independent check.

### ⚙️ Metrics API
`Service` · `Python · FastAPI`

The **Metrics API** is the advertiser's window into the counts: `GET /ads/{adId}/metrics?granularity=minute&from=…&to=…`, answered in under a second. It's fast because it reads rows that the pipeline already counted. A week of an ad's traffic is ~10,080 numbers rather than a scan of 50M rows. It deliberately *doesn't* offer arbitrary queries. Limiting what you can ask is precisely what makes the speed possible.

**Responsibilities**

- Serve ranges of `(ad_id, minute_bucket) → count`, down to 1 minute. Answer hours and days from summary tables, rather than widening any streaming window.
- Be honest about the current minute. It appears early and incomplete, and firms up when the watermark closes the window.
- Add up salted sub-rows where a hot ad was split into `AdId:0…N`, unless a second counting stage already did.

**Where it breaks.** It's only as correct as the rows beneath it, and those rows can be *revised*. Late clicks and the batch job both rewrite history. A number that an advertiser took a screenshot of yesterday may legitimately differ today. Our position is that a corrected count beats a stable wrong one. The invoice trusts the reconciled figure, not the dashboard's first draft.

</details>

## ⚖️ Trade-offs

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Stream-only (Flink → OLAP, no batch path) | One codebase, one pipeline, lowest latency | No independent check on correctness; a stream bug silently corrupts billing data until someone notices <abbr title="[DDIA2 pp. 571–572]">[i]</abbr> | Metrics are advisory, not billed — dashboards, trends |
| Stream + batch reconciliation (this design's choice) | Real-time reads *and* provable counts; bad code fixed by re-running <abbr title="[DDIA2 pp. 451–452, 545–546]">[i]</abbr> | Two systems to operate; discrepancy-investigation toil; S3 lake + Spark cost | Counts move money — this design |
| Small window (1 min) | Fresh data; tiny in-flight state; cheap recovery by replay | More flush traffic; corrections span more window rows | The product promises minute granularity — here |
| Large window (hour/day) | Fewer flushes; less OLAP churn | Big in-memory state; checkpointing becomes genuinely necessary; an hour of work at risk per crash | Coarse-only reporting; better rolled up in OLAP instead |
| Dedup before the stream (Click Processor + Redis) | Catches duplicates across window boundaries; keeps fakes out of the log | A cache on the ingest hot path; cache loss reopens the window | Idempotency is a hard requirement — here |
| Dedup inside the stream processor | No extra infra | Blind to duplicates straddling window boundaries | Only if windows are huge relative to retry gaps |
| Dedup at the sink only (idempotent upserts) | Simplest possible pipeline | Only dedups identical *aggregate writes*, not duplicate *events* — a double-counted click is already inside the number | Never alone; always as the outer layer |

---

## 🔢 Numbers that matter

Here are the scale figures, and what each one decides ([estimation](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers)):

- **100M clicks/day ≈ 1,200/s average; peak 10k/s.** That's a peak of ~8× the average. The peak decides sharding: at 1,000 records/s per Kinesis shard, you need ≥10 shards before any headroom. The *gap* justifies the log, which absorbs the swing so consumers can be sized closer to the average.
- **~100 bytes per click** → 10k/s at peak is ~1 MB/s, which is trivial for a network. The problem was never bytes. It's coordinating writes and adding up reads.
- **The batch math**: 5 minutes at 10k/s is 3M events ≈ **300 MB per run**, which Spark handles easily. Batch fails on latency, not on load.
- **Duplicate cache: 100M/day × 16-byte IDs ≈ 1.6 GB** (Redis's own overhead adds more). So the question isn't *"can Redis hold it?"* It's *"what happens when we lose it?"*
- **Raw log retention**: 100M/day × 100 B = **10 GB/day**, or 70 GB for 7 days. (Rule of thumb, not from source.)
- **Count rows**: at most one per ad per minute that had a click, so ≤100M/day and usually far fewer. Daily summary tables shrink long-range queries by up to another ~1,440×.

---

## 🏭 In production

**Operating this pipeline mostly means watching *lag*.** A stream processor that falls behind can drop, buffer, or slow the producers down (*backpressure*) <abbr title="[DDIA2 p. 489]">[i]</abbr>. We chose buffering, by putting a durable log in the middle. A spike or a slow Flink job then widens the gap between the newest event and the consumer's position, instead of losing data. Watch two numbers:

- **Consumer lag**, which is that gap.
- **Watermark delay**, or how far the watermark trails the clock. It tells you how old your *"final"* windows are.

Alert on both. If lag grows while the input is steady, the consumer is sick. If it grows *with* the input, suspect the hot shard from deep dive 1, and lag per shard tells you which. (Rule of thumb, not from source.)

**The log's retention is your outage budget.** A consumer that falls behind by more than the retention period starts *missing* events permanently <abbr title="[DDIA2 p. 498]">[i]</abbr>. So *"7 days"* really means *"we can survive a long weekend of failure and still recount."*

**Replay is a superpower.** Reading doesn't delete, and the consumer controls its offset. So you can go back to yesterday and reprocess with fixed code, as often as you like, without disturbing anyone else <abbr title="[DDIA2 pp. 499–500]">[i]</abbr>. With the S3 archive behind it, a bad deploy becomes a rerun instead of an apology.

**Load corrections carefully.** DDIA warns about batch jobs that write straight into a live database, record by record. The job runs slowly, and everyone's queries can suffer <abbr title="[pp. 479–480]">[i]</abbr>. Real-time OLAP systems like Druid and Pinot are built to load from Kafka streams instead <abbr title="[p. 480]">[i]</abbr>. So send the batch job's corrections through controlled loading too, not a storm of UPDATEs.

**Billing disputes are why the audit gets funded.** When an advertiser challenges an invoice, *"the dashboard says so"* isn't an answer. With the raw log, you replay the events, count again, and compare. DDIA's *"trust, but verify"* argument says to do that *continuously*, not just when challenged. Hardware and software both corrupt data eventually, so check integrity end to end. Systems built on event logs can be audited precisely because you can derive their state again <abbr title="[DDIA2 pp. 576–578]">[i]</abbr>. The hourly batch job is that principle on a schedule. (This is the shape that DDIA's reasoning supports. It's not a claim about how any company runs its billing.)

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The datasheet trap.** Interviewers set up this answer on purpose: "We enabled exactly-once mode, so counts are correct." Exactly-once means *effectively-once state within the framework* <abbr title="[DDIA2 p. 527]">[i]</abbr>. It says nothing about a browser that retries above the pipeline, or about side effects that leave it below.

Correctness here takes three separate layers:

- impression IDs that remove duplicates at the door;
- checkpointed state inside;
- idempotent writes at the end.

Drop any one, and you reopen a double-counting hole that the other two can't see.

</div>

- **Removing duplicates by `(user_id, ad_id)`.** It feels obvious, and it breaks when the same ad is legitimately shown to the same user twice, which is two billable clicks. Count by *impression*. Interviewers like this follow-up because the fix leads straight to the fraud question, and unsigned impression IDs fail it.
- **Removing duplicates inside the windows.** A pair at 12:00:59 and 12:01:01 crosses the boundary and defeats any check within a window. Do it before the windows.
- **Windowing by processing time.** Restart a consumer that has fallen behind, and watch it bill a fake spike <abbr title="[DDIA2 p. 519]">[i]</abbr>. Always use event time. The interviewer will then ask *"so when do you close the window?"* That's your cue for watermarks, and for ignoring or correcting stragglers <abbr title="[p. 520]">[i]</abbr>.
- **Proposing checkpoints by reflex.** Interviewers push back here on purpose. With one-minute windows and a log that remembers, a replay costs you at most a minute of work. Reciting a feature is mid-level. Working out whether you need it is senior.
- **Sharding by AdId and stopping.** That design is correct until the first viral ad, which means it's incorrect. Raise the hot shard, the salting fix, and its cost on reads <abbr title="[DDIA2 p. 264]">[i]</abbr> before you're asked.
- **Forgetting that the counts are money.** Latency gets all the attention, but integrity shapes this system. A dashboard that lags fixes itself, and a wrong invoice doesn't <abbr title="[DDIA2 pp. 571–572]">[i]</abbr>. Say that sentence out loud, and you reframe the whole interview.

---

## ✅ Check yourself

```quiz
{"prompt": "A click is stamped 11:59:58 by the Click Processor but reaches the Flink operator at 12:00:09 (the job was briefly backlogged). Windows are 1-minute tumbling on event time, and the watermark currently reads 11:59:52. Where does the click land?", "options": ["In the [12:00, 12:01) window — it was processed at 12:00:09", "In the [11:59, 12:00) window — its event time is 11:59:58 and that window is still open, since the watermark hasn't passed 12:00", "It's dropped as a straggler — it arrived after its minute ended", "It's counted in both windows, and reconciliation removes one later"], "answer": "In the [11:59, 12:00) window — its event time is 11:59:58 and that window is still open, since the watermark hasn't passed 12:00"}
```

```quiz
{"prompt": "A celebrity-endorsed ad goes viral and its clicks overwhelm the one shard its AdId hashes to. The team salts the key into AdId:0 … AdId:7 across eight shards. What new obligation does this create downstream?", "options": ["None — salting is transparent to consumers", "The Flink layer now holds eight partial counts for that ad, so per-minute totals must be merged across the salted sub-keys before (or when) advertisers read them", "The OLAP store must be resharded to match the new key layout", "The dedup cache must be salted identically to keep impression IDs unique"], "answer": "The Flink layer now holds eight partial counts for that ad, so per-minute totals must be merged across the salted sub-keys before (or when) advertisers read them"}
```

```quiz
{"prompt": "Why does this design dedup clicks at the Click Processor (before the log) instead of inside the Flink job?", "options": ["Redis lookups are faster than Flink state lookups", "Flink cannot store enough state to hold a day of impression IDs", "A windowed operator can only see duplicates within one window — the same impression clicked at 12:00:59 and 12:01:01 falls into two windows and would be counted twice", "Deduping in Flink would break checkpointing"], "answer": "A windowed operator can only see duplicates within one window — the same impression clicked at 12:00:59 and 12:01:01 falls into two windows and would be counted twice"}
```

```quiz
{"prompt": "Flink runs with checkpointing in 'exactly-once' mode. It flushes a window count to the OLAP store, then crashes before its next checkpoint, restores, replays, and flushes again. What actually protected the count from being doubled?", "options": ["The checkpoint — exactly-once mode guarantees no duplicate writes leave the framework", "The Kafka retention window", "The sink's idempotent upsert keyed on (ad_id, minute) — the replayed flush overwrote the same row with the same value; checkpointing alone cannot un-write an external side effect", "Nothing — the count is now doubled until reconciliation fixes it"], "answer": "The sink's idempotent upsert keyed on (ad_id, minute) — the replayed flush overwrote the same row with the same value; checkpointing alone cannot un-write an external side effect"}
```

<details>
<summary><strong>Q: The interviewer says: "You mentioned Flink checkpointing. Do you actually need it here?" What's the strong answer?</strong></summary>

Probably not, and give the reasoning rather than the reflex.

Checkpoints protect *counts in progress*. With one-minute windows, that's at most a minute per ad. The log is durable and keeps events for days, so a crashed job can restart, go back a minute, and count again.

Checkpoints *do* earn their keep with long windows or a lot of state, such as daily totals or joins. There, "just replay" means reading hours or days of the log again <abbr title="[DDIA2 p. 527]">[i]</abbr>.

The lesson behind the lesson is a mark of seniority: match the machinery to the real cost of failure, instead of installing every feature the framework offers.

</details>

<details>
<summary><strong>Q: An advertiser disputes last Tuesday's invoice: "You charged us for 1.2M clicks; our landing-page logs show 900k visits." Walk through how this design answers.</strong></summary>

Answer from the raw log, not the dashboard.

**First, count again.** Tuesday's raw events are in S3, so rerun the batch count from that unchanging input and compare. If the stream miscounted, you'll see the difference and the corrected number. That's precisely why the second path exists <abbr title="[DDIA2 pp. 545–546, 576–578]">[i]</abbr>.

**Second, find out what *kind* of gap it is.** Events with signed impression IDs let you check:

- duplicates: did we count any click twice?
- signature failures: did someone fake clicks?
- the timeline: did *their* landing page drop traffic after our 302?

**What you can't do** is settle questions about data you never captured. That's why this design never compromises on the signed, append-only log. It's the difference between a dispute being a query and being a negotiation.

Be honest about the limits, too. Real ad platforms add fraud detection, which we left out. So this answer covers whether the count is right, not whether the clicks were *good*.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Ad-click aggregator](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/07-case-studies/10-ad-click-aggregator)
counts a click stream in event-time windows, removes duplicates, and corrects a window when a late click
arrives. From
`_proof-of-concepts/07-case-studies/10-ad-click-aggregator/`, run `./run`.

**Study real implementations.**

- [Apache Kafka](https://github.com/apache/kafka) — the durable, replayable ingestion log every
  click flows onto; replay is what makes the reconciliation pass possible.
- [Apache Flink](https://github.com/apache/flink) — windowed, exactly-once stream aggregation with
  event-time and watermarks; the engine that does the fast-path counting for real.
- [Apache Druid](https://github.com/apache/druid) — the real-time analytics store these aggregates
  land in for sub-second slice-and-dice queries.

---

## 📚 Sources


- DDIA2 ch. 12 pp. 488–528 (immutable events, partitioned logs & consumer offsets, event vs processing time, stragglers & window types, checkpointing, effectively-once & idempotence).
- DDIA2 ch. 11 pp. 451–481 (derived output & human fault tolerance, pre-aggregation & OLAP serving, batch writes to serving stores).
- DDIA2 ch. 13 pp. 541–578 (derived data & reprocessing, kappa architecture, end-to-end argument & request IDs, timeliness vs integrity, auditing).
- DDIA2 ch. 7 pp. 255–264 (skew, hot shards, key salting).
- [web: Apache Flink docs — *"Timely Stream Processing"*] (the term *"watermark"* for the event-time completeness signal).
