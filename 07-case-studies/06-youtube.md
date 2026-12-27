---
title: "Design YouTube"
summary: "The video-pipeline canonical: hours-long resumable uploads into blob storage, a transcoding DAG that fans a resolution-by-codec matrix across a worker fleet, and adaptive bitrate streaming where the CDN — not your origin — is the real video server."
essential: true
---

# 📺 Design YouTube

> **Prerequisites:** [Design Dropbox](/synapse/system-design-from-first-principles/case-studies/dropbox), [Analytics & Column Stores](/synapse/system-design-from-first-principles/data-foundations/analytics-and-column-stores) | **You'll be able to:** design the upload → process → serve pipeline and say why each stage lives at a different scale; orchestrate a transcoding DAG whose stages are safely re-runnable, grounded in batch-processing fault-tolerance principles; explain adaptive bitrate streaming precisely enough to say what the client, the CDN, and the origin each actually do.

---

## 🤷 Why Bother?

*"Design YouTube"*: a platform where users upload videos and other users watch them. It has only two functional requirements, and that's the trap.

This is our sixth run of [the delivery framework](/synapse/system-design-from-first-principles/foundations/the-interview-at-10000-feet). [Dropbox](/synapse/system-design-from-first-principles/case-studies/dropbox) broke the assumption that a file fits in a request. YouTube breaks a subtler one: that the thing you store is the thing you serve.

A file-storage service hands back the bytes it received. A video platform receives *one* file and serves *hundreds* of files made from it: segments, versions at different qualities, and playlists.

A processing pipeline between upload and playback makes them, and it's by far the most computationally expensive part of the design. Think of a printing plant. One manuscript goes in, and paperbacks, hardcovers, and large-print editions come out. Upload, process, serve: three stages, three scales, three bottlenecks.

**Functional requirements:**

1. Users can upload videos.
2. Users can watch (stream) videos.

*Out of scope*: view counts, search, comments, recommendations, channels, subscriptions. YouTube has so many features that agreeing on scope with the interviewer matters more than usual. This question is about the video pipeline. Everything else is a different interview.

**Non-functional requirements, with numbers:**

1. **Highly available**, favoring availability over consistency ([name that choice](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements)). A video that appears for viewer B a few seconds after viewer A harms nobody.
2. Uploads and streams of **large videos, tens of GBs**.
3. **Low-latency streaming, even on slow connections.** This is what forces adaptive quality, rather than just fast servers.
4. Scale: **~1M videos uploaded per day, 100M videos watched per day**.
5. **Resumable uploads.**

With only two features, the non-functional requirements *are* the question. They describe the complexity hiding inside *"upload"* and *"watch."*

Read the scale numbers again. 100M watches against 1M uploads is **100 watches per upload**. And one watch streams hundreds of segment files, while one upload lands once, so the gap in bytes is far larger still. This is the [scaling-reads](/synapse/system-design-from-first-principles/patterns/scaling-reads) pattern at its extreme.

So infrastructure that never touches our own servers must absorb almost the entire watch path. And the upload path must feed a pipeline that works through hours-long files without falling behind.

---

## 💡 Intuition first

Build the naive version. `POST /upload` carries the video bytes, you store the file exactly as received, and `GET /video` streams those bytes back. One file in, the same file out: Dropbox with a play button. It fails twice, and the two failures define the two halves of the real design.

**Failure 1: not every device can play the original.** A video file isn't one thing. It's frames and audio, compressed by a **codec** (H.264, H.265, VP9, AV1) and wrapped in a **container** (the file format that holds video, audio, and metadata). Codecs trade compression time, file size, and quality, and support varies by device. Two things can go wrong:

- An older smart TV may not decode the 4K H.265 file from a modern phone.
- The video's **bitrate**, the bits needed per second of playback, may be more than hotel Wi-Fi can deliver, whatever the device.

Serve the original, and you serve only people whose hardware and bandwidth match the uploader's. Requirement 3 says exactly the opposite.

**Failure 2: a whole file is the wrong thing to serve.** Even on a compatible device, *"download, then play"* fails on simple arithmetic. A 10 GB video on a 100 Mbps connection takes **13+ minutes** to download before playback starts. If the network drops at minute 12, a plain download may have to start over. Users expect playback in under a second, and they expect it to survive a train tunnel.

**So fix both halves:**

- **On the write side,** the original upload isn't the product. It's *input* to a pipeline that converts (*transcodes*) it into many formats at many qualities.
- **On the read side,** you don't serve files. You serve **segments**, each a few seconds of video that can play on its own. A client can start instantly, fetch a little at a time, and switch quality mid-stream as its bandwidth changes.

The rest of this lesson works out those two ideas, plus the pipeline in the middle that turns originals into segments. That pipeline is where this case study earns its depth.

---

## ⚙️ How it works

### 🧱 Core entities: the original, the facts, and the derived files

- **User** — uploader or viewer.
- **Video** — the raw bytes of the *original* upload, in blob storage. Once processing finishes, no viewer ever receives it again. You keep it as the pipeline's input, because you may need to process it again (see In production).
- **VideoMetadata** — the record: uploader, title, and status (`uploading` / `processing` / `ready`). It holds the chunk manifest during the upload and, once processing finishes, the URL of the primary manifest. This is the only entity the serving API ever returns.
- **Renditions & segments** — the pipeline's output. The original is split into segments a few seconds long, and each segment is transcoded into every (resolution × codec) combination you support. A **rendition** is one such version. All of this is derived data that you can recreate from the Video at any time, and the pipeline's fault tolerance relies on that.
- **Manifests** — the index over the segments, like a table of contents. A **primary manifest** lists every available rendition. It points to a **media manifest** for each one, which lists the segment URLs in playback order. A *"video URL"* actually leads to a manifest.

How the data is read decides where VideoMetadata lives. ~1M uploads/day is ~365M rows/year. Every read looks up one `videoId`, and no query spans videos.

So a partitioned store (Cassandra) sharded on `videoId` spreads the data evenly, and the [data model](/synapse/system-design-from-first-principles/data-foundations/data-models) fits naturally. The interesting storage problem here isn't the database. It's the blob store, and what the pipeline puts in it.

### 🔌 The API — metadata in, credentials out

As in Dropbox, and in line with good [API design](/synapse/system-design-from-first-principles/foundations/api-design), no endpoint carries video bytes:

```
POST /videos/presigned-url   { title, size, chunkFingerprints[] }
                             → { videoId, uploadUrls: presigned PUT per missing chunk }
GET  /videos/{videoId}       → VideoMetadata   // incl. primary-manifest URL when status = ready
```

The upload endpoint hands out permission to upload directly to blob storage. The watch endpoint returns *facts*, and one of them is a manifest URL. The client takes it from there and talks to the CDN. Our servers stay out of the byte path in both directions.

### 🗺️ High-level architecture

The picture has three planes:

- **The upload path** (left) registers metadata through the Video Service and sends bytes directly to blob storage.
- **The processing plane** (middle) starts when blob storage fires an event. An orchestrator runs the split, transcode, and assemble steps, which read and write only blob storage.
- **The watch path** (right) gets metadata from the service, then manifests and segments from the CDN.

