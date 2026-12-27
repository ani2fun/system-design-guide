---
title: "Networking Essentials"
summary: "The slice of networking a system designer actually uses — TCP vs UDP, TLS and DNS costs, HTTP/2 and QUIC, connection reuse, and what an unreliable network really guarantees."
essential: true
---

# Networking Essentials

> **Prerequisites:** [Thinking in Trade-offs](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs)
> **You'll be able to:** trace every round trip in an HTTPS request and name the cache that removes each one; choose between TCP, UDP, and QUIC and defend the default; reason about timeouts on a network that guarantees nothing.

---

## 🧨 The problem

### Latency you don't measure

Your service is fast.

The profiler says the handler runs in five milliseconds and the database query in two. Then a user in Mumbai hits your Virginia servers and waits most of a second before your code even starts to run. Nothing is broken.

The missing time went into places you probably never instrumented: DNS lookups, TCP and TLS handshakes, and several round trips across an ocean. Server processing is usually the only latency engineers measure and control. On a cold request, meaning one with nothing cached and no open connection, it can be the smallest item on the bill.

### Uncertainty you can't remove

A second, nastier version shows up in every distributed system.

You send a payment request to another service and hear nothing for two seconds. Did it fail? Did it succeed, and the response got lost? Is the provider slow, dead, or paused by garbage collection?

From where you stand, a lost request, a dead server, and a lost response are indistinguishable. In every case you see the same thing: silence <abbr title="[p. 348]">[i]</abbr>. It's like texting a friend and getting no reply. Their phone could be off, they could be busy, or their answer never arrived, and you can't tell which.

Every system you design is machines talking over a network, so both problems come built in: **latency you didn't count** and **uncertainty you can't remove**.

> This lesson covers the slice of networking a designer actually uses. It ends with the truth that shapes all distributed thinking: the network guarantees you *nothing*.

---

## 🧅 Intuition: layering

### The layering idea

Networking works because of one idea: **layering**.

Think about mailing a letter. You write the message and put it in an addressed envelope. You don't plan the truck's route, and the driver never reads your letter. Each person does one job and trusts the next.

Code works the same way. When it fetches a URL, you don't think about voltages on a wire or radio frames in the air, just as you call `open()` on a file without telling the disk head where to move. Each layer:

- offers a small promise to the layer above, and
- hides everything below.

Textbooks describe seven OSI layers. In practice, people use about four, and they use OSI numbers mainly for three of them: **L3, L4, L7**.

| Layer          | What it moves                     | Promise it makes                                                | You'll meet            |
|----------------|-----------------------------------|-----------------------------------------------------------------|------------------------|
| Link           | Frames on one local segment       | "I'll get this to a machine on this network — probably."        | Ethernet, Wi‑Fi        |
| Network (L3)   | Packets between networks          | "I'll route this toward that IP address — best effort, no guarantees." | IP                     |
| Transport (L4) | End-to-end streams / datagrams    | "I'll add reliability and ordering — or keep it simple, your choice." | TCP, UDP, QUIC         |
| Application (L7) | Requests, messages, names       | "I'll give these bytes meaning."                                | HTTP, DNS, TLS*, gRPC  |

\* **TLS is the awkward guest.** It sits on top of TCP and underneath HTTP, and it secures the pipe rather than defining application messages. Treat it as a **security layer between L4 and L7**.

