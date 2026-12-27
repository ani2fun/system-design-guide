---
title: "Dealing with Contention"
summary: "How to coordinate many actors competing for one scarce resource without double-booking — optimistic, pessimistic, and serialize-or-partition."
essential: true
---

# 🥊 Dealing with Contention

> **Prerequisites:** [Transactions & Isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation), [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) | **You'll be able to:** choose optimistic vs. pessimistic vs. serialize by conflict rate and cost-of-mistake, and demand a fencing token for any distributed lock.

---

## 🤷 Why Bother?

There is one aisle seat left for Friday's show. At 7:00:00.000 pm, four hundred people are staring at it, and two of them tap **Buy** in the same tenth of a second.

1. Both requests read the database and see `seats_available = 1`.
2. Both conclude *"yes, there's a seat."*
3. Both write `seats_available = 0` and insert a ticket.

The counter ends at 0, which looks correct. But two tickets now exist for one seat, and somebody is going to fly across the country and be turned away at the door.

This is the **lost update** problem, and it sits at the heart of a whole class of system-design questions. It shows up wherever many actors compete for one scarce thing:

- the last item in inventory
- a unique username
- a bank balance that must not go negative
- a global counter
- one ride offered to one driver

The naive cycle is *read the value, decide based on it, write a new value*. It's unsafe the instant two of them overlap. The second writer decided based on a fact (the seat is free) that stopped being true when the first writer committed <abbr title="[DDIA2 p. 299]">[i]</abbr>.

**The trap is that the code looks obviously correct.**

`if (seatsAvailable > 0) { book(); }` reads like airtight logic, and it is, for one actor at a time. Contention is the study of what happens when that assumption breaks. The toolkit for handling it is surprisingly small. It turns "when two people grab the last item, one of them loses *safely*" from a hope into a guarantee.

---

## 💡 Intuition first

Without the jargon, there are only three things you can do when two actors reach for one resource.

**Detect and retry.** Let both actors proceed as if they were alone. When each one writes, it checks whether the world still matches what it assumed. If so, it commits. If someone got there first, the loser notices, throws its work away, and tries again from the fresh state.

This is **optimistic** concurrency control. You bet that conflicts are rare, and you pay only when the bet is wrong. It's the CAS (compare-and-set) idea you met in [Transactions & Isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation).

**Block.** Make the actors take turns, like people using a single restroom key. Before anyone touches the resource, they must grab a lock. Whoever gets it goes first, and everyone else waits until it's released. Nobody works from stale data, because nobody can read and write at the same time as someone else.

This is **pessimistic** concurrency control. You assume a conflict is coming and pay the coordination cost up front, every time, even when you're alone.

**Remove the concurrency.** Change the shape of the problem so the contention can't happen. You can send every competing operation through a single point that handles them one at a time, such as a queue or a single-writer thread. Or you can split the one hot resource into many cooler ones, so the crowd spreads out. With only one writer, or with no two writers on the same piece, there's nothing to coordinate.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The whole lesson in one sentence.** You either **detect and retry** (optimistic), **block** (pessimistic), or **remove the concurrency** (serialize or partition). Two numbers decide which: how often conflicts actually happen, and how expensive a single mistake is.

</div>

The rest of the lesson makes these three ideas precise, then adds the hazards that appear once the resource and the actors live on different machines.

---

## ⚙️ How it works

### 🍀 Optimistic concurrency control (compare-and-set)

The mechanism is a version check. Add a `version` column to the row (a timestamp or the value itself also works). Then:

1. Read the row *and its version*.
2. Do your thinking.
3. Write with a condition: `UPDATE seats SET available = 0, version = 8 WHERE id = 42 AND version = 7`.
4. Look at how many rows the database says it changed.

If it changed one, you won. The version was still 7, so nobody slipped in between your read and your write. If it changed *zero*, someone else committed first and bumped the version to 8, so your `WHERE` matched nothing. You didn't corrupt anything. You failed cleanly, and now you re-read the fresh row and decide again.

