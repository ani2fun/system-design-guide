---
title: "Observability"
summary: "Metrics, logs, and traces — how you know what a running system is doing, and how to define an SLO with an error budget and alert on symptoms."
essential: true
---

# 🔭 Observability

> **Prerequisites:** [Latency, Throughput & Percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles), [Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements) | **You'll be able to:** pick the right signal (metric, log, or trace) for a given question; define an SLO with an error budget from percentile targets; and design alerts that page on user-facing symptoms instead of every CPU spike.

---

## 🤷 Why Bother?

It's 3 a.m., and checkouts are failing. A dashboard shows the error rate climbing, but it can't tell you *why*.

Is it the payment service? Its database? One bad machine? Something three hops away that just got slow?

You have thousands of machines and dozens of services, and each request touches ten of them before a user sees an error. The system is running. You just have no idea what it's doing.

**Observability** closes that gap. A system is observable when you can answer questions about its inside *from the outside*, using data it already produces, **without shipping new code to add a print statement**. That's more than *"monitoring"*:

- **Monitoring** answers questions that you knew to ask in advance: *"is CPU above 90%?"*
- **Observability** lets you ask questions that you did *not* expect: *"why are checkouts from this one region slow, only for logged-in users?"*

At small scale, you log in to the one machine and read its log. At large scale, you can't. It's one machine of thousands, the request crosses services that different teams own, and the failure comes and goes. So the system has to tell you what happened, in a form that you can search and add up afterward.

DDIA treats this as part of **operability**, which means making life easy for the people who run the system. It's blunt about the stakes: *"good operations can often work around the limitations of bad (or incomplete) software, but good software cannot run reliably with bad operations"* <abbr title="[DDIA2 p.53]">[i]</abbr>. It lists monitoring, observability, and predictable behavior among the things that a good data system must offer <abbr title="[DDIA2 p.54]">[i]</abbr>. You can't fix what you can't see.

---

## 💡 Intuition first

Think about a car that's behaving strangely. Three kinds of information help you find out why.

- **The dashboard gauges** (speed, fuel, temperature) are always on, and one glance is enough. They're perfect for spotting a *trend*: the temperature is creeping up. That's a **metric**, a number measured over time. It tells you *that* something is wrong, but not the story.
- **The mechanic's notes** are detailed and have a time: *"10:42, heard a knock under load; 10:45, smell of coolant."* That's a **log**, a record of one event, with as much context as you cared to write. Logs answer *"what exactly happened at this moment?"* But you get one entry per event, so a busy garage fills its notebook fast.
- **The GPS history** shows the route, the stops, and how long each leg took. That's a **trace**, the path of one journey from end to end. When a request passes through ten services, only a trace shows you the *whole path*, and which leg was slow.

So hold on to this: **metrics for trends, logs for detail, traces for the path across services.** These are the **three pillars of observability**. Mature systems produce all three, and connect them to dashboards that you watch and alerts that wake you up.

---

## ⚙️ How it works

Each pillar is a different shape of data, with a different cost. Once you know the shapes, you can choose well under pressure.

### 📈 Metrics — numbers over time

A **metric** is a series of measurements: a name, a value, a time, and a few **labels** such as `service=checkout, region=us-east, status=500`. Each data point is just a few numbers. So metrics are very cheap to store and, more importantly, cheap to **add up**.

You can sum or average millions of points in milliseconds. That's why dashboards and alerts are built on them. *"Requests per second by status code, over the last hour"* is one fast query.

Metrics come in three common types:

- **counters** only go up, like the total number of requests;
- **gauges** go up and down, like the length of a queue;
- **histograms** count how many values fell into each range, which is how you calculate percentiles.

They live in a **time-series database**, which [Specialized Stores](/synapse/system-design-from-first-principles/building-blocks/specialized-stores) covers.

*Which* metrics should you collect? Two simple methods keep you from drowning in numbers:

