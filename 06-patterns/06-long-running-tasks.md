---
title: "Long-running Tasks"
summary: "Hand slow work — transcoding, report generation, bulk email — to a background worker: accept, enqueue, return a job id, process asynchronously, then poll or notify, with retries and idempotency for reliability."
essential: true
---

# ⏳ Long-running Tasks

> **Prerequisites:** [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers), [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) | **You'll be able to:** (1) recognize when work is too slow for the request/response cycle and split it into accept-now, process-later; (2) design the accept → enqueue → worker → poll/notify loop with a job lifecycle; (3) make that loop reliable with visibility timeouts, retries with backoff, dead-letter queues, and idempotent execution.

---

## 🤷 Why Bother?

- A user uploads a 20-minute video and taps **Publish**. Encoding it into six resolutions takes four minutes.
- A finance user clicks **Export**. The quarterly report scans ten million rows and renders a PDF, which takes forty-five seconds.
- A marketer hits **Send** on a campaign to 10,000 recipients.

In every case, the *work* is real and unavoidable. The mistake is trying to do it **inside the HTTP request that asked for it.** Hold that request open, and three things break, in order.

**1. The client gives up.** Browsers, mobile apps, and the proxies in front of your service all have timeouts. Load balancers and API gateways typically cut idle connections at **30–60 seconds** (`[web: common ALB/nginx defaults]`). Your 45-second PDF can return a `504 Gateway Timeout` even though the work would have finished. Now the user retries, and the load doubles.

**2. The server runs out of threads.** A synchronous server handles each request on a thread. (An async server uses an event-loop slot or a connection.) A thread blocked for four minutes on a transcode is a thread doing nothing but *waiting*. With a modest pool of 200 threads, 200 slow uploads freeze the entire service. Health checks fail, fast requests queue behind slow ones, and the machine looks hung. This is **thread-pool exhaustion**, and it takes down endpoints that have nothing to do with video.

**3. The user gets a spinner.** Even if nothing times out, a frozen page for a minute is a bad product. There's no progress, no way to navigate away, and no protection against a dropped connection. Close the laptop lid, and the work is lost.

The request/response cycle is built for work measured in **milliseconds**. Work measured in **seconds to hours** doesn't belong there, and this lesson shows you how to get it out.

---

## 💡 Intuition first

**Walk into a busy coffee shop.**

You order a complicated drink. The barista does **not** make you stand at the register, blocking the line, until it's ready. They take your order, hand you a buzzer, and wave the next customer forward. Somewhere behind the counter, someone makes your drink. The buzzer goes off, and you collect it.

That's the entire pattern:

- **Taking the order** is your API request. It's fast: write it down, hand back a claim ticket, return.
- **The order rail** where tickets pile up is a **queue**.
- **The baristas** are a pool of **workers**. They pull tickets off the rail and do the slow work in parallel, at their own pace.
- **The buzzer number** is a **job ID**. You use it to ask *"is it ready?"* or to be told when it is.

Two useful properties follow. The register never blocks, so the line stays fast no matter how slow one drink is. And when the rail gets long, you add baristas without changing the order desk.

**Separate accepting work from doing it, and each side scales on its own.** A spike in orders becomes a longer rail, not a frozen register.

**The coffee shop hides one thing that a distributed system can't: failure.**

A barista can drop a cup, walk off mid-drink, or make your order twice. The second half of this lesson is about keeping the buzzer honest when the baristas are unreliable.

---

## ⚙️ How it works

The pattern has a fast synchronous half and a slow asynchronous half, joined by a queue and a job store.

**1. Accept.** The API does four quick things:

- Validate the request.
- Create a **job record** with status `queued` in a store (a row in Postgres, an item in DynamoDB, a hash in Redis).
- Enqueue a **reference** to that job, usually just the job ID, not the payload.
- Return **immediately**. The HTTP convention is `202 Accepted` with the job ID and a status URL.

Why only a reference? Message brokers cap the size of a message, and a raw video won't fit. SQS (Amazon Simple Queue Service) allows **1 MiB**, up from 256 KB before August 2025 `[web: AWS SQS payload increase, 2025]`. So store the input in object storage or the job record, and pass the ID.

```
POST /videos/transcode        →  202 Accepted
                                  { "jobId": "vt_8f3a", "status": "queued",
                                    "statusUrl": "/jobs/vt_8f3a" }
```

