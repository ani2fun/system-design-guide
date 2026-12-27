---
title: "Design Google Docs"
summary: "The collaborative-editing canonical: why last-write-wins destroys text, how Operational Transformation and CRDTs make concurrent edits converge, and how to route, persist, and compact a document that is really a log of operations."
essential: true
---

# 📝 Design Google Docs

> **Prerequisites:** [Design WhatsApp](/synapse/system-design-from-first-principles/case-studies/whatsapp), [Design Dropbox](/synapse/system-design-from-first-principles/case-studies/dropbox) | **You'll be able to:** explain why last-write-wins destroys a shared document and walk the OT transform that saves it, with the server as the ordering authority; route every editor of a document to the same stateful server with consistent hashing and defend that choice against the pub/sub reflex; treat the document as a fold over an operation log — and use snapshots/compaction so a cold load doesn't replay years of keystrokes.

---

## 🤷 Why Bother?

Every case study so far had one mercy: the data was easy, and the hard part was around it. Dropbox moved big files that never changed. WhatsApp delivered small messages that never changed. The ad-click aggregator counted events that never changed.

Here, two people hold the *same changing value*, a string of text, and edit it at the same time, hundreds of times a minute. Each expects to see their own keystroke instantly and everyone else's in a blink. The hard problem isn't throughput, storage, or fan-out. It's **the data itself**. What does it even mean for two simultaneous edits to one sentence to both *"win"*?

DDIA has a precise home for this. A collaborative editor is **multi-leader replication** dressed up as a product. Each open browser tab is a replica that accepts writes locally, because your keystroke appears before any server hears about it, and it sends changes to everyone else afterward.

Even without an offline mode, applying edits without waiting for the server makes it multi-leader <abbr title="[DDIA2 pp. 220–221]">[i]</abbr>. And multi-leader's defining problem is concurrent writes that **conflict** and must be resolved <abbr title="[p. 222]">[i]</abbr>. In this case study, that problem is the entire product.

**The brief:** a collaborative document editor in the browser, like Google Docs. We assume a simple text editor. Complex document structure, sharing permissions, and full history are out of scope, though history will come almost for free.

**Functional requirements:**

1. Users can create new documents.
2. Several users can edit the same document at the same time.
3. Users see each other's changes in real time.
4. Users see each other's cursors, and who else is there.

**Non-functional requirements, with numbers:**

1. **Convergence**: everyone's copy ends up the same (eventually consistent).
2. **Latency**: updates appear in **< 100 ms**.
3. **Scale**: millions of concurrent users across **billions of documents**.
4. **A cap on editors**: no more than **100 people editing one document at once**.
5. **Durability**: documents survive server restarts.

Requirement 4 deserves a pause ([non-functional requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements)). This constraint makes the job *easier*, and saying so is a good sign.

With a hundred editors at most, no document ever needs more than one server. The scale problem is *many documents*, not *one enormous one*. The real product makes the same call. Past a threshold, new arrivals can only read. A product decision quietly reveals an architectural one.

---

## 💡 Intuition first

Here are two naive designs, and how each one destroys the product.

**Naive design #1: lock the document.** This is the oldest answer to [concurrent changes](/synapse/system-design-from-first-principles/patterns/dealing-with-contention). User A takes a lock, and everyone else waits or reads until A is done. It's *correct*, because without concurrency there are no conflicts. It's also exactly the product we were asked not to build. It turns a shared document into an email attachment with extra steps.

Locking each paragraph fails more slowly, but it still fails. Real collaborators work on the same sentence. Taking and releasing locks slows every keystroke. A crashed browser freezes its paragraph until a timeout guesses. Locks remove the problem by removing the requirement.

**Naive design #2: send the whole document, and the last write wins.** Every client keeps its own copy, and after each edit sends the full document to a server that stores the latest version. That's **last write wins (LWW)**. DDIA is blunt about it. When two people write the same record concurrently, the system keeps one write, in effect at random, and **silently discards** the others <abbr title="[DDIA2 p. 224]">[i]</abbr>.

Walk through an example. The document reads `Hello!`. User A changes it to `Hello, world!`. At the same moment, User B deletes the `!`, leaving `Hello`.

Whichever upload arrives second *wins entirely*. The other person's work isn't merged or flagged.

It's gone. It's also wasteful, with hundreds of KB per keystroke, but the lost work is what disqualifies it. Timestamps don't help. When clocks disagree, LWW can discard the write that was really later <abbr title="[DDIA2 pp. 224–225]">[i]</abbr>.

**The half-fix that names the real problem.** Send *edits* instead of documents. A sends `INSERT(5, ", world")`, and B sends `DELETE(6)`. (Count characters from 1. An insert goes in *after* the position it names.) The messages are tiny, and both edits are represented. But run them. If A's insert applies first, B's `DELETE(6)`, which *meant* "delete the `!`," now hits the comma and produces `Hello world!`.

B wrote that edit for a document that no longer exists when it applies. Every operation is **contextual**: its positions make sense only for the version its author was looking at. It's like telling someone "it's the third house on the left" after two new houses have gone up.

In DDIA's vocabulary, A's and B's edits are **concurrent**, because neither knew about the other <abbr title="[DDIA2 p. 222]">[i]</abbr>. Something must resolve them so that neither edit is lost, and every copy ends with the same text. Doing that mechanically and provably is deep dive 1.

---

## ⚙️ How it works

### 🧱 Core entities

- **Document** — what users think they're editing. Really, it's *derived state*: the result of applying a sequence of operations in order. Its metadata (title, owner, access) lives separately from its content.
- **Operation (edit)** — the unit of change: `INSERT(position, text)` or `DELETE(position)`. It carries the author and the **revision** it was written against. Operations are the system's real writes, and the text falls out of them.
- **Revision / version** — a number per document that goes up by one each time the server accepts an operation. Revision *N* means *"the state after the first N operations."* It's the coordinate system that makes everything below possible.
- **Cursor / presence** — where each connected editor is. This is *not* document data. It lives in the server's memory and disappears with the connection.

### 🔌 The API: an ops protocol over WebSocket

Creating a document is ordinary REST ([API design](/synapse/system-design-from-first-principles/foundations/api-design)): `POST /docs` creates the document and its metadata row. The interesting part is the editing session. Messages are frequent, flow both ways, and the server must be able to push. So we use a WebSocket, for the same reasons as [WhatsApp](/synapse/system-design-from-first-principles/case-studies/whatsapp) ([networking essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials)). With WebSockets, you define *messages*, not endpoints:

