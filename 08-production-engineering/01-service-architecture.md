---
title: "Service Architecture: Monoliths to Microservices"
summary: "How to split — or not split — a system into services, why the modular monolith is the right default, and what you pay when a function call becomes a network call."
essential: true
---

# 🏛️ Service Architecture: Monoliths to Microservices

> **Prerequisites:** [API Design](/synapse/system-design-from-first-principles/foundations/api-design), [Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements) | **You'll be able to:** argue for a modular-monolith-first default and name the specific pressures that justify splitting; place a service boundary on a business capability rather than a technical layer; and enumerate what a network call costs you that a function call did not.

---

## 🤷 Why Bother?

You're 4 months into a product. Orders, billing, inventory, notifications, and user profiles all live in one codebase, run as one process, and talk to one database. It started clean, and it isn't clean anymore:

- A change to billing means redeploying everything, including the untouched notification code.
- Two teams keep colliding in the same files.
- A slow analytics query on the shared database sometimes drags down checkout.

Then someone reads a blog post about Netflix, and now there's a meeting on the calendar titled *"Migrate to microservices."*

Here's the trap. *"Monolith"* has quietly become an insult, and *"microservices"* a badge of seriousness, as if the number of services measured how mature your engineering is. It doesn't.

How many services you run, and where you draw the lines between them, shapes everything that follows: how you deploy, test, and debug an outage at 3 a.m., how your data stays consistent, and how many teams can move without tripping over each other. Split too much too early, and you get every cost of a distributed system with none of the benefits. That's the worst setup there is.

This lesson is about making that decision honestly. Here's the punchline up front, so the rest can earn it: **for most systems, and most interviews, the right answer is a well-structured monolith. The pressures that justify breaking it apart are specific, you can name them, and they're mostly about people, not technology.**

---

## 💡 Intuition first

Strip the words down. A **monolith** is one application. You build one thing and deploy one thing. You may run many copies for scale, but they all run the same code. When checkout needs to charge a card, it *calls a function*.

The billing code runs in the same process, shares the same memory, and either returns a value or throws an error. The call takes nanoseconds, and it can't get *"lost."* You can also wrap the whole checkout in one database transaction, which either fully happens or fully doesn't.

**Microservices** split that application across the network into many services. Each has one clear purpose, an API that others call over the network, and one team that owns it <abbr title="[DDIA2 p. 21]">[i]</abbr>. Now when checkout needs to charge a card, it sends an *HTTP (or gRPC) request* to a Billing service on another machine. The network can drop that request, delay it, or time out and leave you unsure whether the charge happened <abbr title="[DDIA2 p. 20]">[i]</abbr>.

Think of asking a colleague at the next desk versus mailing a letter to another office. The question is the same. The ways it can go wrong are not.

That single swap, **a function call becomes a network call**, is the whole story. Everything that microservices give you, and everything they cost you, comes from it. But the choice isn't just *"monolith vs. microservices."* Most teams skip right past a middle option.

The **modular monolith** is still one process, one build, and one deploy. Inside, it's organized into clean modules with enforced boundaries. Orders can't reach into Billing's tables. It has to call Billing's *interface*, inside the same process. You get the discipline of good service boundaries, and you keep function calls, single transactions, and one thing to deploy and debug.

It's the monolith without the mud, and it's the right starting point for almost everything. If a real pressure later forces a split, you move a module out along a boundary that you've *already* drawn and tested. That's a planned promotion, not an archaeological dig.

So think of it as a progression, not a fork in the road:

> a tangled monolith (a *"big ball of mud"*) → a **modular monolith** (the default) → separate services, **only where a specific pressure demands it**.

---

## ⚙️ How it works

Here are the three architectures side by side, so you can see the trade you're making.

