---
title: "Traps & Follow-ups"
summary: "The recurring ways candidates lose points, and the predictable follow-up question waiting behind every topic — a consolidated field guide and drill."
essential: true
---

# 🪤 Traps & Follow-ups

> **Prerequisites:** [The Delivery Framework](/synapse/system-design-from-first-principles/interview-playbook/delivery-framework), [The Interview at 10,000 Feet](/synapse/system-design-from-first-principles/foundations/the-interview-at-10000-feet) | **You'll be able to:** (1) name the eight cross-cutting mistakes that quietly cost candidates the offer and catch yourself committing them live; (2) pre-empt the predictable follow-up question behind every buzzword you say; (3) recover deliberately when you realize you're standing in a trap.

---

## 🤷 Why Bother?

Two candidates give the *"same"* answer. One passes, and one doesn't.

Both said *"add a cache."* Both said *"shard the database."* Both drew the same five boxes. On paper, the two interviews look nearly identical. Yet one got a strong hire, and the other got a rejection with the note *"stayed at the surface, couldn't go deep."* The second candidate wasn't missing a component. Two things separated them, and this lesson is about both:

- The first candidate **didn't step into the usual traps**, the ones that make an interviewer stop trusting you.
- When they said a heavy word like *"cache"* or *"queue,"* they **answered the next question before anyone asked it**.

Here's the uncomfortable truth about senior interviews. The interviewer isn't grading your diagram. They're *testing your depth*. Every buzzword you say is a door.

Behind it waits the same question that they've asked fifty times: *"what's your eviction policy?"*, *"what's your shard key?"*, *"what are your delivery semantics?"* The candidates who pass don't avoid the doors. They walk through without being asked, because they knew the doors were there.

Every module in this book ends with a section called *"Pitfalls & interview traps."* This lesson brings them together in one guide, which you can review the night before. The traps are *how you lose*. The follow-up table is *what they'll ask next*, and each row links to the lesson that answers it. A weak spot becomes a click, not a shrug.

---

## 💡 Intuition first

An interview has a rhythm: **you make a claim, the interviewer tests it, and you either have a real answer or you visibly don't.** They aren't trying to trick you. It's the only way they can tell. Anyone can memorize that Ticketmaster *"needs a distributed lock."*

The question *"what happens when the machine holding the lock crashes?"* shows whether you *understand* locks or *recite* them. It's like asking a chef to explain a recipe. Reading it out is easy. Knowing what to do when the sauce splits is not.

So you need two skills:

- **Defense** means not tripping. You don't build too much, you don't wave away the hard part, and you don't forget the write path.
- **Offense** means getting there first. You say *"queue,"* and continue at once: *"...with at-least-once delivery, so consumers must be idempotent. Ordering holds only within a partition. And after N failed attempts, messages go to a dead-letter queue."* *Nobody had to ask.*

You've just answered three follow-ups in one breath. In the interviewer's mind, you've moved from *"knows the words"* to *"has really built this."*

As a beginner, take away a checklist that you can hold in your head. With practice, it becomes a reflex. You no longer *decide* to mention what a cache costs. The word *"cache"* simply *arrives with* its cost. That's what *"senior"* sounds like out loud.

---

## ⚙️ How it works

There are two parts: a **list of traps** that cost you points in any design, and a **table of follow-ups**, with the next question behind each topic. Learn the first to stop losing, and the second to start winning.

### ⚠️ The eight cross-cutting traps

They come from the *"Pitfalls & interview traps"* sections across this book. The order is roughly how often they sink a candidate who is otherwise good.

**Trap 1 — Optimizing before the design works.** You jump to consistent hashing and several regions before a single request flows from end to end. Nobody can judge how a system scales if it doesn't work yet. This is the most common mid-level failure: fixing a bottleneck that you haven't shown to exist. *Fix: get the simple design working first, along one path from request to response. Then scale the part that the numbers call hot.*

**Trap 2 — Waving away the part that's really hard.** Every problem has a crux: the double-booked ticket, the fan-out of a feed, the payment that must happen once. Weak candidates spend twenty minutes on the easy parts, and thirty seconds on the crux. Interviewers notice that you went where it was *easy*, not where it was *hard*. *Fix: name the crux out loud in the first five minutes, and save most of your deep-dive time for it.*

**Trap 3 — Ignoring the non-functional requirements (NFRs).** You design something correct, and never state the numbers that shape it: how many users, how many reads per write, how fast, and whether availability or consistency matters more. *Fix: write them down at the start ([Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements)), and let them drive every later choice.*