```
client → server:
  OPEN     {docId}                          — join session
  OP       {docId, baseRev, op}             — an edit, authored against baseRev
  CURSOR   {docId, position}                — presence update

server → client:
  SNAPSHOT {docId, rev, ops|text}           — initial state on join
  ACK      {opId, rev}                      — your op is durable, assigned rev
  OP       {rev, op'}                       — someone else's op (already transformed)
  PRESENCE {editors: [{user, cursor}...]}   — who's here, where
```

The field that carries the design is `baseRev`. Every operation declares *which version of the document it was written against*. With that, the server can tell two cases apart:

- *Written against the latest version:* it's sequential, so apply it as it is.
- *Written against an older version:* it's concurrent with operations its author hadn't seen, so transform it first.

It's DDIA's happens-before relation <abbr title="[DDIA2 p. 238]">[i]</abbr>, turned into a field in a message.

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
editors: "Editors of doc D\n(browser tabs: local replica,\nlocal echo + client-side OT)" {class: client}
entry: "Entry\nHTTP connect → redirect to\nring owner → WS upgrade" {class: edge}
crud: "Document CRUD service\n(stateless REST)" {class: svc}
docsvc: "Document Service fleet\nconsistent hash ring: doc D → one server\nholds live doc state · transforms ops\nbroadcasts · presence in memory" {class: svc}
zk: "ZooKeeper\nring membership" {class: async}
opsdb: "Cassandra — Document Ops DB\nappend-only ops,\npartitioned by documentId" {class: data}
meta: "Postgres — Document Metadata\ntitle, owner, documentVersionId" {class: data}
editors -> entry: "connect(docId)"
entry -> docsvc: "route to owner of hash(docId)"
editors <-> docsvc: "WebSocket:\nops · acks · cursors"
docsvc -> zk: "watch ring changes"
docsvc -> opsdb: "append op, ack after\ndurable write"
docsvc -> meta: "flip versionId\non compaction" {style.stroke-dash: 3}
editors -> crud: "POST /docs"
crud -> meta: "metadata row"
```

Walk one keystroke through it:

1. You type a character. Your tab applies it **locally and immediately**, within the 16 ms that a smooth 60 Hz display allows, with no trip to the server <abbr title="[DDIA2 p. 221]">[i]</abbr>.
2. Your tab sends `OP {baseRev, op}` over the socket to the *one* Document Service server that owns this document. (Deep dive 2 explains why exactly one.)
3. The server transforms the operation against anything concurrent it already accepted (deep dive 1) and gives it the next revision number.
4. It appends the operation to a log in Cassandra, partitioned by `documentId`. Append-only writes suit that kind of [storage engine](/synapse/system-design-from-first-principles/data-foundations/storage-engines) very well.
5. Only after the durable write does it acknowledge you and broadcast the transformed operation to every other editor.
6. Their clients transform it against their own unacknowledged edits, then apply it. Everyone converges.

Cursors use the same socket but skip the database. The server keeps them in memory, broadcasts changes, and clears yours when you disconnect.

**Notice what the database is *not* doing.** It never stores *"the text"* as its main record. It stores the operations. The document is a **fold over the log**: you get the text by applying the operations one by one, as you get a bank balance by adding up transactions. That's event sourcing, from the [data models](/synapse/system-design-from-first-principles/data-foundations/data-models) lesson. Events are the source of truth, and current state is a view you can compute again <abbr title="[DDIA2 ch. 3 pp. 102–104]">[i]</abbr>. It pays off in deep dive 3.

---

## 🤿 Deep dives

### 🔀 1. Making concurrent edits converge — OT, CRDTs, and the death of last-write-wins

First, pin down the goal. A text editor can't accept LWW's bargain, where one concurrent edit is kept and the others vanish <abbr title="[DDIA2 p. 224]">[i]</abbr>. In a document, *every keystroke is a write*, and people notice every loss.

We need **automatic conflict resolution** with a clear promise: any two copies that have seen the same operations are identical, whatever order the operations arrived in. DDIA calls this **strong eventual consistency** <abbr title="[p. 226]">[i]</abbr>.

For text, a good merge must also keep *all* insertions and deletions, and put inserts at the same spot in a consistent order <abbr title="[pp. 226–227]">[i]</abbr>. Two families of algorithms do this, with opposite philosophies <abbr title="[p. 227]">[i]</abbr>.

**Operational Transformation (OT): fix the operations.** OT keeps operations in their natural form, inserts and deletes by position. It *rewrites the positions* to account for concurrent operations that applied first <abbr title="[DDIA2 pp. 227–228]">[i]</abbr>.

Take our broken example. The server has applied A's `INSERT(5, ", world")`. B's `DELETE(6)` arrives, and its `baseRev` names the version before A's insert, so the server knows it's concurrent.

A's insert added 7 characters after position 5, so everything after that moved right by 7. The server therefore turns `DELETE(6)` into `DELETE(13)`, which hits the `!` that B meant. Both edits survive, and the result is `Hello, world`.

The transformation is mechanical: a function `transform(opB, opA)` that handles each pairing of insert and delete. Those cases are famously easy to get wrong.

Watch the exchange, including what would happen without it:

```mermaid
sequenceDiagram
    participant A as User A ("Hello!")
    participant S as Doc server (rev 41)
    participant B as User B ("Hello!")
    A->>A: local echo: INSERT(5, ", world") → "Hello, world!"
    B->>B: local echo: DELETE(6) → "Hello" (the "!")
    A->>S: OP INSERT(5, ", world") baseRev 41
    S->>S: sequential → apply as-is, rev 42
    S-->>A: ACK rev 42
    S->>B: broadcast INSERT(5, ", world")
    B->>B: transform vs pending local op, apply
    B->>S: OP DELETE(6) baseRev 41
    alt without transformation
        S->>S: apply DELETE(6) verbatim → "Hello world!"
        Note over S: comma deleted, "!" survives — B's intent destroyed
    else with OT
        S->>S: concurrent (baseRev 41 < 42) → transform to DELETE(13)
        S->>S: apply → "Hello, world", rev 43
        S-->>B: ACK rev 43
        S->>A: broadcast DELETE(13)
        Note over A,B: both replicas read "Hello, world" — converged
    end