- **RED** looks at a service from the caller's side: **R**ate (requests per second), **E**rrors (how many fail), and **D**uration (how long they take, as a distribution).
- **USE** looks at anything with a limited capacity, such as a CPU, a disk, or a connection pool: **U**tilization (how busy it is), **S**aturation (how much work is waiting), and **E**rrors [web: Tom Wilkie, *"The RED Method"*; web: Brendan Gregg, *"The USE Method"*].

RED tells you that users are suffering. USE often tells you *why*. If a service reports its RED metrics, and the USE metrics of its critical resources, you can diagnose most problems from its dashboard alone.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**Definition — cardinality.** The cardinality of a metric is how many different combinations of labels it has. `http_requests{service, region, status}` with 5 services × 4 regions × 6 status codes gives you 120 time series.

Now add a `user_id` label with a million users. You get at least a *million* series for that one metric, each stored and indexed separately. High cardinality is one of the most common ways that the cost of metrics explodes.

</div>

### 📜 Logs — discrete events with context

A **log** is a record of one event, written the moment it happens, with whatever context the code added. A metric boils reality down to a number. A log keeps the details: *this* user, *this* order, *this* error message. When a metric has told you *that* checkouts are failing, a log tells you *why this one* did.

Use **structured logging**. Write each event as data that a machine can read, not as a free sentence. A log store can filter and group `{"level":"error","order_id":"A1","svc":"payment","err":"timeout","trace_id":"7f3a"}`. It can't easily do that with `"payment failed for order A1"`.

The catch is **cost**. You store every event in full, so logs grow with your traffic, and at high volume they cost far more than metrics. The usual answer is **sampling**.

Keep every error and warning, because they're rare and precious. Keep only a small share of the successful requests, say 1%, because they all look alike. You almost always still have an example of the failure, at a fraction of the bill.

### 🧵 Traces — one request across many services

Split a monolith into [microservices](/synapse/system-design-from-first-principles/production-engineering/service-architecture), and one user action spreads over many services, each with its own logs and metrics. Nobody's view answers "where did *this request* spend its time?" anymore. The story lies scattered over ten machines. **Distributed tracing** puts it back together.

It rests on two ideas:

- **A span** is one piece of work: one service doing one operation. It records when it started, how long it took, and what happened.
- **A trace** is all the spans of one request, arranged as a tree, and tied together by one **trace ID**.

The first service that receives the request creates the trace ID. When it calls another service, it **passes along** the trace ID and its own **span ID** in the request headers. The next service creates its own span underneath, and passes the IDs on in turn. It works like a tracking number on a package: every depot scans the same number, so you can see the whole journey.

The result shows you cause and effect. The request spent 12 ms in the gateway, 8 ms in checkout, and then *480 ms* waiting for the payment service's database. Now the slow leg is obvious, and you know which team to call.

The industry standard for this is **OpenTelemetry (OTel)** [web: OpenTelemetry documentation, *"Traces"* & *"Context Propagation"*]. By default, it passes the IDs along in a standard header called `traceparent` [web: W3C Trace Context]. So services in different languages, owned by different teams, still join into one trace.

Storing every span of every request is expensive, so teams almost always **sample** traces. They either decide at the start (head-based, for example keep 1%), or after the request finishes (tail-based). The second way lets you keep the slow and failed ones on purpose.

**The three pillars work together.** What connects them is a shared `trace_id`, on the log line, on the trace, and even as an example attached to a metric. So you can go from *"the p99 latency jumped"* to *"here's one of those slow requests"* to *"here's the error log from its slow part."* That move is the daily work of debugging a distributed system.

