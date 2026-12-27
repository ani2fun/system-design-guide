---
title: "Thinking in Trade-offs"
summary: "System design is the discipline of choosing which costs to pay — the four contrasts that frame every architecture decision in this book."
essential: true
---

# ⚖️ Thinking in Trade-offs

> **Prerequisites:** none — this is the front door | **You'll be able to:** explain why architecture decisions are trades, not best-practice lookups; place any system on the axes this book is organized around — operational vs analytical, record vs derived, cloud vs self-hosted, single-node vs distributed; argue when *not* to distribute, and defend that choice under follow-up questions.

---

## 🤷 Why Bother?

**Monday morning at an online retailer.**

A business analyst starts a query: revenue by product category, covering every order from the past year. It runs against the same database that handles checkout, because that's where the orders live.

The query has to grind through a year of history. While it does, checkout requests that normally return instantly start to crawl, and then they time out. Shoppers abandon their carts. Somebody pages the on-call engineer, who kills the query and glares across the office.

**Here is the uncomfortable part: nobody did anything wrong.**

- The analyst really does need to read a year of orders in one pass.
- Checkout really does need to read and write a handful of small records, immediately, over and over.
- Both workloads are legitimate, but **they are hostile to each other the moment they share a machine**.

Picture a small shop with one cash register. A customer wants the cashier to add up every receipt from last year. It's a fair request, but nobody else can pay until it's done.

This is a textbook way for systems to fail. Analytical queries are expensive, and running them on an operational database slows down the transactions the business lives on. It is one of the main reasons large companies stopped letting analysts query production systems directly.

---

## 🙅 The malformed question

The natural reaction is to ask, "So what's the *right* database? What's the best architecture?" That question is malformed: it has no answer until you say what the system is for.

*Designing Data-Intensive Applications* (DDIA, the textbook this book leans on most) opens its first chapter with a line from Thomas Sowell: *"There are no solutions; there are only trade-offs."* Then it sticks to that idea. No approach is fundamentally better than the others, and everything has pros and cons.

**What "data-intensive" means.** An application is **data-intensive** when the hard part is the data rather than the computation. The hard parts are usually these:

- storing a lot of it;
- managing how it changes;
- keeping it correct when things fail or happen at the same time;
- keeping it available.

For systems like these, **there is no catalog of right answers to memorize**. What you get instead is a set of contrasts that keep coming back, and a skill to practice: asking which costs your particular workload can afford.

**A system design interview measures exactly that skill.**

The most common way candidates fail is not missing knowledge. They fail to deliver a working design because they never structured the problem. Structure comes from knowing the axes on which designs differ. This lesson gives you those axes, and the rest of the book teaches you to move along them deliberately.

---

## 🧠 Intuition first

**The toolbox**

Start with a reassuring fact: almost every backend you will ever design is assembled from the same short list of standard building blocks.

1. 🗄️ **Databases** store data so you can find it again later.
2. ⚡ **Caches** remember the results of expensive work, which speeds up reads.
3. 🔍 **Search indexes** let you find data by keyword or filter.
4. 🌊 **Stream processing** reacts to events as they happen.
5. 🏭 **Batch processing** periodically works through everything that has piled up.

That's the whole toolbox. All of it is commodity, meaning you can get it off the shelf, so you will almost never build these from scratch.

**So why is design hard?**

Because **each block is a *bet on an access pattern***, which is the way your application reads and writes its data.

Think about how you might file a year of paper receipts. Filed by order number, you can find *"order #4711"* in seconds, but adding up last year's sales by category means opening every folder. Kept as one running ledger per category, the totals are easy, but finding a single order is slow.

Databases face the same choice. A structure that makes *"look up order #4711 right now"* fast is a different structure from one that makes *"scan all orders from last year"* fast, and tuning for one taxes the other. That was the whole problem in our opening story. You can buy the blocks, but you can't buy the *fit* between a block and your workload. **Design is matching.**

---

## 📖 A little vocabulary

*...before we go further, since this book starts from zero.*

- **Frontend:** code that runs on the user's device, such as a browser page or a mobile app. It deals with one user's data.
- **Backend:** code that runs on servers, usually reached over HTTP. It manages data on behalf of *all* users.
- **Stateless:** a way of writing backend code so that it forgets everything about a request the moment it finishes handling it. Most backend code is written this way.
- **Data infrastructure:** the databases, caches, and queues that hold anything that must survive, such as accounts, orders, and messages.

A coffee shop is a good picture of this split. Any barista can serve you, because the baristas don't need to remember you: your order is written on the cup. If the line gets long, you add another barista. The cups and the order tickets are the state, and losing those is what causes trouble.

