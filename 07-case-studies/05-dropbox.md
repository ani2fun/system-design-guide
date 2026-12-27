---
title: "Design Dropbox"
summary: "The large-blobs + sync canonical: presigned URLs so 50 GB never touches your app servers, content-addressed chunks that make resume, dedup, and delta sync one mechanism, and the metadata store as the coordination point where offline edits from many devices — multi-leader replication in disguise — get reconciled."
essential: true
---

# 📁 Design Dropbox

> **Prerequisites:** [Design WhatsApp](/synapse/system-design-from-first-principles/case-studies/whatsapp), [Data Models](/synapse/system-design-from-first-principles/data-foundations/data-models) | **You'll be able to:** design the presigned-URL upload/download path and say precisely why file bytes must never traverse your application servers; build resumable uploads, cross-user dedup, and delta sync out of one primitive — the content-addressed chunk; reason about multi-device sync conflicts as a multi-leader replication problem and say what *"this file is synced"* actually commits to.

---

## 🤷 Why Bother?

*"Design Dropbox,"* or Google Drive, or OneDrive. The brief is a cloud file-storage service. Users store files, get them back from any device, share them, and find every device's copy kept in sync automatically.

This is our fifth run of [the delivery framework](/synapse/system-design-from-first-principles/foundations/the-interview-at-10000-feet), and it breaks an assumption the earlier ones never questioned: that the data is small.

- The [URL shortener](/synapse/system-design-from-first-principles/case-studies/url-shortener) moved a few hundred bytes per request.
- [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster) and the [news feed](/synapse/system-design-from-first-principles/case-studies/news-feed) moved kilobytes.
- [WhatsApp](/synapse/system-design-from-first-principles/case-studies/whatsapp) already sent its media to blob storage, as a side detail.

Here the file *is* the product, and one file can be **50 GB**, far beyond anything a request body was designed to carry. That number rules out the default architecture. You can't POST it, you can't buffer it, and you can't afford to send it through your application servers at all.

**Functional requirements:**

1. Users can upload a file from any device.
2. Users can download a file from any device.
3. Users can share a file with other users and see files shared with them.
4. Files sync automatically across a user's devices.

*Out of scope*: editing files, and viewing files without downloading them. We also won't design [blob storage](/synapse/system-design-from-first-principles/building-blocks/object-storage-and-blobs) itself. We use S3-style storage as a building block; its internals are a different interview.

**Non-functional requirements, with numbers:**

1. **Highly available**, explicitly favoring availability over consistency, because [naming that choice](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements) is part of the job. Compare: a stock trade must read consistently across continents. A file that appears in Germany a few seconds before it appears in the US harms nobody.
2. Files as large as **50 GB**.
3. Secure and **recoverable**: you can restore lost or corrupted files.
4. Upload, download, and sync as fast as possible, with [low latency](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles) on all three.

*Out of scope*: storage limits per user, file versioning, virus scanning.

Two of these requirements quietly pull against each other. *"As fast as possible"* pushes bytes along the shortest path between client and storage. *"Recoverable, from any device, in sync"* needs careful bookkeeping about which bytes exist and which version is current.

The central move is to split the system along exactly that line, and never let the halves blur: a **data plane** that moves bytes, and a **metadata plane** that moves *facts about* bytes. A shipping company works the same way. Trucks carry the boxes, and a separate office tracks where every box is.

---

## 💡 Intuition first

Build it the obvious way first, because every wrong instinct in this interview is the same one: treating a file like any other request payload. `POST /files` carries the bytes in the body. The File Service writes them to its local disk and records a row in its database. A download streams them back. This works in a demo, and then it dies three deaths.

**First, the disk fills up.** Files pile up forever. If you spread them across app servers by hand, you're badly reinventing what blob stores already do.

**Second, one machine can lose everything.** The requirement says *recoverable*. One failed drive says otherwise.

**Third, the bytes pass through your servers twice.** You keep this problem even if you swap the local disk for S3. Every gigabyte goes from client to server, then from server to storage, and it holds a server connection the whole time.

Arithmetic makes that fatal rather than just wasteful. A 50 GB file on a 100 Mbps uplink takes 50 × 8 / 0.1 Gbps = **4,000 seconds, or about 1.1 hours**, for a *single* request. Nothing along the way tolerates that:

- NGINX rejects request bodies over **1 MB** by default, and AWS API Gateway caps them at **10 MB** `[web: AWS quotas]`.
- An hour-long request will hit a timeout somewhere.
- If the connection drops at minute 59, the user starts over.

The naive design's failure teaches the two rules that the real one is built on:

1. **File bytes must flow directly between the client and blob storage**, while your servers only coordinate.
2. **A 50 GB transfer must be divisible**, so progress survives an interruption.

The deep dives work out those two sentences.

---

## ⚙️ How it works

### 🧱 Core entities: the split is the design

- **File** — the raw bytes. They live in blob storage, and *only* there. The application never holds or parses them. From a [data-models](/synapse/system-design-from-first-principles/data-foundations/data-models) point of view, a file isn't a record at all. It's an opaque value that the rest of the system refers to by name.
- **FileMetadata** — the facts about the bytes: name, size, MIME type, owner, and status (`uploading` / `uploaded`). It also holds the **chunk manifest**, the ordered list of chunks that make up the file, each with its fingerprint and upload status. As far as the system is concerned, this record *is* the file.
- **Chunk** — a 5–10 MB slice of a file, identified by the **hash of its content** (a SHA-256 fingerprint). Transfer, resume, dedup, and delta sync all work in chunks. It's one idea that gives you four features.
- **User** — plus a `SharedFiles` table (userId → fileId). It makes *"files shared with me"* an [indexed](/synapse/system-design-from-first-principles/data-foundations/indexing) lookup, instead of a scan of every file's share list.