The request returns in milliseconds. No thread is held, and the client holds a ticket instead of a connection.

**2. Enqueue.** The job ID lands on a queue. A message broker is *"essentially a database optimized for message streams."* It keeps messages durable, so they survive producers and consumers connecting, disconnecting, and crashing <abbr title="[DDIA2 p. 491]">[i]</abbr>. In a burst, a queue lets messages build up instead of dropping them or blocking the producer, and consumers read when they're ready <abbr title="[DDIA2 p. 491]">[i]</abbr>. So a spike in submissions becomes a spike in **queue depth** instead of latency your users can see.

**3. Process.** A **worker** (a long-lived server, a container, or a serverless function) pulls a job ID off the queue. It then:

- loads the job record and flips it to `running`;
- does the slow work and writes the result, such as a URL to the encoded video or the PDF;
- flips the record to `succeeded`;
- **acknowledges** the message, so the broker removes it <abbr title="[DDIA2 p. 493]">[i]</abbr>.

**4. Deliver the result.** The client learns the outcome in one of two ways. It **polls** the status URL until the job is finished, or the server **pushes** a notification (WebSocket, SSE, or a webhook). [Real-time delivery](/synapse/system-design-from-first-principles/building-blocks/realtime-delivery) covers the push path, and the table below compares the two.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API server
    participant Q as Job queue
    participant W as Worker
    participant S as Job store
    C->>A: POST /transcode (video ref)
    A->>S: create job (status = queued)
    A->>Q: enqueue job id
    A-->>C: 202 Accepted { jobId, statusUrl }
    Note over C,A: returns in ms, nothing blocked
    W->>Q: receive job id
    W->>S: mark running
    W->>W: do the slow work
    W->>S: mark succeeded (+ result URL)
    W->>Q: ack / delete message
    C->>A: GET /jobs/{id} (poll)
    A->>S: read status
    A-->>C: succeeded { resultUrl }
