---
title: "The Delivery Framework"
summary: "The full, canonical way to drive a 45-minute system-design interview end to end — five stages, their minute budgets, what to write on the board, and how to steer the deep dives."
essential: true
---

# 🗺️ The Delivery Framework

> **Prerequisites:** [The Interview at 10,000 Feet](/synapse/system-design-from-first-principles/foundations/the-interview-at-10000-feet), [Thinking in Trade-offs](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs) | **You'll be able to:** run all five stages of a design interview on the clock; know what to write on the board and say aloud at each; recover when you fall behind; and choose deep dives that signal your level.

---

## 🤷 Why Bother?

The most common reason that mid-level candidates fail a system design interview isn't a lack of knowledge. They never deliver a complete, working system in the time they have. On the feedback form, it appears as *"time management,"* and it quietly ends more interviews than any gap in distributed-systems theory.

The cause is blunt. You usually don't need to work twice as fast. You spent your few minutes on the wrong things, and polished one clever corner while the rest of the board stayed blank.

You've already seen this framework from 10,000 feet, in the Foundations module: five stages, a clock, and one rule for finding your way. This lesson is the full version, the one that you run under pressure. It answers the questions that the preview left open:

- What do I physically write on the board at each stage?
- What do I *say* while I write it?
- What do I do when I'm eight minutes behind?
- How do I pick deep dives that make a staff engineer nod instead of shrug?

By the end, you should be able to walk into any product design interview and drive it from start to finish, without ever wondering *"what now?"*

---

## 💡 Intuition first

Take away the nerves, and a design interview is teamwork with a stopwatch. The interviewer plays a colleague who's sketching a system with you. Their real product is a recommendation, hire or don't hire, and they have to defend it to others with concrete evidence. So your job isn't *"know things."* It's to *produce evidence*, on a clock, for the few skills on their list: finding your way through the problem, high-level design, technical excellence, and communication.

The framework makes you produce that evidence in the right order. Think of the whiteboard as a map that you're drawing. A mapmaker doesn't draw one mountain range in loving detail before the coastline exists. They sketch the whole country first, and then add detail where the land is interesting.

1. **Requirements** decide *which country you're mapping*.
2. **Core entities** name *the places on it*.
3. **The API** draws *its borders*.
4. **The high-level design** fills in *the whole coastline*.
5. **Deep dives** zoom in on *the two or three interesting mountain ranges*.

Work in that order, and you always have a complete map to hand over, whenever the clock runs out.

There's a second benefit, and people underrate it: the framework catches you when you freeze. Nearly everyone freezes at some point. Here, each stage feeds the next.

Requirements lead to entities, entities lead to the API, and the API leads to the design. When your mind goes blank, look at the last thing you wrote. It tells you what to do next.

---

## ⚙️ How it works

The framework has five stages, plus one optional extra. Each has a time budget, something concrete that you leave on the board, and something to say while you draw. Here's the whole arc:

```mermaid
flowchart TD
    Q["Prompt: 'Design X'"]:::client
    R["1 · Requirements · ~5 min · clock 0–5<br/>BOARD: two short lists — functional (top 3)<br/>+ non-functional (3–5, quantified)"]:::edge
    E["2 · Core entities · ~2 min · clock 5–7<br/>BOARD: bulleted nouns — User, Tweet, Follow"]:::edge
    A["3 · API · ~5 min · clock 7–12<br/>BOARD: one endpoint per functional requirement"]:::edge
    DF["Optional · Data flow · ~5 min<br/>data-processing systems only<br/>BOARD: numbered pipeline of steps"]:::async
    H["4 · High-level design · ~10–15 min · clock 12–27<br/>BOARD: boxes + arrows that satisfy every endpoint,<br/>key fields next to each datastore"]:::svc
    D["5 · Deep dives · ~10 min · clock 27–37<br/>BOARD: targeted edits — caches, shards, queues —<br/>that satisfy the non-functional requirements"]:::data

    Q --> R
    R --> E
    E --> A
    A --> H
    A -.->|"data-processing only"| DF
    DF -.-> H
    H --> D
    D -.->|"behind? finish skeleton first"| H

    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
```

### 📝 Stage 1 — Requirements (~5 minutes)

You write two short lists, and nothing else.