```d2
direction: right

classes: {
  svc:  {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data: {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}

mono: "1. Monolith" {
  style: {fill: "#f8fafc"; stroke: "#94a3b8"}
  app: "One process (modules tangled together)" {class: svc}
  db: "Shared database" {class: data}
  app -> db
}

modmono: "2. Modular monolith  (the default)" {
  style: {fill: "#f8fafc"; stroke: "#94a3b8"}
  app: "One process, enforced module boundaries" {
    orders:  "Orders" {class: svc}
    billing: "Billing" {class: svc}
    users:   "Users" {class: svc}
    orders -> billing: "in-process call"
  }
  db: "Shared DB (a schema per module)" {class: data}
  app.orders  -> db
  app.billing -> db
  app.users   -> db
}

micro: "3. Microservices" {
  style: {fill: "#f8fafc"; stroke: "#94a3b8"}
  o: "Orders service"  {class: svc}
  b: "Billing service" {class: svc}
  u: "Users service"   {class: svc}
  odb: "Orders DB" {class: data}
  bdb: "Billing DB" {class: data}
  udb: "Users DB"  {class: data}
  o -> odb
  b -> bdb
  u -> udb
  o -> b: "network call (can fail)"
}
```

Read from left to right. The boundaries get *stronger*, and the parts depend on each other *less*. But every interaction across a boundary gets *more expensive*.

- **In the monolith,** a boundary exists only in someone's head, so it wears away.
- **In the modular monolith,** the compiler or the module system enforces the boundary. Crossing it is still a cheap function call, and the data still lives in one database with transactions.
- **In microservices,** the boundary is a network hop. And here's the part people underestimate: the database has split too.

### 🪓 When to actually split: the pressures that earn it

Microservices aren't free. You buy them, and they're expensive. So never ask *"should we do microservices?"* Ask "does a *specific* pressure justify paying for *this particular* split?" Four pressures do.

**1. Independent deployment.** A team can release its service on its own schedule, without coordinating with every other team <abbr title="[DDIA2 pp. 180–181]">[i]</abbr>. Suppose your billing team ships ten times a day, and your reporting team ships once a month. Forcing them to share a deploy creates constant friction. Separate services let each one release, and roll back, alone.

**2. Independent scaling and hardware.** Different parts need very different resources. Transcoding video needs CPU, a session store needs memory, and an image service might want GPUs. In a monolith, you copy the *whole* process to scale any one part. Splitting lets you choose hardware for each service, and scale only the busy one <abbr title="[DDIA2 pp. 21–22]">[i]</abbr>. ([Capacity & Autoscaling](/synapse/system-design-from-first-principles/production-engineering/capacity-and-autoscaling) shows where this pays off.)

**3. Isolation.** A service hides how it works behind its API. Its owners can change the internals, even the language or the database, without affecting anyone who calls it <abbr title="[DDIA2 pp. 21–22]">[i]</abbr>. And a memory leak or crash in one service doesn't have to take down the others.

**4. Team autonomy in a large organization. This is the real driver.** DDIA is blunt: microservices are *"primarily a technical solution to a people problem"*, because they let teams make progress without constantly coordinating <abbr title="[DDIA2 p. 22]">[i]</abbr>. This is **Conway's Law**: an organization tends to build systems that mirror the way its people communicate `[web: Melvin Conway, "How Do Committees Invent?", 1968]`. To a large degree, service boundaries are *team* boundaries. That's why microservices are valuable in a large company with many teams. In a small company, DDIA says, they're *"likely to be unnecessary overhead"*, and the simplest implementation is better <abbr title="[DDIA2 p. 22]">[i]</abbr>.

Notice what *isn't* on that list: *"it's the modern way,"* *"it'll be more scalable someday,"* *"microservices are best practice."* Those are fashions, not pressures. Martin Fowler's advice is the industry's hard-won default. Begin with a monolith, and split services out only when the monolith really hurts. He calls it **"Monolith First"** `[web: martinfowler.com, "MonolithFirst", 2015]`.

### ✏️ How to draw the boundaries: capability, not layer