```mermaid
flowchart LR
  App["Service<br/>(instrumented app)"]
  App -->|"numeric samples"| M["Metrics<br/>time-series DB"]
  App -->|"structured events"| L["Logs<br/>log store"]
  App -->|"spans + trace id"| T["Traces<br/>trace store"]
  M --> DB["Dashboards"]
  L --> DB
  T --> DB
  M --> AL["Alerting<br/>(SLO rules)"]
  L --> AL
  AL -->|"symptom breach"| OC["On-call<br/>engineer (page)"]
  DB --> OC
  classDef svc  fill:#dcfce7,stroke:#16a34a,color:#14532d;
  classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
  classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
  classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
  class App svc;
  class M,L,T data;
  class DB,AL edge;
  class OC client;
```

Here's one traced request as it crosses three services. Each span sits under the one that called it, and all of them share the trace ID `7f3a`:

```mermaid
sequenceDiagram
  autonumber
  participant U as Client
  participant GW as API Gateway (span A)
  participant CO as Checkout (span B)
  participant PAY as Payment (span C)
  U->>GW: POST /checkout (new trace_id=7f3a)
  Note over GW: span A starts<br/>trace=7f3a parent=root
  GW->>CO: call (headers: trace=7f3a, parent=A)
  Note over CO: span B starts<br/>trace=7f3a parent=A
  CO->>PAY: call (headers: trace=7f3a, parent=B)
  Note over PAY: span C starts<br/>trace=7f3a parent=B<br/>480 ms on DB — the slow leg
  PAY-->>CO: response (span C ends)
  CO-->>GW: response (span B ends)
  GW-->>U: 200 OK (span A ends)
```

### 🎯 Turning signals into promises: SLI, SLO, error budget

Signals are worthless until you decide, as a number, what *"working"* means. Here the percentiles from the [latency lesson](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles) become part of daily operations. You need three terms:

- **SLI (Service Level *Indicator*):** a measurement of one part of the user's experience. *"The share of HTTP requests that succeed in under 300 ms."*
- **SLO (Service Level *Objective*):** a target for that measurement, over a period. *"99.9% of valid requests succeed within 300 ms, over 28 days."* DDIA's example has the same shape: a median under 200 ms, a p99 under 1 s, and at least 99.9% of valid requests without an error <abbr title="[DDIA2 p.41–42]">[i]</abbr>.
- **SLA (Service Level *Agreement*):** a contract that says what happens if you miss the SLO, such as a refund <abbr title="[DDIA2 p.42]">[i]</abbr>. The SLO is your own target, and it's usually stricter than what you promise customers.

Notice *why* the target is a percentile and not an average. The average hides the slowest requests, and those often belong to your most valuable users. Amazon sets response-time goals for its internal services at the **99.9th percentile**, because the customers with the slowest requests are often the ones with the most data <abbr title="[DDIA2 p.40–41]">[i]</abbr>.

**The quietly powerful idea is the error budget.** If your SLO is 99.9% success, then 0.1% of requests are *allowed* to fail. Treat that 0.1% like a monthly allowance. Reliability is no longer an impossible absolute (*"never fail"*), but a rate that you manage:

- Spend it slowly, and everything is fine.
- Spend it fast, like when a bad deploy burns half of it in an hour, and that's your signal to stop shipping features and stabilize.

A stable system that never ships is a failure too. So the error budget settles the argument between shipping fast and staying reliable. While budget remains, ship. When it's gone, releases stop, and nobody has to negotiate, because everyone agreed to the rule in advance [web: Google SRE Book, *"Service Level Objectives"* & *"Embracing Risk"*].

---

## ⚖️ Trade-offs

The three pillars answer different questions, at very different costs. Use a log for a trend, or a metric for one user's problem, and you either see nothing or blow your budget.

| Pillar | Cost at volume | Cardinality tolerance | Best for |
| --- | --- | --- | --- |
| **Metrics** | Cheapest — pre-aggregated numbers, storage flat in traffic | **Low** — cost explodes with distinct label combinations (per-user labels are fatal) | Trends, dashboards, alerting; "is it broken and by how much, over time?" |
| **Logs** | Expensive — one full record per event, scales with traffic | **High** — arbitrary context per event is the whole point | The specifics of one event; "*why* did this exact request fail?" |
| **Traces** | Expensive — many spans per request; almost always sampled | **High** — rich per-span metadata | The path across services; "*where* did this request spend its time / fail?" |