The dashed lines mark bytes that never touch our Video Service.

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
up: "Uploader" {class: client}
viewer: "Viewer\nplayer picks quality\nper bandwidth" {class: client}
gw: "LB / API Gateway" {class: edge}
cdn: "CDN\nsegments + manifests\nthe real video server" {class: edge}
vs: "Video Service\npresigned URLs,\nmetadata queries" {class: svc}
meta: "VideoMetadata DB\n(Cassandra, shard by videoId)\n+ LRU metadata cache" {class: data}
s3: "Blob storage (S3)\noriginals · segments ·\nrenditions · manifests" {class: data}
orch: "Pipeline orchestrator\n(Temporal-style)\nbuilds + drives the DAG" {class: async}
workers: "Transcode worker fleet\nsplit · transcode · assemble\nelastic, queue-driven" {class: svc}
up -> gw: "metadata ops only"
gw -> vs
vs -> meta: "rows + status"
vs -> s3: "mint presigned URLs"
up -> s3: "video chunks: PUT\ndirect, presigned" {style.stroke-dash: 3}
s3 -> orch: "event: upload complete"
orch -> workers: "schedule DAG tasks"
workers <-> s3: "read original,\nwrite segments + manifests"
orch -> meta: "status: ready\n+ manifest URL"
viewer -> gw: "GET /videos/{id}"
viewer -> cdn: "manifests + segments" {style.stroke-dash: 3}
cdn -> s3: "fill on miss"
```

Walk through the two journeys.

**Upload.** Register the video, which creates a row with status `uploading`. PUT the chunks directly to blob storage with presigned URLs (temporary, signed permission to upload). When storage confirms that everything arrived, an event starts the orchestrator. Everything after that is asynchronous.

**Watch.** Fetch the VideoMetadata, which is one lookup and easy to cache. Get the primary manifest from the CDN, pick a rendition, and fetch segments. *The player* makes every quality decision, request by request.

Like Dropbox's File Service, the Video Service never touches a video byte. Unlike Dropbox, there's now a third actor, the pipeline, which touches *every* byte many times. Deep dive 2 designs it.

---

## 🤿 Deep dives

### ⬆️ Getting the file in: resumable upload, at video size

The mechanics are the ones from [Dropbox](/synapse/system-design-from-first-principles/case-studies/dropbox):

- The client splits the file into **5–10 MB** chunks, each with a fingerprint hash.
- VideoMetadata holds the list of chunks.
- Chunks go directly to blob storage with presigned PUTs.
- **S3 event notifications**, not the client's claims, mark chunks as uploaded.
- To resume, fetch the list and skip the chunks already marked. (S3 Multipart Upload is this pattern as a product.)

That lesson explains why bytes can't pass through app servers, why the client must do the chunking, and why storage must be the witness. Here, we ask what changes when the file is a video. Three things do.

**Uploads take much longer, so resuming is no longer an edge case.** Uploading tens of GBs from home takes **hours**. (From Dropbox's arithmetic, 50 GB at 100 Mbps takes about 1.1 hours, and most home *upload* speeds are a fraction of that.) Over hours, laptop lids close, Wi-Fi drops, and phones change towers. Interruption is the expected path, which is why resumable uploads are a requirement. The client is written to crash and ask again (*"which chunks do you have?"*) as its normal loop.

**Integrity matters more, and you check it once, at the entrance.** In Dropbox, a corrupt chunk damages one file, and the user might sync it again. Here, it poisons the input to a pipeline that's about to spend real money turning it into hundreds of files. The failure would surface minutes later, in a transcoder's error log. So the fingerprints do two jobs. Storage confirms that something arrived, and the hash confirms that the *right bytes* arrived, before the pipeline may start. (Using them this way is a rule of thumb, not from source.)

**The finish line moves.** In Dropbox, *"all chunks confirmed"* makes the file visible, because the upload *is* the product. Here, it only moves VideoMetadata to `processing` and starts the pipeline. Nobody can watch the video until the pipeline finishes, minutes later. So the status needs that honest middle state, and the uploader polls or gets notified when it's `ready`.

One optimization shrinks the gap: **start processing before the upload finishes**. If the client splits the video into segments as it uploads, the pipeline can work on early segments while later ones are still on the way. The cost is a more complex client, and garbage segments from abandoned uploads. We leave it out for simplicity, but naming the trade is senior-level polish.

### 🎞️ The processing pipeline: a transcoding DAG

The upload landed one original file. Watching needs that file split into segments, each one transcoded into every rendition, plus manifests that index the results. The steps are:

1. **Split** the original into segments.
2. **Transcode** each segment into each rendition. (This is the *fan-out*.)
3. **Assemble** the manifests when every piece is done. (This is the *fan-in*.)
4. **Mark the video ready.**

This work forms a **directed acyclic graph (DAG)**: a set of steps where each one depends only on earlier ones, with no loops. A recipe is a DAG. You can chop the onions and boil the water at the same time, but you can't serve until both are done. Segments don't depend on each other, so the expensive middle step runs in parallel on as many workers as you can buy.

DDIA's batch-processing chapter formalizes exactly this. A **workflow** is a DAG of jobs where one job's output is the next job's input <abbr title="[p. 464]">[i]</abbr>. A **workflow scheduler** runs a job only after all the jobs that feed it have succeeded <abbr title="[p. 465]">[i]</abbr>. Here it is, step by step:

```d2
direction: right
title: "1 · Upload complete — the orchestrator plans the DAG" {near: top-center}
classes: {
  svc:   {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:  {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async: {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
s3in: "Blob storage\noriginal video\n(chunks assembled)" {class: data}
orch: "Orchestrator\nDAG: split → transcode×N → assemble\nnothing scheduled yet" {class: async}
split: "Split step\nffmpeg-style: cut original\ninto ~seconds-long segments" {class: svc}
s3seg: "Blob storage\nsource segments\nseg-001 … seg-450" {class: data}
s3in -> orch: "event: upload complete"
orch -> split: "task 1: split"
split -> s3seg: "write source segments,\nreport segment list"
```

```d2
direction: right
title: "2 · Fan-out — the (resolution × codec) matrix, in parallel" {near: top-center}
classes: {
  svc:   {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:  {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async: {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
s3seg: "Blob storage\nsource segments" {class: data}
orch: "Orchestrator\none task per\nsegment × rendition" {class: async}
w1: "Worker\nseg-001 → 1080p H.264" {class: svc}
w2: "Worker\nseg-001 → 480p H.264" {class: svc}
w3: "Worker\nseg-002 → 1080p VP9" {class: svc}
w4: "Worker …×N\naudio · transcripts\nin parallel too" {class: svc}
s3out: "Blob storage\ntranscoded segments\nkeyed by (video, seg, rendition)" {class: data}
orch -> w1
orch -> w2
orch -> w3
orch -> w4
s3seg -> w1: "read"
s3seg -> w2: "read"
s3seg -> w3: "read"
s3seg -> w4: "read"
w1 -> s3out: "write"
w2 -> s3out: "write"
w3 -> s3out: "write"
w4 -> s3out: "write"
```

```d2
direction: right
title: "3 · Fan-in — manifests assembled, video marked ready" {near: top-center}
classes: {
  svc:   {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:  {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async: {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
s3out: "Blob storage\nall transcoded segments\nconfirmed present" {class: data}
orch: "Orchestrator\nall transcode tasks done →\nschedule assembly" {class: async}
asm: "Assemble step\nwrite media manifest per rendition\n+ primary manifest" {class: svc}
s3man: "Blob storage\nmanifests" {class: data}
meta: "VideoMetadata DB\nstatus: ready\nmanifest URL set" {class: data}
s3out -> orch: "fan-in: last task reports"
orch -> asm: "task: assemble"
asm -> s3man: "write manifests"
orch -> meta: "flip status — the\nvisibility point"
```

Interviewers probe three design decisions in that picture, and DDIA supplies the reasoning for each.

**Workers pass URLs, not files, and intermediate data lives in blob storage.** Every stage writes its output durably, so the state of the workflow *is* the contents of the object store. The next task can start from there, on any machine <abbr title="[p. 465–466]">[i]</abbr>. The alternative is to stream data between stages through worker memory, as dataflow engines do for speed <abbr title="[p. 466]">[i]</abbr>. But that ties the stages together and complicates recovery. Here, stages run for minutes, and the segments they produce are the actual product. A durable handoff is the right default.

**When something fails, you retry one task, not the whole job.** With hundreds of parallel tasks per video, some *will* die, from hardware faults, network splits, or deliberate preemption <abbr title="[p. 465]">[i]</abbr>. A batch task reads input that never changes and creates its output from scratch. So recovery is simple: *throw away the partial output and run the task somewhere else* <abbr title="[p. 466, p. 451]">[i]</abbr>. You have no shared state to repair, and you don't rerun the whole job for one lost segment. That's why the tasks are kept independent <abbr title="[p. 466]">[i]</abbr>.

It also saves money. Work that tolerates interruption can run on **spot (preemptible) instances**, cheap capacity that the cloud provider takes back far more often than hardware fails <abbr title="[p. 465]">[i]</abbr>. That matters when transcoding dominates your compute bill. (Spot fleets as standard practice are a rule of thumb, not from source; the argument about interruption is DDIA's.)

**Tasks are idempotent, because the output's name depends only on its input.** This is the expert layer. *"Run the task again"* is safe only if running it *twice* is harmless. A preempted worker may have written half its output, or all of it, and died before reporting.

So make the storage key depend only on the inputs: (video, segment, rendition). Or, borrowing from Dropbox, use a hash of the source segment plus the transcode settings.

Running the task again then overwrites (or skips) an equivalent file at the same key. DDIA credits the same discipline for MapReduce's ability to blindly retry tasks <abbr title="[p. 467, p. 451]">[i]</abbr>.

The orchestrator's bookkeeping (*"did seg-042×720p-VP9 complete?"*) can now be sloppy. It only has to make sure that each task runs at least once, because the store ends up the same either way. The keys never change, so manifests that refer to them stay valid. (Naming transcode outputs by content is a rule of thumb, not from source; the principle behind it is DDIA's.)

**For the orchestrator, *use one, don't build one*.** Temporal fits. DDIA names a category of workflow schedulers (Airflow, Dagster, Prefect), and describes the machinery underneath: schedulers, resource managers, and task executors on each node <abbr title="[pp. 461–465]">[i]</abbr>. In the interview, show that you know what it must do, and then deliberately buy it:

- hold the DAG;
- start a task when everything it depends on is done;
- detect dead tasks;
- retry them, using the idempotence argument above.

### 🌍 Serving at watch scale: the client steers, the CDN serves

The pipeline made the ingredients. **Adaptive bitrate streaming** is how you serve them, and the insight is where the intelligence lives: *the server is dumb, and the client is smart*. The CDN and the origin serve static files, manifests and segments, over plain HTTP. The player makes every adaptive decision.

```mermaid
sequenceDiagram
    autonumber
    participant P as Player (client)
    participant VS as Video Service
    participant CDN as CDN (edge)
    P->>VS: GET /videos/{videoId}
    VS-->>P: VideoMetadata { primary manifest URL }
    P->>CDN: GET primary manifest
    CDN-->>P: renditions: 1080p/720p/480p/360p × codecs
    Note over P: pick rendition: device caps,<br/>user pref, measured bandwidth
    P->>CDN: GET media manifest (720p)
    CDN-->>P: ordered segment URLs
    P->>CDN: GET seg-001 (720p) … seg-009 (720p)
    CDN-->>P: segments — playback starts after seg-001
    Note over P: throughput sags — segment<br/>download slower than playback
    P->>CDN: GET media manifest (480p)
    P->>CDN: GET seg-010 (480p) …
    Note over P: bandwidth recovers → step back up.<br/>The buffer never empties — the user sees<br/>a softer picture, not a spinner.
    CDN->>CDN: miss on any object →<br/>fill from S3, then serve neighbors from edge
```

The client's loop:

1. Fetch the metadata, then the primary manifest.
2. Choose a rendition that suits the network and the user's settings.
3. Stream segments, measuring throughput the whole time.
4. If throughput drops, fetch the *next* segment at a lower bitrate. If it improves, step up.

It's like shifting gears on a bicycle. You feel the hill and change down, and the road doesn't need to know. Segments make the switch smooth, because each one can play on its own. A 480p segment can follow a 720p one mid-video. That's why the pipeline makes segments in every rendition, rather than one whole file per rendition: the switch points are the product.

**Now scale it.** Each component takes its share of the load:

- **The Video Service** is stateless, so it scales out. Solved.
- **The metadata database**, partitioned by `videoId`, spreads load evenly *except* for a hot video, whose row hammers one partition. Replicate it more widely, and put a distributed **LRU cache** in front (it keeps the most recently used entries), as with every [hot-key fix](/synapse/system-design-from-first-principles/data-foundations/indexing).
- **Blob storage** holds the real weight, the segments. Its problem isn't capacity. It's *geography*. One region is far from most of a global audience, which means delays and buffering.

**The [CDN](/synapse/system-design-from-first-principles/building-blocks/cdn-and-edge) solves that, and honestly, the CDN is the actual video server.** Cache both segments *and* manifests at locations near viewers. For a hot video, the edge serves the entire watch session: every manifest, and every segment at every quality. *Our* system sees exactly one request, the metadata lookup.

The origin keeps three duties: filling the CDN, serving metadata, and serving the *long tail*, the huge number of videos that hardly anyone watches and no edge caches. So you resolve the read:write imbalance by placement. Uploads and processing land on infrastructure we run. Reads, 99%+ of all traffic, land on infrastructure whose entire job is being near users. (The CDN's bill is the other half of the story; see Numbers.)

Here is the whole design as a **walkthrough**, in three boards rather than one picture: the system in
context, its containers, and the code level inside the transcoding pipeline. Click any box with a link badge to go
down a level. The ◀ ▶ ⌂ controls and the board menu take you back out.

```d2 boards name="c4-youtube" root="System Context"
direction: right

classes: {
  async:  { style: { fill: "#f3e8ff"; stroke: "#9333ea"; font-color: "#581c87" } }
  client: { style: { fill: "#f3f4f6"; stroke: "#6b7280"; font-color: "#111827" } }
  data:   { style: { fill: "#ffedd5"; stroke: "#ea580c"; font-color: "#7c2d12" } }
  edge:   { style: { fill: "#dbeafe"; stroke: "#2563eb"; font-color: "#1e3a8a" } }
  svc:    { style: { fill: "#dcfce7"; stroke: "#16a34a"; font-color: "#14532d" } }
}

user: "Creator / Viewer\n[Person]" {
  class: client
  shape: person
}

sys: "YouTube\n[Software System]" {
  class: svc
  link: layers.container
}

user -> sys: "upload · browse · watch"

layers: {
  container: {
    direction: down

    user: "Creator / Viewer\n[Person]" {
      class: client
      shape: person
    }

    api: "Upload & metadata API\n[Python · FastAPI]" {
      class: svc
    }

    raw: "Raw upload store\n[S3-style object store]" {
      class: data
      shape: cylinder
    }

    queue: "Transcode task queue\n[Queue]" {
      class: async
      shape: queue
    }

    pipeline: "Transcoding pipeline\n[Python workers]" {
      class: svc
      link: _.layers.code
    }

    renditions: "Rendition store\n[S3-style object store]" {
      class: data
      shape: cylinder
    }

    meta: "Video metadata DB\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    cdn: "CDN\n[CDN]" {
      class: edge
    }

    api -> raw: "mint resumable presigned uploads"
    api -> meta: "video state · watch metadata"
    raw -> queue: "upload-complete event"
    queue -> pipeline: "deliver transcode work"
    pipeline -> raw: "read original segments"
    pipeline -> renditions: "write renditions + manifests"
    pipeline -> meta: "flip state → live"
    cdn -> renditions: "fill on miss"
    user -> raw: "chunked presigned PUT (direct)"
    user -> cdn: "manifests + segments (adaptive playback)"
  }

  code: {
    direction: down

    pipeline: "Transcoding pipeline\n[Python workers]" {
      class: svc

      dag_orchestrator: "DagOrchestrator" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/06-youtube/pipeline/dag_orchestrator.py"
      }
      segment_transcoder: "SegmentTranscoder" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/06-youtube/pipeline/segment_transcoder.py"
      }
      manifest_assembler: "ManifestAssembler" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/06-youtube/pipeline/manifest_assembler.py"
      }
    }

    queue: "Transcode task queue\n[Queue]" {
      class: async
      shape: queue
    }

    raw: "Raw upload store\n[S3-style object store]" {
      class: data
      shape: cylinder
    }

    renditions: "Rendition store\n[S3-style object store]" {
      class: data
      shape: cylinder
    }

    meta: "Video metadata DB\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    pipeline.dag_orchestrator -> pipeline.segment_transcoder: "schedule segment×rendition tasks"
    pipeline.dag_orchestrator -> pipeline.manifest_assembler: "all done → assemble"
    raw -> queue: "upload-complete event"
    queue -> pipeline: "deliver transcode work"
    pipeline -> raw: "read original segments"
    pipeline.segment_transcoder -> renditions: "content-addressed writes"
    pipeline.manifest_assembler -> meta: "video → live"
  }
}
```

### 🛠️ Hands-on: run this design

A **runnable implementation** of the transcoding pipeline lives at `_proof-of-concepts/07-case-studies/06-youtube/` in the book's repository. Its three classes (`DagOrchestrator`, `SegmentTranscoder`, `ManifestAssembler`) match the code board, and it runs over Redis. (The demo and the component reference call the final state `live` instead of `ready`.)

```bash
cd _proof-of-concepts/07-case-studies/06-youtube
./run            # build + start pipeline (8370) + Redis (8371)
./run test       # mypy --strict + smoke
./run stop
```

`./run test` exercises the DAG:

- A video with 3 segments and 3 renditions fans out to **9 tasks**, fans in to **3 manifests**, and flips to **live**.
- Processing a finished video again does nothing, because the outputs already exist at the same keys.
- Make one task fail, and the DAG stops at **8/9, still processing**. Run it again, and it transcodes *only* the missing task and goes live. You retry one task, and never redo finished work.

---

## 🧱 Component reference

<details>
<summary>12 components — what each one owns, the invariant it protects, and where it breaks</summary>

### 👤 Creator / Viewer
`Actor` · `Human · any device, any network`

One identity plays two very different roles.

- **The creator** hands the system its hardest write: a video of up to tens of GBs, uploaded from home over **hours**. Laptop lids close, Wi-Fi drops, and phones change towers.
- **The viewer** expects playback in under a second, through a train tunnel, on whatever codec their device decodes and whatever bandwidth their network offers.

With 1M uploads and 100M watches per day, viewing outnumbers creating 100:1, before you even count segments.

**Responsibilities**

- Upload originals in 5–10 MB chunks with fingerprints, **directly to the raw store**. Video bytes never pass through the API.
- Treat crashing and asking again as the normal upload loop: fetch the chunk list, skip what storage already confirmed, resume.
- Watch adaptively. The *player* is the smart party. It gets metadata from the API and everything else from the CDN, picks a rendition from the throughput it measures, and switches at segment boundaries. No server takes part in that decision.

**Where it breaks.** This actor defeats every assumption of a stable connection. Uploads get interrupted, and a viewer's bandwidth can swing by a factor of ten mid-video. The design answers with resumable chunks for uploads, and quality chosen by the client for watching.

### 🏢 YouTube
`System` · `Upload → process → serve · CDN-fronted`

**YouTube** is a video platform where *the thing you store is not the thing you serve*. It receives **one** original file and serves **hundreds** of files made from it. The transcoding pipeline between upload and playback is by far the most computationally expensive part of the design. Upload, process, serve: three stages, three scales, three bottlenecks.

**Responsibilities**

- Accept very large originals resumably, with bytes flowing **directly to blob storage**. The API coordinates and stays out of the byte path.
- Make the derived files. Split each original into short segments, transcode each into every (resolution × codec) version in parallel, and assemble the manifests when every piece is done.
- Serve watches from the **CDN**, not the origin. The edge caches manifests and segments, and the player chooses quality.

The decisive fact is the imbalance between reads and writes. 100M watches against 1M uploads per day is 100:1, and in bytes it's far worse, because one watch streams hundreds of segment files. Whatever else is true, infrastructure that never touches this system's servers must absorb the watch path.

**Where it grows.** Each plane in its own way. Uploads use the capacity of blob storage. The pipeline scales with queue depth, and runs happily on cheap interruptible machines, because its tasks are safe to run again. The watch path grows with the CDN, and the origin sees roughly one metadata request per watch session.

### ⚙️ Upload & metadata API
`Service` · `Python · FastAPI`

The **Upload & metadata API** is defined by what it *doesn't* do: video bytes never pass through it, in either direction. Sending a huge upload through app servers is the exact mistake that the Dropbox case study took apart. So this API deals only in **permissions and facts**. For an upload, it creates presigned URLs for the raw store. For a watch, it returns VideoMetadata, whose most important field is the URL of the primary manifest.

**Responsibilities**

- `POST /videos/presigned-url`: register the video (a row with status `uploading`) and return a presigned PUT per chunk. To resume, return only the chunks storage hasn't confirmed.
- `GET /videos/{videoId}`: return the metadata record, including the manifest URL once the video is live.
- Own the rows that track each video's state; never own a byte of video.

This container is stateless, so it scales out easily. It sees roughly **one metadata request per watch session**. The heavy traffic, every segment of every video, lands on the CDN.

**Where it breaks.** When someone gives it more to do. Let this API relay uploads *"for validation,"* or choose renditions *"for the client,"* and you've put compute back into the byte path and broken CDN caching. Permissions out, facts out, bytes never.

### 🪣 Raw upload store
`Object storage` · `S3-style object store`

The **Raw upload store** holds the original files exactly as uploaded, and nothing else. They're the pipeline's input, never the viewer's download. Uploaders write to it **directly**, with presigned chunked PUTs from the API. A file of tens of GBs has no business passing through an app server that adds nothing.

**Responsibilities**

- Accept 5–10 MB chunks with fingerprints, straight from the client.
- Act as the **witness** for progress. Storage events, not client claims, mark chunks as uploaded, and that's what makes resuming trustworthy.
- Emit the `upload complete` event that starts the transcode queue. Here the synchronous upload hands off to asynchronous processing.
- Keep originals after processing, so the pipeline can run again.

Keeping them is a quiet strategic decision. The original survives, so every rendition is **derived data** you can recreate at any time. When a better codec arrives, or you find a bug in a transcoder, you run the pipeline again over the back catalog. Without the originals, you'd be operating on damaged files instead.

**Where it grows.** It absorbs the flood of uploads (~1M videos/day, up to tens of GBs each), and afterward only the transcode workers read it. Capacity is the easy part, because object stores are built for exactly this.

### 📮 Transcode task queue
`Message queue` · `Queue`

The **Transcode task queue** separates two things that move at different rhythms. Uploads arrive in bursts, on the users' schedule. Transcode capacity is finite, and on ours. The queue carries the `upload complete` events that start each video's DAG, and the transcode tasks that the orchestrator fans out, hundreds per video.

**Responsibilities**

- Absorb bursts of uploads, so you never have to buy enough workers for the peak.
- Deliver work to whichever worker is free. That lets the fleet grow, shrink, and run on cheap interruptible machines.
- Provide the **autoscaling signal**: when the queue grows, the fleet grows.
- Limit retries. A video that crashes its worker will crash the retry too. Cap the attempts, and move the job to a dead-letter queue, so one bad file can't grind down the whole fleet.

The backlog *is* the health metric, but depth alone misleads. What users feel is **time-to-ready**, from upload complete to video watchable. A pipeline that's *"up"* but hours behind is down, as far as uploaders are concerned. Watch the age of the oldest unprocessed job, not just how many there are.

**Where it breaks.** Quietly. When the queue backs up, no user sees an error. Videos just stay in `processing` longer and longer. The failure is a slow drift instead of an alarm, and that's exactly why you track the age of the oldest job.

### 🛠️ Transcoding pipeline
`Worker` · `Python workers`

The **Transcoding pipeline** is the factory floor between upload and playback. It takes one original and produces the hundreds of files that watching requires. The work forms a **DAG**:

- split the original into short segments;
- transcode each segment into every (resolution × codec) version, in parallel;
- assemble the manifests when every piece is done.

Segments don't depend on each other, so the expensive middle step runs on as many workers as you can buy.

**Responsibilities**

- Expand each upload-complete event into one task per segment and rendition, and drive them all to completion.
- Read only the raw store, and write only to the rendition store, at keys that depend only on the input. Pass intermediate data through blob storage, never through worker memory.
- Retry **one task at a time**. If a task dies, discard its partial output and run it somewhere else. You have nothing shared to repair, and running it again is a safe overwrite. That's what lets the fleet run on cheap interruptible machines.
- Make the video live in the metadata DB, only after every file is confirmed.

Three classes carry that flow, and the runnable demo has the same three:

```mermaid
classDiagram
    class DagOrchestrator {
        +expand(video) list~Task~
        +on_task_done(task)
        +retry(task)
    }
    class SegmentTranscoder {
        +transcode(segment, rendition) ChunkRef
    }
    class ManifestAssembler {
        +assemble(video) Manifest
    }
    DagOrchestrator --> SegmentTranscoder : schedule segment×rendition tasks
    DagOrchestrator --> ManifestAssembler : all done → assemble
    note for DagOrchestrator "retries at task granularity ·\nre-invocation safe: outputs are\ncontent-addressed, partials discardable"
    note for ManifestAssembler "assemble() is the fan-in barrier:\nruns only when every segment×rendition\nexists · then flips video → live"
```

Each class matches a file under `_proof-of-concepts/07-case-studies/06-youtube/pipeline/`.

**Where it breaks.** On bad input: a malformed upload crashes its worker on every retry, so cap the attempts and move the job to a dead-letter queue. That's cheap, because everything here can be thrown away and recreated. And on backlog: users feel time-to-ready, and an aging queue silently eats it.

### 🧩 DagOrchestrator
`Code` · `Python`

**DagOrchestrator** holds the shape of the work. `expand(video)` turns one upload-complete event into the full task list: split, then one transcode task per segment and rendition, then assembly, which waits for all of them. `on_task_done(task)` moves the DAG forward. It starts each task the moment its dependencies are done, and calls for assembly when the last transcode reports.

**Responsibilities**

- Expand a video into its tasks, and track their state.
- Start a task only when every task that feeds it has succeeded.
- Detect dead tasks (a crashed or preempted worker) and `retry(task)`. Retry **one task**, never the whole video.

**The invariant it protects: any task is safe to run again.** The orchestrator *will* run some tasks more than once. A preempted worker may have written half its output, or all of it, and died before it reported. The orchestrator doesn't try to prevent that, and it doesn't have to. Every task reads input that never changes, and writes to a key that depends only on that input. A duplicate run ends in the same place. So the orchestrator only has to make sure each task runs *at least* once, which is much easier than exactly once.

In a real system, you'd *buy* this class (Temporal, or a scheduler like Airflow). Knowing what it must do is what the interview tests: hold the DAG, wait for dependencies, detect the dead, and retry safely.

**Where it breaks.** On videos that crash every time. Without a cap on attempts and a dead-letter queue, one malformed file grinds down the fleet. See `_proof-of-concepts/07-case-studies/06-youtube/pipeline/dag_orchestrator.py`.

### 🧩 SegmentTranscoder
`Code` · `Python`

**SegmentTranscoder** is the unit of parallel work. `transcode(segment, rendition)` converts exactly ONE source segment into exactly ONE rendition and returns a reference to the file it wrote. Hundreds of these run per video. The class is deliberately small, because independence is what makes the fan-out safe. Tasks share no state, so there's nothing to repair when one dies.

**Responsibilities**

- Read one source segment from the raw store. The input never changes.
- Transcode it to one rendition.
- Write the result at a key that depends only on the input: (video, segment, rendition), or a hash of the source segment plus the transcode settings.

**The invariant it protects: same input, same key, so running twice is harmless.** Maybe a retry raced a slow worker, or a preempted machine finished writing before it died. The second run produces an equivalent file at the same key: a harmless overwrite, or nothing at all. The whole pipeline's fault tolerance leans on that:

- the orchestrator can retry blindly;
- bookkeeping only needs to be at-least-once;
- manifests point at keys that never change;
- the fleet can run on cheap machines that get taken away often.

**Where it breaks.** On malformed input. A corrupt file, or strange codec settings, crash this class on every attempt. So the retry cap and the dead-letter decision live above it. See `_proof-of-concepts/07-case-studies/06-youtube/pipeline/segment_transcoder.py`.

### 🧩 ManifestAssembler
`Code` · `Python`

**ManifestAssembler** is the fan-in. `assemble(video)` runs only when every rendition of every segment is confirmed in the rendition store. It writes a media manifest per rendition (the segment URLs in playback order) and a primary manifest that lists the renditions. Then it records the manifest URL in VideoMetadata and flips the video to **live**. That's the single moment when the video starts to exist for viewers.

**Responsibilities**

- Enforce the **barrier**. Assembly needs *every* segment in every rendition, so it must not start while any transcode task is unfinished.
- Write the media manifests and the primary manifest to the rendition store.
- Flip `processing → live` in the metadata DB, atomically with recording the manifest URL.

**The invariant it protects: a video becomes visible once, after everything, in one place.** Suppose you assembled after *"most"* tasks. The manifest would refer to segments that don't exist yet. Players would request a missing segment and stall mid-video, and the CDN might even cache the 404. So a premature manifest breaks what viewers see, not just the pipeline.

It's Dropbox's commit rule, one stage longer. Derived data becomes visible in exactly one place, only after every piece is safely stored. Recovery stays clean too. A missing file means running one task again, never taking back something you published.

**Where it breaks.** At its own gate. The barrier is only as trustworthy as the tracking behind it. So *"complete"* must mean *"the file is confirmed in the store,"* not *"the worker said so."* See `_proof-of-concepts/07-case-studies/06-youtube/pipeline/manifest_assembler.py`.

### 🪣 Rendition store
`Object storage` · `S3-style object store`

The **Rendition store** holds the product: every transcoded segment of every video in every version, plus the manifests that index them. It's the **CDN's origin**. At watch time, its only reader is an edge location filling a cache miss.

**Responsibilities**

- Store each segment at a key that depends only on its inputs: (video, segment, rendition), or a hash of the source segment plus the transcode settings.
- Store the manifests: one per rendition with segment URLs in playback order, and the primary manifest that lists the renditions.
- Fill the CDN on a miss, and serve the videos so rarely watched that no edge caches them.

Those predictable keys make the whole pipeline's fault tolerance work. A retried task writes to the same key, so running it again is a safe overwrite. The orchestrator only needs at-least-once bookkeeping, and manifests stay valid because the keys never change.

Everything here is **derived data**. You can recreate it from the raw store at any time, so you fix a corrupt rendition by running a task again, never by repairing it.

**Where it grows.** With codecs, not resolutions. A full H.264 set costs roughly 2× its largest version, because each step down needs about half the bitrate. Adding another codec family can come close to doubling the stored bytes again. So *"just add AV1"* means more storage and processing the whole back catalog again, not changing a setting.

### 🗄️ Video metadata DB
`Relational database` · `PostgreSQL`

The **Video metadata DB** holds the facts *about* videos, while the object stores hold the bytes. It keeps the uploader, the title, the chunk list during an upload, and the list of renditions once processing lands. Above all, it keeps the video's **state**: `uploading → processing → live`. That last field controls visibility. A video exists for viewers exactly when this row says so, and only the pipeline's final step may flip it.

**Responsibilities**

- Own the state and the times it changed. Storage events flip `uploading → processing`, and the manifest assembler flips `processing → live`.
- Serve the watch path's single request to us: a lookup by `videoId` that returns metadata and the primary manifest's URL.
- Track the renditions that the assembler records.

The access pattern is kind. ~1M uploads/day is ~365M rows/year, every query looks up one `videoId`, and nothing spans videos. So the data partitions easily on `videoId`. (The model here shows a single PostgreSQL. At full scale, the lesson chooses a partitioned store for exactly this shape.)

**Where it breaks.** On the **hot row**. Partitioning by `videoId` spreads load evenly, until one video goes viral and its row hammers a single partition. Replicate it more widely, and put a distributed LRU cache in front. Metadata is only kilobytes, so caching it is cheap and nearly always right, since this design already accepts slightly old data.

### 🌍 CDN
`CDN` · `CDN`

The **CDN** is the honest answer to *"what serves the video?"* It's not the API or the rendition store. It's caches near viewers. The design resolves its extreme imbalance (100M watches against 1M uploads per day, with hundreds of segment files per watch) by *placement*. Uploads and processing land on infrastructure we run. Reads, 99%+ of all traffic, land on infrastructure whose entire job is being near users.

**Responsibilities**

- Cache **both segments and manifests** at the edge. Cache only segments, and every playback on earth still comes to the origin for its manifests. The startup path must be local too.
- Fill from the rendition store on a miss, then serve every nearby viewer from the edge.
- Serve static, shared files over plain HTTP. Nothing is computed, and nothing is specific to one viewer.

The CDN can only do this because *the server is dumb and the client is smart*. The player makes every quality decision, so every file is identical for every viewer, and therefore cacheable. Choose quality on the server, and you break caching and lose the CDN's whole benefit.

For a hot video, the edge serves the entire watch session, and the origin sees exactly one request: the metadata lookup.

**Where it breaks.** At the edges of its own economics. In the first minutes of a viral video, every location fetches from the origin at once. And rarely watched videos are never cached anywhere. Both land on the origin, which is precisely the duty it keeps.

</details>

## ⚖️ Trade-offs

This design turns on three decisions ([thinking in trade-offs](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs)). First, when to transcode:

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Pre-transcode everything** (the design used here) | Every rendition ready the instant the video is; watch path is pure static file serving; pipeline runs once per video | Full compute + storage spent on every video *including the never-watched long tail*; new-codec rollout = re-encode campaign | Watch latency is sacred and most content gets some viewership |
| **Transcode on demand / lazily** | Pay compute only for watched (video, rendition) pairs; storage holds original + hot renditions | First viewer at a quality eats transcode latency (or gets a fallback rendition); pipeline must run at *watch* time — your spikiest, least schedulable moment | Extreme long-tail catalogs where most uploads are never watched (rule of thumb framing, not from source) |
| **Hybrid: full ladder for a popular head, minimal ladder + on-demand for the tail** | Cost tracks actual watching | Popularity prediction + a promotion pipeline; two serving paths to operate | Platform scale, where the tail is the majority of bytes but a minority of watches (rule of thumb, not from source) |

Second and third, two settings inside the chosen design. How many renditions do you make?

| Axis | Small ladder (e.g. 3 renditions, 1 codec) | Big ladder (5+ resolutions × 2–3 codecs) |
| --- | --- | --- |
| Storage & transcode cost per video | ~sum of a few renditions | multiplies per codec family added |
| Bandwidth per delivered view | coarser steps → more bits than needed at many bandwidth levels | finer steps + newer codecs → fewer bits for the same quality |
| Device coverage | one codec must be universally decodable (H.264's role) | modern devices get efficient codecs; old devices keep the fallback |
| Where it wins | tail videos, cost-sensitive | head videos, where egress dwarfs storage |

And how long is each segment?

| Axis | Shorter segments (~2–4 s) | Longer segments (~6–10 s) |
| --- | --- | --- |
| Quality-switch reaction time | fast — next decision point is seconds away | sluggish — committed to a quality for longer |
| Startup latency | first playable unit arrives sooner | later |
| Request overhead & manifest size | more segments → more requests, bigger manifests | fewer, smaller |
| Compression efficiency | each segment self-contained → more keyframe overhead | better compression per byte |

The endpoints in both tables are rules of thumb, not from source. The interviewer wants to hear the *shape* of each trade. Segment length trades fast adaptation against overhead. The number of renditions trades cost per video against cost per view.

---

## 🔢 Numbers that matter

Every figure ends in a decision ([estimation discipline](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers)):

| Quantity | Value | What it decides | Source |
| --- | --- | --- | --- |
| Uploads | ~1M/day ≈ 12/s average | Metadata: ~365M rows/year → partitioned store (Cassandra by videoId) | Requirements |
| Watches | 100M/day; **100:1** watch:upload | The read path must live on the CDN, not the origin | Requirements |
| Whole-file download | 10 GB at 100 Mbps = **13+ min** | Kills download-then-play; forces segments | Worked above |
| Max video size | tens of GBs | Upload measured in hours → resumable ingest is a requirement | Requirements |
| Upload chunk size | 5–10 MB, fingerprinted | Resume granularity + integrity unit (the Dropbox pattern) | Design choice |
| Segment length | a few seconds | The adaptation + startup unit — see Trade-offs | Design choice |

**How much storage do renditions need?** (The bitrates are a rule of thumb, not from source. The method is the point.) Take 1 hour of video in H.264, at 1080p @ 5 Mbps, 720p @ 2.5, 480p @ 1.25, and 360p @ 0.75:

- **Per rendition, size = bitrate × duration.** 1080p → 5 Mbps × 3,600 s = 18,000 Mb ≈ **2.25 GB**. 720p ≈ 1.13 GB, 480p ≈ 0.56 GB, and 360p ≈ 0.34 GB.
- **All four together ≈ 4.3 GB**, roughly **2×** the largest one, because each step down needs about half the bitrate.
- **A second codec family can come close to doubling that.** (A more efficient codec such as VP9 or AV1 needs fewer bits, so it adds somewhat less.) The multiplier is **per codec, not per resolution**. That's why *"just add AV1"* means more storage *and* processing the whole back catalog again.

**One cost story explains all these settings** (the reasoning is a rule of thumb, not from source): **you pay for transcoding and storage once per video, and for bandwidth once per view.**

- **For popular videos,** a million views' worth of bytes dwarfs any one-time cost. So spend *more* on renditions and better codecs, because fewer bits per view is pure profit.
- **For videos nobody watches,** the one-time costs are the *only* costs. Every extra rendition is money burned.

It's one setting with two opposite right answers, and that's the expert summary of this design's economics.

---

## 🏭 In production

This is what it's like to operate *this kind of design*. None of it claims to describe how YouTube works inside.

**The pipeline runs behind a queue, and the backlog is the health metric.** Uploads are bursty and transcode capacity is finite, so a [job queue](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers) sits between them. It also triggers autoscaling: when the queue grows, the fleet grows. What users feel is *time-to-ready*, from upload complete to status `ready`, and the backlog silently eats it. A pipeline that's *"up"* but hours behind is down, as far as uploaders are concerned. Watch the age of the oldest unprocessed job, not just the depth. (Rule of thumb, not from source.)

**Broken videos need a dead-letter path.** Some uploads are malformed, and a worker that crashes on one will crash on the retry too. Unlimited retries let one bad file grind down the whole fleet. Cap the attempts, move the job to a dead-letter queue, mark the video failed, and tell the uploader. (That's standard queue practice, not from source.) It's cheap to give up, because a failed job's partial output is just derived data you can throw away <abbr title="[p. 466]">[i]</abbr>.

**You will process the back catalog again.** You keep originals so that renditions stay *derived* data. When a better codec arrives, or you find a transcoder bug, run the pipeline again over the back catalog as a giant batch job. DDIA calls this human fault tolerance: when input never changes and output is made from scratch, you recover from buggy code by running it again, not by repairing damage <abbr title="[pp. 451–452]">[i]</abbr>. Run such a campaign at low priority on spare capacity. Start with the most-watched videos, and maybe never reach the rest. (How to run it is a rule of thumb, not from source.)

**Hot-video days are CDN days.** A viral video concentrates load in the two thin layers that the origin still owns. One is the metadata row, which the LRU cache and extra replicas protect. The other is CDN fills, during the first minutes at each location. After that, the origin barely notices its own biggest event. That's the design working: *at peak, our infrastructure serves metadata, and the CDN serves the video.*

**Measure watching from the player's side.** Server metrics can look healthy while viewers stare at a buffering spinner. The truth lives in what the client measures: startup delay, how often playback stalls, how often quality switches, and the bitrate delivered. Build that reporting into the player. It also tells you whether more renditions or shorter segments would pay off. (Rule of thumb, not from source.) At platform scale, those reports and the view events feed analytics, where [column stores](/synapse/system-design-from-first-principles/data-foundations/analytics-and-column-stores) take over.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **"Streaming" is not chunked downloading.** The classic mistake is to serve the original file in byte ranges and call it streaming. Streaming by segments is a *different and better* design, for two reasons:

- A byte range of an arbitrary file can't necessarily play on its own.
- Byte ranges give the client nothing to adapt *with*. There are no renditions to switch between, and no manifest to choose from.

Segments are cut in advance, play independently, and exist in several qualities. Adaptive bitrate stands on that, and the pipeline provides it, not HTTP.

</div>

**Confusing upload chunks with playback segments.** They sound alike and are different things. A *chunk* is a 5–10 MB piece of the original, cut by the uploading client so it can resume. It means nothing for playback. A *segment* is a few seconds of playable video, cut by the pipeline. *"So do you stream the chunks the uploader sent?"* has exactly one right answer: no. The chunks join back into the original, and the pipeline cuts segments from that.

**Saying *"CDN"* without saying what's in it.** *"Add a CDN"* earns nothing until you name the files: *both segments and manifests*. Cache only segments, and every playback on earth still comes to your origin for its manifests. The follow-up is *"what does the origin still serve?"* Answer: CDN fills, rarely watched videos, and the metadata API.

**Putting the smarts on the server.** Some designs have the server pick the quality for each client, or transcode on the fly per viewer. That puts compute back in the byte path and breaks CDN caching, because responses for one viewer can't be shared. In adaptive bitrate, the client chooses, and every file is static and shared. *"Who decides 480p?"* The player, and nobody else.

**Treating the pipeline as a box labeled "transcoder."** Senior candidates break it down: split → parallel tasks per segment and rendition → assembly. They explain why retries are safe, and they know you'd *buy* the orchestrator. Expect this follow-up: *"a worker dies mid-transcode; walk me through recovery."* The answer is to discard the partial output and retry that one task <abbr title="[p. 466]">[i]</abbr>, not *"the job restarts."*

**Forgetting that nobody can watch the video when the upload completes.** If your answer makes the video live when the last chunk lands, you've skipped the pipeline entirely. Know the states, `uploading` → `processing` → `ready`, and *what triggers each change* (storage events, then the end of the DAG). It's Dropbox's commit rule, one stage longer.

**The leveling bar:**

- **Mid-level:** a clean API and entities, and a working design for upload and watching. Reaches multipart upload and segment-based streaming with some prompting.
- **Senior:** fast through the high level, then real depth on processing and resumable upload: the DAG, parallel transcoding, and manifests, all raised unasked.
- **Staff+:** discusses orchestration and adaptation as a peer (pipeline trade-offs, where idempotence comes from, what the client owns), and steers the conversation somewhere interesting on purpose.

---

## ✅ Check yourself

```quiz
{"prompt": "Why must the pipeline produce segments in multiple renditions, rather than one transcoded file per rendition?", "options": ["Whole files exceed blob storage object-size limits", "Adaptive bitrate switching happens at segment boundaries — the client can only change quality mid-video if each few-seconds unit exists independently at every quality", "Segments compress better than whole files", "Manifests cannot reference whole files"], "answer": "Adaptive bitrate switching happens at segment boundaries — the client can only change quality mid-video if each few-seconds unit exists independently at every quality"}
```

```quiz
{"prompt": "A spot instance running the seg-042 → 720p/VP9 transcode task is preempted; the orchestrator later runs the task again, and it turns out the first run had actually finished writing its output before dying. Why is this harmless in a well-designed pipeline?", "options": ["The orchestrator's exactly-once delivery guarantees prevent the second run", "Transcode outputs are versioned, and the newest version wins", "The task's output key is a pure function of its inputs, so the re-run regenerates a byte-identical artifact at the same location — batch tasks read immutable input and build output from scratch, making re-execution a safe overwrite or no-op", "VP9 transcodes are deterministic, so S3 deduplicates the object automatically"], "answer": "The task's output key is a pure function of its inputs, so the re-run regenerates a byte-identical artifact at the same location — batch tasks read immutable input and build output from scratch, making re-execution a safe overwrite or no-op"}
```

```quiz
{"prompt": "During playback, the viewer's bandwidth drops sharply. In adaptive bitrate streaming, which component detects this and what does it do?", "options": ["The Video Service detects slow responses and transcodes a lower-quality stream on the fly", "The CDN measures the connection and pushes smaller segments", "The player (client) measures its own segment-download throughput and requests subsequent segments from a lower-bitrate rendition listed in the manifest", "The metadata DB flags the session and downgrades the manifest URL"], "answer": "The player (client) measures its own segment-download throughput and requests subsequent segments from a lower-bitrate rendition listed in the manifest"}
```

```quiz
{"prompt": "The system sees 1M uploads and 100M watches per day. Which statement best describes how the design absorbs that asymmetry?", "options": ["Read replicas of the metadata DB serve the video bytes for watches", "Watches are batched and served hourly to smooth the load", "The upload and processing load lands on infrastructure we run, while nearly all watch traffic — manifests and segments — is served by CDN edges, so the origin sees roughly one metadata request per watch session", "The transcoding fleet is scaled to 100× the upload rate to keep up with watches"], "answer": "The upload and processing load lands on infrastructure we run, while nearly all watch traffic — manifests and segments — is served by CDN edges, so the origin sees roughly one metadata request per watch session"}
```

<details>
<summary><strong>Q:</strong> The manifest-assembly step is not allowed to start until every transcode task in the fan-out has succeeded. Name the batch-processing concept this implements, and explain what could go wrong if assembly ran after "most" tasks finished.</summary>

**A:** It's the workflow scheduler's dependency rule for a DAG: a job runs only when all the jobs that produce its inputs have succeeded <abbr title="[pp. 464–465]">[i]</abbr>. Assembly is the fan-in, and its inputs are *every* segment in every rendition.

Run it early, and the manifests refer to segments that don't exist yet, or never will if a task ends in the dead-letter queue. The manifest URL is what makes the video `ready`, so a premature manifest breaks what viewers see:

1. Players fetch the manifest from the CDN.
2. They request the missing segment.
3. They buffer or fail mid-video, and the CDN might even cache the 404.

This gate is the equivalent of Dropbox's commit rule. Derived data becomes visible in one place, only after every piece is safely stored. Recovery stays clean, because a missing file means running one idempotent task again, and nothing published has to be taken back <abbr title="[p. 466]">[i]</abbr>.

</details>

<details>
<summary><strong>Q:</strong> Your platform's uploads are 90% long-tail videos that will never exceed a handful of views. Argue the case for and against keeping the pre-transcode-everything design, using the cost structure of the pipeline.</summary>

**A:** Start with the costs. You pay for transcoding and rendition storage once per video, and for bandwidth once per view. (This is rule-of-thumb reasoning, using the method from this lesson's Numbers section.)

**For keeping it:**

- It's simple to operate: one pipeline, one serving path, and every video behaves the same.
- Every video starts fast, including the unknown one that suddenly goes viral. Nothing transcodes while someone waits.
- All the renditions together cost only ~2× the largest one, so the extra storage may cost less than building a second path.

**Against:**

- For that 90%, the one-time costs are the *only* costs. Every rendition beyond the minimum is money burned, repeated for most of 1M uploads a day.

**The hybrid follows the costs.** Give rarely watched videos one or two renditions that every device can play. Promote a video to the full set when early views arrive. In exchange, you build a promotion pipeline, and a rising video offers fewer qualities for a while.

The senior point is that neither extreme is "right." It depends on how your catalog's views are distributed, so say which case dominates *your* platform before you choose.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [YouTube — transcoding DAG](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/07-case-studies/06-youtube)
turns an upload into a graph of transcode jobs with dependencies and retries, then assembles the manifests. It's
the pipeline that turns one file into an adaptive set of versions. From
`_proof-of-concepts/07-case-studies/06-youtube/`, run `./run`.

**Study real implementations.**

- [FFmpeg](https://github.com/FFmpeg/FFmpeg) — the tool most often behind the transcode step: codecs,
  bitrate ladders and segmenting into HLS/DASH, the two common streaming formats.
- [hls.js](https://github.com/video-dev/hls.js) — the client side of adaptive streaming: how a player
  switches renditions from a manifest, which is why you produce the ladder at all.
- [MinIO](https://github.com/minio/minio) — the object store the segments and manifests are served
  from (behind a CDN); the durable tier of the pipeline.

---

## 📚 Sources

- `DDIA2 ch. 11 pp. 451–453 (batch fundamentals)` — batch jobs read read-only input and generate output from scratch [p. 451]; human fault tolerance — recover from buggy code by rolling back and rerunning, the principle behind re-encode campaigns [pp. 451–452].
- `DDIA2 ch. 11 pp. 461–466 (orchestration, workflows, faults)` — job orchestrators as distributed schedulers (task executors, resource managers, scheduling heuristics) [pp. 461–464]; workflows as DAGs of jobs with data handed off through durable storage, consumers gated on producers' success [pp. 464–465]; spot/preemptible instances and batch's preemption tolerance [p. 465]; task-granularity fault handling — discard partial output, reschedule elsewhere; independent tasks retried without rerunning the job [p. 466].
- `DDIA2 ch. 11 p. 467 (safe re-invocation)` — statelessness/immutability as what makes re-running mappers and reducers safe on failure, the principle behind idempotent transcode tasks.
- Flagged inline: bitrate-ladder figures, segment-length endpoints, on-demand/hybrid transcoding economics, spot-fleet framing, DLQ hygiene, campaign prioritization, QoE telemetry, and the chunk-fingerprints-as-integrity framing as rules of thumb, not from source.