This is why *"system design"* conversations are overwhelmingly conversations about data. Stateless application code is easy to multiply. The state is where the difficulty concentrates.

---

## 🔑 Where all of architecture comes from

Here is one more first-principles observation, and it may be the most useful idea in this lesson.

**Inside any company, several different audiences want things from the *same* dataset:**

- **end users** (through backend engineers) want small, instant lookups;
- **business analysts** want summary views of history to steer decisions;
- **data scientists** want raw material for features (the input signals a model learns from) and models.

**The catch:** often nobody states these goals out loud, and that is where the misunderstandings start.

**No single layout of the data serves all of them, so nearly all of architecture comes down to two moves:**

1. **Decide where each fact authoritatively lives.**
2. **Then create purpose-shaped copies for each audience**, and accept, with eyes open, the obligation to keep every copy in sync.

**Everything is a copy.** Replicas, caches, indexes, warehouses, and CDN objects are all copies. (A CDN, or content delivery network, keeps copies of files on servers close to users.) They differ only in their shape and in how much it costs to keep them in sync.

> Hold onto that; the whole book unfolds from it.

---

## ⚙️ How it works

DDIA's first chapter organizes the landscape as a handful of recurring contrasts:

- operational versus analytical systems;
- cloud versus self-hosting;
- distributed versus single-node;
- business needs versus the rights of the people in the data, which we'll meet in the production section.

Let's walk through how each one works.

### 🔀 One dataset, two systems: operational vs analytical

**Operational systems**

**Operational systems** are where data is born. They are the backend services and infrastructure that read *and modify* data as users act.

Their access pattern is called **OLTP**, short for online transaction processing. The system looks up a small number of records by some key (a *point query*), then inserts, updates, or deletes based on what the user did. Adding an item to your cart is OLTP: find one cart, change one row.

**A note on the word *"transaction"*.** It originally meant a commercial exchange, such as a sale or a payment. The word stuck as jargon for a group of reads and writes that form a logical unit. This lesson, like DDIA's first chapter, uses it loosely to mean fast, small reads and writes. A later module pins down its precise, stronger meaning. We point out the looseness now because this book flags its simplifications rather than letting you absorb them as facts.

**Analytical systems**

**Analytical systems** hold a *read-only copy* of the operational data, reorganized for asking big questions.

Their access pattern is called **OLAP**, short for online analytical processing. The system scans an enormous number of records, computes aggregates (counts, sums, averages), and returns a summary rather than individual records. *"What did we sell in each category last year?"* is OLAP.

Two more differences are worth noticing:

- **Who writes the queries.** OLTP systems mostly run a fixed set of queries baked into application code. Users can't run arbitrary SQL against production, both to protect the data and to stop expensive queries from hurting everyone else. Analytical databases exist precisely so that people *can* write arbitrary SQL, either by hand or through dashboard tools like Tableau, Looker, or Power BI.
- **What the data means.** Operational stores hold the latest state of the world. Analytical stores hold the history of events that led there. Your bank balance is the first kind; your bank statement is the second.

**The standard fix for our opening incident: give analysts a separate data warehouse**

A **data warehouse** is a read-only copy of data from *all* the company's OLTP systems. A large enterprise may have dozens or hundreds of those, and the plural matters. Analysts constantly need to combine data across silos (website orders, point-of-sale, inventory, HR), and the warehouse is the one place where a single query can span them.

Data can get to the analysts in a few ways:

- **ETL** (extract, transform, load): pull the data out, as periodic dumps or a continuous stream. Reshape it into an analysis-friendly schema and clean it. Then load it.
- **ELT**: the same steps in a different order. Load the raw data first, then transform it later, inside the warehouse.
- **Data lake:** relax the structure further and you get a repository of raw files in whatever format they arrive in. That can mean database dumps in Avro or Parquet (two common data file formats), but equally text, images, sensor readings, or feature vectors. Nothing imposes a schema when data is written, and the files sit on cheap object storage.

The lake's philosophy is nicknamed the sushi principle: *"raw data is better."* Keep it raw, and each consumer can transform it their own way. That suits data scientists in particular, who would often rather reach for Pandas and Spark than warehouse SQL.

**Could one system just do both?**

Vendors sell **HTAP** (hybrid transactional/analytical processing) with exactly that promise. But many HTAP products join a separate OLTP engine and a separate analytical engine behind one interface, so the distinction survives inside the box.

Even genuine HTAP doesn't replace the warehouse. Each operational service tends to have its own database, and the warehouse's whole point is to be the *one* place that spans all of them.

