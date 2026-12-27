---
title: "CAP & PACELC, Honestly"
summary: "The most-cited, most-misused theorem — stated correctly (partition forces C-or-A, and says nothing otherwise), then upgraded to PACELC, the latency-vs-consistency lens that governs your system the other 99% of the time."
essential: true
---

# ⚖️ CAP & PACELC, Honestly

> **Prerequisites:** [Linearizability & Ordering](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering), [Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements) | **You'll be able to:** state what CAP actually claims (and the three things it does *not*), explain why *"pick 2 of 3"* and *"CA systems"* are misreadings, and place any real datastore on the PACELC map and defend the placement.

---

## 🤷 Why Bother?

Ask a room of engineers to explain CAP, and you will get a confident, fluent, and usually **wrong** answer: *"Consistency, Availability, Partition-tolerance — pick two."* It is the most-cited result in system design and also the most misquoted. People go on to say things like *"MySQL is a CA database"* or *"we chose AP, so we gave up consistency."* Those sentences sound rigorous and mean almost nothing.

**The folklore version has a real cost.**

- **In an interview:** a candidate who says *"we'll pick CA"* has just shown they don't understand the theorem. For a distributed system, CA is not a reachable option.
- **On the job:** an engineer who believes *"AP means eventually consistent everywhere"* will happily serve stale seat inventory on the one code path that must never oversell.

The theorem is narrow and precise, while the folklore is broad and misleading. Bad designs live in the gap between them.

This lesson does two things. First, it states CAP the way its author and the theory community state it. That includes an uncomfortable admission, straight from DDIA, that CAP has *"little practical value for designing systems"* <abbr title="[p. 415]">[i]</abbr>.

Then it hands you the tool practitioners actually use: **PACELC**. It keeps CAP's partition case and adds the trade-off that governs your system the overwhelming majority of the time, when nothing is broken at all.

---

## 💡 Intuition first

Strip everything away, and CAP is a statement about **one bad moment**: a network partition, when some nodes cannot talk to others. (Recall from [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) that a partition is a fault you suffer, never a setting you choose.)

Picture a database replicated across two regions, US and Europe, kept in sync over the link between them. Now the link dies. A user in Europe issues a write, and Europe cannot reach the US side to coordinate. It has exactly two honest options:

- **Refuse.** Return an error until the link heals. The data everyone sees stays consistent, but Europe is *unavailable*.
- **Accept it locally.** Take the write on the European replica and reconcile later. Europe stays *available*. But for as long as the partition lasts, the two sides can disagree, so the system is no longer *consistent* in the strict sense.

Two bank branches face the same choice when the phone line between them goes down. A customer wants to withdraw money. The clerk can say *"come back when the line is up,"* or hand over the cash and hope the other branch isn't doing the same thing.

That's the whole theorem: **when a partition happens, you must choose between consistency and availability.** You can't have both, because *"both"* would require the two sides to agree, and they can't talk.

**Here is the part the folklore drops.**

CAP says **nothing whatsoever about the case where there is no partition.** When the network is healthy, which is nearly always, CAP is silent. It does not say you sacrifice anything, and it does not justify a design. It describes one failure, not your database's personality. Hold onto that, and half the misreadings disappear.

---

## ⚙️ How it works

### 📖 CAP's words are not the everyday words

*"Pick 2 of 3"* misleads because CAP defines its three letters far more narrowly than English does.

**C is linearizability, not "the database is correct."** CAP's consistency is exactly the recency guarantee from the [linearizability lesson](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering). The system behaves as if there is a single copy of the data, and once a write completes, every later read sees it <abbr title="[pp. 402–403]">[i]</abbr>. This is a strong, specific property. It is *not* the "C" in ACID, which is about the integrity of transactions. It is *not* a vague sense that your data is right, either.

**A is total availability, and the definition is brutal.** In the formal model, *"available"* means *every* request to a *non-crashed* node must eventually return a non-error response. A single node that returns *"try again later"* during a partition counts as unavailable. That is far stricter than the everyday *"our service has four nines of uptime."*

**P is not a choice.** Partition-tolerance is the assumption that the network may drop or delay any message, and as we saw in Faults, Clocks & Time, it always may. You do not *"pick"* P. It's like the weather.

Once you see that P is a given, *"pick 2 of 3"* collapses. The only real question is what happens *during* a partition. Do you keep C and lose A, or keep A and lose C? The choice is binary, and it only exists while the network is broken.

### 🎬 The scenario, precisely