Suppose a pressure really does justify splitting. *Where* do the lines go? This is where most migrations quietly fail.

**The wrong instinct is to split by technical layer:** a *"web"* service, a *"logic"* service, and a *"data access"* service. It feels tidy, and it's a disaster, because almost every real feature cuts *across* all three. To add a *"gift receipt"* option, you change the interface, the logic, and the data. With layered services, that small feature needs three teams to coordinate one deploy. The parts that change together are now as far apart as possible.

**The right instinct is to split by business capability:** Orders, Payments, Inventory, Shipping, Search `[web: microservices.io, "Decompose by business capability" & "by subdomain"; Eric Evans, Domain-Driven Design, 2003]`. (Domain-Driven Design calls this a **bounded context**.) Each service owns one piece of the business from top to bottom: its interface, its logic, and its data. A change to *"how gift receipts work"* now lands in *one* service, owned by *one* team.

It's like organizing a kitchen by dish instead of by tool. If one station makes pasta from start to finish, changing the pasta recipe involves one station. Here's a useful test: can the service own a business noun and some verbs (*"Payments: charge, refund, reconcile"*)? If not, it's probably a layer, not a capability.

### 🗄️ The data-per-service rule (and why a shared database re-couples everything)

Drawing the service boundary is only half of the split. The other half, which teams skip because it's hard, is the data. The rule is strict: **each service owns its data privately, and no other service touches that database directly** `[web: microservices.io, "Database per service"]`. Others must go through the owner's API.

DDIA explains *why*, and it's worth understanding. If two services share a database, the entire database structure in effect becomes part of their API. It's an API that's very hard to change, because each service's queries depend on the exact tables. One service's expensive query can also slow down the other, because they compete for the same database <abbr title="[DDIA2 pp. 21–22]">[i]</abbr>.

So you've split the code, and left the connection exactly where it hurts most. *"Microservices"* on a shared database are as hard to deploy as microservices and as tangled as a monolith. You get the worst of both.

A real split means that the data splits too. Orders gets its own database, and Payments gets its own. That has a consequence that the rest of this book has been preparing you for: you lose the single transaction.

---

## ⚖️ Trade-offs

