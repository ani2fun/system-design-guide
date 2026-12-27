---
title: "Design a Distributed Job Scheduler"
summary: "Cron at cluster scale: the definition/execution split, a leader-elected tick guarded by leases and fencing tokens, and at-least-once dispatch made safe by idempotent workers."
essential: true
---

# ⏰ Design a Distributed Job Scheduler

> **Prerequisites:** [Design Uber](/synapse/system-design-from-first-principles/case-studies/uber), [Design a Payment System](/synapse/system-design-from-first-principles/case-studies/stripe-payments) | **You'll be able to:** design the JobDefinition/Execution split and defend why it is the design; make a leader-elected scheduling tick safe against GC-paused zombies with leases and fencing tokens; explain why *"exactly-once execution"* is really at-least-once dispatch plus idempotent, deduplicated workers.

---

## 🤷 Why Bother?

Every company past a certain size runs on invisible clockwork: billing every night, reports every hour, *"send this email at 10 AM Friday,"* queues that retry every few minutes. On one machine, this is solved. `cron` has done it since the 1970s.

This case study asks what happens when the clockwork must survive the machine dying. Half of this book's theory reports for duty at once: leader election, leases, fencing tokens, unreliable clocks, at-least-once delivery, idempotence. [Design a Payment System](/synapse/system-design-from-first-principles/case-studies/stripe-payments) was the exam for *never being wrong*. This is the exam for *never being wrong about time*.

**The brief:** design a general-purpose job scheduler, a service that accepts jobs from many users and runs them on schedule. The data model depends on two terms:

- A **task** is a reusable definition of work: *"send an email."*
- A **job** is a task tied to a schedule and parameters: *"send a welcome email to john@example.com at 10:00 AM Friday."*

**Functional requirements:**

1. Users can schedule jobs to run now, at a future time, or repeatedly (a cron-like schedule such as *"every day at 10:00 AM"*).
2. Users can check the status of their jobs.

Out of scope: canceling and rescheduling jobs, security policies, and deploying task code.

**Non-functional requirements, with numbers:**

1. **Highly available**, favoring availability over consistency. A scheduler that stops scheduling is worse than one that briefly shows an old status.
2. **Punctual**: jobs run within **2 seconds** of their scheduled time.
3. **Scalable**: **10,000 job executions per second**, sustained.
4. **At-least-once execution**: a due job must run, even if workers, schedulers, or queues die partway. Note what this does *not* promise ([non-functional requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements)): that the job runs *only* once. Deep dive 2 covers that gap.

Put the two hard promises side by side. **Don't miss:** every due job eventually runs. **Don't double-fire:** no job runs twice because two machines both thought they were in charge. The first is a promise about progress, and the second is a promise about safety. The entire design is the negotiation between them.

---

## 💡 Intuition first

Start with a single cron machine, because it's genuinely good. One loop wakes up, compares each entry with the clock, and starts whatever is due. It fails in exactly two ways, and those are the two halves of this lesson.

**Failure one: the machine dies, and time doesn't stop.** If cron is down for 40 minutes, every job due in those 40 minutes silently didn't happen. Nothing raises an error, because missing work doesn't alert anyone unless you built something that does. It gets worse when the machine comes back. Do you run the missed jobs late, or skip them? A naive cron does whichever its author never thought about. So we add a second machine, and immediately meet the next problem.

**Failure two: two machines, and now everything runs twice.** Both compare the same schedule with (roughly) the same clock, and both start the 10:00 AM billing run. *"Roughly"* hurts too. Hardware clocks drift apart, so without synchronization, the machines disagree about *when 10:00 AM is* <abbr title="[DDIA2 p. 360]">[i]</abbr>.

The obvious fix is *"only one is active, and a standby takes over if it dies."* That's exactly the distributed-locking problem that DDIA takes apart. The active machine can pause without knowing it, be declared dead, and wake up still believing it's in charge <abbr title="[p. 367, p. 369]">[i]</abbr>. You're back to two active schedulers, with extra steps.

**A single machine can't reach the numbers either.** Cron checks every schedule expression on every tick, so at our scale it would spend its life parsing schedules for jobs that aren't due.

**The insight that shapes this design is to change the question.** Stop asking *"which of my definitions is due?"*, which means scanning *all* jobs. Ask *"what did I already decide should happen in the next few minutes?"*, which means reading a range of *time*. It's the difference between rereading every subscription you own each morning and glancing at today's page in your calendar. That switch is the two-table split below, and in an interview it's worth more than any technology name.

---

## ⚙️ How it works

### 🧱 Core entities: the definition/execution split IS the design

Name four entities for your interviewer (**Task**, **Job**, **Schedule**, **User**), but the architecture lives in how you store jobs. A single Jobs table with a `cron_expression` column breaks immediately. To find what runs in the next few minutes, you'd evaluate *every* expression in the database, on every tick.

So split the model. A calendar app does the same with a repeating event and its individual occurrences. The [payment system](/synapse/system-design-from-first-principles/case-studies/stripe-payments) did it with a PaymentIntent and its Transactions.

- **Job (the definition)** — task ID, owner, parameters, and schedule (a single timestamp or a cron expression). Partitioned by `job_id`. It answers *"what does the user want, forever?"*
- **Execution (the instance)** — one row per planned run: `execution_id`, `job_id`, `planned_time`, `status` (PENDING → RUNNING → COMPLETED / RETRYING / FAILED), and an attempt count. Partitioned by **time bucket**, the planned time rounded down to the hour. So *"what's due soon?"* reads one or two partitions, not the whole table. It answers *"what should happen at 10:00:00 on July 11, and did it?"*

When a repeating job's execution completes, the system works out the next time from the cron expression and inserts a new Execution row. The Job row never changes. Everything downstream works with the Execution row: it's what gets queued, retried, deduplicated, and shown to the user.

Any modern wide-column or key-value store fits. DynamoDB and Cassandra scale by partition easily, and Postgres works with more care. What matters is how you read the data, not the logo ([data models](/synapse/system-design-from-first-principles/data-foundations/data-models)). Status checks get their own path: a secondary index on Executions, by `user_id` and time, so *"show me my jobs"* doesn't scan the time buckets.

### 🔌 The API

There isn't much of it ([API design](/synapse/system-design-from-first-principles/foundations/api-design)):

```
POST /jobs                    — {task_id, schedule: {type: ONCE|CRON, value}, parameters}
                                → {job_id}
GET  /jobs?status=&cursor=    — the caller's executions, newest first (the user_id GSI)
GET  /jobs/{job_id}           — definition + recent executions
```

Store every planned time in UTC. That's not a formality. The server's synchronized clocks decide when 10:00 AM is, never the client's clock, which DDIA says you can't trust <abbr title="[p. 361]">[i]</abbr>. (If users think in local time, save their time zone with the definition, and convert each occurrence to UTC. Daylight saving time moves *"every day at 10:00."*)

### 🗺️ High-level architecture

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
user: "Job owner\n(API client)" {class: client}
gw: "API gateway" {class: edge}
jobsvc: "Job service\nvalidates schedule ·\nmaterializes executions" {class: svc}
db: "Jobs DB (DynamoDB/Cassandra)\nJobs by job_id ·\nExecutions by hour bucket\n+ user_id GSI" {class: data}
coord: "Coordination service\n(ZooKeeper/etcd)\nlease · epoch/fencing token" {class: data}
sched: "Scheduler tick\n(leader-elected)\npolls next 5-min window" {class: svc}
queue: "Delay queue\n(SQS-style: per-message delay,\nvisibility timeout, DLQ)" {class: async}
workers: "Worker fleet (containers)\nclaim -> heartbeat -> execute\nidempotent by execution_id" {class: svc}
dlq: "Dead-letter queue\npoison-job quarantine" {class: async}

