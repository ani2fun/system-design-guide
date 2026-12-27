---
title: "The Interview at 10,000 Feet"
summary: "The five stages of a design interview, their minute budgets, what interviewers score at each stage, and the one navigation rule everything else depends on."
essential: true
---

# 🛩️ The Interview at 10,000 Feet

> **Prerequisites:** [Thinking in Trade-offs](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs) | **You'll be able to:** name the five stages of a system-design interview and the minutes each deserves; explain what the interviewer is collecting evidence of at each stage; navigate breadth-first and choose where your depth goes.

---

## 🤷 Why Bother?

**The most common reason candidates fail a system-design interview is not a knowledge gap.**

They fail to deliver a working system before the time runs out. On the feedback form, it shows up as the vague phrase *"time management."* The pattern is blunt and clear. You usually don't need to work twice as fast. You spent your minutes on the wrong things.

**That has an uncomfortable implication for this book.**

You can absorb every later lesson on replication, consensus, and caching and still walk out with a reject. The interview is not a quiz. It's a timed exercise in building something coherent while somebody grades how you build. Think of a cooking contest: knowing a hundred recipes doesn't help if no plate reaches the judges when the clock stops.

Most lessons in this book have a *"Pitfalls & interview traps"* section. Those sections assume you already know the arena: the stages, the clock, and what the person across the table is writing down. This lesson is that map, kept deliberately short. The full treatment, with level calibration, follow-up traps, and a practice ladder, lives in the Interview Playbook module at the end of the book.

---

## 🗺️ Intuition first

**Strip away the nerves, and a design interview is a simulation.**

For forty-five minutes, someone pretends to be a colleague sketching a system with you. Their real deliverable is not your diagram. It is a hire/no-hire recommendation that they must defend with evidence. So your job is not *"know things."* It is to generate that evidence, on a clock, across the handful of competencies on their rubric.

**Think of the whiteboard as a map you are drawing.**

A mapmaker doesn't ink one mountain range in loving detail before the coastline exists. They sketch the whole territory first, then add detail where the terrain is interesting. The delivery framework below applies that discipline to design:

1. Establish what you are building (requirements).
2. Name the things in it (entities).
3. Define how the outside world talks to it (API).
4. Draw the whole working system (high-level design).
5. Only then, zoom into the two or three places where the hard problems live (deep dives).

The framework has a second, underrated benefit: it gives you something to fall back on. Nearly everyone is nervous. Because each stage's output feeds the next, you always know the next move, even when your mind goes blank.

---

## ⚙️ How it works

This book's interview guidance follows one framework. It has five stages plus one optional insert:

```mermaid
flowchart TD
    Q["Interview prompt: design X"]:::client
    R["1 · Requirements · ~5 min<br/>functional + non-functional"]:::edge
    E["2 · Core entities · ~2 min<br/>first-draft nouns"]:::edge
    A["3 · API · ~5 min<br/>the contract"]:::edge
    DF["Optional · Data flow · ~5 min<br/>data-processing systems only"]:::async
    H["4 · High-level design · ~10–15 min<br/>boxes and arrows that satisfy the API"]:::svc
    D["5 · Deep dives · ~10 min<br/>NFRs, bottlenecks, interviewer probes"]:::data

    Q --> R
    R --> E
    E --> A
    A --> H
    A -.-> DF
    DF -.-> H
    H --> D

    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
```

### 📋 1. Requirements (~5 minutes)

You write two lists, both short.

**Functional requirements** are *"users should be able to…"* statements: the core features. Ask targeted questions as if you were talking to a product manager, and settle on the **top three**. The rest of the interview exists to satisfy exactly the list you write here.

**Non-functional requirements** are *"the system should be…"* statements: availability vs consistency, scale, latency. They only count if they are quantified and specific to *this* system. *"Low latency search, under 500 ms"* says something; *"the system should be low latency"* says nothing. Pick the 3–5 that will actually shape the design. ([Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements) shows you how to sharpen them.)

**What the interviewer scores:** prioritization. Top companies directly evaluate whether you can find what matters and ignore the rest.

**What's missing on purpose:** capacity estimation. Skip the up-front math, announce that you will calculate when a number would change a decision, and move on.

### 🧩 2. Core entities (~2 minutes)

Write a first-draft list of nouns. For a Twitter-like system, that's `User`, `Tweet`, `Follow`.

This is not a schema, because you don't yet know what you don't know. Fields are cheaper to add later, next to the database, once the high-level design shows what each request reads and writes.

Take two minutes. There's also one subtle signal here: some interviewers quietly watch whether you choose good names.

### 🔌 3. API (~5 minutes)

The API is the contract between your system and its users, and it usually maps one endpoint to each functional requirement. Default to REST with plural resource nouns, and reach for GraphQL or RPC only with a reason. ([API Design](/synapse/system-design-from-first-principles/foundations/api-design) covers the decision.)