In practice, **detect** with metrics, which are cheap and always on. Then **diagnose** with traces (find the slow or failing hop) and logs (read the details of that hop). Building dashboards from logs is slow and expensive. Squeezing details about single requests into metric labels makes cardinality explode. Use each one for its shape.

---

## 🔢 Numbers that matter

- **Use percentiles, not averages.** Quote the p50 (a typical request), the p99, and sometimes the p999. The average hides the slowest requests. A p95 of 1.5 s means that 5 of every 100 requests take 1.5 s *or longer* <abbr title="[DDIA2 p.40]">[i]</abbr>.
- **Slow calls add up.** Say that one call in 100 is slow. A request that makes 100 such calls in parallel must wait for the slowest one. So roughly **63%** of user requests will be slow (1 − 0.99¹⁰⁰). The effect is called tail latency amplification <abbr title="[DDIA2 p.41]">[i]</abbr>, and it's a direct argument for tracing.
- **Never average percentiles.** You can't average the p99s of several machines or minutes. DDIA warns that doing so *"is mathematically meaningless. The right way of aggregating response time data is to add the histograms"* <abbr title="[DDIA2 p.42]">[i]</abbr>. So report histograms, and add those. Libraries such as t-digest, HdrHistogram, and DDSketch do it efficiently <abbr title="[DDIA2 p.42]">[i]</abbr>.
- **Think of the *"nines"* as a budget.** 99.9% availability allows ~43 minutes of downtime in a 30-day month, and 99.99% allows ~4.3 minutes. `Rule of thumb, not from source:` each extra nine costs about 10× more. Amazon met the same kind of limit with latency. It found that optimizing the 99.99th percentile was too expensive for the benefit <abbr title="[DDIA2 p.41]">[i]</abbr>.
- **Sampling.** Teams commonly keep ~1% of traces and success logs, and 100% of errors and warnings. The exact share trades cost against the chance that you have an example of a rare failure.

---

## 🏭 In production

Real systems run all three pillars together, with SLOs on top to guide decisions.

**Google's Site Reliability Engineering (SRE) book is the standard playbook.** Its chapter **"Monitoring Distributed Systems"** names **four golden signals** that every user-facing system should watch: latency, traffic, errors, and saturation. That's RED, plus the saturation from USE [web: Google SRE Book, *"Monitoring Distributed Systems"*]. Its chapter **"Service Level Objectives"** describes how to pick a target deliberately below 100%, and let the resulting budget decide how fast you release [web: Google SRE Book, *"Service Level Objectives"*]. The deeper point is cultural. Reliability is a *feature that you budget for*, not an absolute that you promise and then quietly break.

**The tools have largely settled:**

- **Prometheus** (which collects metrics by asking each service for them) with **Grafana** (dashboards) is the usual open-source choice for metrics.
- **OpenTelemetry** is the vendor-neutral standard for producing all three signals, so you aren't locked into one product [web: OpenTelemetry documentation].
- Today's distributed tracing goes back to Google's **Dapper** paper, which made the idea of spans and trace IDs popular.
- Logs commonly land in Elasticsearch, OpenSearch, or Loki, where you can search them.

**Measure on the client side where you can.** The client sees network delays and waiting time that the server never notices. A few slow requests can hold up everything behind them (*head-of-line blocking*), and only the client sees the full wait <abbr title="[DDIA2 p.39]">[i]</abbr>.

**Observability isn't free.** At large scale, it becomes a significant system of its own, with its own storage, its own bill, and its own failures. That's why sampling, cardinality, and how long you keep data are real engineering decisions, not afterthoughts.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Alert on symptoms, not causes.** The classic mistake is to wake someone for every CPU spike, every disk at 80%, and every short blip. A CPU at 95% isn't a problem *if users don't notice*. It may just be healthy batch work.

