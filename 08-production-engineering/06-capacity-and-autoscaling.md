---
title: "Capacity & Autoscaling"
summary: "How to size a fleet for load — measure per-node capacity, keep headroom against the latency knee, and scale with (not against) reactive and predictive autoscaling."
essential: true
---

# 📐 Capacity & Autoscaling

> **Prerequisites:** [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers), [Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements) | **You'll be able to:** size a fleet from a per-node capacity number plus headroom; explain why you can't run a server at 100% utilization; and reason about scaling lag, flapping, and why a stateful tier is far harder to autoscale than a stateless one.

---

## 🤷 Why Bother?

You launch a service. Traffic is a gentle 2,000 requests per second, three machines handle it easily, and everyone goes home happy. Then a marketing campaign lands at 9 a.m., and traffic jumps to 12,000 requests per second in ninety seconds.

The three machines fill up. Response times climb from 40 ms to 400 ms, then to two seconds, and then requests start timing out. By the time you've started more machines by hand, the spike is an outage, and people are talking about it on social media.

The opposite failure is quieter and just as real. Afraid of that outage, you plan for the worst peak you can imagine, and run forty machines around the clock. Most of the day, they sit at 8% CPU. At the end of the month, finance asks why the cloud bill is so high, when three machines could have handled the traffic most of the time.

Capacity planning means having **enough machines, no more and no less, as load changes**. Too few is an outage. Too many is money on fire. Autoscaling tries to follow the moving target, so that a person doesn't have to. Neither one is magic, and the ways they fail are where most of the interesting engineering lives.

---

## 💡 Intuition first

Start with one machine, and ask one question: *how much load can it carry and still meet our latency target?* That number is its **per-instance capacity**. Say that one machine serves 4,000 requests per second at an acceptable p99, and you expect a peak of 12,000. You need at least three machines. As we'll see, you really need more, because you never want to run a machine at the edge of what it can do.

At the beginner level, that's the whole story: **add machines when the fleet is busy, and remove them when it's idle**. If your web servers are stateless (they keep no data of their own), that's almost trivial. Any request can go to any machine, so a new machine adds capacity at once. It works like opening more checkout lanes in a supermarket.

Beginners underestimate two things, and the supermarket shows both:

1. **You can't run a machine at 100%.** If every cashier is busy every second, the lines grow and grow. Long before 100%, response times explode, because requests wait behind other requests.
2. **Adding a machine isn't instant.** You have to call in a cashier, and they have to get there. A new machine needs minutes to start, fill its caches, and take traffic. So a scaler that reacts to a spike is always a little behind.

Everything sophisticated about capacity planning follows from those two facts.

---

## ⚙️ How it works

### 📏 Step 1 — Measure per-instance capacity

You won't find this number on a spec sheet. It's the load at which *your* work, on *this* type of machine, still meets *your* latency target. To find it, test one machine. Raise the traffic step by step and watch the latency percentiles.

(Use the p99, not the average. A healthy average can hide slow requests that have already fallen off a cliff.) Write down the throughput at which the p99 crosses your target. Say that's 4,000 requests per second at p99 < 150 ms. That's your unit of sizing.

The number depends on the work. A machine that serves 4,000 cached reads per second might manage only 400 requests that need an uncached join, and 40 that run an expensive report. So measure each *type of request*, or a mix that matches production.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**Definition — headroom.** Headroom is the gap that you leave on purpose between the load you plan for and the most a machine can carry. If a machine tops out at 4,000 requests/s and you plan for 2,400, you keep **40% headroom**. It absorbs spikes, failed machines, and the sudden slowdown near the limit.

</div>

### 📉 Step 2 — Why you can't run at 100% (the latency knee)

This is the most important idea in the lesson. As a server gets busier, its response time doesn't rise evenly. It stays low and flat for most of the range, and then **shoots up almost vertically as you get close to full**.

The reason is **queueing**. An arriving request has to wait until the CPU finishes the earlier ones <abbr title="[DDIA2 ch. 2 p. 37]">[i]</abbr>. And a nearly full system is far worse at recovering.

In DDIA's words: *"A system with plenty of spare capacity can easily drain queues, whereas in a highly utilized system, long queues can build up very quickly"* <abbr title="[DDIA2 ch. 9 p. 354]">[i]</abbr>.

You've seen it on a highway. At half full, everyone drives at the speed limit. At 95% full, one driver taps the brakes, and traffic stops for miles.

