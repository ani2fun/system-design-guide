---
title: "Deployment Strategies"
summary: "Shipping a new version to a live system without downtime — rolling, blue-green, canary, feature flags — and how to sequence a zero-downtime schema migration when old and new code run at once."
essential: true
---

# 🚢 Deployment Strategies

> **Prerequisites:** [Encoding & Schema Evolution](/synapse/system-design-from-first-principles/data-foundations/encoding-and-evolution), [Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements) | **You'll be able to:** explain why old and new code always run simultaneously during a rollout and what that forces on your data formats; choose between rolling, blue-green, and canary for a given risk profile; and sequence an expand/contract schema migration under live traffic with no downtime.

---

## 🤷 Why Bother?

Version 1 of your service runs on forty machines behind a load balancer, serving live traffic right now. Version 2 is built, tested, and ready. How do you get from one to the other?

The simple answer is to stop all forty machines, swap the program, and start them again. That has two fatal problems:

1. **The service is down** for the seconds or minutes that it takes, and every request fails.
2. **You've shipped any hidden bug to everyone.** Version 2 is new code. A memory leak or a bad query may show up only under real load. With this approach, **100% of your users** get it at once, and undoing it means stopping everything again while the incident burns.

So you can't stop the world. You have to replace the running system *while it keeps running*. Accept that, and you inherit the hard truth that this lesson is built around: **during any rollout, old code and new code run at the same time.**

That might last seconds for a fast deploy, or days for a careful one. Some machines answer with v1, and others with v2. They share the same database and read from the same queues. A v2 machine writes a record, and a v1 machine reads it a millisecond later.

You've met this problem in [Encoding & Schema Evolution](/synapse/system-design-from-first-principles/data-foundations/encoding-and-evolution). You can't change all your code in one instant, so servers use **rolling upgrades**, a few machines at a time. Old and new code, and old and new data formats, then live side by side <abbr title="[DDIA2 p.161]">[i]</abbr>. To keep working, the system needs compatibility in **both** directions <abbr title="[DDIA2 p.162]">[i]</abbr>:

- **Backward compatibility:** new code can read what old code wrote.
- **Forward compatibility:** old code can read what new code wrote.

That theory was abstract when you learned it. In this lesson, it collects the bill. A deployment is only as safe as the compatibility of the two versions that it runs side by side.

---

## 💡 Intuition first

Imagine that you must repave every lane of a busy highway, and you aren't allowed to close it. You can't tear up all four lanes at once, because cars are on them. So you close lane 1, repave it, reopen it, and move on to lane 2.

Meanwhile, traffic flows in the other lanes. For the whole time, **old lanes and new lanes carry traffic together**. A car must be able to move from an old lane to a new one without hitting a bump at the seam.

That's live deployment. You never stop and swap. You **ease the new version in**, a slice at a time, and you make sure that the seams hold. The strategies in this lesson are different answers to two questions:

1. **How do you move from old to new?** Replace machines gradually (rolling). Build a whole second copy and switch over (blue-green). Or send a little traffic to the new version, and watch (canary).
2. **How do you separate *"the code is deployed"* from "the feature is live"?** With feature flags, you ship the code switched off, and turn it on later.

Beneath all of them sits the hardest case, where the seam isn't code but *data*: changing the database's structure while both versions read and write it. You can't change the database and every machine at the same instant. So you split the change into small steps, each one safe by itself.

Hold on to this: **you can't stop and swap a live system. You ease the new version in, and every version must get along with the one running beside it.**

---

## ⚙️ How it works

Think of these strategies as a ladder, from *"simple and cheap, but blunt"* to *"safe and precise, but complex."* Climb as high as the risk of your change demands.

### 🔄 Rolling deploy — replace instances gradually

This is the default. Instead of swapping all forty machines at once, you do a few at a time: take them out of the load balancer, upgrade them to v2, check their health, put them back, and go on to the next batch. Only a small slice is ever missing, so the service never stops.

It's exactly what DDIA calls a rolling upgrade <abbr title="[DDIA2 pp.161–162]">[i]</abbr>. Kubernetes does it by default. `maxUnavailable` says how many pods may be down at once, and `maxSurge` says how many extra ones it may start [web: Kubernetes docs, *"Deployments — Rolling Update"*].

