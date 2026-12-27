---
title: "Object Storage & Blobs"
summary: "Where big unstructured bytes live: the flat key→blob model, presigned direct transfer that bypasses your app tier, multipart uploads, durability, and storage-class tiering."
essential: true
---

# 🪣 Object Storage & Blobs

> **Prerequisites:** [Replication](/synapse/system-design-from-first-principles/distributed-data/replication), [Data Models](/synapse/system-design-from-first-principles/data-foundations/data-models) | **You'll be able to:** (1) explain the object-storage model and when to reach for it instead of a database; (2) design a blob upload/download path where bytes never touch your application servers; (3) reason about durability, consistency, and cost tiering well enough to defend the choice in an interview.

---

## 🤷 Why Bother?

Your app lets users upload profile pictures. Early on, the obvious design works. The browser POSTs the image to your API server, and your server writes it to a database `BLOB` column (a field for raw binary data) or a local disk.

Then the product grows, and users upload 4K videos. A single request is now 2 GB. Ten users upload at once, and your API server hits 100% of its network and memory. It's the same box that serves login, search, and the news feed, and it's buffering gigabytes it doesn't even care about. It has become a very expensive, very slow pipe.

**Two things have gone wrong.**

**You're storing large files in a system built for small rows.** A relational database is tuned for millions of KB-sized values with frequent, fast random access. Object stores and distributed filesystems are tuned for the opposite: large objects (MB–GB), read less often and in bigger chunks <abbr title="[DDIA2 p. 461]">[i]</abbr>. A 2 GB video in a `BLOB` column bloats your backups, wrecks your buffer cache, and slows every unrelated query.

**You're sending the bytes *through* the machine that should run your business logic.** That machine's job is to decide *who* may upload, not to carry every byte personally.

This lesson is about the storage layer that solves both problems: **object storage**, a giant key→file bucket that you talk to over HTTP.

---

## 💡 Intuition first

Forget filesystems for a moment. An object store is a **dictionary that lives across a network**. You give it a key (a string), a blob of bytes, and some metadata. Later you hand back the key and get the bytes. If you're new to this, that's the whole model you need: *S3 is a giant hash map from string keys to files, and you talk to it over HTTP.*

It works like a coat check for files. You hand over the whole coat and get a ticket. You can't ask the attendant to sew on one button while it hangs there.

Two properties make it different from the filesystem on your laptop:

- **It's flat, not a tree.** There are no real directories. An object's address is just `bucket` + `key`, exposed as a URL like `s3://my-bucket/videos/2026/cat.mp4` <abbr title="[DDIA2 p. 460]">[i]</abbr>. The slashes in that key are *just characters*. The store fakes folders by letting you list keys that share a prefix, which behaves like a recursive `ls -R` <abbr title="[DDIA2 pp. 460–461]">[i]</abbr>. Bucket names are globally unique, and keys are unique within a bucket <abbr title="[DDIA2 p. 460]">[i]</abbr>.
- **Objects effectively never change.** You `put` a whole object and `get` a whole object. You can't open it and overwrite 50 bytes in the middle, because there is no `fopen`/`fseek`. To change an object, you rewrite it in full, just like a value in a key-value store <abbr title="[DDIA2 p. 460]">[i]</abbr>. (A few stores add append, such as S3 Express One Zone and Azure Blob, but the base model is to write once and replace the whole thing <abbr title="[DDIA2 p. 460]">[i]</abbr>.)

You reach an object store over HTTP, by URL. So *anyone with the right credentials can call it directly*, including the user's own browser. That single fact unlocks the entire architecture below.

---

## ⚙️ How it works

### 📦 The store itself

Real examples are Amazon **S3**, Google Cloud Storage, Azure Blob Storage, and OpenStack Swift <abbr title="[DDIA2 p. 460]">[i]</abbr>. S3's HTTP API became a de facto standard, so a whole ecosystem speaks it: MinIO, Cloudflare R2, Backblaze B2, Tigris <abbr title="[DDIA2 p. 459]">[i]</abbr>.

