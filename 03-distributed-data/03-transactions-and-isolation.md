---
title: "Transactions & Isolation"
summary: "What ACID actually promises, and the isolation ladder from read committed to serializable — every anomaly named with a concrete example."
essential: true
---

# 🔒 Transactions & Isolation

> **Prerequisites:** [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines), [Data Models](/synapse/system-design-from-first-principles/data-foundations/data-models) | **You'll be able to:** state precisely what each ACID letter guarantees; name any concurrency anomaly (dirty read, read skew, lost update, write skew, phantom) from a scenario; and pick the right isolation level or locking technique for a contended workload.

---

## 🤷 Why Bother?

Two customers hit *"buy"* on the last concert ticket at the same millisecond. Your handler reads `seats_left = 1`, decides the sale is valid, writes `seats_left = 0`, and confirms. Both handlers did exactly that, and you've now sold one seat twice.

Nothing crashed. No exception fired. Each handler was correct on its own. The bug lives *between* the two runs, in an ordering of steps your code never wrote down.

This is the whole reason transactions exist. A **transaction** groups several reads and writes into one logical unit that either wholly commits or wholly aborts. A large class of hardware faults and concurrency races then collapses into a single, boring outcome: *"abort and retry"* <abbr title="[p. 277]">[i]</abbr>.

It is a deliberate abstraction, not a law of nature. Its value is that it lets you *stop reasoning* about partial failures and unlucky timing, provided you understand exactly what it promises.

*"Just use an ACID database"* misses the point, because many relational databases labeled ACID use *weak isolation by default* <abbr title="[p. 289]">[i]</abbr>. The bugs that follow are not theoretical. DDIA notes that they have bankrupted a Bitcoin exchange, triggered investigations by financial auditors, and corrupted customer data <abbr title="[p. 289]">[i]</abbr>. An attacker can even fire a burst of concurrent requests on purpose to exploit them <abbr title="[p. 289]">[i]</abbr>.

So this lesson makes ACID precise, then walks up the isolation ladder one anomaly at a time. You cannot judge whether you need a guarantee until you can name the exact race it prevents.

---

## 💡 Intuition first

Start with the naive mental model and watch it break.

The naive model is: *"the database runs my transaction, then the next one, then the next — one at a time."* If that were literally true, concurrency bugs would be impossible. Any result you could observe would match *some* single-file ordering. Since each transaction is correct on its own, the whole thing would be correct. That property is called **serializability**, and it is the strongest isolation a database offers <abbr title="[p. 308]">[i]</abbr>.

**But running strictly one at a time is slow.**

A single long-running report would freeze every write in the system. So real databases let transactions *overlap*, and they isolate them from each other only to a degree. Every weaker isolation level is a bargain: *"I'll let more transactions run concurrently (faster), and in exchange I'll permit a specific, named set of ways they can interfere with each other."*

Think of an open-plan office. Giving everyone a private room (serializable) stops all interruptions but costs the most space. Partitions (snapshot isolation) stop most of them. A shared table (read committed) is cheap, and you put up with some noise.

**The engineering skill is knowing which anomalies each level lets through, and whether your application can tolerate them.**

A read-only analytics dashboard can tolerate almost anything. A ledger that must never make money appear or vanish cannot. The rest of this lesson names each anomaly precisely, so you can make that call instead of guessing.

---

## ⚙️ How it works

### 🧬 ACID, made precise

Härder and Reuter coined ACID in 1983 to pin down the terminology of fault tolerance <abbr title="[p. 279]">[i]</abbr>. It has since decayed into a marketing term, and one database's *"ACID"* is not another's. The letters are only useful if you hold each to its exact meaning.

**Atomicity** is *not* about concurrency. It describes what happens if a fault hits partway through a group of writes. The transaction aborts, and the database discards every write it made so far <abbr title="[p. 280]">[i]</abbr>. *"Abortability"* would have been the clearer name. Atomicity is what lets you safely retry, because a failed transaction leaves no half-written mess behind.

**Consistency** is the odd one out. It means that your *application-defined* rules (invariants) stay true: credits equal debits, or a username is unique. That depends on how the application uses the database, so **the C is not a property of the database alone** <abbr title="[p. 280]">[i]</abbr>. The database can enforce a *subset* of these rules through foreign-key, uniqueness, and check constraints. Correct application code must preserve the rest. Most of this lesson is really about the other three letters.