Rolling is cheap, because you need a little spare capacity and not a second fleet. It has two costs. During the roll, v1 and v2 are **both live**, so they must be compatible.

And going back is slow. To undo v2, you roll v1 out again, batch by batch. That's exactly what you don't want while v2 is causing an incident.

### 🔵 Blue-green — two full environments, flip the traffic

Build a *complete* second copy of production. *"Blue"* is live and runs v1. *"Green"* is identical, runs v2, and gets no user traffic yet. You test green by itself. When you're happy, you switch the router so that **all** traffic goes to green at once.

Blue stays there, idle and intact [web: Martin Fowler, *"BlueGreenDeployment"*]. (The router is usually a load balancer. DNS works too, but the switch is slower, because clients cache old answers.)

**The prize is an instant way back.** If green misbehaves, you point the router back at blue, which still runs v1 exactly as before. You change a route, and you redeploy nothing.

**The price:**

- You pay for **two full environments** during the switch.
- You switch everyone or no one. The moment you switch, everyone is on v2. A bug that slipped past your tests hits everyone.
- The data seam is still there. Blue and green almost always share one database, because you rarely duplicate production data. So v1 and v2 still have to be compatible.

### 🐤 Canary — route a small percentage, watch, then ramp or roll back

Coal miners once carried canaries underground, because the birds reacted to dangerous gas first. Here, a small share of live traffic plays that role. You deploy v2 next to v1, send it perhaps 5% of your real users, and compare its errors, latency, and business results with v1's.

- If the canary stays healthy for a while (the **bake time**), you send it more: 5% → 25% → 50% → 100%, checking again at each step.
- If it gets worse, you send that traffic straight back to v1. Only the small group was ever exposed [web: Martin Fowler, *"CanaryRelease"*; web: Google SRE Workbook, *"Canarying Releases"*].

This is where deployment meets [Observability](/synapse/system-design-from-first-principles/production-engineering/observability). Your decision is only as good as the measurements behind it. Mature teams let a statistical check make the comparison, instead of a person staring at a dashboard. Here's the flow:

```mermaid
flowchart TD
    subgraph LB[Load balancer / traffic router]
        split{Split live traffic}
    end
    users([Live users]) --> split
    split -->|95%| v1[v1 fleet - stable baseline]
    split -->|5%| canary[v2 canary]
    v1 --> base[Baseline metrics: errors, p99, business KPIs]
    canary --> obs[Canary metrics: errors, p99, business KPIs]
    obs --> judge{Canary healthy<br/>through bake time?}
    base --> judge
    judge -->|Yes| ramp[Ramp: 5% to 25% to 50% to 100%]
    judge -->|No| rollback[Route 5% back to v1<br/>only canary cohort exposed]
    ramp --> done([v2 is now the fleet])

    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    class users client;
    class split,LB edge;
    class v1,canary,ramp,done svc;
    class base,obs,judge data;
    class rollback data;
```

The benefit is a limited **blast radius** (how many people a failure can hurt). A bug reaches 5% of your users for a few minutes, not everyone until somebody notices. The cost is that canary is the slowest and most demanding of the three. You need a way to split traffic, a good baseline, good metrics, and patience at each step.

### 🚩 Feature flags — decouple deploy from release

The three strategies above treat two events as one: *deploying* the code, and *releasing* the behavior. **Feature flags** separate them. You wrap the new behavior in a condition, `if flag("new_checkout") { ... } else { ... }`, and ship the code with the flag **off**.

The new code is on every machine, but it's *dark*: users see nothing. Later, you turn the flag on from a control panel, with no new deploy. You might start with your own staff, then 1% of customers, then a region, then everyone [web: Martin Fowler & Pete Hodgson, *"Feature Toggles (Feature Flags)"*].

It's like wiring a new lamp and leaving the switch off. You can do the wiring on any day, and turn on the light when you're ready. That gives you three things:

- **Ship now, release later.** Merge and deploy in small pieces all week, and turn the feature on when it's done.
- **Choose who gets it.** Turn it on for one group of users at a time. That's also how you run A/B tests.
- **A kill switch.** If the feature misbehaves, turn it off in seconds. Nothing is redeployed, so it's faster than any rollback.

The cost is that every flag adds a branch to your code and your tests. If nobody cleans up old flags, they become a permanent tangle (*"flag debt"*).

### 🧱 The hard one: schema and database migrations under live traffic

So far, we've moved *code*. Data is harder. You can't change the database's structure *and* the code on every machine in the same instant. There's always a period when the database is in one state, and some machines expect another:

- Say that you rename or drop a column that old code still uses. The old code starts failing the moment the change lands. You've caused your own outage.
- The danger runs the other way too. DDIA's Figure 5-1 shows how **old code that rewrites a record** can silently drop a field that the new code added, and lose data <abbr title="[DDIA2 pp.162–163]">[i]</abbr>.

The way out is the **expand/contract** pattern, also called **parallel change**. Never make a breaking change in one step. Move through small steps, so that at every moment, both the current code and the next version can work with the database as it is [web: Martin Fowler, *"ParallelChange"*].

It's how you'd replace a bridge. You build the new one beside the old one, move the traffic over, and only then tear the old one down. Here's the classic example, splitting a `full_name` column into `first_name` and `last_name`:

```d2
direction: right
title: "Stage 1 — Steady state (before)" {near: top-center; shape: text; style.font-size: 20}
app: "App v1" {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
db: "users table\nfull_name" {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
app -> db: "read + write full_name"
```

```d2
direction: right
title: "Stage 2 — EXPAND: add new columns (additive, nullable)" {near: top-center; shape: text; style.font-size: 20}
app: "App v1 (unchanged)" {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
db: "users table\nfull_name\n+ first_name (null)\n+ last_name (null)" {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
app -> db: "still reads + writes full_name"
note: "New columns are nullable, so old code ignores them. No rewrite, no downtime." {shape: text; style.font-size: 14}
```

```d2
direction: right
title: "Stage 3 — Deploy v2: dual-write + backfill" {near: top-center; shape: text; style.font-size: 20}
app: "App v2\nwrites BOTH" {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
backfill: "Backfill job" {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
db: "users table\nfull_name (read)\nfirst_name / last_name" {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
app -> db: "writes full_name AND first/last; still reads full_name"
backfill -> db: "populates first/last for old rows"
```

```d2
direction: right
title: "Stage 4 — Switch reads to the new columns" {near: top-center; shape: text; style.font-size: 20}
app: "App v3\nreads new, still writes both" {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
db: "users table\nfull_name (write only)\nfirst_name / last_name (read)" {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
app -> db: "reads first/last; keeps writing full_name for safety"
```

```d2
direction: right
title: "Stage 5 — CONTRACT: stop writing + drop old column" {near: top-center; shape: text; style.font-size: 20}
app: "App v4\nnew columns only" {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
db: "users table\nfirst_name / last_name" {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
app -> db: "reads + writes first/last; full_name dropped"
```

Go through the stages one at a time:

1. **Expand (stage 2).** *Add* the new columns. They can be empty (null), and no code uses them yet. Most databases do this cheaply, without rewriting existing rows <abbr title="[DDIA2 p.179]">[i]</abbr>. Old code doesn't notice.
2. **Write to both (stage 3).** Deploy v2, which writes the old column and the new ones. When no v1 machine is left, start a **backfill**, a job that fills in the new columns for existing rows. The wait matters, because v1 machines still write rows without the new columns. Backfilling makes DDIA's phrase *"data outlives code"* concrete: old rows keep their old format until you rewrite them <abbr title="[DDIA2 p.179]">[i]</abbr>.
3. **Switch the reads (stage 4).** Once every row has both forms, deploy v3, which reads the new columns. It *still* writes both, so you can safely go back to v2.
4. **Contract (stage 5).** When you're confident, deploy v4, which stops writing the old column. When no v3 machine is left, drop the column.

Each step is a small deploy that you can undo, until the drop at the very end. At no point does a running version meet a database that it can't handle.