user -> gw: "POST /jobs"
gw -> jobsvc
jobsvc -> db: "write Job +\nfirst Execution"
jobsvc -> queue: "fast path: due < 5 min,\nenqueue directly" {style.stroke-dash: 3}
sched -> coord: "renew lease\n(epoch n)"
sched -> db: "range-read hour bucket:\nPENDING, due <= now+5m"
sched -> queue: "enqueue execution_id\nwith delay = due - now"
queue -> workers: "deliver at due time\n(visibility timeout 30s)"
workers -> db: "conditional claim ->\nRUNNING -> COMPLETED"
queue -> dlq: "after max receives" {style.stroke-dash: 3}
```

Walk one job through it:

1. A user posts *"every day at 10:00."* The Job service writes the definition, and creates the first Execution row in its hour bucket.
2. Every five minutes, the **scheduler tick** reads the current bucket for `PENDING` executions due in the next five minutes. The tick is one logical process, and a lease in a coordination service keeps it that way.
3. It puts each `execution_id` on a [**delay queue**](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers), with a delay of *due time minus now*. The queue releases each message at its due moment.
4. A worker claims the execution with a conditional write to RUNNING, sends heartbeats while it works, and records the outcome.

Jobs that are due sooner than the next poll skip the tick and go straight to the queue.

The two layers do different jobs. The database gives you durability and cheap reads by time. The queue gives you precision to the second, and survives dead workers. Neither can do both. That's why this beats *"just poll faster,"* as the deep dives show.

---

## 🤿 Deep dives

### 👑 1) Who decides "it's time"? — one tick, elected and fenced

There must be only one tick. If two processes poll the same bucket, every due job is queued twice. But a single process is also a single point of failure for *don't miss*. This is textbook leader election, and it's worth doing precisely, because the naive version has a famous hole.

**The lease.** Scheduler instances compete for a **lease**, a lock that expires, in a coordination service such as ZooKeeper or etcd. The winner runs the tick and keeps renewing. If it dies and stops renewing, the lease expires, and a standby takes over <abbr title="[DDIA2 pp. 366–367]">[i]</abbr>.

The lease must be **linearizable**: every node agrees on who holds it, whatever the network does to timing. These services provide exactly that, through [consensus](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination) <abbr title="[p. 408]">[i]</abbr>. DDIA names job schedulers among the systems that need a leader chosen this way <abbr title="[p. 439]">[i]</abbr>.

The coordination service stays a fixed cluster of 3 or 5 nodes, however large your fleet grows <abbr title="[pp. 439–440]">[i]</abbr>. It detects failure through heartbeats. When a client's heartbeats stop for too long, the service removes its **ephemeral node**, which is the lease <abbr title="[p. 438]">[i]</abbr>.

**The hole.** A lease alone doesn't prevent double-firing, and seeing why is *the* senior moment in this design:

1. The leader checks `lease.isValid()`, and it's fine.
2. A garbage-collection pause, a suspended virtual machine, or a page fault freezes the process, perhaps for tens of seconds, *between the check and the act* <abbr title="[p. 367]">[i]</abbr>.
3. The lease expires, and a standby starts ticking.
4. The old leader wakes, unaware that any time passed or that it was declared dead <abbr title="[p. 369]">[i]</abbr>. It finishes its tick and queues executions that the new leader already queued.

DDIA calls this a **zombie**: a former leaseholder that hasn't learned it lost the lease <abbr title="[p. 374]">[i]</abbr>. You can't prevent zombies, because pauses are a fact of life.

You can only make them harmless. Shutting them down isn't enough either. You detect them too late, and it does nothing about requests already on their way <abbr title="[pp. 374–375]">[i]</abbr>.

**The fix: fencing tokens.** Every time the service grants the lease, it hands out a **fencing token**, a number that goes up each time. (ZooKeeper calls it `zxid`, etcd has a revision, and consensus algorithms talk about an epoch or term <abbr title="[pp. 375–376, pp. 434–435]">[i]</abbr>.) Everything the leader does carries that token. Here, it marks an Execution as `ENQUEUED` before pushing it to the queue, using a **conditional write with the token**. The store rejects any write with a lower token than one it has already seen <abbr title="[p. 375]">[i]</abbr>. Where a full token protocol is overkill, a plain compare-and-set write can be enough <abbr title="[p. 376]">[i]</abbr>.

So the zombie's late writes bounce. Whatever it *did* push to the queue first is a duplicate, and deep dive 2 absorbs it. You have two layers of defense: fencing stops the zombie at the database, and deduplication stops whatever leaked past.

**Mind the gap between the two writes.** Marking the row and pushing the message are separate steps, and a crash can fall between them. The row then says `ENQUEUED`, but no message exists, and the job is silently missed. So the tick should also look for rows that are still `ENQUEUED` well past their due time, and queue them again. A duplicate is harmless, and a miss is not. (This is our engineering, not from source.)

**The alternative: divide the work instead of electing one owner.** Split the Executions among N schedulers, for example by a hash of `job_id`, and let the coordination service assign the shards <abbr title="[p. 439]">[i]</abbr>. The tick now scales out, and a crash affects only one scheduler's shards. The price is the same lease and fencing machinery *for each shard*, plus a way to reassign shards when schedulers come and go. A tick that only *reads a bucket and queues* is rarely the bottleneck at 10k executions/second. So elect one leader first, and divide the work only when your measurements say so.

**Expert layer: whose clock decides *"due"*?** The tick compares `planned_time` with a clock, and computers have two kinds:

- **Wall clocks** tell you the time of day, and they can jump, even backward, when they're corrected <abbr title="[p. 359]">[i]</abbr>. If you calculate your *sleep interval* from one, you can fire twice or stall.
- **Monotonic clocks** only move forward. Use one to measure intervals, and use the wall clock only to decide whether something is due <abbr title="[pp. 359–360]">[i]</abbr>.

How wrong can wall clocks be? Google assumes a drift of up to 200 parts per million, or 17 seconds a day for a machine that synchronizes only daily <abbr title="[p. 360]">[i]</abbr>.

NTP, the protocol that synchronizes clocks, managed errors of ~35 ms at best over the internet, with spikes toward a second <abbr title="[p. 361]">[i]</abbr>. Against a 2-second promise, tens of milliseconds don't matter, *if* NTP is working.

The trap is that clocks fail silently. A machine that a firewall cuts off from NTP drifts for as long as you let it, and nothing crashes <abbr title="[p. 360]">[i]</abbr>.

DDIA's rule is that if correctness depends on synchronized clocks, you must monitor their offsets and remove machines that drift too far <abbr title="[p. 362]">[i]</abbr>. A scheduler is exactly such a system. Put clock offset on the same dashboard as schedule lag.

### 🚀 2) From due to running — at-least-once dispatch, idempotent execution

Why doesn't the tick poll every 2 seconds and run things itself? At 10k jobs/second, a 2-second poll fetches ~20k rows per query. That takes several hundred milliseconds just to read and send. How often you poll limits how precise you can be, and the database melts first.

So we use two layers. A **5-minute poll** spreads out the cost of reading the database, and the **delay queue** turns *"rows due soon"* into *"messages that appear exactly on time."* It works like a hotel's wake-up calls. The front desk checks tomorrow's list once in the evening, sets the timers, and doesn't reread the list every two seconds. You can build that queue in three ways (the Trade-offs table compares them):

- **Redis sorted sets**, scored by due time. They're fast, but you build retries, replication, and failure handling yourself.
- **RabbitMQ's delayed-message plugin.** The broker is mature, and the delay is an add-on.
- **An SQS-style queue** with delays per message, visibility timeouts, and dead-letter queues built in.

Notice the family: brokers that deliver and acknowledge each message separately, *not* a log. A log like Kafka delivers in the order you appended. A job that's due in 30 seconds would sit behind five minutes of earlier messages. DDIA's distinction between logs and queues <abbr title="[DDIA2 p. 497]">[i]</abbr> favors the queue here, because messages are independent and the delay carries the order.

**Now, delivery.** The worker acknowledges a message only after it finishes. If the acknowledgment never comes, the broker delivers the message to another worker <abbr title="[DDIA2 p. 493]">[i]</abbr>. That's at-least-once delivery. The broker *can't know* whether the worker died before doing the work, or did the work and died before saying so. It's the same doubt as with any unreliable network <abbr title="[p. 348]">[i]</abbr>. So it redelivers in both cases, and the second repeats work that already happened. Redelivery also changes the order <abbr title="[p. 494]">[i]</abbr>, which is harmless here, because executions don't depend on each other.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**"Exactly-once execution" isn't a delivery guarantee. It's an outcome you assemble.** DDIA's more honest term is *effectively-once*. Inputs may be processed several times, but the visible effect is as if it happened once <abbr title="[p. 527]">[i]</abbr>.

The recipe is at-least-once delivery **plus** removing duplicates where the effect happens <abbr title="[p. 528]">[i]</abbr>. When a queue says it "does exactly-once," it means inside itself. Your job's side effects live outside <abbr title="[p. 527]">[i]</abbr>.

</div>

**The deduplication key is obvious, and the entity split pays off again: the `execution_id`.** A zombie that queues twice, a queue that redelivers, and a retry after a lost acknowledgment all produce another message with the *same* execution ID.

So the worker's first act is a **conditional claim**. It flips the row from PENDING to RUNNING only if nobody has already claimed this attempt. A duplicate finds the row claimed or COMPLETED, and drops the message. DDIA describes the same idea for streams: store the marker together with the effect, so a replay can detect itself <abbr title="[p. 528]">[i]</abbr>.

**The job's *outside* effects need their own protection.** You have a ladder:

1. *Run blind.* That's unacceptable for anything that moves money or sends email.
2. *Check a table of processed execution IDs.* It works, but adds a lookup and leaves a small gap between the check and the write.
3. *Make the task itself idempotent.* Write *"set the counter to X,"* not *"increment,"* and pass idempotency keys to the services you call. This is the robust answer.

It's the same end-to-end argument as the [payment system's](/synapse/system-design-from-first-principles/case-studies/stripe-payments) idempotency keys. Remove duplicates as close to the effect as possible, because everything upstream can and will repeat. The [ad-click aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator) assembled effectively-once for *counts*. Here you assemble it for *side effects*, which is harder, because you can't recount an email. ([Idempotency and exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once) covers the general pattern.)

**Expert layer: the top of the hour.** People write schedules like `0 * * * *`, so real workloads spike violently at :00. The stampede is in the *schedules*, not the machines. `Rule of thumb, not from source:` production schedulers spread it out. They hash the job ID into a small, fixed offset (±30s where the job allows it, as an optional *"flexible window"*). The 2-second promise then applies to the *adjusted* time, which is honest as long as you tell the user.

### 💀 3) When workers die mid-job — timeouts, heartbeats, and quarantine

Workers fail in two ways. **Visible failures**, where the task's code throws an error, are easy. Catch it, mark the Execution RETRYING with its attempt count, and queue it again with **exponential backoff**. After a set number of attempts (3 here), give up and mark it FAILED.

**Invisible failures** are the interesting ones. The worker just stops existing mid-job, and *nobody sends any signal*. You have three ways to detect that:

- **A central health checker** that polls every worker. It doesn't scale past thousands of workers, a network blip makes healthy ones look dead, and the checker itself can fail.
- **A lease per job in the database.** Workers take a lease row and renew it, and expiry means death. The shape is right (it's deep dive 1's lease). But if jobs run for about a minute, renewals alone are ~50k writes/second of pure overhead, with every clock and pause hazard included.
- **A visibility timeout plus heartbeats (our choice).** On delivery, the queue hides the message for a while, say 30 seconds. The worker stays *alive* as long as it keeps extending that, with a heartbeat every ~15 seconds. Death is silence. The time runs out, and the message reappears for another worker. You need no extra machinery, because the queue already tracks every delivery.

Here's the full sequence: a crash, a redelivery, and a zombie's late write bouncing off the fence.

```mermaid
sequenceDiagram
    autonumber
    participant Q as Delay queue
    participant A as Worker A
    participant B as Worker B
    participant DB as Executions table

    Q->>A: deliver execution e-7412 (visibility timeout 30s)
    A->>DB: conditional claim: PENDING -> RUNNING, attempt 1, token 33
    A->>Q: heartbeat — extend visibility +30s
    Note over A: GC pause / crash mid-job.<br/>Heartbeats stop.
    Note over Q: 30s pass with no extension.<br/>e-7412 becomes visible again.
    Q->>B: redeliver e-7412 (attempt 2)
    B->>DB: conditional claim: RUNNING(stale) -> RUNNING, attempt 2, token 34
    B->>DB: write result with token 34 -> COMPLETED
    B->>Q: ack — delete message
    Note over A: A resumes, unaware it was<br/>ever declared dead
    A--xDB: write result with token 33
    Note over DB: REJECTED — token 33 < 34<br/>already processed. Zombie fenced.
