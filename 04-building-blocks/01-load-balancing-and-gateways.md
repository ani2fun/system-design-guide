---
title: "Load Balancing & Gateways"
summary: "How traffic gets spread across machines and the box that fronts your services — L4 vs L7, load-balancing algorithms, health checks and draining, and the API gateway as an L7 concentrator."
essential: true
---

# 🛃 Load Balancing & Gateways

> **Prerequisites:** [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials), [Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements) | **You'll be able to:** choose L4 vs L7 for a given need and defend it; pick a load-balancing algorithm and reason about session affinity; explain health checks and connection draining, and say why a load balancer is both your scaling lever and a single point of failure you must design around.

---

## 🤷 Why Bother?

You did the estimation, and one server won't do. Traffic is 50,000 requests per second, and a single machine tops out around a few thousand. Even one giant box is a single fuse: when it reboots, everyone is down.

So you run many identical copies and spread the work across them, which is [horizontal scaling](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements). That creates a new problem: *which* copy handles the next request?

**You cannot push that decision onto the client.** Suppose you hand every user a list of ten server IPs:

- Adding an eleventh server means updating every client on Earth.
- A crashed server keeps receiving traffic until each client notices on its own.
- Your internal layout leaks to the public.

What you want is a single, stable front door: one address that clients dial. Something behind it decides, request by request, which healthy machine does the work, and steers traffic away from sick ones. That something is a **load balancer**.

Slightly in front of it sits the **API gateway**. It does the same job for a whole fleet of *different* services, plus the shared chores that none of them should each build.

This lesson covers both: how they choose a backend, how fast they notice a dead one, and why the thing that lets you scale is also the thing most likely to take you down.

---

## 💡 Intuition first

A load balancer is a restaurant host at the door. Diners (requests) arrive at one entrance. The host glances at which tables (servers) are free and walks each party to one.

The diners never need the floor plan. A table that's being cleaned simply isn't offered. Adding tables changes what the host knows, not what the diners do.

Underneath is one of the most reusable ideas in systems: **a layer of indirection**. Clients talk to an address that never changes. Behind it, machines come and go, multiply on Black Friday, and die at 3 a.m., and none of that is visible from outside. The load balancer separates the stable thing clients depend on (one endpoint) from the shifting thing you operate (a pool of servers). Spreading load, hiding failures, deploying without downtime, and handling TLS in one place all follow from that.

**The most important design choice is *how deep the box looks* before deciding.** Think of a mail room:

- One that only reads the envelope (source and destination IP and port) works at the transport layer, **L4**.
- One that opens the envelope and reads the letter (HTTP method, URL path, headers, cookie) works at the application layer, **L7**.

That distinction drives everything else, so we start there.

---

## ⚙️ How it works

### 🔬 L4 vs L7: how deep does the box look?

Recall the [layering model](/synapse/system-design-from-first-principles/foundations/networking-essentials). The transport layer (L4) moves TCP/UDP streams between IP-and-port endpoints. The application layer (L7) gives those bytes meaning, as HTTP requests, gRPC calls, and so on. A load balancer can work at either.

**An L4 load balancer** decides using only transport-level facts: source and destination IPs and ports. It picks a backend for each new connection and forwards that connection's packets to it. Often it doesn't even terminate the TCP connection; it may only rewrite the destination address (NAT, network address translation). It can't know whether the bytes inside are a login or a video upload. If they're TLS-encrypted, it couldn't read them anyway.

The consequence that matters most: **an L4 balancer ties a whole connection to one backend for as long as that connection lives.** Every request sent over a persistent HTTP/2 connection lands on the same server, because L4 sees one flow, not the requests inside it.

**An L7 load balancer** terminates the client's connection, reads the actual HTTP request, and decides afresh *for each request*. That lets it do things an L4 box can't:

- route `/api/*` to one pool and `/media/*` to another;
- pin a user to a server by cookie;
- retry a failed idempotent request on a different backend;
- read or add headers, and enforce rate limits;
- terminate TLS, so certificates live in one place.

