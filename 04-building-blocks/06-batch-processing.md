---
title: "Batch Processing"
summary: "Crunching bounded datasets from scratch: Unix pipelines, MapReduce and the shuffle, why dataflow engines won, and why re-runnable output is the whole point."
essential: true
---

# 🏗️ Batch Processing

> **Prerequisites:** [Sharding & Consistent Hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing), [Data Models](/synapse/system-design-from-first-principles/data-foundations/data-models) | **You'll be able to:** reason about why the shuffle is the expensive part of a distributed job; explain how dataflow engines (Spark-style DAGs) beat classic MapReduce; and design batch pipelines whose output is immutable and safe to re-run.

---

## 🤷 Why Bother?

You have a terabyte of web-server access logs and a simple question: which five URLs got the most hits yesterday? No user is watching a spinner. You have a big pile of data, and you want an answer by morning. That's a different kind of work from the online services you have designed so far:

- **You judge an online service by response time.** A request comes in, and you answer as fast as you can. Availability is critical, because a person is waiting <abbr title="[p. 451]">[i]</abbr>.
- **You judge a batch job by throughput**: how much data it processes per unit of time. It runs for minutes to days, usually on a schedule <abbr title="[p. 452]">[i]</abbr>. Nobody is waiting on any single record.

It's the difference between a taxi and a freight train.

**That difference changes what you are allowed to do.**

A batch job reads **read-only, bounded input** and generates its output **from scratch on every run** <abbr title="[p. 451]">[i]</abbr>. It never changes its input in place.

That one property is worth an enormous amount, because it makes the job *re-runnable*. If you ship a bug and notice the output is wrong, you fix the code and run it again over the same untouched input. The correct output simply overwrites the bad output.

DDIA calls this **human fault tolerance**: the ability to recover from buggy code by rolling back and rerunning <abbr title="[p. 451–452]">[i]</abbr>. A database that you update in place gives you nothing like it. Once bad code has written bad rows, rolling back the code does not fix the data.

So batch processing is a foundation for **derived data**: analytics, search indexes, machine-learning features, recommendation sets. It makes those things cheap to build, cheap to improve, and safe to get wrong. This lesson covers how to do it on data far too big for one machine.

---

## 💡 Intuition first

The whole idea fits in a single line of Unix. Here is the top-5-URLs job, in full <abbr title="[p. 454–455]">[i]</abbr>:

```
awk '{print $7}' access.log | sort | uniq -c | sort -r -n | head -n 5
```

Read it from left to right:

1. `awk '{print $7}'` pulls the requested URL out of every log line.
2. `sort` puts identical URLs next to each other.
3. `uniq -c` walks the lines and collapses each run of identical ones into a count.
4. `sort -r -n` ranks those counts from highest to lowest.
5. `head` takes the top five.

This pipeline gets through gigabytes in seconds, and you can change it with a text editor <abbr title="[p. 455]">[i]</abbr>.

**The interesting part is *why the first `sort` is there*.** You have two ways to count distinct things:

- **Keep a hash table in memory**, URL → running count, and bump the counter as you scan. An equivalent Python script with a `defaultdict` would do this <abbr title="[p. 455–456]">[i]</abbr>.
- **Sort the records so identical keys become adjacent**, then count each run. The Unix pipeline does this <abbr title="[p. 456]">[i]</abbr>.

Imagine counting a jar of mixed coins. You can keep a tally sheet and mark it as you pick up each coin. Or you can sort the coins into piles first and then count each pile.

Which is better depends on the **working set**: the amount of data you need random access to. That's proportional to the number of *distinct* keys, not the number of records <abbr title="[p. 456]">[i]</abbr>.

- **If the distinct URLs fit in memory,** the hash table wins and runs on a laptop. Roughly a gigabyte covers many small and mid-size sites <abbr title="[p. 456]">[i]</abbr>.
- **If they don't fit, sorting wins.** `sort` collects a chunk in memory, writes it to disk as a sorted segment, and later merges the segments. All of that is *sequential* access, which disks and SSDs are good at <abbr title="[p. 456]">[i]</abbr>. GNU Coreutils `sort` does it automatically and uses all your CPU cores, so disk speed becomes the limit <abbr title="[p. 456]">[i]</abbr>.