```mermaid
sequenceDiagram
    participant C as Client (Europe)
    participant F as Follower (Europe)
    participant L as Leader (US)
    Note over F,L: Network partition: Europe cannot reach the US leader
    C->>F: write / linearizable read
    F--xL: forward to leader (blocked)
    alt CP: stay consistent
        F-->>C: error / timeout (unavailable)
    else AP: stay available
        F-->>C: local value (possibly stale)
    end
    Note over C: The partition forced the choice — you cannot have both
```

DDIA frames the same picture in terms of replication <abbr title="[pp. 413–414]">[i]</abbr>:

- **Single-leader** replication gives **CP** behavior: consistent, but unavailable on the minority side. Clients in a region cut off from the leader can't do writes or linearizable reads until the link is repaired. All they have left is reads from followers, which may be stale.
- **Multi-leader** replication gives **AP** behavior: available, but the regions diverge. Each region keeps a leader, keeps accepting writes, and queues them to exchange once the link returns. Afterward, the regions must reconcile the conflicts.

Eric Brewer named the theorem in 2000, though DDIA notes that designers of distributed databases already knew the trade-off in the 1970s <abbr title="[pp. 414–415]">[i]</abbr>. Brewer stated it as a conjecture. It later got a formal proof under a specific model, which is why its letters have such narrow technical meanings.

### 🙅 Why DDIA calls CAP "unhelpful"

DDIA is unusually blunt here, and an honest lesson has to pass that along. Formal CAP is **narrow in two ways** <abbr title="[p. 415]">[i]</abbr>:

- **One consistency model:** linearizability.
- **One kind of fault:** network partitions. It says nothing about network *delays*, dead nodes, crashes, or slow disks, the faults that actually cause most incidents.

Google's own data puts network partitions at **fewer than 8%** of incidents <abbr title="[p. 415]">[i]</abbr>. So the theorem speaks to under one in twelve of your bad days, and then only about the strongest consistency model.

That's not much of a design tool. DDIA's verdict is that CAP *"has little practical value for designing systems"* and *"has now been superseded by more precise results"* <abbr title="[p. 415]">[i]</abbr>. It is now largely of historical interest.

**There is a deeper reason CAP undersells the real trade-off.**

Most systems that drop linearizability don't drop it for *fault tolerance*. They drop it for **performance**, all the time, not just during partitions <abbr title="[pp. 416–417]">[i]</abbr>. DDIA has a striking example.

Even the RAM in a modern multi-core CPU is not linearizable without an explicit memory barrier. Each core has its own cache and store buffer, and it writes back asynchronously. That choice was made purely for speed, with no network partition anywhere in sight <abbr title="[pp. 416–417]">[i]</abbr>.

There's a hard floor, too. The **Attiya–Welch** result says that if you insist on linearizability, read/write response time is at least proportional to the uncertainty in network delay <abbr title="[p. 417]">[i]</abbr>.

Linearizable systems are slower *always*, not just when something breaks. CAP looks only at the partition and misses this entirely. PACELC fills that gap.

### 🔼 PACELC: the honest upgrade

PACELC (say it *"pass-elk"*) keeps CAP's partition case and adds the case CAP ignored <abbr title="[p. 415]">[i]</abbr>:

> **If** there is a **P**artition, choose between **A**vailability and **C**onsistency. **E**lse (no partition — the normal state), choose between **L**atency and **C**onsistency.

**The *"else"* clause is the whole point.**

Even with a perfectly healthy network, you are *still* trading consistency against something. Now it's latency instead of availability.

- **Want every read to reflect the very latest write across all replicas?** You pay the cost of coordination on every single request. That's the Attiya–Welch floor.
- **Willing to serve a slightly stale read from the nearest replica?** It's faster.

It's the difference between checking with head office before every answer and answering from your own notes. Checking is always slower, even when the phone line works perfectly.

Your system actually lives with this trade-off, because it spends almost all of its life in the *"else"* branch. PACELC inherits CAP's counterintuitive definitions, so its C is still linearizability <abbr title="[p. 415]">[i]</abbr>. But by naming the trade-off without a partition, it describes the choice that matters far more often.