All of that costs CPU. It parses and often decrypts every request, and it holds two connections instead of just passing packets along. So an L7 balancer handles less raw throughput per core and adds a little latency. You pay for application awareness with compute.

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
}

clients: Clients {class: client}

l4: "L4 balancer (transport)\nsees IP:port only — opaque bytes\none TCP flow pinned to one backend" {class: edge}
l7: "L7 balancer (application)\nterminates TLS, reads HTTP\nre-decides per request" {class: edge}

api: "Service pool: api" {
  class: svc
  a1: app-1
  a2: app-2
  a3: app-3
}
media: "Service pool: media" {
  class: svc
  m1: app-1
  m2: app-2
}

clients -> l4: "opaque TCP flow"
clients -> l7: "HTTP request"

l4 -> api.a1: "forward flow"
l4 -> api.a2
l4 -> api.a3

l7 -> api: "route /api/*"
l7 -> media: "route /media/*"
```

Large systems don't *"pick one."* They **layer both**. An L4 balancer at the very edge absorbs an enormous number of connections and spreads them across a bank of L7 balancers, which then do the smart per-request routing. AWS makes the split explicit in its products: the Network Load Balancer is L4, and the Application Load Balancer is L7 [web: AWS Elastic Load Balancing docs].

### 🎲 Load-balancing algorithms: which backend?

The algorithm is *how* the box chooses a backend. Here are the common ones, in rough order of sophistication:

- **Round-robin** hands out backends in rotation: 1, 2, 3, 1, 2, 3. It's dead simple, stateless, and fine when requests and servers are all roughly alike. Its blind spot is variation. It will cheerfully send a request to a server that is already choking on three slow queries, because *"it's your turn."*
- **Weighted round-robin** gives bigger servers a larger share (weight 3 vs weight 1). It suits mixed fleets, and it lets you shift traffic gradually onto a new server pool during a deploy.
- **Least-connections** routes to whichever backend has the fewest open connections right now. It adapts to real load, so it handles requests of uneven cost far better than round-robin. It's the sensible default when request durations vary. Variants like least-response-time also consider observed latency.
- **Power-of-two-choices** samples *two* backends at random and picks the less loaded one. It needs only O(1) state, with no global table of connections, yet it comes remarkably close to full least-connections. A famous result says two random probes beat one, and a third barely helps. Large meshes (e.g. Envoy) often use it, because an accurate global view is expensive to maintain across many balancers.
- **Consistent hashing** hashes a stable key (client IP, session ID, cache key) onto a ring, so the *same* key keeps landing on the *same* server even as the pool changes.

You do something like power-of-two-choices at the supermarket. You don't survey every line. You glance at two, join the shorter one, and do nearly as well.

**Consistent hashing** deserves a little more. Use it when a backend holds state or a warm cache for a key. Adding or removing a node only remaps a small fraction of keys instead of reshuffling everything. It's the exact mechanism from [Sharding & Consistent Hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing), reused for load balancing. CDNs use it to pick which edge cache owns an object, and cache-backed services use it to keep their hit rates when they scale.

A related but cruder tool is the **sticky session** (session affinity). It pins a user to one backend, usually with a cookie the L7 balancer sets, so the session state in that server's memory stays reachable. It works, but it makes scaling harder. The traps section explains why.

### 🛠️ Hands-on: race the algorithms

A runnable simulation lives at `_proof-of-concepts/04-building-blocks/01-load-balancing-and-gateways/` in the repo root. It's pure Python and uses only the standard library. It sends one identical stream of requests, with variable (exponential) service times, through five strategies over a pool of simulated backends. It reports the **peak concurrent load on the busiest backend**, which is what sets your tail latency.

```bash
cd _proof-of-concepts/04-building-blocks/01-load-balancing-and-gateways
./run            # compare five strategies on tail load
./run test       # mypy --strict + unit tests + demo
```

The ranking in the output *is* this section:

- **Random routing** runs the hottest tail.
- **Round-robin** helps, but it still ignores that a backend drew several long requests.
- **Least-connections and power-of-two** hold the lowest peak. Power-of-two gets within one of full least-connections while only ever looking at *two* backends.
- **Consistent hashing** deliberately accepts a worse peak in exchange for pinning each client to one backend.

The README notes what is simulated (backends as in-process objects, a virtual clock) and what works exactly as it does in production (the routing algorithms).

### 🩺 Health checks: noticing a dead backend fast

**Spreading load is only half the job. The other half is *not* sending requests into a black hole.**

A backend can be up as a process but unable to serve. Its database pool may be exhausted, it may be stuck in a GC pause, or its disk may be full. The balancer must pull it out of rotation fast, then put it back when it recovers. It has two ways to notice:

- **Active health checks.** The balancer probes each backend on a schedule, say `GET /healthz` every few seconds. If a node misses *N* in a row, it's marked unhealthy and removed. If it passes *M* in a row, it's added back. This is predictable and catches a sick node even when it has no user traffic. But it lags reality by up to one probe interval, and it's only as good as what `/healthz` actually tests.
- **Passive health checks.** The balancer watches *real* traffic. It ejects a backend that returns a burst of 5xxs, times out, or refuses connections. This reacts at once to problems real users hit, and it needs no extra probes. But it can only judge a node that is receiving requests, and it learns of failure by *serving* some failures first. Envoy calls this *"outlier detection"* and runs it alongside active checks [web: Envoy documentation — outlier detection].

Mature setups run both. Active checks keep dead nodes out, and passive checks eject a node the moment it fails live requests.

**Why speed matters.** Every second a dead backend stays in rotation, the balancer sends it a share of traffic that fails or hangs. On a 10-node pool, a node that takes 30 seconds to eject silently fails ~10% of requests for those 30 seconds. Fast detection feeds directly into your availability number.

### 🚰 Connection draining: removing a node without dropping requests

**You also remove healthy nodes on purpose, all the time, to deploy or scale down.**

If you yank a backend in the middle of its work, you drop those requests and show users errors during a routine deploy. The fix is **connection draining** (graceful shutdown). When a node is due for removal, the balancer stops sending it *new* requests but lets *existing* ones finish, up to a timeout.

It's how a shop closes. It locks the front door at closing time, but it still serves the customers already inside. This is what makes zero-downtime rolling deploys possible, and the steps are the same whether a node leaves because it's sick or because you're replacing it.

```mermaid
flowchart LR
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge   fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc    fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data   fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef async  fill:#f3e8ff,stroke:#9333ea,color:#581c87;

    LB[Load balancer:<br/>It probes /healthz and watches live traffic]:::edge
    H[Node healthy<br/>in rotation]:::svc
    U[Misses N probes or spikes 5xx<br/>→ marked unhealthy]:::async
    D[Draining: no new requests,<br/>let in-flight finish to timeout]:::async
    R[Reroute new traffic to<br/>remaining healthy nodes]:::svc
    B[Passes M probes<br/>→ back in rotation]:::svc

    LB --> H
    H -->|missed heartbeats / live errors| U
    U --> D
    D --> R
    R -.->|node recovers| B
    B --> H