A hash table that overflows RAM, by contrast, falls off a cliff into random I/O.

**The one thing Unix tools cannot do is run on more than one machine <abbr title="[p. 456]">[i]</abbr>.**

When the data is too big for a single box's memory *and* disk, you need to spread both the storage and the sort across a cluster. That is exactly what distributed batch frameworks do.

---

## ⚙️ How it works

Think of a distributed batch framework as a **distributed operating system** <abbr title="[p. 453, 457]">[i]</abbr>. A single machine gives you a filesystem, a scheduler that hands out CPU time, and processes connected by pipes. A cluster needs the same three layers <abbr title="[p. 481]">[i]</abbr>:

- a **storage layer**;
- an **orchestration layer**, which decides where and when jobs run;
- a **computation layer**, which does the processing.

**Storage**

The input and output live in a distributed filesystem (DFS) such as HDFS, or historically GlusterFS/CephFS. Increasingly, they live in an object store like S3 <abbr title="[p. 453]">[i]</abbr>. Both break large files into big blocks and spread copies across many machines.

HDFS defaults to 128 MB blocks, and many object stores use 4 MB, versus ext4's 4 KB <abbr title="[p. 458]">[i]</abbr>. Big blocks mean less metadata to track over petabytes, and less time spent seeking compared with reading <abbr title="[p. 458]">[i]</abbr>.

Replication (full copies, or cheaper erasure coding like Reed–Solomon) survives disk and machine failures on ordinary hardware. It also lets the scheduler run a task on *any* node that holds a copy of its input <abbr title="[p. 459–460]">[i]</abbr>.

Object stores are the pragmatic default now (see [Object Storage & Blobs](/synapse/system-design-from-first-principles/building-blocks/object-storage-and-blobs)). You give up running compute next to the data, and you gain storage and compute that scale independently <abbr title="[p. 461]">[i]</abbr>.

**Orchestration**

A job orchestrator (Kubernetes, Hadoop YARN) plays the kernel's role. A job request says how many tasks to run, how much CPU, memory, and disk each needs, and where the code lives. The orchestrator decides which tasks run on which nodes <abbr title="[p. 461–462]">[i]</abbr>.

Scheduling many jobs optimally is NP-hard, so orchestrators rely on rules of thumb: FIFO, dominant resource fairness, priority queues, bin-packing <abbr title="[p. 463–464]">[i]</abbr>.

Batch isn't time-sensitive, so it suits cheap **spot instances**, which the provider can take back when higher-priority work shows up. Those interruptions happen *more often* than hardware faults, so handling lost tasks has to be routine <abbr title="[p. 465]">[i]</abbr>.

**Fault handling**

This is where re-runnability pays off again. When a task fails for any reason, the framework deletes that task's partial output and reschedules it elsewhere. Rerunning the whole job for one failed task would be wasteful. So MapReduce and its successors keep parallel tasks independent, and they retry one *task* at a time <abbr title="[p. 466]">[i]</abbr>.

### 🗺️ MapReduce: map, shuffle, reduce

The **computation layer** is where the models differ. The original is **MapReduce** (Google, 2004). Its four steps are the Unix pipeline, scaled up to a cluster <abbr title="[p. 453, 466–467]">[i]</abbr>:

1. **Read and split.** The framework reads input files and breaks them into records (Parquet, Avro, etc.).
2. **Map.** It calls your **mapper** once per record, and the mapper emits zero or more key-value pairs. It keeps no state between records. This is the `awk '{print $7}'` step. Many mappers run in parallel over different input shards <abbr title="[p. 467]">[i]</abbr>.
3. **Sort/shuffle.** The framework sorts all pairs by key. You never write this step, but it's where the money goes.
4. **Reduce.** It calls your **reducer** once per distinct key, with an *iterator* over all the values for that key. The reducer combines them, like `uniq -c`. Reducers for different keys run in parallel <abbr title="[p. 467]">[i]</abbr>.

