---
title: "Multi-step Processes & Sagas"
summary: "Coordinate a business operation that spans many services and can fail partway, using compensating actions and durable workflows."
essential: true
---

# 🧵 Multi-step Processes & Sagas

> **Prerequisites:** [Distributed Transactions](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions), [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers) | **You'll be able to:** design a compensating action for each step of a multi-service operation; choose between orchestration and choreography; and explain why a durable workflow engine survives crashes that would corrupt a naive coordinator.

---

## 🤷 Why Bother?

Book a vacation: reserve a flight, then a hotel, then a rental car. That's three separate providers with three separate systems. Now the car company has nothing available on your dates. What happens to the flight and hotel you already booked?

**This shape is everywhere once you look.**

- Place an order, and the system must reserve inventory, charge the card, then dispatch a courier.
- Onboard an employee, and it must create an identity, set up a laptop, and enroll them in payroll.

The user thinks of each as a single act: *"book my trip,"* *"place my order."* Underneath, it's a sequence of steps against different services. Any step can fail after the earlier ones have succeeded.

If you come from a single database, your instinct is to wrap the whole thing in a transaction. You `BEGIN`, do all three, and `COMMIT`. If anything fails, you `ROLLBACK`, and it's as if nothing happened. That instinct is right, but here it's unavailable.

The flight, hotel, and car live in three databases owned by three companies, and no shared `BEGIN`/`COMMIT` spans them. The airline committed your seat when its API returned 200. It has no idea your car booking failed later, and it won't undo the seat for you.

So you're left holding a half-finished operation: money moved, a seat held, and no clean way back. The multi-step process pattern is how you finish or safely unwind these operations when a single transaction is impossible. Its most common form is the **saga**.

---

## 💡 Intuition first

**Why can't you stretch one ACID transaction across all three services?**

The [distributed transactions](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions) lesson covers this in full, but here is the short version. The classic tool is **two-phase commit (2PC)**. A coordinator asks every participant *"can you commit?"* Only if all say yes does it tell them to commit.

It works, but it has a vicious failure mode. A participant that has voted *"yes"* and hasn't heard the final decision is **in doubt**. It can't commit, because the coordinator might have aborted.

It can't abort, because the coordinator might have committed. So it *waits*, holding its locks the entire time. If the coordinator crashes, those locks can be held for minutes or even indefinitely, and large parts of the system freeze.

That fragility is why teams avoid 2PC across services. Across *organizations*, it's essentially never available. The airline won't join your transaction protocol and let your coordinator lock its inventory rows. DDIA makes the same point about payments: you can't simply wrap two services' tasks in one database transaction, and you may also depend on third-party gateways you don't control <abbr title="[DDIA2 p. 188]">[i]</abbr>.

**The saga gives up on a global rollback and replaces it with a plan.**

1. Break the operation into a series of **local transactions**. Each one is a normal, committed transaction inside a single service.
2. For each local transaction, define a **compensating action** that undoes its meaning.
3. Run the steps forward, one at a time.
4. If a step fails, run the compensations for the completed steps, backward.

Booked the flight and hotel, but the car failed? Cancel the hotel, then cancel the flight. You never had atomicity, but you reach *eventual* consistency. The operation either fully happens or is fully undone, just not instantly, and without holding locks.

**The crucial shift in thinking: a compensation is not a rollback.** A rollback erases uncommitted changes, so nobody ever saw them. A compensation runs *after* the original step committed and became visible. The seat really was reserved. The card really was charged. You can't un-charge a card; you issue a **refund**, a new transaction that brings the net effect back to zero. It's the difference between erasing a pencil mark and sending a correction letter. Most of the hard design work comes from this distinction.

---

## ⚙️ How it works

A saga is an ordered list of steps `T1, T2, … Tn`. Each is a local transaction, paired with a compensation `C1, C2, … Cn`, where `Ci` undoes the meaning of `Ti`.

- **When everything works,** the saga runs `T1 → T2 → … → Tn` and finishes.
- **When some `Tk` fails,** it runs `C(k-1) → C(k-2) → … → C1`, compensating the completed steps in reverse order, and reports failure.

Reverse order matters. Later steps may depend on earlier ones, so you unwind in the opposite direction from how you built up.

