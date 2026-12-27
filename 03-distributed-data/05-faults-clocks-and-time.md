---
title: "Faults, Clocks & Time"
summary: "Partial failure as the defining trait: unreliable networks, untrustworthy clocks, process pauses, and the fencing tokens that stop a paused zombie's stale write."
essential: true
---

# ⏱️ Faults, Clocks & Time

> **Prerequisites:** [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials), [Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements) | **You'll be able to:** reason about why a timeout tells you almost nothing, explain why you must never order events across nodes by wall-clock time, and design a lease + fencing-token scheme that survives a paused leader.

---

## 🤷 Why Bother?

On a single machine, software is comfortingly predictable. Run the same function on working hardware, and you get the same answer. When the hardware genuinely breaks, the machine usually crashes cleanly, with a kernel panic or a blue screen, rather than quietly handing you a wrong result <abbr title="[p. 345]">[i]</abbr>.

That's deliberate. Computers are designed to fail loudly rather than lie, because wrong results are far harder to cope with than a clean crash <abbr title="[p. 345]">[i]</abbr>.

**Wire a few of those machines together with a network, and that comfort evaporates.**

Now some parts of the system can be broken while others keep running, and **you often cannot tell which**. DDIA calls this a **partial failure**, and it is nondeterministic. The same multi-node operation may work now and fail a moment later, and you may never learn whether it succeeded <abbr title="[p. 346]">[i]</abbr>. *"The fact that such partial failures can occur is the defining characteristic of distributed systems."* <abbr title="[p. 388]">[i]</abbr>

**That single fact reshapes everything that follows.**

- You can't trust silence from a node.
- You can't trust which of two events on different machines came first.
- You can't assume that a thread that checked its watch a moment ago still holds a valid lease.

This is the humility lesson. It covers *why* the network lies, *why* clocks lie, and the one mechanism (fencing tokens) that lets you build something correct anyway. Get it wrong, and you get the split-brain corruption bugs that haunt half the case studies in this book.

---

## 💡 Intuition first

Three things conspire against you. It helps to name them in plain language before any formalism.

**The network can lose or delay anything, silently.** You send a request and wait for a reply. Any of these might have happened <abbr title="[pp. 347–348]">[i]</abbr>:

1. The request was lost.
2. The request is stuck in a queue.
3. It reached a node that has died.
4. It reached a node that is merely frozen.
5. The reply was lost.
6. The reply is just slow.

From where you sit, **all six look identical**: no response yet <abbr title="[p. 348]">[i]</abbr>. No packet ever arrives to say *"your earlier packet definitely died."*

**Every machine keeps its own time, and every clock is a little wrong.** Each node has a cheap quartz oscillator that drifts. NTP (the Network Time Protocol) nudges it toward the truth now and then, over the same unreliable network <abbr title="[p. 358]">[i]</abbr>. So *"now"* on machine A and *"now"* on machine B disagree, usually by a little and occasionally by a lot. Neither knows by how much. It's like asking people in a room for the time: you get several answers, all given with confidence.

**A process can freeze at any instant, for a long time, without noticing.** The cause might be a garbage-collection pause, a hypervisor suspending your VM to move it, or the OS paging your memory to disk. Any of these can stop your thread in the middle of a function for hundreds of milliseconds or, historically, minutes <abbr title="[pp. 367–369]">[i]</abbr>.

During that freeze, the rest of the world moves on. It may decide you are dead, elect a replacement, and hand your job to someone else. You won't find out until you wake up and, perhaps, do something catastrophic. Imagine dozing off in a meeting and waking up to approve a plan the group dropped ten minutes ago.

If you remember one thing, make it this: **the network lies, clocks lie, and your own process can black out.** Everything else is engineering around those three truths.

---

## ⚙️ How it works

### 📡 The network: no response means *nothing*

Datacenter and internet networks are **asynchronous packet networks**. You send a packet, and the network makes no promise about when, or whether, it arrives <abbr title="[p. 347]">[i]</abbr>.

The usual defense is a **timeout**: wait for some interval, then give up and assume the worst. But a timeout does not tell you the node is dead. You still don't know whether it received your request. The request may be sitting in a queue and get processed later, long after you moved on <abbr title="[p. 348]">[i]</abbr>.

**This happens in practice.**

