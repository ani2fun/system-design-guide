---
title: "Glossary"
summary: "Fast lookup for the load-bearing terms this book uses, each linked to the lesson that teaches it."
essential: false
---

# 📖 Glossary

These are the terms that this book uses most, from storage to consensus to running systems in production. Each entry gives you a short definition in plain words, and a `→` link to the lesson that explains it properly, with the mechanism, the trade-offs, and the numbers. The terms are grouped by theme, and listed roughly alphabetically within each group.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📖 This is a reference, not a lesson. The definitions are short on purpose. The linked lesson has the full meaning, the exceptions, and the places where the short version is too simple.

</div>

## 🧭 Foundations & data models

- **API gateway** — the single front door to your system. It receives client requests, handles shared jobs (sign-in, rate limits, routing), and passes them on to services. → [Load balancing & gateways](/synapse/system-design-from-first-principles/building-blocks/load-balancing-and-gateways)
- **Back-of-the-envelope estimation** — rough math that sizes a design (requests per second, storage, bandwidth) before you commit to it. → [Estimation & the numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers)
- **Column-oriented (columnar) storage** — storing all values of one column together, instead of all values of one row. Big analytical scans then read only the columns that they need. → [Analytics & column stores](/synapse/system-design-from-first-principles/data-foundations/analytics-and-column-stores)
- **Data lake** — one central place for raw copies of any data that might be useful. It's stored as files, and nobody imposes a structure until someone reads it. → [Analytics & column stores](/synapse/system-design-from-first-principles/data-foundations/analytics-and-column-stores)
- **Data warehouse** — a separate, read-only database with copies of your operational data, where analysts can run heavy queries without slowing down the live system. → [Analytics & column stores](/synapse/system-design-from-first-principles/data-foundations/analytics-and-column-stores)
- **Denormalization** — storing the same information in several places on purpose, so that reads don't need joins. Writes cost more, and the copies can disagree. → [Data models](/synapse/system-design-from-first-principles/data-foundations/data-models)
- **Derived data** — data that you can rebuild from a source of truth, such as a cache, an index, a materialized view, or a machine-learning model. → [Data models](/synapse/system-design-from-first-principles/data-foundations/data-models)
- **Encoding (serialization)** — turning data in memory into a sequence of bytes that you can store or send. Decoding is the reverse. → [Encoding & evolution](/synapse/system-design-from-first-principles/data-foundations/encoding-and-evolution)
- **Event log** — a list of events that only grows. Each event has a time, stands on its own, and never changes. → [Data models](/synapse/system-design-from-first-principles/data-foundations/data-models)
- **Forward / backward compatibility** — backward means that new code can read old data. Forward means that old code can read new data. You need both to deploy without downtime. → [Encoding & evolution](/synapse/system-design-from-first-principles/data-foundations/encoding-and-evolution)
- **Functional vs. nonfunctional requirements** — what the system must *do* (its features), versus what it must *be* (fast, reliable, secure, able to grow). → [Nonfunctional requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements)
- **Latency vs. throughput** — latency is how long one request takes. Throughput is how many requests per second the system handles. → [Latency, throughput & percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles)
- **Materialized view** — a query result that you compute in advance, store, and keep up to date. Reads get cheap, and writes do more work. → [Data models](/synapse/system-design-from-first-principles/data-foundations/data-models)
- **Normalization** — storing each fact in exactly one place, and referring to it by ID everywhere else. A change then touches one row. → [Data models](/synapse/system-design-from-first-principles/data-foundations/data-models)
- **OLTP vs. OLAP** — online transaction processing means many small, quick reads and writes, like placing an order. Online analytical processing means scanning many rows to answer a business question. → [Data models](/synapse/system-design-from-first-principles/data-foundations/data-models)
- **Percentile / tail latency** — p50, p95, and p99 are the times within which 50%, 95%, and 99% of requests finish. The high ones, *"the tail,"* are the slow requests that frustrate people. → [Latency, throughput & percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles)
- **REST vs. RPC** — REST models things as resources, with URLs and HTTP verbs. RPC makes a call to another machine look like a local function call. → [API design](/synapse/system-design-from-first-principles/foundations/api-design)
- **Schema-on-read vs. schema-on-write** — either you interpret the structure when you read the data (flexible), or you enforce it when you write (checked). → [Data models](/synapse/system-design-from-first-principles/data-foundations/data-models)
- **Schema evolution** — changing the structure of your data over time, while old and new code can still read each other's data. → [Encoding & evolution](/synapse/system-design-from-first-principles/data-foundations/encoding-and-evolution)
- **Shared-nothing architecture** — scaling out over independent machines that share no memory or disk, and coordinate only over the network. → [Nonfunctional requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements)
- **Tail-latency amplification** — the more calls one request makes, the more likely it is that at least one is slow, and the request has to wait for the slowest. → [Latency, throughput & percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles)
- **Vertical vs. horizontal scaling** — scaling up means a bigger machine. Scaling out means more machines. → [Nonfunctional requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements)