Under the hood, the store spreads objects across many machines and **replicates** them for durability. It either keeps full copies or uses **erasure coding** (Reed–Solomon), which can rebuild lost data with far less storage than N full copies. Conceptually it's RAID, done in software over an ordinary datacenter network <abbr title="[DDIA2 pp. 459–460]">[i]</abbr>.

Object stores also **separate storage from compute**. The bytes sit in a storage service, and whatever processes them runs elsewhere, so you scale CPU and storage independently <abbr title="[DDIA2 p. 461]">[i]</abbr>.

This is why the store can afford to talk directly to millions of clients. It isn't your app tier. It's a fleet built for that purpose.

### 🎯 The move: get the bytes out of your app tier

This reframe matters most. Your application server's role shifts from *transferring data* to *controlling access*. Think of a ticket booth. The booth decides whether you may enter and hands you a ticket, but you walk through the turnstile yourself.

In practice, the app hands the client a **presigned URL**. It's time-limited and cryptographically signed, and it grants permission to `PUT` (or `GET`) one specific object key, and nothing else. The client then uploads or downloads **directly to or from the object store**. The bytes never pass through your servers.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (browser)
    participant A as App server
    participant S as Object store (S3)
    C->>A: POST /uploads {filename, size, contentType}
    A->>A: Authorize user, validate size/type,<br/>create metadata row (status = pending)
    A->>S: Request presigned PUT URL<br/>(scoped: key, max size, expiry)
    S-->>A: Presigned URL
    A-->>C: Presigned URL + object key
    C->>S: PUT bytes directly — no app-server hop
    S-->>C: 200 OK
    S-->>A: Event notification (object created)
    A->>A: Mark metadata row status = ready
    Note over C,S: Download is the mirror image:<br/>app returns a presigned GET URL,<br/>client reads straight from the store.