```mermaid
sequenceDiagram
    participant W1 as Writer 1
    participant DB as Seat row (version v)
    participant W2 as Writer 2
    W1->>DB: read seats=1, version=7
    W2->>DB: read seats=1, version=7
    W1->>DB: UPDATE SET seats=0, version=8 WHERE version=7
    DB-->>W1: 1 row changed — commit
    W2->>DB: UPDATE SET seats=0, version=8 WHERE version=7
    DB-->>W2: 0 rows changed — conflict
    Note over W2: CAS failed, re-read and retry
    W2->>DB: read seats=0, version=8
    Note over W2: seat already gone — W2 loses safely
```

This is the CPU's compare-and-swap instruction, lifted up to the database <abbr title="[DDIA2 p. 302]">[i]</abbr>. It works like editing a shared document that says, "this changed since you opened it; please reload."

**Who pays.** Nobody waits for a lock while thinking. Only the loser pays, and only when there's an actual conflict. So optimistic control is superb when conflicts are *rare* and terrible when they're common. Every retry is wasted work, and under heavy contention, the retries pile onto a system that is already saturated. DDIA calls out that failure mode for optimistic schemes <abbr title="[DDIA2 p. 318]">[i]</abbr>.

**You sometimes get this for free.** `PostgreSQL`'s repeatable read and `SQL Server`'s snapshot isolation *automatically detect* lost updates and abort the loser, so you don't even need the `WHERE version =` clause. MySQL/InnoDB's repeatable read does *not* detect them, so there you must be explicit <abbr title="[DDIA2 p. 301]">[i]</abbr>. `DynamoDB` offers CAS directly in its API as conditional writes (`ConditionExpression`).

### 🔐 Pessimistic locking (SELECT … FOR UPDATE)

**When you'd rather not gamble, you lock.**

`SELECT ... FOR UPDATE` tells the database: *"I'm about to modify these rows. Give me an exclusive lock on them now."* Any other transaction that tries to `FOR UPDATE` the same rows blocks until you commit or roll back. The second actor doesn't act on stale data and doesn't retry. It waits its turn, then sees the world the first actor left behind.

```mermaid
sequenceDiagram
    participant W1 as Writer 1
    participant DB as Seat row
    participant W2 as Writer 2
    W1->>DB: SELECT ... FOR UPDATE
    DB-->>W1: row locked, seats=1
    W2->>DB: SELECT ... FOR UPDATE
    Note over W2,DB: blocks — waits for W1
    W1->>DB: UPDATE seats=0
    W1->>DB: COMMIT — releases lock
    DB-->>W2: lock granted, seats=0
    Note over W2: sees seats=0 — W2 loses safely
```

Two-phase locking (2PL) uses the same idea to give you serializable isolation. A writer needs exclusive access, so any transaction that might race has to wait <abbr title="[DDIA2 p. 313–314]">[i]</abbr>. Locking always prevents the lost update. Reach for it when the decision *can't* be expressed as a single conditional write, such as checking whether a game move is legal or enforcing a rule across several rows.

**The price is throughput.** Only one transaction at a time can work on the contended rows, and tail latency gets spiky under load. You also invite **deadlocks**: A locks row 1 and waits for row 2, while B locks row 2 and waits for row 1. Databases detect a deadlock and abort one victim, which you must retry. So even pessimistic locking needs a retry loop at the edges <abbr title="[DDIA2 p. 300, 315]">[i]</abbr>.

### ⚛️ Atomic single-operation primitives

Often you don't need a general read-modify-write cycle at all. You need one specific change made atomically, and the store already knows how to do it in a single step.

`UPDATE counters SET value = value + 1` leaves no gap for your application to race in. The database does the read, the add, and the write as one locked operation on the row <abbr title="[DDIA2 p. 299–300]">[i]</abbr>. Redis `INCR`, DynamoDB atomic counters, and conditional writes all make the same move: **push the contention down into the store**. There, a single node resolves it far more cheaply than an application-level transaction could.