Only steps 2 and 4 are your code. Step 1 is the input-format parser, and step 3 is the framework's implicit sort <abbr title="[p. 467]">[i]</abbr>.

The model comes from functional programming: Lisp's `map` and `reduce`/`fold`. It insists on stateless functions for a reason. With no shared state to corrupt, it's safe to run mappers and reducers in parallel, and to run them *again* after a failure <abbr title="[p. 467]">[i]</abbr>.

Now for what step 3 actually costs. The **shuffle** is the machinery that gets every value for a given key to the same reducer. It is a full **distributed sort** across the cluster:

```mermaid
flowchart LR
  s1[shard 1]:::data
  s2[shard 2]:::data
  s3[shard 3]:::data
  m1[map task 1]:::svc
  m2[map task 2]:::svc
  m3[map task 3]:::svc
  subgraph SH[Shuffle: partition by hash of key, sort within partition]
    p1[/sorted files<br/>for r1, r2/]:::async
    p2[/sorted files<br/>for r1, r2/]:::async
    p3[/sorted files<br/>for r1, r2/]:::async
  end
  r1[reduce task 1]:::svc
  r2[reduce task 2]:::svc
  o1[(output shard r1)]:::data
  o2[(output shard r2)]:::data

  s1 --> m1 --> p1
  s2 --> m2 --> p2
  s3 --> m3 --> p3
  p1 -->|partition r1| r1
  p2 -->|partition r1| r1
  p3 -->|partition r1| r1
  p1 -->|partition r2| r2
  p2 -->|partition r2| r2
  p3 -->|partition r2| r2
  r1 --> o1
  r2 --> o2

  classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
  classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
  classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
```

Follow the flow <abbr title="[p. 470–471]">[i]</abbr>:

1. **One map task runs per input shard.** The job's author chooses the number of reduce tasks.
2. **Each mapper writes one local file per reducer.** A hash of the key decides which file each pair goes into. This is sharding by hash of key, exactly as in [Sharding & Consistent Hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing).
3. **The mapper sorts the pairs within each file.** It uses the log-structured techniques you've met: collect in a sorted in-memory structure, write sorted segments, merge.
4. **Each reducer pulls its files from every mapper and merges them.** Identical keys, now consecutive across all mappers, arrive together, and the framework calls the reducer function once per key.
5. **Each reduce task writes one output file,** sequentially, back to the DFS.

It's like sorting mail for a whole country. Every town's post office sorts its outgoing letters into one bag per destination. Then every destination collects its bag from every town.

The name is misleading. As DDIA puts it, *"the shuffle we're talking about produces a sorted order"* <abbr title="[p. 470]">[i]</abbr>. Nothing about it is random, unlike shuffling cards.

Notice *why* it is expensive. It moves **every** intermediate record across the network from mappers to reducers, and sorts all of it. Map and reduce are cheap and run in parallel with no coordination. The all-to-all data movement in the middle is what saturates the network and the disks.

### 🔗 Joins in batch: the sort-merge join

The shuffle is not just for counting. It is also how you **join**. In the classic example, you have a log of user-activity events (a fact table), and you want to add each user's profile (a dimension) <abbr title="[p. 471]">[i]</abbr>. You can't look up each profile with a network request per event, because that would be orders of magnitude slower than batch throughput.

Instead, you shuffle both sides by the same key <abbr title="[p. 472]">[i]</abbr>:

1. One mapper emits `user_id → page-view URL` from the activity log.
2. Another emits `user_id → date-of-birth` from the user database.
3. The shuffle brings a user's profile and all of their events to the **same reducer**.

A **secondary sort** arranges the records so that, for each user, the profile arrives *first* and the events follow. The reducer keeps the date of birth in a local variable. Then it streams through that user's events and emits each one with the date added.