- **Faults are common**, even inside one company's datacenter. One medium-sized study found roughly **12 network faults per month**. Half cut off a single machine, and half cut off an entire rack <abbr title="[p. 350]">[i]</abbr>.
- **Redundant switches help less than you'd hope.** They don't guard against the human misconfiguration behind many outages <abbr title="[p. 350]">[i]</abbr>.
- **Delays get wild.** Across cloud regions, round-trip times of **up to several minutes** appear at high percentiles. Even inside one datacenter, a packet can be delayed **more than a minute** during a topology reconfiguration <abbr title="[p. 350]">[i]</abbr>.

So assume any message can be delayed by any amount.

**Doesn't TCP fix this?**

TCP is *"reliable"* in the sense that it resends dropped packets, puts them back in order, and checks for corruption <abbr title="[pp. 348–349]">[i]</abbr>. But it sits *on top of* an unreliable network and doesn't remove the problem <abbr title="[p. 349]">[i]</abbr>.

When an acknowledgment (ACK) goes missing, TCP assumes loss, but it can't tell whether your packet or the ACK was lost. It can't guarantee that a resend gets through. Eventually it gives up and hands your app an error.

Worse, an ACK only means the remote *kernel* received the bytes. The application may have crashed before processing them. **A definitive *"yes, I did it"* requires a positive response from the application itself**, not from TCP <abbr title="[p. 349]">[i]</abbr>.

Here is what that ambiguity looks like when you send one request:

```mermaid
flowchart TD
    C[Client sends request<br/>waits for reply] --> Q{No reply arrives<br/>before timeout}
    Q --> A[Request was lost in transit]
    Q --> B[Request queued, node still processing]
    Q --> D[Node crashed before replying]
    Q --> E[Node frozen in a GC pause]
    Q --> F[Reply was lost on the way back]
    A --> Z[From the client:<br/>ALL of these look identical]
    B --> Z
    D --> Z
    E --> Z
    F --> Z
    class C client
    class Q async
    class Z data
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
```

### ⌛ Why there is no good timeout value

Suppose networks had a maximum packet delay `d`, and servers had a maximum handling time `r`. Every successful request would return within **`2d + r`**, and you could set your timeout just above that <abbr title="[pp. 352–353]">[i]</abbr>. Real asynchronous networks have neither limit, so the formula doesn't hold. You end up tuning a timeout by feel, and every choice hurts:

- **Too short**, and you declare a merely slow node dead. An action already in progress, like sending an email or writing a row, may then happen twice when a replacement takes over <abbr title="[p. 352]">[i]</abbr>. Declaring a node dead also shifts its load onto others. Under high load, that can trigger a **cascading failure**, where every node declares every other node dead and the whole system stops <abbr title="[p. 352]">[i]</abbr>.
- **Too long**, and you wait ages before reacting to a node that really is dead, which hurts availability.

Most of the variation comes from **queueing**: at congested switches, at busy destination CPUs, in the sender's own TCP rate-limiter, and from noisy neighbors in a shared cloud <abbr title="[pp. 353–355]">[i]</abbr>.

So the practical answer is to *measure*, not guess. Track the distribution of round-trip times and adapt. Production systems use accrual failure detectors, such as the **Phi Accrual** detector in Cassandra and Akka. They output a level of suspicion based on observed jitter, rather than a hard yes or no <abbr title="[p. 355]">[i]</abbr>.

### 🕰️ Clocks: which one, for which job

Every modern machine actually has *two* clocks, and confusing them is a classic bug <abbr title="[p. 359]">[i]</abbr>.

**A time-of-day clock** (`CLOCK_REALTIME`, `System.currentTimeMillis`) is the clock on the wall. It tells you the calendar date and time. NTP keeps it in sync, so a timestamp means roughly the same thing on every machine. But it can **jump backward** when NTP yanks it into line, and it can jump for a leap second or for daylight saving time. That makes it useless for measuring how much time has passed <abbr title="[p. 359]">[i]</abbr>.

**A monotonic clock** (`CLOCK_MONOTONIC`, `System.nanoTime`) is a stopwatch. It only ever moves forward. Its absolute value is meaningless (nanoseconds since some arbitrary point), so comparing readings *across* machines is nonsense. For measuring a duration on one machine, it's exactly right <abbr title="[pp. 359–360]">[i]</abbr>.