**Trap 4 — Leaving a single point of failure.** You have one database, one coordinator, or one queue without a copy, and you never mention it. *Starting* with one machine is fine. Never noticing it isn't. *Fix: when you draw a single box on a critical path, say *"this is a single point of failure, and here's how I'd add a spare,"* even if you don't build it.*

**Trap 5 — *"Just add a cache"* or *"just add a queue,"* without the cost.** This is the deadly one, because it *sounds* competent. A cache gives you faster reads, and it costs you consistency: old data, clearing it, and stampedes. A queue absorbs bursts, and it costs you delivery guarantees, ordering, and extra delay. If you name the tool but not the price, you've read the blog post but never paid the bill. *Fix: for every component you add, say what it gives and what it costs, in one breath.*

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Insight.** Trap 5 and the follow-up table are the same thing, seen from two sides. "Just add a cache" is a trap *because* it invites the question "how do you clear it, and what about stampedes?" Give the answer without being asked, and the trap becomes a strength.

</div>

**Trap 6 — Forgetting the write path.** You design beautiful reads, with caches, replicas, and a CDN. You never say how a write spreads, what users see right after their own write, or what happens when two writes collide. Read-heavy systems make people forget that writes decide whether the data is correct. *Fix: follow one write from end to end, and say what a client can rely on ([Replication](/synapse/system-design-from-first-principles/distributed-data/replication)).*

**Trap 7 — Building for a scale that nobody asked for.** This is Trap 1's mirror image. The prompt says 1,000 users, and you bring in Kafka, a service mesh, and five microservices. Sophistication without a reason looks like *poor judgment*, not depth. *Fix: match the machinery to the scale. When it's true, *"a single Postgres handles this"* is a senior answer.*

**Trap 8 — Not driving.** You answer questions well, but you never suggest the next step. You never say *"the interesting part here is X, so let me go there."* A senior candidate owns the whiteboard, and a junior waits for permission. Silence reads as *needs supervision.* *Fix: after each part, say what you'll do next, and why.*

What should you do the moment you catch yourself in one of these? A diagram below covers that.

### 🔍 The buzzword → probe loop

Every test of your depth follows this rhythm. Learn it as a loop, because the winning move is to run it *yourself* before the interviewer does.

```mermaid
flowchart TD
    A["You state a design move<br/>('add a cache', 'shard it', 'use a queue')"] --> B{"Did you name the<br/>cost / trade-off<br/>in the same breath?"}
    B -->|No| C["Interviewer opens the door:<br/>'What's your eviction? Hot shard?<br/>Delivery semantics?'"]
    B -->|Yes| D["You already walked through it —<br/>trade-off named, follow-up answered"]
    C --> E{"Do you have<br/>a real answer?"}
    E -->|No| F["Depth-probe fails:<br/>'stayed at the surface'"]
    E -->|Yes| G["You recover, but reactively —<br/>one probe 'spent'"]
    D --> H["Interviewer trusts the depth,<br/>moves to the next hard part"]
    G --> H

    class A,C client
    class B,E edge
    class D,G,H svc
    class F data
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
```

Two paths lead to the same good ending. In one, you named the trade-off yourself. In the other, the interviewer had to ask, and you had a real answer. Both earn trust.

But the first costs you nothing, and the second uses up one of the interviewer's questions. Run the loop yourself, and every buzzword becomes a free win.

### 🪜 The follow-up ladder

This is the heart of the lesson. When you say the words on the left, a good interviewer asks something close to the middle column. Have the answer ready *before* they open their mouth. The right column links to it.