```

**Candidates miss steps 10–11.** Worker A was never *dead*. It was paused <abbr title="[p. 367]">[i]</abbr>. When it wakes, it happily finishes the job and reports success. If the job's effect was outside the system and not idempotent, it happened twice, and no fence can take that back. The fence protects the *record*. Idempotent tasks protect the *world*.

This also shows why *"just set a long visibility timeout"* is wrong. A real crash then strands the job for the whole period. A short timeout with heartbeats detects death in ~30 seconds and still supports jobs of any length.

**Poison jobs.** Some jobs fail every time, because of a bug in the task or bad parameters, and no retry can fix that. Left alone, such a message loops forever: delivered, crashes the worker, times out, delivered again. At best that wastes capacity, and at worst it blocks a consumer <abbr title="[DDIA2 pp. 494–495]">[i]</abbr>.

The **dead-letter queue** breaks the loop. After N deliveries, the message moves aside and alerts a person, who can drop it, fix the task, or send it again <abbr title="[p. 495]">[i]</abbr>. The Execution becomes FAILED with a reason, so users see it in their dashboard instead of wondering where their report went.

**The misfire policy.** Sometimes an execution *couldn't* run on time, because of an outage, a trip through the DLQ, or a long backlog. The scheduling world calls that a *misfire* `[web: Quartz scheduler documentation — misfire instructions]`. You owe the user a decision, not an accident: **run late** or **skip**?

It's a product decision, not an engineering one. A billing run must happen late, because the money is owed whatever happened to your servers. A job that *"warms the cache every minute"* should skip, because forty stale runs in a row are pure waste, and they delay the one that matters.

Set the policy per job, at creation. A sensible default is to run late, with a deadline. Asking which policy a job needs is one of the best questions you can put to an interviewer.

Here is the whole design as a **walkthrough**, in three boards rather than one picture: the system in
context, its containers, and the code level across the elected scheduler and the idempotent worker. Click any box with a
link badge to go down a level. The ◀ ▶ ⌂ controls and the board menu take you back out.

```d2 boards name="c4-job-scheduler" root="System Context"
direction: right