```mermaid
flowchart TD
    Q{What do you need<br/>the clock for?}
    Q -->|measure a duration:<br/>timeout, latency, QPS| M[Monotonic clock<br/>CLOCK_MONOTONIC / nanoTime]
    Q -->|record a point in time:<br/>log ts, cache expiry| W[Time-of-day clock<br/>CLOCK_REALTIME / currentTimeMillis]
    M --> MC[Only moves forward.<br/>Value meaningless across nodes.<br/>Safe for elapsed time.]
    W --> WC[NTP-synced, roughly comparable.<br/>Can jump back / leap / DST.<br/>NEVER order cross-node events by it.]
    class M,MC svc
    class W,WC data
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
```

The rule: **durations → monotonic clock; points in time → time-of-day clock; ordering events across nodes → neither.**

### 🎣 Why wall-clock ordering is a trap

It is tempting to order writes across nodes by comparing their time-of-day timestamps. That's Last-Write-Wins (LWW). It is also silently wrong, for reasons that add up <abbr title="[pp. 360–361, 364–365]">[i]</abbr>:

- Quartz clocks drift. Google assumes up to **200 ppm** (parts per million).
- NTP over the internet manages a **minimum error around 35 ms** and can spike to a full second.
- The reading you get looks like an exact point, but it should be a range.

With multi-leader replication and LWW, a write that causally comes *later* can carry a *smaller* timestamp and get dropped. You silently lose data, even when the clock skew between nodes is under **3 ms** <abbr title="[pp. 362–363]">[i]</abbr>. NTP can't be made accurate enough to prevent this, because the network round-trip time it depends on limits its accuracy <abbr title="[p. 364]">[i]</abbr>.

The honest way to order events across nodes is **logical clocks**: counters that capture which event happened before which. We build them in [Linearizability & Ordering](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering).

**There is one honest exception.** Stop pretending a clock reading is a point, and treat it as a **confidence interval** `[earliest, latest]`. Google **Spanner's TrueTime** and Amazon **ClockBound** expose exactly that <abbr title="[p. 365]">[i]</abbr>.

Spanner orders transactions by waiting out the interval. If interval A ends before interval B begins, B definitely happened after A. To keep the wait short, it keeps the uncertainty tiny: a GPS receiver or atomic clock in each datacenter syncs to within **~7 ms**. Spanner then *deliberately waits the interval's width before committing*, so later readers never overlap it <abbr title="[p. 366]">[i]</abbr>.

The lesson isn't *"buy atomic clocks."* It's that being honest about uncertainty is what makes clock-based ordering safe. Most APIs (`clock_gettime`) never tell you whether your error is 5 ms or 5 years <abbr title="[p. 365]">[i]</abbr>.

### 🧊 Process pauses: "I checked 10 ms ago" means nothing

Suppose a node holds a **lease**. That's a lock with a time limit, which the node must renew before it expires. If the node dies, the lease runs out and someone else can take it. A naive check looks safe:

```
while (true) {
  request = getNextRequest();
  if (lease.isValid()) {   // checked... it's valid!
    process(request);      // ...so process it
  }
}
```

It has two bugs <abbr title="[p. 367]">[i]</abbr>:

- **It mixes clocks.** It compares an expiry time set on *another* machine against the *local* clock, so clock skew breaks it.
- **It assumes no time passes between two lines.** A process can pause **right there**, after `isValid()` returns true and before `process()` runs, for 15 seconds. During the pause, the lease expires and another node takes over. The paused thread wakes up and sails straight into `process()`, believing it still holds a lease it lost long ago <abbr title="[p. 367]">[i]</abbr>.

It's like checking that the crosswalk light is green, getting distracted for half a minute, and then stepping out without looking again.

**These pauses are not exotic.**

- Stop-the-world garbage collection could historically freeze a JVM for **several minutes**. Modern collectors usually keep it to a few ms, but the rare long pause is still there <abbr title="[pp. 367, 370]">[i]</abbr>.
- A hypervisor can suspend an entire VM for live migration, at any moment and for any length of time.
- The OS can page your memory to disk, so an innocent memory access waits on I/O.
- A context switch or a `SIGSTOP` can take you off the CPU <abbr title="[pp. 367–369]">[i]</abbr>.

The uncomfortable conclusion: **a node must assume it can be paused at any point, even mid-function, and resume without realizing time has passed** <abbr title="[p. 369]">[i]</abbr>. *"Checked 10 ms ago"* tells you nothing about now.