It holds **one user's record in memory at a time and makes no network requests at all** <abbr title="[p. 472]">[i]</abbr>. That is a **sort-merge join**: both sides sorted by the join key and merged at the reducer.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**There are other joins.** This lesson covers only the **sort-merge (shuffle-based)** join, the one DDIA develops in full. Engines also use broadcast and hash joins, which matter in practice. You rarely choose by hand, because cost-based optimizers select the join algorithm for you <abbr title="[p. 473–474]">[i]</abbr>.

</div>

### 🌊 Why dataflow engines replaced MapReduce

**Raw MapReduce has two chronic problems** <abbr title="[p. 467–468]">[i]</abbr>.

- **The APIs are laborious.** You write join algorithms by hand.
- **It is slow.** Its file-based I/O prevents pipelining. A downstream job can't start until the upstream one has fully finished and written its results to the DFS.

MapReduce gets its fault tolerance precisely by **always writing intermediate data back to the DFS** and making consumers wait for the producer to finish <abbr title="[p. 466]">[i]</abbr>. That holds up well under frequent interruptions, but it costs a mountain of writes.

**Dataflow engines** (Spark, Flink) fix this. They model an *entire workflow* as one job with an explicit graph of operators, rather than a chain of independent map/reduce jobs <abbr title="[p. 468]">[i]</abbr>. It's the difference between an assembly line and a series of workshops that each ship finished parts to a warehouse before the next one may start. That single change unlocks many optimizations <abbr title="[p. 468–469]">[i]</abbr>:

```mermaid
flowchart TB
  subgraph MR[MapReduce: materialize every stage to the DFS]
    direction LR
    a1[stage 1]:::svc --> d1[(DFS)]:::data --> a2[stage 2]:::svc --> d2[(DFS)]:::data --> a3[stage 3]:::svc --> d3[(final on DFS)]:::data
  end
  subgraph DF[Dataflow engine: keep intermediates in memory, spill only if needed]
    direction LR
    b1[operator 1]:::svc -->|in memory| b2[operator 2]:::svc -->|in memory| b3[operator 3]:::svc --> f1[(final on DFS)]:::data
  end

  classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
  classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
```

- **Sort only where needed**, not between every single stage.
- **Keep intermediate state in memory**, using local disk if it overflows, and write only the *final* result to the DFS.
- **Combine consecutive operators** that don't move data between shards (a `map` followed by a `filter`) into one task, which removes a copy.
- **Start operators as soon as their inputs are ready**, instead of waiting for a whole job to finish.
- **Reuse processes** rather than launching a fresh JVM per task.

Fault tolerance changes to match <abbr title="[p. 466]">[i]</abbr>:

- **Spark** tracks the **lineage** of intermediate data, meaning the sequence of operations that produced it. If a partition is lost, it recomputes just that partition from its inputs.
- **Flink** periodically saves **checkpoints**, which are snapshots of each task's state.

These engines do the same computations as a MapReduce workflow, usually significantly faster <abbr title="[p. 469]">[i]</abbr>. This is why DDIA says bluntly that MapReduce *"is largely obsolete and no longer used at Google"* <abbr title="[p. 453]">[i]</abbr>. The model taught the industry how to think, and then better engines replaced it.

Above the engine, programming converged on **SQL and DataFrame APIs** <abbr title="[p. 473, 475]">[i]</abbr>. A SQL query is less code than a handwritten job, and it lets analysts work interactively.

Crucially, it also lets a cost-based optimizer pick join algorithms and reorder joins to minimize intermediate state <abbr title="[p. 473–474]">[i]</abbr>. Batch frameworks and cloud warehouses (BigQuery, Snowflake) have grown so alike that the line between them is now mostly about cost and convenience <abbr title="[p. 474]">[i]</abbr>.

---

## ⚖️ Trade-offs