**Functional requirements** are sentences that start with *"users should be able to…"* Treat it like a conversation about the product. Ask pointed questions (*"does the system need to support X?"*, *"what happens when Y?"*), and settle on the **top three**. This is the most important habit of the whole stage, because the rest of the interview exists to deliver this list. Every extra item is a promise that you now have to keep. Many of these systems have dozens of features. Find the three that matter, and leave the rest. Interviewers score how well you prioritize.

**Non-functional requirements** are sentences that start with *"the system should be…"*: available or consistent, fast, able to grow, durable. They earn their place only if they have *numbers*, and are *specific to this system*. *"Low latency"* is filler, because nearly every system wants that. *"Show the feed in under 200 ms"* and *"scale to 100M+ daily active users (DAU), and prefer availability over consistency"* are real constraints, and they'll drive your deep dives.

Run through a mental checklist, and pick the **3–5** that shape *this* design ([Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements) helps you sharpen them):

- consistency or availability (CAP);
- scale, and the ratio of reads to writes;
- latency of the expensive operations;
- durability and fault tolerance;
- security and legal rules.

What you say here matters. Announce that you'll postpone the math: *"I'll skip the estimates for now, and do the math later, where a number would change the design."* Interviewers hear maturity, not avoidance. If you calculate traffic and storage only to conclude *"so, it's a lot,"* you've shown nothing.

### 🧱 Stage 2 — Core entities (~2 minutes)

Take two minutes, and write a list of nouns. For a system like Twitter: `User`, `Tweet`, `Follow`. This isn't a database schema, so resist listing columns. You don't know yet what you'll need. It's much cheaper to add fields later, next to the database, when the design shows what each request reads and writes.

Say so out loud: *"Here's my first list of entities. I'll add fields as the design tells me what each request touches."* One quiet signal hides here. Some interviewers watch whether you choose *good names*, because clear names hint at clear thinking.

### 🔌 Stage 3 — API (~5 minutes)

Now define the contract between your system and its clients. Usually that's one endpoint per functional requirement. Default to **REST**, with plural nouns (`POST /tweets`, `POST /users/{userId}/follows`).

Choose GraphQL only when very different clients need to shape their own data, and RPC or gRPC only for internal calls where speed is critical ([API Design](/synapse/system-design-from-first-principles/foundations/api-design) covers the choice). Don't overthink it. The protocol is rarely the point.

Say two things while you write:

1. **Connect each endpoint to the requirement that it serves,** so the interviewer sees the match.
2. **Show the one security habit that interviewers always notice.** Identity comes from the **sign-in token**, never from an ID in the request body. That's why the tweet endpoint has no `userId` in its body, while the follow endpoint has one in its *path*. The person acting is the signed-in user. The person being followed is just a parameter.