### 🎟️ The payoff: knowledge, truth, and lies

Given all that, a node can know *nothing* for certain about any other node. It can only guess from the messages it did or didn't receive <abbr title="[p. 371]">[i]</abbr>. Two defenses make this workable.

**The majority rules.**

A node can't trust its own judgment, because it may be the one that's cut off or paused. The system can't trust any single node either, because it may fail at any moment. So a **quorum**, a vote among nodes, makes the decisions, including *"is node X dead?"*

The usual quorum is an **absolute majority** (more than half). It's safe, because two conflicting majorities cannot exist at once. It also tolerates a minority of failures: 3 nodes tolerate 1 fault, and 5 tolerate 2 <abbr title="[pp. 372–373]">[i]</abbr>.

If a majority declares a node dead, it must step down. This is the seed of consensus, developed in [Consensus & Coordination](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination).

**Fencing tokens.**

Leases enforce *"only one of some thing"*: one leader per shard, or one writer per file. But they have a hole. A paused **zombie** is a former leaseholder that hasn't learned it was replaced, and it can still issue a write. Even a *crashed* leader's delayed write can arrive minutes late, after someone else took over <abbr title="[pp. 373–374]">[i]</abbr>.

Shutting the zombie down doesn't help. (The technique is called STONITH, for *"shoot the other node in the head."*) It can't catch a request that is already delayed in the network, and by the time you detect the zombie, the damage may be done <abbr title="[pp. 374–375]">[i]</abbr>.

The robust fix works like this:

1. Each time the lock service grants the lease, it returns a **fencing token**: a number that increases on every grant.
2. Every write to storage must carry the client's current token.
3. **Storage rejects any write whose token is lower than one it has already accepted** <abbr title="[p. 375]">[i]</abbr>.

The zombie's stale token is smaller than the new leader's, so its write bounces off harmlessly. Hotels do the same with key cards. When a new guest checks in, their card carries a newer code, and the lock stops accepting the previous guest's card.

```mermaid
sequenceDiagram
    participant A as Client A (leader)
    participant L as Lock service
    participant S as Storage
    participant B as Client B
    A->>L: acquire lease
    L-->>A: granted, token = 33
    Note over A: long GC pause (15 s)...
    Note over L: lease 33 expires (A stops renewing)
    B->>L: acquire lease
    L-->>B: granted, token = 34
    B->>S: write(data, token = 34)
    S-->>B: OK (34 is highest seen)
    Note over A: ...A wakes, still believes it holds the lease
    A->>S: write(stale data, token = 33)
    S-->>A: REJECTED (33 < 34, already processed)
```

Half the case studies in this book quietly depend on this mechanism. Real systems already hand you the token <abbr title="[pp. 375–376]">[i]</abbr>:

- ZooKeeper's `zxid` or node `cversion`
- etcd's revision number
- Chubby's **sequencers**
- Kafka's **epoch numbers**
- in consensus algorithms, Raft's *term* or Paxos's *ballot*

Sometimes a separate lock service is overkill. Storage that supports a **conditional atomic write**, which succeeds only if nobody has modified the data since you read it, gives you the same protection. Examples are S3 conditional writes, Azure Blob conditional headers, and GCS preconditions <abbr title="[p. 376]">[i]</abbr>.

### 🎭 A note on Byzantine faults

Fencing tokens stop a node that errs *honestly*. It may be slow, silent, or out of date, but it tells the truth if it answers. They do not stop a node that **lies**: one that sends fake tokens, casts contradictory votes, or deliberately subverts the protocol.

That is a **Byzantine fault**. Tolerating it (the Byzantine Generals Problem) is expensive, because most Byzantine fault-tolerant (BFT) algorithms need a supermajority of more than **two-thirds** of nodes to be correct <abbr title="[pp. 377, 379]">[i]</abbr>.

For interview systems, you can almost always assume nodes are **unreliable but honest**, because they're your own machines in your own datacenter <abbr title="[pp. 378–379]">[i]</abbr>. Byzantine tolerance is for aerospace, where radiation flips bits, and for systems shared by parties who don't trust each other, like blockchains. Note it and move on.

---

## ⚖️ Trade-offs