```d2
classes: {
  edge:  {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:   {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:  {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async: {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

title: "PACELC: if Partitioned (A vs C) — Else (L vs C)" {near: top-center; style: {font-size: 22; bold: true}}

grid: "" {
  grid-rows: 2
  grid-columns: 2
  grid-gap: 40

  q1: "PA / EL\nAvailable under partition,\nlow latency otherwise" {
    class: async
    ex: "Dynamo, Cassandra,\nScyllaDB, Riak,\nDynamoDB (eventual)"
  }
  q2: "PA / EC\nAvailable under partition,\nconsistent otherwise" {
    class: edge
    ex: "some MongoDB configs\n(rare in practice)"
  }
  q3: "PC / EL\nConsistent under partition,\nlow latency otherwise" {
    class: svc
    ex: "PNUTS (Yahoo)"
  }
  q4: "PC / EC\nConsistent always,\npays latency always" {
    class: data
    ex: "Spanner, CockroachDB,\nVoltDB, single-leader\nRDBMS, HBase"
  }
}
```

---

## 🧮 Trade-offs

To classify a store, answer two independent questions:

1. *Under a partition*, does it keep serving (A), or refuse in order to stay consistent (C)?
2. *With no partition*, does it favor low latency (L) or strict consistency (C)?

DDIA directly supports the two reference points: a leaderless Dynamo-style store is **PA/EL**, and a linearizable store is **PC/EC** <abbr title="[pp. 412–413, 415]">[i]</abbr>. The finer placements below follow Abadi's original PACELC classification.

| Store archetype | Partition (P) | Else (E) | Why it lands here |
| --- | --- | --- | --- |
| Leaderless quorum (Dynamo, Cassandra, ScyllaDB, Riak) | **A** | **L** | Quorum reads/writes stay available under partition; LWW with time-of-day clocks isn't linearizable anyway, and reads favor speed over recency <abbr title="[pp. 412–413]">[i]</abbr> `[web: Abadi 2012]` |
| Linearizable / consensus store (Spanner, CockroachDB, VoltDB) | **C** | **C** | A quorum must confirm the leader before every write and every linearizable read — it refuses on the minority side during a partition and pays coordination latency always <abbr title="[p. 415]">[i]</abbr>, <abbr title="[p. 436]">[i]</abbr> `[web: Abadi 2012]` |
| Single-leader RDBMS (Postgres/MySQL, replicated) | **C** | **C** | The leader is the single source of truth; cut-off followers can't take writes or linearizable reads <abbr title="[pp. 411, 413–414]">[i]</abbr> |
| PNUTS (Yahoo) | **C** | **L** | Deliberately gives up availability under partition yet optimizes latency in normal operation `[web: Abadi 2012]` |
| MongoDB (as classified in 2012) | **A** | **C** | Fails toward availability during partition but favors consistency when healthy `[web: Abadi 2012]` |

The table makes two things concrete:

- **Stores differ most in the *"else"* column day to day.** The partition column only matters during that <8% of incidents.
- **One product can occupy different cells, depending on configuration.** DynamoDB reads as PA/EL in eventual-consistency mode, but its strongly consistent read option pulls it toward the PC/EC corner <abbr title="[p. 412]">[i]</abbr>. MongoDB is another case. Since version 5.0 it acknowledges writes from a majority by default [web: MongoDB 5.0 compatibility notes], which Abadi's 2012 placement could not reflect.

PACELC classifies a *configuration*, not a brand.

---

## 🔢 Numbers that matter

- **Partitions are a small slice of incidents.** Fewer than **8%** of incidents are network partitions (Google data) <abbr title="[p. 415]">[i]</abbr>. So a theorem limited to partitions speaks to a minority of your failures, while PACELC's *"else"* clause covers the rest of the time.
- **Linearizability has a latency floor.** By Attiya–Welch, linearizable read/write response time is **at least proportional to the uncertainty in network delay** <abbr title="[p. 417]">[i]</abbr>. No algorithm does better, so the EC choice is inherently slower whenever delays vary.
- **Consensus quorum cost.** A consensus-backed PC/EC store confirms every write *and* every linearizable read with a majority quorum (3 nodes tolerate 1 failure, 5 tolerate 2) <abbr title="[p. 437]">[i]</abbr>. Those round trips get expensive across regions, where each runs ~50–150 ms. That's the concrete price tag on *"EC"* for a globally replicated design.
- **The everyday gap.** Compare a cache read at ~1 ms with a cross-region consistent read at tens of milliseconds. That is the L-vs-C trade in the *"else"* branch. You pay it on every healthy request, with no partition in sight.

---

## 🏭 In production

**DynamoDB turns the *"else"* choice into a flag on each request** <abbr title="[p. 412]">[i]</abbr>.

- **Default reads** are eventually consistent. The nearest replica serves them with low latency, and they are occasionally stale (EL).
- **Strongly consistent reads** go to a replica that can confirm the value is recent, at higher latency and lower throughput (EC).