```

### 🚪 The API gateway: an L7 concentrator for a fleet of services

Once you have many *different* services rather than copies of one, shared chores appear. Every service would otherwise have to authenticate the caller, enforce rate limits, terminate TLS, validate requests, and route them. The **API gateway** is an L7 box in front of the whole fleet that does these jobs in one place. In essence, it's a specialized L7 load balancer whose job description grew.

A request flows through it in fixed steps:

1. Validate the request.
2. Run middleware (authentication, rate limiting).
3. Match the routing table (path, method, headers).
4. Forward to the backing service, which is itself load-balanced.
5. Transform the response, and optionally cache it.

Its extra trick is **request aggregation**. A mobile client asks for everything on one screen. The gateway calls three services and combines the answers into one response, which saves several round trips over a slow link.

It's also the natural home for authentication and per-user rate limiting, because every request must cross it. That central position is also the danger, as the traps section shows. In interviews, keep it low-key: say that a gateway handles routing and shared middleware, place it at the edge, and move on.

### 🔧 A brief, honest look at the internals

DDIA treats the load balancer as a black box, so this section relies on web sources. Treat it as supplementary, and note that vendor specifics change. The interesting internals all answer one question: how do you balance load when *the load balancer itself* must grow past one machine?

- **DNS-based global load balancing (GLB).** Before a client reaches a regional balancer, DNS can steer it by returning different IPs based on the client's approximate location (GeoDNS). It's coarse and slow to change, because the DNS TTL limits it (see [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials)). But it's the standard first tier, and the standard way to stop one regional balancer from being a global single point of failure [web: Cloudflare — what is DNS load balancing].
- **Anycast.** You announce the *same* IP from many data centers through BGP, the protocol that networks use to share routes. The internet then delivers each client to the nearest site. You get one IP, many locations, and automatic failover if a site withdraws. Large CDNs and DNS providers work this way [web: Cloudflare — what is anycast].
- **Maglev-style consistent hashing.** Google's Maglev is a software L4 balancer that runs on commodity machines. A bank of them shares one anycast IP, and each one maps flows to backends on its own, through consistent hashing. The design makes different balancers reach the *same* choice, and adding or removing a balancer or backend disturbs few existing connections [web: Eisenbud et al., *"Maglev: A Fast and Reliable Software Network Load Balancer,"* NSDI 2016].
- **Direct server return (DSR).** The L4 balancer forwards the request, but the backend replies *directly* to the client and bypasses the balancer on the way back. Responses are much larger than requests, so this takes the balancer off the heavy path [web: Maglev, NSDI 2016].

At this scale, load balancing stops being *"a box"* and becomes a distributed system: many stateless balancers coordinated by anycast and consistent hashing. They're the same primitives you met for sharding, applied to traffic.

---

## ⚖️ Trade-offs

L4 vs L7 is the decision you'll actually defend:

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **L4 (transport)** | Very high throughput per core; low latency; protocol-agnostic (any TCP/UDP); can't be confused by encrypted payloads | Blind to HTTP — no path/header routing, no per-request retry, no app-level rate limiting; one connection pinned to one backend | Raw connection spreading at the edge; non-HTTP or opaque protocols; extreme throughput; front tier before L7 boxes [web: AWS ELB docs] |
| **L7 (application)** | Path/host/header/cookie routing; per-request re-balancing; retries; rate limiting; TLS termination; request/response rewriting | More CPU and latency per request (parse + often decrypt); lower raw throughput; terminates connections (more state) | You need to route or act on request content; microservice fan-out; centralized TLS/auth |

Then choose an algorithm, given that you're at L7 (or a stateful L4):

| Algorithm | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Round-robin | Trivial, stateless, even *count* distribution | Ignores actual load; a slow request lands on an already-busy node | Uniform requests, homogeneous servers |
| Weighted round-robin | Respects heterogeneous capacity; gradual traffic shifting | Static weights don't track live load | Mixed instance sizes; canary/gradual rollout |
| Least-connections | Adapts to real, uneven request cost | Needs live connection counts; slightly more state | Variable request durations — a strong default |
| Consistent hashing | Session/cache affinity; minimal remap when pool changes | Uneven load if keys are skewed (hot keys); more complex | Backend holds per-key state or warm cache; CDN edge selection (see [Sharding](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing)) |

---

## 🔢 Numbers that matter

Use these rough figures to calibrate, not as constants to recite.

**Throughput.** A modern software load balancer on commodity hardware handles tens of thousands to low hundreds of thousands of requests per second per instance. Dedicated hardware goes higher. An F5 presentation from 2012 lists one chassis at 10 million L7 requests per second [web: F5, *VIPRION Solutions*, 2012]. So one balancer can front a very large fleet, and you usually add more of them for redundancy, not throughput.

**Health-check timing.** Detection time is the probe interval times the failure threshold. A 2-second interval with a 3-miss threshold means a dead node can take traffic for up to ~6 seconds. Tighten it, and you detect faster but risk ejecting a node over a brief blip. Loosen it, and you fail more real requests first. On a pool of *N* nodes, one dead node fails roughly `1/N` of traffic until it's pulled.

**Connection state.** An L7 balancer holds two connections per request (client-side and backend-side) plus TLS state. At a million concurrent connections, the limit is often *memory and file descriptors*, not CPU. [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials) flagged the same pressure, and it dominates [Real-time Delivery](/synapse/system-design-from-first-principles/building-blocks/realtime-delivery).

---

## 🏭 In production

**The load-balancing tier is one of the most standardized parts of modern infrastructure.**

- **NGINX** and **HAProxy** are the workhorse software balancers and reverse proxies. Both are mainly L7 and can do L4.
- **Envoy** is the newer L7 proxy that you can reconfigure while it runs. It underpins most service meshes.
- **F5 BIG-IP** is the classic hardware appliance.
- **Cloud providers** all offer managed balancers. AWS's ELB family splits cleanly into the L4 **Network Load Balancer** and L7 **Application Load Balancer** [web: AWS Elastic Load Balancing docs]. Google Cloud Load Balancing and Azure Load Balancer are the counterparts.
- **Cloudflare and other CDNs** run global anycast networks in front of origins, with L7 balancing at the edge [web: Cloudflare — what is anycast].

**The balancer terminates TLS in most real deployments.** The L7 balancer or CDN edge accepts the client's TCP+TLS handshake and forwards to backends over separate internal connections. Certificates then live in one managed place rather than in every service. It's the edge-termination pattern from the networking lesson, and a large part of what this tier gives you beyond spreading load.

**At scale, the load balancer is increasingly not a central box but a mesh.** DDIA names the progression <abbr title="[DDIA2 ch. 5 pp. 184–186]">[i]</abbr>:

1. hardware balancers;
2. software balancers (NGINX, HAProxy);
3. DNS-based balancing;
4. **service-discovery systems** (etcd, ZooKeeper), where instances register and send heartbeats;
5. **service meshes** (Istio, Linkerd), which deploy the balancer as a sidecar: a small proxy next to every service.

In a mesh, load balancing, retries, health checking, mutual TLS, and observability all move into the sidecar. The API gateway consolidates those jobs for traffic entering the system (*north-south*). The mesh does the same for traffic between services (*east-west*) <abbr title="[DDIA2 ch. 5 pp. 185–186]">[i]</abbr>.

Two case studies lean on this tier directly. The [rate limiter](/synapse/system-design-from-first-principles/case-studies/rate-limiter) is most naturally enforced at the gateway or L7 layer. And [WhatsApp](/synapse/system-design-from-first-principles/case-studies/whatsapp)'s millions of persistent connections are exactly the L4-fronted design, dominated by connection state, that the numbers above point to.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The trap: your load balancer is your new single point of failure.** You added a balancer to survive server failures, and quietly sent *all* traffic through one box. Now *its* death is total. Two mistakes follow:

- **Forgetting to make the balancer itself redundant.** Run at least two (active-passive or active-active), and use DNS or anycast so clients can reach either.
- **Letting sticky sessions defeat scaling.** When you pin users to backends by cookie, a crashed node takes its users' sessions with it. Load can't rebalance when you add capacity either, because existing users stay stuck to old nodes.

The senior move is to make backends stateless and push session state into a shared store like Redis. Then *any* balancer can send *any* request to *any* node, and stickiness becomes an optimization you can drop.

</div>

Interviewers probe more traps:

- **A shallow health check that lies.** Suppose `/healthz` returns `200 OK` from the web framework without touching the database. A node with a dead database still reports healthy and keeps taking traffic. Make health checks test what serving requires, but not so deeply that one slow dependency ejects the whole fleet. This tension (liveness vs readiness) is a real design choice.
- **Retry storms and cascading failure.** L7 retries are great until a backend gets slow. Then every timed-out request is retried, which multiplies the load on a struggling pool and turns a slowdown into an outage. Retries need budgets, backoff, and circuit breakers. The original may also have *succeeded*, so retried mutations must be idempotent (from [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials)).
- **The gateway as a bottleneck.** One gateway for authentication, rate limiting, and routing is clean until it overloads and takes everything behind it down. Scale it horizontally (it's usually stateless), distribute it by region, and keep heavy or latency-critical paths off it where you can.
- **Thundering herd on failover.** When a node drops, clients reconnect all at once. The survivors and the balancer absorb that spike exactly when capacity is already reduced. Design for the moment of failover, not just steady state.
- **Confusing L4 speed for L7 features.** You reach for L4 because it's *"faster,"* then need path routing or per-request retries. Let the *requirement* choose the layer: do you need to act on request content?

---

## ✅ Check yourself

```quiz
{"prompt": "You need to route requests to different backend pools based on the URL path (/api vs /media) and retry failed idempotent requests on a different server. Which load balancer must you use?", "options": ["L4 — it's faster and that's what matters for routing", "L7 — path-based routing and per-request retries require reading the HTTP request", "Either works; L4 can inspect paths with configuration", "Neither; path routing is done by DNS"], "answer": "L7 — path-based routing and per-request retries require reading the HTTP request"}
```

```quiz
{"prompt": "Requests to your service vary wildly in cost — some return in 2 ms, some take 800 ms. Servers are identical. Which algorithm best avoids piling work onto an already-busy node?", "options": ["Round-robin — it distributes evenly by count", "Least-connections — it routes to whichever backend has the fewest active connections", "Consistent hashing — it keeps requests on the same server", "Weighted round-robin — it accounts for server size"], "answer": "Least-connections — it routes to whichever backend has the fewest active connections"}
```

```quiz
{"prompt": "A backend node's database pool is exhausted, but its process is alive and its /healthz endpoint just returns 200 from the web framework. What actually happens?", "options": ["The load balancer ejects it immediately — the process is technically overloaded", "Active health checks pass, so the node stays in rotation and keeps failing real requests until passive checks or a deeper probe catch it", "Consistent hashing routes around it automatically", "Connection draining kicks in and removes it"], "answer": "Active health checks pass, so the node stays in rotation and keeps failing real requests until passive checks or a deeper probe catch it"}
```

```quiz
{"prompt": "You pin each user to a backend with sticky sessions because session state lives in that server's memory. You then autoscale from 4 to 8 nodes under load. What goes wrong?", "options": ["Nothing — new nodes immediately share the load evenly", "Existing users stay pinned to the original 4 nodes, so the 4 new nodes get little traffic and a crashed node loses its users' sessions", "The load balancer rehashes all sessions to the new nodes automatically", "Consistent hashing prevents any remapping"], "answer": "Existing users stay pinned to the original 4 nodes, so the 4 new nodes get little traffic and a crashed node loses its users' sessions"}
```

<details>
<summary><strong>Q:</strong> An interviewer says "put a load balancer in front of your servers." What have you actually gained, and what new risk have you introduced in the same breath?</summary>

**A:** You gained a single stable endpoint that separates clients from a changing pool of servers. It gives you:

- horizontal scaling, by spreading load;
- failure hiding, by routing around dead nodes through health checks;
- zero-downtime deploys, through connection draining;
- a natural place to terminate TLS.

You also introduced a single point of failure. All traffic now goes through the balancer, so its death is total. Answer the follow-up before it's asked: "make the balancer itself redundant" (two or more, reachable through DNS/anycast). If you used sticky sessions, add "make backends stateless so any node can serve any request." Naming the single point of failure before the interviewer does is the senior signal.

</details>

<details>
<summary><strong>Q:</strong> Why do the largest edge load balancers (e.g. Google's Maglev) combine anycast with consistent hashing rather than using a single balancer with a shared connection table?</summary>

**A:** A single balancer limits throughput and is a single point of failure. A *shared* connection table across a fleet doesn't scale either, because every balancer would have to agree, in real time, on which backend owns each flow.

- **Anycast** lets many balancers announce one IP, so routing spreads clients across sites with automatic failover.
- **Consistent hashing** lets each balancer *independently* compute the same backend for a flow, with no shared state. Adding or removing a balancer or backend disturbs only a small fraction of flows [web: Maglev, NSDI 2016].
- **Direct server return** takes the balancers off the larger response path.

The result is a stateless tier that scales horizontally: the sharding primitives, applied to traffic instead of data.

</details>

<details>
<summary><strong>Q:</strong> When would you deliberately choose an L4 load balancer even though L7 has more features?</summary>

**A:** When you don't need to act on request *content*, and you do need raw throughput, low added latency, or support for any protocol. For example:

- a front tier that absorbs huge connection volume before fanning out to L7 balancers;
- non-HTTP or encrypted protocols the balancer shouldn't (or can't) parse;
- extreme request rates, where parsing HTTP and terminating TLS for each request would be wasteful;
- a design where you *want* a whole connection pinned to one backend, such as long-lived persistent connections.

Let the requirement pick the layer. If nothing in your design needs to read the request, the cheaper, faster L4 box is the right tool [web: AWS ELB docs].

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Load-balancing strategies](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/04-building-blocks/01-load-balancing-and-gateways)
runs five algorithms (random, round-robin, least-connections, power-of-two-choices, consistent hashing)
against one stream of requests with uneven service times, so you can see which ones keep the busiest
backend's peak down. From `_proof-of-concepts/04-building-blocks/01-load-balancing-and-gateways/`, run
`./run`.

**Study real implementations.**

- [HAProxy](https://github.com/haproxy/haproxy) — the reference software load balancer; its docs are a
  short course in balancing algorithms, health checks and connection handling.
- [Envoy](https://github.com/envoyproxy/envoy) — the modern L7 proxy behind most service meshes;
  read it for outlier detection, circuit breaking and the power-of-two-choices policy in production.
- [NGINX](https://github.com/nginx/nginx) — web server, reverse proxy and gateway in one; the most
  common front door on the internet.

---

## 📚 Sources

- DDIA2 ch. 5 pp. 184–186 — dataflow through services: load balancers (hardware, software NGINX/HAProxy, DNS), service discovery (etcd, ZooKeeper) with registration and heartbeats, and service meshes (Istio, Linkerd) deploying the balancer as an in-process library or sidecar handling encryption and observability.
- [web: AWS Elastic Load Balancing documentation] — the L4 Network Load Balancer vs L7 Application Load Balancer split.
- [web: F5, *VIPRION Solutions*, 2012] — <a href="https://www.slideshare.net/slideshow/viprion-solutions-april-2012/12261814" target="_blank" rel="noopener noreferrer">slideshare.net</a>: the hardware figure of 10 million L7 requests per second. It's old, so check a current data sheet.
- [web: Envoy documentation — outlier detection] — passive health checking (*"outlier detection"*) run alongside active checks.
- [web: Cloudflare — what is DNS load balancing / what is anycast] — DNS/GeoDNS steering and anycast (one IP announced from many sites, routing-based failover).
- [web: D. E. Eisenbud et al., *"Maglev: A Fast and Reliable Software Network Load Balancer,"* USENIX NSDI 2016] — hyperscale software L4 balancing: anycast-fronted stateless balancer fleet, consistent hashing for consistent flow-to-backend mapping, direct server return.