Queueing theory gives us the shape of the curve. In its simplest model, with one server (called M/M/1), the average response time is the service time divided by `(1 − ρ)`, where `ρ` (rho) is the utilization. That small formula is brutal near the top:

| Utilization ρ | Response-time multiplier `1/(1−ρ)` |
| --- | --- |
| 50% | 2× service time |
| 80% | 5× |
| 90% | 10× |
| 95% | 20× |
| 99% | 100× |

*(This is an idealized model. Real systems with many cores and bursty traffic have different numbers, but the bend in the curve, the "knee," is always there. `[web: queueing theory, M/M/1]`)*

Going from 50% to 90% gets you 1.8 times as much work from each machine. It also makes the average response five times slower (from 2× to 10×), and the last few percent are catastrophic. *That's why headroom exists.* You run each machine at 50–70% of what you measured. You aren't being wasteful. Above ~80%, response times become unpredictable, and a small bump in traffic pushes you over the knee.

```mermaid
xychart-beta
  title "Response time vs utilization — the latency knee"
  x-axis "Utilization (%)" [10, 30, 50, 70, 80, 90, 95, 99]
  y-axis "Response time (x service time)" 0 --> 100
  line [1.1, 1.4, 2, 3.3, 5, 10, 20, 100]
```

So choose a **target utilization** on the flat part of the curve, commonly 50–70% for services that must respond quickly. Then size the fleet so that your peak load lands there, not at the knee. `[web: AWS/Kubernetes autoscaling guidance; rule of thumb]`

### 🧮 Step 3 — Size for peak with headroom

Now for the arithmetic. The number of machines ≈ *peak load ÷ (capacity per machine × target utilization)*. Then add spares for the failures that you expect.

Here's an example, with a peak of 12,000 requests/s, 4,000 per machine, and a target of 60%:

1. Each machine really carries 4,000 × 0.6 = 2,400.
2. 12,000 ÷ 2,400 = **5 machines** carry the peak on the flat part of the curve.
3. To survive one failed machine during that peak (called **N+1**), run 6.
4. To survive the loss of a whole availability zone out of three, the other two must carry the peak alone. You need about 50% extra. With 3 machines in each zone, 9 in total, losing one zone still leaves 6.

### ↔️ Step 4 — Vertical vs horizontal scaling

There are two ways to get more capacity <abbr title="[DDIA2 ch. 2 p. 51]">[i]</abbr>:

- **Vertical scaling (scaling up)** means a bigger machine, with more cores, memory, and disk.
- **Horizontal scaling (scaling out)** means more machines, with the load spread across them. DDIA calls this *shared-nothing*, because the machines are independent and coordinate only through software.

**Vertical scaling is simplest.** You need no sharding, and you avoid the complexity of a distributed system. For a small system, one powerful machine often beats a complicated cluster. But the biggest machine that money can buy is a hard limit. The price climbs faster than the size, so twice the machine costs much more than twice as much. And one machine is a single point of failure <abbr title="[DDIA2 ch. 2 p. 51]">[i]</abbr>.

**Horizontal scaling is the usual choice for large systems.** It can scale almost evenly with the number of machines. You can use cheap, ordinary hardware, add and remove machines as load changes, and survive the loss of a machine or a datacenter <abbr title="[DDIA2 ch. 2 p. 51]">[i]</abbr>. In return, you must split up your data and live with a distributed system. That's exactly what makes a *stateful* tier hard to autoscale (step 6).

### 🎛️ Step 5 — Reactive autoscaling: the control loop

The most common autoscaler is **reactive**. It watches a measurement, and changes the number of machines when that crosses a line. The measurement might be average CPU or requests per second per machine. For workers that read from a queue, the best one is how long the queue is, or how old its oldest message is.

The loop runs all the time, like a thermostat:

```mermaid
flowchart TD
  A["Collect metric<br/>(CPU / RPS / queue depth)"] --> B{"Compare to target"}
  B -->|"above scale-out threshold"| C["Add N instances"]
  B -->|"below scale-in threshold"| D["Remove N instances"]
  B -->|"within target band"| A
  C --> E["Warm up:<br/>boot, health check, register with LB"]
  D --> F["Drain connections,<br/>deregister, terminate"]
  E --> G["Cooldown / stabilization window"]
  F --> G
  G --> A

  classDef svc  fill:#dcfce7,stroke:#16a34a,color:#14532d;
  classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
  classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
  class A,B edge;
  class C,D,E,F svc;
  class G async;
```