Here is an order-fulfillment saga where the third step fails and triggers compensations:

```mermaid
sequenceDiagram
    autonumber
    participant O as Order Saga
    participant I as Inventory Service
    participant P as Payment Service
    participant S as Shipping Service

    O->>I: T1 reserve inventory
    I-->>O: reserved (committed)
    O->>P: T2 charge card
    P-->>O: charged (committed)
    O->>S: T3 book courier
    S-->>O: FAILED no capacity

    Note over O,S: step 3 failed — compensate completed steps in reverse
    O->>P: C2 refund the charge
    P-->>O: refunded (new committed txn)
    O->>I: C1 release the reservation
    I-->>O: released
    O-->>O: saga ended: order cancelled
```

Notice that `C2 refund` is a brand-new committed transaction, not an undo of `T2`. The money left the customer's account when `T2` committed, so the only honest correction is to send it back.

### 🎼 Two ways to coordinate

Something has to decide the order of steps, react to each result, and run the compensations when a step fails. There are two ways to structure that, and choosing between them is the central design decision of this pattern.

**Orchestration is a conductor.** A single component, the **orchestrator**, is in charge. It calls `T1`, waits for the result, calls `T2`, and so on. On failure, it walks back through the compensations. The orchestrator holds the workflow logic, and the participating services just do what they're told and report back. A workflow engine like Temporal gives you this.

**Choreography is a dance with no conductor.** Each service reacts to an event, does its step, and emits an event for the next one:

1. The Order service emits `OrderPlaced`.
2. Inventory reacts, reserves stock, and emits `InventoryReserved`.
3. Payment reacts, charges the card, and emits `PaymentCharged`.
4. Shipping reacts.

On failure, a service emits a failure event (`ShippingFailed`), and the earlier services treat it as their cue to compensate. The workflow logic is *spread* across the services and the [event bus](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc). No single place knows the whole plan.

```d2
direction: right

classes: {
  svc:   {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  async: {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

orchestration: "Orchestration (central coordinator)" {
  orch: "Orchestrator" {class: svc}
  inv1: "Inventory" {class: svc}
  pay1: "Payment" {class: svc}
  shp1: "Shipping" {class: svc}
  orch -> inv1: "1 do step"
  inv1 -> orch: "2 result"
  orch -> pay1: "3 do step"
  pay1 -> orch: "4 result"
  orch -> shp1: "5 do step"
  shp1 -> orch: "6 result"
}

choreography: "Choreography (events, no coordinator)" {
  bus: "Event bus" {class: async}
  inv2: "Inventory" {class: svc}
  pay2: "Payment" {class: svc}
  shp2: "Shipping" {class: svc}
  inv2 -> bus: "InventoryReserved"
  bus -> pay2: "reacts"
  pay2 -> bus: "PaymentCharged"
  bus -> shp2: "reacts"
  shp2 -> bus: "ShippingFailed"
  bus -> pay2: "compensate"
  bus -> inv2: "compensate"
}
```

**The honest trade is visibility versus coupling.**

- **Orchestration gives you visibility.** The whole workflow is written down in one place. You can read it, log its state, and answer *"where is order 12345 right now?"* with a single query. The cost is a central component that every step flows through. It can become a bottleneck, and you must run and scale it.
- **Choreography gives you loose coupling.** There's no central bottleneck, and services connect only through events. The cost is that the workflow exists only as the sum of who subscribes to what. To add a fourth step, you edit several services' subscriptions. To debug a stuck order, you piece its path together from events across services.

Beyond three or four steps, *"where is this order?"* becomes genuinely hard to answer with choreography. That's why most non-trivial workflows drift toward orchestration.

### 🛟 Surviving crashes: durable execution

Both styles share a nastier problem than a failed step: what if the *coordinator itself* crashes mid-saga?

Suppose the orchestrator has charged the card (`T2` done) and is about to book shipping (`T3`) when its process dies. On restart, it has no memory of where it was. Did it already charge the card? Run `T2` again, and you double-charge. Skip it, and you might ship for free.

The naive answers are to keep the saga's state in a local variable, or in a database row you update as you go. All of them leave a window. A crash between *"do the step"* and *"record that I did the step"* leaves you unsure. It's the same in-doubt hazard that 2PC has, moved into the coordinator.