Interviewers notice one security detail in particular. Identity comes from the auth token, never from a user-supplied ID in the request body. A hotel checks your ID at the desk; it doesn't take your word for which room is yours.

*(Optional insert: for data-processing systems, such as a web crawler or an analytics pipeline, spend ~5 minutes listing the data flow before drawing boxes. That's the sequence of transformations from input to output. Skip it for everything else.)*

### 🏗️ 4. High-level design (~10–15 minutes)

Draw boxes and arrows that satisfy the API, and build them up endpoint by endpoint. As you go, narrate how data flows and what state changes with each request.

The goal is a *simple, complete, working* system that meets the functional requirements, and nothing more. While you draw, you will spot places begging for caches, queues, and shards. Say so aloud, write a marker, and keep moving.

**What the interviewer scores:** whether you can break the problem into pieces and put the pieces together coherently. (*"Spaghetti design"* is a named failure mode.) They are not scoring whether version one is clever.

### 🤿 5. Deep dives (~10 minutes)

Now strengthen the skeleton:

- satisfy the non-functional requirements;
- handle edge cases;
- hunt for bottlenecks;
- respond to the interviewer's probes.

For a Twitter-like design, feed fan-out and caching strategy live here. They are the interesting problems you walked past earlier.

**The seniority signal** is who *initiates* the dives. Interviewers expect to prompt a mid-level candidate. They expect a senior one to find the dives and lead them unprompted.

### 📘 Where this book fits

The stages map cleanly onto the modules of this book:

- **Foundations** (this module) gives you the requirements vocabulary and numbers sense for stage 1.
- **Data Foundations, Distributed Data, and Building Blocks** are your depth: the material that stages 4 and 5 draw on.
- **Patterns** are pre-packaged deep dives: reusable solution shapes for the problems stage 5 keeps surfacing.
- **Case Studies** are full practice runs, every stage end to end, thirteen times.
- **The Interview Playbook** expands this summary into the full treatment.

---

## ⚖️ Trade-offs

Minutes are the scarce resource, so where you spend them is itself a design decision.

> The one navigation rule: **breadth first, then depth where the interesting problems are.** Everything else follows from it.

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Breadth first, targeted depth after (the framework) | A complete working system by ~minute 30, then depth evidence where it counts | Discipline — you must walk past fascinating problems and note them for later | Default, always |
| Depth first on the first hard problem | Early depth signal | The most common failure: the clock dies before a complete system exists | Only if the interviewer explicitly steers you there |
| Breadth only, thin everywhere | A complete but shallow tour | Deep dives are where senior signal lives; this caps your level | Salvage move when the clock has collapsed — finish working, then deepen as time allows |
| Up-front capacity math | Comfort of older guides' ritual | ~5 minutes to conclude "so… it's a lot," changing nothing | Only when the number would change the architecture |

How much depth is *"enough"* depends on your level, which is the 80/20 vs 60/40 split below.

---

## ⏱️ Numbers that matter

These are the framework's budgets for a standard 45-minute slot. The discipline is to keep stages 1–3 lean, so stages 4–5 get the majority of the clock.

| Quantity | Value |
| --- | --- |
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| Data flow (optional, data-processing systems) | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10 min |
| Functional requirements to commit to | top 3 |
| Non-functional requirements | 3–5, quantified |
| Breadth : depth mix, mid-level | ≈ 80 : 20 |
| Breadth : depth mix, senior | ≈ 60 : 40 |

The stage budgets sum to roughly 32–37 minutes, not 45, and that slack is deliberate. Rule of thumb, not from source: a *"45-minute"* interview yields about 35–40 minutes of actual design time after introductions and closing questions.

For the estimation technique and the latency/capacity figures worth memorizing, see [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).

---

## 🏭 In production

**How do real interviewers calibrate?**

Every company writes its own rubric, but across companies those rubrics converge on four competencies. The stages of the framework exist to generate evidence for them:

- **Problem navigation:** break the problem down, prioritize, and don't get stuck. This one often carries the most weight. Requirements and entities feed it.
- **High-level design:** solve the pieces and put them together. The high-level design stage feeds it.
- **Technical excellence:** know and apply real technologies and patterns. The deep dives feed it.
- **Communication & collaboration:** explain clearly, and take feedback without getting defensive. The whole conversation feeds it.

The top-level goal is disarmingly simple: give the interviewer enough confidence to argue for hiring you.

**Calibration varies along two axes.**

**Level.** Design interviews are rare for entry-level roles, common at mid-level, and the norm at senior. Everyone must deliver a complete working system. A mid-level candidate might do it at roughly 80% breadth / 20% depth, while a senior candidate runs closer to 60/40. Interviewers also expect seniors to *lead* the deep dives rather than be prompted into them.

**Interview type.** Companies, and even individual interviewers, run the loop differently:

- **Product design** (*"design Slack's backend"*) is the most common shape, and it's what this framework targets.
- **Infrastructure design** (*"design a rate limiter"*) shifts the emphasis deeper in the stack, toward system-level topics like consensus and durability.
- **Object-oriented design** (an Amazon staple) and **frontend design** are different games, and this book does not cover them.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The classic failure: depth before a working skeleton.** Candidates layer caches, queues, and shards onto a half-drawn design. It's the single most common way to run out of clock with no complete system to show, and no complete system usually means no offer. Note the interesting problem, finish the skeleton, then dive.

</div>

The other traps cost less, but they add up.

- **A requirements laundry list.** Listing ten features instead of three actively hurts. Prioritization is being scored, and every extra requirement is a promise to keep.
- **Unquantified non-functional requirements.** *"It should be low latency"* is filler. Put a number and a subsystem on it.
- **Capacity-math theater.** Computing QPS and storage up front, only to conclude *"it's a lot,"* burns five minutes and produces zero signal.
- **A full schema during core entities.** This is guesswork done too early. Columns belong next to the database, once the design shows what each request touches.
- **Talking over the interviewer in deep dives.** This loses twice. They have specific signals to collect, and a monologue gives up both their probes and the collaboration points.
- **An unfamiliar whiteboard.** Ask the recruiter which **whiteboarding tool** you'll use, so you aren't fumbling with a new canvas on the clock.

---

## ✅ Check yourself

```quiz
{"prompt": "Twenty minutes into a 45-minute interview, you have requirements, core entities, and an API sketched. What does the delivery framework say to do next?", "options": ["Deep dive into caching and sharding while momentum is high", "Draw the high-level design, satisfying your API endpoint by endpoint", "Do back-of-envelope capacity estimation for storage and QPS", "Write out the full database schema with every column"], "answer": "Draw the high-level design, satisfying your API endpoint by endpoint"}
```

```quiz
{"prompt": "Ten minutes in, while sketching a Twitter-like design, you spot the genuinely interesting problem: feed fan-out for users with millions of followers. What is the framework-correct move?", "options": ["Dive in now — depth signal is worth more than a finished skeleton", "Note it aloud and in writing, finish the working high-level design, then lead your deep dives with it", "Ignore it — deep dives are the interviewer's job to direct", "Restart requirements to add a fan-out requirement"], "answer": "Note it aloud and in writing, finish the working high-level design, then lead your deep dives with it"}
```

```quiz
{"prompt": "A mid-level and a senior candidate both deliver complete, working designs for the same question. What most separates the senior performance?", "options": ["Naming more technologies in the high-level design", "Finishing the requirements stage faster", "A deeper breadth-to-depth mix (roughly 60/40 vs 80/20) and proactively leading the deep dives", "Listing more core entities up front"], "answer": "A deeper breadth-to-depth mix (roughly 60/40 vs 80/20) and proactively leading the deep dives"}
```

<details>
<summary>When is up-front capacity estimation actually worth five of your minutes?</summary>

Only when the number would change the design.

Take a top-K trending-topics system, which finds the K most popular topics. The estimated number of topics decides whether a min-heap (a structure that keeps the smallest item on top) fits on one instance or must be sharded across many. That estimate reshapes the architecture, so it earns its minutes. *"100M DAU, so lots of QPS"* changes nothing.

At the requirements stage, say that you'll do math at the decision points that need it. Interviewers read that as maturity, not evasion.

</details>

<details>
<summary>Mid-way through your high-level design, the interviewer interrupts: "How would this hold up at 100M DAU?" What now?</summary>

Answer briefly and directly, without getting defensive. Probes are how interviewers collect signal, and they score your response to feedback under communication and collaboration.

1. Point at where the skeleton breaks (say, the single database).
2. Name the category of fix (sharding, caching, replicas).
3. Then offer: "Can I finish the working design and make scaling the first deep dive?"

If they'd rather go deep now, follow them. An interviewer's redirect outranks the framework every time.

</details>

---

## 🔬 PoC — Proof of concepts

Open-source collections that mirror this lesson's map of the whole field. They're good for a second pass
over any topic here:

- [System Design Primer](https://github.com/donnemartin/system-design-primer) — the most-referenced
  single index of the topics, with diagrams and worked examples.
- [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) — a linear,
  readable course covering the same ground end to end, if you prefer prose to a wiki.
- [awesome-scalability](https://github.com/binhnguyennus/awesome-scalability) — the real-world
  engineering write-ups and post-mortems behind each concept, from companies that hit the limits.

---

## 📚 Sources

Original synthesis on interview delivery; this book's own framing.