classes: {
  async:  { style: { fill: "#f3e8ff"; stroke: "#9333ea"; font-color: "#581c87" } }
  client: { style: { fill: "#f3f4f6"; stroke: "#6b7280"; font-color: "#111827" } }
  data:   { style: { fill: "#ffedd5"; stroke: "#ea580c"; font-color: "#7c2d12" } }
  edge:   { style: { fill: "#dbeafe"; stroke: "#2563eb"; font-color: "#1e3a8a" } }
  svc:    { style: { fill: "#dcfce7"; stroke: "#16a34a"; font-color: "#14532d" } }
}

owner: "Job owner\n[Person]" {
  class: client
  shape: person
}

sys: "Distributed Job Scheduler\n[Software System]" {
  class: svc
  link: layers.container
}

owner -> sys: "register jobs · check status"

layers: {
  container: {
    direction: down

    owner: "Job owner\n[Person]" {
      class: client
      shape: person
    }

    gw: "API gateway\n[Gateway]" {
      class: edge
    }

    job_svc: "Job service\n[Python · FastAPI]" {
      class: svc
    }

    db: "Jobs & executions DB\n[DynamoDB / Cassandra]" {
      class: data
      shape: cylinder
    }

    coord: "Coordination service\n[ZooKeeper / etcd]" {
      class: svc
    }

    scheduler: "Scheduler tick\n[Python worker]" {
      class: svc
      link: _.layers.code
    }

    queue: "Delay queue\n[SQS-style queue]" {
      class: async
      shape: queue
    }

    workers: "Worker fleet\n[Python workers (containers)]" {
      class: svc
      link: _.layers.code
    }

    dlq: "Dead-letter queue\n[DLQ]" {
      class: async
      shape: queue
    }

    gw -> job_svc: "register / query jobs"
    job_svc -> db: "write Job + first Execution"
    job_svc -> queue: "fast path: due < window"
    scheduler -> coord: "renew lease (epoch n)"
    scheduler -> db: "range-read due bucket"
    scheduler -> queue: "enqueue execution_id (+ delay, epoch)"
    queue -> workers: "deliver at due (visibility timeout)"
    workers -> db: "conditional claim → RUNNING → COMPLETED"
    queue -> dlq: "after max receives"
  }

  code: {
    direction: down

    scheduler: "Scheduler tick\n[Python worker]" {
      class: svc

      leader_lease: "LeaderLease" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/13-job-scheduler/scheduler/leader_lease.py"
      }
      window_poller: "WindowPoller" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/13-job-scheduler/scheduler/window_poller.py"
      }
      dispatcher: "Dispatcher" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/13-job-scheduler/scheduler/dispatcher.py"
      }
    }

    workers: "Worker fleet\n[Python workers (containers)]" {
      class: svc

      execution_claimer: "ExecutionClaimer" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/13-job-scheduler/worker/execution_claimer.py"
      }
      heartbeat: "Heartbeat" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/13-job-scheduler/worker/heartbeat.py"
      }
    }

    coord: "Coordination service\n[ZooKeeper / etcd]" {
      class: svc
    }

    db: "Jobs & executions DB\n[DynamoDB / Cassandra]" {
      class: data
      shape: cylinder
    }

    queue: "Delay queue\n[SQS-style queue]" {
      class: async
      shape: queue
    }

    scheduler.leader_lease -> scheduler.window_poller: "tick only while leader"
    scheduler.window_poller -> scheduler.dispatcher: "due executions"
    workers.execution_claimer -> workers.heartbeat: "claimed → keep alive"
    queue -> workers: "deliver at due (visibility timeout)"
    scheduler.leader_lease -> coord: "renew / read epoch"
    scheduler.window_poller -> db: "range-read PENDING"
    scheduler.dispatcher -> queue: "enqueue with delay"
    workers.execution_claimer -> db: "conditional claim"
    workers.heartbeat -> queue: "extend visibility"
  }
}
```

### 🛠️ Hands-on: run this design

A **runnable implementation** lives at `_proof-of-concepts/07-case-studies/13-job-scheduler/` in the book's repository. It has both decisive containers: the scheduler (`LeaderLease`, `WindowPoller`, `Dispatcher`) and the worker (`ExecutionClaimer`, `Heartbeat`). Redis holds the lease and the epoch, and Postgres holds the executions.

```bash
cd _proof-of-concepts/07-case-studies/13-job-scheduler
./run            # build + start api (8430) + Redis (8431) + Postgres (8432)
./run test       # mypy --strict + smoke
./run stop
```

`./run test` drives all four guarantees:

- **One leader.** One node holds the lease, and a second is rejected.
- **No double-firing.** When the lease expires, the new leader gets a **higher epoch**. A dispatch with the old one is rejected (409).
- **One winner.** 10 workers race to claim one execution, and **exactly one** succeeds, through a conditional `PENDING → RUNNING`. That turns at-least-once delivery into effectively-once.
- **Recovery.** A worker that stops sending heartbeats loses its claim, and `reclaim` returns the job to PENDING for a healthy worker.

---

## 🧱 Component reference

<details>
<summary>15 components — what each one owns, the invariant it protects, and where it breaks</summary>

### 👤 Job owner
`Actor` · `Human · API client`

The **Job owner** is anyone with work that must happen later: once (*"send this report at 10:00"*) or repeatedly (*"bill every customer daily"*). What they ask for sounds simple: run it **within seconds of when it's due, never miss it, never run it twice**. Every container downstream keeps one part of that sentence true while machines crash underneath it.

**Responsibilities**

- Register jobs with `POST /jobs`: a task ID, parameters, and a schedule (a timestamp or a cron expression). Planned times are stored in **UTC**, and the server's synchronized clocks decide when 10:00 is, never the owner's device.
- Check outcomes through the status API. An index by `user_id` answers *"show me my jobs"* without scanning the time buckets.
- Declare a **misfire policy** per job: run late, or skip, when the system couldn't run it on time. Billing must run late, and a cache warm-up should skip. Only the owner can decide that.

**Where it breaks.** Owners also create the load pattern. People write `0 * * * *`, so demand spikes violently at the top of every hour. The stampede lives in the *schedules*. And with many tenants, you're one `while(true) { schedule(now) }` away from attacking yourself, so put limits at the gateway.

### 🏢 Distributed Job Scheduler
`System` · `Time-bucketed store + coordination lease + delay queue + worker fleet`

The **Distributed Job Scheduler** is cron at cluster scale: 10,000 executions/second, each within 2 seconds of when it's due, never missed and never run twice. And it does that on machines that pause, crash, and lie about the time. A single cron machine fails in two ways. It dies and time doesn't stop, or you add a second one and everything runs twice. The architecture answers both.

**Responsibilities**

- Store the **definition and the instance separately**. Jobs live by `job_id`, and Executions live in hour buckets. *"What's due soon?"* then reads a range of *time*, instead of scanning *all jobs*.
- Keep the tick **single, provably**. A linearizable lease elects one scheduler, and an increasing fencing epoch makes the inevitable zombie harmless.
- Turn *"rows due soon"* into *"messages that appear exactly on time"* with a **delay queue**. The database gives you durability and cheap reads by time. The queue gives you precision to the second, and survives dead workers.
- Execute **effectively once**. Delivery is at-least-once everywhere, and the worker makes an idempotent claim by `execution_id`.

**Where it breaks.** Each guarantee has an edge. The lease alone can't stop a paused zombie; fencing does. The fence protects the *record*, not the *world*; idempotent tasks do that. And the typical failure is silence, because nothing raises an error when nothing runs. So watch schedule lag and the misfire counter.

### 🚪 API gateway
`API gateway` · `Gateway`

The **API gateway** fronts three small endpoints and routes them to the Job service. The hard problems live in the tick and the workers, so the gateway's job is to keep the *entrance* boring: accept clients, route requests, and keep anything harmful away from the scheduling core.

**Responsibilities**

- Route `POST /jobs` (register a definition), `GET /jobs?status=&cursor=` (the caller's executions, newest first), and `GET /jobs/{job_id}` (a definition and its recent executions).
- Enforce **limits per tenant at the door**: how many jobs they create, and how many executions they have running. This is the cheapest place to stop a runaway loop.
- Keep schedule input honest. Nothing downstream ever consults a client's clock.

**Where it grows.** It's stateless, so it scales out easily. Name what it *can't* do in an interview: smooth the spike at the top of the hour, because that's written into the schedules themselves. Spread due times where executions are created and dispatched, not at the front door.

### ⚙️ Job service
`Service` · `Python · FastAPI`

The **Job service** owns the write path, and makes the design's founding move. It never treats *"a cron expression to evaluate later"* as the unit of work. It checks the schedule, writes the **Job** (what the user wants, forever), and creates the first **Execution** (what should happen at 10:00:00 on a given day, and whether it did) in its hour bucket. Thanks to that, the tick reads a range of time instead of scanning every job.

**Responsibilities**

- Check schedules (a timestamp or a cron expression), and write the Job and its first Execution, with the planned time in UTC.
- When a repeating execution completes, work out the next time and insert a **new Execution row**. The Job row never changes. Every retry, status, and deduplication key belongs to the row for that run.
- **Send urgent jobs straight to the queue.** A job created at 09:59 for 10:00 could otherwise miss its own deadline waiting for a 5-minute poll.
- Serve status reads through the `user_id` index.

**Where it breaks.** The shortcut means that *two* producers write to the queue. So you can never assume a message is unique. That's one more reason to enforce *"once"* at the worker's claim, not when you enqueue.

### 🧱 Jobs & executions DB
`Wide-column store` · `DynamoDB / Cassandra`

The **Jobs & executions DB** holds the two-table split that *is* this design. With a single table, you'd evaluate every cron expression on every tick. So **Jobs** are partitioned by `job_id`, and **Executions** by **hour bucket**, the planned time rounded down. *"What's due in the next five minutes?"* reads one or two partitions. A secondary index on `user_id` serves the dashboard.

**Responsibilities**

- Store one Execution row per planned run: `execution_id`, `job_id`, `planned_time`, status (PENDING → RUNNING → COMPLETED / RETRYING / FAILED), and an attempt count.
- Serve the scheduler's read: PENDING rows in the current bucket, due within the window.
- Act as the **judge of "once."** The worker's claim is a conditional write from PENDING to RUNNING, and writes with an old fencing epoch are rejected. Duplicate deliveries and zombie schedulers both come here to die.

Any wide-column or key-value store with conditional writes fits. DynamoDB and Cassandra scale by partition easily; Postgres works with more care.

**Where it breaks.** On hot buckets. 10k/s × 3,600 s is ~36M rows per hour. Rule of thumb: add a small hash suffix to the bucket key (`bucket#00…#15`) and read the suffixes in parallel, or one partition absorbs the whole hour.