```

Two facts about OT matter more than the position arithmetic:

- **The server decides the order.** Transformation only makes sense relative to *one agreed sequence of operations*. So every operation on a document must pass through a single point that sets the order and assigns revisions. Deep dive 2 must preserve that at scale. It's also OT's ceiling, and our 100-editor cap fits comfortably under it.
- **The client transforms too.** Your tab applies your keystrokes before the server confirms them. If someone else's operation arrives while yours are on the way, your tab must transform it against your pending ones. The server and the client see the same operations in different orders. OT guarantees that both end up the same.

**CRDTs: fix the data.** Conflict-free Replicated Data Types take the opposite road. They make operations **work in any order**, with no transformation and no central sequencer <abbr title="[DDIA2 pp. 227–228]">[i]</abbr>.

The trick for text is to stop identifying characters by position, because positions shift, and shifting is what broke. Give every character a **unique ID that never changes**, and describe each insert by its neighbors' IDs. If two people insert at the same spot, order the characters by ID, so every copy sorts them the same way <abbr title="[p. 228]">[i]</abbr>.

Here's a useful picture. Think of positions as *decimal numbers*. To insert between 4 and 5, use 4.6. There's always room, and a position never changes once assigned.

The picture is good for an interview. DDIA's version with IDs is the more accurate one, because a real implementation must break ties and limit how long the identifiers grow.

Deletes follow the same rule. A deleted character isn't removed. It's marked with a **tombstone**: hidden from view but kept, so an operation that refers to it still makes sense.

**The price is built in.** IDs per character and tombstones mean the data **only grows**. A heavily edited document carries its whole graveyard, and processing it costs more than OT's plain arrays. **The payoff is just as built in.** Without a transform step or an agreed order, you need **no central server**. Copies can sync directly with each other, work offline for hours, and merge when they reconnect. As long as every update eventually reaches every copy, they converge <abbr title="[DDIA2 p. 228]">[i]</abbr>.

**Who uses which?** OT is the classic engine for real-time text with a central server, and Google Docs uses it. ShareDB does too, for JSON. CRDTs power Automerge and Yjs, and appear inside Redis Enterprise, Riak, and Azure Cosmos DB <abbr title="[DDIA2 p. 228]">[i]</abbr>. The rule for choosing follows from how they work:

- **If you already have a server in the middle and a limited number of editors, OT is cheaper.** The state is compact, there are no tombstones, and your server becomes the sequencer.
- **If you need direct syncing between devices, unlimited collaborators, or long offline periods, CRDTs win.** They work without a center.

Figma is a well-known example of a practical design inspired by CRDTs that cuts corners because it does have a server.

**Going deeper: offline editing.** An OT client that was offline for an hour returns with a long queue of operations, written against a very old revision. You can transform them in principle, but it gets harder to do correctly as the versions drift apart. So offline-first apps usually choose CRDTs. DDIA describes three ideas here <abbr title="[DDIA2 pp. 221–222]">[i]</abbr>:

- **Sync engines** are libraries that capture, queue, and merge changes. (Firestore, Realm, and Ditto are examples, along with the open-source PouchDB/CouchDB, Automerge, and Yjs.)
- *Offline-first* apps let you edit without a connection.
- *Local-first* software keeps working even if the vendor's servers disappear. Git shows that the idea is sound.

This is still an active frontier, not settled practice. Our design, like the real product, stays centralized and treats offline as a short disconnection.

### 🧲 2. Scaling stateful document sessions — every editor of doc X reaches the same server

Deep dive 1 left a debt. OT needs one agreed order per document, so all 100 possible editors of document D must talk to *the same server*. A single server does this trivially for a few thousand users. Millions of connections need a fleet, and a fleet raises a question: **who owns which document?**

[WhatsApp](/synapse/system-design-from-first-principles/case-studies/whatsapp) climbed a ladder for a similar problem, but be precise about what carries over. WhatsApp chose Redis pub/sub, where the *subscription* is the registry and any server can publish toward the recipient's socket. That worked because WhatsApp only needed **delivery**. The durable Inbox guaranteed correctness, so routing could be loose.

Here, pub/sub is *not enough*. We don't just need to find the other editors. We need **every operation on a document to pass through one point that transforms and orders it**. The requirement isn't delivery.

It's *authority over the order*. So we choose WhatsApp's rung 3, [**consistent hashing**](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing), and this time it's the right rung, not the runner-up.

Here's how it works:

1. Every Document Service server joins a consistent-hash ring. [ZooKeeper](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination) keeps the list of members.
2. `hash(documentId)` decides each document's single owner.
3. A client connects over HTTP to any server and names the document. If that server isn't the owner, it redirects the client to the one that is.
4. The client connects there and upgrades to a WebSocket.
5. The owner loads the document's operations from Cassandra if it needs to. It keeps the live state and the revision counter in memory.

From then on, every operation, transform, acknowledgment, broadcast, and cursor for that document happens inside one process. Sending an update to 100 editors is a simple loop over local sockets, not a distributed system.

**Changing the ring is the sore spot.** Consistent hashing beats `hash mod N` because a change moves only a small share of the keys. But *"small"* isn't *"free."* **Adding or removing a server means moving live state.** The affected documents' connections drop and reconnect to the new owner. That server loads their state from the log. And in the middle of the change, both old and new owners may see traffic.

A crash is the same event, without the courtesy of a schedule. Clients notice the dead socket, repeat the connect-and-redirect steps, and continue from the last acknowledged revision. That's why the protocol carries `baseRev`, and why clients keep unacknowledged operations. Reconnecting then means catching up, not losing data. Solid reconnect logic is the price of admission for stateful routing.

**Presence rides on all this for free.** A cursor position matters only while its socket lives. So the owner keeps a small map per document in memory and broadcasts changes over the same sockets. New joiners get the current map, and people who leave are removed. There's no database row anywhere: the connection *is* the registry. That was WhatsApp's closing insight, applied to an easier problem, because everyone is already on one server.

### 🪵 3. Persistence and history — the op log as the source of truth

What do you write to disk, and what *is* the document once everyone has left? The answer is the idea from the start: **state = fold(ops)**. The log in Cassandra is append-only, partitioned by `documentId`, and ordered within each partition. It's the system of record. The readable text is a view that you compute by replaying it.

This is event sourcing dressed as an editor, and every promise from the [data models](/synapse/system-design-from-first-principles/data-foundations/data-models) lesson shows up <abbr title="[DDIA2 ch. 3 pp. 102–105]">[i]</abbr>:

- Writing is a cheap append that absorbs bursts of typing.
- An acknowledgment means *"your operation is safely in the log,"* because the server sends it only after the write.
- You can compute the text again at any time.
- Every reader must apply operations **in the same order** <abbr title="[p. 105]">[i]</abbr>, and the OT server already enforces exactly that. Deep dive 1 and this one are the same decision, seen from two sides.

**The gift is that history is free.** The log *is* the document's biography. *"The document as of revision 41,000"* is just a shorter fold.

**The curse is that the log only grows.** Here's the arithmetic (rule of thumb, not from source; the shape matters more than the numbers). A fluent typist produces ~5 characters per second. With one operation per keystroke at ~50–100 bytes, an hour of writing appends ~18,000 operations, or **1–2 MB of log for perhaps 20 KB of final text**. A document edited daily for 4 months holds hundreds of thousands of operations. Opening it means fetching and applying *every one* before you show the first character. Active documents live in the server's memory too, so an endless log becomes a memory problem as well.

**The fix is the same as in every event-sourced system: snapshots and compaction.** From time to time, collapse the first part of the log into a single equivalent state (in the extreme, one big `INSERT`). A document that nobody has open then loads from *the latest snapshot plus a short tail of operations*, instead of its complete works. It's like a "previously on" recap instead of rewatching every season.

The subtle part is doing this without corrupting a document that someone is editing. There are two workable places to do it:

- **A separate Compaction Service** looks for large documents that nobody has open. It folds their operations, writes the result under a new `documentVersionId`, and asks the Document Service to *flip* the pointer in the metadata database. The flip goes through the Document Service so it can't race a live session. Cassandra guarantees atomicity only within limits, so the pointer swap is the one atomic step.
- **The Document Service compacts its own documents** when the last editor leaves. It already holds the operations in memory, and nobody is editing. So it folds them, writes the result under a new version ID, flips the pointer, and forgets. This is simpler. The risk is that the work steals CPU from other live documents, so run it in a low-priority process.

**Version history falls out as a byproduct.** Compaction as described *throws away* the fine-grained history. To keep it, change one policy: don't delete the old `documentVersionId`s and their snapshots. Each one becomes a restore point. *"Version history"* is the list of snapshots you kept, and *"restore"* is a flip plus a new operation on top. The log made history *possible*, and compaction makes it *cheap enough to keep*. (How often to keep one is a product decision.)

Here is the whole design as a **walkthrough**, in three boards rather than one picture: the system in
context, its containers, and the code level inside the document server. Click any box with a link badge to go
down a level. The ◀ ▶ ⌂ controls and the board menu take you back out.

```d2 boards name="c4-google-docs" root="System Context"
direction: right