```

### 🔄 The job lifecycle

The job record is the source of truth that the client reads. Its status moves through a small state machine:

- `queued` — accepted, waiting for a worker.
- `running` — a worker has picked it up. Long jobs can also update a **progress** field (a percentage, or *"encoding 3/6 resolutions"*), so the UI shows a real bar instead of an endless spinner.
- `succeeded` — done. The record holds the result or a pointer to it.
- `failed` — finished without success. The record holds an error the client can act on.
- `retrying` — failed for a temporary reason. The system will try again (see reliability below).

Model this explicitly, and three things get simpler. The API only reads a row, the client has a clean contract, and every failure maps to a status rather than a dropped connection.

### 📶 Scaling workers to queue depth

You can scale the workers **independently** of the API, and the signal to scale on is **queue depth**, not CPU. A deep queue means work arrives faster than it drains, so add workers. An empty queue means you can remove some.

CPU misleads you here. Workers can sit nearly idle waiting on I/O while the backlog grows. The standard approach is to autoscale on queue depth, or on the *estimated wait time* you get from it (depth ÷ drain rate).

**Your choice of broker limits how far *"just add workers"* goes.** The [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers) lesson covers this:

- With a **log-based** broker (Kafka), an ordinary consumer group gets whole shards assigned to each consumer, so the number of partitions caps your parallelism <abbr title="[DDIA2 p. 497]">[i]</abbr>.
- With a **traditional** broker (SQS, RabbitMQ), workers receive individual messages, so you can add workers freely, up to the rate the queue can serve.

### 🛡️ Reliability — the part that's actually hard

A worker *will* crash mid-job. The machine is reclaimed, the process runs out of memory, or the network splits. If the job simply vanished with it, users would silently lose work.

Brokers prevent this with **acknowledgments**. A delivered message isn't deleted. It's only *held* until the worker explicitly says it has finished. If that acknowledgment never comes, the broker **redelivers** the message to another worker <abbr title="[DDIA2 p. 493]">[i]</abbr>.

How does the broker decide that *"the ack never came"*? SQS calls its mechanism the **visibility timeout**; other brokers vary. On delivery, the message becomes invisible to other workers for a set window. Then one of two things happens:

- The worker acknowledges (deletes) the message inside the window, and it's gone for good.
- The window expires first, because the worker crashed or is simply too slow. The message becomes visible again, and another worker gets it.

A reasonable starting point is **10–30 seconds**, tuned to the work.

**That immediately raises a problem for genuinely long jobs.**

A four-minute transcode can't acknowledge within a 30-second window. So the broker would hand it to a second worker while the first is still happily encoding, and you'd transcode the same video twice.

**Heartbeats fix that.** The worker extends its visibility timeout regularly while it works (*"I'm still alive, give me 30 more seconds"*). It's like feeding a parking meter. The message stays hidden as long as the worker keeps checking in. The moment the worker dies, the heartbeats stop, the window lapses, and redelivery begins. So you can keep a *short* timeout, and detect failures fast, even for hour-long jobs.

**Retries with backoff handle temporary failures.** A flaky dependency or a throttled API shouldn't fail the job outright. Retry with **exponential backoff**, so you don't hammer something that's struggling: wait 1s, then 2s, 4s, 8s. Add a little random jitter, so a fleet of workers doesn't retry in lockstep and create a stampede.

**A dead-letter queue handles jobs that fail *every* time**, because of malformed input, a missing field, or a bug. Such a job is often called a **poison message**. It crashes its consumer again and again, which wastes resources or, worse, blocks every message behind it <abbr title="[DDIA2 p. 494]">[i]</abbr>. After N failed attempts (commonly **3–5**), the broker moves it to a separate **dead-letter queue (DLQ)**. There it stops blocking healthy work, and an operator can inspect, fix, or replay it <abbr title="[DDIA2 p. 495]">[i]</abbr>. Treat the DLQ as an alarm, not a graveyard. Every item in it means there's a bug to investigate.

Redelivery has a consequence that makes idempotency non-negotiable, so it gets its own diagram:

```mermaid
sequenceDiagram
    participant Q as Queue (broker)
    participant W1 as Worker 1
    participant W2 as Worker 2
    participant S as Job store
    Q->>W1: deliver job id (hidden, visibility timer starts)
    W1->>S: mark running
    W1->>W1: processing...
    Note over W1: crashes before ack
    Note over Q: no ack before visibility timeout expires
    Q->>Q: message becomes visible again
    Q->>W2: redeliver the same job id
    W2->>S: check idempotency key / job status
    Note over W2,S: already applied? skip side effect
    W2->>W2: reprocess safely
    W2->>S: mark succeeded
    W2->>Q: ack / delete message