| You say… | They ask (the probe) | Answered in |
| --- | --- | --- |
| "Add a **cache**" | What's your eviction policy? Invalidation when the source changes? What about a **cache stampede** when a hot key expires? Read-through or write-through? | [Caching](/synapse/system-design-from-first-principles/building-blocks/caching) · [Scaling Reads](/synapse/system-design-from-first-principles/patterns/scaling-reads) |
| "**Shard** the database" | What's your shard key? What happens to a **hot shard** / celebrity key? How do you reshard without downtime? | [Sharding & Consistent Hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing) · [Scaling Writes](/synapse/system-design-from-first-principles/patterns/scaling-writes) |
| "Put it on a **queue**" | Delivery semantics — at-least-once or exactly-once? Ordering guarantees? What's in your **dead-letter queue** after N retries? Backpressure? | [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers) · [Long-running Tasks](/synapse/system-design-from-first-principles/patterns/long-running-tasks) |
| "Take a **lock**" | Is it **fenced**? What if the lock holder dies while holding it? TTL vs. lease? Deadlock between two locks? | [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) · [Dealing with Contention](/synapse/system-design-from-first-principles/patterns/dealing-with-contention) |
| "Use a **read replica**" | Read-your-writes consistency? How do you handle **replication lag**? Monotonic reads? What on failover? | [Replication](/synapse/system-design-from-first-principles/distributed-data/replication) · [Scaling Reads](/synapse/system-design-from-first-principles/patterns/scaling-reads) |
| "**Exactly-once**" | Exactly-once *delivery* or exactly-once *effect*? (Delivery is impossible; effect is idempotency + dedup.) Where does the dedup check live relative to the write? | [Idempotency & Exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once) |
| "It's **strongly consistent**" | Consistent how — linearizable, or just single-leader? What does that cost you in availability under partition (**CAP**)? Latency even without a partition (**PACELC**)? | [CAP & PACELC, Honestly](/synapse/system-design-from-first-principles/distributed-data/cap-and-pacelc-honestly) · [Linearizability & Ordering](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering) |
| "Wrap it in a **transaction**" | What isolation level? Does it span services (**distributed transaction / 2PC**)? Write skew? What if the coordinator crashes mid-commit? | [Transactions & Isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation) · [Distributed Transactions](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions) |
| "**Load balancer** in front" | L4 or L7? How does it health-check? Sticky sessions — and what breaks when a node dies holding state? | [Load Balancing & Gateways](/synapse/system-design-from-first-principles/building-blocks/load-balancing-and-gateways) |
| "**Fan-out** the writes" | Fan-out on write or on read? What's your plan for the **celebrity / mega-follower** case that makes write-fan-out explode? | [Fan-out: Push vs Pull](/synapse/system-design-from-first-principles/patterns/fan-out-push-vs-pull) |
| "I'll **estimate** the load" | Show the math. Where did the read:write ratio come from? Peak vs. average (what spike factor)? | [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) |

Notice the pattern. Nearly every row comes down to *"you named a benefit, so now tell me the cost, how it fails, and the edge case."* That's the entire game. The topics change, and the shape of the question doesn't.

### 🩹 When you're caught: the recovery flow

You *will* step into a trap in a real interview. Everyone does. What separates candidates is how they get out. If you defend a bad choice, go quiet, or bluff, one slip becomes a downward spiral. A calm recovery can even *raise* your score, because being wrong gracefully is itself a senior skill.

```mermaid
flowchart TD
    START["You realize you're in a trap<br/>(silence, a probe you can't answer,<br/>a choice that doesn't fit the NFRs)"] --> Q1{"Is it a genuine<br/>gap in knowledge,<br/>or just skipped depth?"}
    Q1 -->|Skipped depth| R1["Name it and go there:<br/>'Good question — let me actually<br/>work the eviction / shard key / semantics.'"]
    Q1 -->|Real gap| R2["Be honest, then reason:<br/>'I don't know the exact mechanism,<br/>but from first principles it must…'"]
    R1 --> Q2{"Does the design choice<br/>still fit the NFRs?"}
    R2 --> Q2
    Q2 -->|No| R3["Reverse deliberately:<br/>'Given the consistency requirement,<br/>this is the wrong call — I'll switch to…'"]
    Q2 -->|Yes| R4["Defend with the trade-off:<br/>'It fits because we chose availability<br/>over consistency here — accepted cost is…'"]
    R3 --> DONE["Probe converted to signal:<br/>drove it, reasoned it, tied it to requirements"]
    R4 --> DONE

    class START data
    class Q1,Q2 edge
    class R1,R2,R3,R4 svc
    class DONE async
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
```

Remember three steps: **name it, reason about it, and connect it to the requirements.** Changing a bad choice *because the requirements demand it* isn't weakness. It's the exact judgment that the interview tests.

---

## ⚖️ Trade-offs

The deepest trade-off in this lesson is **getting there first vs. time.** Ideally, you'd mention every trade-off without being asked. But you have about 45 minutes. So go deep on the *crux* (the double booking, the fan-out). Elsewhere, one line is enough: *"single Postgres here, and I'd add a replica for availability."* If you give every box the same attention, you're back in Trap 2.

| Move | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Pre-empt every follow-up | Maximum depth signal; interviewer trusts you fast | Time — you can't do this for every box | On the crux and on any SPOF on the critical path |
| One-line acknowledgement | Shows awareness cheaply; preserves time | Doesn't demonstrate deep mastery of that part | On peripheral / low-risk components |
| Wait to be asked | Lets the interviewer steer to what they care about | Cedes the driver's seat (Trap 8); each probe is "spent" reactively | Almost never by choice — only when genuinely unsure what they want |
| Reverse a stated choice | Demonstrates judgment tied to requirements | Small hit to momentum; looks bad if done without a reason | When a choice genuinely violates the NFRs |