classes: {
  client: { style: { fill: "#f3f4f6"; stroke: "#6b7280"; font-color: "#111827" } }
  data:   { style: { fill: "#ffedd5"; stroke: "#ea580c"; font-color: "#7c2d12" } }
  edge:   { style: { fill: "#dbeafe"; stroke: "#2563eb"; font-color: "#1e3a8a" } }
  svc:    { style: { fill: "#dcfce7"; stroke: "#16a34a"; font-color: "#14532d" } }
}

editor: "Editor\n[Person]" {
  class: client
  shape: person
}

sys: "Google Docs\n[Software System]" {
  class: svc
  link: layers.container
}

editor -> sys: "WebSocket: ops in, transformed ops + presence out"

layers: {
  container: {
    direction: down

    editor: "Editor\n[Person]" {
      class: client
      shape: person
    }

    gw: "Connection gateway\n[WebSocket gateway]" {
      class: edge
    }

    doc_server: "Document server\n[Python · WebSockets]" {
      class: svc
      link: _.layers.code
    }

    op_log: "Operation log\n[Log store]" {
      class: data
      shape: cylinder
    }

    snapshots: "Snapshot store\n[Object store]" {
      class: data
      shape: cylinder
    }

    meta: "Doc metadata DB\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    gw -> doc_server: "ops routed by doc id (consistent hash)"
    doc_server -> op_log: "append canonical ops"
    doc_server -> snapshots: "periodic snapshot · cold-load read"
    doc_server -> meta: "ACL check · snapshot pointer"
  }

  code: {
    direction: down

    doc_server: "Document server\n[Python · WebSockets]" {
      class: svc

      ot_engine: "OtEngine" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/11-google-docs/domain/ot_engine.py"
      }
      session_manager: "SessionManager" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/11-google-docs/domain/session_manager.py"
      }
      snapshotter: "Snapshotter" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/11-google-docs/domain/snapshotter.py"
      }
    }

    gw: "Connection gateway\n[WebSocket gateway]" {
      class: edge
    }

    op_log: "Operation log\n[Log store]" {
      class: data
      shape: cylinder
    }

    snapshots: "Snapshot store\n[Object store]" {
      class: data
      shape: cylinder
    }

    doc_server.ot_engine -> doc_server.session_manager: "broadcast transformed ops"
    doc_server.snapshotter -> doc_server.ot_engine: "reads the canonical sequence"
    gw -> doc_server: "ops routed by doc id (consistent hash)"
    doc_server.ot_engine -> op_log: "append"
    doc_server.snapshotter -> snapshots: "write snapshot"
  }
}
```

### 🛠️ Hands-on: run this design

A **runnable implementation** lives at `_proof-of-concepts/07-case-studies/11-google-docs/` in the book's repository. It has an `OtEngine`, a `SessionManager`, and a `Snapshotter` in pure Python, matching the code board, behind a `DocumentServer`.

```bash
cd _proof-of-concepts/07-case-studies/11-google-docs
./run            # the convergence + snapshot demonstration
./run test       # mypy --strict + OT tests + demo
```

`./run test` proves the hard part, the data itself:

- Two editors insert at position 0 from the same version. Both edits survive in one agreed order (`"" → "AB"`), because the second is *transformed* against the first.
- Two people delete the same character at once. It's deleted only once, because the second delete becomes a **noop** (an operation that does nothing).
- Folding the log into a snapshot lets a document load from the checkpoint, rather than replaying from operation #1.

---

## 🧱 Component reference

<details>
<summary>10 components — what each one owns, the invariant it protects, and where it breaks</summary>

### 👤 Editor
`Actor` · `Human · browser tab · WebSocket`

The **Editor** is one of up to ~100 people typing in the same document, and their browser tab is no mere display. It holds a **local copy** of the document and applies every keystroke immediately, *before* the server confirms anything. So the tab takes part in the convergence algorithm: it runs OT too.

**Responsibilities**

- Apply each keystroke locally and instantly, then send `OP {docId, baseRev, op}` over the WebSocket. `baseRev` says which version the edit was written against.
- Transform incoming operations against its own unacknowledged ones before applying them. The server and the client see different orders, and OT makes both end up the same.
- After a crash or a ring change, reconnect, catch up from the last acknowledged revision, and send the unacknowledged operations again.
- Send cursor positions as presence messages, and never expect them to be stored.

The habit that carries everything is honesty about context. Every operation says what its author was looking at. Without `baseRev`, the server couldn't tell sequential edits from concurrent ones.

**Where it breaks.** On long offline periods. An editor who returns after an hour brings a queue written against a very old revision. OT can transform it in principle, but that gets harder to do correctly as versions drift apart. This design treats offline as a short disconnection. True offline-first is CRDT territory.

### 🏢 Google Docs
`System` · `Operational Transformation · event-sourced op log`

**Google Docs** is a collaborative editor, and its hard problem isn't scale. It's the **data itself**. Every keystroke is a write, and people notice every loss. Last-write-wins silently discards one of two concurrent writes, so it's out immediately. The system promises strong eventual consistency: any two copies that have seen the same operations are identical, and no keystroke is lost.

**Responsibilities**

- Make concurrent edits converge with **Operational Transformation**. The server rewrites each incoming operation against the concurrent ones its author hadn't seen.
- Send every editor of document X to the **same document server**, because OT needs one agreed order.
- Store **operations, not text**. The document is a fold over an append-only log, and the text is derived.
- Keep loading fast by folding the log into snapshots. Keep the old ones, and version history is nearly free.
- Broadcast presence (cursors, who's here) over the same sockets, entirely in memory.

**Where it grows.** With the *number of documents* (billions), not the load on each one. The cap of ≤100 editors limits each session, so size the fleet by connections. The celebrity problem here is the hot document. The cap itself is the answer, and people who arrive late can only read.

### 🚪 Connection gateway
`API gateway` · `WebSocket gateway`

The **Connection gateway** answers the question this architecture lives or dies on: which server does an editor's socket land on? *"Any healthy one"* is exactly wrong. OT needs every operation on a document to pass through **one point that transforms and orders it**, so every editor of document X must reach the *same* server. The gateway routes by a **consistent hash of the document ID**: `hash(docId)` names the single owner.

**Responsibilities**

- Accept an editor's first HTTP request, find the owner of `hash(docId)`, and send the connection there. (In the lesson, a server that isn't the owner redirects the client.)
- Track who is in the ring (the lesson uses ZooKeeper), so routing follows servers as they join, leave, or fail.
- Stay out of the way afterward. Operations, acknowledgments, and cursors flow directly between the editor and the owner.

WhatsApp's routing only needed *delivery*, so loose pub/sub was fine. Here, the requirement is **authority over the order**, so placement must be predictable.

**Where it breaks.** When the ring changes. Adding or removing a server means moving live state. Connections drop and reconnect to the new owner, and both may see traffic for a while. A crash is the same event without a schedule. That's why clients carry `baseRev` and keep unacknowledged operations, so reconnecting means catching up, not losing data.

### ⚙️ Document server
`Service` · `Python · WebSockets`

The **Document server** decides the order. Every operation on its documents must pass through it, because OT only makes sense relative to *one agreed sequence*. Consistent hashing sends every editor of document X to this one process. That turns the whole session into local work: transform, order, append, and loop over at most 100 local sockets.

**Responsibilities**

- Use `baseRev` to decide whether each operation is sequential or concurrent. Transform concurrent ones, and assign the next revision.
- Append the operation to the log, and **only then** acknowledge it. *"Acknowledged"* means safely in the log. The text is derived: `state = fold(ops)`.
- Broadcast each transformed operation to every other editor.
- Keep presence (who's here, and their cursors) in memory only.
- Fold idle documents into snapshots, so opening them replays a short tail, not years of keystrokes.

Three classes carry that work, and the runnable demo has the same three:

```mermaid
classDiagram
    class OtEngine {
        +apply(op, context) Op
    }
    class SessionManager {
        +join(user, socket)
        +leave(user)
        +broadcast(op)
    }
    class Snapshotter {
        +fold(doc_id) Snapshot
    }
    OtEngine --> SessionManager : broadcast transformed ops
    Snapshotter --> OtEngine : reads the canonical sequence
    note for OtEngine "transforms concurrent ops (baseRev < head) —\nsame effect in same order on every replica"
    note for SessionManager "presence is ephemeral —\nin memory, dies with the socket, never logged"
    note for Snapshotter "folds on idle/cadence —\ncold load = snapshot + op tail"