Paging on causes creates **alert fatigue**. Engineers drown in noise, learn to ignore the pager, and miss the one alert that mattered.

So page people for **symptoms that users feel**, such as an error budget that's burning too fast. Those are, by definition, the things that a person must fix now. Causes belong on dashboards that you open *after* the page [web: Google SRE Book, "Monitoring Distributed Systems"].

</div>

Interviewers probe these traps too:

- **High-cardinality metrics.** Put `user_id`, `request_id`, or a raw URL into a metric label, and the number of time series grows without limit. It can take down your metrics system. Those details belong in **logs or traces**. If someone asks *"how would you track latency per user?"*, that's the answer.
- **Averages instead of percentiles.** Say *"average latency is 200 ms,"* and the follow-up is *"and your p99?"* A healthy average often hides terrible slow requests. And never average percentiles from different sources. Add their histograms <abbr title="[DDIA2 p.40–42]">[i]</abbr>.
- **Mixing up the pillars.** *"I'll grep the logs to build a dashboard"* is slow and expensive, so use metrics. *"I'll add a metric per request ID"* is a cardinality bomb, so use traces. Interviewers listen for whether your signal *fits the question*.
- **Logs without structure or trace IDs.** If you can't connect a log line to a trace, debugging becomes archaeology. Structured logs with a `trace_id` make the move from metric to trace to log possible.
- **An SLO of 100%.** Promise perfection, and you have no error budget, every deploy risks the company, and you'll miss the target anyway. The senior answer picks a deliberate target below 100%, and manages the budget.

---

## ✅ Check yourself

```quiz
{"prompt": "Checkouts are failing intermittently and you need to know which downstream service in a 6-service request path is causing the slow leg for a specific failing request. Which pillar answers this most directly?", "options": ["Metrics", "Logs", "Traces", "A CPU dashboard"], "answer": "Traces"}
```

```quiz
{"prompt": "Your SLO is 99.9% of requests succeeding, measured over 28 days. A bad deploy this morning caused a spike that consumed 70% of the month's error budget in one hour. What does the error-budget discipline say you should do?", "options": ["Nothing — you are still within the 99.9% SLO for the month", "Halt feature releases and prioritize stabilizing reliability until the budget recovers", "Immediately tighten the SLO to 99.99%", "Delete the alert so it stops paging"], "answer": "Halt feature releases and prioritize stabilizing reliability until the budget recovers"}
```

```quiz
{"prompt": "A teammate proposes adding a `user_id` label (millions of distinct users) to your `http_request_duration` metric so you can chart latency per user. What is the main problem?", "options": ["Metrics cannot store durations", "It creates millions of time series (cardinality explosion), which can overwhelm the metrics backend and cost", "Percentiles cannot be computed from durations", "user_id is not a valid label name"], "answer": "It creates millions of time series (cardinality explosion), which can overwhelm the metrics backend and cost"}
```

```quiz
{"prompt": "Which alerting policy best avoids alert fatigue while still catching real problems?", "options": ["Page on-call whenever any host's CPU exceeds 85%", "Page on-call for every ERROR log line", "Page on-call when a user-facing SLI breaches its SLO (error budget burning too fast); keep cause-level signals on dashboards", "Disable paging and rely on users to report outages"], "answer": "Page on-call when a user-facing SLI breaches its SLO (error budget burning too fast); keep cause-level signals on dashboards"}
```

<details>
<summary>Why is p99 latency, not average latency, the right basis for a latency SLO — and why can't you average p99s across your ten servers?</summary>

**Why the p99:** An average squeezes everything into one number, and the many fast requests dominate it. So it hides the slow **tail**. But the tail is what frustrates people, and the slowest requests often come from your most valuable customers, the ones with the most data. That's why Amazon uses the 99.9th percentile <abbr title="[DDIA2 p.40–41]">[i]</abbr>. A p99 target makes a direct statement about the slowest 1%.