| Property | Monolith (tangled) | **Modular monolith** | Microservices |
| --- | --- | --- | --- |
| Deployables | 1 | 1 | Many |
| Cross-module interaction | Function call | Function call (via interface) | Network call — can fail/time out |
| Internal boundaries | Erode over time | **Enforced by the module system** | Enforced by the network |
| Data consistency | One ACID transaction | One ACID transaction | Distributed → sagas / eventual |
| Independent deploy | No | No | **Yes** |
| Independent scaling / hardware | No (scale the whole thing) | No | **Yes (per service)** |
| Team autonomy at scale | Poor | Moderate | **Strong (Conway's Law)** |
| Debugging | In-process stack trace | In-process stack trace | Distributed tracing needed |
| Operational cost | Low | Low | **High (deploy, monitor, on-call per service)** |
| Right for | Legacy / prototypes to clean up | **Most systems; the default** | Large orgs with real split-pressure |

The column that matters is the middle one. The modular monolith keeps every *"low"* and *"simple"* property of the monolith, and fixes the one thing that really rots: the internal boundaries. You give up only the three *"Yes"* rows (independent deploys, independent scaling, team autonomy). And you give them up only *until a specific pressure makes you want them*. Then you split along a boundary you already drew.

---

## 🔢 Numbers that matter

One comparison reframes the whole decision: the cost of the call you're changing.

- A function call inside a process takes about **1 nanosecond**.
- A network call in the same datacenter takes about **0.5–1 millisecond**. That's roughly a *million times* slower, and it's the good case.
- A call to another region takes tens to hundreds of milliseconds.

(Sources: `[web: Jeff Dean, "Latency Numbers Every Programmer Should Know"]`, and [Latency, Throughput & Percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles).) DDIA makes the same point. Calling another service is much slower than calling a function in the same process, and with a lot of data, it can be faster to bring the computation to the data than the data to the computation <abbr title="[DDIA2 p. 20]">[i]</abbr>.

That's why chatty splits are dangerous. Say that one page makes 3 function calls, and you turn each into a service. If each of those services calls two more, the page now makes 9 network calls. One after another, that adds 5–9 ms on a good day, to a page that used to take 5 ms in total. On a bad day, any one of the nine can be slow or fail, and the page waits for it.

So check before you split: *how many network hops will the busiest request now take, and what does that do to its [tail latency](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles)?* If the answer is *"many,"* the boundary is in the wrong place. ([Estimation & Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) has the full list of latencies.)

---

## 🏭 In production

Real companies sit all along this spectrum. The most instructive ones *chose their spot deliberately*.

**Amazon** is the classic microservices story, and people usually tell it backwards. Amazon didn't adopt services because services are elegant. It wanted *"two-pizza teams"*, small teams that each own a service from end to end. The architecture follows from the organization. That's Conway's Law used as a *tool*: decide on the teams you want, and shape the software to match `[web: Conway 1968; widely documented in Amazon's SOA history]`.

**Shopify** is a more useful role model for most teams, because it stayed a **modular monolith**. It ran one large Rails application at enormous scale, and invested heavily in *enforcing its internal modules* rather than splitting into hundreds of services. It proves that *"big and successful"* doesn't require *"many services"* `[web: Shopify Engineering, "Deconstructing the Monolith", 2019]`.

**The migration that goes wrong** has a name: the **distributed monolith**. The services were split in the wrong places (usually by layer, or without splitting the data), so any change means deploying them all together `[web: microservices.io / Chris Richardson]`. A team can spend a year on such a migration and end up slower than before. They've gained network delays, partial failures, and harder debugging, but no independence. When you read *"we moved back from microservices to a monolith,"* this is often what happened. They never had microservices. They had a monolith sprayed across a network.

**Running real services makes the rest of this module mandatory:**

- **Finding each other.** You need [service discovery, and perhaps a mesh](/synapse/system-design-from-first-principles/production-engineering/service-discovery-and-mesh), because instances come and go.
- **Operating each one.** Every service needs its own deployment, resource tuning, logs, health monitoring, and on-call alerts <abbr title="[DDIA2 pp. 21–22]">[i]</abbr>.
- **Debugging across services.** An error report no longer shows the whole story. You need [observability](/synapse/system-design-from-first-principles/production-engineering/observability) tools such as OpenTelemetry and Jaeger to see which service called which <abbr title="[DDIA2 pp. 20–21]">[i]</abbr>.
- **Evolving the APIs.** Old and new versions run at the same time during a rollout. So every API must stay compatible in both directions, or a deploy breaks its callers <abbr title="[DDIA2 p. 22]">[i]</abbr>. [Deployment Strategies](/synapse/system-design-from-first-principles/production-engineering/deployment-strategies) covers how.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The distributed monolith is worse than either pure option.** You pay the operating cost and the network delays of microservices, *plus* the tangle of a monolith, and you get none of the independence you paid for.

Two signs give it away: a **shared database**, and services that you must **deploy together** to ship one feature. Splitting the services without splitting the data isn't a smaller version of microservices. It's the anti-pattern in full.

</div>

**Trap: "we'll do microservices for scalability."** A monolith scales perfectly well: run more copies behind a load balancer. Microservices let you scale *parts* independently, which is a real but narrower benefit. If no specific component needs its own scaling, you're splitting for fashion. The honest answer to *"how do we scale this?"* almost never starts with *"split into microservices."*

**Trap: waving away consistency.** Once you split the data, an operation that touches two services (charge the card *and* create the order) can't be one ACID transaction anymore. DDIA notes that distributed transactions are rarely used across microservices, because they make services depend on each other, and many databases don't support them <abbr title="[DDIA2 p. 21]">[i]</abbr>. So you now need:

- [distributed transactions and sagas](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions), where a later step can undo an earlier one;
- [processes with several steps](/synapse/system-design-from-first-principles/patterns/multi-step-processes-and-sagas) that survive crashes;
- [idempotency](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once), so a repeated call doesn't charge twice.

An interviewer who hears *"then I'll split into microservices"* will immediately ask *"and how do you keep the order and the payment consistent now?"* The quality of your answer separates the levels.

**Trap: naming Netflix or Uber as the goal.** Pointing at giants signals that you follow fashion. The senior move is the opposite: "I'd start with a modular monolith, and enforce its internal boundaries. I'd split out a service only when a specific pressure makes it worth the cost, like a team that needs to deploy independently, or a component that scales differently." That answer shows that you understand the *cost*.

**Trap: treating a network call like a function call.** A function call returns or throws. A network call has a *third* outcome. It times out, and you don't know whether the other side received it <abbr title="[DDIA2 p. 20]">[i]</abbr>. A design that ignores this is broken from the start. Every call between services needs timeouts, retries, and idempotency, which [Resilience & Incidents](/synapse/system-design-from-first-principles/production-engineering/resilience-and-incidents) covers.

That third outcome deserves a picture, because it's the heart of the whole shift:

```mermaid
sequenceDiagram
    autonumber
    participant O as Orders service
    participant B as Billing service

    Note over O,B: In a monolith this was one function call:<br/>it returned a value, or it threw. Two outcomes.
    O->>B: POST /charge  (network call)
    B-->>O: 200 charged  ✅ (happy path)

    Note over O,B: Later, a different request — the network misbehaves:
    O->>B: POST /charge  (network call)
    activate B
    Note right of B: request ARRIVES, card is charged...
    B--xO: response lost / timeout
    deactivate B
    Note over O: Third outcome: no response.<br/>Did the charge happen? UNKNOWN.
    O->>B: POST /charge  (blind retry) ⚠️
    Note over O,B: Without idempotency, the customer is charged TWICE.