```

Each class matches a file under `_proof-of-concepts/07-case-studies/11-google-docs/domain/`.

**Where it breaks.** On being stateful. A deploy or a crash is a small ring change: drain, let clients catch up from their last acknowledged revision, and restart. And you can't salt a hot document. Splitting one document across servers is precisely what OT forbids. So the 100-editor cap and read-only overflow relieve the pressure.

### 🧩 OtEngine
`Code` · `Python`

**OtEngine** owns `apply(op, context) Op`, the step that makes concurrent editing converge. Each operation declares its `baseRev`. If that's the latest revision, the operation is sequential, so apply it as it is. If it's older, the operation is concurrent. Adjust its positions for every operation accepted since then, apply it, assign the next revision, and hand it to `SessionManager` for broadcast.

**Responsibilities**

- Compare `baseRev` with the latest revision to tell sequential from concurrent.
- Transform concurrent operations, case by case, shifting positions by what the others inserted or removed before them.
- Assign revisions and append to the log. The order this engine accepts *is* the document's one true sequence.

**The invariant it maintains:** every copy applies the **same effect in the same order**, and no keystroke is lost. Without transformation, you can see it fail. The document reads `Hello!`. User A inserts `, world` at 5, while B deletes position 6 (the `!`). Apply B's delete as it is, and it hits the comma, giving `Hello world!`. Transform it to `DELETE(13)`, and it hits the `!`, giving `Hello, world`. Both edits survive.

**Where it breaks.** The cases are notoriously easy to get wrong. And one process per document is OT's ceiling, which the ≤100-editor cap keeps comfortable. See `_proof-of-concepts/07-case-studies/11-google-docs/domain/ot_engine.py`.

### 🧩 SessionManager
`Code` · `Python`

**SessionManager** owns who is in this document *right now*: `join(user, socket)`, `leave(user)`, and `broadcast(op)`, which delivers each transformed operation to every other editor. Every editor is on this one server, so a broadcast is a loop over at most ~100 local sockets, never a distributed system.

**Responsibilities**

- Keep a map per document, in memory, of connected editors and their sockets.
- Broadcast each operation from `OtEngine` to everyone but its author.
- Handle presence. Pass on cursor moves, give new joiners the current map, and announce when someone leaves.

**The invariant it maintains:** presence is **temporary. It dies with the session, and nobody logs it.** A cursor position matters only while its socket lives, so the connection *is* the registry. That's a deliberate difference from operations. An operation missing from the log is a lost keystroke. A cursor missing from memory is a blink that fixes itself on the next move.

**Where it breaks.** When a document moves to another server. After a crash or a ring change, the map vanishes with the process. Cursors blink out, editors reconnect, and presence rebuilds itself. Cursor moves are also the most frequent and least important messages, so clients should batch them. See `_proof-of-concepts/07-case-studies/11-google-docs/domain/session_manager.py`.

### 🧩 Snapshotter
`Code` · `Python`

**Snapshotter** owns `fold(doc_id) Snapshot`, the step that keeps `state = fold(ops)` from meaning *"replay 4 months of keystrokes."* It reads the sequence that `OtEngine` accepted, and folds the first part of the log into a single equivalent state. Then it writes that to the snapshot store under a new `documentVersionId`, and flips the pointer in the metadata DB.

**Responsibilities**

- Fold: replay the log from the previous snapshot into one collapsed state. In the extreme, that's one big `INSERT`.
- Write the result under a fresh version ID, then flip the pointer as the single atomic step. Never change a snapshot in place.
- Run at low priority, on a schedule or when the last editor leaves. The server already holds the operations, and nobody is editing.

**The invariant it maintains:** loading an idle document means **a snapshot plus a short tail of the log**. Folding the first part and then the rest gives the same result as folding everything, so a snapshot never changes what users see. It also keeps the replay short, however old the document is.

**Where it breaks.** On how often to run. Compact aggressively, and you destroy keystroke-level history, unless you keep the old versions. Compact rarely, and every open is slow. Watch how far compaction has fallen behind, because every overdue document is a slow load waiting to happen. See `_proof-of-concepts/07-case-studies/11-google-docs/domain/snapshotter.py`.

### 📜 Operation log
`Log store` · `Log store (Cassandra, partitioned by documentId)`

The **Operation log** is the system of record, and what it records is the design's defining decision. It never stores *"the text"* as its main record. It stores **operations**, append-only, partitioned by `documentId`, in order. The document is a **fold over this log**: `state = fold(ops)`. This is event sourcing dressed as an editor. Writes are cheap appends that absorb bursts of typing. You can compute the text again. And version history comes as a byproduct.

**Responsibilities**

- Accept the ordered, transformed operations from the Document server. Its order *is* the log's order, and anyone who replays the log reaches the same state.
- Back the acknowledgment. The server confirms an operation only after it's durably written, so *"acknowledged"* means *"in the log."*
- Serve documents being opened, and documents moving to a new server. The new owner replays the partition, from the latest snapshot forward.

**Where it grows.** Without limit. An hour of fluent typing appends roughly 1–2 MB of operations for perhaps 20 KB of text. A document edited daily for 4 months holds hundreds of thousands of them. Snapshots are the fix. The log's own job is only to never lose an accepted operation.

### 🪣 Snapshot store
`Object storage` · `Object store`

The **Snapshot store** holds the checkpoints that keep `state = fold(ops)` affordable. The log is the document's complete biography, and it only grows. Without checkpoints, opening a two-year-old document would replay years of keystrokes before showing the first character. A snapshot collapses the first part of the log into a single state. So you load **the latest snapshot plus a short tail**, not the complete works.

**Responsibilities**

- Store each result under a new `documentVersionId`. Snapshots never change, and you write and read them whole, which suits an object store.
- Make compaction safe while people edit. Write the new snapshot *beside* the old one, then **flip** the pointer in the metadata DB as the single atomic step.
- Turn version history into a retention policy. Keep old version IDs, and each becomes a restore point. *"Restore"* is a flip plus a new operation on top.

**Where it grows / breaks.** Watch how far compaction has fallen behind. Every overdue document is a slow load, and takes up memory on its server. How often you compact is a real trade-off. Do it often, and loads are fast but fine-grained history disappears unless you keep versions. Do it rarely, and you keep everything and pay for it at every open.

### 🗄️ Doc metadata DB
`Relational database` · `PostgreSQL`

The **Doc metadata DB** holds everything about a document that is *not* its content: the title, the owner, who may access it, and above all the **snapshot pointer** (`documentVersionId`). Content lives in the log and the snapshot store. This small relational database says which document exists, who may touch it, and where its current checkpoint is. It's deliberately boring, because the interesting state lives elsewhere.

**Responsibilities**

- Check access when an editor joins. May this user open, edit, or only read document X?
- Own the `documentVersionId` pointer. The new snapshot goes beside the old one, and then this pointer **flips**. Readers before the flip load the old version, readers after it load the new one, and nobody sees a mixture.
- Accept the flip only through the Document server, the document's single owner, so it can't race a live session.

Notice what it does *not* store: cursors and presence. They live as long as the connection, so they stay in memory.

**Where it grows.** With the *number of documents* (billions of small rows), not with editing. Keystrokes never touch this database. Only creating, sharing, and compacting do, and that keeps PostgreSQL comfortable. At billions of rows, partition it by document.

</details>

## ⚖️ Trade-offs

The centerpiece is how concurrent edits converge:

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Lock the document** (or per-paragraph) | Trivial correctness — conflicts prevented, not resolved | The product: no concurrent editing; lock churn; stuck locks on crashed clients | Single-writer, check-out/check-in workflows |
| **LWW on whole snapshots** | Dead-simple server; convergence guaranteed | Concurrent edits *silently discarded* <abbr title="[DDIA2 p. 224]">[i]</abbr>; full doc per keystroke; clock skew can drop the later write <abbr title="[pp. 224–225]">[i]</abbr> | Never for text people care about; overwrite-style records only |
| **OT — transform ops, server sequences** (the real product's choice) | All edits preserved; compact state (no tombstones); low memory; ops stay human-readable <abbr title="[pp. 227–228]">[i]</abbr> | Requires a central ordering server per doc — a scaling ceiling and a routing obligation (deep dive 2); transform case-analysis is notoriously easy to get wrong | Centralized product, bounded editors per doc (our 100 cap), server already in the architecture — this design |
| **CRDT — commutative ops, IDs + tombstones** | Order-independence: no central server, P2P and offline merging for free <abbr title="[p. 228]">[i]</abbr>; strong eventual consistency by construction <abbr title="[p. 226]">[i]</abbr> | State only grows (tombstones, per-char IDs); heavier compute; same-position merges can interleave inelegantly | P2P/WebRTC collaboration, offline-first/local-first apps, unbounded or serverless sync (Yjs, Automerge) |
| **Snapshot cadence: aggressive compaction** | Fast cold loads; small server memory; cheap storage | More background work; granular history destroyed unless versions are deliberately retained | Huge, mostly-idle corpus — billions of docs, most cold |
| **Snapshot cadence: lazy / never** | Full keystroke-level history; no flip machinery | Cold load replays everything; active-doc memory bloat | Small corpus, short docs, or compliance demands total history |
| **Presence: in-memory, ephemeral** | Zero storage; dies naturally with the socket | Lost on server handoff (users see cursors blink out and return) | Always, for cursors — the data's lifetime *is* the connection |
| **Presence: persisted** | Survives failover; "last seen" features | A write path for data nobody wants historically; DB churn at cursor-move frequency | Only for coarse "recently viewed" metadata, never live cursors |

---

## 🔢 Numbers that matter

- **< 100 ms update latency.** This is the budget for *someone else's* keystroke to reach your screen: up one socket, transform, durable write, and down another. Your *own* keystroke must be far faster, within a **16 ms** frame. So clients apply edits before the server confirms them <abbr title="[DDIA2 p. 221]">[i]</abbr>, and that's why OT runs on the client too.
- **≤ 100 editors per document.** This constraint permits the whole architecture. One server per document is enough, a broadcast is a short loop, and OT's central sequencer is never the bottleneck. At ~5 operations/sec per active typist, even 100 people typing at once is ~500 operations/sec, trivial for one process. (Rule of thumb, not from source; see [estimation](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).)
- **Billions of documents, millions of concurrent users.** The scale is in the *number of documents*. Size the fleet by connections, as with WhatsApp.
- **~50 KB per document → ~50 TB** of text across a billion documents. Storing the *text* is almost a non-problem. The log is what grows.
- **Log growth**: ~5 keystrokes/sec × ~50–100 bytes ≈ **1–2 MB per hour of writing**, versus ~20 KB of resulting text. The log runs 50–100 times ahead of the document, and that's the case for compaction. (Rule of thumb, not from source.)

---

## 🏭 In production

**Most of the operational work comes from one fact: the Document Service is stateful.** You can't simply restart servers one by one, because each is the live authority for its documents. A restart is a small ring change. Stop accepting new documents, write out any pending state, let clients reconnect to the new owner, and then restart. The same thing happens, unscheduled, in every crash. That's the price of routing by consistent hash. (The drain procedure is a rule of thumb, not from source.)

**Hot documents are this system's celebrity problem.** Everyone opens the all-hands agenda during the all-hands, and by design it lives on one server. You *can't* salt this key, because splitting a document across servers is precisely what OT forbids. So the answers come from the product:

- The 100-editor cap limits the writes.
- Past that threshold, new arrivals become *readers*, as in the real product. Serving many readers scales like the [news feed](/synapse/system-design-from-first-principles/case-studies/news-feed), not like OT.
- Limits on document size and on operations per second stop a runaway script from filling one partition and tying up a server. (Standard practice, not from source.)

**What to watch** (rules of thumb, not from source):

- the p99 time to acknowledge an operation, against the 100 ms budget, and each part of it (transform, write, broadcast);
- active documents per server, and how much memory their operations use;
- how often the ring changes, and the reconnect storms that follow;
- how far compaction has fallen behind.

Presence needs its own limit. Cursor moves are the most frequent and least important messages, so clients batch them. If your product depends heavily on cursors, read Canva's write-up on real-time mouse pointers over WebRTC, where presence leaves the server path entirely. `[web: Canva Engineering blog]`

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The interview is built around one trap: treating the document as a value instead of a log.** If clients send *text* and the server stores *text*, you've already lost, however well you shard, cache, or replicate it. Concurrent writers overwrite each other, and nothing downstream can recover an intention you never captured.

Walk this path instead:

1. Whole documents with last-write-wins: silent data loss.
2. Raw edits by position: the positions drift.
3. Transform the operations, or make them work in any order.

If you're designing storage before you've said how two inserts at the same position converge, you're answering a different question.

</div>

- **"Timestamps will order the edits."** LWW with wall clocks doesn't just drop concurrent edits. When clocks disagree, it can drop the write that was really later <abbr title="[DDIA2 pp. 224–225]">[i]</abbr>. OT's order comes from the server's sequence numbers, a logical clock. The interviewer wants to hear *why* physical time can't define *"last."* It's because concurrency means not knowing about each other, not happening at the same moment <abbr title="[DDIA2 pp. 238–239]">[i]</abbr>.
- **Confusing sticky sessions with document affinity.** A sticky load balancer ties a *user* to a server. OT needs every user of a *document* on the same server. When the interviewer draws a second editor, routing by `hash(userId)` breaks. The answer is `hash(documentId)` on the ring.
- **Reaching for pub/sub.** Fresh from WhatsApp, candidates link servers with Redis pub/sub. Loose routing works when a durable layer beneath guarantees correctness. Here, correctness lives in the *transform*, which needs one agreed order. Several servers each running their own OT will drift apart. Say *"authority over the order, not delivery,"* and the trap dissolves.
- **Forgetting that the client transforms too.** Your unacknowledged edits still conflict with incoming ones. Without OT on the client, every fast typist sees their text and cursor jump. OT must run on *both* ends.
- **Acknowledging before the durable write.** A server crash then silently eats keystrokes you already confirmed. An acknowledgment means *"in the log,"* and nothing earlier.
- **Letting the log grow forever.** Without compaction, opening a document replays years of keystrokes, and busy servers hold every operation in memory. The interviewer will ask "what breaks when you compact a *live* document?" That's your cue for the pointer flip through the owner.
- **Storing cursors.** Writing cursor moves to a database adds work for data that loses its value in seconds. Call it temporary, keep it in memory, and move on.

---

## ✅ Check yourself

```quiz
{"prompt": "The document reads \"Hello!\". User A sends INSERT(5, \", world\") and user B concurrently sends DELETE(6) — B meant the \"!\". The server applies A's op first, then applies B's op verbatim, with NO transformation. What does the document say?", "options": ["Hello, world — both intents preserved", "Hello world! — the comma was deleted instead of the !", "Hello, world! — the delete was ignored", "Hello — B's snapshot overwrote A's"], "answer": "Hello world! — the comma was deleted instead of the !"}
```

```quiz
{"prompt": "Why must every editor of a given document connect to the SAME Document Service server in the OT design?", "options": ["WebSocket connections cannot cross load balancers", "Transformation is defined against one canonical order of operations, so a single server must sequence and transform every op for the document", "Cassandra requires all writes to a partition to come from one client", "It reduces bandwidth by deduplicating broadcasts"], "answer": "Transformation is defined against one canonical order of operations, so a single server must sequence and transform every op for the document"}
```

```quiz
{"prompt": "A CRDT text document that has been heavily edited for 4 months is much larger than its visible text, even after every collaborator disconnects. What is the structural reason?", "options": ["CRDTs store a full snapshot per editing session", "CRDTs keep tombstones for deleted characters and a unique immutable ID per character, so the structure only grows — deletions hide text rather than remove it", "CRDT ops are larger on the wire than OT ops", "The version vector grows with each new collaborator"], "answer": "CRDTs keep tombstones for deleted characters and a unique immutable ID per character, so the structure only grows — deletions hide text rather than remove it"}
```

```quiz
{"prompt": "A document has accumulated 400,000 operations over three years. A new reader opens it. In the shipped design, what makes the cold load fast?", "options": ["Cassandra range-scans are fast enough to stream all ops in under 100 ms", "The server folds ops lazily, rendering the document top-down as ops arrive", "Compaction has periodically collapsed old ops into a snapshot under a new documentVersionId, so the load is snapshot + short op tail instead of a full replay", "The document is cached in the CDN after its first load"], "answer": "Compaction has periodically collapsed old ops into a snapshot under a new documentVersionId, so the load is snapshot + short op tail instead of a full replay"}
```

<details>
<summary><strong>Q: The interviewer asks: "Why not just lock the document — or lock each paragraph — and skip all this transformation machinery?" What's the strong answer?</strong></summary>

**Admit what locking buys:** it's correct, because it *prevents* concurrency. **Then show that it gives up the product.** Live concurrent editing is the requirement, and a lock turns it into taking turns.

**Answer the fallback before it comes.** Locking each paragraph fails the same way, only more slowly. Real collaborators work on the same sentence. Locks slow down typing. A crashed browser freezes its paragraph until a timeout guesses.

**Close by reframing it.** Locks and OT are two answers to concurrent changes: avoid them, or resolve them. DDIA lists the ways to handle conflicts as avoidance, LWW, manual merging, and automatic merging. Collaborative text belongs at the automatic end, because every keystroke is a write and you can't lose any <abbr title="[DDIA2 pp. 223–227]">[i]</abbr>.

Locking is the right answer to a different question, such as workflows where one person checks a file out. Name it, and you show a considered rejection, not a reflex.

</details>

<details>
<summary><strong>Q: "Extend the design: users should be able to edit on a plane and merge when they land." What changes?</strong></summary>

Be honest that this moves the design's center of gravity.

**Short disconnections already work.** The client keeps its unacknowledged operations with their `baseRev`, and catches up on reconnect.

**Hours offline are different.** The client returns with a long queue written against a very old revision. OT can transform it in principle, but that gets harder to do correctly as versions drift apart. We chose a server that sets the order for the opposite situation: a central system with a limited number of editors.

Long separations are where CRDTs are at home. Their operations carry stable IDs and merge after any time apart, with no sequencer. That's why many offline-first tools use CRDTs or something close to them (Automerge, Yjs) <abbr title="[DDIA2 pp. 221–222, 228]">[i]</abbr>. You have two honest options:

- **Keep OT.** Limit how long someone can be offline, and fall back to manual merging in extreme cases.
- **Move the document to a CRDT.** The server becomes just another copy, plus storage. You gain offline and direct syncing. You pay with tombstones that keep growing, and heavier merges.

Say openly that local-first software is still an active frontier, not a solved default <abbr title="[DDIA2 p. 221]">[i]</abbr>. The interviewer wants the trade-off named, not a bolt-on that pretends to be easy.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Google Docs — Operational Transformation](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/07-case-studies/11-google-docs)
has two clients edit the same document concurrently. The engine transforms their operations against each other,
so both end with the same text. From
`_proof-of-concepts/07-case-studies/11-google-docs/`, run `./run`.

**Study real implementations.**

- [ShareDB](https://github.com/share/sharedb) — a production OT backend for JSON documents; the same
  approach as this demo, with the presence and subscription plumbing a real editor needs.
- [Yjs](https://github.com/yjs/yjs) — a leading *CRDT* framework, the modern alternative to OT that
  merges without a central transform server; essential for understanding the trade-off.
- [Automerge](https://github.com/automerge/automerge) — another CRDT, with a clear data model and
  strong offline story; read it against Yjs to see the design space.

---

## 📚 Sources


- DDIA2 ch. 6 pp. 220–229 (collaborative editors as multi-leader, sync engines & local-first, conflicting writes, LWW, strong eventual consistency, OT/CRDT) and pp. 238–239 (happens-before).
- DDIA2 ch. 3 pp. 101–105 (event sourcing: events as source of truth, derived recomputable views, single processing order).