You choose between two styles:

- **Target tracking.** You name a target, such as *"keep average CPU at 60%,"* and the scaler calculates how many machines it needs: `desired = ceil(current_replicas × current_metric / target_metric)`. AWS EC2 Auto Scaling and Kubernetes' Horizontal Pod Autoscaler (HPA) both work this way. `[web: Kubernetes HPA algorithm]`
- **Steps.** You define actions for an alarm: *"if CPU > 75% for 3 minutes, add 2 machines."*

**A waiting period stops the loop from swinging back and forth.** AWS calls it a **cooldown**, and Kubernetes a **stabilization window**. After a change, the scaler waits, so the new machines can take load and the numbers can settle. By default, Kubernetes scales *up* right away, and waits five minutes before it scales *down*. The difference is deliberate. Removing machines too slowly is cheap insurance. Adding them too slowly is an outage. `[web: Kubernetes HPA stabilization]`

### 🔮 Step 6 — Predictive & scheduled scaling, and the stateful problem

A reactive scaler always lags, because it responds only *after* the numbers move. If you can predict your load, you can get ahead of it:

- **Scheduled scaling** follows a clock. If traffic climbs at 8 a.m. every weekday, add machines at 7:45.
- **Predictive scaling** learns from past load, which often repeats by day and by week, and prepares before the expected peak.

The two approaches fit together. Prediction handles the daily wave that you know, and reaction handles the surprises on top.

**The hardest question is what you're scaling.** A **stateless** tier is easy, such as web servers, or workers that keep no lasting data. All machines are interchangeable. Adding one helps at once, and removing one loses only the requests in progress, which you let finish first.

A **stateful** tier is painful: a database, a sharded cache, or anything that *owns* data. To add a machine, **data has to move**. A new database machine can't serve traffic until it has received its share, and moving data around a live system is slow and takes capacity away from your users ([Sharding & Consistent Hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing) covers this). So the standard architecture keeps the servers stateless, and lets them scale automatically. You scale the databases rarely, deliberately, and with a person watching.

---

## ⚖️ Trade-offs

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Vertical (scale up)** | Simplicity — no sharding, no distributed complexity; higher single-node performance | Hard ceiling; super-linear cost; single point of failure | Small/early systems; a single node still comfortably fits the load |
| **Horizontal (scale out)** | Near-linear scaling; commodity hardware; fault tolerance across nodes/zones; elastic add-remove | Requires sharding + distributed-systems complexity | The distributed default — anything that must grow past one big box |
| **Reactive autoscaling** | No forecast needed; tracks any load pattern, including surprises | Always lags; can't outrun a sudden spike; risks flapping | Load is variable and hard to predict |
| **Predictive / scheduled** | Capacity is ready *before* the peak; no warm-up gap on known waves | Wrong when the future doesn't match the past; needs regular, learnable patterns | Strong diurnal/weekly seasonality (known 8 a.m. ramp, Black Friday) |

---

## 🔢 Numbers that matter

Treat the rules of thumb as starting points. Check them against your own load tests.

- **Capacity per machine.** For modern cloud hardware, as rough upper limits: an application server handles **100k+ connections at once**, with 8–64 cores and up to 25 Gbps of network. One relational database handles **up to 50k reads/s and 10–20k writes/s** before you shard. A cache does **100k+ operations/s**, with reads under a millisecond. A message broker handles up to **~1M messages/s**. Plain Postgres can do **20k+ simple writes/s**. Candidates often guess far lower, and then put a queue in front that they didn't need. `Rule of thumb, not from source.`
- **Target utilization: 50–70%.** That keeps you on the flat part of the curve, with **30–50% headroom**. `[web: AWS/Kubernetes autoscaling guidance; rule of thumb]`
- **The latency knee.** The multiplier is `1/(1−ρ)`: **2× at 50%, 5× at 80%, 10× at 90%, 20× at 95%, and 100× at 99%** (idealized model) `[web: queueing theory]`. It puts numbers on DDIA's point that waiting rises sharply near full capacity <abbr title="[DDIA2 ch. 2 p. 37; ch. 9 p. 354]">[i]</abbr>.
- **Scaling takes minutes.** A new instance often needs **30–60 seconds just to start**, and then more time to fill caches, compile code, open connections, and pass health checks. The scaler adds its own delay, commonly 1–3 minutes, before it notices. From spike to new capacity, expect **3–5 minutes**. `Rule of thumb, not from source.`
- **Load comes in bursts.** DDIA's example system averages **5,800 posts/s, and can spike to 150,000/s**, about 26 times the average <abbr title="[DDIA2 ch. 2 p. 34]">[i]</abbr>. Size for the peak, not the average. The gap between them is what makes elastic capacity valuable.
- **Cost.** If you always run enough for the peak, you pay for idle machines most of the time. In the cloud, you can add and remove them with demand <abbr title="[DDIA2 ch. 1 p. 13]">[i]</abbr>. DDIA puts it sharply: *"Capacity planning becomes financial planning, and performance optimization becomes cost optimization"* <abbr title="[DDIA2 ch. 1 p. 18]">[i]</abbr>.

