---
title: "Latency, Throughput & Percentiles"
summary: "Response time is a distribution, not a number — percentiles, tail latency, fan-out amplification, and the SLOs that turn 'it should be fast' into a testable claim."
essential: true
---

# ⏱️ Latency, Throughput & Percentiles

> **Prerequisites:** [Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements) | **You'll be able to:** define response time, latency, service time, and throughput precisely enough to catch misuse; compute and read p50/p95/p99 from raw data and explain what each extra *"nine"* costs; quantify tail-latency amplification in a parallel fan-out and write a percentile-based SLO.

---

## 🤷 Why Bother?

**Your team ships a product-page service.**

The dashboard reports an average response time of 87 ms. That's comfortably inside the *"it should be fast"* line someone wrote in the requirements document.

Then the support tickets arrive. Checkout sometimes hangs for three seconds, and a disproportionate share of the complaints come from your biggest accounts. The dashboard is still green, and nobody is lying. The average is doing what averages do: it blends millions of quick requests with a slow minority until the slow minority disappears from view.

**This really happens.**

Amazon observed that the slowest requests to its internal services were systematically the ones from customers with the most data on their accounts. Those were the customers who had bought the most, so they were the most valuable ones <abbr title="(p. 40–41)">[i]</abbr>. The average said the system was fast. The people generating the revenue experienced something else.

The [previous lesson](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements) argued that *"fast"* and *"reliable"* are empty words until you define them. This lesson supplies the definitions for *"fast"*:

- what response time, latency, and throughput actually mean;
- why response time is a distribution rather than a number;
- how percentiles read that distribution;
- how slow requests get *amplified* when one request fans out to many backends;
- how these numbers become promises, called SLOs and SLAs.

> By the end, *"it should be fast"* becomes one precise sentence: *"p99 response time under 1 second, measured at the client."*

---

## 🛒 Intuition first

Stand in a supermarket queue. Three quantities describe your afternoon:

- **Throughput** is the store's number: how many customers per hour get through the checkouts. It says nothing about any individual's experience.
- **Response time** is your number: the clock from the moment you join the queue to the moment you walk away with a receipt.
- **Service time** is the cashier's number: the seconds actually spent scanning *your* items.

Everything else is waiting behind other people. Time spent waiting rather than being served is *latency* in the strict sense: your request exists, but nothing is working on it.

**The shopper and the store manager care about different numbers, and both are right.**

You feel response time. The manager buys checkout lanes based on throughput, because throughput determines how much hardware, and so how much money, the operation needs <abbr title="(p. 37)">[i]</abbr>. A design conversation that doesn't separate the two goes in circles. *"Make it faster"* might mean *shorten each visit* or *push more people through per hour*, and the fixes are different.

**Now the queue teaches its second lesson.**

It's nearly closing time. One checkout lane is open, and the person ahead of you has a mountain of groceries. Your basket holds two items, so your *service time* will be ten seconds — and your *response time* will be eight minutes.

One slow customer at the front delays everyone behind them, and that is **head-of-line blocking**. Now notice what the cashier sees. Their own records — *"time spent per customer"* — look perfectly healthy, because scanning your two items really did take ten seconds. The delay is invisible from behind the counter and obvious from where you are standing <abbr title="(p. 39)">[i]</abbr>.

**Finally, ask a hundred shoppers how long their trip took.**

Most say two or three minutes; a few say fifteen. *"The average was 3.5 minutes"* describes almost nobody.

So line all hundred up instead, sorted from fastest to slowest. The person in the middle is the **median** — half did better, half did worse. The person 95th from the front marks the **95th percentile**: nineteen of twenty shoppers did at least this well.

A percentile is nothing more mysterious than a position in that sorted line. Unlike an average, it is a statement about *how many people* had a given experience.

---

## ⚙️ How it works

### 🕰️ Four clocks, one request

DDIA2 (the second edition of *Designing Data-Intensive Applications*) pins the vocabulary down like this <abbr title="(pp. 37–39)">[i]</abbr>:

- 📡 **Response time** is what the client observes: from sending the request to receiving the answer, including *every* delay anywhere in the system <abbr title="(p. 38)">[i]</abbr>.
- ⚙️ **Service time** is how long a service spends actively processing the request <abbr title="(p. 38)">[i]</abbr>.
- 🚏 **Queueing delay** is time spent waiting rather than being processed. It can happen at several points: waiting for a free CPU core, waiting to buffer a response packet onto the network, or waiting behind other requests <abbr title="(p. 38–39)">[i]</abbr>.
- 💤 **Latency** is, strictly, a catchall for time in which the request is *latent*: it exists, but nothing is working on it. **Network latency** is the part spent traveling through the network <abbr title="(p. 39)">[i]</abbr>. [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials) covers where that time physically goes.

In everyday engineering speech, people use *"latency"* and *"response time"* interchangeably. That is usually harmless, but this book flags the distinction wherever it changes a decision. Saying *"service time"* when you mean it is also a quiet signal of precision in an interview.

```mermaid
flowchart LR
    C["Client"]:::client -->|"① network latency<br/>(request travels)"| LB["Load balancer"]:::edge
    LB -->|"② queueing delay<br/>(waiting for a free core)"| S["App service<br/>③ service time<br/>(actual processing)"]:::svc
    S -->|"④ query"| DB[("Database")]:::data
    DB -->|"rows"| S
    S -->|"⑤ network latency<br/>(response travels)"| C

    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge   fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc    fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data   fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
```

**The client's clock sees ① through ⑤ added together. The server's own instrumentation sees only ③**, plus whatever slice of ② happens inside the process.

Two identical requests can also have wildly different response times, even when they run exactly the same code. The randomness comes from mundane places:

- a context switch to a background process;
- a lost TCP packet waiting to be sent again;
- a garbage-collection pause (the program stops briefly to clean up memory);
- a page fault that forces a disk read;
- even mechanical vibration in the server rack <abbr title="(p. 39)">[i]</abbr>.

Variation contributed by the network has its own name: **jitter** <abbr title="(p. 40)">[i]</abbr>.

**Queueing is the biggest source of this variation, and it compounds.**

How much a server can handle at once depends on the kind of work:

- **CPU-bound work** keeps the processor busy the whole time. A server can process only about as many of these requests in parallel as it has CPU cores.
- **I/O-bound work** mostly waits on the network or disk rather than running. A server can hold far more of these requests in flight than it has cores `[web: Eli Bendersky — Concurrent Servers, Part 2: Threads]`.

Either way, it takes just a few slow requests at the head of the line to hold up everything behind them. That is head-of-line blocking at datacenter scale. The delayed requests *feel* slow to their clients while looking fast in the server's own accounting, which is exactly why you must measure response time **on the client side** <abbr title="(p. 39)">[i]</abbr>.

### 📉 Throughput, and the cliff at the edge of capacity

**Throughput** is the count: requests processed per second, or bytes per second <abbr title="(p. 37)">[i]</abbr>.

Any given set of hardware has a maximum throughput, and queueing ties response time to it. At light load, response time is roughly flat. As demand approaches capacity, more and more arriving requests find the CPUs busy and have to wait, so queueing delay rises *sharply*. This is the familiar hockey-stick curve <abbr title="(p. 37)">[i]</abbr>.

A highway behaves the same way. It flows well at half full, and it flows nearly as well a bit above that. Add the last few percent of cars, and everyone crawls. A system running near its capacity gets slow before it gets unavailable.

This is also how we define a **scalable** system: one whose maximum throughput you can raise significantly by adding resources <abbr title="(p. 37)">[i]</abbr>.

**It gets worse past the bend in the curve.**

When a nearly overloaded system slows down, clients time out and *retry*. That adds load to a system that was already drowning, which is called a **retry storm**. The system can lock itself into an overloaded state, known as a *metastable* state, until something resets it <abbr title="(p. 38)">[i]</abbr>.

The standard defenses each get proper treatment later in the book <abbr title="(p. 38)">[i]</abbr>:

- **exponential backoff** with jittered retry intervals: wait longer, and for a slightly random time, before each retry;
- **circuit breakers:** stop calling a service that keeps failing;
- **token buckets:** limit how fast requests may arrive;
- **load shedding:** reject some requests early to protect the rest;
- **backpressure:** tell senders to slow down.

For now, the takeaway is that you don't want to operate at the right-hand end of the throughput curve. A practical trigger for app servers is to start scaling when CPU utilization sits above ~70–80%.

**Throughput is also how you *describe load* in the first place.**

You might state it as requests per second, gigabytes of new data per day, or checkouts per hour. Sometimes a peak matters more than an average, such as the number of users online at once. You also need parameters that describe the shape of the load, like the read/write ratio, the cache hit rate, or the data items per user <abbr title="(p. 50)">[i]</abbr>.

Two questions then frame every scaling discussion <abbr title="(p. 50)">[i]</abbr>:

- With fixed resources, how does performance degrade as load grows?
- To hold performance constant, how much must resources grow?

**One formula ties throughput, latency, and concurrency together: Little's Law.**

Little's Law says that the average number of requests a system holds in flight at any instant equals the arrival rate multiplied by the average time each request spends in the system: *L = λ × W* `[web: J.D.C. Little — A Proof for the Queuing Formula L = λW]`.

A café works the same way. If 2 customers walk in every minute and each stays 30 minutes on average, you'll find about 60 people inside, so you need about 60 seats.

**Worked example.** A service handles λ = 2,000 requests/second with an average response time W = 60 ms (0.06 s). It holds L = 2,000 × 0.06 = **120 requests in flight** at any moment. That is the minimum thread-pool, connection-pool, or event-loop capacity the service needs, before you add any safety margin.

The same formula shows why growing response time is a capacity problem, not just a user-experience one. If the average grows from 60 ms to 600 ms while throughput holds steady, the number of requests in flight grows tenfold too, from 120 to 1,200. Undersized pools then start rejecting or queueing work that used to fit comfortably.

A slow tail has this effect because it drags the average up. If just 1% of requests stall for 6 seconds, they alone add 60 ms to the average, which roughly doubles the requests in flight.

### 📊 Percentiles: reading the distribution

**Response time is a distribution.**

Measure the same request a thousand times and you get a thousand different numbers. Most cluster together, and a few land far out <abbr title="(p. 40)">[i]</abbr>.

The **arithmetic mean** has a legitimate job: estimating throughput limits and capacity. But it is a poor answer to *"how long do users typically wait?"*, because it doesn't tell you how many users experienced any given delay <abbr title="(p. 40)">[i]</abbr>.

**Percentiles answer that question directly.**

Take all the response times in some window and sort them.

- The **median** (**p50**) is the halfway point: half of requests finish faster, half slower <abbr title="(p. 40)">[i]</abbr>.
- **p95**, **p99**, and **p999** sit further up the sorted line. They are the thresholds that 95%, 99%, and 99.9% of requests beat.
- A p95 of 1.5 s means 95 out of 100 requests finish in under 1.5 seconds, and 5 take longer <abbr title="(p. 40)">[i]</abbr>.

These high percentiles are called **tail latencies**, and they hit user experience directly <abbr title="(p. 40)">[i]</abbr>.

Feel the difference on a toy dataset. Here are ten measured response times, already sorted, in ms:

```text
32   38   41   45   52   58   71   105   260   1900
```

- The median is ~55 ms (between the 5th and 6th values).
- The p90 is 260 ms.
- The mean is 2,602 ÷ 10 = **260 ms**. A single outlier dragged it all the way up to the *90th percentile*.

Report the mean and you claim a *"typical"* experience that eight of the ten requests beat handily. Report p50/p95/p99 and the shape of reality survives.

*Simplification:* there are several conventions for picking a percentile out of a small sample, such as nearest-rank and interpolation. At monitoring volumes the difference vanishes. What matters with few samples is that high percentiles are jumpy, which is why dashboards compute them over rolling windows of many requests.

**How far up the tail should you care?**