When your operation fits this form, it's almost always the best answer. It removes the race by removing the gap between read and write.

### 🎟️ Distributed locks, TTLs, and why you need a fencing token

**Everything above assumed one database, with one lock manager deciding.**

Sometimes the resource you're coordinating lives *outside* a single transactional store. You want one worker per file, a single leader, or mutual exclusion across services. Then you reach for a **distributed lock**: a key in Redis, or a lease in ZooKeeper or etcd, that says *"I hold this."*

The holder might crash and never release the lock. So every distributed lock carries a **TTL** (time to live), which makes it a lease. If you don't renew it in time, it expires, and someone else can take it.

**Here is the trap that separates a junior answer from a senior one.**

A lease can expire *while its holder is still running but frozen*. A long garbage-collection pause, a suspended virtual machine, or a scheduler stall can freeze a process for tens of seconds <abbr title="[DDIA2 p. 367]">[i]</abbr>. The holder doesn't know any time passed. So:

1. It wakes up, still believing it owns the lock, and does its write.
2. Meanwhile, another client has acquired the expired lease and done *its* write.
3. You now have two *"owners"* of one resource. This is **split brain**, and it corrupts data.

DDIA's Figure 9-4 shows a real HBase bug of exactly this shape <abbr title="[DDIA2 p. 373–374]">[i]</abbr>. You don't even need a pause. A write request can sit *delayed in the network* past the lease timeout and land after someone else took over <abbr title="[DDIA2 p. 374]">[i]</abbr>.

Shutting down the old holder (the *"zombie"*) doesn't save you. By the time you detect it, the damage is done, and you can't recall a request already on its way <abbr title="[DDIA2 p. 374–375]">[i]</abbr>.

**The robust fix is a fencing token.** The lock service returns a number that increases with every grant. Every write to the protected storage must carry the writer's token. The storage remembers the highest token it has accepted and **rejects any write carrying a lower one** <abbr title="[DDIA2 p. 375]">[i]</abbr>.

```mermaid
sequenceDiagram
    participant C1 as Client 1
    participant L as Lock service
    participant S as Storage
    participant C2 as Client 2
    C1->>L: acquire lock
    L-->>C1: granted, token=33
    Note over C1: long GC pause — lease expires
    C2->>L: acquire lock
    L-->>C2: granted, token=34
    C2->>S: write (fencing token=34)
    S-->>C2: OK — high-water mark = 34
    Note over C1: resumes, still believes it holds the lock
    C1->>S: write (fencing token=33)
    S-->>C1: REJECTED — 33 < 34
```

The zombie's token (33) is now permanently below the highest one seen (34), so its write is refused no matter how confused it is. It's like a hotel key card: when the next guest checks in, the door stops accepting the old card, even if the previous guest still has it.

This resembles optimistic CAS, because both reject a write based on an outdated view. The difference is that a fencing rejection is *permanent*, since that token can never become valid again <abbr title="[DDIA2 p. 375–376]">[i]</abbr>.

Real systems already hand you these tokens: ZooKeeper's `zxid`, etcd's revision number, Chubby's sequencers, Kafka's epoch numbers, and the term or ballot numbers inside Raft and Paxos <abbr title="[DDIA2 p. 375]">[i]</abbr>.

### 🚶 Serialize through a single writer, or partition the resource

**The last family removes concurrency instead of coordinating it.**

**Serialize.** Send every competing operation through one point that processes them in order, such as a queue with a single consumer. Some databases go further and run all transactions one at a time on a single thread. That gives them serializability *by definition*, with no lock manager at all <abbr title="[DDIA2 p. 309]">[i]</abbr>. There's no race, because there's no concurrency. The cost is that one processor caps your throughput, and one slow operation holds up everyone behind it.

**Partition.** Split the one hot resource into many. A global *"likes"* counter hammered by 100,000 writes/s becomes 100 sub-counters taking ~1,000 writes/s each, which you sum on read. The crowd fighting over one row now spreads across a hundred, and contention on each one drops by 100×.