**Isolation** means that transactions running at the same time don't step on each other. The textbook definition is serializability, where each transaction may pretend it is the only one running <abbr title="[p. 281]">[i]</abbr>. True serializability has a cost, so most databases ship a *weaker* default. Oracle even calls its snapshot-isolation level *"serializable,"* though it is strictly weaker <abbr title="[p. 281]">[i]</abbr>. The entire isolation ladder lives in this gap.

**Durability** promises that once a transaction commits, its writes survive a crash. On one node, that takes nonvolatile storage (an `fsync` to disk), a write-ahead log, and checksums. Alternatively, you replicate to several nodes <abbr title="[p. 282]">[i]</abbr>. Perfect durability doesn't exist; it's a matter of degree.

### 🧱 Single-object vs multi-object operations

Storage engines almost universally give you atomicity and isolation *for a single object on one node*. They use a crash-recovery log for atomicity and a lock on each object for isolation <abbr title="[p. 286]">[i]</abbr>. Some offer richer single-object operations <abbr title="[p. 286]">[i]</abbr>:

- **Increment** adds to a value in one step, which removes the read-modify-write cycle.
- **Compare-and-set** writes only if the value hasn't changed since you read it. It's directly analogous to a CPU's CAS instruction.

These prevent some races, but they are *not* transactions in the usual sense, because they cover one object, not several <abbr title="[p. 286]">[i]</abbr>.

Multi-object transactions are harder and more valuable. They keep foreign-key references valid, keep denormalized data in sync, and keep secondary indexes consistent with the base table <abbr title="[p. 287]">[i]</abbr>.

Relational databases use the client's connection to know which operations belong together: everything between `BEGIN TRANSACTION` and `COMMIT`. A dropped connection forces an abort <abbr title="[p. 285]">[i]</abbr>.

Many nonrelational stores have no such grouping. A write to several keys can succeed for some and fail for others, leaving a partially updated state <abbr title="[p. 285]">[i]</abbr>.

### 🪜 The ladder, rung 1: read committed

**Read committed** is the most basic useful level. It makes exactly two guarantees <abbr title="[p. 290]">[i]</abbr>.

**No dirty reads.** You only ever read data that has been committed. A **dirty read** means seeing another transaction's writes before it commits <abbr title="[p. 290]">[i]</abbr>. It's like quoting from someone's unfinished draft. You might see a multi-row change that is only half done, or a value that later gets rolled back.

**No dirty writes.** You only overwrite committed data. A **dirty write** clobbers a value written by an earlier transaction that is still uncommitted <abbr title="[p. 291]">[i]</abbr>.

The database implements the two differently:

- **For dirty writes,** it holds a lock on each written row until commit, so there is one writer per row <abbr title="[p. 292]">[i]</abbr>.
- **For dirty reads,** it doesn't use read locks. They're too slow, because one long writer would block every reader <abbr title="[p. 292]">[i]</abbr>. Instead it remembers both the old committed value and the new uncommitted one, and hands readers the old one until commit <abbr title="[p. 292]">[i]</abbr>.

Read committed is the *default* in Oracle, PostgreSQL, and SQL Server <abbr title="[p. 292]">[i]</abbr>. Notice what it does **not** prevent: the race where two increments of a counter lose one. There, the second write happens *after* the first commits, so it isn't a dirty write <abbr title="[p. 291]">[i]</abbr>.

### 📸 The ladder, rung 2: snapshot isolation and MVCC

Read committed still lets through **read skew**, also called a *nonrepeatable read*. A transaction sees different parts of the database at different points in time <abbr title="[p. 293]">[i]</abbr>.

Suppose Aaliyah is moving $100 between her accounts. She checks account A before the transfer completes and account B after it, or the other way around, and $100 seems to vanish. Read committed permits this, because each value was committed at the moment she read it. A brief glitch may be fine for her, but it's intolerable in two cases <abbr title="[p. 294]">[i]</abbr>:

- **Backups.** Part of the backup is old and part is new, so restoring it makes the inconsistency permanent.
- **Long analytical queries.** They mix data from different moments and return nonsense.

**Snapshot isolation** fixes it. Each transaction reads from a consistent snapshot: *all* the data committed as of the transaction's start, even if other transactions change it afterward <abbr title="[p. 294]">[i]</abbr>. It's like working from a photo of a busy whiteboard. People can keep writing on the board, but your photo doesn't change. This is the standard remedy for long-running read-only queries, and PostgreSQL, MySQL/InnoDB, Oracle, and SQL Server support it <abbr title="[p. 294]">[i]</abbr>.