Amazon specifies response-time requirements for its internal services at the **99.9th percentile**, even though that affects only 1 request in 1,000. The reason is the one from the opening: the slowest requests land on the customers with the most account data, who are the most valuable ones <abbr title="(p. 40–41)">[i]</abbr>.

But Amazon also concluded that optimizing the **99.99th** percentile was too expensive for the benefit.

Each extra *"nine"* chases an event ten times rarer. Those events increasingly come from random factors you cannot control, such as GC pauses, packet loss, and page faults. So the cost climbs while the payoff shrinks <abbr title="(p. 41, and the variance list from p. 39)">[i]</abbr>.

### 🌪️ Tail-latency amplification: fan-out multiplies your tail

This is where tail latency stops being a statistical footnote. A modern page load is rarely one backend call. A single user request commonly fans out to many internal services, and *even when the calls run in parallel, the user waits for the slowest one* <abbr title="(p. 41)">[i]</abbr>.

It's like a group dinner where nobody orders until everyone arrives. Each friend is usually on time. But invite a hundred of them, and somebody is almost certain to be late.

```mermaid
flowchart TD
    C["Client — one page load"]:::client --> G["Aggregator service<br/>fans out to 100 backends in parallel,<br/>cannot respond until every reply is in"]:::svc
    G --> B1["Backend 1<br/>replies in 180 ms"]:::svc
    G --> B2["Backend 2<br/>replies in 205 ms"]:::svc
    G --> B3["Backends 3–99<br/>reply in 150–250 ms"]:::svc
    G --> B100["Backend 100<br/>replies in 1.5 s — its 1-in-100 slow moment"]:::svc
    B1 --> M
    B2 --> M
    B3 --> M
    B100 --> M
    M["response = max(all 100 replies) ≈ 1.5 s<br/>one slow backend gates the whole request"]:::client --> C

    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef svc    fill:#dcfce7,stroke:#16a34a,color:#14532d;
```

**Run the numbers.**

Suppose every backend is individually healthy: its p99 is 1 second, so only 1% of its calls run long. Now fan out to 100 of them and wait for all.

- If latencies were independent, the chance that *every* call is fast is 0.99¹⁰⁰ ≈ 37%. So **about 63% of user requests are slower than 1 second**.
- A 1-in-100 event per backend has become nearly a 2-in-3 event per user.
- Even at a fan-out of 30, it's still 1 − 0.99³⁰ ≈ 26%.

This is **tail-latency amplification**: the more backend calls an end-user request touches, the greater the fraction of end-user requests that end up slow <abbr title="(p. 41)">[i]</abbr>.

**Name the simplification: independence is an idealization.**

In real fleets, slowness is *correlated*. A shared overloaded node, a GC storm, or a hot shard can slow many calls at once. That can concentrate the pain into fewer, worse requests or spread it further.

The general rule survives the caveat, and it has a hard design consequence. Your internal services must hold far stricter latency targets than the promise you make to users. The deeper and wider your call graph grows, the more its tails govern your architecture. That is precisely why Amazon manages internal services at p999 rather than at the median <abbr title="(p. 40–41)">[i]</abbr>.

### 📜 From percentiles to SLIs, SLOs, and SLAs

Teams write performance promises down as percentiles, using three related terms:

- **SLI** (service level indicator) is the thing you measure, such as client-observed response time or the fraction of non-error responses. (The term is Google SRE vocabulary rather than DDIA's; [web: Google SRE Book, *"Service Level Objectives"*].)
- **SLO** (service level objective) is the target. For example: *median response time < 200 ms and p99 < 1 s, with ≥ 99.9% of valid requests returning non-error responses* <abbr title="(p. 41–42)">[i]</abbr>.
- **SLA** (service level agreement) is a contract that attaches consequences, such as refunds, if the SLO is missed <abbr title="(p. 42)">[i]</abbr>.

Think of a pizza place. The delivery time on each order is the SLI. *"95% of pizzas within 30 minutes"* is the SLO. *"Late? It's free"* is the SLA.

Even defining what counts as *"available"* for an SLA is not straightforward <abbr title="(p. 42)">[i]</abbr>. Which requests count as *"valid"* is itself a negotiation, and the performance you promise is part of your [API's contract](/synapse/system-design-from-first-principles/foundations/api-design).

**In day-to-day operations, you compute percentiles over a rolling window of recent response times.**

The naive way is to keep every measurement and sort the list each minute. It works, but it's inefficient. Production systems use compact approximations such as HdrHistogram, t-digest, OpenHistogram, and DDSketch <abbr title="(p. 42)">[i]</abbr>.

One rule matters more than the machinery. To combine response-time data across machines or across time windows, you must **add the histograms** (counts of how many requests fell into each time range). Never average the percentiles <abbr title="(p. 42)">[i]</abbr>. The Pitfalls section shows how that mistake produces a made-up number.

---

## ⚖️ Trade-offs

Choosing *which* number to optimize is a genuine [trade-off decision](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs), not a formality. Each step up the percentile ladder buys protection against rarer events at a steeply rising cost.

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Optimize the mean | Clean capacity math — the mean is the right input for throughput and cost estimates <abbr title="(p. 40)">[i]</abbr> | Says nothing about how many users wait how long; one outlier distorts it | Capacity planning and cost models — never as the UX claim |
| Target p50 | "The typical user is fine"; cheap to hit | Half of all requests are beyond it; the tail is free to rot unnoticed | Early-stage products; coarse health signals |
| Target p95–p99 | Covers the vast majority of requests; catches systemic slowness early | Needs percentile infrastructure (histograms, rolling windows); noisier than p50 | The default user-facing SLO <abbr title="(p. 41–42)">[i]</abbr> |
| Target p999 | Protects the worst-served 1-in-1,000 — at Amazon, the highest-value customers <abbr title="(p. 40–41)">[i]</abbr> | Expensive engineering against rare, often externally-caused events | High-value transactional paths at large scale |
| Target p9999 | Almost nothing beyond p999 | Amazon judged it too costly for the benefit; dominated by factors outside your control <abbr title="(p. 41)">[i]</abbr> | Almost never — know *why* before promising it |

Where you measure is a second choice with the same shape:

- **Server-side metrics** are cheap and precise about service time. They are blind to the network and to queueing in front of the process.
- **Client-side measurement** sees the truth users experience, but it is noisier and harder to collect <abbr title="(p. 39)">[i]</abbr>.

Mature setups do both, and they alert on the client-side numbers.

---

## 🔢 Numbers that matter

Carry these reference figures into any design discussion. The estimation method that uses them lives in [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers), which also has the full 2025 hardware table.

| Figure | Value | Source |
| --- | --- | --- |
| Reading "p95 = 1.5 s" | 95 of 100 requests beat 1.5 s; 5 don't | DDIA2 p. 40 |
| Amazon's internal latency bar | p999 (1 in 1,000), because slow requests hit the biggest accounts | DDIA2 pp. 40–41 |
| Percentile Amazon rejected | p9999 — too costly, diminishing returns | DDIA2 p. 41 |
| A well-formed SLO | median < 200 ms; p99 < 1 s; ≥ 99.9% non-error | DDIA2 pp. 41–42 |
| Same-region network round trip | 1–2 ms | `[web: Colin Scott — Latency Numbers Every Programmer Should Know]` |
| Cross-region round trip | 50–150 ms | `[web: Colin Scott — Latency Numbers Every Programmer Should Know]` |
| In-memory cache read | < 1 ms | `[web: Colin Scott — Latency Numbers Every Programmer Should Know]` |
| DB read, cached / disk | 1–5 ms / 5–30 ms; commit 5–15 ms | Rule of thumb, not from source |
| Message-queue hop, in-region | 1–5 ms end-to-end | Rule of thumb, not from source |

**The famous *"latency costs revenue"* figures deserve honest handling**, because DDIA2's own sidebar shows the much-cited data is shaky <abbr title="(all p. 41)">[i]</abbr>:

- **Google, 2006:** a claim that a 400→900 ms slowdown cut traffic and revenue by roughly 20%.
- **Google, 2009:** a more careful experiment that contradicts the earlier figure. It found that 400 ms of added latency cost only about 0.6% fewer searches per day.
- **Bing, 2009:** a different story again. A 2-second slowdown cut ad revenue by 4.3%.
- **Akamai:** a study claiming that 100 ms of latency costs up to 7% of conversions. It undermines itself, because its fastest pages were often near-empty error pages, which also convert poorly.
- **Yahoo:** a study that did control for result quality. It found that ≥ 1.25 s of speed difference produced 20–30% more clicks on the fast side.

Latency clearly matters, but no single magic number survives scrutiny. Quote the spread, not a slogan, and measure your own funnel.

---

## 🏭 In production

**The measurement pipeline is where this lesson becomes an engineering practice.**

Real monitoring stacks don't store every response time forever. They maintain per-service, per-minute histograms using the compact structures from earlier (HdrHistogram, t-digest, OpenHistogram, DDSketch), and they compute rolling p50/p95/p99 curves from them <abbr title="(p. 42)">[i]</abbr>.

That choice comes with an architectural rule: store and transmit *histograms*, not precomputed percentiles. You can add histograms across machines and time windows, but you cannot meaningfully combine percentiles afterwards <abbr title="(p. 42)">[i]</abbr>. Fleet-wide dashboards, region rollups, and month-end SLO reports all depend on getting that one decision right early.

**Where you put the probe changes what you can see.**

Server-side timing misses queueing in front of the process and everything the network does. Those are the exact places where head-of-line blocking hides. So serious teams treat client-observed (real-user) response time as the official SLI and keep server-side service time as a diagnostic <abbr title="(p. 39)">[i]</abbr>.

**Percentile SLOs then become the operating contract.**

- **Internally**, Amazon-style organizations hold services to p999 targets, so that fan-out amplification doesn't destroy the end-user experience <abbr title="(p. 40–41)">[i]</abbr>.
- **Externally**, SLAs attach financial consequences, such as refunds, to missed SLOs <abbr title="(p. 42)">[i]</abbr>.

Beware the fine print. It is genuinely hard to decide which requests are *"valid,"* what counts as an error, and over what window to compute availability <abbr title="(p. 42)">[i]</abbr>. Contracts have been argued over less.

**Finally, capacity and latency meet in production the ugly way.**

A service running hot doesn't degrade linearly. Trouble arrives in stages:

1. Queueing pushes the tail out first. Your p99 alarms fire while p50 looks fine.
2. Timeouts trigger retries.
3. The retry storm can hold the system in a metastable overloaded state, even after the original spike has passed <abbr title="(p. 38)">[i]</abbr>.

The production answer is the set of defenses named earlier: backoff with jitter, circuit breakers, token buckets, load shedding, and backpressure <abbr title="(p. 38)">[i]</abbr>. Your percentile dashboard is the early-warning system that tells you they're about to be needed.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The averaging-percentiles trap.** Ten app servers each report a per-minute p99, and a dashboard averages them into a "fleet p99." That number is fiction: "averaging percentiles … is mathematically meaningless. The right way … is to add the histograms" <abbr title="(DDIA2, p. 42)">[i]</abbr>.

The same applies over time. The day's p99 is not the mean of 1,440 per-minute p99s. If a monitoring tool offers `avg(p99)`, what it computes is not a percentile of anything.

</div>

Interviewers reliably probe these other traps:

- **Quoting service time as response time.** *"The database lookup takes 10 ms, so the API responds in 10 ms"* ignores queueing delay and two trips across the network <abbr title="(p. 38–39)">[i]</abbr>. Expect the follow-up: *"Measured where?"* The right answer is client-side, because head-of-line blocking makes server-side numbers optimistic <abbr title="(p. 39)">[i]</abbr>.
- **Treating p99 as the worst case.** p99 says nothing about the worst 1%. At 10 million requests/day, 100,000 daily requests live beyond your p99. Per Amazon's finding, they may skew toward your most valuable users <abbr title="(p. 40–41)">[i]</abbr>.
- **Forgetting that sessions amplify like fan-outs do.** A user who performs 20 actions meets your p99 tail with probability 1 − 0.99²⁰ ≈ 18%. It's the same arithmetic as backend fan-out, with the same independence caveat. *"1%"* events are everyday events at session scale.
- **Promising heroic percentiles.** An SLO of p9999 sounds rigorous, but it is mostly a commitment to chase GC pauses and packet loss forever <abbr title="(p. 41)">[i]</abbr>. Say what each nine costs.
- **Overestimating baseline latencies, then over-building.** Candidates often assume a simple indexed database lookup is slow, when it's on the order of 10 ms. Then they bolt on a cache the design didn't need, or add a message queue to *"buffer"* 5k writes/second that a tuned Postgres handles natively. Justify infrastructure with numbers, not vibes. It's one of the calibration signals covered in [The Interview at 10,000 Feet](/synapse/system-design-from-first-principles/foundations/the-interview-at-10000-feet).

---

## ✅ Check yourself

```quiz
{
  "prompt": "A dashboard shows your API's p95 response time is 1.5 s. What does that actually claim?",
  "options": ["The average request takes 1.5 s", "The slowest request observed took 1.5 s", "95 of every 100 requests finish in under 1.5 s; 5 take longer", "95% of servers respond within 1.5 s"],
  "answer": "95 of every 100 requests finish in under 1.5 s; 5 take longer"
}
```

```quiz
{
  "prompt": "In one minute a service handles 100 requests: 90 finish in 100 ms, 9 in 500 ms, and 1 in 4,000 ms. Compute the median and the mean. Which statement is true?",
  "options": ["Median 175 ms, mean 100 ms — the median is inflated by the outlier", "Median 100 ms, mean 175 ms — the mean nearly doubles the typical user's actual wait", "Median and mean are both about 100 ms — the outlier is too rare to matter", "Median 100 ms, mean 500 ms — the mean equals the p99"],
  "answer": "Median 100 ms, mean 175 ms — the mean nearly doubles the typical user's actual wait"
}
```

```quiz
{
  "prompt": "Each of 100 backends has a p99 of 1 s (1% of its calls run longer). A user request calls all 100 in parallel and must wait for every reply. Assuming independent latencies, roughly what fraction of user requests take longer than 1 s?",
  "options": ["About 1%", "About 10%", "About 63%", "About 99%"],
  "answer": "About 63%"
}
```

```quiz
{
  "prompt": "You have sixty per-minute p99 values for the last hour and need the hour's true p99. What is the statistically valid method?",
  "options": ["Average the sixty p99 values", "Take the largest of the sixty p99 values", "Take the median of the sixty p99 values", "Merge the sixty underlying histograms and read the p99 from the combined distribution"],
  "answer": "Merge the sixty underlying histograms and read the p99 from the combined distribution"
}
```

<details>
<summary>Why did Amazon set internal response-time requirements at p999 — and why stop there rather than p9999?</summary>

**Why p999:** the slowest 1-in-1,000 requests were systematically the ones from customers with the most account data, who were the most valuable customers. So the far tail was worth real engineering effort <abbr title="(p. 40–41)">[i]</abbr>.

**Why not p9999:** Amazon judged the slowest 1 in 10,000 too expensive for the benefit. At that rarity, random factors you can't control dominate response times: GC pauses, packet retransmissions, page faults. Cost rises steeply while returns diminish <abbr title="(p. 39, 41)">[i]</abbr>.

</details>

<details>
<summary>Your server-side p99 is a healthy 40 ms, but clients report a p99 near 900 ms. Name at least three places the missing time can hide.</summary>

1. **Queueing before your process ever sees the request.** It can happen in the load balancer, in the OS accept queue, or behind slow requests occupying all the cores (head-of-line blocking). Server-side timers structurally miss all of it <abbr title="(p. 38–39)">[i]</abbr>.
2. **Network latency and its problems, in both directions:** packet loss and TCP retransmission, plus jitter <abbr title="(p. 39–40)">[i]</abbr>.
3. **Client-side effects** the server can't observe at all.

This gap is exactly why DDIA2 says you must measure response time on the client side <abbr title="(p. 39)">[i]</abbr>.

</details>

<details>
<summary>Draft a defensible SLO for a checkout API, and say why each clause is there.</summary>

Following the DDIA2 example shape <abbr title="(pp. 41–42)">[i]</abbr>: *"Median response time under 200 ms and p99 under 1 s, measured client-side; at least 99.9% of valid requests return non-error responses over the calendar month."*

- **The median clause** protects the typical experience.
- **The p99 clause** bounds the tail, where the highest-value users often live.
- **"Measured client-side"** closes the head-of-line-blocking loophole.
- **The error-rate clause** makes "fast but wrong" a violation.
- **The explicit window and the "valid requests" wording** avoid the unclear definitions that make SLAs contentious <abbr title="(p. 42)">[i]</abbr>.

</details>

---

## 🔬 PoC — Proof of concepts

Measuring latency honestly is harder than it looks. These tools and talks show why:

- [HdrHistogram](https://github.com/HdrHistogram/HdrHistogram) — Gil Tene's high-dynamic-range
  histogram: the standard way to record p99/p999 across many orders of magnitude without the
  averaging that hides the tail. Ports exist for most languages.
- [How NOT to Measure Latency](https://www.infoq.com/presentations/latency-response-time/) — Gil
  Tene's talk on *coordinated omission*, the single most common way a percentile number quietly
  lies about the system it claims to describe.
- [Latency Numbers Every Programmer Should Know, interactive](https://colin-scott.github.io/personal_website/research/interactive_latency.html)
  — the same constants this lesson uses, adjustable by year so you can watch which ones actually
  improved.

**How coordinated omission works.** A closed-loop load generator waits for each response before it
sends the next request. When the system stalls, the generator stalls too. The stall doesn't get
recorded as many slow measurements. The requests that would have arrived during it produce *no
measurement at all*.

So the load generator quietly deletes the worst data points from the sample. The reported percentiles
look far better than what real, open-loop traffic would have experienced
`[web: Gil Tene — How NOT to Measure Latency, InfoQ]`.

---

## 📚 Sources

- DDIA2 ch. 2 pp. 37–42 (describing performance; response time vs. latency vs. service time; queueing and head-of-line blocking; percentiles and tail latency; Amazon p999/p9999; tail-latency amplification; SLOs/SLAs; percentile estimation and histogram aggregation).
- DDIA2 ch. 2 p. 38 (retry storms, metastable failure, overload mitigations); pp. 49–52 (describing load; two lenses on rising load).
- DDIA2 ch. 2 p. 41 (latency-vs-revenue studies: Google 2006/2009, Bing 2009, Akamai, Yahoo — reliability caveats as given in the source).
- [web: <a href="https://sre.google/sre-book/service-level-objectives/" target="_blank" rel="noopener noreferrer">Google SRE Book, "Service Level Objectives"</a>] — the term SLI only; all SLO/SLA substance from DDIA2.
- [web: <a href="https://pubsonline.informs.org/doi/10.1287/opre.9.3.383" target="_blank" rel="noopener noreferrer">J.D.C. Little — A Proof for the Queuing Formula L = λW, Operations Research, 1961</a>] — Little's Law statement and the concurrency worked example.
- [web: <a href="https://colin-scott.github.io/personal_website/research/interactive_latency.html" target="_blank" rel="noopener noreferrer">Colin Scott — Latency Numbers Every Programmer Should Know</a>] — same-region/cross-region round trip and in-memory cache-read reference figures. The DB-read and message-queue rows in "Numbers that matter" are not from this or any other cited source and are marked "Rule of thumb, not from source" in the table.
- [web: <a href="https://www.infoq.com/presentations/latency-response-time/" target="_blank" rel="noopener noreferrer">Gil Tene — How NOT to Measure Latency, InfoQ</a>] — the coordinated-omission mechanism.
- [web: <a href="https://eli.thegreenplace.net/2017/concurrent-servers-part-2-threads/" target="_blank" rel="noopener noreferrer">Eli Bendersky — Concurrent Servers, Part 2: Threads</a>] — CPU-bound vs. I/O-bound concurrency scope note.
