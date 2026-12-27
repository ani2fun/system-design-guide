---
title: "The Practice Ladder"
summary: "A structured plan to actually get good — a difficulty-ordered progression through the book's 13 case studies, a matrix mapping each to the patterns it drills, and a self-review loop for targeting your weak axis."
essential: true
---

# 🪜 The Practice Ladder

> **Prerequisites:** [The Delivery Framework](/synapse/system-design-from-first-principles/interview-playbook/delivery-framework), [Level Calibration](/synapse/system-design-from-first-principles/interview-playbook/level-calibration) | **You'll be able to:** build a concrete week-by-week study plan from the book's case studies, pick the *next* problem that stretches a specific weakness, and self-grade a practice attempt the way an interviewer would.

---

## 🤷 Why Bother?

You've finished the book. You understand replication, partitioning, contention, fan-out, idempotency, and the delivery framework. Then a stranger hands you a marker, and says *"design Uber."* Your mind goes blank. Your requirements sprawl. Forty minutes later, you have a diagram with no depth and no story.

That's the gap between *knowing* and *performing*. Reading about a distributed lock doesn't teach you to reach for one under time pressure. System design is a **skill**, and you build skills through deliberate practice, not by reading again. Most candidates fall into the trap of grinding. They do twenty random problems in a row, feel busy, and improve nothing, because they never find out *what* is weak.

This closing lesson is the cure. It turns thirteen of the book's case studies into a **ladder** from easy to hard, and labels each step with the patterns it trains. (The fourteenth, the [Synapse capstone](/synapse/system-design-from-first-principles/case-studies/synapse-capstone), is a tour of the platform you're reading.) Then it gives you a way to review yourself, so you know which step to take next. Beginners leave with a concrete plan. Experts leave with a way to find their single weakest skill, and train exactly that.

---

## 💡 Intuition first

Think about how you got good at something physical, like climbing or an instrument. You didn't start with the hardest route. You started with something that you could *almost* do, failed a few times, got it, and moved on to something slightly harder. You learn the most where it's *"hard enough that you sometimes fail, and easy enough that you sometimes succeed."* If it's too easy, you coast. If it's too hard, you flail and learn nothing.

The same is true here. **Don't start with Google Docs.** Its deep dive on collaborative editing will drown a beginner, and teach them only that they feel stupid. Start with the [URL shortener](/synapse/system-design-from-first-principles/case-studies/url-shortener), which has one interesting idea (scaling reads). Get the delivery framework right on it. *Then* add a second idea, and a third.

Here's the second intuition: **problems come in families.** Ticketmaster, Uber, and the rate limiter look like different products, but they train the *same* muscle: many people writing to the same thing at once. Suppose you fail that deep dive in a Ticketmaster practice.

*"Do Ticketmaster ten more times"* isn't the fix, because you'd just memorize it. Do its *sibling*, Uber. The same muscle has to work in a new costume, so you practice the skill instead of remembering the answer. The table below shows you the families.

---

## ⚙️ How it works

The ladder has three parts: a **climb** from easy to hard, a **table** that shows which case study trains which pattern, and a **map of the families**.

### ⛰️ The climb (easy → hard)

Each step adds roughly one new difficulty. Do each one as a timed practice interview, from beginning to end (see *Numbers that matter*). Run the full framework from [The Delivery Framework](/synapse/system-design-from-first-principles/interview-playbook/delivery-framework): requirements, core entities, API, high-level design, and deep dives.

```mermaid
flowchart TD
    classDef easy fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef mid  fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef hard fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef peak fill:#f3e8ff,stroke:#9333ea,color:#581c87;

    A["1. URL Shortener<br/>read scaling, ID gen"]:::easy
    B["2. Rate Limiter<br/>contention on counters"]:::easy
    C["3. News Feed<br/>fan-out push vs pull"]:::easy
    D["4. Dropbox<br/>large blobs, sync"]:::mid
    E["5. Ticketmaster<br/>distributed locks"]:::mid
    F["6. WhatsApp<br/>real-time at scale"]:::mid
    G["7. YouTube<br/>blobs + transcode pipeline"]:::mid
    H["8. Uber<br/>contention + geospatial"]:::hard
    I["9. Web Crawler<br/>coordination, long-running"]:::hard
    J["10. Ad-Click Aggregator<br/>streaming, exactly-once"]:::hard
    K["11. Job Scheduler<br/>leasing, many patterns"]:::hard
    L["12. Google Docs<br/>OT vs CRDT"]:::peak
    M["13. Stripe Payments<br/>ledger, idempotency"]:::peak

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K --> L --> M
```