The implementation is **MVCC** (multiversion concurrency control). Its governing principle is worth memorizing: *readers never block writers, and writers never block readers* <abbr title="[p. 295]">[i]</abbr>. Write locks still prevent dirty writes, but reads take no locks at all. So a long report can run alongside normal writes.

PostgreSQL-style MVCC works like this <abbr title="[p. 295–296]">[i]</abbr>:

- Every transaction gets a unique, always-increasing transaction ID (`txid`).
- Every row carries `inserted_by`, the ID of the transaction that created it.
- Every row also carries `deleted_by`. A delete sets this field but does not physically remove the row.
- An **update is internally a delete + insert**. An updated row exists as two versions until garbage collection reclaims the dead one.

A snapshot read then applies **visibility rules** to decide which version each reader sees:

```mermaid
flowchart TD
    Start["Reader txn wants a row version<br/>(tagged inserted_by / deleted_by)"] --> A{"Was inserted_by committed<br/>before the reader started?"}
    A -- No --> Hide["NOT visible<br/>(in-flight, later txid, or aborted writer)"]
    A -- Yes --> B{"Is the row marked deleted<br/>(deleted_by set)?"}
    B -- No --> Show["VISIBLE — reader sees this version"]
    B -- Yes --> C{"Did deleted_by commit<br/>before the reader started?"}
    C -- Yes --> Hide
    C -- No --> Show

    class Start client
    class A,B,C edge
    class Show svc
    class Hide data
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
```

In short, a row is visible if and only if both of these hold <abbr title="[p. 297]">[i]</abbr>:

1. The transaction that inserted it had committed before the reader started.
2. The row is not marked for deletion, **or** the deleting transaction had not committed before the reader started.

The reader ignores writes by transactions still in progress, by transactions with a *later* txid, and by aborted transactions <abbr title="[p. 297]">[i]</abbr>.

**A warning about names.** You'll hit this constantly <abbr title="[p. 298]">[i]</abbr>:

- PostgreSQL calls snapshot isolation **"repeatable read"**, and Oracle calls it **"serializable"**.
- MySQL's *"repeatable read"* is weaker than snapshot isolation.
- Db2's *"repeatable read"* means true serializability.

The SQL standard predates snapshot isolation. It defines *"repeatable read"* so ambiguously that, as DDIA puts it, nobody really knows what it means <abbr title="[p. 298]">[i]</abbr>.

### 🔁 The ladder, rung 3a: preventing lost updates

Snapshot isolation gives you consistent *reads*, but concurrent *writes* can still collide. The **lost update** problem happens in a read-modify-write cycle: two transactions read the same value, and one modification clobbers the other <abbr title="[p. 299]">[i]</abbr>.

Two increments of a counter at 42 both read 42 and both write 43. The result is 43 when it should be 44 <abbr title="[p. 281]">[i]</abbr>.

It shows up in counters, in edits to a list inside a JSON document, and when two users save the same wiki page <abbr title="[p. 299]">[i]</abbr>. Here is the race, and its fix:

```mermaid
sequenceDiagram
    autonumber
    participant A as Txn A
    participant DB as counter row (=42)
    participant B as Txn B
    Note over A,B: The race — unsafe read-modify-write
    A->>DB: read value → 42
    B->>DB: read value → 42
    A->>DB: write 42 + 1 = 43
    B->>DB: write 42 + 1 = 43
    Note over DB: value = 43 (one increment LOST — should be 44)
    Note over A,B: The fix — atomic op or explicit lock
    A->>DB: UPDATE ... SET value = value + 1 (locks row)
    Note over DB: value = 43
    B->>DB: UPDATE ... SET value = value + 1 (waits for lock, then applies)
    Note over DB: value = 44 ✓
```

There are four standard fixes <abbr title="[p. 299–302]">[i]</abbr>:

1. **Atomic write operations.** `UPDATE counters SET value = value + 1` removes the read-modify-write cycle entirely, and it is usually the best answer when it applies. (ORMs make it easy to write the unsafe version by *accident*.)
2. **Explicit locking.** `SELECT ... FOR UPDATE` locks the rows you're about to update, so a concurrent updater must wait. You need this when the decision can't be expressed as a single database statement, such as validating a game move. It's easy to forget a lock, and locks risk deadlock, which the database resolves by aborting one transaction.
3. **Automatic lost-update detection.** Transactions run in parallel, and the database aborts and retries when it detects a lost update. PostgreSQL repeatable read, Oracle serializable, and SQL Server snapshot isolation do this automatically. **MySQL/InnoDB repeatable read does not** <abbr title="[p. 301]">[i]</abbr>.
4. **Compare-and-set.** `UPDATE ... WHERE value = <last read>`, or a check on a version-number column (also called optimistic locking). It's the database equivalent of a CPU's CAS <abbr title="[p. 302]">[i]</abbr>.