**Durable execution** engines solve this by making the workflow's own state crash-proof. Examples are Temporal (a fork of Cadence, which its creators built at Uber), Restate, AWS Step Functions, and Azure Durable Functions. The core technique works like a video game's save points:

- As the workflow runs, the engine logs every step and its result to durable storage, like a write-ahead log.
- When a worker crashes, code-based engines run the workflow again from the beginning, but they do **not re-run** the steps that already completed. They replay the logged result instead.

DDIA describes this as providing exactly-once semantics for workflows. If a task fails, the framework re-executes it, but it skips the calls and state changes that already succeeded and returns their earlier results <abbr title="[DDIA2 p. 188]">[i]</abbr>.

Temporal calls each external step an **activity**; other engines say *"durable function."* The workflow code is deterministic, so the engine can replay it. The activities are where the messy, unpredictable outside world lives.

**You take on two obligations:**

- **Make each activity idempotent**, so running it twice has the same effect as running it once. The engine may have crashed *during* a step and never recorded its result, so it will run that step again. The outside services you call (the payment gateway, the courier API) must accept an idempotency key, or a retried charge becomes a second charge. That's why [idempotency & exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once) matters so much for correct sagas.
- **Make the workflow code deterministic**, because the engine replays it. Don't read the clock or a random number directly. The engine supplies deterministic versions.

Durable execution doesn't replace the saga; it *hosts* it. The saga defines the steps and compensations. Durable execution makes sure the orchestrator running them survives crashes, retries transient failures, and never loses track of where a run is.

---

## ⚖️ Trade-offs

The core decision is orchestration versus choreography.

| Dimension | Orchestration (central coordinator) | Choreography (events) |
| --- | --- | --- |
| Where the workflow lives | One place — the orchestrator definition | Emergent from event subscriptions across services |
| Visibility / "where is order X?" | Easy — query the orchestrator's state | Hard — correlate events across services |
| Coupling | Services coupled to the orchestrator's API | Services loosely coupled via events |
| Single bottleneck / SPOF | Yes — the coordinator (mitigated by making it HA) | No central choke point |
| Adding a step | Edit one definition | Edit several services' subscriptions |
| Debugging a stuck run | Central log and state | Distributed tracing across the event bus |
| Best fit | Complex workflows, many steps, human-in-the-loop, strong audit needs | Few steps, high decoupling, autonomy across teams |

A second, separate choice is whether to run the coordinator as your own plain code or adopt a durable-execution engine.

- **Your own code** is fine for a two-step saga with a crash story you understand well.
- **A workflow engine** earns its operational weight once you have many steps, long waits (human approvals, holds that last days), versioning needs, and a real requirement that no run is ever silently lost.

---

## 🔢 Numbers that matter

These are engine limits and conventions, useful for sizing a design. Treat them as current at the time of writing, not as laws.

- **AWS Step Functions** caps a Standard workflow execution at **1 year** and the data passed between steps at **256 KB** `[web: docs.aws.amazon.com/step-functions]`. If a step needs to pass something large to the next, pass a reference (an object-storage key), not the data. The same discipline keeps big payloads out of the queue in [long-running tasks](/synapse/system-design-from-first-principles/patterns/long-running-tasks).
- **Compensations take real time.** A card **refund** is a fresh transaction. It may take seconds to go through at the gateway and days to appear on the customer's statement. Design the UI and later steps to tolerate a window where both the charge and its refund exist.
- **Latencies add up.** A saga's steps usually run **one after another**, so total latency is the *sum* of the steps plus coordination. Five steps at 100–300 ms each take 0.5–1.5 seconds before any retries. An orchestrator can run independent steps in parallel. Steps that depend on each other (charge before you ship) can't overlap.

For the request rates and capacity the services themselves must handle, see the [numbers reference](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).

---

## 🏭 In production

**Uber** is where Cadence, an open-source workflow engine, was built. Its creators later left and started **Temporal** as a fork of it `[web: temporal.io/about]`. Ride and delivery flows suit this well, because they're multi-step sagas that wait on people. A trip request must be offered to a driver, wait for acceptance (or time out and be offered again), then move through pickup, ride, and payment. Any stage can fail or be canceled. Durable execution lets that state survive worker restarts, and a step can *"wait for a human"* for minutes without tying up a thread. See the [Uber case study](/synapse/system-design-from-first-principles/case-studies/uber).