### 🗳️ Coordination service
`Coordination service` · `ZooKeeper / etcd`

The **Coordination service** answers exactly one question: *who is the scheduler right now?* It answers **linearizably**, so every node agrees, whatever the network does. That's what ZooKeeper and etcd exist to provide, and DDIA names job schedulers among the systems that need a leader chosen this way.

**Responsibilities**

- Grant the scheduler's **lease** as an ephemeral node, tied to a session with heartbeats. The winner ticks and renews. If its heartbeats stop for too long, the service releases the lease, and a standby takes over.
- Hand out an **increasing epoch** with each grant (ZooKeeper's `zxid`, etcd's revision). That's the fencing token. The lease says who *should* act. The epoch lets others reject whoever *shouldn't anymore*.
- Stay small: 3 or 5 nodes, however large the fleet grows. Its traffic is lease renewals, not a write per job.

**Where it breaks.** The lease alone doesn't prevent double-firing. A paused leader can be declared dead, lose the lease, and wake up still believing it's in charge. The service can't stop the zombie from *acting*. It can only make sure that the zombie's epoch is old, so the database rejects its writes. Never let a design review end at *"we use ZooKeeper for locking."* The epoch, carried on every side effect, is the actual guarantee.

### ⏰ Scheduler tick
`Scheduler` · `Python worker`

The **Scheduler tick** is the system's elected heartbeat. It must exist, or due jobs are silently missed. It must be *single*, or every due job is queued twice. Every five minutes, it reads the current hour bucket for PENDING executions due soon, and puts each on the delay queue with a delay of due − now. It never runs a job itself. Reading and queuing is cheap enough that one leader handles 10k executions/second.

**Responsibilities**

- Hold the lease, tick **only while leader**, and carry the lease's epoch on every side effect.
- Read a **limited window**: one or two partitions, never all the job definitions.
- Queue each due execution with its own delay and the current epoch.
- Be careful with clocks. Use the monotonic clock to sleep, and a monitored wall clock to decide what's due.
- Look for rows stuck in `ENQUEUED` past their due time, and queue them again.

Three classes carry the loop, and the runnable demo has the same three:

```mermaid
classDiagram
    class LeaderLease {
        +is_leader() bool
        +epoch() int
    }
    class WindowPoller {
        +poll(now) list~Execution~
    }
    class Dispatcher {
        +dispatch(execution, delay, epoch)
    }
    LeaderLease --> WindowPoller : tick only while leader
    WindowPoller --> Dispatcher : due executions
    note for LeaderLease "epoch = fencing token —\na paused ex-leader wakes stale\nand is rejected downstream"
    note for Dispatcher "delay = due − now ·\nthe queue holds the countdown,\nnot a busy-wait"
```

Each class matches a file under `_proof-of-concepts/07-case-studies/13-job-scheduler/scheduler/`.

**Where it breaks.** On zombies. A pause between checking the lease and acting on it means that the old leader wakes and finishes a tick that a new leader already ran. You can't prevent it, only make it harmless. The old epoch bounces at the database, and the worker's idempotent claim absorbs whatever reached the queue.

### 🧩 LeaderLease
`Code` · `Python`

**LeaderLease** owns `is_leader() bool` and `epoch() int`: the scheduler's claim to be *the* scheduler, and the number that makes it safe to be wrong about that. It acquires the lease, renews it with heartbeats, and exposes the lease's increasing epoch, so every side effect can carry it as a **fencing token**.

**Responsibilities**

- Compete for the lease as an ephemeral node, and lead only while renewals succeed. A crashed leader's lease expires by itself.
- Guard the tick. WindowPoller runs only while `is_leader()` is true.
- Give `epoch()` to the Dispatcher, which puts it on every message and every conditional write.

**The invariant it maintains:** **an old epoch is rejected downstream. That's the guard against double-firing.** `is_leader()` alone is a lie waiting to happen. The process can freeze *between the check and the act*. The lease expires, a new leader starts, and the old one wakes and finishes its tick. Its writes carry epoch *n*, but the store has already seen *n+1*, so they bounce. The lease decides who should act. The epoch stops whoever shouldn't anymore.

**Where it breaks.** Fencing protects only the stores that check it. Whatever the zombie pushed to the queue first is a duplicate delivery, and ExecutionClaimer absorbs it. See `_proof-of-concepts/07-case-studies/13-job-scheduler/scheduler/leader_lease.py`.