### ↩️ Rollback vs roll-forward

When a deploy goes wrong, you have two moves.

**Rollback** means going back to the last version that worked. It's the default reflex, and the reason people like blue-green and canary. But it's *only safe if the old code can still work with the data as it is now*. That's why the order above matters. Each step is compatible with the one before, so you can always go back one step. Once you've dropped `full_name`, you can't return to code that reads it. So the destructive step comes last, after a long wait.

**Roll-forward** means shipping a fix on top. Use it when you can't go back, or when the fix is trivial and obviously right.

Here's the judgment call. Under pressure, roll back anything that you don't fully understand, because it's fast and buys you time. Roll forward when going back would itself destroy something. Deploys are a leading cause of incidents, so practice your rollback before you need it ([Resilience & Incidents](/synapse/system-design-from-first-principles/production-engineering/resilience-and-incidents)).

---

## ⚖️ Trade-offs

| Strategy | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Rolling** | No downtime; minimal extra capacity (one batch in flight) | Slow rollback (undo batch by batch); v1+v2 mixed the whole time so both must be compatible; no early blast-radius cap | The default for low-to-moderate-risk changes on a fleet with spare capacity |
| **Blue-green** | Instant rollback (flip router back to blue); test green in isolation before the cut | Double the infrastructure during cutover; all-or-nothing flip exposes 100% at once; shared DB still needs compatibility | You need a fast, clean rollback and can afford a second full environment; cutover is a routing change |
| **Canary** | Smallest blast radius (bug hits ~5% briefly); metric-driven go/no-go; gradual, reversible ramp | Slowest to fully roll out; needs traffic-splitting infra, a good baseline, and solid SLO metrics | High-risk changes, large user base, and you have the observability to judge canary health |

Feature flags sit on top of any of these. They separate *deploying* from *releasing*, let you choose who gets a feature, and give you a kill switch that works in seconds.

---

## 🔢 Numbers that matter

These are rules of thumb from operations, not constants from a source. Start here, and adjust with real data ([Estimation & Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers)).

- **Canary share:** start at **1–5%** of live traffic, then go to roughly 5% → 25% → 50% → 100%. It must be big enough that a real problem stands out from the noise, and small enough to contain a bug. *Rule of thumb, not from source.*
- **Bake time per step:** long enough to collect meaningful data, and to catch slow problems (memory leaks, filling caches, scheduled jobs). That's often minutes for a small service, and an hour or more per step for a critical one. *Rule of thumb, not from source.*
- **Blue-green cost:** ~**2×** production capacity during the switch, because two full environments run at once.
- **Rolling `maxSurge` and `maxUnavailable`:** Kubernetes defaults to 25% each, so up to 25% extra pods and up to 25% missing. You trade speed against spare capacity [web: Kubernetes docs].
- **Backfill speed:** always **limit the rate**. Work in small chunks, and pause between them. Backfill tens of millions of rows at full speed, and you cause your own outage.

---

## 🏭 In production

**Kubernetes** does rolling updates by default. Tools on top of it add more careful rollouts. **Argo Rollouts** and **Flagger** run canary and blue-green deployments automatically. They tell a service mesh or gateway to move traffic in steps, and they check the metrics at each one [web: Argo Rollouts docs; web: Flagger docs]. This is where [Service Discovery & Mesh](/synapse/system-design-from-first-principles/production-engineering/service-discovery-and-mesh) pays off, because the mesh's weighted traffic splitting makes fine-grained canaries possible.

**Netflix** built **Spinnaker**, and later **Kayenta** with Google, for **automated canary analysis**. A statistical judge compares the canary with the baseline and decides whether to go on, so nobody has to stare at dashboards [web: Netflix Tech Blog, *"Automated Canary Analysis at Netflix"*].

**Feature flags** are a mature product category, with platforms such as LaunchDarkly, and in-house systems such as **Facebook's Gatekeeper**. Large companies use them to *"dark launch"*: the code is live in production, but hidden. A classic example is a heavy new backend. First only employees use it, then a small share of users, while the team watches the load.