| Decision | Option A | Option B | Choose by |
| --- | --- | --- | --- |
| Aggregate distinct keys | In-memory hash table | Sort, then count adjacent runs | Does the working set (distinct keys) fit in RAM? Yes → hash; no → sort spills to disk gracefully <abbr title="[p. 456]">[i]</abbr> |
| Compute engine | MapReduce | Dataflow engine (Spark/Flink) | Almost always dataflow now; MapReduce only for legacy or its extreme-preemption robustness <abbr title="[p. 466–469]">[i]</abbr> |
| Storage layer | Distributed filesystem (HDFS) | Object store (S3) | Object store for independent scaling of storage/compute; DFS when co-locating compute with data saves real bandwidth <abbr title="[p. 461]">[i]</abbr> |
| Fault model for intermediates | Materialize to DFS (MapReduce) | Recompute from lineage (Spark) / checkpoint (Flink) | Materializing survives frequent preemption; in-memory is faster but recomputes on loss <abbr title="[p. 466]">[i]</abbr> |
| Serving derived output | Direct per-record DB writes | Stream (Kafka) or bulk-load a fresh DB | Never per-record; stream for continuous, bulk-load for atomic version swaps <abbr title="[p. 479–481]">[i]</abbr> |

---

## 🔢 Numbers that matter

The [Estimation & Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) lesson is the main reference. These figures are specific to batch <abbr title="[p. 456, 458, 465, 473]">[i]</abbr>:

- **Working-set rule of thumb:** roughly **1 GB** of distinct keys plus counters covers many small-to-mid sites. Below that, an in-memory hash table beats sorting. *Rule of thumb, not a hard limit.*
- **HDFS default block: 128 MB** (many object stores: 4 MB), versus a local ext4 block of 4 KB. Big blocks slash metadata overhead across petabytes.
- **Workflow size: 50–100 jobs** per pipeline is common. Mature clusters run over **10,000 machines** across many petabytes.
- **Interruptions outnumber hardware faults** on spot capacity. A long job with thousands of tasks *will* lose tasks along the way, and the design must shrug that off.
- **The shuffle is the main cost you can influence.** It moves and sorts every intermediate record over the network. Filter early, keep only the columns you need, and aggregate in advance. Halving the data that crosses the shuffle is usually the most valuable tuning you can do.

---

## 🏭 In production

Batch is the quiet workhorse under an astonishing amount of real infrastructure. DDIA notes that the US banking network runs almost entirely on batch <abbr title="[p. 476]">[i]</abbr>. Four use cases dominate.

**ETL / ELT.** You extract data from production databases, transform it, and load it into a warehouse. Much of the transform work (filtering, picking fields, reshaping) splits easily into independent tasks, which is what batch does best <abbr title="[p. 476]">[i]</abbr>.

**Workflow schedulers** (Airflow, Dagster, Prefect) run this in practice. They manage the dependencies *between* jobs, while the orchestrator schedules the tasks *within* one job <abbr title="[p. 465, 476]">[i]</abbr>. Airflow ships operators for MySQL, Postgres, Snowflake, Spark, and Flink out of the box. When a job fails, you inspect the failed input files, fix the logic, and rerun. Troubleshooting is genuinely easy, because nothing was changed in place <abbr title="[p. 476–477]">[i]</abbr>.

**Building search indexes.** The offline index-building stage of a search engine or [Web Crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler) is a batch job. It shuffles documents by term, builds the inverted index as immutable output files, then loads them into the serving tier.

**Analytics.** OLAP queries scan huge numbers of records to group and aggregate them (see [Analytics & Column Stores](/synapse/system-design-from-first-principles/data-foundations/analytics-and-column-stores)). The modern form is a **data lakehouse**: a SQL engine (Trino, Spark SQL) over an object store, with table formats like Apache Iceberg and a catalog that manages metadata <abbr title="[p. 477]">[i]</abbr>. Scheduled jobs roll data into cubes in advance, sometimes for real-time OLAP systems like Druid or Pinot. The [Ad-Click Aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator) and [YouTube](/synapse/system-design-from-first-principles/case-studies/youtube) analytics tiers both use this pattern.