### 🧩 WindowPoller
`Code` · `Python`

**WindowPoller** owns `poll(now) list~Execution~`, the read that the whole data model exists to make cheap. It reads the current hour bucket for **PENDING executions due within the next window** (five minutes here) and returns them. That's all. The Job service already created a row for each run, so the poller never touches a cron expression. It never asks *"which of all my definitions is due?"* It asks *"what did we already decide should happen soon?"*

**Responsibilities**

- Read PENDING rows in the current bucket with `planned_time ≤ now + window`. The work per tick is limited, however many jobs exist.
- Run only when LeaderLease says so. A poller without the lease is the two-cron-machines failure again.
- Compare due times with a monitored **wall clock**, but never calculate a sleep interval from it. Wall clocks can jump backward, so use the monotonic clock for intervals.

**The invariant it maintains:** **the window limits the work per tick, not the number of jobs.** A 5-minute window at 10k executions/second is ~3M rows, read in pages once every five minutes. The alternative is a 20k-row query every two seconds.

**Where it breaks.** On the hot bucket. ~36M rows land in each hour's partition at full scale, so add a small hash suffix to the key and read the suffixes in parallel. See `_proof-of-concepts/07-case-studies/13-job-scheduler/scheduler/window_poller.py`.

### 🧩 Dispatcher
`Code` · `Python`

**Dispatcher** owns `dispatch(execution, delay, epoch)`, the handoff from the relaxed layer to the precise one. For each execution that WindowPoller returns, it puts the `execution_id` on the delay queue with **delay = due − now** and the current epoch. The delay is the design decision: **the queue holds the countdown.** Nothing in the scheduler sleeps until 10:00:00 or checks every two seconds. That's how a 5-minute poll coexists with a 2-second promise.

**Responsibilities**

- Queue each due execution with its own delay, so precision is the queue's job.
- Put LeaderLease's **epoch** on every message, and on the conditional write that marks the row ENQUEUED before pushing. The database can then reject a zombie's late dispatches.
- Never run job code. Staying this simple is why a single tick handles 10k executions/second.

**The invariant it maintains:** **every message carries the epoch under which it was decided.** A zombie's dispatch bounces at the conditional write. Whatever it pushed anyway is one more duplicate with the same `execution_id`, and the worker's claim drops it.

**Where it breaks.** Between its two writes. If it crashes after marking the row and before pushing the message, that execution is stuck in ENQUEUED until the tick finds it and queues it again. See `_proof-of-concepts/07-case-studies/13-job-scheduler/scheduler/dispatcher.py`.

### 📮 Delay queue
`Message queue` · `SQS-style queue`

The **Delay queue** exists because polling can't be both cheap and precise. A 2-second poll at 10k executions/second fetches ~20k rows per query, and melts the database first. So the scheduler polls a relaxed 5-minute window, and the queue turns *"rows due soon"* into *"messages that appear exactly on time."* **The queue holds the countdown**, with a delay per message of due − now.

**Responsibilities**

- Release each message at its due moment, to the second, however rarely you poll.
- Run the **visibility timeout**. On delivery, the message is hidden for ~30 s, and the worker extends that with heartbeats. Silence means that the message reappears for a healthy worker.
- Deliver **at least once**. The broker can't know whether a worker died before the work or after it, so it redelivers in both cases. Handling duplicates is the worker's job, by design.
- Move a message to the DLQ after too many deliveries.

This is a broker that acknowledges each message, *not* a log. A log delivers in the order you appended, so a job due in 30 seconds would wait behind five minutes of earlier ones.

**Where it breaks.** On messages in flight, before throughput. An SQS standard queue takes a nearly unlimited rate, but allows about 120,000 delivered-but-unacknowledged messages by default. At 10k/s, you reach that when jobs average 12 seconds. Ask for a higher quota, or split across queues.

### 🛠️ Worker fleet
`Worker` · `Python workers (containers)`

The **Worker fleet** is where *"exactly-once"* gets assembled from parts that each promise less. Everything upstream duplicates by design, and every duplicate carries the *same* `execution_id`. So a worker's first act is a **conditional claim**: flip the row from PENDING to RUNNING only if nobody has claimed it. A duplicate finds it claimed or COMPLETED, and drops the message. At-least-once delivery plus an idempotent claim gives you **effectively-once execution**, an outcome you assemble, never a guarantee you buy.

**Responsibilities**

- Claim idempotently, by `execution_id` and fencing epoch. If the row is already claimed or the epoch is old, quietly do nothing.
- **Send heartbeats while running.** Extend the visibility timeout every ~15 s. If the worker stops for any reason, the message reappears in ≤30 s. That supports jobs that take many minutes, and still detects a crash quickly.
- Catch visible failures. Mark the row RETRYING with its attempt count, queue it again with exponential backoff, and give up as FAILED after ~3 attempts.

Two classes carry that work, and the runnable demo has the same two:

```mermaid
classDiagram
    class ExecutionClaimer {
        +claim(execution_id, epoch) bool
    }
    class Heartbeat {
        +beat(execution_id)
    }
    ExecutionClaimer --> Heartbeat : claimed → keep alive
    note for ExecutionClaimer "conditional PENDING → RUNNING ·\nstale epoch or already claimed = no-op —\nduplicates die here"
    note for Heartbeat "extends visibility timeout ·\nsilence ⇒ redelivery —\na dead worker becomes a retry"
```

Each class matches a file under `_proof-of-concepts/07-case-studies/13-job-scheduler/worker/`.

**Where it breaks.** A paused worker can wake as a zombie and finish a job that another worker ran again. The fence protects the *record*, because its late write bounces. Only idempotent tasks protect the *world*. You can't take back an email you sent twice.

### 🧩 ExecutionClaimer
`Code` · `Python`

**ExecutionClaimer** owns `claim(execution_id, epoch) bool`, the worker's first act on every delivery, and the one place where duplicates go to die. A zombie that queues twice, a redelivery after a lost acknowledgment, and a retry after a crash all produce messages with the *same* `execution_id`. A **conditional write** flips the row from PENDING to RUNNING only if nobody has claimed this attempt. If it succeeds, the worker goes on. If not, it quietly drops the message.

**Responsibilities**

- Make the conditional claim, by `execution_id` and epoch. The marker is stored *with* the effect, so a replay detects itself.
- Treat rejection as normal, not as an error. A claimed or COMPLETED row means that someone else owns this run. An old epoch means a zombie is asking. Either way, do nothing.
- Record the attempt count. After a real crash, the redelivery claims as attempt N+1, rather than colliding with attempt N's old RUNNING row.

**The invariant it maintains:** **one claim per execution and attempt. If it's old or already claimed, do nothing.** That's how at-least-once delivery becomes *effectively-once execution*.

**Where it breaks.** The claim protects the *record*. The job's outside effects need their own idempotence (*"set the counter to X,"* not *"increment"*). You can't recount a sent email. See `_proof-of-concepts/07-case-studies/13-job-scheduler/worker/execution_claimer.py`.

### 🧩 Heartbeat
`Code` · `Python`

**Heartbeat** owns `beat(execution_id)`, the worker's proof of life. It works by **extending the queue's visibility timeout** while the job runs. The elegant part is what it *doesn't* need. There's no central checker polling thousands of workers, and there are no per-job leases in the database (~50k renewals per second for minute-long jobs at full scale). The queue already tracks every delivery, so staying alive just means *"keep the message hidden."*

**Responsibilities**