The honest general trend is that the greater the scale, the more specialized systems become. General-purpose tools are fine while your volumes are small. The boundary also blurs at the edges: *real-time analytics* stores like Pinot, Druid, and ClickHouse run aggregating workloads inside user-facing products, taking in data continuously and answering fast.

> The classification is a lens, not a law.

### ⚓ The anchor: systems of record and derived data

A second distinction hides inside that architecture, and this book relies on it more than any other definition.

- **System of record:** also called the source of truth. A **system of record** holds the authoritative version of some data. New facts are written *here first*, and each fact is represented exactly once. When any other copy disagrees, the system of record is *by definition* the correct one.
- **Derived data system:** a **derived data system** holds data produced by transforming data from somewhere else. Caches, denormalized values (copies stored next to the data that needs them), search indexes, materialized views (saved query results), and even trained ML models are all derived.

A birth certificate and a contacts list show the difference. If your phone has the wrong birthday for a friend, you fix the phone. Nobody corrects the birth certificate to match the phone.

Derived data is technically redundant, because it duplicates information. But good read performance is made of it, and you can derive several differently shaped datasets from one source to serve different audiences.

**Crucially, this is a statement about *role*, not about technology.**

Most databases and storage engines are neither one by nature. The same engine can be a system of record in one architecture and a derived cache in another. The distinction lies in how *you* use the tool. Being explicit about it is one of the cheapest ways to bring clarity to a design, and to an interview.

Here is the whole picture around one system of record:

```d2
direction: right

classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

users: "End users" {class: client}
analysts: "Analysts &\ndata scientists" {class: client}

op: "Operational side (OLTP)" {
  app: "Backend service" {class: svc}
  sor: "Primary database\n(system of record)" {class: data}
  cache: "Cache\n(derived)" {class: data}
  idx: "Search index\n(derived)" {class: data}
}

etl: "ETL /\nevent stream" {class: async}

an: "Analytical side (OLAP)" {
  lake: "Data lake\n(raw files, derived)" {class: data}
  wh: "Data warehouse\n(derived)" {class: data}
}

users -> op.app: "point reads & writes"
op.app -> op.sor: "new facts written here first"
op.sor -> op.cache: "kept in sync" {style.stroke-dash: 4}
op.sor -> op.idx: "kept in sync" {style.stroke-dash: 4}
op.app -> op.cache: "fast reads"
op.app -> op.idx: "search"
op.sor -> etl: "extract"
etl -> an.lake: "load raw"
etl -> an.wh: "transform & load"
an.lake -> an.wh: "transform later (ELT)"
analysts -> an.wh: "ad-hoc scans & aggregates"
```

**Read the diagram from the middle out.**

Every new fact lands in the system of record first. On the operational side, the cache and the search index are derived copies shaped for fast reads. On the analytical side, *everything* is derived: the lake, the warehouse, and every report on top.

That one fact explains three useful properties:

- you can rebuild the warehouse after a disaster;
- analysts can't corrupt the truth;
- when the warehouse and the primary disagree, you already know which one is right.

**The dashed edges are the fine print.** Whenever the source changes, *something* must update every derived copy. Most databases assume they're the only database in the world, so keeping multiple systems consistent becomes your application's problem. A later module on event-driven architecture is devoted to exactly that job.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **Insight.** A well-designed system makes losing derived data *boring*. Ask what would happen if someone wiped a store:

- **A catastrophe?** It's a system of record. Protect it accordingly.
- **An inconvenience?** You rebuild the cache, re-index, or re-run the pipeline. It's derived, and you're free to reshape or replace it whenever a new read pattern shows up.
- **You can't say which?** Then you don't have an architecture yet.

</div>

### ☁️ Who builds it, who runs it: cloud vs self-hosting

**Every piece of your system involves two decisions: who *writes* the software, and who *deploys and operates* it.**

It's a bit like dinner. You can cook from scratch, buy a ready-made meal and heat it yourself, or eat at a restaurant where you only see the menu. Software has the same range:

- **Build and host it yourself:** custom code on machines you run.
- **Self-host off-the-shelf software:** open source or commercial, running on your own hardware (*on premises*) or on rented cloud VMs (*IaaS*, infrastructure as a service).
- **Use a fully managed service:** cloud services and SaaS that you touch only through an API.

The classic rule of thumb is to keep work in-house when it is your core competency and competitive advantage, and to outsource what's routine and commonplace. Nobody fabricates their own CPUs.

**The economics depend on your situation more than either vendor pitch admits.**