This hot-key split is how you scale a contended counter (see [Scaling Writes](/synapse/system-design-from-first-principles/patterns/scaling-writes) for the full treatment). It works because addition is commutative: the order in which you increment the sub-counters doesn't change the sum <abbr title="[DDIA2 p. 302]">[i]</abbr>.

---

## ⚖️ Trade-offs

Line up the three strategies against the two numbers that decide everything: how often conflicts happen, and how much a mistake costs.

| Strategy | Best when conflict rate is… | Throughput | Safety | Use when |
| --- | --- | --- | --- | --- |
| **Optimistic (CAS / version check)** | **Low** — most writes don't collide | High — no locks, no waiting; losers pay only on conflict | Safe if you actually check on write; degrades to retry storms under high conflict | Conflicts are rare and retrying is cheap: profile edits, low-contention inventory, most CRUD |
| **Pessimistic (FOR UPDATE / locks)** | **High** — collisions are the norm | Lower — serializes the contended rows; risks deadlock & tail-latency spikes | Unconditionally safe; no wasted work under contention | Conflicts are frequent, or the decision can't be a single conditional write; a mistake is costly (money, seats) |
| **Serialize / partition** | **Any** — you engineered it away | Serialize: capped at one processor. Partition: scales with shard count | Safe by construction — no two writers touch the same thing | The resource is a bottleneck by nature (hot counter → partition) or correctness demands one-at-a-time (single-writer ledger) |

**Optimistic and pessimistic are mirror images across the conflict rate.** Optimistic wins when you have spare capacity and low contention. Pessimistic wins under high contention, because it doesn't waste work on doomed retries. That matches DDIA's verdict on serializable snapshot isolation (SSI, which is optimistic) versus 2PL <abbr title="[DDIA2 p. 318]">[i]</abbr>.

When neither fits comfortably, change the problem. Serialize if correctness demands strict order. Partition if the resource is simply too hot for one row.

---

## 🔢 Numbers that matter