| Decision | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Short failure-detection timeout | Fast reaction to dead nodes | False positives; double-executed actions; risk of cascading failure <abbr title="[p. 352]">[i]</abbr> | Low, predictable latency; spare capacity |
| Long failure-detection timeout | Few false positives | Slow reaction; users wait during real failures <abbr title="[p. 352]">[i]</abbr> | Latency is variable; false takeovers are costly |
| Monotonic clock | Correct durations; no cross-node sync needed | Meaningless as a wall-clock timestamp <abbr title="[pp. 359–360]">[i]</abbr> | Timeouts, latency, session length |
| Time-of-day clock | Human-meaningful timestamps | Jumps back/forward; unsafe for ordering <abbr title="[p. 359]">[i]</abbr> | Log dates, cache expiry, reminders |
| Lease alone | Simple mutual exclusion | Zombie/delayed-write split-brain <abbr title="[pp. 373–374]">[i]</abbr> | Only wasted work at stake, not corruption |
| Lease + fencing token | Zombie writes are rejected permanently | Storage must check tokens; token must be monotonic <abbr title="[p. 375]">[i]</abbr> | Correctness matters: one writer, one leader |
| STONITH (shoot the node) | Removes an obviously-bad node | Doesn't stop already-delayed requests; can go wrong <abbr title="[pp. 374–375]">[i]</abbr> | A crude backstop, never the sole defense |

---

## 🔢 Numbers that matter

Keep these in your head. They're the back-of-envelope figures that justify *"assume the network and clocks are hostile."* (For the estimation toolkit, see [Estimation & Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).)