It's the same table with the same partition behavior, and you choose L-vs-C per call. This is PACELC as a production API, not a whiteboard abstraction.

**Spanner buys its way into PC/EC with hardware.** Google Spanner sits in the strict corner. It is linearizable (in fact strictly serializable), even across continents. Tightly synchronized atomic/GPS clocks (TrueTime) let it wait out a small, bounded clock uncertainty instead of a large one <abbr title="[pp. 424–425]">[i]</abbr>. So PC/EC is achievable at global scale, but only by spending money to shrink the uncertainty you would otherwise wait for.

**Cassandra's tunable consistency is PACELC per query.** Each read and write picks a consistency level: ONE, QUORUM, or ALL.

- At ONE, it is squarely PA/EL: fast, available, and tolerant of stale data.
- At QUORUM, it moves toward stronger consistency at higher latency. Yet DDIA warns that it still isn't truly linearizable, because its last-write-wins uses time-of-day clocks that are vulnerable to skew <abbr title="[pp. 412–413]">[i]</abbr>.

A production trap hides here. Turning the setting to QUORUM feels like *"now we're consistent,"* but you've bought latency without buying linearizability.

**Interviewers reward one move above all: split CAP per feature.** Real systems don't pick one global stance. Ticketmaster is the classic example:

- *Reserving a seat* must be consistent. You never sell one seat twice, so this path needs linearizable CP/EC behavior.
- *Browsing the event catalog* can be highly available and slightly stale.

You place the critical path (see [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster)) on the strict side and everything else on the fast side. [Stripe Payments](/synapse/system-design-from-first-principles/case-studies/stripe-payments) splits the same way: ledger writes are strict, and dashboards are eventual. In a [News Feed](/synapse/system-design-from-first-principles/case-studies/news-feed), feed reads are eventual, but the *"block this user"* setting is strict. You apply PACELC *per data path*, not per system.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **"Pick 2 of 3" is a misreading, and "CA" is a category error.**

- **P is a given, not a choice.** The network *will* partition. The real question is whether you keep C or A *during a partition*.
- **"CA" doesn't survive distribution.** You can call a single-node database "CA" only because it has no partitions to tolerate. The moment you distribute it, you must answer the C-or-A question.
- **CAP's C is linearizability.** It isn't the everyday word "consistent," and it isn't ACID's C. A system can be perfectly correct in the ACID sense and still not be linearizable.

If you say "we'll go CA" or "AP means we gave up all consistency," you've told the interviewer you know the folklore, not the theorem.

</div>

Other traps that catch people:

- **"AP means eventually consistent everywhere."** No. AP is only about behavior *during a partition*. It says nothing about the healthy case, and it doesn't force every path in your system to be eventually consistent. Classify per data path.
- **Confusing linearizability with serializability.** Serializability is about transaction *isolation*: some serial order, which need not match real time. Linearizability is about *recency* on a single object <abbr title="[pp. 407–408]">[i]</abbr>. CAP's C is the latter. See the [linearizability lesson](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering).
- **Treating CAP as the design tool.** An interviewer who knows the material wants PACELC. Leading with *"the else clause is where the system actually lives"* reads as senior right away.
- **Thinking QUORUM = linearizable.** Cassandra at QUORUM is *more* consistent but still not linearizable under clock skew <abbr title="[pp. 412–413]">[i]</abbr>. Quorum overlap alone doesn't buy you recency.

**The follow-up an interviewer asks:** *"You said you'll use an AP store — what specifically breaks during a partition, and which of your features can tolerate it?"* A strong answer names three things: the state that diverges, how you'd reconcile it, and the *one* path (payment, booking, uniqueness) that you'd send to a CP/EC store instead.

---

## ✅ Check yourself

```quiz
{"prompt": "A colleague says: 'MySQL on a single server is a CA system — it gives us Consistency and Availability and just skips Partition-tolerance.' What's the most accurate correction?", "options": ["Correct — single-node databases are the classic example of CA", "It's a category error: with no network there are no partitions to tolerate, so 'CA' says nothing; CAP's choice only exists for distributed systems during a partition", "Wrong — MySQL is actually an AP system", "Wrong — MySQL is actually a CP system because it's consistent"], "answer": "It's a category error: with no network there are no partitions to tolerate, so 'CA' says nothing; CAP's choice only exists for distributed systems during a partition"}
```