**Changing large tables** has its own tools, because a simple `ALTER TABLE` can lock the table. GitHub's **gh-ost** and Percona's **pt-online-schema-change** change large MySQL tables without long locks. They build a copy with the new structure, fill it gradually, and switch over [web: GitHub Engineering, *"gh-ost"*]. Rails' **strong_migrations** and similar checkers catch dangerous changes before they ever reach production. The pattern is the same everywhere: add first, backfill slowly, switch over, and remove last.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The classic self-made outage: a breaking database change, shipped *with* the code that needs it.** You put `ALTER TABLE users DROP COLUMN full_name` into the same release as the v2 code that stops using it. The instant it runs, every v1 machine that's still in the fleet tries to read `full_name`, and fails.

The change *felt* like one step in your head. Across a live fleet, it's anything but. Always use expand/contract. Add first, and drop the old column in a *separate, later* deploy, long after the last code that uses it is gone.

</div>

Interviewers probe these traps too:

- **Forgetting that old code still writes the old format.** While v2 rolls out, v1 machines keep writing old-style rows. If v2 assumes that every row is new, it breaks on the ones v1 just wrote. That's why you write both forms and read defensively <abbr title="[DDIA2 pp.162–163]">[i]</abbr>.
- **Cutting off long connections.** WebSocket sessions, streams, and long jobs on a v1 machine don't vanish when you take it out. Rolling and blue-green both need time for **connection draining**, or you cut users off mid-request.
- **Backfilling at full speed.** It overloads the database, and takes down the live traffic that you were trying to protect.
- **A canary that's too small, or watches the wrong thing.** With 0.1% of traffic, a problem may never show. And if you watch only CPU while the bug hurts p99 latency or successful checkouts, the canary passes, and you promote a broken build.
- **Changes that block your way back.** Once you've dropped a column, *"just roll back"* is gone, and you have to fix forward under pressure. Keep the destructive step last.

<details>
<summary>Why can't blue-green's shared database save you from the compatibility problem?</summary>

Blue and green almost always use the **same** production database. You duplicate the *compute*, not the *data*, because copying a live, changing dataset consistently is a hard problem of its own.

So as soon as green (v2) starts writing, both versions share one store. If v1 can't read what v2 wrote, switching *back* to blue gives blue data that it can't handle.

Blue-green gives you an instant way back for your *code*. It does nothing for your *data*. For that, you still need expand/contract.

</details>

<details>
<summary>When would you pick blue-green over canary, and vice versa?</summary>

**Pick canary** when the change is risky, you have many users, and your metrics are good enough to judge its health. You get the smallest blast radius, and you accept a slow rollout.

**Pick blue-green** when a fast, clean way back matters more than gradual exposure, and you can pay for a second environment. A good example is a change that you've already tested thoroughly, where you mainly want an instant "undo."

Many mature teams combine them: a canary to check the change, a blue-green switch for the final step, and feature flags on top to choose who sees what.

</details>

---

## ✅ Check yourself

```quiz
{"prompt": "During a rolling deploy of v2 across a 40-node fleet, why must v1 and v2 be both backward- and forward-compatible with each other's data?", "options": ["Because the load balancer cannot route to two versions at once", "Because for the duration of the roll, some nodes run v1 and some run v2, sharing one database — so a record written by either version may be read by the other", "Because the database schema changes atomically when the deploy starts", "Because rollback is impossible once v2 is deployed"], "answer": "Because for the duration of the roll, some nodes run v1 and some run v2, sharing one database — so a record written by either version may be read by the other"}
```

```quiz
{"prompt": "You must ship a high-risk rewrite of the checkout service to millions of users and you have solid SLO dashboards and traffic-splitting infrastructure. Which strategy best limits the blast radius of a hidden bug?", "options": ["Blue-green: flip 100% of traffic after smoke-testing green", "Rolling: replace nodes a batch at a time", "Canary: route ~5% of live traffic to v2, compare its metrics to the baseline, and ramp only if it stays healthy", "Stop-and-swap during a low-traffic window"], "answer": "Canary: route ~5% of live traffic to v2, compare its metrics to the baseline, and ramp only if it stays healthy"}
```