- **Shrink the contention window instead of coordinating harder.** A ticketing design shouldn't hold a database lock for the ~5 minutes a user spends typing card details. It *reserves* the seat with a write that takes milliseconds, then runs the slow purchase against that reservation. Contention that would have lasted minutes now lasts milliseconds. No other move in this toolkit gives you more.
- **A ride-hailing driver offer lasts ~10 seconds** before the ride goes to someone else (this book's [Uber](/synapse/system-design-from-first-principles/case-studies/uber) design). That's a lease TTL tuned to *"how long will a driver realistically take to tap accept?"*
- **Hot-counter split math:** 100,000 writes/s on one key ÷ 100 sub-keys ≈ 1,000 writes/s per key, back under a single row's comfortable ceiling. See [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).
- **Serial execution is limited to one core.** One thread running transactions in order can't exceed one CPU core's throughput. To go faster, you shard, and each shard runs its own serial loop. Cross-shard transactions then collapse to *~1,000 writes/s* in VoltDB's measurements <abbr title="[DDIA2 p. 312–313]">[i]</abbr>.
- **Realistic pauses are long.** Stop-the-world garbage-collection pauses have historically reached *several minutes*, and network delays of *over a minute* occur in real datacenters. So *"the lease hasn't expired yet"* is never a safe assumption without fencing <abbr title="[DDIA2 p. 367, 350]">[i]</abbr>.

---

## 🏭 In production

Real systems mix these tools rather than picking one.

- **Ticketing systems like Ticketmaster** suit the reserve-then-buy window above, backed by a short-lived lock or status flag on the seat row. It's pessimistic for the instant of the reservation, then based on expiry during checkout. See [Design Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster).
- **Payment systems** lean on idempotency keys and conditional writes, so a retried charge doesn't bill twice. The network duplicates and ambiguous timeouts from [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time) make retries unavoidable. See [Idempotency & Exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once).
- **Rate limiters** are the atomic-primitive story. Every counted request is an atomic `INCR` inside Redis (or a Lua script for token-bucket math). The contention moves into the store, so no two app servers ever race on the count. See [Design a Rate Limiter](/synapse/system-design-from-first-principles/case-studies/rate-limiter).
- **Driver dispatch at a company like Uber** is the lease story: offer the ride, hold it with a TTL, and reassign it if the driver doesn't accept in time. See [Design Uber](/synapse/system-design-from-first-principles/case-studies/uber).

**Sometimes the best answer is a database that already coordinates.** **NewSQL** systems (Spanner, CockroachDB, TiDB, FoundationDB) offer ACID transactions across shards <abbr title="[DDIA2 p. 333]">[i]</abbr>. They choose different sides of this lesson, and different strengths. CockroachDB and FoundationDB use optimistic SSI to reach full serializability <abbr title="[DDIA2 p. 317]">[i]</abbr>, while TiDB's highest level is snapshot isolation <abbr title="[DDIA2 p. 294]">[i]</abbr>. On a single node, MySQL/InnoDB and SQL Server get serializability from pessimistic 2PL.

When you genuinely need a lock outside a transactional store, the production-grade answer is ZooKeeper or etcd, because they hand you an increasing `zxid` or revision to fence with. If correctness depends on the lock, a Redis `SETNX` lock without fencing is a liability, not a solution.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **A Redis lock without a fencing token is not safe. Say so before the interviewer asks.**

"I'll use a Redis distributed lock" is an incomplete answer. The lease can expire during a garbage-collection pause, or the holder's write can be delayed in the network. A second client will already be writing when the zombie wakes up. Without an increasing token that the *storage* checks, you get split brain and corrupted data. The correct sentence is: "a distributed lock **with a fencing token** that the storage enforces."

**Optimistic concurrency has its own trap: under high contention, it becomes a retry storm.** Every conflict is wasted work, and the retries load a system that is already saturated. Above a certain conflict rate, switch to pessimistic locking or partition the resource.

</div>

Three more trip people up:

- **"The counter is correct, so we're fine."** The double-booking bug leaves `seats = 0`, which *looks* right. The corruption is in the duplicate tickets, not the counter. Reason about the invariant (*"one ticket per seat"*), not the number.
- **Optimistic detection isn't uniform across databases.** PostgreSQL's repeatable read and SQL Server's snapshot isolation detect lost updates automatically; **MySQL/InnoDB's repeatable read does not** <abbr title="[DDIA2 p. 301]">[i]</abbr>. If you're relying on the database to catch the conflict, know which database, or write the `WHERE version =` check yourself.
- **Write skew slips past most of this.** Two on-call doctors each check that *"someone else is on call,"* and each goes off call. Both transactions read the *same* rows but write *different* ones, so CAS and ordinary per-row write locks see no conflict. You need true serializable isolation, or `SELECT ... FOR UPDATE` on the rows you *read* <abbr title="[DDIA2 p. 303–304]">[i]</abbr>. Interviewers love this one, because it defeats the reflexive *"just add a version column."*

---

## ✅ Check yourself

```quiz
{"prompt": "Ten thousand users hammer a single 'like' button per second, and an occasional lost like is tolerable, but you must not fall over. Which approach fits best?", "options": ["Pessimistic SELECT ... FOR UPDATE on the like counter row", "Optimistic version-check with retry on the single counter row", "Partition the counter into many sub-counters and sum on read", "A distributed Redis lock around each increment"], "answer": "Partition the counter into many sub-counters and sum on read"}
```

```quiz
{"prompt": "Conflicts on a resource are rare (well under 1% of writes collide) and retrying a failed write is cheap. Which concurrency-control style is the better default?", "options": ["Pessimistic locking, because it is unconditionally safe", "Optimistic (compare-and-set), because you only pay a cost on the rare conflict", "Serial execution on a single thread", "Two-phase commit across the writers"], "answer": "Optimistic (compare-and-set), because you only pay a cost on the rare conflict"}
```

```quiz
{"prompt": "Why does a distributed lock with a TTL still need a fencing token to be safe?", "options": ["Because TTLs are always set too short in practice", "Because the lock holder can freeze (GC pause) or have its write delayed past the lease, so a second holder writes concurrently — a token lets storage reject the stale writer", "Because Redis is not durable", "Because fencing tokens make the lock faster to acquire"], "answer": "Because the lock holder can freeze (GC pause) or have its write delayed past the lease, so a second holder writes concurrently — a token lets storage reject the stale writer"}
```

```quiz
{"prompt": "Two transactions each read 'how many doctors are on call?' (both see 2), and each takes a DIFFERENT doctor off call. Both commit under snapshot isolation, leaving zero on call. What is this, and what actually prevents it?", "options": ["A lost update; prevented by an atomic increment", "A dirty read; prevented by read-committed isolation", "Write skew; prevented by serializable isolation or SELECT ... FOR UPDATE on the read set", "A deadlock; prevented by lock ordering"], "answer": "Write skew; prevented by serializable isolation or SELECT ... FOR UPDATE on the read set"}
```

<details>
<summary>You propose "use a distributed lock" for one-worker-per-file processing. The interviewer asks: "What happens if a worker pauses for 30 seconds holding the lock?" Walk through the failure and the fix.</summary>

**The failure:**

1. The lease expires while the worker is frozen.
2. A second worker acquires the lock and starts processing the file.
3. The first worker resumes, still believing it holds the lock, and writes its results too.

Two workers have now written the same output, possibly corrupting it (split brain).

**The fix is a fencing token.** The lock service returns an increasing number with each grant. The output storage records the highest token it has accepted and rejects any write with a lower one. When the paused worker (token 33) writes after the new worker (token 34) has written, the storage refuses it.

Killing the zombie (sometimes called STONITH, "shoot the other node in the head") isn't enough on its own. A delayed write can still land after the takeover, and the corruption may already exist by the time you detect the problem <abbr title="[DDIA2 p. 373–376]">[i]</abbr>.
</details>

<details>
<summary>When would you deliberately choose pessimistic locking over optimistic, even knowing it lowers throughput?</summary>

In any of three cases:

- **The conflict rate is high**, so optimistic retries would storm and waste work on a loaded system.
- **A single mistake is costly** (money, a physical seat), and you'd rather prevent the conflict up front than detect it and retry.
- **The decision can't be a single conditional write.** It checks several rows or an outside system, so there's no clean value to compare and set.

Pessimistic locking trades throughput for safety up front. That's the right trade when collisions are the norm rather than the exception <abbr title="[DDIA2 p. 300, 318]">[i]</abbr>.
</details>

---

## 🔬 PoC — Proof of concepts

These primary sources show how pessimistic and optimistic contention control work:

- [PostgreSQL — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) —
  row locks (`FOR UPDATE`), advisory locks and the deadlock detector; the pessimistic side made
  precise.
- [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
  — Kleppmann on why a distributed lock needs a *fencing token*, and how naive Redis locks fail; the
  trap this lesson warns about.
- [Redis](https://github.com/redis/redis) — `SET key val NX PX` and `WATCH`/`MULTI` are the building
  blocks of application-level optimistic concurrency; read them alongside the critique above.

---

## 📚 Sources


- DDIA2 ch. 8 pp. 299–302 (lost updates, atomic writes, compare-and-set), pp. 303–304 (write skew), pp. 309–318 (serial execution, 2PL, optimistic vs. pessimistic).
- DDIA2 ch. 9 pp. 366–376 (leases, process pauses, split brain, fencing tokens).
- · Cross-links: [Transactions & Isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation), [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time), [Scaling Writes](/synapse/system-design-from-first-principles/patterns/scaling-writes), [Idempotency & Exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once), [Design Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster), [Design Uber](/synapse/system-design-from-first-principles/case-studies/uber), [Design a Rate Limiter](/synapse/system-design-from-first-principles/case-studies/rate-limiter).