```

The happy path (steps 1–2) looks exactly like the function call it replaced, and that's what fools people. The failure path is what you bought with the split. The request arrives, but the reply gets lost, and the caller can't tell success from failure.

A simple retry then charges the customer twice. So Billing must be [idempotent](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once), which means it's safe to call twice with the same key. That isn't optional polish. It's the price of admission.

---

## ✅ Check yourself

```quiz
{"prompt": "A 4-engineer startup is building an MVP for a food-delivery app. An advisor insists they architect it as microservices from day one 'so it scales later.' What is the strongest objection?", "options": ["Microservices can't handle food-delivery traffic patterns", "Microservices are primarily a solution to an organizational (people) problem and are unnecessary overhead for a few engineers with no team-coordination pain to solve; a modular monolith is simpler and just as scalable for an MVP", "Microservices are always slower than monoliths in every case", "They should use serverless functions instead of either option"], "answer": "Microservices are primarily a solution to an organizational (people) problem and are unnecessary overhead for a few engineers with no team-coordination pain to solve; a modular monolith is simpler and just as scalable for an MVP"}
```

```quiz
{"prompt": "You're splitting an e-commerce monolith into services. Which decomposition is most likely to succeed?", "options": ["A 'presentation service', a 'business-logic service', and a 'database-access service' (split by technical layer)", "An 'Orders service', a 'Payments service', and an 'Inventory service', each owning its own data (split by business capability)", "One service per database table, so each table has a dedicated service", "A 'read service' and a 'write service' that share the same database"], "answer": "An 'Orders service', a 'Payments service', and an 'Inventory service', each owning its own data (split by business capability)"}
```

```quiz
{"prompt": "A team split their monolith into six services, but all six read and write the same shared database, and any feature change requires deploying all six together. What have they built?", "options": ["A well-designed microservices architecture", "A modular monolith", "A distributed monolith — the operational cost of microservices plus the coupling of a monolith, i.e. the worst of both", "A service mesh"], "answer": "A distributed monolith — the operational cost of microservices plus the coupling of a monolith, i.e. the worst of both"}
```

<details>
<summary><strong>Q: You extract Payments into its own service. Checkout now calls Payments over the network to charge a card, then writes the order to its own database. Name the two new failure modes this creates that did not exist in the monolith, and the mechanism that addresses each.</strong></summary>

**1. An unknown outcome.** The call to Payments can time out with no reply, so Checkout can't tell whether the card was charged <abbr title="[DDIA2 p. 20]">[i]</abbr>. A blind retry might charge twice.

*The fix is* **idempotency**. Checkout sends a unique key with the charge. If Payments has already seen that key, it returns the first result instead of charging again. See [Idempotency & Exactly-Once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once).

**2. No shared transaction.** "Charge the card AND create the order" now involves two databases, so it can't be one ACID transaction. If the charge succeeds and the order fails, you've taken money for nothing.

*The fix is* a **saga** with a step that undoes the damage: refund the charge if you can't create the order. You can't wrap two services in one transaction, and teams generally avoid two-phase commit across services <abbr title="[DDIA2 p. 21]">[i]</abbr>. See [Multi-step Processes & Sagas](/synapse/system-design-from-first-principles/patterns/multi-step-processes-and-sagas).

</details>

<details>
<summary><strong>Q: Your monolith is genuinely painful — 40 engineers across 6 teams constantly block each other on deploys. Does that justify microservices, and how would you sequence the move?</strong></summary>

Yes, this is a legitimate pressure. *Many teams blocking each other on deploys* is the Conway's Law reason, and it's the strongest one there is <abbr title="[DDIA2 p. 22]">[i]</abbr> `[web: Conway 1968]`. But "microservices are justified" doesn't mean "rewrite everything as services." The senior answer has an order:

1. **First, make the monolith strictly modular.** Give each team clear modules with enforced boundaries, so they stop colliding in shared code.
2. **Then split out one service at a time.** Start with the team that most needs to deploy independently, along the boundary you've already tested.
3. **With each split, do the hard half too.** Move that module's data into its own database, and add idempotency and sagas for the calls that now cross the network.

You're promoting a boundary that already exists, not rewriting everything at once. And you can stop as soon as the remaining pain no longer justifies the next split.

</details>

---

## 🔬 PoC — Proof of concepts

The monolith-vs-services decision, in the patterns and platforms that shape it:

- [Microservices.io](https://microservices.io/patterns/microservices.html) — Chris Richardson's
  pattern language: decomposition, the database-per-service rule and the costs this lesson weighs
  against a monolith.
- [Kubernetes](https://github.com/kubernetes/kubernetes) — the platform most service architectures
  actually run on; understanding it is understanding what *"operating N services"* really costs.
- [System Design Primer](https://github.com/donnemartin/system-design-primer) — the microservices vs
  monolith and SOA trade-offs, summarized with their failure modes.

---

## 📚 Sources


- DDIA2 ch. 1 pp. 19–22 (distributed vs single-node; microservices & serverless; *"people problem"*).
- DDIA2 ch. 5 pp. 180–186 (services: independent deployability, per-service databases, partial failure).
- [web: Melvin Conway, *"How Do Committees Invent?"*, 1968 — Conway's Law].
- [web: martinfowler.com, *"MonolithFirst"* (2015) & *"MicroservicePremium"*].
- [web: microservices.io (Chris Richardson) — Database-per-service, Decompose-by-business-capability, Distributed-monolith].
- [web: Eric Evans, *Domain-Driven Design*, 2003 — bounded contexts].
- [web: Shopify Engineering, *"Deconstructing the Monolith"*, 2019].
- [web: Jeff Dean, *"Latency Numbers Every Programmer Should Know"*].