---

## 🔢 Numbers that matter

This lesson is about interviews, so these numbers are about where your time and your points go. Treat them as *rules of thumb, not from source*.

- **You get ~35 minutes of technical content,** after introductions and questions. Following the [Delivery Framework](/synapse/system-design-from-first-principles/interview-playbook/delivery-framework), that's ~12 minutes for requirements, entities, and the API, 10–15 for the high-level design, and ~10 for deep dives. Stay lean early on, because most of the questions in the table above come in those last ten minutes.
- **The crux deserves most of your deep-dive time.** If you give all five boxes the same minutes, you've spent too little on the one that decides the interview (Trap 2).
- **One question that you can't answer rarely fails you. A *pattern* does.** The interviewer writes down *"went deep everywhere"* or *"stayed at the surface."* That's an overall impression, not a single miss.
- **What the traps cost you.** Trap 1 (optimizing too early) and Trap 2 (skipping the crux) are the expensive ones. They can eat 10 minutes or more. Traps 4 and 5 are cheap to avoid, at one sentence each, so falling into them is a waste.
- **Know a few read-to-write ratios,** so Trap 6 never catches you. Many content systems run around 100:1, like this book's [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster) design. The [URL shortener](/synapse/system-design-from-first-principles/case-studies/url-shortener) reaches roughly 5,000:1 with that lesson's estimates.

---

## 🏭 In production

This isn't an artificial ritual. An interview is a compressed **design review.** A staff engineer flags the same eight traps in a real design document. Interviewers look for them because they want the colleague who won't ship a single point of failure.

Here's how the traps show up as review comments:

- **"Add a cache," without its cost** → *"How do you clear it, and what happens when it's empty?"* In real life, this question is a postmortem. A cache gets wiped, every request hits the database at once, and the database falls over. Teams prevent it by combining identical requests, and by refreshing popular entries a little early. ([Caching](/synapse/system-design-from-first-principles/building-blocks/caching) covers both.)
- **A single point of failure** → *"What takes over when this dies? Have we tested it?"* An untested backup is worse than an interview mistake. The part that *"never fails"* takes down the service at 3 a.m. ([Resilience](/synapse/system-design-from-first-principles/production-engineering/resilience-and-incidents)).
- **A forgotten write path** → *"What did users see right after their own write, while the replicas were behind?"* Teams really do argue about this: *"it's a bug!"*, *"no, it's replication lag."*
- **"Exactly-once," with no explanation** → *"Show me the idempotency key, and where you check it relative to the write."* Payment systems live or die on this. Get it wrong, and you charge real people twice.

Interviewers ask these questions because production *punishes* the mistakes. When you answer before they ask, you show the instinct that keeps real systems running. The interview is the review, minus the pager.

---

## 🪤 Pitfalls & interview traps

There are also traps in *how you avoid traps*:

- **Reciting trade-offs without connecting them.** *"Caches cause stale data"* is trivia. Say *why it matters for this system's requirements*.
- **Analyzing everything and deciding nothing.** Some candidates fear Trap 5 so much that they discuss every trade-off of every box. Thinking ahead must end in a *choice*. Name the cost, and then commit.
- **Answering the *wrong* follow-up in advance.** You give a long speech on eviction for a cache that hardly matters, while the crux (the double booking) goes untouched. That's Trap 2 in disguise. Think ahead where it counts.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The most expensive trap is being sure of a wrong answer.** Interviewers forgive "I don't know the exact mechanism, but from first principles, it should work like X."