---

## 🗄️ Storage & indexing

- **B-tree** — an index made of fixed-size pages, arranged as a balanced tree and updated in place. It's the default index in most relational databases. → [Storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines)
- **Bloom filter** — a small, fast check that answers *"definitely not here"* or *"probably here."* It lets you skip pointless disk reads. → [Storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) · [Bloom filters](/synapse/system-design-from-first-principles/reference/bloom-filters)
- **Clustered / covering index** — a clustered index stores the whole row inside the index. A covering index stores just enough extra columns to answer a query by itself. → [Indexing](/synapse/system-design-from-first-principles/data-foundations/indexing)
- **Compaction** — a background job that merges storage files, and throws away values that were overwritten or deleted. → [Storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines)
- **Geohash** — a short text code for a location. Places whose codes start the same way are close together, so you can find what's nearby with a simple range lookup. (Two close places can still have different codes, if they sit on either side of a cell's edge.) → [Specialized Stores: Geo, Time-series & Vectors](/synapse/system-design-from-first-principles/building-blocks/specialized-stores)
- **Inverted index** — a list from each word to the documents that contain it, like the index at the back of a book. It powers text search. → [Search](/synapse/system-design-from-first-principles/building-blocks/search)
- **LSM-tree** — a storage design that collects writes in memory, writes them out as sorted files that never change, and merges those files later. It's built for fast writes. → [Storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines)
- **Memtable** — the sorted structure in memory that holds new writes, before an LSM-tree writes them to disk. → [Storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines)
- **Page** — the fixed-size block (traditionally ~4 KiB) that a B-tree reads and writes as a unit. → [Storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines)
- **Secondary index** — an extra index on a column other than the primary key, so queries can find rows in other ways. → [Indexing](/synapse/system-design-from-first-principles/data-foundations/indexing)
- **SSTable (Sorted String Table)** — a file of key-value pairs, sorted by key, that never changes. Each key appears once. → [Storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines)
- **Tombstone** — a marker that says *"this key was deleted."* Compaction uses it to throw away the old values. → [Storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines)
- **Vector embedding / vector index** — a list of numbers that captures the meaning of an item, so that similar items sit close together. A vector index (IVF, HNSW) finds the approximate nearest ones quickly. → [Specialized stores](/synapse/system-design-from-first-principles/building-blocks/specialized-stores)
- **WAL (write-ahead log)** — a file that only grows, where the database records each change *before* it applies it. After a crash, it replays the log. → [Storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines)
- **Write / read amplification** — how many bytes the disk really writes (or reads) for each byte that you asked for. It's a key trade-off between storage engines. → [Storage engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines)

---

## 🔁 Replication & partitioning