- **Predictable load and existing skills favor self-hosting.** If you already know how to operate a system, buying and running your own machines is often *cheaper* than cloud.
- **Missing skills favor a managed service.** It is usually faster and easier than building the expertise yourself, because hiring and training operations staff is expensive.
- **Scale of operation cuts both ways.** A provider running one service for thousands of customers builds up operational skill you can't match. Equally, it will not tune anything for *your* workload the way your own team could.
- **Elastic load is cloud's clearest win.** Analytics is the classic case: huge parallel bursts, then idle time. If you provision your own hardware for the peak, you pay for machines that sit idle. In the cloud, you give them back.

**Now the costs, stated as plainly as the benefits.**

- **You give up control.** You can only request missing features, and you can only wait out outages. Performance problems are hard even to diagnose when you can't see the metrics, logs, or internals.
- **You risk vendor lock-in.** If the provider raises prices, deprecates the product, or shuts down, you migrate on their schedule. Providers don't share standard APIs, which is exactly what makes that migration expensive. This is called **vendor lock-in**.
- **You take on geopolitical risk.** Sanctions can force a provider in another country to lock you out.
- **You extend trust.** You rely on the provider for your data's security and your compliance posture.

None of this makes cloud wrong. It makes cloud a *trade*, and some businesses rationally refuse it. High-frequency trading firms run their own hardware because microseconds of control matter more to them than elasticity.

**The cloud has also changed *how* systems are architected, not just who runs them. This is the expert end of the contrast.**

**Cloud-native** systems don't merely rent VMs. They build higher-level services out of lower-level ones. Object stores like S3 expose a narrow file API and hide the physical machines entirely. Snowflake, a warehouse, builds on S3, and other products build on Snowflake.

Two structural consequences are worth knowing early.

**1. Separation of storage and compute.** A traditional server owns its disks, and it gets durability from RAID (keeping redundant data across several disks). A cloud-native design treats a VM's local disk as a temporary cache and keeps durable data in dedicated storage services.

Even *"disks"* may be virtual. Services like EBS imitate a block device (blocks of typically 4 KiB) over the network. So every I/O is a network call, and it can fail in all the ways a network call can.

Size matters here too. Object stores prefer fairly large files (hundreds of kilobytes to gigabytes), and database values are much smaller. So cloud databases typically keep small values in one service and pack bulk data into object storage.

**2. Multitenancy.** Your data and computation share hardware with other customers', like apartments sharing one building. Sharing is what makes the economics work. It also demands careful engineering, so that one tenant can't hurt another's performance or security.

Cloud-native systems designed this way have shown real advantages: better performance on the same hardware, faster recovery from failure, and faster scaling.

**Operations doesn't disappear in the cloud; it changes shape.**

The DevOps/SRE philosophy favors automation over manual work, short-lived machines, frequent deploys, and learning from incidents. It pairs naturally with services that hide individual machines behind APIs and bill by usage. As DDIA puts it, *"capacity planning becomes financial planning, and performance optimization becomes cost optimization."*

Some work stays yours no matter what:

- choosing and integrating services (standards here are weak, so integration is real work);
- application security;
- tracking down the performance regressions and outages that no vendor dashboard will explain for you.

### 🕸️ Distribution is a cost you pay, not a goal

A **distributed system** is several machines cooperating over a network. Each participating process is called a *node*.

**Some forces genuinely leave you no choice:**

- **Nature of the application:** it is *inherently* distributed. Your users are on their own devices, talking over a network by definition.
- **Fault tolerance:** if one machine dies, another must carry on.
- **Scale:** data or load outgrows what one machine can hold or serve.
- **Geography:** users are worldwide, and you want servers near them.
- **Elasticity:** load swings, and you want capacity to follow it.
- **Specialized hardware:** parts of the workload need different machines, such as GPU boxes for ML next to disk-heavy storage nodes.
- **The law:** data-residency rules require a jurisdiction's data to stay inside it, which forces multiple locations.

All of these are real reasons.

**But notice what's *not* on that list: *"it's more modern,"* *"it's what big companies do."***

The moment you distribute, **you sign up for a new class of problems that single machines simply don't have**. Compare doing a job yourself with coordinating it by mail among ten people. Letters go missing, replies arrive late, and silence tells you nothing.