---

## 🏭 In production

Autoscaling is a **control system**, like a thermostat, and control systems misbehave in typical ways. Teams with large fleets treat it as one.

**AWS EC2 Auto Scaling and the Kubernetes Horizontal Pod Autoscaler** are the two most common reactive scalers. You name a target (CPU, or your own measurement, such as requests or queue length per pod), and the scaler adjusts the number of copies until it gets there `[web: AWS Auto Scaling; Kubernetes HPA]`. Experienced teams scale *out* quickly and scale *in* slowly. One spare machine for ten extra minutes costs almost nothing. One machine too few during a spike costs a lot.

**The cold start shapes real architecture.** A new machine is useless for its first minute or more. So teams:

- keep a **pool of warm machines** ready;
- add capacity before events that they know about, instead of trusting the scaler;
- work hard to start faster, with smaller images, or by restoring a saved snapshot.

On serverless platforms such as AWS Lambda, cold starts matter so much for spiky traffic that you can pay to keep functions warm, which AWS calls *"provisioned concurrency."* `[web: AWS Lambda provisioned concurrency]`

**A queue helps you survive a spike that you can't scale into.** Put a durable queue in front of your workers. The burst piles up there, the workers handle it at their own pace, and you scale on *queue length* rather than CPU. Users don't get instant results, but the system becomes *"slower"* instead of *"down."* DDIA makes the same point about its social network. In a spike, posts can wait in a queue before they reach everyone's timeline, while reading stays fast <abbr title="[DDIA2 ch. 2 p. 36]">[i]</abbr>.

**Teams almost never let a stateful tier scale reactively.** They scale databases through planned work: adding read replicas, resharding, or using a system built to move data while it runs (DynamoDB splits partitions internally, and Cassandra uses virtual nodes). *"Scale the database when CPU hits 80%"* isn't a strategy. When the alarm fires, moving the data would take hours. So the servers scale freely, and the databases grow on a schedule that people choose.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Autoscaling can't outrun a sudden spike, and a badly configured one can make an outage worse.** A reactive scaler needs minutes. A spike that arrives in seconds fills your machines *before* the first new one is ready. So use autoscaling to follow slow trends and to recover, not as protection from spikes. For those, you need warm machines, a queue, or load shedding (rejecting some work on purpose).

Without a waiting period, a scaler can also **flap**. It adds machines, the number drops, it removes them, the number jumps, and it adds them again. Each new, cold machine briefly makes latency *worse*, which can trick the scaler into adding even more. Always set a cooldown.

</div>

Interviewers probe these traps too:

- **Scaling on the wrong measurement.** Average CPU tells you little if your service is short of memory, or waits on disks or other services. The CPU stays low while latency climbs. Use the signal that shows real pressure: queue length for workers, and requests per second or p99 for services.
- **Moving the bottleneck.** Scale the web servers, and you push the load onto the database, which you *can't* scale easily. More servers in front of a full database make things worse.
- **The stampede after scaling out.** Every new machine opens connections and starts with an empty cache. So they all hit the database just when it's already busy.
- **Treating 100% CPU as "full."** Because of the knee, a tier runs out of *useful* capacity well before that, often around 70–80%. If you size a fleet for 100%, you have far too few machines.
- **Forgetting the money.** Autoscaling saves money as well as preventing outages, because you pay for the peak only during the peak. Saying so in an interview signals seniority.

---

## ✅ Check yourself