- **Anti-entropy** — a background job that keeps comparing replicas, and copies over whatever is missing. → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Consistent hashing** — a way to spread keys evenly over machines, so that only a few keys move when you add or remove one. → [Sharding & consistent hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing)
- **CRDT (conflict-free replicated data type)** — a data type whose copies can change independently, and always merge to the same result, with no coordination. → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Eventual consistency** — replicas may lag behind, but once writes stop, they all end up the same. → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Failover** — when the leader dies, promoting a follower to take its place, and pointing everyone to it. → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Hinted handoff** — when a replica is down, another machine holds its writes, and hands them over when it returns. It's like a neighbor taking in your mail. → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Hot key / hot shard** — one key (such as a celebrity's account) or one shard that gets far more traffic than the rest. → [Sharding & consistent hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing)
- **Leader / follower** — the leader accepts writes, and sends its log of changes to the followers. They apply it, and can serve reads. → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Leaderless replication** — any replica can accept a write, in no fixed order. Quorums and read repair bring the copies back together. (Dynamo-style.) → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Monotonic reads** — once you've seen something, you never see an older state on your next read. Time doesn't run backward for you. → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Multi-leader replication** — more than one machine accepts writes, so you need a way to resolve conflicts between them. → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Partition key** — the value that decides which shard a record goes to. Records with the same key live together. → [Sharding & consistent hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing)
- **Quorum (w + r > n)** — with *n* replicas, you write to *w* and read from *r*, and make sure that the two groups overlap. A read then normally meets at least one copy with the latest write. (Edge cases remain.) → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Read-your-writes (read-after-write)** — after you change something, you always see your own change. → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Read repair** — a client reads from several replicas, notices that one is out of date, and writes the newer value back to it. → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Replication lag** — how long it takes a write on the leader to appear on a follower. → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Resharding / rebalancing** — moving shards between machines when the cluster or the data grows, while moving as little as possible. → [Sharding & consistent hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing)
- **Shard (partition)** — one slice of the data, which works like a small database of its own. Each record belongs to exactly one shard. → [Sharding & consistent hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing)
- **Sharding** — splitting data over several machines by a partition key, so each one stores and serves only a slice. → [Sharding & consistent hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing)
- **Skew** — an uneven split, where some shards hold more data or get more traffic than others. It defeats the point of sharding. → [Sharding & consistent hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing)
- **Sloppy quorum** — when the usual replicas are down, writes go to any machines that you can reach. You stay available, and give up some consistency. → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Split brain** — two machines both believe that they're the leader, and make conflicting decisions. → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Synchronous vs. asynchronous replication** — either the leader waits for a follower to confirm (safer, slower), or it doesn't (faster, but a failover can lose recent writes). → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- **Version vector** — a set of counters, one per replica, stored with a value. It tells you whether one write came after another, or whether they happened independently. → [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)

---

## 🔒 Transactions & consistency

