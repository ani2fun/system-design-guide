---
title: "Level Calibration"
summary: "The same question is graded differently for a mid, senior, and staff candidate. Learn the four dimensions interviewers score, how the bar rises with seniority, and how to self-diagnose where you are."
essential: true
---

# 🎚️ Level Calibration

> **Prerequisites:** [The Delivery Framework](/synapse/system-design-from-first-principles/interview-playbook/delivery-framework), [Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements) | **You'll be able to:** name the four competencies every rubric scores; predict how a mid, senior, and staff answer to the *same* question differ; self-diagnose your level and deliberately signal the next one.

---

## 🤷 Why Bother?

Two candidates walk out of the same interview, *"Design Dropbox,"* with almost the same boxes on the whiteboard. One gets a strong hire, and the other gets rejected. Both designs worked. So what separated them?

The uncomfortable truth is that **a system design interview has no single passing bar.** The question stays the same, and the bar moves with the level you're interviewing for. A design that earns a mid-level engineer a clear pass is a *disappointment* from a staff candidate. The interviewer doesn't grade the whiteboard by itself. They compare it with what they expect at one specific level.

People get this wrong in both directions:

- **Junior candidates** draw more and more boxes, because they think that breadth is the goal. They never go deep enough to look senior.
- **Experienced engineers** prepare too little, because they expect their years to *"show."* They spend forty minutes on a solid but generic design, and lose points for never going deep on anything.

Neither one asked *what *"good"* looks like at the level they were aiming for*. This lesson makes that moving bar visible, so you can aim at it on purpose.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

This lesson describes four scored skills, and a mix of breadth and depth for each level: 80/20, 60/40, and 40/60. These are this book's own rules of thumb for how interviewers think. No company publishes them as official cutoffs. The lessons that follow use them too.

</div>

---

## 💡 Intuition first

Forget scoring for a second. Imagine that you're the interviewer, and at the end you have to complete one sentence: *"I would trust this person to own \_\_\_\_ on my team."* Fill in the blank, and you've basically found the level.

- **Mid-level:** *"a well-defined feature, with guidance."* You need to believe that they can take a clear problem, build something that works, and think well when you point at a weak spot. You expect to lead them there. You're the senior engineer, and they're pairing with you.
- **Senior:** *"an entire component or service, on their own."* You need to believe that they'll drive the design without you, go really deep where it matters, and see problems of scale, failure, and consistency before you ask. You're a peer looking over their shoulder, not a guide.
- **Staff:** *"an unclear problem that touches many teams, and the people around it."* You need to believe that they'll take a vague prompt, find the hard part faster than you did, make a debatable choice, and defend it. They connect the design to the people who'll run it. You're a colleague being convinced, and sometimes taught.

Notice what changed along the way. It isn't *whether* they produced a working design, because everyone must. It's **how much they drove, how deep they went, and how much uncertainty they could handle.** That's the whole game. The rest of this lesson puts precise words to those three shifts.

---

## ⚙️ How it works

Every company writes its own scoring guide, but the guides are strikingly similar. They come down to **four skills**:

1. **Problem Navigation.** Can you take a big, unclear problem, break it into pieces, pick the *important* ones, and work through them? This is often the most important skill, and the one that most candidates struggle with. *They fail by* not asking enough about the requirements, spending time on the trivial parts, or getting stuck with no way forward.
2. **High-Level Design.** Can you solve each piece, and fit the pieces into one coherent system? This shows how well you understand the core concepts. *They fail by* not knowing a concept well enough to use it, ignoring scale and performance, or drawing *"spaghetti"* that works but that nobody can follow.
3. **Technical Excellence** (sometimes called *"technical depth"*). Do you know today's technologies, and how to apply them? *They fail by* not knowing what exists, not knowing how it fits *this* problem, or missing common patterns.
4. **Communication and Collaboration.** The interview is a sample of what it's like to work with you. Can you explain complex ideas clearly, take feedback well, and solve the problem together? *They fail by* being unclear, getting defensive, or disappearing into details and leaving the interviewer behind.