**Payment processing** is DDIA's motivation for durable execution. A payment involves several services, such as a fraud check, the card charge, and the bank deposit. A crash mid-workflow could charge the card without ever making the deposit <abbr title="[DDIA2 pp. 187–188]">[i]</abbr>. The fix is exactly-once execution over idempotent activities, identified by an idempotency key. The client sends the same key with a retried API call, so it doesn't create a second charge. See the [Stripe payments case study](/synapse/system-design-from-first-principles/case-studies/stripe-payments).

**Ticketmaster-style booking systems** combine a saga with a deliberately *short* reservation window. You reserve the seat with a local transaction that holds it for a few minutes, then run the payment saga. If payment fails or the window expires, the compensation releases the seat. The database lock lasts only milliseconds, and the hold lasts minutes instead of an open-ended purchase. See [dealing with contention](/synapse/system-design-from-first-principles/patterns/dealing-with-contention) and the [Ticketmaster case study](/synapse/system-design-from-first-principles/case-studies/ticketmaster).

**Teams that run sagas at scale invest in three things:**

- **A dead-letter path** for compensations that themselves fail. A refund that can't complete needs a human, not an infinite retry loop.
- **Observability** that answers *"how many sagas are stuck, and where?"* It's easy with orchestration and a tracing project with choreography.
- **Versioning discipline.** DDIA warns that durable-execution code is brittle to change, because re-executions replay the original sequence of calls. Deploy a new workflow version alongside the old one, and let running workflows finish on the version they started with <abbr title="[DDIA2 p. 189]">[i]</abbr>.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **A compensation is not an atomic rollback.** The original step already committed and became visible. The card was charged, the seat was booked, and an email may already have gone out. Compensation is a *new* transaction that brings the net effect back toward zero. It happens *later*, so there's a window where the world has seen the in-between state.

If your design assumes "if the saga fails, it's as if nothing happened," it's wrong. Some effects (a sent email, a shipped package) can't be fully compensated at all. The best you can do is a follow-up correction, such as an apology or a return label.

</div>

Interviewers also probe these:

- **Compensations must be idempotent too.** The coordinator can crash after issuing `C2` but before recording it, then issue `C2` again on recovery. A refund endpoint that isn't idempotent will refund twice. Every compensation needs the same idempotency keys as every forward step.
- **Choreography has hidden coupling.** *"No central coordinator"* sounds like zero coupling. In fact, the services are tightly coupled *through the event contract and the implied order*. Change the shape of `PaymentCharged`, and you can silently break every subscriber. Interviewers love to ask *"how do you know order 999 is stuck?"* With choreography, the honest answer is *"distributed tracing,"* and that's a real cost.
- **Put the steps you can't undo last.** Irreversible steps (shipping the package, sending the notification) come *after* the ones you can easily compensate (reserving inventory, authorizing but not yet capturing payment). If the risky step is last, an earlier failure needs no ugly compensation. If it's first, every later failure forces you to unwind something you can't cleanly unwind.
- **"Just use 2PC" is a trap answer.** It shows you haven't absorbed why teams avoid it: in-doubt participants holding locks, and no availability across organizations. Name the saga instead.
- **Other transactions can see a saga's half-finished state.** The seat shows *"reserved,"* or the balance is already debited, while the saga is still running. Another saga can read that in-between state and act on it, much like a dirty read. Designs handle it with status flags (*"pending"*), sometimes called semantic locks, and by keeping windows short. See [dealing with contention](/synapse/system-design-from-first-principles/patterns/dealing-with-contention).

---

## ✅ Check yourself

```quiz
{"prompt": "Your order saga has charged the customer's card, then the shipping step fails permanently. What is the correct way to undo the charge?", "options": ["Roll back the payment transaction so the charge never happened", "Issue a refund as a new committed transaction (a compensating action)", "Leave the charge and retry shipping forever", "Wrap all steps in a 2PC transaction so the charge auto-rolls-back"], "answer": "Issue a refund as a new committed transaction (a compensating action)"}
```