**Why you can't average them:** A percentile describes a whole *distribution*. It isn't a value that you can add and divide, so DDIA calls averaging percentiles "mathematically meaningless" <abbr title="[DDIA2 p.42]">[i]</abbr>.

**What to do instead:** Have each server report a **histogram**. Add the histograms, and read the percentile from the total. Libraries such as t-digest, HdrHistogram, and DDSketch do it efficiently <abbr title="[DDIA2 p.42]">[i]</abbr>.

</details>

<details>
<summary>You have metrics, logs, and traces all wired up. Walk through how you'd use all three to debug a "checkout latency spiked at 09:15" report.</summary>

1. **Start with metrics.** The RED dashboard confirms that checkout's p99 jumped at 09:15, and shows the error rate and the traffic. Now you know *that* it's real, *how bad* it is, and *when* it started.
2. **Move to traces.** Open some slow requests from that period (tail-based sampling helps here), and find *which hop* took the time. Say that the payment service's database span went from 8 ms to 480 ms.
3. **Move to logs.** Search the payment service's logs for the `trace_id` of that slow request, and read the *details*. Perhaps it ran out of database connections, which is a saturation problem that USE would show.

Metrics detected it, traces located it, and logs explained it. The shared `trace_id` makes each step possible.

</details>

---

## 🔬 PoC — Proof of concepts

The three pillars — metrics, logs, traces — in the open-source stack that defines them today:

- [Prometheus](https://github.com/prometheus/prometheus) — the de-facto metrics system: the pull
  model, the time-series data model and PromQL, all of which this lesson's metrics section describes.
- [OpenTelemetry](https://github.com/open-telemetry/opentelemetry-specification) — the vendor-neutral
  standard for traces, metrics and logs; the spec that lets instrumentation outlive any one backend.
- [Grafana](https://github.com/grafana/grafana) — the visualization and alerting layer over all of
  it; where dashboards and SLO burn-rate alerts actually live.

---

## 📚 Sources

- DDIA2 ch. 2 pp. 38–42 (response-time percentiles, tail-latency amplification, SLI/SLO/SLA, histograms — the percentile/SLO grounding); pp. 53–54 (operability, monitoring, and observability as maintainability).
- <a href="https://sre.google/sre-book/monitoring-distributed-systems/" target="_blank" rel="noopener noreferrer">web: Google SRE Book, *"Monitoring Distributed Systems"*</a> — four golden signals; symptom-based alerting.
- <a href="https://sre.google/sre-book/service-level-objectives/" target="_blank" rel="noopener noreferrer">web: Google SRE Book, *"Service Level Objectives"*</a> and *"Embracing Risk"* — SLI/SLO and the error-budget discipline.
- <a href="https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/" target="_blank" rel="noopener noreferrer">web: Tom Wilkie, *"The RED Method"*</a> — Rate, Errors, Duration for request-driven services.
- <a href="https://www.brendangregg.com/usemethod.html" target="_blank" rel="noopener noreferrer">web: Brendan Gregg, *"The USE Method"*</a> — Utilization, Saturation, Errors for resources.
- <a href="https://opentelemetry.io/docs/concepts/signals/" target="_blank" rel="noopener noreferrer">web: OpenTelemetry documentation</a> — traces, spans, and context propagation across services.
- <a href="https://www.w3.org/TR/trace-context/" target="_blank" rel="noopener noreferrer">web: W3C Trace Context</a> — the standard `traceparent` header that carries the trace ID between services.
- Cross-links: [Latency, Throughput & Percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles) · [Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements) · [Specialized Stores](/synapse/system-design-from-first-principles/building-blocks/specialized-stores) · [Service Architecture](/synapse/system-design-from-first-principles/production-engineering/service-architecture).