- After delivery, the message is hidden for ~30 s. Beat every ~15 s to extend that for as long as the job really runs.
- When the worker stops, for whatever reason, do *nothing else*. Silence is the signal. The message reappears, and a healthy worker claims attempt N+1.
- Speak for one running job, not for the whole worker, so a stuck job can't hide behind a healthy machine.

**The invariant it maintains:** **stop the heartbeat ⇒ the message is delivered again.** A dead worker becomes a retry in ≤30 seconds, with no extra infrastructure. That's also why *"set the timeout to the longest job"* is wrong. With a 6-hour timeout, a crash in the first minute strands the job for 6 hours.

**Where it breaks.** A *paused* worker wakes and keeps working on a job that was already redelivered, and the heartbeat can't tell it. ExecutionClaimer's fence and idempotent tasks absorb that. See `_proof-of-concepts/07-case-studies/13-job-scheduler/worker/heartbeat.py`.

### 📮 Dead-letter queue
`Message queue` · `DLQ`

The **Dead-letter queue** handles the failures that retries can't fix. Some jobs fail every time, because of a bug or bad parameters. Without a limit, such a message loops forever: delivered, crashes the worker, reappears, again. The retries that make *temporary* failures invisible are exactly what make *permanent* failures immortal. So you need a separate exit.

**Responsibilities**

- Receive any message after its **maximum number of deliveries** (~3 attempts with backoff), so one bad job never blocks the rest.
- Alert a person. A non-empty DLQ is an alarm, not a backlog. The operator can drop the message, fix the task, or send it again.
- Keep the user informed. The Execution becomes FAILED with a reason, so the owner sees it instead of wondering where their report went.

**Where it breaks.** A trip through the DLQ is one way for an execution to end up *late through no fault of its schedule*. That's why the misfire policy exists. When the job finally runs, *"run late or skip?"* is a product decision for each job. Put DLQ depth on the same dashboard as schedule lag, and alert as soon as it isn't zero.

</details>

## ⚖️ Trade-offs

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Single leader-elected tick (lease + fencing) | Simplest correct "one decider" | Failover gap; tick throughput ceiling; full zombie-fencing discipline <abbr title="[DDIA2 pp. 374–376]">[i]</abbr> | Default — tick work is read-and-enqueue, cheap at 10k/s |
| Time/hash-partitioned schedulers | Horizontal tick scaling; a crash orphans one shard | Lease + fencing *per shard*; rebalancing protocol <abbr title="[p. 439]">[i]</abbr> | Tick latency measurably breaches the 2s budget |
| Frequent DB polling (no queue) | One less system | Poll period = precision ceiling; ~20k rows per 2s poll | Small scale, relaxed SLA |
| Delay queue: Redis ZSET | Sub-ms ops; total control | You build retries, replication, failure semantics | In-house-everything shops with Redis expertise |
| Delay queue: RabbitMQ delayed exchange | Mature broker, persistence, confirms | Delay is plugin-grade, less proven at scale | Existing RabbitMQ estate |
| Delay queue: SQS-style managed | Native delay, visibility timeout, DLQ — the deep-dive-3 kit | Vendor lock-in; some interviewers bar managed services | Default when managed services are allowed |
| Misfire: run late | Never miss — liveness honored | Stale work executes; backlog amplifies post-outage load | Billing, notifications, anything owed |
| Misfire: skip | No wasted work; instant recovery | Silently missing occurrences; needs visible accounting | Idempotent freshness jobs (cache warms, polls) |

---

## 🔢 Numbers that matter

Back-of-envelope math, in the spirit of [estimation](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers):