| Figure | Value | Why it matters | Page |
| --- | --- | --- | --- |
| Network faults, medium datacenter | ~12 / month (½ one machine, ½ whole rack) | Faults are routine even in one company's DC | 350 |
| Cross-region round-trip, high percentile | up to several minutes | Any message can be delayed arbitrarily | 350 |
| Intra-DC packet delay during topology change | more than a minute | Even "local" delays can be enormous | 350 |
| Failure-detection bound (hypothetical) | `2d + r` | The timeout you'd love — but real networks have no `d` or `r` | 352–353 |
| Quartz clock drift (Google's assumption) | up to 200 ppm | ≈6 ms drift if resynced every 30 s; ≈17 s if resynced daily | 360 |
| NTP sync error over the internet | ~35 ms min, spikes to ~1 s | Bounded by network delay — can't be made tight | 361 |
| Clock skew that still loses an LWW write | < 3 ms | Even tiny skew silently drops data | 362–363 |
| Best internet clock accuracy | tens of ms, >100 ms under congestion | Microsecond timestamp digits are often meaningless | 364–365 |
| MiFID II clock-sync requirement | within 100 µs of UTC | What it costs to get *serious* accuracy (HFT) | 361 |
| Spanner per-DC clock sync | within ~7 ms | Small enough that TrueTime's commit-wait stays short | 366 |
| Historic stop-the-world GC pause | sometimes several minutes | Why "I checked the lease just now" is worthless | 367, 370 |
| Majority-quorum fault tolerance | 3 nodes → 1 fault; 5 → 2 | The safety of "more than half" | 372–373 |
| Byzantine fault tolerance | supermajority > 2/3 (4 nodes → 1) | Why BFT is expensive and usually skipped | 379 |

---

## 🏭 In production

**Leases and fencing.** **ZooKeeper, etcd, and Chubby** exist largely to hand out leases and increasing fencing tokens (`zxid`, revision numbers, sequencers). That way, elected leaders can't corrupt shared state when one pauses <abbr title="[pp. 375–376]">[i]</abbr>. **Kafka** attaches epoch numbers to partition leaders for the same reason <abbr title="[p. 375]">[i]</abbr>.

The pattern recurs across this book's case studies:

- The [Job Scheduler](/synapse/system-design-from-first-principles/case-studies/job-scheduler) leases each job to exactly one worker. Fencing stops a paused worker's late completion from running the job twice.
- [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster) holds seats under short-lived locks that a zombie must not re-grant.
- [Uber](/synapse/system-design-from-first-principles/case-studies/uber) relies on leader ownership for dispatch regions.

**Clocks.** Teams take two opposite bets:

- **Cassandra and ScyllaDB** default to LWW with client clocks, and they inherit the silent data loss described above. That operational trap pushes careful teams toward version vectors <abbr title="[pp. 363–364]">[i]</abbr>.
- **Spanner** and **YugabyteDB** invest in tight clock sync (GPS/atomic clocks, or AWS ClockBound) and use the confidence interval to get global ordering <abbr title="[p. 366]">[i]</abbr>.

If your software *requires* synchronized clocks, you must **monitor clock offsets across all machines and eject any node that drifts too far**. A bad clock fails silently. It causes subtle data loss instead of a loud crash <abbr title="[p. 362]">[i]</abbr>.

**Failure detection.** **Cassandra and Akka** ship the Phi Accrual detector precisely because a single hard timeout is too brittle against real-world jitter <abbr title="[p. 355]">[i]</abbr>.

**Proving it works.** Teams test that these designs survive failure with **fault injection** <abbr title="[pp. 385–387]">[i]</abbr>:

- Netflix's Chaos Monkey (chaos engineering);
- Jepsen, for testing distributed databases;
- deterministic simulation testing at FoundationDB and TigerBeetle, which replaces the clock and network with simulated ones so that a failing run can be replayed exactly.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Two traps that fail candidates.**

- **A timeout does not mean the node is dead.** It means *no response yet*. The request may still be queued and land later, so any takeover must be safe even if the original also completes <abbr title="[p. 348]">[i]</abbr>.
- **Never order events across nodes by wall-clock timestamps.** Clock skew under 3 ms already silently drops LWW writes <abbr title="[pp. 362–363]">[i]</abbr>. Reach for logical clocks or a confidence-interval clock, never a bare `currentTimeMillis` comparison.

</div>

- **"Just use a distributed lock."** The senior follow-up is always: *what happens when the lock holder pauses?* If your answer isn't *"fencing tokens,"* you've shipped a split-brain corruption bug <abbr title="[pp. 373–375]">[i]</abbr>.
- **Trusting a delivery ACK.** TCP delivery means the kernel got the bytes, not that the app processed them. Reconnecting and resending can also duplicate data. Real confirmation needs an application-level response and idempotency <abbr title="[pp. 349]">[i]</abbr>.
- **Using the time-of-day clock for timeouts.** It can jump backward and make a duration negative. Use the monotonic clock <abbr title="[p. 359]">[i]</abbr>.
- **Assuming redundant hardware removes faults.** It does nothing about human misconfiguration, a leading cause of outages <abbr title="[p. 350]">[i]</abbr>.
- **Reaching for Byzantine fault tolerance.** In a normal datacenter, your nodes are honest. The >2/3 supermajority that BFT needs is almost never worth the cost. Say so and move on <abbr title="[pp. 378–379]">[i]</abbr>.

---

## ✅ Check yourself

```quiz
{"prompt": "A node holds a lease and its code runs: if (lease.isValid()) process(request). Between isValid() returning true and process() running, the JVM undergoes a 15-second stop-the-world GC pause, during which the lease expires and another node acquires it. What happens?", "options": ["Nothing bad — isValid() was checked, so the lease is guaranteed valid when process() runs", "The paused node resumes and runs process() believing it still holds the lease, risking split-brain corruption", "The GC pause automatically renews the lease, so ownership is preserved", "The OS aborts process() because the lease object is stale"], "answer": "The paused node resumes and runs process() believing it still holds the lease, risking split-brain corruption"}
```

```quiz
{"prompt": "You send a request to a remote node and no response arrives before your timeout. Which conclusion is justified?", "options": ["The remote node has definitely crashed", "The remote node definitely never received the request", "You cannot distinguish a lost request, a dead node, a frozen node, or a lost response — only that no response has arrived yet", "The request was definitely processed but the reply was lost"], "answer": "You cannot distinguish a lost request, a dead node, a frozen node, or a lost response — only that no response has arrived yet"}
```

```quiz
{"prompt": "Which mechanism actually prevents a paused zombie leaseholder's stale write from corrupting shared storage?", "options": ["STONITH — forcibly shutting the zombie node down", "A monotonically increasing fencing token that storage checks, rejecting any write with a token lower than one already accepted", "Setting a shorter lease timeout so the pause can't outlast it", "Synchronizing all clocks with NTP so the zombie knows its lease expired"], "answer": "A monotonically increasing fencing token that storage checks, rejecting any write with a token lower than one already accepted"}
```

```quiz
{"prompt": "Two datacenters run multi-leader replication with Last-Write-Wins resolution using each node's time-of-day clock. Clock skew between them is well under 3 ms. What is the risk?", "options": ["None — sub-3ms skew is far too small to affect ordering", "A causally later write can carry a smaller timestamp than an earlier one and be silently discarded, losing data", "The clocks will refuse to accept writes until they resync", "Writes will be duplicated rather than lost"], "answer": "A causally later write can carry a smaller timestamp than an earlier one and be silently discarded, losing data"}
```

<details>
<summary>Why is a monotonic clock the right choice for a timeout, but the wrong choice for a log timestamp?</summary>

**For a timeout,** you need a duration. A monotonic clock only ever moves forward and never jumps, so the time between two of its readings is always sane.

**For a log timestamp,** you need a point in time that people can read and that you can compare across machines, like "this event happened at 14:32 UTC." A monotonic clock can't express that. Its absolute value is meaningless (e.g. nanoseconds since boot), and you can't compare it across machines. That's the time-of-day clock's job. You accept that it may occasionally jump backward when NTP corrects it <abbr title="[pp. 359–360]">[i]</abbr>.

</details>

<details>
<summary>Your teammate proposes STONITH ("shoot the other node in the head") to handle a suspected zombie leader instead of fencing tokens. Give the two-sentence rebuttal.</summary>

STONITH can't protect against a request that was *already* delayed in the network before you shut the node down; that write can still land after the new leader took over and corrupt state <abbr title="[pp. 374–375]">[i]</abbr>. Fencing tokens are strictly better, because the storage layer rejects the stale write permanently, whether or not the zombie is still running, with no risky remote power-off.

</details>

<details>
<summary>Why can't you just tighten NTP synchronization enough to make wall-clock event ordering safe across nodes?</summary>

The network round-trip time that NTP relies on limits its accuracy. The best you get over the internet is tens of milliseconds, spiking past 100 ms under congestion <abbr title="[pp. 364–365]">[i]</abbr>. To order events safely, you'd need clock error far *below* the network delay between the events, and NTP can't get there over that same network.

You have two honest alternatives <abbr title="[pp. 364–366]">[i]</abbr>:

- logical clocks, which capture ordering without measuring time;
- a confidence-interval clock like TrueTime, which waits out its own uncertainty.

</details>

---

## 🔬 PoC — Proof of concepts

Why *"just use a timestamp"* is a trap, and what production systems do instead:

- [The trouble with timestamps](https://aphyr.com/posts/299-the-trouble-with-timestamps) — Kyle
  Kingsbury on how last-write-wins silently loses data when a wall clock steps backward; the concrete
  version of this lesson's warning.
- [Spanner & TrueTime](https://research.google/pubs/spanner-googles-globally-distributed-database-2/)
  — Google's answer: don't pretend the clock is exact, expose its *uncertainty* and wait it out.
- [AWS ClockBound](https://github.com/aws/clock-bound) — the same idea as an open-source daemon:
  a bounded clock-error interval you can query, so ordering decisions are made with the error, not
  despite it.

---

## 📚 Sources

- DDIA2 ch. 9 pp. 345–347 (faults & partial failure; reliable systems from unreliable components)
- DDIA2 ch. 9 pp. 347–352 (unreliable networks; six failure modes; TCP's limits; network faults in practice; fault detection)
- DDIA2 ch. 9 pp. 352–355 (timeouts; the `2d + r` bound; queueing; Phi Accrual)
- DDIA2 ch. 9 pp. 358–360 (unreliable clocks; monotonic vs time-of-day)
- DDIA2 ch. 9 pp. 360–366 (clock drift 200 ppm; NTP ~35 ms error; MiFID II 100 µs; confidence intervals; Spanner TrueTime ~7 ms)
- DDIA2 ch. 9 pp. 362–364 (why wall-clock ordering loses writes; logical clocks)
- DDIA2 ch. 9 pp. 366–370 (process pauses; the buggy lease loop; GC pauses)
- DDIA2 ch. 9 pp. 371–377 (majority quorums; leases; zombies; STONITH; fencing tokens)
- DDIA2 ch. 9 pp. 377–379 (Byzantine faults; unreliable-but-honest assumption)
- DDIA2 ch. 9 pp. 385–387 (fault injection; Chaos Monkey; Jepsen; deterministic simulation testing)