The metadata is document-shaped, with few relationships. DynamoDB is a natural choice, and PostgreSQL would do fine too. Nothing in this design depends on [that choice](/synapse/system-design-from-first-principles/data-foundations/storage-engines), and saying so is worth more than the pick. (If you choose DynamoDB, store chunk entries as separate items. One item holds at most 400 KB `[web: AWS quotas]`, and a 50 GB file's manifest is bigger than that.)

### 🔌 The API — and why it refuses to carry the file

The naive version ([API design](/synapse/system-design-from-first-principles/foundations/api-design)) has `POST /files` with the bytes, `GET /files/{fileId}` to return them, a share endpoint, and a changes endpoint for sync. The final API keeps the *shapes* and evicts the bytes. Every endpoint that carried a file now **hands out permission** instead:

```
POST /files/presigned-url    { fileFingerprint, chunkFingerprints[], name, size, mimeType }
                             → { fileId, uploadUrls: presigned PUT per *missing* chunk }
GET  /files/{fileId}/presigned-url
                             → { downloadUrl }            // presigned GET, or signed CDN URL
POST /files/{fileId}/share   { targetUserEmail }
GET  /files/changes?since={cursor}
                             → [ changed FileMetadata ]   // the sync feed
```

A **presigned URL** is a signed grant with a time limit. The File Service asks blob storage for a URL that allows exactly one operation (PUT this object, or GET that one) for a few minutes, and gives it to the client. The client then talks to blob storage *directly*. It's like a valet ticket: it works for one car, for a short time, and you never hand over your house keys.

Authorization stays on the server, because the service won't create a URL for a file you aren't allowed to touch. The bytes take the short path. The user's identity travels in headers (a session token or JWT), never in request bodies.

### 🗺️ High-level architecture

The picture shows two planes:

- **Metadata** (fingerprints, manifests, shares, the change feed) flows through the File Service to the metadata database.
- **Bytes** flow directly between the client and blob storage, or between the client and a CDN for popular downloads, using signed URLs.

The dashed lines are the point. The heavy traffic never touches the green box.

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
dev1: "Device A\nsync agent: file watcher,\nchunker, hasher" {class: client}
dev2: "Device B\n(same user)" {class: client}
gw: "LB / API Gateway" {class: edge}
cdn: "CDN\nhot files, signed URLs" {class: edge}
fs: "File Service\nmints presigned URLs,\ncommits manifests" {class: svc}
meta: "File metadata DB\nFileMetadata + chunk manifest\nSharedFiles" {class: data}
s3: "Blob storage (S3)\nchunks, content-addressed" {class: data}
notif: "S3 event notifications" {class: async}
sync: "Sync channel\nWebSocket (fresh files)\npolling (stale files)" {class: async}
dev1 -> gw: "metadata ops only:\nfingerprints, manifests, shares"
gw -> fs
fs -> meta: "manifest commits,\npermission checks"
fs -> s3: "mint presigned URLs"
dev1 -> s3: "chunk bytes: PUT / GET\ndirect, presigned" {style.stroke-dash: 3}
dev1 -> cdn: "hot downloads" {style.stroke-dash: 3}
cdn -> s3: "fill on miss"
s3 -> notif: "chunk uploaded"
notif -> fs: "mark chunk in manifest"
fs -> sync: "change events"
sync -> dev2: "your file changed —\npull the new chunks" {style.stroke-dash: 3}
```

The **sync agent** on each device closes the loop. It watches the local folder through the operating system's file events (FSEvents on macOS, FileSystemWatcher on Windows). When something changes, it pushes *local → remote* through the upload path.

In the other direction, devices learn about changes in two ways. A WebSocket carries news about **fresh** files, which someone edited recently, so near-real-time sync matters. Cheap periodic polling of `/files/changes` covers **stale** ones. In both directions, the remote metadata store is the source of truth.

---

## 🤿 Deep dives

### 🚚 Moving big files — why bytes never traverse your app servers

This is the general pattern for handling large files. Each rung fails in a way that shows what the next one must provide.

**Rung 1: through the app server, onto local disk.** It dies as described above: a full disk, a single point of loss, and every byte transferred twice.

**Rung 2: through the app server, into blob storage.** Blob storage really does solve storage. You get effectively unlimited capacity, redundancy that makes *"recoverable"* someone else's solved problem, and automatic lifecycle policies. But the bytes still cross your servers twice.

A subtler problem appears too. The upload and the metadata write are two operations on two systems, and either can succeed while the other fails. You end up with bytes that have no record, or a record that has no bytes. The rule is to commit the metadata only once the upload is confirmed. Deep dive 2 makes that precise.

**Rung 3: presigned URLs, where the client uploads directly (our choice).**

1. The client asks the File Service for permission to upload.
2. The service writes a FileMetadata row with status `uploading` and returns the presigned URL.
3. The client PUTs the file straight to blob storage.
4. **Blob storage, not the client, reports completion.** S3 fires an event when the upload lands, and the backend flips the status to `uploaded`.

Downloads mirror this. `GET /files/{fileId}/presigned-url` checks SharedFiles for permission, then returns a short-lived presigned GET.

**Rung 4: a [CDN](/synapse/system-design-from-first-principles/building-blocks/cdn-and-edge) for hot downloads.** Blob storage lives in one region, and users don't. A CDN serves a popular file from a location near whoever asks for it. Security carries over, with signed CDN URLs that expire quickly (~5 minutes) and are checked at the edge. CDNs charge for what they carry, so cache *selectively*, and keep only genuinely popular files at the edge.

Contrast WhatsApp, which *declined* a CDN for media. An attachment there has at most 100 recipients, so edge caching buys nothing. It's the same pattern with the opposite verdict, and what decides it is how many people read each file. No other example in this design shows [trade-off thinking](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs) so clearly.

**Notice what the File Service has become.** It never touches a byte of file content. It checks permissions, hands out grants, and records facts. That's why it can stay small, stateless, and boring to scale while the data plane carries the weight. Your servers stay in the control path and leave the data path ([networking](/synapse/system-design-from-first-principles/foundations/networking-essentials)). Every system you design for large files, from video upload to photo backup, repeats this split.

It has one honest cost. Your servers now see content only *after* it lands, if ever. So validation, scanning, or transcoding becomes an asynchronous step after the upload, driven by the same events. Name that consequence before someone else discovers it.

### 🧩 Chunking, dedup & delta sync — the content-addressed chunk

A 50 GB file is too big to treat as one piece. Even with a presigned URL, a single PUT still takes 1.1 hours on a 100 Mbps link, still exceeds size limits, and still restarts from zero when interrupted. So the client splits the file into **5–10 MB chunks** before it transfers anything.

**It must be the client that does this.** Chunking on the server is the classic trap. The whole file would have to reach the server first, which was the problem.

Chunks upload in parallel, which uses the client's full bandwidth. Each one is cheap to retry. And you get a progress bar for free: chunks done over total chunks.

**Now the idea that turns chunking into the design's second pillar: identify every chunk, and the file itself, by a hash of its content.** The hash is a SHA-256 **fingerprint**, and the file's own fingerprint becomes its `fileId`. Names lie. Two users can both have a `report.pdf`, and a renamed file changes its name while the bytes stay the same. A content hash works like a human fingerprint: the same bytes always have the same identity, whatever the name, owner, or device.

Once identity *is* content, three features become one lookup against the chunk manifest:

- **Resume.** An interrupted upload is just a manifest with some chunks marked `uploaded` and some not. On retry, the client sends its fingerprint list, the server answers with what's missing, and only those chunks move. Nothing extra was *"saved."* The manifest *is* the resume state.
- **Dedup.** If anyone has ever uploaded a chunk with this hash, the bytes are already stored. Record the reference and skip the transfer. The second person to upload a popular 2 GB installer uploads almost nothing. (Sharing across users has real costs; see In production.)
- **Delta sync.** Edit one region of a 50 GB file and hash it again. Unchanged chunks keep their fingerprints, so only changed chunks upload. A one-chunk edit moves 5 MB instead of 50 GB. That's 10,000× less, from the same mechanism that gave you resume.

Here's the upload protocol from end to end. Notice who is trusted to say what:

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (sync agent)
    participant FS as File Service
    participant DB as Metadata DB
    participant S3 as Blob storage
    participant D2 as Device B (same user)
    C->>C: chunk file (5–10 MB) · SHA-256 per chunk · file hash = fileId
    C->>FS: got this file? {fileFingerprint, chunkFingerprints[]}
    FS->>DB: look up manifest by fingerprint
    DB-->>FS: chunks 1–3 uploaded · 4–n missing
    FS-->>C: presigned PUT URLs for missing chunks only
    par parallel, per missing chunk
        C->>S3: PUT chunk (direct, presigned)
        S3--)FS: event notification — chunk <hash> landed
        FS->>DB: mark chunk uploaded in manifest
    end
    Note over FS,DB: all chunks uploaded →
    FS->>DB: commit manifest · status = uploaded (visibility flip)
    FS--)D2: change event — new version exists, pull changed chunks
```

**Steps 7–9 are the trust boundary.** The obvious alternative is for the client to update the manifest after each chunk it uploads. We reject that, because a client that reports its own upload status can lie. A lying client, or merely a buggy one, leaves a manifest that claims chunks blob storage doesn't have. That corruption surfaces later as a failed download. With **S3 event notifications**, blob storage itself is the witness. A chunk is `uploaded` when the store says it arrived, and we trust the client with nothing but bytes.

**Step 10, the final commit, makes rung 2's rule precise.** A file becomes *visible* (downloadable, shareable, announced to other devices) in exactly one place: the metadata transaction that flips its status once every chunk is confirmed.

Until that flip, the bytes are safe but *invisible*. An abandoned upload leaves garbage to collect, never a half-file that someone can download. Everything before the flip may fail, repeat, or arrive out of order. WhatsApp has the same shape in *"sent means the transaction committed."* Both tie the promise users see to a single durable write.

Three notes at the expert edge:

- **Chunk size is a real trade-off.** The Trade-offs table works through it. We use 5–10 MB, and you can refine that by adapting the size to the network.
- **Fixed boundaries have a weakness.** *Insert* bytes near the front of a file, and every later boundary shifts. Every later hash changes, and delta sync turns into a full upload. Rule of thumb, not from source: production sync engines use *content-defined chunking*, where rolling hashes place boundaries at landmarks in the content. An insertion then disturbs only its neighborhood. In an interview, say it's beyond scope, and give the name.
- **S3 Multipart Upload is this protocol as a product**: parts on the client, parallel PUTs, assembly on the server. Mention it *and* be able to rebuild it from its pieces. *"I'd call the API"* says nothing about what the API does.

### 🔄 Sync & conflicts across devices — the metadata store as the coordination point

The first two deep dives moved one file from one device. Requirement 4 is stranger than it looks. The *same* user's laptop, phone, and desktop each hold a **local copy** of the folder. Each accepts **edits while offline**. And all of them are supposed to end up the same.

Stop and name what that is. Each device is a full replica that accepts writes without checking with anyone. That's exactly [multi-leader replication](/synapse/system-design-from-first-principles/distributed-data/replication).

DDIA says an app that works offline, with a local replica on each device, *is* multi-leader replication taken to an extreme. Each device is like a *"region"* with a very unreliable link. The replication lag isn't milliseconds but **hours or days**, however long the laptop stays in the bag <abbr title="[ch. 6 p. 220]">[i]</abbr>.

DDIA calls the client-side part a **sync engine**. It captures local changes, queues them while offline, sends them when connected, and merges in changes from elsewhere <abbr title="[ch. 6 p. 221]">[i]</abbr>.

File storage suits it well. Sync engines work best when a device can download and hold all its data, which is fine for a user's own files and hopeless for a whole product catalog <abbr title="[ch. 6 p. 222]">[i]</abbr>.

You also get real benefits. Reads and writes hit the local disk first, so the interface never waits on the network, and offline isn't a special mode <abbr title="[ch. 6 pp. 221–222]">[i]</abbr>.

**The devices deliberately don't talk to each other.** Every device syncs with the remote metadata store, the **source of truth**. It commits its changes there quickly, and every other device catches up from it. That star shape keeps the system understandable. *"What's the current version of file X?"* has exactly one authoritative answer: the metadata row, protected by the commit rule from deep dive 2. Devices are leaders for *accepting* writes. The hub decides their *order*.

**Then two devices edit the same file while both are offline.** No network shape can save you now. You must choose a **conflict policy**.

First, be precise, because interviewers probe exactly here. The edits don't conflict because they happened at the same moment. They conflict because they're **concurrent** in the causal sense: each was made without knowing about the other <abbr title="[ch. 6 pp. 222, 238–239]">[i]</abbr>.

A device that was offline for a week can conflict with an edit made six days ago. Clocks don't define concurrency. Knowledge does.

**The common interview answer is last write wins (LWW).** Both versions reach the server, and the upload with the later timestamp becomes current. DDIA is unsparing about it. Among concurrent writes, *"last"* has no real meaning. LWW picks one write as the winner and **silently discards the others**. Everyone converges, at the price of lost data. With wall-clock timestamps, clock differences can even crown the *earlier* write <abbr title="[ch. 6 pp. 224–225]">[i]</abbr>. For a file store, the discarded loser can be *someone's day of work*.

**The safer alternative is to keep both copies.** When you detect concurrent edits, save both, and let a person (or the application) merge them. CouchDB works this way <abbr title="[ch. 6 p. 225]">[i]</abbr>. You've probably seen it as the *"conflicted copy"* that sync products place next to the original.

**Automatic merging isn't an option here.** Techniques called CRDTs and operational transformation can combine concurrent edits without losing anything <abbr title="[ch. 6 pp. 226–228]">[i]</abbr>. But they work only because they understand the data's structure, and our File is an opaque blob. Merging by file type leads to Google Docs, which is a different product and a different interview.

**So what should you say?** LWW is acceptable in the main line of the interview, especially with versioning as a safety net (don't overwrite; add a version and move the pointer). For real user files, keep both copies, and that's what the component reference below does. Either way, say this sentence out loud: *LWW silently discards a concurrent write; with versioning or conflicted copies, the loser stays recoverable.* Know what your policy destroys, and you're choosing a trade-off rather than stumbling into one.

**Now the expert layer: what does *"this file is synced"* even mean?** The green checkmark combines three claims that become true at different moments:

1. **Durable.** Every chunk of the new version is confirmed in blob storage. You can no longer lose the bytes. Nobody can see them yet.
2. **Visible.** The manifest transaction committed, and the *"current version"* changed. This is the instant when the upload happened for the whole system. Shares, downloads, and the change feed all read this row.
3. **Propagated.** Some *other* device heard about the change and pulled the chunks. This happens per device, may take any amount of time (that laptop in the bag), and is never guaranteed for all devices at once.

On the uploading device, the checkmark honestly means 1 + 2: *the source of truth has it*. It can't mean 3, which isn't a single fact and never completes for a device that stays offline.

WhatsApp tied each tick to an event that a machine can check. This is the same honesty with different events, and the manifest commit is the hinge. Make a file visible before it's fully durable, and a device can be told to download chunks that don't exist. The order of operations *is* the correctness argument. If you can walk through what each value of the status field promises, you've closed this deep dive well.

Here is the whole design as a **walkthrough**, in three boards rather than one picture: the system in
context, its containers, and the code level inside the sync agent. Click any box with a link badge to go
down a level. The ◀ ▶ ⌂ controls and the board menu take you back out.

```d2 boards name="c4-dropbox" root="System Context"
direction: right

classes: {
  async:  { style: { fill: "#f3e8ff"; stroke: "#9333ea"; font-color: "#581c87" } }
  client: { style: { fill: "#f3f4f6"; stroke: "#6b7280"; font-color: "#111827" } }
  data:   { style: { fill: "#ffedd5"; stroke: "#ea580c"; font-color: "#7c2d12" } }
  edge:   { style: { fill: "#dbeafe"; stroke: "#2563eb"; font-color: "#1e3a8a" } }
  svc:    { style: { fill: "#dcfce7"; stroke: "#16a34a"; font-color: "#14532d" } }
}

user: "User\n[Person]" {
  class: client
  shape: person
}

sys: "Dropbox\n[Software System]" {
  class: svc
  link: layers.container
}

user -> sys: "edits files on any device"

layers: {
  container: {
    direction: down

    user: "User\n[Person]" {
      class: client
      shape: person
    }

    agent: "Sync agent (device)\n[Desktop/mobile client]" {
      class: client
      link: _.layers.code
    }

    gw: "LB / API gateway\n[L7 gateway]" {
      class: edge
    }

    fs: "File service\n[Python · FastAPI]" {
      class: svc
    }

    meta: "File metadata DB\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    blob: "Blob storage\n[S3-style object store]" {
      class: data
      shape: cylinder
    }

    cdn: "CDN\n[CDN]" {
      class: edge
    }

    notif: "Upload notifications\n[S3 events]" {
      class: async
      shape: queue
    }

    sync: "Sync channel\n[WebSocket + polling]" {
      class: async
    }

    agent -> gw: "metadata ops: fingerprints, manifests, shares"
    gw -> fs: "route"
    fs -> meta: "manifest commits · permission checks"
    fs -> blob: "mint presigned URLs"
    agent -> blob: "chunk bytes: presigned PUT / GET"
    agent -> cdn: "hot downloads"
    cdn -> blob: "fill on miss"
    blob -> notif: "chunk uploaded"
    notif -> fs: "mark chunk in manifest"
    fs -> sync: "change events"
    sync -> agent: "file changed — pull new chunks"
  }

  code: {
    direction: down

    agent: "Sync agent (device)\n[Desktop/mobile client]" {
      class: client

      chunker: "Chunker" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/05-dropbox/agent/chunker.py"
      }
      manifest_differ: "ManifestDiffer" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/05-dropbox/agent/manifest_differ.py"
      }
      sync_engine: "SyncEngine" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/05-dropbox/agent/sync_engine.py"
      }
    }

    fs: "File service\n[Python · FastAPI]" {
      class: svc
    }

    blob: "Blob storage\n[S3-style object store]" {
      class: data
      shape: cylinder
    }

    agent.sync_engine -> agent.chunker: "chunk + hash"
    agent.sync_engine -> agent.manifest_differ: "what moved?"
    fs -> blob: "mint presigned URLs"
    agent.sync_engine -> fs: "manifest ops"
    agent.chunker -> blob: "presigned chunk PUT"
  }
}
```

### 🛠️ Hands-on: run this design

A **runnable implementation** lives at `_proof-of-concepts/07-case-studies/05-dropbox/` in the book's repository. The sync agent (`Chunker`, `ManifestDiffer`, `SyncEngine`, matching the code board) talks to a FastAPI file service, with chunks stored by their hash in Postgres.

```bash
cd _proof-of-concepts/07-case-studies/05-dropbox
./run            # build + start the file service (8360) + Postgres (8361)
./run test       # mypy --strict + pure agent tests + HTTP two-device sync
./run stop
```

`./run test` shows why naming chunks by their content pays off:

- Device A pushes a file, and device B **pulls an identical copy** from the chunk store.
- Edit only the end of the file, and the agent uploads **just the changed chunk**. The unchanged first chunk is reused.
- Push the same content under a new path, and it uploads **zero** chunks, because the name *is* the hash.

---

## 🧱 Component reference

<details>
<summary>13 components — what each one owns, the invariant it protects, and where it breaks</summary>

### 👤 User
`Actor` · `Human · multiple devices`

The **User** of this design is really *several machines sharing one identity*: a laptop, a phone, a desktop. Each holds a full local copy of the folder, accepts edits immediately, and may be **offline for days**. That last property isn't an edge case. It defines the design. A device that edits in an airport and reconnects a week later is, in DDIA's terms, a multi-leader replica with a lag of hours or days.

**Responsibilities**

- Edit files locally and expect them everywhere, without ever pressing an *"upload"* button. The sync agent watches the folder and does the rest.
- Work offline as a normal mode. Reads and writes hit the local disk, and changes queue until the network returns.
- Accept the one honest consequence: **conflicted copies**. Two devices will sometimes edit the same file without knowing about each other. The user then sees a second file to merge, never a silent overwrite.
- Move bytes directly to and from blob storage and the CDN with presigned URLs. The user's gigabytes never pass through the app servers.

**Where it breaks.** Users defeat every assumption that things happen in step. They close laptop lids mid-upload, edit the same file on two offline devices, and carry clocks that can't order anything. The design answers with resumable chunks, conflict detection based on knowledge rather than clocks, and keeping both copies.

### 🏢 Dropbox
`System` · `Presigned direct-to-blob · content-addressed chunks`

**Dropbox** is cloud file storage for very large files: upload from any device, download from any device, share, and keep every copy in sync. Files reach **50 GB**, far beyond what a request body was designed to carry. That one number dictates the architecture. The system splits into a **data plane** that moves bytes and a **metadata plane** that moves *facts about* bytes, and never lets them blur.

**Responsibilities**

- Move bytes **directly between clients and blob storage** with presigned URLs. The app servers coordinate (permissions, grants, manifests) and stay out of the data path.
- Identify every 5–10 MB chunk by the **hash of its content**. Resume, dedup across users, and delta sync then all use the same manifest lookup.
- Make a file version visible in exactly one place: the **manifest-commit transaction**. It flips the status only after blob storage has confirmed every chunk.
- Bring a user's devices together through the metadata store, the single source of truth. Keep conflicting versions; never drop one silently.

The decisive fact is that the metadata store coordinates everything, and blob storage knows only chunks. *"What's the current version of file X?"* has exactly one authoritative answer, the metadata row. Everything before its commit may fail, repeat, or arrive out of order.

**Where it grows.** Each plane scales in its own way. The byte path uses the capacity of blob storage and the CDN. The stateless File Service scales out. The metadata DB grows with the *number* of files, not their *size*. A 50 GB upload costs it ~10,000 manifest entries, not 50 GB.

### 🖥️ Sync agent (device)
`Desktop application` · `Desktop/mobile client`

The **Sync agent** runs on every device, which makes it the design's most unusual container: part of a distributed system, living on hardware you don't control. It watches the local folder through the operating system's file events (FSEvents, FileSystemWatcher). On any change, it splits the file into chunks, hashes each one, and runs the upload. It sends **metadata to the File Service and bytes straight to blob storage**.

**Responsibilities**

- Push local changes. Split into chunks (5–10 MB), hash each with SHA-256, send the list of fingerprints, and upload only what the server says is missing.
- Pull remote changes that the sync channel announces, fetching only the changed chunks.
- Queue work while offline and catch up on reconnect. DDIA calls this a *sync engine*: capture, queue, ship, merge.
- Resolve concurrent edits by keeping both copies, never by silent overwrite.

Three classes carry that flow, and the runnable demo has the same three:

```mermaid
classDiagram
    class Chunker {
        +chunk(file) list~Chunk~
        +hash(chunk) str
    }
    class ManifestDiffer {
        +diff(local, remote) MissingChunks
    }
    class SyncEngine {
        +sync(path)
        +resolve_conflict(local, remote)
    }
    SyncEngine --> Chunker : chunk + hash
    SyncEngine --> ManifestDiffer : what moved?
    note for SyncEngine "sync(): upload missing chunks → commit manifest →\nvisibility flips atomically ·\nconflicts resolve keep-both, never silent overwrite"
```

Each class matches a file under `_proof-of-concepts/07-case-studies/05-dropbox/agent/`.

**Where it breaks.** On trust. The agent is the least trustworthy machine in the system, so we trust it with nothing but bytes. It never marks a chunk as uploaded (blob-store events do that), and it never decides the current version (the manifest commit does). A buggy or malicious agent can waste bandwidth, but it can't corrupt the source of truth.

### 🧩 Chunker
`Code` · `Python`

**Chunker** is where a file stops being a file. `chunk(file)` splits it into 5–10 MB slices, and `hash(chunk)` names each slice by the SHA-256 of its content. The hash of the whole file becomes its `fileId`. This *must* run on the client, because chunking on the server would mean sending the whole file there first. Thanks to this class, a 50 GB file becomes 10,000 pieces that transfer and retry independently, upload in parallel, and give you a progress bar for free.

**Responsibilities**

- Split files into 5–10 MB chunks before transferring any bytes.
- Compute the SHA-256 fingerprint of each chunk and of the whole file. Everything downstream (manifest, dedup, delta sync) uses them as identifiers.
- PUT chunk bytes directly to blob storage with presigned URLs. It's the one class in the agent that touches the data plane.

**The invariant it protects: the hash is the identity.** The same bytes always get the same name, whatever the filename, owner, or device. Every *"free"* feature in this design comes from that rule:

- *Dedup:* the hash already exists, so don't send it.
- *Resume:* uploading a stored chunk again changes nothing.
- *Delta sync:* unchanged bytes keep their fingerprints.

**Where it breaks.** At fixed boundaries. *Insert* bytes near the front of a file, and every later boundary shifts, every later hash changes, and delta sync turns into a full upload. Content-defined chunking (rolling hashes, in the tradition of rsync) fixes that, and it's deliberately outside this design. See `_proof-of-concepts/07-case-studies/05-dropbox/agent/chunker.py`.

### 🧩 ManifestDiffer
`Code` · `Python`

**ManifestDiffer** answers the only question a sync ever needs answered: *which chunks must move?* `diff(local, remote)` compares the Chunker's local list of fingerprints with the list that the File Service holds, and returns the missing ones. Everything the transfer code does next just acts on that answer.

**Responsibilities**

- Compare the two lists and return the chunks that one side has and the other doesn't. For an upload, that's what the server lacks. For a download, it's what this device lacks.
- Reduce three features to the same computation. A **resume** compares against a partly uploaded manifest. A **dedup** hit finds nothing missing. A **delta sync** finds only the edited chunks.

**The invariant it protects: only changed chunks ever travel.** No byte moves if the other side already has it. Edit one region of a 50 GB file, and the difference is one chunk. That moves 5 MB instead of 50 GB, 10,000× less. This works only because content hashes can be compared across devices, users, and time. Comparing *names* would tell you nothing.

**Where it breaks.** Its answer is only as fresh as the remote manifest it compared against. An out-of-date read can suggest sending chunks the server already has. That's harmless, because writing an existing key again changes nothing, but it isn't free. It also inherits the Chunker's weakness: after an insertion, the honest answer is *"almost everything moved."* See `_proof-of-concepts/07-case-studies/05-dropbox/agent/manifest_differ.py`.

### 🧩 SyncEngine
`Code` · `Python`

**SyncEngine** turns *"the watcher saw a change"* into *"every device ends up the same."* `sync(path)` drives the steps. Ask the Chunker for chunks and hashes. Ask the ManifestDiffer what's missing. Upload that. Then ask the File Service to **commit the manifest**, the transaction that makes the new version visible everywhere at once.

**Responsibilities**

- Run `chunk + hash → diff → upload missing → commit` for local changes, and the mirror image (`diff → download missing → apply`) for remote ones.
- Queue work while offline and replay it on reconnect.
- `resolve_conflict(local, remote)`: when each side was edited without knowing about the other, **keep both copies**. Save the loser as a conflicted copy beside the winner. Never overwrite silently.

**The invariant it protects: upload, then commit, then visible, in that order.** A version is always durable before anyone can see it. The commit happens only after storage has confirmed every chunk, so no other device is ever told to fetch bytes that don't exist. Until then, a crashed or abandoned sync leaves only invisible, orphaned chunks, never a half-file. Everything before the commit may fail, repeat, or arrive out of order, and the engine is built to retry it all.

**Where it breaks.** At the edges of the conflict policy. Keeping both copies trades silent loss for visible clutter. Users who edit on two devices create conflicted copies faster than they merge them. That's the right trade for user files, but it costs you in user experience. See `_proof-of-concepts/07-case-studies/05-dropbox/agent/sync_engine.py`.

### 🚪 LB / API gateway
`API gateway` · `L7 gateway`

The **LB / API gateway** sits in front of the metadata plane. The most important fact about it is what *doesn't* pass through: file bytes. Only fingerprints, chunk manifests, share operations, and the change feed cross this hop. The heavy traffic flows between client and blob storage, entirely outside this container.

**Responsibilities**

- Handle TLS, check the session token or JWT in the headers (identity never travels in request bodies), and route metadata operations to the File Service.
- Spread load across stateless File Service instances. That's trivial, because no request here is heavy or tied to one server.
- Enforce the boring edge concerns: rate limits, request-size limits, timeouts.

That last point shows why the design works. Default limits on request size (1 MB on NGINX, 10 MB on AWS API Gateway) would strangle any architecture that tried to POST a 50 GB file through here. This design turns those limits into a feature. The gateway *should* refuse large bodies, because a large body arriving here means a client is misbehaving. Every legitimate request is small, fast, and cheap.

**Where it breaks.** It mostly doesn't, which is the point of keeping bytes away from it. It has the usual failures of any L7 gateway, such as running out of connections in a reconnect storm, or timeouts that kill slow queries. If this gateway is your bottleneck, something has leaked bytes into the metadata plane.

### ⚙️ File service
`Service` · `Python · FastAPI`

The **File service** is the coordinating brain that never touches a byte of file content. It checks permissions, hands out grants, and records facts. That's why it can stay small, stateless, and boring to scale while clients and blob storage carry the weight.

**Responsibilities**

- **Create presigned URLs.** First check the metadata store that the caller may touch the file. Then ask blob storage for a short-lived grant (~5 minutes) that allows exactly one operation.
- **Answer the dedup question.** Given a client's list of fingerprints, return URLs only for the *missing* chunks. A chunk that any user ever uploaded never travels again.
- **Track progress** from upload notifications. Blob storage, not the client, is the witness that a chunk landed.
- **Commit the manifest.** Once storage has confirmed every chunk, flip the file's status to `uploaded` in one metadata transaction. That's the single instant when the file becomes downloadable, shareable, and announced.
- Emit change events to the sync channel, so other devices know to pull.

The order is the correctness argument. A file becomes visible strictly *after* it is fully durable. Flip early, and another device can be told to fetch chunks that don't exist.

**Where it breaks.** Keeping two systems consistent is its permanent tax. Blob storage and the metadata DB can each succeed while the other fails. So everything before the commit must be repeatable and invisible, and a cleanup job must remove orphaned chunks. And a lost upload notification leaves a manifest stuck at 9,999/10,000 forever, unless a regular check compares it against storage.

### 🗄️ File metadata DB
`Relational database` · `PostgreSQL`

The **File metadata DB** is the system of record for *what exists*. Blob storage holds bytes and knows only chunk hashes. This store holds the facts that turn those bytes into a file:

- **FileMetadata**: name, size, MIME type, owner, status (`uploading`/`uploaded`);
- the **chunk manifest**: the ordered list of chunk fingerprints, each with its upload status;
- **SharedFiles** (userId → fileId), so *"files shared with me"* is an indexed lookup, not a scan.

**Responsibilities**

- Hold the manifest, which *is* the resume state. An interrupted upload is just a manifest with some chunks marked uploaded and some not.
- Run the **manifest-commit transaction**, the atomic flip that makes a version visible. *"What's the current version of file X?"* gets its one authoritative answer here, and every device converges on it.
- Back up the permission checks (through SharedFiles) before any presigned URL is created.
- Serve the change feed (`/files/changes?since=cursor`) that devices poll for stale files.

The data is document-shaped, with few relationships, so DynamoDB is a natural choice and PostgreSQL does just as well. Nothing depends on that pick. What *does* matter is that this store scales with the **number** of files, not their **size**. A 50 GB file costs it ~10,000 manifest entries, roughly a megabyte. That's trivial to store, but not trivial to *update* 10,000 times as confirmations stream in.

**Where it breaks.** It coordinates everything, so its write capacity limits how fast uploads complete and sync spreads. Marking each chunk is the chatty part, so batch those updates first. If a transaction here isn't durable, *"visible"* stops meaning anything. This row's promises are the product.

### 🪣 Blob storage
`Object storage` · `S3-style object store`

**Blob storage** holds every byte of every file as **content-addressed chunks**, where the key is the SHA-256 hash of the content. Devices PUT and GET here *directly* with presigned URLs. The application never carries, buffers, or parses file content. We use this container as a building block. It gives us effectively unlimited capacity, redundancy that makes *"recoverable"* someone else's solved problem, and lifecycle policies.

**Responsibilities**

- Store and serve chunks by content hash. The same bytes always have the same key, whatever the name, owner, or device. That makes dedup a lookup, and uploading an existing chunk again harmless.
- Honor presigned grants. Each URL allows exactly one operation on one object for a few minutes. The File Service decides who gets one, and storage enforces it.
- **Report completion** with an event when a chunk lands. The store, not the client, is the witness.
- Fill the CDN on a miss, and move chunks nobody has read for a long time to cheaper storage classes.

Content addressing quietly changes who owns the data. Many manifests across many users may refer to the same chunk, so no single file *"owns"* its bytes.

**Where it breaks.** Exactly there: deletion. You can safely delete an abandoned upload's chunks only if no *other* manifest refers to them, including one that claimed the chunk through dedup a moment ago. So you need to count references to each chunk across manifests. There's also a built-in conflict. If each user encrypts with their own key, identical files hash differently, so end-to-end encryption and dedup across users work against each other.

### 🌍 CDN
`CDN` · `CDN`

The **CDN** is the last rung of the download path. Blob storage lives in one region, and users don't, so an edge location near the requester serves popular files. Security carries over: **signed CDN URLs** expire quickly (~5 minutes) and are checked at the edge. A leaked link soon stops working, and the server still checks permission before creating any URL.

**Responsibilities**

- Serve **popular** downloads from edge caches, and fill from blob storage on a miss.
- Check URL signatures and expiry at the edge, with no trip to the File Service per download.
- Cache *selectively*. CDNs charge for what they carry, so keep only genuinely popular content at the edge.

It almost didn't make the cut, and in WhatsApp, it *didn't*. A chat attachment has at most 100 recipients, so edge caching buys nothing there. Thousands of people may download a widely shared file here. What decides it is **how many people read each object**. A CDN isn't a default decoration. It's a bet that many readers will want the same bytes from many places. Saying that in an interview is worth more than drawing the box.

**Where it breaks.** On your wallet first. Caching personal files that one person reads once is pure cost. Signed-URL expiry adds a second sharp edge. A long download that starts near the expiry time must finish on its open connection or fail, so you have to tune the lifetime.

### 🌊 Upload notifications
`Event stream` · `S3 events`

**Upload notifications** close the upload loop. When a chunk lands in blob storage, the store fires an event, and the File Service marks that chunk `uploaded` in the manifest. It looks small, but it carries the design's **trust boundary**.

**Responsibilities**

- Deliver "chunk `<hash>` landed" events from blob storage to the File Service, so the server tracks progress.
- Make blob storage, not the client, the witness that an upload finished.

Why does this exist? The obvious alternative is for the client to update the manifest after each chunk, and we reject it. A client that reports its own status can lie, or just have a bug. Either way, the manifest ends up claiming chunks that storage doesn't hold, and a download fails later on some other device. With storage events, a chunk is `uploaded` exactly when the store says it arrived.

This stream also triggers the final step. Only when storage has confirmed *every* manifest entry does the File Service commit the manifest and make the version visible.

**Where it breaks.** Delivering an event isn't a transaction. A lost notification leaves a manifest stuck at 9,999/10,000. The file is *almost* visible forever, while its bytes sit complete. The backup is a regular job that compares blob storage against `uploading` manifests. Measure what it catches, because that's your rate of lost events.

### 🔔 Sync channel
`Notification service` · `WebSocket + polling`

The **Sync channel** carries one message in one direction: *"your file changed, so pull the new chunks,"* from the File Service to a user's *other* devices. Automatic sync needs devices to *learn* about remote changes. We don't want every device to hammer the change feed constantly or hold a socket open forever.

**Responsibilities**

- Push change events over a **WebSocket** for **fresh** files. Someone edited them recently, and users notice delays.
- Fall back to cheap **periodic polling** of `GET /files/changes?since={cursor}` for **stale** files, where a delay of minutes harms nobody.
- Carry *notifications only*, never file bytes. A device that wakes up pulls the changed chunks through the normal presigned download path.

The mix is the point. With WebSockets alone, you pay for millions of mostly idle connections. WhatsApp accepts that cost because instant delivery *is* its product; here it isn't. Polling alone either wastes requests or handles fresh edits too slowly. Splitting by freshness gives you real-time behavior exactly where users notice it.

Delivery here is best-effort by design. A device that misses an event catches up at its next poll or reconnect. The cursor on the change feed, not the push, guarantees that devices converge.

**Where it breaks.** When you misjudge which files are fresh, and in reconnect storms. Label an actively edited file as stale, and sync feels broken until the next poll. And as with every socket server, one crash orphans thousands of connections that dial back in at once. Here, though, a missed event costs a little delay, not lost data.

</details>

## ⚖️ Trade-offs

This design turns on three decisions ([thinking in trade-offs](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs)). First, how bytes travel:

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Bytes proxied through app servers** | One trust domain; inline validation; simplest mental model | Double transfer; threads held for hours; request-size limits (NGINX defaults to 1 MB; AWS API Gateway caps at 10 MB); compute scales with tonnage | Small payloads, or when inline content transformation is the product |
| **Presigned direct-to-blob** (the answer used here) | Bytes take the shortest path; small stateless app tier; storage-grade durability | Two-system consistency (manifest-commit discipline); content inspection goes async | MBs to GBs; the default for file products |
| **+ CDN with signed URLs** | Edge-local download latency for a global base | Real money per cached byte; invalidation machinery; only pays for *hot* files | High read fan-out per file — the anti-WhatsApp-media case |

Second, the conflict policy from deep dive 3:

| Policy | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Last write wins** (the common interview answer) | Automatic convergence, zero user friction | A concurrent write silently discarded; clock skew can pick the wrong winner [ch. 6 pp. 224–225] | Losing a concurrent version is tolerable, or versioning backstops it |
| **Keep both (siblings / conflicted copy)** [ch. 6 p. 225] | No silent loss; loser stays recoverable | A human must merge; conflicted copies accumulate | User data whose loss is expensive — the honest default for a file store |
| **Automatic merge (CRDT / OT)** [ch. 6 pp. 226–228] | Lossless convergence of concurrent edits | Requires understanding the data's structure — impossible for opaque blobs | Structured content you control end-to-end — a different product |

Third, chunk size, for a fixed file size:

| Axis | Smaller chunks (~5 MB) | Larger chunks (~64 MB+) |
| --- | --- | --- |
| Retry cost on failure | tiny — you re-send little | you re-send a lot |
| Resume granularity | fine — little progress lost | coarse |
| Delta-sync precision | an edit dirties few bytes' worth | an edit dirties a big chunk |
| Manifest & per-chunk overhead | 10,000 entries for 50 GB; more hashes, requests, events | small manifest, fewer round-trips |
| Dedup hit probability | higher (smaller units match more often) | lower |

We chose 5–10 MB, deliberately toward the small end, because resuming and precise delta sync matter most here. You can refine it by adapting the size to network conditions.

---

## 🔢 Numbers that matter

Every figure here ends in a decision ([estimation discipline](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers)):

| Quantity | Value | What it decides | Source |
| --- | --- | --- | --- |
| Max file size | 50 GB | The requirement that shapes the whole design | Requirement |
| Single-POST upload time | 50 GB × 8 / 100 Mbps = 4,000 s ≈ **1.1 h** | Kills the monolithic upload; forces chunking | Derived (math shown) |
| Request-body limits | 1 MB (NGINX default); 10 MB (AWS API Gateway, fixed) | Even mid-size files can't ride a plain POST | Platform default |
| Chunk size | 5–10 MB, adaptive | Retry/resume/delta granularity vs per-chunk overhead | Design choice |
| Chunks for a 50 GB file | 50 GB / 5 MB = **10,000** | Manifest scale: ~10,000 entries ≈ order-of-1 MB of metadata — trivially stored, non-trivially updated 10,000 times | Derived, from chunk size above |
| Delta sync on a 1-chunk edit | 5 MB moved, not 50 GB — **10,000×** less | Content-addressing pays rent daily, not just on first upload | Derived, from the delta-sync mechanism above |
| Presigned/signed URL lifetime | ~5 minutes | Leaked links self-expire; grants are per-operation | Design choice |
| Sync replication lag (offline device) | hours–days | Conflict handling is mandatory, not an edge case | DDIA2 ch. 6 [p. 220] |

---

## 🏭 In production

This is what it's like to operate *this kind of design*. None of it claims to describe how Dropbox works inside.

**Unfinished uploads are a steady stream of garbage.** Clients start uploads and vanish. Laptop lids close mid-chunk, forever. Each one leaves durable but invisible chunks and an `uploading` manifest row, and at scale that's a steady leak of storage you pay for. Expire old in-progress manifests, and delete chunks that no manifest refers to. S3 can also abort incomplete multipart uploads automatically after N days `[web: AWS S3 lifecycle documentation]`.

Watch for one subtle bug: deleting a chunk that a *new* upload just claimed through dedup. You need to count references to each chunk across manifests, and that's the operational price of content addressing. (Rule of thumb, not from source.)

**Dedup depends on the workload, and it fights with encryption and privacy.** Sharing chunks across users shines on content that many people have (installers, popular media, a forwarded PDF). It does little for personal photos, which are unique. DDIA gives no ratios, so treat any figure you hear as a rule of thumb. Two conflicts are worth naming:

- **Encryption.** If each user encrypts with their own key, identical files hash differently. End-to-end encryption and dedup across users work directly against each other.
- **Proof of ownership.** If knowing a hash is enough to claim a chunk, then anyone who learns a file's hashes can get the file. Make the client prove that it really holds the bytes, or limit dedup to one user's own files. (Rule of thumb, not from source.)

**Move cold bytes to cheaper storage.** Most files are written once and read rarely. DDIA notes that object storage built for infrequent access is a cheap home for old data <abbr title="[ch. 6 p. 197]">[i]</abbr>. Blob stores sell this as storage classes, where you pay less and wait longer to retrieve. Demoting chunks nobody has read for a long time is standard practice. (The specifics are a rule of thumb, not from source.)

**Watch sync lag the way WhatsApp watches delivery lag.** Users care that *"my other device has it fast,"* and a slow sync can have four different causes. Measure each step separately:

- chunk upload throughput;
- the delay from the storage event to the manifest update;
- the delay from the manifest commit to the change event;
- the delay from the change event to the other device's finished download.

The signature failure is a manifest stuck at 9,999/10,000, where one lost event leaves a file almost visible forever. Run a regular job that compares blob storage against `uploading` manifests, and count what it repairs. (Rule of thumb, not from source.)

**Conflicted copies pile up.** Keeping both versions trades silent loss for visible clutter. Users who edit on two devices create copies faster than they merge them. It's still the right trade for user files, but plan the experience, and expect *"why are there four copies of my thesis?"* tickets. (Rule of thumb, not from source.)

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The bytes are the trap.** Two moves sink this interview, and they're the same mistake at two layers:

- **Sending file content through your app servers.** It dies on double transfer, request limits, and an hour-long connection. The 1.1-hour calculation is your evidence.
- **Chunking on the *server*.** The whole file must reach the server first, which was the problem. This is the most common candidate error.

Say the fix early, in one sentence: *my servers coordinate; the client and blob storage move bytes, in chunks made by the client, over presigned URLs.* Every deep dive hangs off that sentence.

</div>

**Trusting the client's word for upload state.** *"I uploaded chunk 7, promise"* hands your source of truth to the least trustworthy machine in the system. A malicious or buggy client can create manifests for bytes that storage never saw. *"Who says a chunk is uploaded?"* has exactly one right answer, and it isn't the uploader.

**Making a file visible before it's fully durable.** Mark the file `uploaded` when the *client* says it finished (or worse, when you hand out the URL), and another device can be told to fetch chunks that don't exist. The flip happens only when storage has confirmed every manifest entry. Expect the question *"what exactly does your status field promise, and when?"*

**Saying *"last write wins"* like it's free.** LWW is a common interview answer, *and* it silently discards one of two concurrent versions. You're expected to say so without being asked, and to name the fixes: versioning, or keeping both copies. There's a trap inside the trap. *"Last"* by wall-clock time inherits every problem with clocks, so a device with a fast clock wins conflicts it shouldn't <abbr title="[ch. 6 pp. 224–225]">[i]</abbr>.

**Treating sync as a feature instead of replication.** Candidates bolt *"and it syncs"* onto a client-server design, and never notice they've built multi-leader replication. Every device is a leader that works offline, with lag measured in days and conflicts *guaranteed* <abbr title="[ch. 6 p. 220]">[i]</abbr>. Name it, and you've already answered the follow-ups: why everything goes through the hub, why conflicts are about knowledge rather than time, and why CRDTs don't apply to opaque files.

**The leveling bar:**

- **Mid-level:** a clean API and entities, and a working design for upload, download, and share. You may need prompting to reach presigned URLs and chunking, but you can reason your way there when pushed (*"you're uploading the file twice; how do we avoid that?"*).
- **Senior:** move fast through the high-level design, because you plan to live in the large-file deep dive. Argue chunking, fingerprints, resuming, and their trade-offs before you're asked.
- **Staff+:** hands-on fluency (multipart upload by name and by mechanism), plus depth where most discussions stop: the trust boundary, the commit order, and what *"synced"* really means.

---

## ✅ Check yourself

```quiz
{"prompt": "A candidate proposes: the client POSTs the file to the File Service, which streams it into blob storage, then writes the metadata row. For a 50 GB file on a 100 Mbps client uplink, what kills this design first?", "options": ["Blob storage cannot store objects that large", "The metadata row and the blob write can get out of sync", "The bytes cross the network twice and the request must survive for over an hour, blowing every timeout and request-size limit in the chain", "SHA-256 hashing 50 GB is too slow on the server"], "answer": "The bytes cross the network twice and the request must survive for over an hour, blowing every timeout and request-size limit in the chain"}
```

```quiz
{"prompt": "Chunks are identified by the SHA-256 hash of their content rather than by (fileId, index). A second user uploads a byte-identical copy of a 2 GB file the system has already stored. What happens?", "options": ["The file uploads fully — chunk identity is scoped per user for security", "The client's fingerprint list matches existing chunks, so no chunk bytes are transferred; the server records a new FileMetadata row referencing the existing chunks", "The upload is rejected as a duplicate", "Only the first and last chunks upload, to verify the file's integrity"], "answer": "The client's fingerprint list matches existing chunks, so no chunk bytes are transferred; the server records a new FileMetadata row referencing the existing chunks"}
```

```quiz
{"prompt": "Why does the design use S3 event notifications — rather than a client PATCH after each chunk PUT — to mark chunks as uploaded in the manifest?", "options": ["Event notifications are faster than PATCH requests", "PATCH requests cannot carry chunk fingerprints", "The manifest must reflect what blob storage actually holds; a client-reported status lets a buggy or malicious client record chunks that were never uploaded", "S3 requires event notifications for presigned uploads"], "answer": "The manifest must reflect what blob storage actually holds; a client-reported status lets a buggy or malicious client record chunks that were never uploaded"}
```

```quiz
{"prompt": "Two of a user's devices edit the same file while both are offline; both later sync. Under last-write-wins, what does DDIA say actually happens to the losing version?", "options": ["It is preserved as a sibling for the user to merge", "It is silently discarded — LWW picks one concurrent write as winner and drops the rest, and clock skew can even crown the earlier edit", "It is automatically merged into the winner chunk by chunk", "It is rejected at upload time with a conflict error the device must resolve"], "answer": "It is silently discarded — LWW picks one concurrent write as winner and drops the rest, and clock skew can even crown the earlier edit"}
```

<details>
<summary><strong>Q:</strong> A user watches their upload reach 100% and the app shows the file as synced. Unpack that checkmark: what has the system actually committed to at that moment — and what has it deliberately not promised?</summary>

**A:** Three claims hide in the checkmark, and only two are true yet.

- **Durability: yes.** Blob storage has confirmed every chunk. The client didn't say so; storage events marked every manifest entry. You can no longer lose the bytes.
- **Visibility: yes.** The manifest transaction committed and flipped the status. From this instant, downloads, shares, and the change feed all see the file. This happens strictly after durability, so no reader is ever sent to chunks that don't exist. The worst failure before the commit is some orphaned, invisible bytes, which a cleanup job removes.
- **Propagation: *not* promised.** No other device is guaranteed to have the new version, or to have it soon. Each one catches up only when it next connects and reads the change feed. DDIA is blunt about the timescale: an offline device is a replica whose lag is hours or days <abbr title="[ch. 6 p. 220]">[i]</abbr>.

So "synced," on the uploader's screen, means *the source of truth has it*. It never means *everyone has it*. When devices can work offline, no system can promise that at any given moment.

</details>

<details>
<summary><strong>Q:</strong> There's a central server in this design — so why does DDIA's taxonomy still classify Dropbox-style sync as multi-leader replication, and what design obligations follow from accepting that label?</summary>

**A:** Leadership is about *where writes are accepted*, not where the hub is. Every device holds a local replica and accepts writes immediately, even fully offline, without asking any other node. That makes it a leader by definition. DDIA calls this multi-leader taken to the extreme: each device is a "region" with an unreliable link and a lag of hours or days <abbr title="[ch. 6 p. 220]">[i]</abbr>.

The central server doesn't change the category. It's a choice of *shape* (a star, where everyone reconciles through the hub) that gives "current version" a single authoritative answer. Two obligations follow:

1. **Conflicts are guaranteed, not exceptional.** Offline leaders *will* edit the same file without knowing about each other <abbr title="[ch. 6 pp. 238–239]">[i]</abbr>. So you must choose a conflict policy: LWW's silent discard, or keeping both copies <abbr title="[ch. 6 pp. 224–225]">[i]</abbr>.
2. **The client is part of the distributed system.** The sync agent is a real sync engine: capture, queue offline, ship, merge <abbr title="[ch. 6 p. 221]">[i]</abbr>. It must handle repeated deliveries, changed order, and interrupted transfers. That's exactly why content-addressed chunks suit it, because uploading an existing chunk again changes nothing.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Dropbox — content-addressed sync](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/07-case-studies/05-dropbox)
splits a file into chunks, names each chunk by its hash, and syncs only the chunks that changed. That's the
dedup and delta sync at the heart of the design. From
`_proof-of-concepts/07-case-studies/05-dropbox/`, run `./run`.

**Study real implementations.**

- [restic](https://github.com/restic/restic) — content-defined chunking and content-addressed,
  deduplicated storage in a readable Go codebase; exactly this demo's core, production-grade.
- [MinIO](https://github.com/minio/minio) — the S3-compatible blob store the chunks land in; the
  durable object tier every file-sync service needs.
- [SeaweedFS](https://github.com/seaweedfs/seaweedfs) — an alternative store tuned for billions of
  small objects (chunks are small and numerous), with cloud tiering.

---

## 📚 Sources

- `DDIA2 ch. 6 pp. 220–228 (sync engines, local-first, conflicts)` — offline devices as multi-leader replicas with hours–days lag, each a *"region"* [p. 220]; the sync engine defined, offline-first/local-first distinguished [p. 221]; local-read/write advantages and the download-in-advance fit (*"a user's own files"*) [pp. 221–222]; concurrency as mutual unawareness [p. 222]; LWW's real meaning — a concurrent write silently discarded, clock-skew sensitivity [pp. 224–225]; siblings / keep-both (CouchDB) [p. 225]; CRDTs and OT and why they need structured data [pp. 226–228].
- `DDIA2 ch. 6 pp. 238–239 (happens-before)` — the causal definition of concurrent writes backing the conflict discussion.
- Flagged inline: content-defined chunking / rolling hashes (not covered by DDIA); S3 incomplete-multipart lifecycle specifics [web: AWS S3 lifecycle documentation]; dedup ratios, chunk reference-counting, cold-tiering specifics, sync-pipeline monitoring, and conflicted-copy UX as rules of thumb; the dedup-vs-encryption tension derived from the compression/encryption discussion above.
- `[web: AWS quotas]` — API Gateway's payload limit is 10 MB and can't be raised: <a href="https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-quotas.html" target="_blank" rel="noopener noreferrer">API Gateway quotas</a>. A DynamoDB item holds at most 400 KB: <a href="https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html" target="_blank" rel="noopener noreferrer">DynamoDB constraints</a>.