- **The three green steps** are warm-ups, with one idea each. Use them to make the framework automatic.
- **The blue and orange steps** combine two or three patterns each.
- **The two purple steps** are the boss fights. Google Docs and Stripe are the longest and most senior problems here, so try them only when the middle of the ladder feels routine.

### 🧮 The matrix — pick the problem that stretches your weakness

This table is your main tool. Each row is one of the thirteen case studies. Each column is one of the eight patterns from the [Patterns module](/synapse/system-design-from-first-principles/patterns/scaling-reads). **● means that the pattern is a main deep dive, and ○ means that it plays a smaller part.** The last column names the *building block* that the case study is known for, when it isn't one of the eight patterns (such as real-time delivery, location search, or large files).

You can read it in two directions:

- **Down a column:** *"I'm weak on contention. Which problems train it?"* Follow the ● marks: Rate Limiter, Ticketmaster, Uber, and Job Scheduler.
- **Across a row:** *"What will Stripe make me practice?"* Sagas, idempotency, and change data capture (CDC), all together.

| Case study | Skill group | Rung | Reads | Writes | Contention | Fan-out | Sagas | Long-run | Idem. | CDC | Signature building block |
| --- | --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | --- |
| [URL Shortener](/synapse/system-design-from-first-principles/case-studies/url-shortener) | read-scaling | 1 | ● | | | | | | ○ | | Unique ID gen, base62, CDN |
| [Rate Limiter](/synapse/system-design-from-first-principles/case-studies/rate-limiter) | contention | 2 | ○ | ● | ● | | | | | | Atomic counters, Lua, token/leaky bucket |
| [News Feed](/synapse/system-design-from-first-principles/case-studies/news-feed) | read-scaling | 3 | ● | | | ● | | | | | Hot-key / celebrity mitigation |
| [Dropbox](/synapse/system-design-from-first-principles/case-studies/dropbox) | large-blobs | 4 | ○ | | | | | | | | Presigned URLs, chunked upload, sync |
| [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster) | contention | 5 | ● | | ● | | | | | | Distributed lock, real-time waiting room |
| [WhatsApp](/synapse/system-design-from-first-principles/case-studies/whatsapp) | real-time | 6 | | | | ○ | | | | | Real-time delivery, pub/sub, consistent hashing |
| [YouTube](/synapse/system-design-from-first-principles/case-studies/youtube) | large-blobs / pipeline | 7 | ● | | | | ○ | ● | | | Large blobs, transcoding DAG |
| [Uber](/synapse/system-design-from-first-principles/case-studies/uber) | contention | 8 | | ● | ● | | ● | | | | Geospatial indexing (geohash / quadtree) |
| [Web Crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler) | coordination | 9 | | | ○ | | ● | ● | | | Politeness, backoff, DLQ, visibility timeout |
| [Ad-Click Aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator) | streaming / counting | 10 | | ● | | | | | ● | ○ | Stream aggregation, batch-vs-stream, exactly-once |
| [Job Scheduler](/synapse/system-design-from-first-principles/case-studies/job-scheduler) | coordination | 11 | | ● | ● | | ○ | ● | ● | | Leasing, failure detection, partition keys |
| [Google Docs](/synapse/system-design-from-first-principles/case-studies/google-docs) | real-time | 12 | | | ○ | | | ○ | | | OT vs CRDT, stateful connection routing |
| [Stripe Payments](/synapse/system-design-from-first-principles/case-studies/stripe-payments) | money / idempotency | 13 | | | ○ | | ● | ● | ● | ● | Ledger modeling, event sourcing, reconciliation |

Three things stand out:

- **Contention shows up in the most case studies.** It's a main topic in four, and a smaller one in three more. That's no accident. Interviewers probe it hard, because it separates people who can *say* *"add a lock"* from people who can explain how the lock fails.
- **WhatsApp and Google Docs barely touch the eight patterns.** Their rows look almost empty, because real-time delivery is a building block and not a pattern. Those two teach a really different mechanism.
- **Job Scheduler and Stripe touch five patterns each.** They bring many skills together, which is why they sit near the top of the ladder.

### 👪 The skill groups (which problems are siblings)

When you find a weak spot, practice its *family*, not the one problem that you already saw. The thirteen case studies form seven families:

- **Scaling reads** — URL Shortener, News Feed. Far more reads than writes, caching, CDNs, and very popular items.
- **Contention** — Ticketmaster, Uber, Rate Limiter. Many writes to the same thing at once: locks, atomic operations, and optimistic concurrency.
- **Real-time** — WhatsApp, Google Docs. Connections that stay open, servers that push, and finding the right connection.
- **Large files and pipelines** — Dropbox, YouTube. Direct uploads to storage, presigned URLs, and processing in the background.
- **Streaming and counting** — Ad-Click Aggregator. Stream processing, exact vs. approximate counts, and batch vs. stream.
- **Coordination** — Web Crawler, Job Scheduler. Queues, leases, detecting failures, and long-running work.
- **Money and idempotency** — Stripe Payments. Ledgers, effects that happen exactly once, and sagas across outside systems.

---

## ⚖️ Trade-offs

When you plan your practice, you choose between **breadth and depth**: more problems lightly, or fewer problems deeply?

| Approach | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Breadth** — many problems, one pass each | Pattern-recognition speed; you have "seen something like this" for almost any prompt | Shallow deep dives; you can start any design but stall when pushed for detail | Your framework is solid but you freeze on unfamiliar prompts; interview is soon and broad |
| **Depth** — few problems, repeated with escalating deep dives | Genuine fluency on the patterns those problems drill; you can go three questions deep | Blind spots on problem types you skipped; risk of memorizing one design | You can start designs fine but crumble under "how would you handle X?" follow-ups |
| **Targeted (recommended)** — the matrix-driven loop below | Efficient: every rep closes a *diagnosed* gap | Requires honest self-review; slower to feel "productive" | Always, once you have done ~3 problems and know your weak axes |

Most candidates choose too much breadth, because it feels productive. Twenty finished problems look impressive. But an interviewer doesn't test how many you've *seen*. They test *how deep you go on the topic they happen to pick*. The targeted loop wins, because every session goes to a real, named weakness instead of a comfortable strength.

---

## 🔢 Numbers that matter

These are **rules of thumb, not from source**. Adjust them to your own pace.

- **Time per attempt:** **35–45 minutes** of design, plus **10–15 minutes** to review yourself. Don't skip the review, because that's where you learn. An attempt without it is worth roughly *half*.
- **Attempts per problem:** most people need **2–3 passes**, a few days apart. In the first, you learn the shape. In the second, the deep dives sink in. In the third, you can drive. After 3 or 4 passes on the *same* problem, you're memorizing, so switch to a sibling.
- **A realistic plan:** **13 problems × ~2 passes ≈ 26 attempts.** At 3–4 per week, that's about **7–9 weeks**. The green steps go quickly, so save your time for the orange and purple ones.
- **How deep to go:** on at least one deep dive per problem, be ready for **three follow-ups in a row**. Interviewers keep going (*"okay, now the lock service fails, and then what?"*) and stop when *you* stop. Your depth limit is your score. [Level Calibration](/synapse/system-design-from-first-principles/interview-playbook/level-calibration) shows how deep is enough for each level.

---

## 🏭 In production

Staff and principal engineers don't stop practicing when they get the job, because the skill fades without use. Here's how strong engineers keep it sharp, and it's worth copying:

- **They practice with a partner.** Many keep a regular session every week or two. One person designs, and the other plays the interviewer and *pushes for depth*. The interviewer learns a lot too. Watching someone get stuck teaches you what a good answer looks like. One good partner beats solo practice by far, because they ask the question that you'd have let yourself skip.
- **They read postmortems and engineering blogs.** The *"In production"* sections of this book point at real systems, such as Discord's message store, Uber's dispatch, and Stripe's ledger. A good postmortem is a free deep dive into how a design *really* fails at scale, which is exactly what senior interviews probe.
- **They treat design reviews as practice.** Every design document that you write or review counts. The best interviewees are usually the people who bring the same discipline to their daily work: requirements first, clear trade-offs, and named failures.
- **They come back to the deep dives.** Senior engineers think in *patterns*, not in *products*. Once *"contention"* is a clear idea in your head, you recognize it at once, whether the prompt is tickets, rides, or inventory, and you reach for the same tools. That transfer is the whole goal.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Practice fails silently in two ways:**

1. **Grinding without reviewing yourself.** You do problem after problem, and never look for the gap. You feel productive, and improve nothing. You keep practicing what you're already good at, and avoid what hurts.
2. **Memorizing answers instead of building the skill.** You do Ticketmaster five times, until you can recite the lock design. Then the interviewer asks for Uber, and you're helpless.

The cure for both is the same. After every attempt, name your weakest skill. Then practice a *sibling* problem, not the one you just did.

</div>

Watch out for these too:

- **Skipping the boring steps.** Google Docs sounds impressive. But if the framework isn't automatic yet, you'll spend that attempt fumbling with requirements, and learn nothing about collaborative editing. Earn the top of the ladder.
- **Doing only what you like.** If you're strong at scaling reads, another News Feed is a comfort blanket. You grow on the topics that you avoid. Use the table to find the empty columns in your own history.
- **Thinking in products.** You're learning the *pattern*. An interviewer can dress contention up as any product on earth. Learn to see through the costume, and the prompt stops mattering.
- **Practicing without a timer.** You'd never notice your worst habit, which is sprawl. Can you deliver a clear high-level design in ~20 minutes? Find out *before* the real interview, not during it.

---

## 🔁 The self-review loop

Run this loop after every attempt. It turns practice into skill.

```mermaid
flowchart LR
    classDef svc  fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;

    A["Attempt<br/>timed, end-to-end"]:::svc --> B{"Self-grade<br/>3 questions"}:::edge
    B --> C["Q1: Did I produce a<br/>working design?"]:::data
    B --> D["Q2: Did I drive it,<br/>or wait to be led?"]:::data
    B --> E["Q3: Did I go deep<br/>at least once?"]:::data
    C --> F["Name the weakest<br/>axis / pattern"]:::async
    D --> F
    E --> F
    F --> G["Pick next problem:<br/>a sibling in that<br/>skill group"]:::svc
    G --> A
```

The three questions match what interviewers really evaluate:

1. **Did I produce a working design?** Would this system, as you drew it, meet the requirements? If you missed one completely, your weak spot is *coverage*. Practice the first stage of the framework.
2. **Did I drive, or wait to be led?** Seniority means taking the initiative. You suggest the deep dives, name the trade-offs, and say *"the interesting problem here is X."* If you waited for questions, your weak spot is *ownership*. See [Traps & Follow-ups](/synapse/system-design-from-first-principles/interview-playbook/traps-and-followups).
3. **Did I go deep at least once?** Could you survive three follow-ups on one topic? If everything stayed shallow, your weak spot is *depth*. Choose a problem with a ● on the pattern that you avoided.

Whichever question you fail is your target. Pick the next problem to match, and climb.

---

## 🚀 Beyond the ladder: further practice

When you've finished the ladder, these fourteen classic prompts give you more variety. This book doesn't solve them for you. Each one trains a familiar pattern in a new costume, and they're grouped by the skill that they extend:

- **Contention and location:** local delivery (like Gopuff), Tinder, Yelp, and eBay. You'll meet inventory that must not go below zero, two people swiping at the same moment, and bids that race in an auction, which is one of the clearest examples of contention.
- **Real-time and feeds:** live comments on a livestream (a great way to practice pushing updates from the server), Robinhood, Instagram, and a news aggregator.
- **Long-running work, streaming, and counting:** LeetCode (running code in the background), a counter for the top K videos, Strava (which *turns the problem around*, and lets the phone do work to avoid scaling writes), and a price tracker (like CamelCamelCamel).
- **Search and caching:** post search for a social network (an inverted index, with search in two stages), and a distributed cache (very popular keys, and how eviction and expiry work inside).