```quiz
{"prompt": "The network is perfectly healthy — no partition anywhere. According to CAP, what does the theorem tell you about the consistency-vs-something trade-off you're making right now?", "options": ["You must still trade consistency for availability", "You must trade consistency for partition-tolerance", "Nothing — CAP is silent about the no-partition case; you need PACELC's 'else' (latency vs consistency) clause to describe it", "You automatically get all three properties"], "answer": "Nothing — CAP is silent about the no-partition case; you need PACELC's 'else' (latency vs consistency) clause to describe it"}
```

```quiz
{"prompt": "How would you classify a leaderless Dynamo-style store (default eventual-consistency reads) on the PACELC map, and a globally-linearizable store like Spanner?", "options": ["Dynamo = PC/EC, Spanner = PA/EL", "Dynamo = PA/EL, Spanner = PC/EC", "Both are PA/EL", "Both are PC/EC"], "answer": "Dynamo = PA/EL, Spanner = PC/EC"}
```

```quiz
{"prompt": "DDIA argues that CAP 'has little practical value for designing systems.' Which pair of reasons does it give?", "options": ["It considers only one consistency model (linearizability) and only one fault (network partitions, <8% of incidents)", "It's mathematically unproven and was never peer-reviewed", "It only applies to relational databases and ignores NoSQL", "It was disproven by the Attiya–Welch result"], "answer": "It considers only one consistency model (linearizability) and only one fault (network partitions, <8% of incidents)"}
```

<details>
<summary>Why is "we chose AP, so our whole system is eventually consistent" a flawed statement?</summary>

AP describes behavior only *during a network partition*, and only for the paths that AP store serves. It says nothing about a healthy network; that's PACELC's "else" clause.

Real systems also route different features to different stores. You can run an AP store for browsing and feeds and still put seat-booking or payment on a CP/EC store. You choose consistency **per data path**, not once for the whole system.

</details>

<details>
<summary>Two systems are both "strongly consistent." One reads every request in ~1 ms locally; the other takes ~40 ms cross-region. Neither is partitioned. Which theorem explains the difference, and what's the underlying floor?</summary>

PACELC's **else** clause explains it: with no partition, you still trade **latency vs consistency**. The 40 ms system pays coordination latency to guarantee recency on every request. The 1 ms system is serving from a nearby replica and is not actually linearizable.

The underlying floor is **Attiya–Welch**: linearizable response time is at least proportional to the uncertainty in network delay <abbr title="[p. 417]">[i]</abbr>. So a globally replicated linearizable read is inherently slow.

CAP alone can't explain this, because there's no partition. That is exactly why PACELC exists.

</details>

<details>
<summary>An interviewer asks you to justify placing a single design on "both sides" of CAP. How do you answer?</summary>

You apply the choice **per feature or data path**, not per system.

- **Where a stale or conflicting read is unacceptable** (booking the last seat, debiting a balance, enforcing a unique username), use a CP/EC store. It's linearizable and consensus-backed. You accept reduced availability under partition and higher latency always.
- **Where slight staleness is fine** (catalog browsing, feeds, timelines), use a PA/EL store for availability and speed.

The senior-level answer also names *which* state can diverge and *how* you'd reconcile it.

</details>

---

## 🔬 PoC — Proof of concepts

The primary sources behind this lesson's insistence that CAP is more slogan than tool:

- [Please stop calling databases CP or AP](https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html)
  — Kleppmann's argument that most real databases fit neither label, with Postgres, MongoDB and
  ZooKeeper as worked examples.
- [Problems with CAP, and Yahoo's little-known NoSQL system](https://dbmsmusings.blogspot.com/2010/04/problems-with-cap-and-yahoos-little.html)
  — Daniel Abadi introducing PACELC, the *"else / latency"* half of the trade-off CAP omits.
- [Jepsen — consistency models](https://jepsen.io/consistency) — the map that replaces the two-letter
  labels with a hierarchy you can actually reason about.

---

## 📚 Sources

- DDIA2 ch. 10 pp. 402–417 (linearizability, the cost of linearizability, the unhelpful CAP theorem, PACELC, Attiya–Welch) · DDIA2 ch. 10 pp. 424–425, 436–437 (Spanner TrueTime, consensus quorum cost) · `[web: Abadi, "Consistency Tradeoffs in Modern Distributed Database System Design," IEEE Computer, 2012]` (PACELC store classifications: PNUTS PC/EL, MongoDB PA/EC, Dynamo PA/EL, VoltDB PC/EC)
- [web: <a href="https://www.mongodb.com/docs/rapid/release-notes/5.0-compatibility/" target="_blank" rel="noopener noreferrer">MongoDB 5.0 compatibility notes</a>] — the implicit default write concern became `w: majority` in 5.0.