- **Requests can fail in unclear ways.** The network drops, or the remote service is overloaded or has crashed. When a request times out, you *do not know whether it happened*. Retrying blindly might apply it twice, so think about what that means for a payment.
- **Everything is slower.** A call to another service is dramatically slower than a function call. Moving large data across the network can cost more than the computation itself, so at volume it's often faster to bring the computation to the data.
- **More machines may not mean more speed.** Once coordination and data movement take their tax, **a single-threaded program on one computer can outperform a cluster with over 100 CPU cores**.
- **Debugging becomes archaeology.** You'll need dedicated *observability* tooling (OpenTelemetry, Zipkin, Jaeger) just to see which service called which, for what, and how long it took.
- **Consistency becomes your job.** When each service keeps its own database, keeping data consistent *across* services lands on your application. Distributed transactions exist, but microservice architectures rarely use them, because they undermine the independence that was the whole point.

**Meanwhile, the case for one machine keeps getting stronger.**

CPUs, memory, and disks keep growing larger, faster, and more reliable. Embedded single-node engines like SQLite and DuckDB now cover workloads that would have *"obviously"* needed a cluster a decade ago.

Hence this book's posture, which you should carry into every design and every interview:

```mermaid
flowchart TD
  F["<b>Forcing functions</b><br/>users on many devices · fault tolerance / availability ·<br/>data or load beyond one machine · geographic latency ·<br/>elasticity · specialized hardware · data-residency law"]
  Q{"Does at least one<br/>actually apply?"}
  S["<b>Stay single-node</b><br/>simpler, often cheaper, no partial failure —<br/>and hardware keeps getting bigger"]
  D["<b>Distribute — and budget for the costs</b><br/>requests that time out with unknown outcome ·<br/>network latency on every hop ·<br/>consistency across services becomes your problem ·<br/>observability tooling to debug any of it"]

  F --> Q
  Q -->|no| S
  Q -->|yes| D
```

> Most systems in this book *will* be distributed, because at real scale those forces are real. The point is the order of reasoning: requirements first, and distribution as a consequence you have priced in. **Never the other way around.**

### 🧩 Microservices and serverless, at a glance

**Microservices**

The dominant way to structure a distributed backend takes the client/server idea one step further.

With **microservices** (a refinement of what was once called service-oriented architecture), each service has one well-defined purpose, exposes an API that others call over the network, and belongs to one team responsible for it.

Services usually keep their *own* databases and share nothing. A shared database effectively makes its whole schema part of every service's API, which freezes it. It also lets one service's expensive queries slow down everyone else.

**What decomposition buys:**

- teams update their services independently instead of coordinating releases;
- each service gets hardware suited to it;
- internals hide behind the API, so a team can rewrite them freely.

**What it costs:**

One complex system becomes *many* systems.

- Testing needs a fleet of dependency services running.
- Every service needs its own deploy pipeline, resource tuning, log collection, monitoring, and on-call.
- Changing an API without breaking existing clients becomes a permanent discipline, which is what OpenAPI and gRPC schemas are for.

**DDIA's verdict is the one to remember.**

Microservices are *"primarily a technical solution to a people problem"*: they let many teams make progress without stepping on each other. In a large organization, that's valuable. In a small company with a handful of teams, it's overhead, and the simplest implementation that works is the better engineering.

**Serverless**

**Serverless** (function as a service) pushes the outsourcing one notch further. You no longer choose when to start and stop machines. The provider allocates and frees resources for each incoming request, and bills only while your code runs. It's the difference between owning a car and taking a taxi: you pay for the ride, not for the hours the car sits parked.

The costs are characteristic:

- limits on how long your code can run;
- restricted runtimes;
- cold starts, which are the delays when a request arrives and nothing is warm.

The name is marketing, not physics: every execution still runs on a server. The industry has also stretched *"serverless"* to mean little more than *"autoscaling with usage-based billing"* on products like BigQuery and hosted Kafka. So read the label, then ask what's actually being traded.

---

## ⚖️ Trade-offs

This table puts every contrast in the lesson into one place. It also shows the shape that every trade-off discussion should take, in this book and in your interviews: what an option gives you, what it costs, and when it's worth it.

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Separate analytical system (warehouse/lake) | Analysts query freely across all sources; schemas shaped for analysis | A second copy of everything; an ETL pipeline to build and operate; data lags the source | Analytical scans start hurting operational traffic, or data must be combined across silos |
| Derived data (cache, index, materialized view) | Fast reads; several viewpoints on one source of truth | Redundancy plus a sync obligation; staleness windows; rebuild machinery | The record's layout can't serve a read pattern you need |
| Managed cloud service | Elasticity; operational expertise you don't have to hire; metered billing | Control, debuggability, lock-in; trust and geopolitical exposure | Load is bursty or unpredictable; ops skills are scarce; speed matters |
| Self-hosting | Full control and workload-specific tuning; predictable cost at steady load | You own every failure at 3 a.m.; hiring and keeping the expertise | Load is steady and skills exist; special latency or hardware needs |
| Single-node system | Simplicity; no partial failure; often faster and cheaper than a small cluster | A ceiling on size, load, and availability | No forcing function applies — stay here as long as you can |
| Distributed system | Scale, fault tolerance, geographic latency, elasticity | Partial failure; unknown-outcome timeouts; cross-service consistency; observability tooling | A genuine forcing function (scale, availability, geography, law) applies |
| Microservices | Independent team progress; per-service hardware and deploys | Fleet-scale complexity: testing, deploy infra, monitoring, on-call, API evolution | Many teams block each other in one codebase |
| Serverless (FaaS) | Zero capacity management; pay only while code runs | Cold starts; execution limits; restricted runtimes; less control | Spiky or low-duty-cycle request handling; small teams |