```

### ♻️ Idempotent execution — because a job may run twice

Redelivery guarantees **at-least-once** processing, never exactly-once. The reason is simple. When a worker fails, its replacement resumes from the last recorded position.

So a message that was *processed but not yet acknowledged* gets processed **a second time** <abbr title="[DDIA2 p. 498]">[i]</abbr>. You can't engineer this away in delivery. You engineer *around* it in execution.

The goal is **effectively-once**. DDIA prefers that name to *"exactly-once."* Records may be processed several times, but the visible effect is as if each were processed once <abbr title="[DDIA2 p. 527]">[i]</abbr>.

The tool is **idempotence**: performing an operation many times has the same effect as performing it once <abbr title="[DDIA2 p. 528]">[i]</abbr>. Deleting a key is naturally idempotent. Incrementing a counter or charging a card is not.

**To make a job idempotent, attach something that lets a repeat recognize itself.** DDIA's example stores the message's offset alongside the write. A redelivered message then finds its own mark and skips the update <abbr title="[DDIA2 p. 528]">[i]</abbr>. In practice, use one of these:

- Before any side effect, the worker checks "has job `vt_8f3a` already reached `succeeded`?"
- The worker writes results under the job ID, so a second write harmlessly overwrites the first.

[Idempotency & exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once) develops this contract in full, and background jobs are one of its most common homes.

**Read the fine print.** Idempotence assumes that reprocessing is deterministic and in order, and that **no other node is updating the same value at the same time**. You may need **fencing** to block a worker that everyone presumed dead but isn't <abbr title="[DDIA2 p. 528]">[i]</abbr>. That's why [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) is a prerequisite. *"The visibility timeout expired"* does **not** mean the first worker is dead. It may be slow or cut off, and about to finish.

### 🗓️ The recurring-task cousin

**A user request triggers everything above.**

A **clock** triggers its sibling: *"email every user their weekly digest on Monday at 9am,"* or *"expire abandoned carts hourly."* That's a **job scheduler**. It uses the same workers, queue, retries, and idempotency, but a scheduler enqueues the jobs at set times instead of an API call. The [Job scheduler](/synapse/system-design-from-first-principles/case-studies/job-scheduler) case study is the full worked design, built on the reliability rules you just learned.

---

## ⚖️ Trade-offs

Once you've decided to make the work async, the main design choice is **how the client learns the result**: polling or push.

| Delivery | How it works | Gives you | Costs you | Use when |
| --- | --- | --- | --- | --- |
| **Short polling** | Client re-`GET`s the status URL on an interval | Dead simple; stateless; works through any proxy/firewall | Wasted requests while pending; result latency ≈ poll interval; a stampede of pollers at scale | Jobs finish in seconds–minutes; simple or offline-tolerant clients |
| **Long polling** | Server holds the status request open until the job changes state or a timeout | Far fewer requests; near-instant result with no new transport | Ties up a connection/thread per waiter; needs a wait-and-notify server side | Moderate waits; you want fast notify without adding WebSockets |
| **Push (WebSocket / SSE / webhook)** | Server actively notifies the client on completion (and streams progress) | Instant result; no wasted polls; live progress bars | Connection/state management, reconnection, extra fan-out infrastructure | Many concurrent long jobs; live progress matters; server-to-server (webhook) |

There's a second trade-off worth naming: **how much ordering and delivery help you get from the queue.**

- **A traditional broker** gives you acknowledgments and redelivery per message. That's great for independent tasks, but redelivery **reorders** messages <abbr title="[DDIA2 p. 494]">[i]</abbr>.
- **A log-based broker** gives you total order within a partition and free replay. The cost is that one slow message holds up everything behind it <abbr title="[DDIA2 p. 497]">[i]</abbr>.

Pick per workload; see [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers).

---

## 🔢 Numbers that matter

- **Why async at all:** load balancers and gateways time out idle connections at **~30–60s** `[web: common proxy defaults]`. A job that might take longer must not live in the request. A PDF export that takes **≥45s** is already in the danger zone.
- **Message size:** SQS caps a message at **1 MiB** `[web: AWS SQS payload increase, 2025]`. Many older articles still say 256 KB. Either way, pass a job ID or a pointer, not the payload.
- **Serverless workers:** AWS Lambda caps a single invocation at **15 minutes**. That's fine for a thumbnail and wrong for a two-hour video encode. Long jobs need container or VM workers, or splitting into chunks.
- **Visibility timeout and heartbeat:** start around **10–30s**, and extend it with heartbeats for longer jobs.
- **DLQ threshold:** move a job to the dead-letter queue after **3–5** failed attempts. DDIA gives the reason: without one, poison messages loop forever <abbr title="[p. 494–495]">[i]</abbr>.
- **The queue as a buffer:** a log on disk holds a lot. DDIA's rough calculation has a 20 TB drive at 250 MB/s holding **~22 hours** of messages, and real deployments keep days <abbr title="[DDIA2 p. 499]">[i]</abbr>. Your queue can absorb a long outage of the workers without losing work.

---

## 🏭 In production

The pattern is everywhere; only the plumbing changes.

- **Brokers.** The common queues are **Amazon SQS** (visibility timeouts and built-in DLQs), **RabbitMQ** (acknowledgments and dead-letter exchanges), and **Kafka** (log-based, tracked by offset, replayable) <abbr title="[DDIA2 pp. 491–499]">[i]</abbr>. Frameworks sit on top: **Celery** (Python), **Sidekiq** and **Resque** (Ruby, on Redis), and **BullMQ** (Node, on Redis). To varying degrees, they give you job records, retries, backoff, and dead-job handling out of the box `[web: framework docs]`.
- **YouTube and other video platforms.** An upload returns immediately. **Transcoding** into multiple resolutions and formats runs as background jobs across many workers. The platform often splits the video, encodes segments in parallel, and stitches them together. The video shows as *"processing"* (a job status) until the workers finish. See the [YouTube](/synapse/system-design-from-first-principles/case-studies/youtube) case study.
- **LeetCode and other online judges.** Submitting code returns a submission ID, not a verdict. A sandboxed worker runs the code against the tests, and the client gets the result by polling or push. The code is untrusted, so worker **isolation** and hard **timeouts** matter a great deal. You must kill an infinite loop before it blocks the pool.
- **Web crawlers.** The list of URLs to fetch *is* a giant work queue. Workers pull from it to fetch and parse, and they enqueue any new links they find. Politeness delays, retries with backoff, and skipping URLs you've already crawled are the same ideas at massive scale. See the [Web crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler) case study.

**When *not* to do this.** If the work reliably finishes in tens of milliseconds, do it inline. An async job would add a queue, a store, workers, and a polling contract for no benefit. The pattern earns its complexity only when work is slow, spiky, or must survive a client disconnecting.

**When one job isn't enough.** Some workflows have several steps: *"encode, then generate thumbnails, then notify subscribers, and compensate if step 2 fails."* A single job is the wrong unit there. That's an orchestration problem; see [Multi-step processes & sagas](/synapse/system-design-from-first-principles/patterns/multi-step-processes-and-sagas).

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **A visibility timeout shorter than the job guarantees duplicate processing.** Suppose a job takes 4 minutes, the timeout is 30 seconds, and there's no heartbeat. The broker hands the *still-running* job to another worker every 30 seconds. You transcode the same video many times over, and the attempts race each other.

If the job is also **not idempotent** (it charges a card, sends an email, increments a counter), those side effects happen once *per redelivery*. The two failures compound. The short timeout creates duplicates, and the non-idempotent work turns them into real damage. You need **both** fixes: extend the window with heartbeats, and make the side effect idempotent.

</div>

Interviewers reach for these too:

- **"Just do it in the request and raise the timeout."** Raising the gateway timeout to 5 minutes makes thread-pool exhaustion *worse*, because threads now block five times longer. One slow endpoint then starves every other route. The timeout value was never the problem. Holding the thread was.
- **Assuming the queue gives exactly-once.** Assume at-least-once delivery, because failover reprocesses messages that were in flight <abbr title="[DDIA2 p. 498]">[i]</abbr>. If you say *"exactly-once queue,"* the follow-up is *"what happens when the worker crashes after the side effect but before the ack?"* The answer is idempotent execution, not a magic queue.
- **No DLQ.** Without one, a single poison job (say, a corrupt upload that crashes the decoder) is retried forever. It burns workers and, on an ordered queue, blocks every job behind it <abbr title="[DDIA2 pp. 494–495]">[i]</abbr>.
- **Polling storms.** Ten thousand clients polling every second is 10k requests/s of mostly *"still running."* Use a sensible interval with backoff, cache the status read, or switch to push when many clients are waiting.
- **Treating the visibility timeout as proof of death.** Expiry means *"no ack yet,"* not *"the worker is dead."* The first worker may be slow and about to succeed. So side effects need idempotency and, for exclusive resources, **fencing** <abbr title="[DDIA2 p. 528]">[i]</abbr>. This comes straight from [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time).
- **Losing progress on very long jobs.** A one-hour job that saves nothing until the end restarts from zero after every crash. Save intermediate progress (per chunk, for a transcode), so a retry resumes instead of redoing everything.

---

## ✅ Check yourself

```quiz
{"prompt": "An endpoint generates a report that takes ~50 seconds. Under load, unrelated fast endpoints on the same service start timing out too. What is the root cause of the collateral damage?", "options": ["The database is too slow", "Threads (or connection slots) are held for the full 50s per report, exhausting the pool so other requests can't be served", "The load balancer is misconfigured", "The report query needs an index"], "answer": "Threads (or connection slots) are held for the full 50s per report, exhausting the pool so other requests can't be served"}
```

```quiz
{"prompt": "A worker picks up a job with a 30-second visibility timeout, but the job takes 4 minutes and the worker sends no heartbeats. What happens?", "options": ["The broker waits 4 minutes automatically because it detects the worker is busy", "After 30s the message becomes visible again and is redelivered to another worker, so the job runs concurrently more than once", "The job fails and goes straight to the dead-letter queue", "Nothing — the visibility timeout only applies to failed jobs"], "answer": "After 30s the message becomes visible again and is redelivered to another worker, so the job runs concurrently more than once"}
```

```quiz
{"prompt": "Your queue delivers at-least-once and a worker may crash after charging a customer's card but before acking the message. What makes the redelivered job safe?", "options": ["Switching to a queue that guarantees exactly-once delivery", "Making the charge idempotent — e.g. keyed on the job id so a repeat detects the prior charge and skips it", "Increasing the number of retries", "Deleting the message before doing the work"], "answer": "Making the charge idempotent — e.g. keyed on the job id so a repeat detects the prior charge and skips it"}
```

```quiz
{"prompt": "A single malformed upload crashes the decoder every time it's processed. With no dead-letter queue configured, what is the consequence?", "options": ["The broker automatically discards it after one failure", "It is retried indefinitely, wasting workers and (on an ordered queue) blocking healthy jobs behind it", "It succeeds on the third attempt", "The API returns an error to the original client immediately"], "answer": "It is retried indefinitely, wasting workers and (on an ordered queue) blocking healthy jobs behind it"}
```

<details>
<summary>Why enqueue a job <em>id</em> instead of the full payload (e.g. the video bytes)?</summary>

For three reasons:

- **It fits.** Brokers are built for small messages and enforce a hard limit (1 MiB on SQS). A video won't fit.
- **It keeps the queue lean**, so buffering millions of items stays fast and cheap.
- **It keeps one source of truth.** The authoritative state lives in the job store, not scattered across messages in flight.

Store the input in object storage or the job record, enqueue the ID, and let the worker fetch what it needs. The ID also serves as your idempotency key and your status handle.

</details>

<details>
<summary>Polling or push — how do you choose for result delivery?</summary>

**Poll** when jobs are short, clients are simple or often offline, and a few seconds of delay is fine. Polling is stateless and works through any network path.

**Push** (WebSocket, SSE, or webhook) when waits are long, progress should be live, or so many clients are waiting that polling would flood the status endpoint. In return, you manage connection state and reconnection.

Many systems do both: polling as the reliable baseline, and push as the fast path. The transport itself is the [Real-time delivery](/synapse/system-design-from-first-principles/building-blocks/realtime-delivery) building block.

</details>

<details>
<summary>The queue promises "at-least-once." Why can't you just buy an "exactly-once" queue and skip idempotency?</summary>

Because the crash creates the duplicate, not the network. A worker can finish the side effect (charge the card, write the file) and then die before recording its acknowledgment. Another worker resumes from the last recorded position and processes that message again <abbr title="[DDIA2 p. 498]">[i]</abbr>. No delivery guarantee can undo a side effect that already escaped the system.

What you can achieve is *effectively-once* <abbr title="[DDIA2 p. 527]">[i]</abbr>. Let the work be retried, but make the effect idempotent, so the second run changes nothing. Idempotency is where the correctness lives.

</details>

---

## 🔬 PoC — Proof of concepts

These task systems run the accept-now, work-later pattern in industry:

- [Celery](https://github.com/celery/celery) — the Python distributed task queue: enqueue a job,
  return immediately, process on a worker pool; the archetype this lesson describes.
- [Sidekiq](https://github.com/sidekiq/sidekiq) — the Ruby equivalent, thread-based over Redis; good
  for seeing retry, scheduling and dead-job handling concretely.
- [Temporal](https://github.com/temporalio/temporal) — when a *"task"* is really a long, stateful
  workflow with retries and timers, this is the durable step up from a plain queue.

---

## 📚 Sources


- DDIA2 ch. 12 pp. 491–499 (message brokers as durable stream databases; acknowledgments and redelivery; reordering; poison messages and dead-letter queues; consumer-offset reprocessing on failover; log-based vs traditional brokers; disk-buffer sizing) and pp. 527–528 (exactly-once/effectively-once, idempotence via offset metadata, fencing assumptions).
- · Cross-links: [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers), [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time), [Real-time delivery](/synapse/system-design-from-first-principles/building-blocks/realtime-delivery), [Idempotency & exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once), [Multi-step processes & sagas](/synapse/system-design-from-first-principles/patterns/multi-step-processes-and-sagas), and the [YouTube](/synapse/system-design-from-first-principles/case-studies/youtube), [Web crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler), and [Job scheduler](/synapse/system-design-from-first-principles/case-studies/job-scheduler) case studies.
- `[web: AWS SQS payload increase, 2025]` — the maximum message size rose from 256 KiB to 1 MiB: <a href="https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-sqs-max-payload-size-1mib/" target="_blank" rel="noopener noreferrer">aws.amazon.com</a>.