They do *not* forgive a confident claim that a distributed lock always keeps others out. The holder can freeze during a garbage-collection pause, its lock expires, and then two writers get in. (That's the [fencing token](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) problem.) A confident bluff turns a small gap into a loss of trust. When you don't know, *reason out loud*. It's a stronger signal than a wrong fact.

</div>

Here's the follow-up behind *this whole lesson*: **"You said you'd add a distributed lock. Walk me through what happens when the process that holds it freezes for 20 seconds."** A good answer sounds like this:

*"The lease expires, and another process takes the lock. Now two processes think that they hold it. So I need a fencing token, a number that goes up with every grant, and the storage layer has to check it."*

If that isn't what you'd say, you've found exactly the gap that this lesson exists to close.

---

## ✅ Check yourself

```quiz
{"prompt": "A candidate designing a news feed says: 'Reads are heavy, so I'll put everything behind Redis and add read replicas — that handles the scale.' They move on. Which trap is this, most precisely?", "options": ["Over-engineering for scale nobody asked for", "Just add a cache/replica without saying what it costs (and forgetting the write path)", "A single point of failure left unaddressed", "Not driving the interview"], "answer": "Just add a cache/replica without saying what it costs (and forgetting the write path)"}
```

```quiz
{"prompt": "You say 'I'll use a distributed lock so only one worker processes each job.' What is the single most likely follow-up an interviewer asks next?", "options": ["Which cloud provider's lock service?", "What happens if the lock holder dies or stalls while holding the lock — is it fenced?", "How many locks per second can it handle?", "Is the lock written in Redis or ZooKeeper?"], "answer": "What happens if the lock holder dies or stalls while holding the lock — is it fenced?"}
```

```quiz
{"prompt": "Thirty minutes into a Ticketmaster design, a candidate has built a polished event-browsing read path with caching and CDN, but has said almost nothing about how two users are prevented from booking the same seat. Which trap dominates here?", "options": ["Ignoring the non-functional requirements", "Premature optimization before a working design", "Hand-waving the actually-hard part (the crux)", "Over-engineering for scale nobody asked for"], "answer": "Hand-waving the actually-hard part (the crux)"}
```

```quiz
{"prompt": "An interviewer asks about your queue's failure handling and you realize you have no real answer. Which recovery is strongest?", "options": ["Confidently assert the queue 'just retries automatically' and move on", "Go quiet and wait for the interviewer to suggest something", "Say 'from first principles it must be at-least-once, so consumers need to be idempotent and I'd add a DLQ after N retries' and reason it through", "Change the subject to a part of the design you're more comfortable with"], "answer": "Say 'from first principles it must be at-least-once, so consumers need to be idempotent and I'd add a DLQ after N retries' and reason it through"}
```

<details>
<summary>You say "the system is strongly consistent." What are the two follow-ups you should already be answering, and where do they lead?</summary>

**1. "Consistent *how*?"** Do you mean linearizable, where every read sees the latest write, as if there were only one copy? Or do you just have a single leader, whose replicas may lag? Those are very different guarantees.

**2. "What does it cost?"** During a network partition, you give up availability to stay consistent (CAP). And *even without one*, strong consistency costs you latency. That's the second half of PACELC. ([CAP & PACELC](/synapse/system-design-from-first-principles/distributed-data/cap-and-pacelc-honestly) covers both.)

Name the kind and the price, and the question is closed.

</details>

<details>
<summary>Why is "exactly-once delivery" a trap phrase, and what should you say instead?</summary>

Across a network, you can't guarantee exactly-once *delivery*. The acknowledgment can always get lost, and then the sender has to send again.

What you build is an exactly-once *effect*. You use at-least-once delivery, and make the processing **idempotent**, with a deduplication key or a conditional write. Handling the same message again then changes nothing.

A plain "exactly-once" invites the question "delivery, or effect?" Say instead: "at-least-once delivery, with idempotent processing, so the *effect* happens once." You've answered the follow-up, and shown that you know the mechanism. See [Idempotency & Exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once).

</details>

<details>
<summary>You've been answering every question well but the interviewer seems lukewarm. What trap might you be committing that has nothing to do with correctness?</summary>

It's Trap 8: **not driving.** If you answer well but never suggest the next step, you look like someone who needs supervision.

The fix is to say your plan out loud. After each part, tell them what you'll do next, and *why*: "the interesting part is two people booking the same seat, so let me go there."

Owning the whiteboard is a signal of its own, apart from any technical answer. [Level Calibration](/synapse/system-design-from-first-principles/interview-playbook/level-calibration) shows how it maps to seniority, and you can train it with [The Practice Ladder](/synapse/system-design-from-first-principles/interview-playbook/practice-ladder).

</details>

---

## 🔬 PoC — Proof of concepts

The follow-up questions that expose a shallow answer are the same failure modes real systems hit —
so real write-ups are the best rehearsal:

- [awesome-scalability](https://github.com/binhnguyennus/awesome-scalability) — post-mortems and
  scaling stories; the *"what breaks at scale"* that every good follow-up is really probing for.
- [System Design Primer](https://github.com/donnemartin/system-design-primer) — the common trade-off
  tables, so you can pre-empt *"why not the other option?"* before it is asked.
- [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) — concise
  treatments of the topics interviewers most often pull a follow-up from.

---

## 📚 Sources

Original synthesis on interview delivery and calibration; this book's own framing.