---

## 🔢 Numbers that matter

DDIA's first chapter is deliberately qualitative, but the few numbers it does pin down are useful for judging scale:

- **Operational datasets: gigabytes to terabytes. Analytical datasets: terabytes to petabytes.** When someone says *"warehouse,"* think three orders of magnitude (about a thousand times) more history than the primary holds.
- **Object stores are built for files of hundreds of kilobytes to several gigabytes.** Virtual disks, by contrast, emulate ~4 KiB blocks, and database values are smaller still. This size mismatch is why cloud systems put metadata in a database and bulk data in object storage, a pattern you'll reuse in half the case studies.
- **A single-threaded program on one machine can outperform a cluster of 100+ CPU cores.** Coordination isn't free. Quote this the next time someone proposes a cluster by reflex.

One more number comes from interviews rather than from DDIA:

- **Interview calibration:** a mid-level candidate completes a design at roughly 80% breadth / 20% depth; a senior candidate at roughly 60/40. Depth is where trade-off reasoning shows.

Estimating load before choosing an architecture is a habit of its own, and it gets its own lesson: [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers). The latency ladder (how long common operations take, from fastest to slowest) is in [Latency, Throughput & Percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles).

---

## 🏭 In production

**You can read the whole operational/analytical divide off the market's shelf labels.**

- **Self-hosted OLTP:** MySQL, PostgreSQL, MongoDB.
- **Cloud-native OLTP:** AWS Aurora, Azure SQL DB Hyperscale, Google Cloud Spanner.
- **Self-hosted analytics:** Teradata, ClickHouse, Spark.
- **Cloud-native analytics:** Snowflake, BigQuery, Azure Synapse.

The same list shows services built on top of other services: Snowflake stores its data in S3. An entire connector industry (Fivetran, Airbyte, Singer) exists just to move data from operational SaaS silos into warehouses, which makes ETL a product category in its own right.

The loop closes with *reverse ETL*. Models trained on the analytical side get deployed back into operational systems, with tooling like TFX, Kubeflow, and MLflow, to serve recommendations and risk scores. That is derived data feeding user-facing requests. Real-time analytics engines (Pinot, Druid, ClickHouse) go further and serve aggregations directly to users, deliberately blurring the OLTP/OLAP line where the product demands it.

**The counter-currents are just as instructive.**

- High-frequency trading self-hosts on its own hardware, because full control over latency beats every cloud convenience.
- Enterprises treat vendor lock-in as a real architectural input. They even weigh geopolitical lock-out, where sanctions cut you off from a foreign provider.
- A quiet single-node renaissance is underway. Engines like DuckDB and SQLite absorb workloads that a decade of fashion said required clusters.

**One production force deserves special mention because architects keep discovering it too late: the law shapes architecture.**