```

Notice who does what:

- **Your database** holds a small **metadata row**: object key, owner, size, content type, and status.
- **The app** writes that row and creates the URL, which takes almost no work.
- **The store** moves the gigabytes.

Downloads mirror this. The app returns a presigned `GET` URL, often with a CDN in front (see [CDN & Edge](/synapse/system-design-from-first-principles/building-blocks/cdn-and-edge)), and the client streams from the store directly.

### 🧩 Big files: multipart & resumable uploads

**A single `PUT` of a 5 GB video is fragile.**

Over a 100 Mbps connection, that upload takes about 429 seconds, over seven minutes. If the connection drops at minute six, a naive single-request upload starts over from zero.

**Multipart upload** fixes this:

1. The client splits the file into parts. S3 parts are 5 MB–5 GB. Azure block-blob blocks can be up to 4,000 MiB [web: Azure Blob Storage scalability targets].
2. It uploads the parts independently, in parallel, and can retry each one on its own.
3. It sends a final *"complete"* call that stitches the parts into one object.

It's like moving house in boxes instead of carrying everything at once. Drop one box, and you only repack that box. The client can also track which parts succeeded and **resume** after a crash. Each part typically gets its own presigned URL, so even multi-GB uploads never touch your app tier.

### 🛡️ Durability vs availability

People constantly mix up these two words, and interviewers love the distinction.

- **Durability** asks: *"once I've stored it, will the bytes still be there later?"* It's about *not losing* data.
- **Availability** asks: *"can I read or write it right now?"* It's about *being reachable* at this moment.

A bank vault that's closed on Sunday has great durability and poor availability. Your valuables are safe, but you can't get at them.

S3 advertises **eleven nines** of durability: 99.999999999%. If you store ten million objects, you'd expect to lose one about every ten thousand years. It gets there by keeping enough redundancy across enough independent places that losing *every* copy at the same time is astronomically unlikely.

The store writes each object across multiple devices, racks, and (for the standard tier) availability zones. It uses replication or erasure coding, so several disks or a whole zone can die and the object can still be fully rebuilt <abbr title="[DDIA2 pp. 459–460; DDIA2 pp. 202–203]">[i]</abbr>.

DDIA lists durable replication across zones or regions as a first-class property of object stores <abbr title="[DDIA2 pp. 202–203]">[i]</abbr>.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

Providers don't fully publish the **mechanism** behind "11 nines": the exact erasure-coding parameters, how many copies sit in how many zones, and what they assume about independent failures. Treat the *figure* as a published guarantee `[web: AWS S3 durability model]`, not as something you can derive.

What matters is where durability comes from: **independent redundancy across independent failure domains**. It is far higher than any single database you'd run yourself.

</div>

Availability is the *lower* of the two numbers. The standard S3 tier targets around four nines (~99.99%), because a zone outage can make an object briefly unreachable without ever endangering the bytes `[web: AWS S3 SLA]`. Your data survives an outage that you can't read through.

### 🧊 Storage classes & lifecycle tiering

**Not all bytes are equal.** People read yesterday's video thumbnail constantly. Almost nobody reads a seven-year-old compliance PDF, but you must keep it. Object stores offer **storage classes** that trade access cost against storage cost:

- **Hot:** cheap, fast reads, at a higher price per GB.
- **Infrequent access:** cheaper per GB, but you pay a retrieval fee and often wait longer.
- **Archive:** the cheapest per GB, but restoring an object takes minutes to hours.

It's like your desk, your closet, and a storage unit across town. DDIA notes the same economics from the database side. Old data is cheaper to keep in object storage built for infrequent access <abbr title="[DDIA2 p. 197]">[i]</abbr>, and cheap storage tiers are a defining property of object stores <abbr title="[DDIA2 pp. 202–203]">[i]</abbr>.

You don't move objects between tiers by hand. You declare **lifecycle rules**, such as *"after 30 days, demote to infrequent access; after 90, archive; after 365, delete,"* and the store enforces them automatically.

```d2
direction: right
classes: {
  svc:   {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:  {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async: {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

upload: "New object PUT\n(app-authorized)" {class: svc}
hot: "Hot / Standard\nfrequent reads, ms latency\nhighest cost per GB stored" {class: data}
warm: "Infrequent Access\ndays old, occasional reads\nlower cost per GB + retrieval fee" {class: data}
cold: "Archive\nweeks+ old, rarely read\ncheapest per GB, restore in min-hrs" {class: data}
gone: "Expire / delete" {class: async}

upload -> hot: written here
hot -> warm: "lifecycle rule:\nafter 30 days"
warm -> cold: "lifecycle rule:\nafter 90 days"
cold -> gone: "lifecycle rule:\nafter 365 days"
```

Lifecycle rules also do housekeeping. A rule that deletes **incomplete multipart uploads** after 24–48 hours frees the space of uploads that someone started but never finished.

### 🔄 Consistency model

If you `PUT` a brand-new object and immediately `GET` it, do you see it? On modern S3, yes. It provides **strong read-after-write consistency**, so the write is visible the instant it succeeds `[web: AWS S3 consistency docs]`.

This wasn't always true. **S3 used to be eventually consistent.** A read that raced a just-completed write could return a 404 or a stale version, which forced awkward workarounds. That history still matters for two reasons.

A lot of older system-design writing assumes it, and plenty of S3-compatible stores still offer weaker guarantees. DDIA warns that consistency guarantees differ between object stores, and that you should test how a given store behaves <abbr title="[DDIA2 p. 460]">[i]</abbr>.

Some object stores now also support **conditional writes (compare-and-set)**, which succeed only if the object hasn't changed. That is strong enough to build transactions and even leader election on top of the store <abbr title="[DDIA2 pp. 202–203]">[i]</abbr>. The model has come a long way from *"dumb file dump."*

---

## ⚖️ Trade-offs

| Decision | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Object store vs. DB `BLOB` column | Cheap, near-infinite, 11-nines storage; keeps big bytes out of your DB's cache/backups | Bytes aren't queryable via SQL; you store a key, not the file, in the DB | File > ~10 MB and you don't need to query *inside* it |
| Presigned direct transfer vs. proxy through app | App tier stays tiny; bandwidth scales with the store, not your fleet | More moving parts; metadata can drift from actual store state | Files are large or traffic is heavy — essentially always for real blobs |
| Multipart/resumable vs. single `PUT` | Retry a part, not the whole file; parallel upload; resume after crash | More client complexity; must clean up abandoned parts | Files above ~100 MB, where a single request's failure really hurts |
| Hot tier vs. lifecycle to cold/archive | Big storage-cost savings on rarely-read data | Retrieval fees + latency (minutes–hours for archive) on the rare read | Access frequency drops predictably with object age |
| Immutable objects | Simple, cacheable, versionable; no in-place corruption | No random writes; "editing" = rewrite whole object | Almost always — embrace it rather than fighting it |

---

## 🔢 Numbers that matter

- **Durability:** 11 nines (99.999999999%) on S3 standard. Availability is lower, ~4 nines [`web: AWS S3 SLA`].
- **When to use blob storage:** as a rule of thumb, if a file is over ~**10 MB** and doesn't need SQL queries, put it in the object store, not the database.
- **When direct upload earns its keep:** files over ~**100 MB**, where proxying through the app tier becomes painful.
- **Upload time:** a 5 GB video over a 100 Mbps link ≈ **429 s (7 min 9 s)**. That's the case for chunked, resumable uploads.
- **Part sizes:** S3 multipart parts are **5 MB–5 GB**. Azure block-blob blocks go up to **4,000 MiB** [web: Azure Blob Storage scalability targets].
- **Metadata limits:** S3 object tagging caps at **10 tags × 256 chars**. Object metadata is for small labels; it's not a database.
- **Cleanup:** expire incomplete multipart uploads after **24–48 h** with a lifecycle rule.

To estimate storage size (objects × average size × replication factor × cost/GB across tiers), see [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers), and cross-check against [Specialized Stores](/synapse/system-design-from-first-principles/building-blocks/specialized-stores).

---

## 🏭 In production

**Dropbox and file sync.** A file-sync product is essentially an object store, plus a metadata service and a sync protocol. The bytes live in blob storage: chunked, deduplicated, and named by their content. A separate metadata database tracks which chunks make up which version of a file, and for which user.

Clients upload and download chunks directly through signed URLs. The app server only checks permissions and reconciles metadata. Walk through it end to end in the [Dropbox case study](/synapse/system-design-from-first-principles/case-studies/dropbox).

**YouTube and video platforms.** Raw uploads land in object storage through multipart upload. The store sends an **event notification** to a queue, which starts a **transcoding pipeline**. The pipeline reads the original, produces many renditions (resolutions and codecs), and writes each back as a new object.

Delivery is a `GET` from the store through a CDN. HTTP **range requests** let a player seek without downloading the whole file. See the [YouTube case study](/synapse/system-design-from-first-principles/case-studies/youtube).

**Keeping metadata honest.** One operational problem is genuinely hard. The upload happens *outside* your app's control, so your metadata row can lie. Two mechanisms work together to fix that:

1. **Event notifications.** The store fires an event when an object is created (S3 → SNS/SQS, GCS → Pub/Sub, Azure → Event Grid), and a consumer changes the metadata row to `ready`. This fits naturally with your [queues & brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers) layer.
2. **A periodic reconciliation job.** Events can be missed, so this job compares rows that have been `pending` for a long time against what's actually in the store, and repairs the drift.

DDIA raises the same discipline when batch jobs write results into a live store: derived data must be pushed and reconciled, not trusted blindly <abbr title="[DDIA2 pp. 479–481]">[i]</abbr>.

**Object stores as database backends.** Stores are no longer just for blobs. Cheap tiered storage, multi-zone durability, and conditional writes now support live query systems. *"Zero-disk"* architectures (WarpStream, Turbopuffer, most cloud warehouses) keep *everything* in object storage and use local disk only as a cache <abbr title="[DDIA2 p. 203]">[i]</abbr>. The humble key→blob bucket has quietly become a foundation to build on.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Never stream large files through your application servers.** The most common blob-design mistake is proxying bytes: client → app server → object store. It turns every app instance into a pipe limited by bandwidth and memory. It ties upload throughput to your compute fleet, and big files run past request timeouts.

The app should create a **presigned URL** and step out of the way. If gigabytes flow through the API tier in your design, you've missed the point of object storage.

</div>

Other traps:

- **Treating the object store like a mutable filesystem.** There are no in-place edits, no file locks, and no real directories. There are no atomic renames either: a *"rename"* is a copy to a new key followed by a delete <abbr title="[DDIA2 pp. 460–461]">[i]</abbr>. Designs that assume *"just append to the file"* or *"move this folder atomically"* are wrong. Treat objects as **immutable and versioned**. To change one, write a new object, often under a new key, and update the metadata pointer.
- **Assuming strong consistency everywhere.** S3 gives read-after-write today, but many S3-*compatible* stores don't. DDIA's advice is to verify the actual guarantees of the store you're using <abbr title="[DDIA2 p. 460]">[i]</abbr>. Don't build something that depends on read-after-write for correctness without confirming it holds.
- **Over-scoping presigned URLs.** Anyone who holds a presigned URL can use it. Scope it tightly: one key, a short expiry, size limits, and the expected content type. Otherwise a leaked URL becomes an open write endpoint. After you say *"presigned URL,"* the interviewer will almost always ask *"how do you prevent abuse of it?"*
- **Cramming queryable data into object metadata.** With only ~10 small tags per object, the store's metadata is for labels, not search. Anything you need to *query* belongs in your database, next to the object key.

---

## ✅ Check yourself

```quiz
{"prompt": "Why do we hand the client a presigned URL and let it upload straight to the object store, instead of streaming the bytes through the application server?", "options": ["Because the object store cannot authenticate users, so the app must generate the URL first", "So the large bytes never consume the app tier's bandwidth and memory, letting upload throughput scale with the store rather than the compute fleet", "Because presigned URLs compress the file before upload", "Because the database requires the file to arrive as a single stream"], "answer": "So the large bytes never consume the app tier's bandwidth and memory, letting upload throughput scale with the store rather than the compute fleet"}
```

```quiz
{"prompt": "An interviewer says 'S3 gives eleven nines of durability but only about four nines of availability.' What does this mean?", "options": ["The data is very unlikely to be lost, but at any given moment it may briefly be unreachable", "The data is often lost but always reachable", "Durability and availability are the same thing measured on two scales", "Eleven nines refers to upload speed and four nines to download speed"], "answer": "The data is very unlikely to be lost, but at any given moment it may briefly be unreachable"}
```

```quiz
{"prompt": "You need to change 50 bytes in the middle of a 2 GB object in S3. What actually happens?", "options": ["The store seeks to the offset and overwrites those 50 bytes in place", "You must rewrite the whole object, because objects are immutable — there is no in-place random write", "The store locks the object, edits it, then unlocks it", "You issue an atomic rename to swap the bytes"], "answer": "You must rewrite the whole object, because objects are immutable — there is no in-place random write"}
```

```quiz
{"prompt": "Which is the best reason to put a lifecycle rule that moves 90-day-old objects to an archive tier?", "options": ["Archive storage reads faster than the hot tier", "Rarely-read old data costs far less per GB in archive, at the price of slow, fee-bearing retrieval on the rare read", "Archive tier gives more durability nines than standard", "It makes the objects queryable via SQL"], "answer": "Rarely-read old data costs far less per GB in archive, at the price of slow, fee-bearing retrieval on the rare read"}
```

<details>
<summary>Your upload flow marks the metadata row <code>ready</code> as soon as the app returns the presigned URL. Why is that a bug, and how do you fix it?</summary>

Returning the URL only means *permission was granted*. The client may still fail, give up, or never complete the `PUT`. If you mark the row `ready` there, your database claims the file exists when the store may hold nothing.

Fix it by changing the row to `ready` only when the store confirms the object exists:

- Subscribe to the store's **object-created event** (S3→SNS/SQS, GCS→Pub/Sub, Azure→Event Grid), and update on that event.
- Add a **reconciliation job** that sweeps long-`pending` rows against the store, to catch missed events.

The source of truth is the store, not the act of handing out a URL.

</details>

<details>
<summary>A teammate proposes storing user documents in the object store and letting the app "append a new paragraph" to an existing document object on each edit. What's wrong, and what would you do instead?</summary>

Object stores don't support partial edits. You write or replace an object as a whole <abbr title="[DDIA2 p. 460]">[i]</abbr>. "Append a paragraph" would mean downloading the object, editing it, and uploading the entire thing again after every small edit. That's slow, and concurrent edits can overwrite each other.

Instead, treat each save as a **new immutable object version** (a new key or a versioned object). Keep a small pointer in the database to the current version. You get cheap history and rollback for free, and you work with the store's design instead of fighting it.

For genuine real-time collaborative editing, the live state belongs in a different system: a database, or an operational-transform/CRDT service. The object store then holds periodic snapshots.

</details>

<details>
<summary>Why might a read-after-write loop that worked on real S3 break when you point it at a self-hosted S3-compatible store?</summary>

Real S3 provides strong read-after-write consistency for new objects, so a `GET` right after a successful `PUT` returns the object. Many S3-*compatible* stores offer weaker, eventually consistent behavior, as S3 itself once did. There, that immediate read can return a 404 or a stale version. DDIA warns that object stores' guarantees differ and that you must test how a given store behaves <abbr title="[DDIA2 p. 460]">[i]</abbr>.

So don't assume; confirm the store's guarantee. If it's eventual, trigger the follow-up read from the store's object-created event rather than an optimistic immediate `GET`.

</details>

---

## 🔬 PoC — Proof of concepts

Object stores you can actually stand up and point an S3 client at:

- [MinIO](https://github.com/minio/minio) — a high-performance, S3-compatible object store in a single
  binary; run it locally to see buckets, multipart upload and erasure coding first-hand.
- [SeaweedFS](https://github.com/seaweedfs/seaweedfs) — a different design optimized for billions of
  small files (in the lineage of Facebook's Haystack), with tiering to cloud storage.
- [Ceph](https://github.com/ceph/ceph) — the heavyweight: object, block and file on one distributed
  cluster (RADOS); read it for how replication and placement groups scale storage.

---

## 📚 Sources

- DDIA2 ch. 11 pp. 459–461 — object-store model (flat bucket+key, immutability, no directories/links/atomic renames), storage-vs-compute separation, replication & erasure coding, KV-vs-object-store access profiles.
- DDIA2 ch. 6 pp. 197, 202–203 — tiered storage economics for cold data; object stores as durable multi-zone backends with conditional-write (CAS) and cheap tiered storage.
- DDIA2 ch. 11 pp. 479–481 — pushing/reconciling derived data into serving systems (the metadata-consistency discipline).
- `[web: AWS S3 durability model / SLA / consistency docs]` — the internal mechanism behind eleven-nines durability, the standard-tier availability target, and strong read-after-write consistency for new objects (provider docs). Object-storage internals (erasure-coding parameters, placement) are provider-internal and flagged as web-derived.
- [web: <a href="https://learn.microsoft.com/en-us/azure/storage/blobs/scalability-targets" target="_blank" rel="noopener noreferrer">Azure Blob Storage scalability targets</a>] — the 4,000 MiB maximum block size (service version 2019-12-12 and later).