Multi-leader and leaderless replication have no single up-to-date copy, so locks and compare-and-set don't apply. The usual approach is to let concurrent writes create conflicting siblings and merge them.

Merging is safe when operations are **commutative**, meaning the order doesn't matter, like incrementing a counter or adding to a set. That's the idea behind CRDTs. Last-Write-Wins, the common default, is prone to lost updates <abbr title="[p. 302]">[i]</abbr>.

### ↔️ The ladder, rung 3b: write skew and phantoms

**Lost update has a subtler cousin.**

**Write skew** is a race where two transactions read the *same* objects, but each updates *different* objects, and together they break a rule <abbr title="[p. 303]">[i]</abbr>.

Here is the classic example. A hospital requires at least one doctor on call. Two doctors, both feeling unwell, each open a transaction. Each reads *"2 doctors on call."* Each concludes *"it's fine, the other is still on,"* and takes themselves off. Under snapshot isolation, the result is zero doctors on call.

```mermaid
sequenceDiagram
    autonumber
    participant A as Dr. Alice txn
    participant DB as on_call table
    participant B as Dr. Bob txn
    Note over DB: invariant — at least 1 doctor on call
    A->>DB: SELECT count(*) WHERE on_call=true → 2
    B->>DB: SELECT count(*) WHERE on_call=true → 2
    Note over A: 2 ≥ 2, safe to leave
    Note over B: 2 ≥ 2, safe to leave
    A->>DB: UPDATE alice SET on_call=false
    B->>DB: UPDATE bob SET on_call=false
    Note over DB: 0 doctors on call — invariant BROKEN
```

Write skew is a *generalization* of lost update. If the two transactions update the *same* object, you get a dirty write or lost update. Here they update different objects, so the earlier fixes don't catch it <abbr title="[p. 304]">[i]</abbr>:

- Atomic single-object operations don't help, because several objects are involved.
- Automatic lost-update detection doesn't fire. PostgreSQL and MySQL repeatable read, Oracle serializable, and SQL Server snapshot isolation all miss it <abbr title="[p. 304]">[i]</abbr>.

The same shape appears when people double-book a meeting room, claim a unique username, move two game figures to one square, or spend the same money twice <abbr title="[p. 305–306]">[i]</abbr>.

**Phantoms are the mechanism underneath.** A **phantom** is a write in one transaction that changes the result of a search query in another <abbr title="[p. 307]">[i]</abbr>. Each transaction checks a condition (how many doctors are on call? is this room free?) and then writes something that would have changed the other's check.

Sometimes the condition is the *absence* of rows, such as *"no booking exists yet."* Then `SELECT ... FOR UPDATE` has nothing to lock, because you can't lock rows that don't exist <abbr title="[p. 307]">[i]</abbr>.

**Materializing conflicts** can turn a phantom into a concrete lock conflict. You create placeholder rows in advance, such as a room × time-slot table, just so there is something to lock. It's ugly and error-prone, so treat it as a last resort <abbr title="[p. 307–308]">[i]</abbr>. The clean fix is true serializable isolation.

### 🏔️ The top rung: serializability, three ways

Serializable isolation guarantees that the result always equals *some* serial execution. If each transaction is correct alone, it stays correct under any concurrency.

That prevents *all* races <abbr title="[p. 308]">[i]</abbr>. Essentially every serializable database uses one of three techniques <abbr title="[p. 308–309]">[i]</abbr>.

**1. Actual serial execution**

Run one transaction at a time on a single thread, and isolation is serializable by definition <abbr title="[p. 309]">[i]</abbr>. It's a shop with one cashier: nobody can race anybody. VoltDB/H-Store, Redis, and Datomic work this way <abbr title="[p. 309]">[i]</abbr>.

This became feasible only in the 2000s, for two reasons <abbr title="[p. 309]">[i]</abbr>. RAM became cheap enough to hold the active dataset, so transactions don't wait on disk. And OLTP transactions are short.

It comes with two restrictions:

- **No back-and-forth.** A thread that waits on the network would stall everything, so interactive multi-statement transactions are forbidden. You submit each transaction ahead of time as a **stored procedure** <abbr title="[p. 310]">[i]</abbr>.
- **One CPU core.** You can go past that only by sharding, so that each transaction touches one shard. Cross-shard transactions are vastly slower: VoltDB reports ~1,000 cross-shard writes/second <abbr title="[p. 312–313]">[i]</abbr>.

**2. Two-phase locking (2PL)**

For ~30 years, this was the only widely used serializability algorithm <abbr title="[p. 313]">[i]</abbr>. It puts shared and exclusive locks on each object. Readers block writers and writers block readers, the exact opposite of snapshot isolation's motto <abbr title="[p. 313–314]">[i]</abbr>.

*"Two-phase"* means a *growing* phase, where a transaction acquires locks as it runs, and then a *shrinking* phase, where it releases them all at commit <abbr title="[p. 315]">[i]</abbr>.

To prevent phantoms, it uses **predicate locks**: a lock on all objects matching a condition, even ones not yet inserted. Databases usually approximate them with cheaper **index-range (next-key) locks**, which lock a safe superset <abbr title="[p. 316–317]">[i]</abbr>.

The cost is performance: less concurrency, unstable tail latencies under contention, and frequent deadlocks <abbr title="[p. 315–316]">[i]</abbr>.

**2PL is not 2PC.** 2PL is serializable isolation on one node. 2PC, covered in the next lesson, is atomic commit across nodes <abbr title="[p. 313]">[i]</abbr>.

**3. Serializable snapshot isolation (SSI)**

First described in 2008, this is the modern sweet spot <abbr title="[p. 317]">[i]</abbr>. PostgreSQL's serializable level, CockroachDB, and FoundationDB use it <abbr title="[p. 317]">[i]</abbr>.

It is *optimistic*. Transactions run against a consistent snapshot as if all is well. At commit, the database checks whether isolation was actually violated, and if so it aborts and retries <abbr title="[p. 318]">[i]</abbr>. It looks for two kinds of conflict <abbr title="[p. 319–322]">[i]</abbr>:

- a transaction that read a stale MVCC version;
- a write that invalidates another transaction's earlier read. This works like a *"tripwire"*: it flags the problem rather than blocking.

No transaction blocks on another's locks, so latency is predictable and reads run lock-free. Unlike serial execution, it also scales beyond one core <abbr title="[p. 322]">[i]</abbr>.

The catch is *high contention*. Many transactions abort, and the retried load can make a saturated system worse. SSI also needs read/write transactions to stay reasonably short <abbr title="[p. 318, 322]">[i]</abbr>.

**How to choose between them**

It comes down to pessimistic versus optimistic concurrency control <abbr title="[p. 318]">[i]</abbr>:

- **Pessimistic** (2PL and serial execution) *waits* if anything might go wrong. It wins under high contention, because it avoids wasted work.
- **Optimistic** (SSI) *goes ahead and checks*. It wins when there's spare capacity and little contention.

---

## ⚖️ Trade-offs

This is the isolation-level ladder. Each rung buys stronger guarantees at a cost in concurrency. The rest of the book links back to this table (from Table 8-1, <abbr title="[p. 335]">[i]</abbr>):

| Isolation level | Prevents | Still allows | Cost / mechanism |
| --- | --- | --- | --- |
| **Read uncommitted** | (dirty writes only) | dirty reads, read skew, phantoms, lost updates, write skew | cheapest; almost never worth it |
| **Read committed** | dirty reads, dirty writes | read skew, phantoms, lost updates, write skew | row locks on write + remembered old value; the common default |
| **Snapshot isolation** (a.k.a. "repeatable read" / Oracle "serializable") | + read skew, phantom reads | lost updates *(impl-dependent)*, **write skew** | MVCC; readers don't block writers — but write skew slips through |
| **Serializable** | **all anomalies** | — | serial execution, 2PL, or SSI; reduced concurrency or abort-and-retry |

DDIA's version of the table leaves out dirty writes, because almost every implementation prevents them <abbr title="[p. 335]">[i]</abbr>.

And here are the three serializable implementations, compared <abbr title="[p. 309–322]">[i]</abbr>:

| Technique | Style | Strengths | Weaknesses | Used by |
| --- | --- | --- | --- | --- |
| **Serial execution** | pessimistic (extreme) | simplest; serializable by definition | one CPU core; needs in-memory data + stored procedures; cross-shard is slow | VoltDB, Redis, Datomic |
| **2PL** | pessimistic | decades-proven, correct | poor throughput, unstable tail latency, frequent deadlocks | MySQL/InnoDB & SQL Server serializable, Db2 |
| **SSI** | optimistic | predictable latency, lock-free reads, scales past one core | aborts under high contention; needs short txns | PostgreSQL serializable, CockroachDB, FoundationDB |

---

## 🔢 Numbers that matter

- **The lost-update race outcome:** two concurrent increments of a counter at 42 yield 43, not 44, and one increment is silently lost <abbr title="[p. 281]">[i]</abbr>. That *"off by one under load"* is the shape of most contention bugs.
- **VoltDB cross-shard throughput:** ~1,000 cross-shard writes/second. That's orders of magnitude below single-shard, and adding machines doesn't improve it <abbr title="[p. 312–313]">[i]</abbr>. This is why serial-execution systems push you to keep each transaction inside one shard.
- **PostgreSQL txid width:** 32-bit, which overflows after ~4 billion transactions. The vacuum process must clean up so that an overflow doesn't corrupt visibility <abbr title="[p. 295]">[i]</abbr>. That's a real operational concern on high-throughput Postgres.
- **SSI first described:** 2008 <abbr title="[p. 317]">[i]</abbr>. It's young enough that *"serializable"* in an older database almost certainly means 2PL, which performs very differently.
- **Durability is genuinely hard:** 30%–80% of SSDs develop at least one bad block within four years, and PostgreSQL's `fsync` handling was subtly incorrect for over 20 years <abbr title="[p. 283]">[i]</abbr>. *"It committed, so it's safe"* is a statement about probability, not a certainty.

For the capacity planning that feeds these contention questions, see [Back-of-the-Envelope Estimation](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).

---

## 🏭 In production

Real systems rarely run at serializable by default. They run at read committed or snapshot isolation and *surgically* upgrade the few transactions that need more. A few patterns show up repeatedly.

**Know your database's actual default.** PostgreSQL, Oracle, and SQL Server default to read committed <abbr title="[p. 292]">[i]</abbr>. So lost updates and write skew can happen to every transaction unless you opt into something stronger. Teams are routinely surprised that their *"ACID Postgres"* happily lost an update.

**Reach for the narrowest tool first.** An atomic `UPDATE ... SET x = x + 1` or a uniqueness constraint solves a huge fraction of real contention, such as stock decrements or claiming a username. You don't need to change the isolation level <abbr title="[p. 299, 305]">[i]</abbr>. When the decision can't be one statement, use an explicit `SELECT ... FOR UPDATE`.

**Use SSI when contention is low and you want correctness cheaply.** PostgreSQL's `SERIALIZABLE` (SSI) and CockroachDB's default serializable protect you from write skew with predictable latency. You must keep transactions short and be willing to retry aborts <abbr title="[p. 317–322]">[i]</abbr>.

Modern NewSQL databases (CockroachDB, Spanner, TiDB, FoundationDB) combine sharding with consensus to offer strong ACID *at scale*. They disproved the 2000s belief that transactions couldn't scale <abbr title="[p. 279]">[i]</abbr>.

**Design for abort-and-retry.** Both deadlock resolution (2PL) and conflict detection (SSI) abort transactions, so your code must wrap contended transactions in a retry loop. Retries are imperfect, though <abbr title="[p. 288]">[i]</abbr>:

- If the commit succeeds but its acknowledgment is lost, a retry creates a duplicate, unless your application removes duplicates.
- Side effects outside the database, like sending an email, may happen even if the transaction aborts.

This is exactly the reasoning behind payment **idempotency keys**. See [Stripe Payments](/synapse/system-design-from-first-principles/case-studies/stripe-payments).

**Contention is a system-design decision, not just a database setting.** The seat-booking race that opened this lesson is the heart of [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster). The concurrent-counter problem is central to the [Rate Limiter](/synapse/system-design-from-first-principles/case-studies/rate-limiter). Both are, at bottom, isolation problems.

**What changes when a transaction spans *multiple nodes*?** Think of cross-shard writes, or a global secondary index on a different node. Concurrency control carries over fairly directly, but atomic *commit* becomes a genuinely new problem. The next lesson, [Distributed Transactions](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions), covers two-phase commit, exactly-once semantics, and the failure where the coordinator leaves everyone in doubt. [Linearizability & Ordering](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering) covers the ordering and freshness guarantees that make cross-node isolation meaningful.