Since 2018, GDPR (the EU's data-protection law, followed by laws like CCPA in California) has given people legal rights over data about them. Those rights reach into technical foundations. The *right to be forgotten* collides head-on with immutable, append-only logs, and with ML models already trained on the data to be erased. There is no official checklist of *"GDPR-compliant architectures"*: the regulation is deliberately technology-neutral, so the reasoning falls to you.

**The honest accounting:** the true cost of data is not the storage bill but the liability. That includes breach risk, fines, compelled disclosure, and real safety risk to users when their data reveals something dangerous to them.

*Data minimization* means not storing what you don't have a purpose for. It is a design stance, not just a compliance one. Audited standards like PCI DSS (for payment cards) and SOC 2 (for how a service provider handles customer data) are how the industry proves its posture to customers. This book covers these concerns in the case studies where they matter (retention, deletion, audit trails) rather than in a separate sermon.

---

## 🪤 Pitfalls & interview traps

**Best-practice cosplay.** You justify a component with *"it's industry standard"* or *"that's what Netflix uses."* The interviewer hears a lookup table, not an engineer. Every component must pay rent: say what it gives, what it costs, and which requirement demanded it.

**Premature distribution.** You propose Kafka, microservices, and three databases for a workload that one PostgreSQL instance would handle with room to spare. DDIA is blunt: a single machine is often simpler *and cheaper*, and microservices solve a people problem you may not have. The senior move is to name the force that makes you distribute. If there isn't one yet, say so, and design the seam where you'd split later.

**Treating a derived store as the record.** The cache *"has the data,"* so you serve reads from it. Months later it disagrees with the database, and someone *"fixes"* the database *from the cache*. That is backwards by definition. In every design, say out loud which store is the system of record.

**Analytics on the primary.** This is the opening story. The fix is a copy shaped for analysis, not more indexes, and not asking analysts to be careful.

**Retrying a timed-out write blindly.** A timeout means *unknown outcome*, not failure. Until you've made the operation idempotent (safe to apply more than once, covered in a later module), a retry is a bet on a double-charge.

**Assuming cloud is automatically cheaper.** With existing skills and steady load, self-hosting often wins on cost. And in the cloud, remember, performance optimization *is* cost optimization.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The "which is best?" trap.** Interviewers ask "SQL or NoSQL?", "monolith or microservices?", "cloud or on-prem?" precisely *because* the questions are malformed. They're testing whether you reach for requirements or for fashion, so answering with a brand name first is the yellow flag.

The winning shape is always the same: state the workload, name the trade, then commit to a choice and own its costs.

Candidates rarely fail for missing a fact; they fail by never structuring the problem. Over-engineering an unimportant corner reads as poor judgment, not expertise.

</div>

---

## 📘 How this book works

**You've just experienced the template every lesson follows:**

1. a concrete failure first;
2. intuition before formalism;
3. the mechanism, with a rendered diagram;
4. an explicit trade-off table;
5. real numbers;
6. how industry actually runs it;
7. the traps, with quizzes at the end.

Every lesson ramps **beginner → expert** inside itself. The opening assumes nothing, and the closing sections are senior-interview grade. When we simplify something, we *name* the simplification, as you saw with *"transaction"* above.

**The prose follows three source rules.**

- Correctness of data-systems claims follows *Designing Data-Intensive Applications* (2nd ed.), with page-cited sources at the foot of each lesson.
- Interview framing (what to emphasize, how deep to go, how the 45 minutes actually flow) is this book's own synthesis, calibrated against how real interviews are actually run and scored.
- Anything web-sourced is flagged inline. Anything unverifiable is flagged, not asserted.

**Reading paths:**

- **New to all of this?** Read front to back. The next lesson, [Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements), turns today's vague *"fast and reliable"* into vocabulary you can design against. The module then builds through [Latency, Throughput & Percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles), [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers), [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials), and [API Design](/synapse/system-design-from-first-principles/foundations/api-design) to [The Interview at 10,000 Feet](/synapse/system-design-from-first-principles/foundations/the-interview-at-10000-feet).
- **Interview on a deadline?** Read Foundations, skim Patterns, then drill Case Studies with the Interview Playbook open.
- **Already running systems for a living?** Distributed Data and Production Engineering are where this book earns its keep.

---

## ✅ Check yourself

```quiz
{"prompt": "An analyst's year-long revenue scan keeps timing out the checkout flow that shares the primary database. What is the standard fix?", "options": ["Copy the data into a separate analytical store (via ETL) and point analysts there", "Add an index on the primary database for every query analysts write", "Shard the primary database across more machines so the scans finish faster", "Schedule analyst queries for nighttime and hope traffic stays low"], "answer": "Copy the data into a separate analytical store (via ETL) and point analysts there"}
```

```quiz
{"prompt": "You put a cache in front of the product database. Which new obligation did you just take on?", "options": ["A process that updates or invalidates the cache whenever the source data changes", "Nothing — a cache is a free performance win", "Promoting the cache to system of record, since it now serves most reads", "Rewriting the database schema to match the cache's layout"], "answer": "A process that updates or invalidates the cache whenever the source data changes"}
```

```quiz
{"prompt": "Your whole workload fits comfortably on one machine. Which requirement would still force a distributed design?", "options": ["A law requiring EU users' data to be stored and processed inside the EU while you also serve other regions", "A team preference for smaller code repositories", "A wish to adopt a container orchestrator", "A read-heavy workload of a few gigabytes"], "answer": "A law requiring EU users' data to be stored and processed inside the EU while you also serve other regions"}
```

```quiz
{"prompt": "A write request to a remote payment service times out. What do you actually know about that write?", "options": ["Nothing — it may or may not have been applied, so a blind retry could double-charge", "It failed, so it is always safe to retry", "It succeeded, and only the acknowledgment was lost", "The network is down, so all later writes will fail too"], "answer": "Nothing — it may or may not have been applied, so a blind retry could double-charge"}
```

**1.** Your four-engineer startup serves steady, modest traffic. A teammate proposes splitting the backend into twelve microservices *"so we're ready to scale."* Argue for the monolith (one application, deployed as a single unit) on a single well-provisioned machine, and name the two signals that would later justify revisiting.

<details><summary>Answer</summary>

Microservices are primarily a solution to a *people* problem: they let many teams progress without coordinating. With four engineers, you don't have that problem. You'd pay all the costs and collect none of the benefit:

- a deploy pipeline, monitoring, and on-call for every service;
- cross-service testing and API-evolution discipline;
- the distributed-systems tax of partial failure and unknown-outcome timeouts.

A single node is simpler and often cheaper. It avoids cross-service consistency problems entirely, and modern hardware gives it a long runway.

Revisit the decision when one of two signals appears:

- (a) the organization grows enough that teams genuinely block each other in one codebase; or
- (b) a real forcing function appears: load or data beyond one machine, an availability target one machine can't meet, geographic latency, or data-residency law.

</details>

**2.** Explain why a data warehouse is a *derived* data system, and what that classification buys you operationally.

<details><summary>Answer</summary>

The warehouse holds a read-only copy of data extracted (via ETL) from the operational systems of record. It is produced by transforming other systems' data, which is the definition of derived. Three operational consequences follow:

- **You can rebuild it.** If the warehouse is lost or a transformation goes wrong, you regenerate it from the sources. Losing it is an inconvenience, not a catastrophe.
- **Analysts can't corrupt the truth.** Their queries never touch the authoritative data, so you can give them free rein with arbitrary SQL.
- **Disagreements have an automatic verdict.** The system of record is correct by definition, so when the warehouse and the primary differ, you debug the pipeline, not the source.

</details>

**3.** Your analytics workload is intensely bursty; your OLTP database runs at a steady, predictable load and your team has years of experience operating it. Make the honest case for splitting the deployment: analytics in the cloud, OLTP self-hosted.

<details><summary>Answer</summary>

**Cloud economics favor the bursty half.** Elasticity means you rent a large fleet for the heavy parallel queries and return it when idle, instead of owning peak capacity that sits unused.

**Self-hosting favors the steady half.** With predictable load and existing operational skill, owning the machines is often cheaper, and you keep full control and workload-specific tuning.

Each side has honest caveats:

- The cloud half costs you control, debuggability, and some lock-in. Its operations work doesn't drop to zero; it becomes service integration and cost optimization.
- The self-hosted half only stays cheap as long as the team's expertise persists. Hiring and retaining that skill is part of its true price.

</details>

---

## 🔬 PoC — Proof of concepts

There is no program to run for a *way of thinking*, so here the *"proof"* is a set of well-known
references that put trade-off reasoning to work in real engineering:

- [Choose Boring Technology](https://boringtechnology.club/) — Dan McKinley's essay on spending
  *"innovation tokens"* deliberately. It is the sharpest argument for the conservative side of most
  trade-offs, with the Etsy story to back it.
- [Architecture Decision Records](https://github.com/joelparkerhenderson/architecture-decision-record)
  — templates and hundreds of worked examples for writing a decision down *with its context and
  consequences*, which is the discipline this lesson is really about.
- [System Design Primer](https://github.com/donnemartin/system-design-primer) — the recurring
  trade-off tables (SQL vs NoSQL, consistency vs availability, latency vs throughput), collected and
  cross-referenced in one place.

---

## 📚 Sources

- DDIA2 ch. 1 pp. 1–3 (trade-off thesis; data-intensive applications; building blocks; frontend/backend/stateless terminology)
- DDIA2 ch. 1 pp. 3–11 (operational vs analytical systems; OLTP/OLAP; warehouses, ETL/ELT, lakes, HTAP, real-time analytics; systems of record vs derived data)
- DDIA2 ch. 1 pp. 12–18 (cloud vs self-hosting; cloud-native layering; separation of storage and compute; multitenancy; operations in the cloud era)
- DDIA2 ch. 1 pp. 19–23 (distributed vs single-node; problems with distribution; microservices and serverless)
- DDIA2 ch. 1 pp. 24–25 (data systems, law, and society; right to be forgotten; data minimization; PCI/SOC 2)