```quiz
{"prompt": "In an expand/contract migration to split full_name into first_name/last_name, when is it finally safe to DROP the full_name column?", "options": ["Immediately, in the same deploy that adds the new columns", "After the new columns are added but before any backfill", "Only after all code has switched to reading and writing the new columns, the backfill is complete, and no running version still references full_name", "As soon as v2 starts dual-writing to both old and new columns"], "answer": "Only after all code has switched to reading and writing the new columns, the backfill is complete, and no running version still references full_name"}
```

```quiz
{"prompt": "What is the primary thing feature flags give you that rolling, blue-green, and canary deploys do not?", "options": ["Zero-downtime deploys", "Decoupling deploy from release — ship the code dark, then enable the behavior per-cohort with a sub-second kill switch, no redeploy", "Automatic database schema migration", "Instant rollback of the deployed binary"], "answer": "Decoupling deploy from release — ship the code dark, then enable the behavior per-cohort with a sub-second kill switch, no redeploy"}
```

<details>
<summary>Your teammate proposes deploying the code that reads new columns in the SAME release that runs the backfill. What breaks, and what's the correct ordering?</summary>

If the new reading code goes live before the backfill finishes, it finds `NULL` in every row that the backfill hasn't reached yet, and shows blank names. The correct order is:

1. **Expand:** add the new columns, empty.
2. **Write to both,** so all *new* writes fill both forms, and wait until every machine does it.
3. **Backfill** the old rows, slowly.
4. *Check that every row now has the new columns.*
5. **Only then switch the reads.**
6. **Contract:** stop writing the old column, and later drop it.

Never switch the reads until you've proved that the backfill is complete.

</details>

<details>
<summary>Why is "roll back" not always available, and what do you do instead?</summary>

Going back is safe only while the previous version can still work with the current data. Once you've dropped a column, or changed data in a way that you can't undo, the old code can't run anymore.

Then you must **roll forward**, and ship a fix on top.

That's exactly why expand/contract makes every step reversible, and saves the one destructive step (the drop) for the very end, after a long wait. It keeps your way back open for as long as possible.

</details>

---

## 🔬 PoC — Proof of concepts

Blue-green, canary and progressive rollout, as the controllers that actually perform them:

- [Argo Rollouts](https://github.com/argoproj/argo-rollouts) — a Kubernetes controller for blue-green
  and canary with automated analysis and rollback; the strategies in this lesson as runnable CRDs.
- [Kubernetes](https://github.com/kubernetes/kubernetes) — the built-in rolling update and readiness
  gates every strategy builds on; the baseline to understand first.
- [Istio](https://github.com/istio/istio) — traffic-weight shifting at the mesh, which is how a canary
  sends *"5% of requests"* to the new version independently of pod counts.

---

## 📚 Sources

- DDIA2 ch. 5 pp. 161–162 (rolling upgrades; old and new code coexist; backward + forward compatibility required in both directions)
- DDIA2 ch. 5 pp. 162–163 (Figure 5-1 forward-compatibility data-loss hazard: old code dropping fields written by new code)
- DDIA2 ch. 5 p. 179 (adding a nullable column without rewriting rows; *"data outlives code"*; migrating large datasets is expensive and deferred)
- [web: Martin Fowler, *"BlueGreenDeployment"*] · [web: Martin Fowler, *"CanaryRelease"*] · [web: Martin Fowler, *"ParallelChange"* (expand/contract)] · [web: Martin Fowler & Pete Hodgson, *"Feature Toggles (Feature Flags)"*]
- [web: Google SRE Workbook, *"Canarying Releases"*] — <a href="https://sre.google/workbook/canarying-releases/" target="_blank" rel="noopener noreferrer">sre.google</a>
- [web: Kubernetes docs, *"Deployments — Rolling Update"* (maxSurge/maxUnavailable)]
- [web: Netflix Tech Blog, *"Automated Canary Analysis at Netflix"* (Spinnaker/Kayenta)] · [web: Argo Rollouts docs] · [web: Flagger docs]
- [web: GitHub Engineering, *"gh-ost: online schema migrations for MySQL"*] · Percona pt-online-schema-change