- **2PC (two-phase commit)** — a coordinator first asks every machine *"can you commit?"*, and then tells them all to commit or abort. It makes a transaction over several machines all-or-nothing. → [Distributed transactions](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions)
- **ACID** — the four promises of a transaction: Atomicity, Consistency, Isolation, and Durability. → [Transactions & isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- **Atomicity** — a transaction applies all of its writes, or none of them. → [Transactions & isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- **CAP theorem** — when the network splits, a system must choose. It stays consistent and refuses some requests, or it stays available and may return old data. → [CAP & PACELC, honestly](/synapse/system-design-from-first-principles/distributed-data/cap-and-pacelc-honestly)
- **Compare-and-set (CAS) / optimistic locking** — write a value only if it hasn't changed since you read it. If it has, somebody else got there first, and you try again. → [Transactions & isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- **Dirty read / dirty write** — reading, or overwriting, something that another transaction has written but not yet committed. → [Transactions & isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- **Distributed transaction** — a transaction that involves several machines or shards, and needs a protocol to make them all commit or all abort. → [Distributed transactions](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions)
- **Isolation level** — how well the database protects transactions that run at the same time from each other. Common levels are read committed, snapshot isolation, and serializable. → [Transactions & isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- **Linearizability** — the system behaves as if there were only one copy of the data. Once a write is done, everyone sees it. → [Linearizability & ordering](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering)
- **Lost update** — two people read a value, both change it, and both write it back. One change silently disappears. → [Transactions & isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- **MVCC (multi-version concurrency control)** — the database keeps several versions of a row, so each transaction reads a steady snapshot, and readers and writers don't block each other. → [Transactions & isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- **PACELC** — CAP, extended. During a **P**artition, trade **A**vailability against **C**onsistency. **E**lse (the rest of the time), trade **L**atency against **C**onsistency. → [CAP & PACELC, honestly](/synapse/system-design-from-first-principles/distributed-data/cap-and-pacelc-honestly)
- **Phantom** — a write in one transaction changes which rows match a search in another. → [Transactions & isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- **Read committed** — an isolation level that promises no dirty reads and no dirty writes. → [Transactions & isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- **Repeatable read** — a level in the SQL standard whose real meaning differs between databases. It often means snapshot isolation. → [Transactions & isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- **Serializability** — the strongest isolation level. Transactions may run at the same time, but the result is as if they had run one after another, in *some* order. → [Transactions & isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- **Snapshot isolation** — each transaction sees the data as it was when the transaction started. Databases usually build it with MVCC. → [Transactions & isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- **Strict serializability** — serializability plus linearizability: one after another, *and* in the order in which things really happened. → [Linearizability & ordering](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering)
- **Two-phase locking (2PL)** — a way to get serializability. Transactions take locks on what they read and write, and hold them until they finish. → [Transactions & isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- **Write skew** — two transactions read the same data, and each changes a different row. Each change is fine alone. Together they break a rule, such as *"at least one doctor must be on call."* → [Transactions & isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- **XA** — a standard interface for running two-phase commit across different systems, such as a database and a message broker. → [Distributed transactions](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions)

---

## 🗳️ Consensus & coordination

- **Byzantine fault** — a machine that doesn't just crash, but lies: it sends wrong or corrupted answers. → [Faults, clocks & time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time)
- **Clock drift** — every computer's clock runs slightly fast or slow. Clocks move apart, so you can't trust them to decide which event came first. → [Faults, clocks & time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time)
- **Consensus** — getting several machines to agree on one value, even when some of them fail. It's the core of safe leader election. → [Consensus & coordination](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination)
- **Coordination service** — a small, reliable system built on consensus (ZooKeeper, etcd, Consul) that gives other services locks, leases, leader election, and failure detection. → [Consensus & coordination](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination)
- **Epoch (term / ballot / view)** — an election number that only goes up. Within one epoch, there's at most one leader. → [Consensus & coordination](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination)
- **Fencing token** — a number that goes up each time a lock is granted. Storage rejects any write with a lower number than one it has already seen. → [Faults, clocks & time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time)
- **Fencing** — cutting off a former leader or lock holder, so it can't do any damage. → [Faults, clocks & time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time)
- **FLP result** — a proof that no deterministic algorithm can always reach consensus if a single machine may crash, and messages can take any amount of time. (Real systems get around it with timeouts.) → [Consensus & coordination](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination)
- **Happens-before** — A happens before B if A could have influenced B. If neither could have influenced the other, they're concurrent. → [Linearizability & ordering](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering)
- **Lamport clock** — a counter combined with a machine ID. It puts all events in one order that respects cause and effect. → [Linearizability & ordering](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering)
- **Lease** — a lock that expires. If the holder stops renewing it, someone else can take it. → [Consensus & coordination](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination)
- **Logical clock** — a counter that orders events by cause and effect, not by the time of day. → [Linearizability & ordering](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering)
- **Monotonic vs. wall-clock time** — a monotonic clock only moves forward, so use it to measure how long something took. A wall clock tells the time of day, and it can jump backward. → [Faults, clocks & time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time)
- **Network partition** — a fault that cuts part of the network off from the rest, while both sides keep running. → [Faults, clocks & time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time)
- **State machine replication** — every machine applies the same operations in the same order, so they all end up in the same state. → [Consensus & coordination](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination)
- **Total order broadcast** — every machine receives the same messages in the same order. It's equivalent to consensus, and it's the basis of a shared log. → [Consensus & coordination](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination)
- **Vector clock** — a set of counters, one per machine, that shows whether two events were concurrent. → [Linearizability & ordering](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering)
- **Zombie** — a machine that lost its lease or lock, doesn't know it yet, and still acts as if it were in charge. → [Faults, clocks & time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time)

---

## 🧱 Infrastructure building blocks

- **Acknowledgment** — a consumer telling the broker *"I'm done with this message,"* so the broker can remove it or move on. → [Queues & brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers)
- **Backpressure** — a busy component tells the ones before it to slow down, instead of dropping work or letting it pile up. → [Stream processing](/synapse/system-design-from-first-principles/building-blocks/stream-processing)
- **Cache-aside (lazy loading)** — the application checks the cache first. If the data isn't there, it reads the database, and puts the result in the cache itself. → [Caching](/synapse/system-design-from-first-principles/building-blocks/caching)
- **CDN (content delivery network)** — servers around the world that keep copies of your content close to users. Pages load faster, and your own servers do less. → [CDN & edge](/synapse/system-design-from-first-principles/building-blocks/cdn-and-edge)
- **Consumer group** — a team of consumers that share the messages of a topic between them. Every group gets the full stream. → [Queues & brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers)
- **Dead-letter queue (DLQ)** — a side queue for messages that keep failing, so they stop holding up the rest. → [Queues & brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers)
- **Edge / point of presence (PoP)** — a location near users, where a CDN answers requests or runs code far from your main servers. → [CDN & edge](/synapse/system-design-from-first-principles/building-blocks/cdn-and-edge)
- **Event time vs. processing time** — when something really happened, versus when your system got around to it. Delays pull the two apart. → [Stream processing](/synapse/system-design-from-first-principles/building-blocks/stream-processing)
- **Load balancer** — spreads incoming requests over several servers, for more capacity and to survive failures. → [Load balancing & gateways](/synapse/system-design-from-first-principles/building-blocks/load-balancing-and-gateways)
- **Message broker** — a server that keeps messages between the programs that send them and the ones that process them, so neither has to wait for the other (Kafka, RabbitMQ, SQS). → [Queues & brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers)
- **Object storage / blob store** — a service for large files (S3, GCS, Azure Blob). You store and fetch each file by its name, and you replace files instead of editing them. → [Object storage & blobs](/synapse/system-design-from-first-principles/building-blocks/object-storage-and-blobs)
- **Offset** — the position number of a message in a log. Consumers remember how far they've read, like a bookmark. → [Queues & brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers)
- **Presigned URL** — a signed link that works for a limited time. With it, a client can upload or download a file directly from object storage, without going through your servers. → [Object storage & blobs](/synapse/system-design-from-first-principles/building-blocks/object-storage-and-blobs)
- **Thundering herd (cache stampede)** — a popular cache entry expires, and many requests all go to the database at the same moment to rebuild it. → [Caching](/synapse/system-design-from-first-principles/building-blocks/caching)
- **TTL (time to live)** — how long an entry is valid. After that, it counts as expired. → [Caching](/synapse/system-design-from-first-principles/building-blocks/caching)
- **Tumbling / hopping / sliding / session window** — ways to group events by time: fixed blocks with no overlap, fixed blocks that overlap, a window that moves with each event, or a burst of activity that ends after a quiet period. → [Stream processing](/synapse/system-design-from-first-principles/building-blocks/stream-processing)
- **Watermark** — a moving marker that says *"we've probably seen every event up to this time,"* so you can close the window. → [Stream processing](/synapse/system-design-from-first-principles/building-blocks/stream-processing)
- **WebSockets / SSE** — connections that stay open, so the server can push updates. WebSockets carry messages both ways. Server-sent events go only from server to client. → [Real-time delivery](/synapse/system-design-from-first-principles/building-blocks/realtime-delivery)
- **Write-through / write-behind** — write-through updates the cache and the database together. Write-behind updates the cache first, and the database a little later. → [Caching](/synapse/system-design-from-first-principles/building-blocks/caching)

---

## 🧩 Patterns

- **At-least-once delivery** — a message never gets lost, but it may arrive more than once. So consumers must be idempotent. → [Idempotency & exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once)
- **Change data capture (CDC)** — watching every change in a database, and sending it out as a stream, so other systems stay up to date. → [Event-driven: CQRS, outbox, CDC](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc)
- **Compensation (compensating transaction)** — a later action that undoes an earlier step, when a process with several steps fails halfway. Think of a refund. → [Multi-step processes & sagas](/synapse/system-design-from-first-principles/patterns/multi-step-processes-and-sagas)
- **Contention** — many operations want the same thing at the same time, so they have to wait for each other. → [Dealing with contention](/synapse/system-design-from-first-principles/patterns/dealing-with-contention)
- **CQRS (command query responsibility segregation)** — using one model for writes and another for reads. The read model is built from the writes. → [Event-driven: CQRS, outbox, CDC](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc)
- **Event sourcing** — the log of events *is* the source of truth, and you work out the current state from it. A bank statement works that way. → [Event-driven: CQRS, outbox, CDC](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc)
- **Exactly-once (effectively-once)** — the result looks as if each message was processed exactly once, even though some were retried. → [Idempotency & exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once)
- **Fan-in** — many sources feed into one consumer or one total. → [Fan-out: push vs. pull](/synapse/system-design-from-first-principles/patterns/fan-out-push-vs-pull)
- **Fan-out (on write vs. on read)** — either you copy a new post into every follower's feed when it's written, or you collect the posts when someone opens their feed. → [Fan-out: push vs. pull](/synapse/system-design-from-first-principles/patterns/fan-out-push-vs-pull)
- **Idempotency** — doing something several times has the same effect as doing it once. An elevator button works that way. → [Idempotency & exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once)
- **Idempotency key** — a unique ID that the client sends with a request, so the server can recognize a retry. → [Idempotency & exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once)
- **Long-running task** — work that's too slow to do while the user waits. You put it on a queue, a worker does it, and the user checks on it later. → [Long-running tasks](/synapse/system-design-from-first-principles/patterns/long-running-tasks)
- **Outbox pattern** — you save an event in an *"outbox"* table, in the same transaction as the data that changed. A separate process then publishes it, so the two can't disagree. → [Event-driven: CQRS, outbox, CDC](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc)
- **Saga** — a process over several services, where each step has an undo step. If one fails, you undo the ones before it. → [Multi-step processes & sagas](/synapse/system-design-from-first-principles/patterns/multi-step-processes-and-sagas)
- **Scaling reads** — handling more reads with replicas, caches, and data prepared for reading. → [Scaling reads](/synapse/system-design-from-first-principles/patterns/scaling-reads)
- **Scaling writes** — handling more writes with sharding, batching, and storage that's built for writing. → [Scaling writes](/synapse/system-design-from-first-principles/patterns/scaling-writes)

---

## 🏭 Production & operations

- **Autoscaling** — adding and removing machines automatically as load changes. → [Capacity & autoscaling](/synapse/system-design-from-first-principles/production-engineering/capacity-and-autoscaling)
- **Blast radius** — how far the damage from one failure can spread. Good designs keep it small on purpose. → [Resilience & incidents](/synapse/system-design-from-first-principles/production-engineering/resilience-and-incidents)
- **Blue-green deployment** — running two identical environments, and switching all traffic from the old one (blue) to the new one (green) at once. You can switch back just as fast. → [Deployment strategies](/synapse/system-design-from-first-principles/production-engineering/deployment-strategies)
- **Bulkhead** — dividing resources into separate compartments, so that one failure can't sink everything. The name comes from ships. → [Resilience & incidents](/synapse/system-design-from-first-principles/production-engineering/resilience-and-incidents)
- **Canary** — sending a small share of traffic to a new version first, and going on only if it looks healthy. → [Deployment strategies](/synapse/system-design-from-first-principles/production-engineering/deployment-strategies)
- **Chaos engineering** — breaking things on purpose, often in production, to check that the system can take it. → [Resilience & incidents](/synapse/system-design-from-first-principles/production-engineering/resilience-and-incidents)
- **Circuit breaker** — a guard that stops calling a service that keeps failing, and gives it time to recover. → [Resilience & incidents](/synapse/system-design-from-first-principles/production-engineering/resilience-and-incidents)
- **Error budget** — how much failure your SLO allows. A target of 99.9% leaves 0.1% to spend on changes and risk. → [Observability](/synapse/system-design-from-first-principles/production-engineering/observability)
- **Expand / contract (parallel-change) migration** — changing a database in small, safe steps: add the new form, move over, then remove the old one. No step needs downtime. → [Deployment strategies](/synapse/system-design-from-first-principles/production-engineering/deployment-strategies)
- **JWT (JSON Web Token)** — a signed token that says who you are and what you may do. A service can check it without looking up a session. → [Authentication & authorization](/synapse/system-design-from-first-principles/production-engineering/authn-authz)
- **Load shedding** — when a server is close to overload, it rejects some requests on purpose, so it can still serve the others. → [Resilience & incidents](/synapse/system-design-from-first-principles/production-engineering/resilience-and-incidents)
- **OAuth / OIDC** — OAuth 2.0 lets one app access another on your behalf, without your password. OpenID Connect adds *who you are*, so you can use it to log in. → [Authentication & authorization](/synapse/system-design-from-first-principles/production-engineering/authn-authz)
- **Observability** — collecting metrics, logs, and traces, so you can ask new questions about a running system. → [Observability](/synapse/system-design-from-first-principles/production-engineering/observability)
- **Rate limiting** — limiting how many requests a client can make in a period of time, to protect a service. → [Rate limiter](/synapse/system-design-from-first-principles/case-studies/rate-limiter)
- **RBAC (role-based access control)** — you give permissions to roles, and roles to people, instead of giving permissions to each person. → [Authentication & authorization](/synapse/system-design-from-first-principles/production-engineering/authn-authz)
- **Retry storm** — many clients time out, and all retry at once. The extra traffic often finishes off a service that was already struggling. → [Resilience & incidents](/synapse/system-design-from-first-principles/production-engineering/resilience-and-incidents)
- **Rolling upgrade** — deploying a new version to a few machines at a time, while the others keep serving. → [Deployment strategies](/synapse/system-design-from-first-principles/production-engineering/deployment-strategies)
- **Service discovery** — how a client finds the current address of the service that it needs. → [Service discovery & mesh](/synapse/system-design-from-first-principles/production-engineering/service-discovery-and-mesh)
- **Service mesh** — a layer of small proxies that handles the traffic between services: finding each other, retries, encryption, and measurements. → [Service discovery & mesh](/synapse/system-design-from-first-principles/production-engineering/service-discovery-and-mesh)
- **Sidecar** — a helper process that runs next to a service, and takes care of shared jobs, such as proxying and metrics. → [Service discovery & mesh](/synapse/system-design-from-first-principles/production-engineering/service-discovery-and-mesh)
- **SLI / SLO / SLA** — an indicator is what you measure, an objective is your target for it, and an agreement is a contract with consequences if you miss it. → [Observability](/synapse/system-design-from-first-principles/production-engineering/observability)

## PoC — Proof of concepts

If a term is still fuzzy, these explain it in more depth, often with a diagram:

- [System Design Primer](https://github.com/donnemartin/system-design-primer) — a broad glossary of
  the same vocabulary, each term tied to where it is used.
- [Jepsen — consistency models](https://jepsen.io/consistency) — the precise, formal definitions for
  the consistency and isolation terms, which are the ones most often used loosely.
- [awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) —
  a term-by-term index into deeper material when a one-line definition is not enough.

## Sources

The definitions are short paraphrases, based on *Designing Data-Intensive Applications* (2nd ed.) and on this book's own lessons. Each entry links to the lesson that explains the idea in full, and that lesson lists its sources, with page numbers.