The four skills are the same at every level. What changes is **the bar for each one**, and above all the balance between breadth (touching every part of the system) and depth (getting to the bottom of the hard parts).

Here's the ladder. Each step *keeps everything below it*, and adds something new:

```mermaid
flowchart TD
    subgraph MID["Mid-level — build it, with guidance"]
        M1["Produces a working design that meets<br/>functional requirements"]
        M2["Sound fundamentals: knows what each<br/>component does when asked"]
        M3["Drives the early game; interviewer<br/>takes the wheel for deep dives"]
    end
    subgraph SEN["Senior — own a service, independently"]
        S1["Everything in Mid, PLUS:"]
        S2["Drives the whole interview end-to-end"]
        S3["Goes genuinely deep on 1-2 areas"]
        S4["Handles non-functionals proactively —<br/>scale, failure, consistency"]
    end
    subgraph STAFF["Staff+ — absorb ambiguity, lead"]
        T1["Everything in Senior, PLUS:"]
        T2["Finds the truly hard part fast"]
        T3["Makes &amp; defends contentious trade-offs"]
        T4["Connects design to org &amp; operational reality;<br/>treats interviewer as a peer"]
    end
    MID --> SEN --> STAFF

    class M1,M2,M3 svc
    class S1,S2,S3,S4 edge
    class T1,T2,T3,T4 data
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
```

The most important thing on this ladder is that **the floor never moves.** From mid-level to staff, everyone must deliver a working design that meets the requirements. The most common way to *fail*, at any level, is not getting there.

Usually the approach had no structure, which is exactly what the [Delivery Framework](/synapse/system-design-from-first-principles/interview-playbook/delivery-framework) fixes. Seniority is what you build *on top of* that floor. It doesn't replace it. A dazzling deep dive into consensus, with an incomplete design, is a rejection at every level.

Here are the bars side by side. Read each column as *"what a passing answer looks like at this level"*:

| Dimension | Mid-level | Senior | Staff+ |
| --- | --- | --- | --- |
| **Problem Navigation** | Scopes requirements with prompting; may need the interviewer to surface the interesting parts | Independently identifies and prioritizes the important pieces | Finds the *truly* hard part fast in an ambiguous prompt; may re-steer the whole conversation toward it |
| **High-Level Design** | Functional design; components are abstractions they have surface familiarity with | Solid design plus advanced principles (blob storage, CDNs) applied correctly | Design is a vehicle for judgment; breezes the routine parts to spend time on what's interesting |
| **Technical Excellence** | Knows *what* each component does when probed | Deep, hands-on knowledge in 1-2 areas; can justify trade-offs from experience | Practical, battle-tested knowledge; knows which tech to use in practice, not just theory |
| **Communication** | Communicates clearly; may pair with the interviewer | Articulates pros/cons of choices; proactive about bottlenecks | Treats the interviewer as a peer; can teach, can defend, can be convinced |
| **Who drives** | Mixed — drives early, interviewer drives deep dives | Candidate drives end-to-end | Candidate drives; interviewer intervenes only to *focus*, never to *steer* |
| **Proactivity** | Reactive to probing questions; reasons well when prompted | Anticipates challenges, suggests improvements unprompted | Anticipates *and* preemptively solves; independently recognizes core challenges |

Candidates misjudge two rows most often: **who drives**, and **proactivity**. Suppose that a senior candidate waits to be asked *"how would you scale the reads?"* They've already signaled mid-level, however good the answer is. The *timing* is the signal. Did you bring it up, or did the interviewer have to pull it out of you?

---

## ⚖️ Trade-offs

The central trade-off is **breadth versus depth**, and your target level decides the balance. You have about 45 minutes. You can touch more of the system, or go deeper into fewer parts. You can't do the most of both.

This rule of thumb is easy to remember:

| Level | Breadth | Depth | What it means in the room |
| --- | --- | --- | --- |
| **Mid-level** | ~80% | ~20% | Cover the whole system at a high level; go deep only where the interviewer pushes you |
| **Senior** | ~60% | ~40% | Complete design, then a real deep dive into the 1-2 areas that matter most |
| **Staff+** | ~40% | ~60% | Breeze the routine parts; spend the majority of your time in the hard, interesting depths |

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Insight.** Depth isn't "more boxes." It means going to the *bottom* of one box:

- how it fails;
- what you considered and rejected, and *why*;
- exactly what it means for consistency or durability;
- which technology you'd use, and how it behaves under load.

A staff candidate spends 60% of the interview in three or four dives like that. A mid-level candidate spends 20%, because the interviewer led them there.

</div>

You can get it wrong in both directions:

| You over-invest in... | You signal... | Because... |
| --- | --- | --- |
| **Breadth** (all breadth, no depth) | *below* your target if you're senior/staff | You proved you can name components, not that you can reason about them under pressure — the exact thing seniority is supposed to add |
| **Depth** (deep dive before a working design exists) | *no-hire at any level* | You violated the floor — an incomplete design fails everyone, and a premature deep dive is how you run out of clock before finishing |

The art is in the *order*. First reach a complete, working high-level design, which protects the floor. Then spend what's left on depth, as much as your level calls for. The [Delivery Framework](/synapse/system-design-from-first-principles/interview-playbook/delivery-framework) follows exactly that order.

Here's the same 45 minutes, divided in three ways:

```d2
direction: right
classes: {
  breadth: {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  depth:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
mid: Mid-level {
  b: "Breadth ~80%" {class: breadth}
  d: "Depth ~20%" {class: depth}
}
senior: Senior {
  b: "Breadth ~60%" {class: breadth}
  d: "Depth ~40%" {class: depth}
}
staff: "Staff+" {
  b: "Breadth ~40%" {class: breadth}
  d: "Depth ~60%" {class: depth}
}
mid -> senior -> staff: "bar rises" {style.stroke: "#6b7280"}
```

As you move up, the blue block (breadth) shrinks, and the orange one (depth) grows. Neither one disappears. Even a staff candidate needs enough breadth to finish the design. Even a mid-level candidate needs *some* depth, to prove that the boxes aren't just names.

---

## 🔢 Numbers that matter

These are this book's rules of thumb, not hard cutoffs.

- **Breadth and depth: 80/20 → 60/40 → 40/60,** for mid, senior, and staff. They're the core of this lesson. Memorize them, and use them to plan your time.
- **The clock: ~45 minutes.** From the [Delivery Framework](/synapse/system-design-from-first-principles/interview-playbook/delivery-framework): requirements ~5 min, core entities ~2, API ~5, high-level design ~10–15, and deep dives ~10. Your level shifts the last two. A staff candidate shortens the high-level design to win time for depth, and a mid-level candidate does the opposite.
- **Deep dives: 1–2 areas at senior, and 3–4 at staff.** A senior candidate goes deep where they have real experience. A staff candidate handles several, and chose them on purpose.
- **Where you'll meet this interview.** Most entry-level roles have *no* system design round. It appears at mid-level, and it's the *norm* from senior up. If you're interviewing for a senior role, assume that this round decides the outcome.

Here's how the split plays out for *"Design Dropbox"* ([Dropbox](/synapse/system-design-from-first-principles/case-studies/dropbox)). The level names are Meta's `[web: levels.fyi]`, as an illustration, because ladders differ between companies:

- **Mid (E4):** Defines a clean API and data model, and draws a design that handles uploading, downloading, and sharing. We *don't* expect them to bring up pre-signed URLs or splitting files into chunks. We do expect them to find their way there when the interviewer points out that each file travels through the servers for nothing.
- **Senior (E5):** Moves quickly through the high-level design, to leave time for *uploading large files*. They compare several options and reach a reasoned choice. Many will name multipart upload, and explain how it works.
- **Staff+:** Goes deep on the complex situations, perhaps steers toward the part that they find most interesting, and explains the trade-offs easily, as one colleague to another.