### 🛠️ Hands-on: watch the anomalies happen

A runnable harness lives at `_proof-of-concepts/03-distributed-data/03-transactions-and-isolation/` in the repo root. It reproduces a **lost update** and a **write skew** against a real Postgres, then shows the guard that prevents each. It holds two connections and interleaves their statements in a fixed order, so you see the race every time instead of hoping to hit it.

```bash
cd _proof-of-concepts/03-distributed-data/03-transactions-and-isolation
./run            # start Postgres + run both experiments
./run test       # mypy --strict + smoke (asserts anomaly AND fix)
./run stop       # tear down
```

The output shows a before and after for each anomaly.

**Lost update.** Under `READ COMMITTED`, two read-modify-writes on a balance of 100 land on **80**, because one −10 is lost. With `SELECT … FOR UPDATE`, the second writer blocks and lands on the correct **70**.

**Write skew.** Under `REPEATABLE READ`, two on-call doctors both go off, and the *"≥1 on call"* rule drops to **0**. Under `SERIALIZABLE`, Postgres's SSI aborts the second commit with SQLSTATE 40001. The retry re-reads the true state and refuses, which holds the count at **1**.

Nothing about the isolation is faked; only the timing is staged. The README says exactly what is real and what is arranged.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The two traps that catch everyone.**

- **Isolation-level names are not portable.** "Repeatable read" means snapshot isolation in PostgreSQL, something weaker in MySQL, and true serializability in Db2. Oracle's "serializable" is actually snapshot isolation <abbr title="[p. 298, 281]">[i]</abbr>. Never reason about a level by its name. Reason about the anomalies it prevents.
- **Snapshot isolation does NOT prevent write skew.** This is the classic interview follow-up. It stops dirty reads, read skew, and phantoms in read-only queries. But two transactions that read overlapping data and write *different* rows can still break a rule together <abbr title="[p. 303–304]">[i]</abbr>.

Does your correctness depend on a check-then-write across rows (doctors on call, seat availability, budget limits)? Then snapshot isolation is not enough. You need serializable isolation, an explicit lock, or a constraint.

</div>

Other traps worth naming:

- **Confusing atomicity with isolation.** Atomicity is about *faults* (abort and discard); isolation is about *concurrency* <abbr title="[p. 280–281]">[i]</abbr>. They're independent guarantees, and the A does nothing to prevent a lost update.
- **"The C in ACID is the database's job."** No. Consistency is application-defined, and the database only enforces the subset you express as constraints <abbr title="[p. 280]">[i]</abbr>. If an interviewer asks what ACID guarantees, saying that the database keeps your invariants true is wrong.
- **Confusing 2PL with 2PC.** They share the *"two-phase"* name and nothing else: 2PL is single-node serializable isolation; 2PC is multi-node atomic commit <abbr title="[p. 313]">[i]</abbr>. Mixing them up is a fast way to look shaky.
- **Assuming *"serializable"* is free.** It costs real throughput: reduced concurrency and deadlocks under 2PL, aborts under SSI <abbr title="[p. 315–318]">[i]</abbr>. The senior answer is *"serializable for the few transactions that need it, weaker for the rest,"* not *"serializable everywhere."*

---

## ✅ Check yourself

```quiz
{"prompt": "A booking system runs at snapshot isolation. Two users each read 'meeting room 5 is free from 2–3pm', both see no conflicting booking, and both insert a booking for that slot. The room is now double-booked. Which anomaly is this?", "options": ["Lost update", "Write skew (via a phantom)", "Dirty read", "Read skew"], "answer": "Write skew (via a phantom)"}
```

```quiz
{"prompt": "Two transactions both run 'balance = balance - 10' as read-modify-write on the SAME account row, concurrently. The balance drops by 10 instead of 20. Which anomaly is this, and which single-statement fix removes it?", "options": ["Write skew; fixed by snapshot isolation", "Lost update; fixed by an atomic 'UPDATE ... SET balance = balance - 10'", "Dirty write; fixed by read uncommitted", "Phantom; fixed by a predicate lock"], "answer": "Lost update; fixed by an atomic 'UPDATE ... SET balance = balance - 10'"}
```

```quiz
{"prompt": "Your workload has LOW write contention and you want to prevent all anomalies including write skew, with predictable tail latency and reads that never block. Which serializability technique fits best?", "options": ["Two-phase locking (2PL)", "Actual serial execution on one thread", "Serializable snapshot isolation (SSI)", "Read committed with row locks"], "answer": "Serializable snapshot isolation (SSI)"}
```