Use them when the table shows a weak spot, and you've already done its siblings in the book. Try Robinhood and eBay after Stripe, because they take what you learned about money and consistency into new areas.

---

## ✅ Check yourself

```quiz
{"prompt": "You just bombed the deep dive on Ticketmaster: you said 'add a lock' but couldn't reason about what happens when the lock service crashes mid-hold. What should your NEXT practice problem be?", "options": ["Ticketmaster again, until you memorize the lock design", "Uber — a sibling in the contention group that drills the same muscle in a new costume", "Google Docs, to move up the ladder", "News Feed, because you're comfortable with it"], "answer": "Uber — a sibling in the contention group that drills the same muscle in a new costume"}
```

```quiz
{"prompt": "You're brand new to system-design interviews and want to start practicing. Which problem should be your FIRST attempt?", "options": ["Stripe Payments — start with the hardest to stretch yourself", "Google Docs — collaborative editing is impressive", "URL Shortener — a single-idea design explicitly aimed at a junior audience", "Uber — it's the most commonly asked"], "answer": "URL Shortener — a single-idea design explicitly aimed at a junior audience"}
```

```quiz
{"prompt": "Counting both ● and ○ in the matrix, which pattern appears in the MOST case studies?", "options": ["Fan-out: push vs pull", "Event-driven / CDC", "Dealing with contention", "Long-running tasks"], "answer": "Dealing with contention"}
```

```quiz
{"prompt": "In the self-review loop, you produced a design that met all requirements and you went deep on caching — but you realize you spent the whole session reacting to the interviewer's questions instead of proposing deep dives yourself. Which axis is weak?", "options": ["Coverage — you missed a requirement", "Depth — you never went deep", "Ownership — you didn't drive the design", "Nothing — reacting to questions is correct"], "answer": "Ownership — you didn't drive the design"}
```

<details>
<summary>You've done a problem 4 times and can now recite the design perfectly. Is that good practice? What should you do next?</summary>

No, you've fallen into the memorization trap. *Reciting* one design isn't the same as *working out* a design for a prompt you've never seen. A perfect Ticketmaster won't help when the interviewer asks for Uber.

After about 3–4 passes, once it feels like remembering and not like thinking, switch to a **sibling in the same family** (Ticketmaster → Uber or Rate Limiter). You then have to *transfer* the skill to something new, instead of replaying an answer.
</details>

<details>
<summary>Why does the matrix bother distinguishing "skill group" from the individual case study? Isn't "design Uber" the thing you practice?</summary>

You're learning the **pattern**, not the product. An interviewer can dress contention up as concert tickets, ride matching, a flash sale, or an auction. It's the same problem in a different costume.

- If you practice "products," you need to have seen that exact product before.
- If you practice "patterns," you recognize contention at once, whatever the prompt, and reach for the same tools.

The families push you toward patterns, and that's what carries over to the real interview.
</details>

<details>
<summary>You have two weeks and can only do about 8 attempts. How should you spend them?</summary>

Don't try to cover all 13. Work in two steps:

1. **Find your weak spots (~3 attempts).** Do one problem from each family that you know least, perhaps contention, real-time, and coordination.
2. **Go deep on them (~5 attempts).** Spend the rest on the one or two weakest families, with sibling problems and the extra prompts above.

Depth where you're weak beats a shallow pass over all thirteen.
</details>

---

## 🔬 PoC — Proof of concepts

This lesson is a practice plan; the natural companion is a large, free bank of problems to work
through in order:

- [System Design Primer](https://github.com/donnemartin/system-design-primer) — the exercises with
  worked solutions, the backbone of any practice ladder.
- [awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) —
  a broad, categorized problem set to climb once the primer's exercises are comfortable.
- [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) — read-through
  material to fill a gap the moment a practice problem exposes one.

---

## 📚 Sources

Original synthesis on interview delivery and calibration; this book's own framing.