```quiz
{"prompt": "A latency-sensitive service runs each node at 95% CPU utilization to save money. Under the M/M/1 model, roughly how does response time compare to running at 50%?", "options": ["About the same — utilization doesn't affect latency until 100%", "Roughly 2x higher", "Roughly 10x higher", "Effectively unbounded — 100% is the only real limit"], "answer": "Roughly 10x higher"}
```

```quiz
{"prompt": "Why can't you safely run a server at 100% utilization?", "options": ["The OS reserves the last few percent of CPU for itself", "Queueing delay grows as 1/(1-utilization), so response time explodes as utilization approaches 100%", "Cloud providers throttle instances above 90% CPU", "Above 100% the server returns errors instead of responses"], "answer": "Queueing delay grows as 1/(1-utilization), so response time explodes as utilization approaches 100%"}
```

```quiz
{"prompt": "Traffic jumps from 3,000 to 15,000 RPS in 45 seconds. A reactive autoscaler is configured with a 2-minute alarm window and instances that take ~60s to boot and warm. What happens?", "options": ["The autoscaler absorbs the spike seamlessly", "The service is saturated for several minutes before new capacity is ready — autoscaling can't outrun the spike", "The autoscaler scales down because the average is still low", "Nothing — reactive scaling reacts instantly"], "answer": "The service is saturated for several minutes before new capacity is ready — autoscaling can't outrun the spike"}
```

```quiz
{"prompt": "Which tier is hardest to autoscale reactively, and why?", "options": ["The stateless web tier, because it has the most traffic", "A sharded database tier, because adding a node requires moving data (rebalancing), which is slow and throughput-heavy", "The load balancer, because it sees all requests", "The CDN, because edge nodes are far away"], "answer": "A sharded database tier, because adding a node requires moving data (rebalancing), which is slow and throughput-heavy"}
```

<details>
<summary>You measure a single node at 4,000 RPS at your p99 target. You expect a peak of 20,000 RPS, want to run nodes at 60% utilization, and must survive one node failing during peak. How many nodes?</summary>

1. Each machine really carries 4,000 × 0.60 = **2,400 requests/s**.
2. The peak needs 20,000 ÷ 2,400 = 8.33, so **9 machines**.
3. Add one, to survive a failure during the peak: **10 machines**.

If you also had to survive losing an entire availability zone, the other zones would have to carry the peak alone. That takes clearly more than 10.

</details>

<details>
<summary>Your worker tier autoscales on CPU. During a traffic burst it scales out, latency briefly gets worse, then it scales back in, and the cycle repeats every few minutes. What's happening and how do you fix it?</summary>

This is **flapping**, and it has two causes:

- New machines start cold. While they warm up, they *raise* latency and CPU, and the scaler reads that as "still overloaded."
- The line for adding machines is too close to the line for removing them, so the fleet swings between the two.

To fix it:

- add a **cooldown or stabilization window**, especially before removing machines;
- move the two lines further apart;
- scale on a **steadier measurement**, such as queue length, instead of momentary CPU;
- leave machines out of the measurement until they pass their health checks.

</details>

---

## 🔬 PoC — Proof of concepts

Autoscaling and load-shedding, from the mechanisms to the doctrine:

- [Kubernetes](https://github.com/kubernetes/kubernetes) — the Horizontal Pod Autoscaler: scale on a
  metric toward a target, the feedback loop this lesson formalizes.
- [KEDA](https://github.com/kedacore/keda) — event-driven autoscaling, including scale-to-zero on
  queue depth; scaling on the signal that actually predicts load rather than CPU after the fact.
- [Google SRE — Handling Overload](https://sre.google/sre-book/handling-overload/) — what to do when
  you *can't* scale fast enough: graceful degradation, load shedding and adaptive client throttling.

---

## 📚 Sources


- DDIA2 ch. 2 pp. 34–52 (load, throughput vs. response time & queueing, scalability, vertical vs. horizontal / shared-nothing).
- DDIA2 ch. 9 p. 354 (queueing delay near maximum capacity).
- DDIA2 ch. 1 pp. 13, 18 (cloud elasticity; *"capacity planning becomes financial planning"*).
- `[web: Kubernetes Horizontal Pod Autoscaler algorithm & stabilization window]`.
- `[web: AWS EC2 Auto Scaling target tracking; AWS Lambda provisioned concurrency]`.
- `[web: queueing theory, M/M/1 response-time model]`.