```quiz
{"prompt": "Which statement about the ACID letters is correct?", "options": ["Atomicity prevents concurrent transactions from interfering", "Consistency (the C) is guaranteed entirely by the database engine", "Isolation's textbook formalization is serializability", "Durability means a committed write can never possibly be lost"], "answer": "Isolation's textbook formalization is serializability"}
```

<details>
<summary>Why does read committed prevent dirty reads but still allow read skew?</summary>

Read committed only guarantees that *each individual read* returns committed data. It says nothing about consistency *across* the reads in one transaction.

Suppose you read account A, then a transfer commits, then you read account B. Both values were committed when you read them, so there is no dirty read. Yet together they reflect two different points in time, which is read skew.

Snapshot isolation fixes this by pinning every read in a transaction to one consistent point-in-time snapshot. <abbr title="[p. 293–294]">[i]</abbr>

</details>

<details>
<summary>Why does snapshot isolation's MVCC let readers and writers run without blocking each other?</summary>

MVCC keeps multiple committed versions of each row, tagged with `inserted_by`/`deleted_by` transaction IDs.

- **A reader** doesn't need a lock. It applies the visibility rules to pick the version that was committed as of its snapshot, and ignores anything newer or uncommitted.
- **A writer** creates a *new* version rather than changing the one readers are looking at.

So "readers never block writers, and writers never block readers." Writers still take locks against *each other* to prevent dirty writes, but never against readers. <abbr title="[p. 295–297]">[i]</abbr>

</details>

<details>
<summary>If SSI is optimistic and 2PL is pessimistic, when would you deliberately choose 2PL?</summary>

Under *high contention*.

Optimistic control (SSI) lets transactions run and aborts the losers at commit time. Under heavy contention that means many aborts, and re-running the aborted work can make a saturated system worse. Pessimistic control (2PL) makes conflicting transactions wait instead of doing work that gets thrown away, so it wastes less effort when conflicts are frequent.

With spare capacity and low contention, the choice flips. SSI's lock-free reads and predictable latency win. <abbr title="[p. 318]">[i]</abbr>

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Transaction isolation anomalies](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/03-distributed-data/03-transactions-and-isolation)
is a real Postgres with staged, interleaved transactions. It *reproduces* a lost update and a write
skew, then shows the guard that fixes each one: `SELECT … FOR UPDATE` for the first, and Serializable
with a `40001` retry for the second. From
`_proof-of-concepts/03-distributed-data/03-transactions-and-isolation/`, run `./run`.

**Study real implementations.**

- [Hermitage](https://github.com/ept/hermitage) — Martin Kleppmann's test suite that runs the same
  anomaly scripts against Postgres, MySQL, Oracle and others, tabulating what each level actually
  prevents (often not what the SQL standard says).
- [PostgreSQL — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
  — the primary source on MVCC snapshots and how Serializable Snapshot Isolation detects write skew.
- [Jepsen — consistency models](https://jepsen.io/consistency) — where isolation (a transactional
  property) sits relative to the consistency hierarchy, drawn as one map.

---

## 📚 Sources

- DDIA2 ch. 8 pp. 277–282 (what a transaction is; the meaning of Atomicity, Consistency, Isolation, Durability)
- DDIA2 ch. 8 pp. 285–288 (single-object vs multi-object operations; atomic increment and compare-and-set; safe retries)
- DDIA2 ch. 8 pp. 288–289 (weak isolation and why concurrency bugs are dangerous, not theoretical)
- DDIA2 ch. 8 pp. 290–292 (read committed; dirty reads; dirty writes; read uncommitted)
- DDIA2 ch. 8 pp. 293–298 (read skew; snapshot isolation; MVCC and visibility rules; naming confusion)
- DDIA2 ch. 8 pp. 299–302 (lost update; atomic ops, explicit locks, automatic detection, compare-and-set; commutativity/CRDTs)
- DDIA2 ch. 8 pp. 303–308 (write skew; phantoms; materializing conflicts)
- DDIA2 ch. 8 pp. 308–322 (serializability; serial execution; two-phase locking; serializable snapshot isolation)
- DDIA2 ch. 8 p. 335 (Table 8-1 — the anomaly-vs-level matrix)
- DDIA2 ch. 8 pp. 283, 295, 312–313, 317 (durability/SSD figures; txid width; VoltDB cross-shard throughput; SSI first described 2008)