**Machine learning.** Teams use batch for feature engineering, model training, and bulk (offline) inference <abbr title="[p. 478]">[i]</abbr>. Preparing data for a large language model is one giant batch pipeline. It pulls raw web text from object storage, extracts clean text from HTML, removes duplicates and low-quality documents, tokenizes, and embeds <abbr title="[p. 479]">[i]</abbr>. Frameworks like Ray, Kubeflow, and Flyte target these workloads, and OpenAI uses Ray for ChatGPT training <abbr title="[p. 479]">[i]</abbr>.

**The subtle production problem is serving the derived data**, which means moving a batch job's output back into a live database. Writing to the production database one record at a time from the job is a classic trap <abbr title="[p. 479–480]">[i]</abbr>:

- A network request per record is orders of magnitude slower than batch throughput.
- Thousands of parallel tasks can overwhelm the database and slow down live queries.
- Those writes are *visible side effects*, so they break batch's all-or-nothing guarantee. A retried task leaves partial or duplicate rows.

You have two better options <abbr title="[p. 480–481]">[i]</abbr>. The job can push its output to a stream, like a Kafka topic, that the serving store reads. Or it can **bulk-load a freshly built database** and swap versions atomically. The stream option relies on [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers) for sequential writes, buffering, multiple consumers, and a security boundary between the batch and production networks.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Skew is the silent job-killer, and it lives in the reduce phase.** The shuffle sends every value for a key to *one* reducer. Suppose one key is wildly hotter than the rest: a celebrity user, a `null` join key, a viral URL. That reducer gets a mountain of data while the others sit idle, and the whole job has to wait for it.

The map phase runs in parallel beautifully. Skew concentrates work at exactly the point that *can't*. Watch for it whenever you shuffle by a key where a few values dominate. To reduce it, salt the hot key across several reducers, or aggregate before the join.

</div>

**Treating batch output as mutable.** Re-running, human fault tolerance, and cheap iteration all depend on output that is immutable and produced from scratch. Suppose a job edits its own previous output in place, or writes to an external system partway through. You can no longer just fix and rerun, and a retried task double-counts. Overwriting immutable output as a whole is the discipline that makes everything else work <abbr title="[p. 451–452, 479–480]">[i]</abbr>.

**"Why is the shuffle the expensive part?"** Map and reduce are local and parallel. The shuffle moves *every* intermediate record across the network and performs a distributed sort. It is the all-to-all step, so it dominates the network and disk cost.

**"Batch or stream?"** This lesson is about **bounded** data: a fixed pile of input, a job that ends, and output produced from scratch. When the input is *unbounded* and never ends, you need [Stream Processing](/synapse/system-design-from-first-principles/building-blocks/stream-processing). In one line: batch = *"process a finite dataset, produce an output file"*; stream = *"process an endless dataset, forever."*

---

## ✅ Check yourself

```quiz
{"prompt": "In a MapReduce job, why is the shuffle typically the most expensive stage?", "options": ["Because the mapper code is slow to execute per record", "Because it moves every intermediate record across the network and performs a distributed sort", "Because reducers must open a new network connection per output record", "Because the input files must be re-read from the DFS multiple times"], "answer": "Because it moves every intermediate record across the network and performs a distributed sort"}
```

```quiz
{"prompt": "You are counting distinct URLs in a dataset whose number of distinct URLs is far larger than any single machine's RAM. Which approach handles this better and why?", "options": ["An in-memory hash table, because hashing is O(1) per record", "Sorting, because it spills sorted segments to disk and mergesorts them using sequential I/O", "An in-memory hash table, because sorting always requires the whole dataset in memory", "Neither — the job is impossible without more RAM"], "answer": "Sorting, because it spills sorted segments to disk and mergesorts them using sequential I/O"}
```

```quiz
{"prompt": "What is the key architectural change that lets dataflow engines (Spark/Flink) run faster than classic MapReduce?", "options": ["They skip sorting entirely, so joins are approximate", "They model the whole workflow as one job and keep intermediate state in memory instead of materializing every stage to the DFS", "They replace the distributed filesystem with a relational database", "They run mappers and reducers on GPUs"], "answer": "They model the whole workflow as one job and keep intermediate state in memory instead of materializing every stage to the DFS"}
```