- **The target:** 10,000 executions/second, within **2 s** of when they're due.
- **Why naive polling dies:** a 2 s poll fetches 10k/s × 2 s = **20k rows per query**. Reading and sending them takes several hundred ms, a big part of the 2 seconds, before you dispatch anything.
- **The 5-minute window:** 10k/s × 300 s = **3M executions per poll**. At ~200 bytes per message, that's **~600 MB per window** through the queue, trivial for a distributed queue.
- **Hour buckets:** 10k/s × 3,600 s = **36M Execution rows per hour**. `Rule of thumb, not from source:` one partition that takes all of that will run hot. Add a small hash suffix to the key (bucket#00…#15), and read the suffixes in parallel.
- **Queue limits:** an SQS *standard* queue accepts a nearly unlimited rate, but allows about **120,000 messages in flight** by default `[web: SQS standard queue quotas]`. At 10k/s, that's 12 seconds' worth. If your jobs run longer on average, raise the quota or split across queues. (The often-quoted 3,000 messages/second applies to FIFO queues.)
- **Failure detection:** a visibility timeout of 30 s and a heartbeat every ~15 s detect a dead worker in ≤30 s, and still support jobs of many minutes. After 3 attempts with backoff, the job goes to FAILED and the DLQ.
- **Clock errors:** quartz clocks drift by up to 200 ppm, or ~6 ms if synchronized every 30 s and ~17 s after a day without it <abbr title="[DDIA2 p. 360]">[i]</abbr>. NTP over the internet manages ~35 ms at best and ~1 s in spikes <abbr title="[p. 361]">[i]</abbr>. Tens of ms don't matter against 2 s. An NTP failure that nobody notices does <abbr title="[p. 362]">[i]</abbr>.
- **Coordination cluster:** 3 or 5 nodes, whatever the size of the fleet <abbr title="[pp. 439–440]">[i]</abbr>.

---

## 🏭 In production

Most of this section is rule of thumb from practice, and it's marked that way.

**Two graphs matter most.** `Rule of thumb, not from source:`

- **Schedule lag**, the spread of (actual start − planned time). Watch it at p99 against the 2 s promise ([percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles)).
- **The misfire counter**, with an alert *as soon as it isn't zero*. A scheduler's typical failure is silence: nothing raises an error when nothing runs.

Add queue depth, DLQ depth, how often messages are redelivered, and clock offset per machine. DDIA treats monitoring clocks as part of being correct, not as housekeeping <abbr title="[DDIA2 p. 362]">[i]</abbr>.

**Drain a backlog slowly.** After an hour down at 10k/s, you owe ~36M executions. `Rule of thumb, not from source:` never release them all at once. Slow them down, oldest first, for jobs that must run late. Drop the *skip* jobs all together, which is where the misfire policy pays off. The backlog competes with jobs that are due *now*, so lag stays high after the outage ends. Tell people that before they ask.

**Use separate lanes.** Split queues by priority or kind of job, not for throughput. `Rule of thumb, not from source:` at the very least, separate small, urgent jobs from long batch jobs. Then a flood of batch work can't hold up a 10:00:00 notification. Give each lane its own workers and DLQ.

**Limit each tenant.** With many tenants, you're one `while(true) { schedule(now) }` away from attacking yourself. `Rule of thumb, not from source:` cap how many jobs each tenant creates and has running, at the front door, using the ideas from the [rate limiter case study](/synapse/system-design-from-first-principles/case-studies/rate-limiter).

**Real systems do the same things.** Coordination services such as ZooKeeper and etcd are where production systems elect leaders and assign shards <abbr title="[p. 439]">[i]</abbr>. Fencing tokens appear as ZooKeeper's `zxid`, etcd's revision, and Kafka's epoch numbers <abbr title="[pp. 375–376]">[i]</abbr>. Kubernetes CronJobs offer the same settings that this lesson worked out: retry limits, deadlines for missed runs, and rules for overlapping runs `[web: Kubernetes CronJob documentation]`. That's a good sign that this is where designs converge.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **"I'll take a distributed lock so only one scheduler fires" is the trap answer, and interviewers set it deliberately.** A lock alone can't survive a paused zombie. The pause falls *between* checking the lease and acting on it <abbr title="[DDIA2 p. 367]">[i]</abbr>, and the leader that wakes doesn't know it was ever gone <abbr title="[p. 369]">[i]</abbr>.

The complete answer has three layers:

- a linearizable lease <abbr title="[p. 408]">[i]</abbr>;
- **fencing tokens**, so the store rejects the zombie's old writes <abbr title="[p. 375]">[i]</abbr>;
- idempotent processing by execution ID, which absorbs whatever reached the queue anyway.

Say "lock," and the follow-up *will* be "what if the lock holder pauses for 40 seconds?"

</div>

- **Claiming exactly-once delivery.** The broker can't tell *"died before the work"* from *"died after the work, before the ack"* <abbr title="[p. 493, p. 348]">[i]</abbr>. Say *at-least-once delivery, effectively-once execution* <abbr title="[pp. 527–528]">[i]</abbr>, and you've answered the follow-up already.
- **Evaluating cron expressions when you read.** Scanning definitions to find due work can't scale. Creating executions in time buckets is the whole ballgame. If you hear yourself say *"scan all jobs,"* start again.
- **One table for definitions and instances.** You lose retries per run, status per run, and the deduplication key, all at once. The follow-up is *"a repeating job fails at 10:00; what does your status API show for 11:00?"*
- **Setting the visibility timeout to the longest job.** With 6 hours, a crash in minute 1 strands the job for 6 hours. Use a short timeout, and extend it with heartbeats.
- **Trusting wall clocks because NTP exists.** Clocks jump backward <abbr title="[p. 359]">[i]</abbr>, and drift silently when NTP is unreachable <abbr title="[p. 360]">[i]</abbr>. You get double-fires or stalls. Use the monotonic clock for intervals, and a monitored wall clock to decide what's due <abbr title="[pp. 359–362]">[i]</abbr>.
- **Having no misfire policy.** Expect *"what happens to the 9:00 run if you're down until 9:40?"* The answer is *"run late or skip, per job, and the product decides."*

---

## ✅ Check yourself

```quiz
{"prompt": "Why does the design split Jobs (definitions) from Executions (instances) into two tables?", "options": ["Recurring jobs would overflow a single DynamoDB partition", "Finding due work becomes a time-range read over materialized instances instead of evaluating every cron expression on every tick", "Users may not query another user's job definitions", "Definitions and instances require different consistency levels"], "answer": "Finding due work becomes a time-range read over materialized instances instead of evaluating every cron expression on every tick"}
```

```quiz
{"prompt": "The leader scheduler acquires a lease, then hits a 40-second GC pause. The lease expires and a standby takes over the tick. The old leader resumes and finishes its loop, enqueueing executions the new leader already enqueued. Which pair of mechanisms makes this harmless?", "options": ["STONITH kills the old leader before it resumes, so nothing needs handling", "Fencing tokens make the store reject the zombie's stale writes, and workers dedup deliveries by execution_id", "The coordination service replays the old leader's messages in the correct order", "A longer lease timeout ensures leaders are never declared dead during a pause"], "answer": "Fencing tokens make the store reject the zombie's stale writes, and workers dedup deliveries by execution_id"}
```

```quiz
{"prompt": "A worker is 4 minutes into a 5-minute job, with a 30-second visibility timeout extended by 15-second heartbeats. The worker process is killed at minute 4. What happens to the job?", "options": ["It is lost — the queue deleted the message on first delivery", "It waits the remaining 1 minute, then the queue marks it FAILED", "Heartbeats stop, the 30-second visibility window lapses, and the message reappears for another worker to claim and rerun", "The dead-letter queue receives it on the first missed heartbeat"], "answer": "Heartbeats stop, the 30-second visibility window lapses, and the message reappears for another worker to claim and rerun"}
```

```quiz
{"prompt": "A user creates a one-off job due in 90 seconds, but the scheduler tick polls the database every 5 minutes. How does the design still hit the 2-second precision SLA?", "options": ["The tick temporarily switches to 1-second polling when new jobs arrive", "The job waits for the next poll; the SLA only applies to recurring jobs", "The write path enqueues jobs due sooner than the next poll window directly into the delay queue, bypassing the tick", "The worker fleet polls the database independently for near-term jobs"], "answer": "The write path enqueues jobs due sooner than the next poll window directly into the delay queue, bypassing the tick"}
```

<details>
<summary><strong>Q: Your queue vendor announces "exactly-once delivery." Does that let you delete the execution-id dedup logic from your workers?</strong></summary>

No, for two reasons:

- **Your job's side effects happen *outside* the broker**: in your database, in someone's email API, in the world <abbr title="[DDIA2 p. 527]">[i]</abbr>. Whatever it guarantees inside doesn't reach them.
- **Duplicates also enter before the queue.** A zombie scheduler can queue the same execution twice before fencing catches it. Your own retry path queues again after a visible failure.

Deduplication by execution ID, where the effect happens, is the only layer that covers every source of duplicates. You assemble effectively-once from end to end. You can't buy it from a vendor <abbr title="[p. 528]">[i]</abbr>.

</details>

<details>
<summary><strong>Q: A nightly billing job and a per-minute cache-warming job both miss two hours of runs during an outage. What should recovery do for each, and why is this not an engineering decision?</strong></summary>

**The billing job runs late.** The money is owed whatever happened to your servers, and skipping it silently would harm the business.

**The cache job skips its ~120 missed runs.** Its value is freshness. Replaying the backlog only delays the run that matters, which is the current one.

It's a product decision, because engineering can't know what gives a job its *value*. The design's job is to make the policy explicit for each job when it's created, and visible in the status API when it's applied. (The term *misfire* comes from the Quartz scheduler documentation.)

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Distributed job scheduler](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/07-case-studies/13-job-scheduler)
has competing workers that claim due jobs with a conditional update. Delivery is at-least-once, and the claim
makes a duplicate harmless. You see the scheduler's hard parts in one place. From
`_proof-of-concepts/07-case-studies/13-job-scheduler/`, run `./run`.

**Study real implementations.**

- [Quartz](https://github.com/quartz-scheduler/quartz) — the classic JVM scheduler: cron triggers,
  misfire handling and a clustered mode that solves the *"don't run twice"* problem this demo models.
- [Apache Airflow](https://github.com/apache/airflow) — scheduling as DAGs of dependent tasks, with a
  scheduler/executor split; the data-pipeline shape of the same problem.
- [Temporal](https://github.com/temporalio/temporal) — when a scheduled job is really a durable
  workflow with retries and timers; the step up from a plain due-queue.

---

## 📚 Sources


- DDIA2 ch. 9 pp. 345–388 — leases and process pauses pp. 366–369, zombies and fencing tokens pp. 373–377, clocks pp. 358–365, clock monitoring p. 362.
- DDIA2 ch. 10 pp. 401–442 — linearizable leases/leader election p. 408, epochs pp. 434–435, coordination services pp. 437–440.
- DDIA2 ch. 12 pp. 487–529 — acks/redelivery pp. 493–495, DLQs p. 495, offsets p. 498, exactly-once and idempotence pp. 527–528.
- [web: Quartz scheduler documentation — misfire instructions].
- [web: Kubernetes CronJob documentation].
- `[web: SQS standard queue quotas]` — nearly unlimited API calls per second, and about 120,000 messages in flight (adjustable): <a href="https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-queues.html" target="_blank" rel="noopener noreferrer">docs.aws.amazon.com</a>. The 3,000 messages/second figure is for FIFO queues with batching: <a href="https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-fifo.html" target="_blank" rel="noopener noreferrer">FIFO quotas</a>.