It's the same question, with three completely different uses of the same 45 minutes.

---

## 🏭 In production

Interview scoring stands in for what companies need at each level. It shifts between companies and interviews in ways worth knowing.

**The *type* of interview changes the emphasis:**

- **Product design** (*"design the backend for Slack"*) leans on problem navigation and high-level design.
- **Infrastructure design** (*"design a rate limiter"* or *"design a message broker"*) goes deeper in the stack. Consensus, durability, and low-level details count much more, so the bar for depth rises for everyone.
- **Object-oriented or low-level design** and **frontend design** are different again. They score class structure or client architecture, not distributed backends.

**Levels map to each company's own ladder.** *"E4 / E5"* is Meta's. Google uses L3 to L7 and up, Amazon has SDE I to III and then Principal, and so on. (Ladders vary and change over time.) Mid, senior, and staff are the portable version. When a recruiter tells you a level, translate it into *"am I being graded at 80/20, 60/40, or 40/60?"*

**You can move up or down a level in the interview.** Many companies interview you for a target level. A strong performance can move you *up*, and a weak one can bring an offer one level *down*. Here's a typical example. A staff candidate produces a clean, complete, senior-quality design, but never finds the truly hard part. They get hired as senior, and not at the level they walked in for.

**Some questions have a ceiling.** *"Design a URL shortener"* and *"Design LeetCode"* are on the easier side. Staff candidates rarely get them, because there isn't enough hard material to fill 60% of an interview. Interviewers choose open problems for them, such as a real-time system with heavy contention, because those *have room*. If you get an *"easy"* question in a senior interview, create the depth yourself. Find the scaling limit, the consistency edge case, or the way it fails. The interviewer is waiting to see whether you can.

---

## 🪤 Pitfalls & interview traps

Most traps here come from *aiming at the wrong bar*, or from breaking the floor while chasing the ceiling.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Three warning signs limit your score at *any* level.** Any one of them can turn a hire into a rejection, however deep you went elsewhere:

- **No working design.** You never reached a complete solution. It's the most common cause of failure, and everything else comes second.
- **No structure.** You jump around, add scope, or get stuck. The interviewer can't follow you, and can't tell whether you'd be lost on a real problem.
- **Waving away the hard part.** "And then we just cache it," with no mechanism, no trade-off, and no thought about failure. That's fatal from senior up, because the hard part *is* the interview.

</div>

Then there are traps tied to a level:

- **The senior who stays broad.** You give a solid tour of the whole system, and never go deep. That's a *mid-level* answer with senior years on the résumé. *Fix:* choose your 1–2 deep dives *deliberately*, and announce them.
- **The early diver.** You find the interesting part in minute 8, and dive in before the design works. Time runs out with half a system. *Fix:* protect the floor. Finish the high-level design, *then* go deep.
- **The quiet expert.** You clearly know a lot, but you wait to be asked. Every insight that the interviewer has to pull out of you is proactivity that you didn't show, and that's what separates the levels. *Fix:* say what you're *about* to check (*"before I move on, let me test the write path with one very busy partition"*).
- **The defensive candidate.** You treat feedback as an attack, and argue. That sinks your communication score, and reads as *"hard to work with,"* which hurts far beyond this interview.
- **Names instead of depth.** Listing Kafka, Redis, Cassandra, and Flink is breadth. Depth is *why this one, how it behaves under load, and what breaks*. Interviewers probe exactly here ([Traps & Follow-ups](/synapse/system-design-from-first-principles/interview-playbook/traps-and-followups)).

---

## ✅ Check yourself

```quiz
{"prompt": "Two candidates design the same feed system. Candidate A cleanly covers ingestion, storage, fan-out, and delivery at a high level, and answers deep questions well *when asked*. Candidate B covers the same components but proactively stops to say 'the hard part here is fan-out for celebrity accounts — let me go deep on that' and works through several approaches unprompted. Both produced a working design. What most likely distinguishes B as the stronger *senior* answer?", "options": ["B drew more components than A", "B independently drove the interview and went deep proactively, rather than waiting to be led", "B used more brand-name technologies", "B finished faster than A"], "answer": "B independently drove the interview and went deep proactively, rather than waiting to be led"}
```