```quiz
{"prompt": "A batch job that builds recommendation data needs to load its output into a production key-value store. Which approach is the anti-pattern?", "options": ["Bulk-load a freshly built database and atomically swap versions", "Push the output to a Kafka topic that the store ingests", "Write each output record directly to the production DB, one row per network request, from the parallel tasks", "Write the output to the object store and have the serving system pull it"], "answer": "Write each output record directly to the production DB, one row per network request, from the parallel tasks"}
```

<details>
<summary>Why does batch's immutable, from-scratch output give you "human fault tolerance" that a read/write database doesn't?</summary>

A batch job never changes its input, so you can always re-run it to regenerate its output. If you ship buggy code, you notice the wrong output, fix the code, and rerun over the same untouched input. Correct output overwrites the bad output <abbr title="[p. 451–452]">[i]</abbr>.

A database that you update in place gives you no such safety net. Once bad code has committed bad rows, rolling back the *code* does nothing to fix the *data*. Object stores and open table formats even support "time travel" to a previous output version <abbr title="[p. 451]">[i]</abbr>.

</details>

<details>
<summary>Walk through how a batch sort-merge join enriches activity events with user profiles without any per-record lookups.</summary>

1. Shuffle both inputs by the same key, `user_id`. One mapper emits `user_id → activity event`; another emits `user_id → profile record`.
2. The shuffle sends every record for a given user to the *same* reducer.
3. A secondary sort makes the profile record arrive before that user's events.
4. The reducer holds the profile in a local variable, then streams through the user's events and emits each one with the profile added.

It keeps one user in memory at a time and makes zero network requests <abbr title="[p. 472]">[i]</abbr>. The distributed sort did all the "lookups" as a side effect.

</details>

<details>
<summary>Where does data skew bite in a shuffle, and why can't the map phase's parallelism save you?</summary>

Skew bites in the **reduce** phase. The shuffle sends all values for a key to a single reducer. If a few keys hold most of the data (a celebrity, a `null` join key, a viral URL), one reducer gets a huge load while the others finish early and idle.

The map phase splits work by input shard, regardless of keys, so skew doesn't affect it. But the job can't finish until the overloaded reducer does, so that one straggler sets the job's total time. To reduce skew, salt the hot key across several reducers, or aggregate before the join.

</details>

---

## 🔬 PoC — Proof of concepts

The lineage from the idea to the engines that run batch jobs today:

- [MapReduce: Simplified Data Processing on Large Clusters](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/)
  — Dean & Ghemawat's 2004 paper; the origin of the map/shuffle/reduce model this lesson teaches.
- [Apache Spark](https://github.com/apache/spark) — the engine that largely replaced raw MapReduce:
  RDDs/DataFrames and in-memory stages, with the same partition-and-shuffle skeleton.
- [Apache Beam](https://github.com/apache/beam) — a unified batch-and-stream model, so you can see
  batch as the bounded special case of streaming rather than a separate world.

---

## 📚 Sources

- DDIA2 ch. 11 pp. 451–453 (batch vs online; throughput; human fault tolerance; MapReduce obsolete)
- DDIA2 ch. 11 pp. 454–456 (Unix pipeline; sorting vs in-memory aggregation; working set)
- DDIA2 ch. 11 pp. 457–461 (distributed OS; DFS blocks/replication; object stores)
- DDIA2 ch. 11 pp. 461–466 (orchestration; scheduling; spot instances; task-level fault handling)
- DDIA2 ch. 11 pp. 466–469 (MapReduce steps; dataflow engines; lineage vs checkpoint)
- DDIA2 ch. 11 pp. 469–472 (shuffle as distributed sort; sort-merge join; secondary sort)
- DDIA2 ch. 11 pp. 473–475 (SQL/DataFrame convergence; cost-based optimizers; batch vs warehouse)
- DDIA2 ch. 11 pp. 476–481 (use cases: ETL, search indexes, analytics, ML; serving derived data)