For a more textbook-style overview of the OSI model, see
[What is the OSI model? (AWS)](https://aws.amazon.com/what-is/osi-model/).

The process of wrapping data in one layer's header after another is called *encapsulation*. Headers wrap the payload on the way down and come off again on the way up. Step through it yourself:

```simulator name=osi-encapsulation height=560 title="OSI Encapsulation Simulator"
```

### Two core intuitions

**Networks are asynchronous packet networks.**

Everything above IP inherits IP's behavior. The internet and datacenter networks are **asynchronous packet networks**: you can send a packet, but nothing guarantees *when* it will arrive, or *whether* it will arrive at all <abbr title="[p. 347]">[i]</abbr>. Packets get dropped, delayed, duplicated, and reordered.

When you do get a stronger guarantee, such as TCP's ordering, **software is compensating**. The network itself has not become more reliable.

**Lower layers live in the kernel; upper layers live in user space.**

TCP, UDP, and everything below them run in the operating system's **kernel**. That makes them fast and efficient but hard to change. Application protocols live in **user space**, where ordinary programs run, so they are flexible and change quickly. This is why most of the interesting choices for system designers sit at **L4 and L7**.

---

## ⚙️ Architecture: how the main pieces work

### 🤝 TCP: what “reliable” really means

TCP turns IP's unreliable packets into a **byte stream**: a stateful, ordered connection between two endpoints that carries bytes.

Before any application data moves, the client and server perform the **three-way handshake**. It works like the start of a phone call:

1. SYN: *"Hello, can you hear me?"*
2. SYN-ACK: *"Yes. Can you hear me?"*
3. ACK: *"Yes. Let's talk."*

That costs one full round trip, spent purely on setup.

After the handshake, TCP does four jobs <abbr title="[pp. 348–349]">[i]</abbr>:

- **Retransmission.** The receiver sends acknowledgments (ACKs). If an ACK goes missing, the sender sends the data again.
- **Ordering.** Sequence numbers let the receiver put packets back in the order they were sent, even if the network reorders them.
- **Integrity.** Checksums detect corruption in transit.
- **Backpressure.** Flow control stops a fast sender from overwhelming a slow receiver. Congestion control stops everyone together from overwhelming the network. When you write to a socket, the OS buffers your data and decides when it can actually leave the machine <abbr title="[p. 349]">[i]</abbr>.

Those jobs earn TCP the word *"reliable"*, but that word oversells it. TCP leaves you with four gaps <abbr title="[p. 349]">[i]</abbr>:

1. **ACK ≠ "processed".** An ACK means the remote *kernel* buffered your bytes, not that the application read and acted on them. It's a package signed for at the front desk: the building has it, but the person you sent it to may never open it. The application can crash with your message still sitting in its socket buffer.
2. **No cross-connection deduplication.** TCP suppresses duplicates only within one connection. If the connection drops and your client reconnects and resends, the remote application can see the message twice.
3. **No progress information on failure.** When a connection dies, you don't know how much of the sent data was processed. It could be none, some, or all.
4. **No timing guarantee.** Retransmission time is unbounded. TCP cannot make a congested network fast; it only hides loss as extra delay <abbr title="[pp. 349, 354]">[i]</abbr>.

These limits are the technical reason for the **idempotency keys, retries, and timeout design** you'll meet in later modules. (An idempotency key is a unique ID on a request that lets the server recognize a repeat.)

One practical wrinkle the textbook model doesn't show: TCP itself can delay small writes. Nagle's algorithm groups tiny packets together to improve efficiency. Setting `TCP_NODELAY` turns that off when interactive latency matters.

---

### 🎙️ UDP: when late data is worthless

UDP makes the opposite trade.

- No handshake.
- No retransmission.
- No ordering.
- No backpressure.
- A fixed **8-byte header** versus TCP's 20–60 bytes.

It simply throws datagrams (self-contained packets) at an IP address and port.

Why choose that? Because **retransmission only helps when late data is still valuable**.

Think of a live phone conversation. If one word drops out, you don't want it played back half a second later, on top of the next sentence.

- A packet with 20 ms of call audio that arrives 500 ms late is worse than useless. Players fill the gap with silence, and the *"retry"* is a human saying *"sorry, you cut out"* <abbr title="[p. 354]">[i]</abbr>.
- Live video, game state, telemetry, and DNS lookups make the same trade. They get **lower latency variability** in exchange for **accepting loss** <abbr title="[p. 354]">[i]</abbr>.

For interviews and designs:

- The **default** is TCP, so much so that it often goes unmentioned.
- Reach for UDP only when you can clearly explain two things: **why stale data is worthless**, *and* how you handle **browser clients**, which expose UDP essentially only through WebRTC (the browser standard for live audio, video, and data).

---

### ⚡ QUIC and HTTP/3

**QUIC** is a modern transport protocol built on top of UDP. It does three things:

- It recreates TCP-like **reliability per stream** on top of UDP.
- It **bundles TLS into the transport**, which combines the transport and encryption handshakes. That often takes **1 round trip**, or **0** on resumption [web: RFC 9000].
- It delivers each stream independently, so a loss affecting one stream stalls only that stream, not the entire connection.

**HTTP/3** is HTTP running over QUIC [web: RFC 9114].

DDIA's analysis of TCP's limits still applies <abbr title="[p. 348]">[i]</abbr>. QUIC is a better-engineered way to offer roughly the same guarantees. It is not an escape from the unreliable network underneath.

For interviews, a good framing is:

> "QUIC is like a better TCP implemented over UDP, with built-in TLS and per-stream independence — but it's newer and less ubiquitous."

Mention QUIC when:

- handshake latency hurts (mobile, long-distance links), or
- multiplexed streams (many conversations sharing one connection) are central to the design.

Then spend your detailed design time on other fundamentals.

---

### 🔒 TLS: securing the channel

**TLS** gives you two things:

- an **encrypted** and **integrity-protected** channel, so nobody on the path can read or alter the data unnoticed;
- proof, through certificates, that you are talking to the server associated with the hostname.

The price is extra round trips before the first byte of application data:

- **TLS 1.2:** typically **2 round trips** on top of TCP.
- **TLS 1.3:** typically **1 round trip**.
- **TLS 1.3 session resumption:** a returning client can send data in the very first message, known as **"[0-RTT](https://blog.cloudflare.com/introducing-0-rtt/)"** (zero round-trip time).

0-RTT has a sharp caveat. An attacker can **replay** 0-RTT data, so it's only safe for requests you are willing to process twice [web: RFC 8446].

Notice the similarity to TCP's reconnect problem. In both cases, the price of the shortcut is often **possible duplicates**.

Be honest about what TLS covers:

- TLS **encrypts the pipe**. It does **not** make the contents trustworthy.
- The sender still controls what's inside an HTTPS request, and the sender may be an attacker. You must validate the input on the server.

---

### 📇 DNS: names, addresses, and TTL

Before any TCP or TLS handshake, the client needs an IP address for `api.example.com`. DNS is the internet's contacts list: you look up a name and get back a number.

The typical path:

1. Your machine asks a **recursive resolver**, such as your ISP's resolver or a public one.
2. On a cache miss, the resolver walks the hierarchy [web: RFC 1034]: root servers → `.com` servers → `example.com`'s authoritative servers → final answer.

Two details matter later. Most DNS queries travel over **UDP**. And every DNS answer includes a **TTL (time-to-live)**: any resolver in the path may cache that answer and keep serving it until the TTL expires.

This leads to two major design consequences.

**Client-side load balancing.** DNS can rotate between multiple IPs, so different clients land on different servers. This is the standard way to stop a load balancer from being a single point of failure. For example, you run two load balancers in different regions and let DNS rotate between them.

**The TTL limits how fast changes spread.** Your configuration changes propagate no faster than the TTL. A *"DNS failover"* with a 300-second TTL means up to **five minutes** of clients faithfully trying the old, possibly dead, address. Low TTLs let you change faster but make caching less effective. That tension is the key DNS trade-off.

---

### 🚧 HTTP/1.1 vs HTTP/2: head‑of‑line blocking

#### HTTP/1.1

In practice, HTTP/1.1 browsers allow **one outstanding request at a time per TCP connection**. The spec does permit *pipelining*, which means sending several requests without waiting for each response. But browsers largely disabled it, because head-of-line blocking and buggy intermediaries made it unreliable in production [web: RFC 2616] [web: MDN — HTTP/1.x connection management].

The result:

- Response N must finish before request N+1 proceeds.
- One slow response blocks everything queued behind it. This is **head-of-line (HOL) blocking at the application layer**, like being stuck in a single checkout lane behind a full cart.

Browsers work around this by opening several parallel TCP connections per host, typically on the order of six. That multiplies the handshake overhead [web: MDN — HTTP/1.x connection management]. Modern browser limits vary by vendor and version, so treat *"six"* as a planning number, not a protocol rule.

#### HTTP/2

HTTP/2 fixes HOL blocking at the **application layer**:

- It multiplexes many concurrent **streams** over a single TCP connection.
- It interleaves frames (small chunks) from different requests, so one slow response does not block the others [web: RFC 9113].

But look one layer down:

- All streams share one **TCP byte stream**.
- TCP must deliver that byte stream **in order**, as a whole.
- One lost TCP packet stalls **all HTTP/2 streams** until the retransmission arrives.

So HTTP/2 moved HOL blocking from **L7 to L4** [web: RFC 9114]. The store now has many checkout lanes, but they all lead to one exit door, and a jam at the door stops everyone.

This leftover problem is exactly what QUIC removes with per-stream independence over UDP, and it's why **HTTP/3** exists.

> General lesson: fixing a bottleneck at one layer often reveals the same bottleneck one layer down.

---

### ♻️ Connection reuse: compounding handshake costs

#### Cold HTTPS path

On a cold HTTPS request, count the ceremony before the first application byte:

- DNS lookup (unless cached),
- **TCP handshake** — 1 round trip,
- **TLS 1.3 handshake** — 1 round trip.

On an 80 ms cross-Atlantic link, that is roughly **240 ms of overhead** before the request itself even departs. Your handler, meanwhile, runs in 5 ms. (*Simplification:* we count the DNS lookup as one full 80 ms round trip. A resolver close to the client can answer faster.)

Now multiply it:

- A service that opens a fresh connection for every request pays that cost on **every call**.
- A microservice chain that opens fresh connections pays it **at every hop**.

#### The standard remedy

The universal remedy is **connection reuse**. If you have ten questions for a colleague, you ask them all in one phone call. You don't hang up and redial after each answer.

- **HTTP keep-alive** keeps the TCP connection open for later requests.
- **HTTP/2** goes further and shares one connection among many concurrent streams.
- **Connection pools** keep a set of connections already open. The client or service hands one out per request and takes it back afterwards.

Once connections are warm, handshake costs become almost negligible.

The catch is that a persistent connection is **shared state** at both ends. At scale, you must:

- size the pools,
- close idle connections,
- detect dead ones, and
- manage millions of long-lived connections (for example WebSockets), where connection state dominates the design.

---

## 🧭 Data flow: fetching a URL end‑to‑end

Consider a cold client fetching:

> `https://api.example.com/feed`

```mermaid
sequenceDiagram
    autonumber
    box rgb(243,244,246) Your machine
      participant B as Browser / client
    end
    box rgb(219,234,254) Resolver infrastructure
      participant R as Recursive DNS resolver
    end
    box rgb(220,252,231) Origin
      participant S as Server
    end

    Note over B,R: DNS — name to IP (skipped entirely on a cache hit)
    B->>R: A? api.example.com
    R-->>B: 93.184.216.34 (cache this for TTL seconds)

    Note over B,S: TCP handshake — 1 round trip, no application data yet
    B->>S: SYN
    S-->>B: SYN-ACK
    B->>S: ACK

    Note over B,S: TLS 1.3 handshake — +1 round trip (certificate + keys)
    B->>S: ClientHello (key share)
    S-->>B: ServerHello, certificate, Finished
    B->>S: Finished

    Note over B,S: HTTP — the request you actually cared about
    B->>S: GET /feed
    Note over S: Server processing — the only part your code controls
    S-->>B: 200 OK + body

    Note over B,S: Connection kept alive: the next request repeats only this last step
```

Read this as a **ledger of round trips and caches**:

- **DNS:** one or more round trips. Resolver, OS, and browser caches remove them until the TTL expires.
- **TCP handshake:** 1 round trip. Keep-alive and pooling remove it.
- **TLS handshake:** 1 round trip (2 for TLS 1.2). Session resumption removes it, or QUIC combines it with the transport handshake.
- **HTTP request/response:** 1 round trip plus server processing. You can't remove this one unless you move the server closer (CDN/edge) or cache the response.
- **Connection teardown** (FIN/ACK) happens eventually, but clients do not wait for it.

---

## 🕳️ Failure modes: what the network actually guarantees

### Indistinguishable outcomes

You send a request and receive no response for some time T. All of these are possible <abbr title="[pp. 347–348]">[i]</abbr>:

- The request was dropped.
- The request is still queued in the network or on the server.
- The server crashed.
- The server is paused (GC, VM suspension) and will resume later.
- The server completed the work, but the **response was dropped or delayed**.
- Nothing is wrong; the system is simply slower than T.

From your point of view, all of these produce the same observation:

```mermaid
flowchart TB
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge   fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc    fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data   fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef async  fill:#f3e8ff,stroke:#9333ea,color:#581c87;

    A["You sent a request.<br/>Silence for T ms."]:::client
    A --> B["Request lost<br/>or still queued"]:::async
    A --> C["Server crashed —<br/>or just paused (GC, VM)"]:::svc
    A --> D["Work was done;<br/>response lost or delayed"]:::data
    A --> E["Nothing is wrong;<br/>just slower than T"]:::edge
    B --> F["Identical observation: silence.<br/>The network cannot tell you which."]:::client
    C --> F
    D --> F
    E --> F
```

The network fundamentally provides no direct way to distinguish these cases.

### Timeouts as a design choice

The usual response is a **timeout**. After waiting T, you give up and assume failure, even though the work may still finish after you give up <abbr title="[p. 348]">[i]</abbr>.

You might wish for a formula. Suppose the network guaranteed a maximum delay **d**, and servers guaranteed a maximum processing time **r**. Then you could pick a safe timeout of **2d + r**: one trip there, one trip back, plus the work. Real packet networks and servers guarantee **neither** <abbr title="[pp. 352–353]">[i]</abbr>.

Most delay comes from **queueing**, and it happens in several places:

- switch buffers when links are congested,
- OS queues when all cores are busy,
- hypervisor pauses in virtualized environments,
- TCP's own sender-side buffering <abbr title="[pp. 353–354]">[i]</abbr>.

Queues grow without bound as utilization approaches capacity. That comes from a deliberate design choice:

- **Circuit-switched telephone networks** reserved bandwidth from end to end. Delay was bounded, but reserved capacity sat idle. It's like a private lane that only your car may use.
- **Packet-switched networks** share the road. Data traffic comes in bursts, and sharing uses the capacity far better, at the price of occasional traffic jams.

**Variable delay is a cost/benefit decision, not a law of nature** <abbr title="[pp. 355–357]">[i]</abbr>.

A timeout is therefore a **trade-off**, not a constant to memorize:

- **Too short:** you declare slow-but-alive nodes dead, retry work that may have succeeded, and push load onto nodes that are already loaded. That risks a cascade.
- **Too long:** users wait on nodes that really are dead <abbr title="[p. 352]">[i]</abbr>.

Mature systems do one of two things <abbr title="[p. 355]">[i]</abbr>:

- They choose timeouts **experimentally**, from observed latency distributions.
- They **adapt them continuously**. Examples are the Phi Accrual failure detector in Cassandra and Akka, and TCP's own retransmission timers.

A timed-out request may still execute, so production systems do two things with retries:

- pair them with **exponential backoff + jitter** (wait longer each time, with some randomness added), and
- guard operations that change data with **idempotency keys**, so duplicates are harmless.

Sit with the underlying conclusion:

> "The fact that such partial failures can occur is the defining characteristic of distributed systems." <abbr title="[p. 388]">[i]</abbr>

Networks drop, delay, duplicate, and reorder. A design that assumes otherwise will fail in those rare slow and broken cases.

---

## ⚖️ Key trade‑offs

### Transport choice

| Option   | Gives you                                                     | Costs you                                                 | Use when                                  |
|---------|----------------------------------------------------------------|------------------------------------------------------------|-------------------------------------------|
| TCP     | Ordering, retransmission, backpressure; universal support      | Handshake RTT; loss surfaces as delay; HOL at transport   | **Default** for almost everything <abbr title="[p. 349]">[i]</abbr> |
| UDP     | Minimal latency variance, no connection state, tiny header     | No delivery/ordering guarantees; you build reliability; weak browser support | Late data is worthless (voice/video, gaming, telemetry, DNS) <abbr title="[p. 354]">[i]</abbr> |
| QUIC    | TCP‑like reliability per stream, 1‑RTT combined transport+TLS handshake, no cross‑stream HOL | Newer, less ubiquitous tooling; still runs over unreliable network | Handshake latency or multiplexed streams dominate; mobile/lossy links [web: RFC 9000] |

### Connection strategy

| Option                        | Gives you                                              | Costs you                                        | Use when                                  |
|-------------------------------|--------------------------------------------------------|--------------------------------------------------|-------------------------------------------|
| New connection per request    | No connection state; extremely simple clients         | Full DNS + TCP + TLS handshake on every call    | Rare one‑off calls, simple scripts        |
| Keep‑alive + pooling          | Handshakes amortized; stable latency                  | Pool sizing, state at both ends, stale detection | **Default** for services and HTTP clients |
| Long‑lived persistent (e.g., WebSocket) | Server push, lowest per‑message overhead         | Connection state dominates at scale; L4‑aware load balancing; reconnect storms | High‑frequency bidirectional traffic      |

---

## 🔢 Numbers that matter

### Physics and round trips

- Light in fiber travels at roughly two-thirds the speed of light in a vacuum: about **200,000 km/s**.
- New York ↔ London (~5,600 km) has a theoretical minimum round trip of ~**56 ms**. In practice, budget ≥80 ms.
- Local datacenter round trips can be <1 ms.

No software optimization beats physics. Only **moving endpoints closer** does.

Handshake ledger before the first application byte (RTT means one round-trip time):

- TCP: 1 RTT.
- TLS 1.2: +2 RTTs.
- TLS 1.3: +1 RTT.
- TLS 1.3 resumption: 0–1 RTT.
- QUIC: 1 combined RTT, 0 on resumption [web: RFC 8446, RFC 9000].

Example on an 80 ms RTT path:

- **Fresh HTTPS:** ≈ 240 ms of setup (counting DNS as one round trip), plus ≈ 80 ms for the request and response. That's ≈ 320 ms before the body arrives.
- **Reused connection:** ≈ 80 ms, because only the HTTP round trip remains.

That is a ~4× improvement, or ~3× if DNS was already cached. A profiler on your server code will not show it.

Header sizes, for intuition:

- UDP header: 8 bytes.
- TCP header: 20–60 bytes.

### How often the network fails

Measured numbers <abbr title="[p. 350]">[i]</abbr>:

- One study of a medium-sized datacenter observed ~**12 network faults per month**. Roughly half disconnected a single machine, and half disconnected a whole rack.
- Delay tails can be extreme:
  - cross-region RTTs reach **minutes** at high percentiles;
  - packet delays inside a datacenter exceed **a minute** during topology changes.

So timeouts and capacity planning must consider **tail latency**, not just medians. Percentile analysis lives in [Latency, Throughput & Percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles) and estimation habits in [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).

---

## 🏭 In production

### Connection pooling

Connection pooling is everywhere in real systems. Every serious HTTP client, database driver, and RPC framework uses pools.

Many incidents are therefore **pool incidents**:

- the pool runs out of connections during a spike;
- connections go stale because the backend rebooted;
- a load balancer restarts and drops millions of keep-alive connections, and every client redoes its handshake at once (a thundering herd).

Rule of thumb: treat *"pool exhausted"* and *"connection reset by peer"* as **capacity signals**, not mysteries about correctness.

### TLS termination at the edge

Most systems terminate TLS at an **edge**, meaning they decrypt it there:

1. An L7 load balancer or CDN edge accepts clients' TCP + TLS handshakes.
2. It then forwards requests to backends over **separate, long-lived internal connections**.

This helps in two ways:

- Handshake round trips happen on the short client↔edge path.
- Many requests share the cost of the longer connection to the origin.

For dynamic traffic, a large share of a CDN's benefit comes from this **edge termination and connection reuse**, even when responses are not cached.

### QUIC / HTTP/3 deployment

QUIC and HTTP/3 are real but unevenly deployed:

- Major browsers and CDNs support them.
- External web traffic now commonly uses HTTP/3 where clients and edges support it.
- A lot of traffic inside datacenters still runs over TCP / HTTP/1.1 / HTTP/2.

For interviews, knowing QUIC earns credit with performance-minded interviewers. Making it the core of a design is rarely necessary.

### Timeout tuning and retries

Timeout tuning in production follows DDIA's advice <abbr title="[p. 355]">[i]</abbr>:

- measure round-trip distributions across nodes and over time;
- set timeouts from those measurements, or adapt them continuously (Phi Accrual, TCP retransmission logic).

In multitenant clouds, you share hardware with other customers. A noisy neighbor that saturates shared NICs, links, or CPUs can distort your latencies, and you have no direct visibility into it <abbr title="[pp. 354–355]">[i]</abbr>. That makes **static timeout constants age badly**.

Because a timed-out request may have actually executed:

- retries use **exponential backoff + jitter**, and
- APIs that change data use **idempotency keys**, so duplicate arrivals are safe.

DNS in production is both your **cheapest availability lever** and your **slowest**:

- Rotating records across two load balancers in different regions is standard practice, so that one load balancer is not a single point of failure.
- Failover speed, however, is capped by the **TTL** clients have cached.

---

## 🪤 Pitfalls & interview traps

> ⚠️ **Trap 1: "TCP is reliable, so my request went through."**
> An ACK means the remote kernel buffered your bytes, not that the application processed them. The app can crash with your request still unread <abbr title="[p. 349]">[i]</abbr>.

> ⚠️ **Trap 2: "The timeout fired, so it failed."**
> A timeout only means *you stopped waiting*, not that the work never completed <abbr title="[p. 348]">[i]</abbr>.

Together they imply two design rules used throughout this book:

- **Confirmation** requires an application-level response.
- Any **retry of a mutation** (an operation that changes data) must be idempotent.

Other common traps:

- **Retrying without idempotency.** After a timeout, reconnecting and resending can double-charge a card, because TCP deduplication is per connection <abbr title="[p. 349]">[i]</abbr>. Expect: *"Your payment call timed out — what do you do next?"*
- **"HTTP/2 solved head-of-line blocking."** It solved HOL blocking at the application layer, but the problem remains at the TCP layer. Saying *"moved, not solved — QUIC is the real fix"* is the senior answer [web: RFC 9114].
- **Ignoring handshake tax in microservice chains.** Five hops × fresh TLS connections per call quietly add up. Interviewers want to hear *"keep-alive and connection pools"* when latency budgets come up.
- **Treating DNS changes as instant failover.** Clients keep using cached IPs until the TTL expires. Always mention TTL when you propose DNS-based failover.
- **Choosing UDP for generic "performance".** This fails when loss is not acceptable, or in browser-heavy environments without a clear WebRTC usage story.
- **Trusting HTTPS request bodies.** Encryption in transit says nothing about the honesty of the sender, so always validate on the server.

---

## ✅ Check yourself

```quiz
{"prompt": "A client in New York makes its first HTTPS request to a server in London (~80 ms round trip, TLS 1.3, DNS already cached). Server processing takes 5 ms. Roughly when does the response arrive?", "options": ["~85 ms — one round trip plus processing", "~165 ms — TCP handshake, then request/response", "~245 ms — TCP handshake, TLS handshake, then request/response", "~325 ms — DNS, TCP, TLS, then request/response"], "answer": "~245 ms — TCP handshake, TLS handshake, then request/response"}
```

```quiz
{"prompt": "Ten HTTP/2 streams share one TCP connection. A packet belonging to stream 3 is lost in transit. What do the other nine streams experience?", "options": ["Nothing — HTTP/2 streams are independent", "They stall until TCP retransmits the lost packet", "They are reset and must be retried by the client", "Only streams opened after stream 3 stall"], "answer": "They stall until TCP retransmits the lost packet"}
```

```quiz
{"prompt": "You are designing the media path for a video call. A packet carrying 20 ms of audio is lost. Which behavior do you want from the transport?", "options": ["Retransmit it in order — TCP, so no audio is ever lost", "Skip it and keep playing — UDP, because late audio is worthless", "Retransmit it on a second parallel TCP connection", "Buffer a full second everywhere — TCP with a larger window"], "answer": "Skip it and keep playing — UDP, because late audio is worthless"}
```

```quiz
{"prompt": "Your service sent a charge request to a payment provider. The OS confirms the bytes were ACKed — then the connection dies before any HTTP response arrives. What do you actually know?", "options": ["The charge succeeded — TCP is reliable and the data was delivered", "The charge failed — no response means the request never arrived", "The provider's kernel received the bytes; whether the application processed the charge is unknown", "TCP will automatically resubmit the charge on the next connection"], "answer": "The provider's kernel received the bytes; whether the application processed the charge is unknown"}
```

<details>
<summary><strong>Q:</strong> Walk through fetching <code>https://api.example.com/feed</code> from a completely cold client. Name every round trip before the first byte of the response body — and the mechanism that would remove each one on a warm request.</summary>

**A:**
1. **DNS resolution** — one or more round trips through the recursive resolver (which may itself walk root → TLD → authoritative). DNS caching removes it until the TTL expires.
2. **TCP three-way handshake** — one round trip. Keep-alive and connection pooling remove it.
3. **TLS 1.3 handshake** — one round trip (two under TLS 1.2). TLS session resumption removes it, or QUIC merges it into the transport handshake.
4. **HTTP request/response** — one round trip plus server processing. You can only avoid it by moving the server closer (CDN/edge) or caching the response.

On an 80 ms path, that's roughly 320 ms cold (including DNS as one round trip) vs ~80 ms warm (no DNS, handshake already paid).

</details>

<details>
<summary><strong>Q:</strong> Why is there no single “correct” timeout value for a service call, and what do mature systems do instead?</summary>

**A:**
A provably safe timeout of 2d + r exists only if two limits hold: the network has a maximum delay d, and servers have a maximum handling time r. Packet-switched networks set no limit on d, and ordinary servers set none on r. Queueing dominates the delay (switch buffers, busy CPUs, VM pauses, TCP buffering), and it grows without bound near capacity. Cross-region delays can reach minutes <abbr title="[pp. 350, 352–354]">[i]</abbr>.

So every value is a compromise. Short timeouts declare slow-but-alive nodes dead and cause duplicate work or cascades. Long ones make users wait on dead nodes <abbr title="[p. 352]">[i]</abbr>.

Mature systems do three things:

- They measure latency distributions and set timeouts from the data, or adapt them (Phi Accrual in Cassandra/Akka) <abbr title="[p. 355]">[i]</abbr>.
- They pair retries with exponential backoff + jitter.
- They make mutating operations idempotent, because a timed-out attempt may still have completed.

</details>

<details>
<summary><strong>Q:</strong> Your p50 latency is 30 ms, but p99 spikes to 2 s at random times unrelated to your deploys. What network-level causes should you consider?</summary>

**A:**
The likely causes are **queueing and contention** <abbr title="[pp. 353–354]">[i]</abbr>:

- congestion on an upstream switch or link;
- OS queues on the destination host when its CPUs are busy;
- hypervisor pauses;
- TCP retransmissions, which turn packet loss into latency.

In a multitenant cloud, a *"noisy neighbor"* saturating shared links, NICs, or CPUs produces exactly this pattern, and you often have no direct visibility into their usage <abbr title="[pp. 354–355]">[i]</abbr>.

Tail latency, not median, must drive timeout and capacity decisions.

</details>

---

## 🔬 Proofs of concept & deeper reading

To go deeper on the protocols summarized here:

- [High Performance Browser Networking](https://hpbn.co/) — TCP, TLS, HTTP/1.1 → HTTP/2 → HTTP/3, and why each round trip costs what it does.
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) — sockets from first principles (`connect()`, `send()`, `recv()`).
- [The Illustrated TLS 1.3 Connection](https://tls13.xargs.org/) — a real TLS 1.3 handshake, byte-by-byte.

---

## 📚 Sources

- DDIA2 ch. 9 pp. 347–349 (asynchronous packet networks; six failure modes of a request; TCP’s guarantees and limits).
- DDIA2 ch. 9 pp. 350–353 (network faults in practice; multi‑minute delay tails; timeouts and their trade‑offs).
- DDIA2 ch. 9 pp. 353–355 (queueing as the source of delay variability; TCP vs UDP for latency‑sensitive traffic; noisy neighbors; adaptive timeouts).
- DDIA2 ch. 9 pp. 355–357 (circuit vs packet switching; variable delay as a trade‑off).
- DDIA2 ch. 9 p. 388 (partial failure as defining characteristic of distributed systems).
- [web: RFC 8446] TLS 1.3 — handshake, resumption, 0‑RTT replay caveats.
- [web: RFC 9000] QUIC — UDP‑based, combined transport+TLS, independent streams.
- [web: RFC 9113] HTTP/2 — stream multiplexing over one TCP connection.
- [web: RFC 9114] HTTP/3 — HTTP over QUIC; TCP HOL as HTTP/2’s residual limit.
- [web: RFC 1034] DNS — name hierarchy, recursion, TTL‑based caching.
- [web: MDN — HTTP/1.x connection management] — HTTP/1.1 connections and browser limits.