```quiz
{"prompt": "A team wants maximum visibility — one place to query 'where is order 12345 right now?' — and expects the workflow to grow to eight steps with human approvals. Which coordination style fits best?", "options": ["Choreography, because it avoids a central bottleneck", "Orchestration, because the workflow lives in one queryable place", "Neither — use 2PC across all services", "Choreography, because events are always easier to debug"], "answer": "Orchestration, because the workflow lives in one queryable place"}
```

```quiz
{"prompt": "Why must each activity in a durable-execution workflow (e.g. Temporal) be idempotent?", "options": ["To make the workflow code deterministic on replay", "Because the engine may re-execute a step whose result it never durably recorded, so running it twice must equal running it once", "To reduce the 256 KB state-size limit", "Because choreography has no coordinator"], "answer": "Because the engine may re-execute a step whose result it never durably recorded, so running it twice must equal running it once"}
```

```quiz
{"prompt": "Which statement about choreography (event-driven saga coordination) is most accurate?", "options": ["It has zero coupling between services", "The full workflow is written down in one definition", "Services are coupled through the event contract and implicit ordering, and tracing a stuck run means correlating events across services", "It cannot implement compensations"], "answer": "Services are coupled through the event contract and implicit ordering, and tracing a stuck run means correlating events across services"}
```

<details>
<summary>Why can't you just wrap a flight + hotel + car booking in a single ACID transaction, and what do you use instead?</summary>

The three bookings live in three databases owned by three companies, so no shared `BEGIN`/`COMMIT` spans them. Two-phase commit could give you atomicity across nodes in principle. But it's fragile (a coordinator crash leaves participants in doubt, holding locks), and organizations don't offer it to each other.

Use a **saga** instead: three local transactions, each with a compensating action (cancel the hotel, cancel the flight). Run them forward, and unwind in reverse on failure. You trade instant atomicity for eventual consistency.
</details>

<details>
<summary>Order these steps for a saga so that failures are cheapest to handle, and say why: (a) capture payment, (b) reserve inventory, (c) ship the package.</summary>

Reserve inventory → capture payment → ship the package.

- **Reserving inventory** is trivial to compensate: release it.
- **Capturing payment** can be compensated with a refund.
- **Shipping a physical package** is effectively irreversible, so it goes **last**. A failure before it then needs no ugly compensation.

If shipping came first, every later failure would force you to reverse something you can't cleanly reverse.
</details>

<details>
<summary>An interviewer asks: "With choreography there's no coordinator, so how do you find out that a specific order is stuck halfway?"</summary>

Admit the cost. The workflow exists only as a set of event subscriptions, so no single place holds the run's state.

You answer the question with **distributed tracing**. Attach a correlation ID (the order ID) to every event, and collect them in an observability system. Then you can reconstruct the order's path and see which event it's waiting for.

Orchestration gives you that visibility for free. It's a strong reason complex workflows drift toward orchestration or a durable-execution engine.
</details>

---

## 🔬 PoC — Proof of concepts

These are the frameworks and write-ups behind the saga this lesson describes:

- [Saga pattern](https://microservices.io/patterns/data/saga.html) — Chris Richardson's canonical
  choreography-vs-orchestration write-up, with the compensating-transaction model spelled out.
- [Temporal](https://github.com/temporalio/temporal) — durable execution: you write the workflow as
  ordinary code and the engine survives crashes mid-saga, which is the hard part made routine.
- [Conductor OSS](https://github.com/conductor-oss/conductor) — the workflow orchestrator Netflix created; a
  contrasting *"define the DAG as data"* approach to the same coordination problem.

---

## 📚 Sources


- DDIA2 ch. 5 pp. 186–189 (durable execution & workflows).
- DDIA2 ch. 8 pp. 323–334 (2PC contrast, in-doubt participants, exactly-once via idempotency).
- `[web: docs.aws.amazon.com/step-functions]` (execution/state-size limits).
- `[web: temporal.io/about]` — Temporal began as a fork of Cadence, by the engineers who created Cadence at Uber: <a href="https://temporal.io/about" target="_blank" rel="noopener noreferrer">temporal.io/about</a>.