*(An optional extra: data flow, ~5 minutes. Use it only for systems that process data, such as a web crawler or an analytics pipeline. Before you draw boxes, list the steps from input to output: fetch pages → parse HTML → extract links → remove duplicates → store → repeat. Most interviews don't need it.)*

### 🏗️ Stage 4 — High-level design (~10–15 minutes)

Now you draw boxes and arrows: clients, load balancers, services, databases, caches, queues. Build the design **one endpoint at a time**, until it serves the API that you just wrote. This is the core of the interview, and the stage where most candidates quietly succeed or quietly fail.

**Be aggressively minimal.** Build the *simplest complete system* that meets the **functional** requirements, and nothing more. While you draw, you'll keep seeing places that beg for a cache, a queue, or a shard. **Don't add them yet.** Say the magic sentence: *"I'd probably want a cache here to speed up reads. Let me note it, and come back in the deep dives."* Leave a small mark on the board, and keep going. Adding complexity now is the fastest way to run out of time with half a system.

**Keep telling the story of the data.** For each endpoint, follow the request from the client to the response, and say what *changes*: which row you write, which cache you clear, which queue gets a message. When a request reaches the database, write the two or three *relevant* fields next to it. Skip `name`, `email`, and `password_hash`, because the interviewer assumes those. Write the ones that matter to *this* design, such as `Tweet.createdAt` for ordering the feed. With the fields next to their database, the schema is easy to change as you go.

### 🤿 Stage 5 — Deep dives (~10 minutes)

You have a complete, working design on the board. Spend the last stretch making it *good*:

- meet each non-functional requirement;
- handle the edge cases;
- find and fix the bottlenecks;
- answer the interviewer's questions.

For a system like Twitter, now is the time for feed fan-out (push or pull) and caching, the interesting problems that you walked past on purpose. Each deep dive is a small edit to the diagram, not a new drawing.

*Who starts* the dives is the clearest sign of seniority in the whole interview. A mid-level candidate may wait for a *prompt*: the interviewer points at the single database, and asks *"how does this hold at 100M DAU?"* A senior candidate finds the two or three sharpest problems, and *leads* the discussion, using the list from stage 1. There's more on this below.

---

## ⚖️ Trade-offs

Minutes are the scarce resource, and how you spend them is a design decision, perhaps the most important one you make. One sentence governs it: **breadth first, then depth where the interesting problems are.** Everything below follows from that.

| Where you can spend the minute | Gives you | Costs you | Spend it here when |
| --- | --- | --- | --- |
| Breadth first, targeted depth after (the framework) | A complete working system by ~minute 27, then depth where it counts | Discipline — you must walk past fascinating problems and note them | Default, always |
| Depth first on the first hard problem | An early depth signal | The most common failure mode: clock dies before a complete system exists | Only if the interviewer explicitly steers you there |
| Extra requirements / longer entity list | Feels thorough | Prioritization is scored *down*; every requirement is a promise | Never — three functional, 3–5 non-functional, stop |
| Up-front capacity math | The comfort of an old ritual | ~5 minutes to conclude "it's a lot," changing nothing | Only when the number changes the architecture (e.g. does the top-K heap fit on one node?) |
| A second or third deep dive | More technical-excellence evidence | Risk of running the clock out mid-thought | After the first dive lands cleanly and a working design is already on the board |

How much depth is *"enough"* depends on your level, and the next section puts numbers on it. The order never changes, at any level.

---

## 🔢 Numbers that matter

These are the budgets for a standard 45-minute interview. They work only if you keep stages 1–3 lean, so that stages 4 and 5 get most of the time.

| Quantity | Value |
| --- | --- |
| Requirements | ~5 min (cumulative 0–5) |
| Core entities | ~2 min (5–7) |
| API | ~5 min (7–12) |
| Data flow (optional, data-processing only) | ~5 min |
| High-level design | ~10–15 min (12–27) |
| Deep dives | ~10 min (27–37) |
| Functional requirements to commit to | top 3 |
| Non-functional requirements | 3–5, quantified |
| Breadth : depth mix, mid-level | ≈ 80 : 20 |
| Breadth : depth mix, senior | ≈ 60 : 40 |

The budgets add up to about 32–37 minutes, not 45, and that's on purpose. *Rule of thumb, not from source:* a *"45-minute"* interview gives you about 35–40 minutes of design, after introductions, clarifying the prompt, and your own questions at the end. Treat the difference as a buffer, not as time to fill. ([Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) covers how to estimate, and the figures worth memorizing.)

The other number to remember is a checkpoint: **by about minute 27, you should have a complete, working high-level design on the board.** If you don't, you're behind, and the way back is always the same. Stop adding, finish the skeleton, and shorten the deep dives. A simple, complete design beats a deep, partial one every time, because *"no working system"* usually means *"no offer."*

---

## 🏭 In production

The framework isn't a rigid script. Real interviewers bend it in two ways, and adjusting to them live is itself a senior skill.

**By type of interview.** Ask early, *"is this more of a product design or an infrastructure design?"*, and adjust your budgets:

- *Product design* (*"design Slack's backend,"* *"design a news feed"*) is the most common, and exactly what this framework targets. It has many requirements, and its deep dives cover scaling and data modeling.
- *Infrastructure design* (*"design a rate limiter,"* *"design a message queue"*) goes deeper in the stack. The functional requirements are often thin. The interview lives in the non-functional ones: consensus, durability, partitioning, and exactly-once behavior. Shorten stages 1–3, and let the deep dives dominate.
- *Object-oriented design* (common at Amazon) and *frontend design* are different games, and this book doesn't cover them.

**By level and company.** Design interviews are rare for entry-level roles, common at mid-level, and standard for senior and staff. Everyone must deliver a complete working system. What changes is the depth:

- A **mid-level** candidate runs about 80% breadth and 20% depth, and may be *prompted* into every deep dive.
- A **senior** candidate runs closer to 60/40, and *leads* the dives.
- A **staff** candidate is also judged on finding the bottleneck that *isn't* obvious, and on operational reality: how things fail, what they cost, how you migrate, and how far damage spreads.

Companies weigh the four skills differently, but they look for much the same ones. The goal never changes. Give the interviewer enough concrete evidence to walk into the meeting and *argue* for hiring you.

**The best sign that you've learned the framework is that you stop thinking about it.** A musician who has practiced scales doesn't count notes. You run the stages without effort, and your attention goes to the design and the interviewer. You practice that in the case studies, because each one runs all five stages. [URL Shortener](/synapse/system-design-from-first-principles/case-studies/url-shortener) is the cleanest place to start. [News Feed](/synapse/system-design-from-first-principles/case-studies/news-feed) and [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster) show the framework under pressure, where your choice of deep dives carries the interview.

### 🎚️ Steering the deep dives — the seniority lever

The stages and the clock get you a pass. What separates the levels is which two or three problems you *choose* to open, and why.

The senior move is to take the dives from the non-functional requirements that you wrote in stage 1, and to say so: *"I said availability over consistency, and feeds under 200 ms. The tension between those two is in the fan-out, so let me start there."* That one sentence shows problem navigation, technical excellence, and communication at once. It's also why five minutes of requirements quietly decide how good your deep dives are, twenty minutes later.

Here's how to decide whether the design is ready for a dive, and which one to open first:

```mermaid
flowchart TD
    S["Working high-level design on the board?"]:::client
    S -->|"No"| F["Finish the skeleton first.<br/>Note interesting problems, keep drawing."]:::data
    S -->|"Yes"| C["Clock check"]:::edge
    C -->|"Behind (past ~30 min)"| T["Pick ONE highest-impact dive.<br/>Land it cleanly, then stop."]:::data
    C -->|"On budget"| N["List NFRs still unproven"]:::edge
    N --> P["Pick the dive with the<br/>highest ratio of<br/>signal to time"]:::svc
    P --> W["Which NFR does it satisfy?<br/>Say it out loud, then edit the diagram."]:::svc
    W --> L["Interviewer engaged & time left?"]:::edge
    L -->|"Yes"| N
    L -->|"No"| Z["Summarize trade-offs,<br/>invite their probes."]:::client
    F --> C

    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
```

Notice that the loop returns to your list of requirements each time. Every dive has an anchor. While the interviewer stays engaged, you go back for the next most important one. That's the difference between *showing depth on demand* and *talking about caches in general*.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The classic failure: depth before a working skeleton.** Candidates add caches, queues, and shards to a half-drawn design, and run out of time with no complete system to show. No complete system usually means no offer.

When you spot the interesting problem in stage 4, *say it aloud, mark it on the board, and keep drawing the skeleton.* Dive only when the whole thing works from end to end.

</div>

The other traps cost less one by one, but they add up:

- **A long list of requirements.** Ten features instead of three hurts you, because interviewers score how you prioritize, and every extra one is a promise.
- **Non-functional requirements without numbers.** *"It should be scalable"* is filler. Attach a number, and name the part of the system.
- **Math for show.** Five minutes of traffic and storage math that ends in *"it's a lot"* earns nothing. Save it for the decision that needs it.
- **A full schema in stage 2.** You'd be guessing, and you'd throw it away. Columns belong next to the database, once the design shows what each request touches.
- **Talking over the interviewer.** You lose twice. They can't ask what they need to, and your collaboration score drops. Leave room, and treat every interruption as a gift, because it tells you what they want to see.
- **An unfamiliar whiteboard tool.** Ask the recruiter which one you'll use, and practice on it. Fumbling with it live costs real minutes.

The subtlest trap is taking the framework too seriously. It's scaffolding, not a cage. If the interviewer says *"skip the API, I want to see the storage layer,"* follow them at once. Their direction always outranks the framework. If you stubbornly finish your stage while they wait, you show poor collaboration, which is the opposite of what the structure is for.

---

## ✅ Check yourself

```quiz
{"prompt": "You're 28 minutes into a 45-minute product-design interview. Your high-level design is only about two-thirds drawn — several API endpoints still have no backing components. You've just thought of an elegant sharding scheme. What does the delivery framework say to do?", "options": ["Start the sharding deep dive while the idea is fresh", "Finish wiring up the remaining endpoints into a complete working skeleton first, then dive", "Go back and add two more non-functional requirements to justify the sharding", "Do capacity estimation to prove sharding is needed"], "answer": "Finish wiring up the remaining endpoints into a complete working skeleton first, then dive"}
```

```quiz
{"prompt": "Two candidates deliver complete, working designs for the same prompt. What most distinguishes the senior candidate's performance in the deep-dives stage?", "options": ["Naming more technologies during the high-level design", "Finishing the requirements stage in under three minutes", "Proactively identifying and leading the two or three sharpest dives from their own non-functional list, at roughly a 60/40 breadth-to-depth mix", "Writing a more complete database schema during core entities"], "answer": "Proactively identifying and leading the two or three sharpest dives from their own non-functional list, at roughly a 60/40 breadth-to-depth mix"}
```

```quiz
{"prompt": "During stage 4, you realize a read-through cache would help feed latency, but you're only halfway through drawing the design. What's the framework-correct move?", "options": ["Add the cache and its invalidation logic now, while you remember the details", "Say 'I'd add a cache here for read latency' aloud, write a marker on the board, and keep building the skeleton", "Stop and recompute QPS to size the cache", "Remove feed latency from your non-functional requirements to simplify"], "answer": "Say 'I'd add a cache here for read latency' aloud, write a marker on the board, and keep building the skeleton"}
```

```quiz
{"prompt": "The prompt is 'design a distributed rate limiter' — an infrastructure-design interview. How should you rebalance the standard budgets?", "options": ["Spend longer on functional requirements, since infra systems have the most features", "Compress requirements, entities, and API, and let deep dives on algorithms, consistency, and durability dominate the clock", "Skip the high-level design entirely and go straight to deep dives", "Keep the exact same budgets as a product-design interview"], "answer": "Compress requirements, entities, and API, and let deep dives on algorithms, consistency, and durability dominate the clock"}
```

<details>
<summary>You glance at the clock: it's minute 32 and your high-level design still has a gap. How do you recover?</summary>

1. **Stop adding, and finish the skeleton.** Give every functional requirement at least a box and an arrow, even a rough one. A simple, complete design scores far better than a deep, partial one.
2. **Say what you're doing.** "Let me make sure that the whole thing works from end to end. Then I'll take the most important piece deeper with the time left."
3. **Pick exactly one deep dive,** the one from your non-functional list that matters most, and finish it cleanly.
4. **Name what you'd do next.** Even without doing them, listing the other dives shows that you see them.

</details>

<details>
<summary>Mid-way through your high-level design, the interviewer interrupts: "How would this hold up at 100M DAU?" What now?</summary>

Answer briefly, and don't get defensive. Questions are how interviewers collect evidence, and they score how you respond.

1. Point at what breaks, such as the single database.
2. Name the kind of fix: sharding, read replicas, or a cache.
3. Offer a path: "Can I finish the working design, and make scaling the first deep dive?"

If they'd rather go deep right now, follow them. Their direction outranks the framework. Either way, you've shown that you can see the bottleneck, and that's most of what the question tested.

</details>

<details>
<summary>When is up-front capacity estimation actually worth five of your minutes?</summary>

Only when the number would change the architecture.

Take a system that finds the top K trending topics. The number of different topics decides whether the counting fits on one machine, or must be split across many. That estimate reshapes the design, so it earns its minutes. "100M DAU, so lots of traffic" changes nothing, and earns none.

At the requirements stage, say that you'll do the math at the decisions that need it. Interviewers hear maturity.

</details>

---

## 🔬 PoC — Proof of concepts

There is no code for a *delivery framework* — the *"proof"* is worked examples that apply the same
requirements → estimate → API → high-level → deep-dive arc this lesson teaches:

- [System Design Primer](https://github.com/donnemartin/system-design-primer) — full worked designs
  (Pastebin, Twitter timeline, web crawler) you can trace the framework through, step by step.
- [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) — a linear
  course that models the same structured walk end to end.
- [awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) —
  problems, patterns and case studies to rehearse the framework against.

---

## 📚 Sources

Original synthesis on interview delivery and calibration; this book's own framing.