```quiz
{"prompt": "A candidate targeting Staff+ finds the interesting distributed-locking problem in minute 8 and spends the next 30 minutes deep in it — brilliantly. But they never completed a high-level design covering the full set of functional requirements. What's the most likely outcome?", "options": ["Strong hire — depth is what staff is graded on", "No-hire or down-level — they violated the floor by never delivering a working design", "Strong hire — staff candidates are allowed to skip the high-level design", "It depends entirely on how good the locking discussion was"], "answer": "No-hire or down-level — they violated the floor by never delivering a working design"}
```

```quiz
{"prompt": "Which breadth/depth split best matches a senior-level candidate?", "options": ["~80% breadth / ~20% depth", "~60% breadth / ~40% depth", "~40% breadth / ~60% depth", "~50% breadth / ~50% depth"], "answer": "~60% breadth / ~40% depth"}
```

```quiz
{"prompt": "You're handed 'Design a URL shortener' in a senior loop — a question often considered on the easy side. What's the best calibration move?", "options": ["Answer at mid-level depth since the question is easy", "Rush through it to prove you find it trivial", "Manufacture depth yourself — surface the scaling wall, hot-key problem, or consistency edge case the interviewer is waiting to see you find", "Ask for a harder question"], "answer": "Manufacture depth yourself — surface the scaling wall, hot-key problem, or consistency edge case the interviewer is waiting to see you find"}
```

<details>
<summary>You keep passing the "does it work?" bar but getting "leaning no-hire" at senior. What's the most likely gap, and how do you fix it?</summary>

You're probably clearing the floor (a working design), but delivering only *breadth*: a solid tour with little depth, and little that you brought up yourself. That's a mid-level signal. Two fixes:

1. **Announce your depth.** After the high-level design, name the 1–2 hardest parts, and say that you'll go deep on them. Then go to the bottom: what you rejected, how it fails, and how the technology behaves under load.
2. **Move your insights *earlier*.** Being proactive is about timing. Mention the busy partition, the consistency edge case, or the scaling limit *before* the interviewer asks.

Depth and initiative are the entire difference between mid and senior.

</details>

<details>
<summary>How do you self-assess which level you're currently performing at, and deliberately level up?</summary>

Do a full 45-minute problem, alone or with someone, and record it. Grade yourself on the four skills with the table above, and ask three questions:

1. *Did I drive, or did the interviewer?* If they found the interesting parts, you're at mid-level.
2. *Did I get to the bottom of anything, or just touch everything?* All breadth is mid-level. One or two real dives is senior. Several deliberate ones, plus finding the hardest part quickly, is staff.
3. *Did I volunteer my insights?* Those count. The ones that someone had to pull out of you don't.

Then work on the specific gap:

- **To reach senior,** practice driving and going deep.
- **To reach staff,** practice uncertainty. Take open prompts, race to find the single hardest part, and defend a debatable choice.

The fastest feedback comes from mock interviews with a senior engineer who can tell you which bar you're hitting. See [The Practice Ladder](/synapse/system-design-from-first-principles/interview-playbook/practice-ladder).

</details>

---

## 🔬 PoC — Proof of concepts

Depth is calibrated by comparison — read enough real designs and the expected level for each seniority
becomes concrete:

- [awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) —
  case studies at varying depth, useful for seeing what *"goes one level deeper"* actually looks like.
- [awesome-scalability](https://github.com/binhnguyennus/awesome-scalability) — real engineering
  write-ups; the senior-level detail (trade-offs, failure modes, numbers) that calibration rewards.
- [System Design Primer](https://github.com/donnemartin/system-design-primer) — the breadth baseline
  every level is expected to cover before depth is judged.

---

## 📚 Sources

Original synthesis on interview delivery and calibration; this book's own framing.
