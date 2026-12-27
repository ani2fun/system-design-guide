---
title: "Service Discovery & Mesh"
summary: "How services find each other when instances come and go — client-side vs server-side discovery, the registry and health-check loop, DNS caveats, and when a service mesh's sidecar proxy earns its latency hop."
essential: true
---

# 🧭 Service Discovery & Mesh

> **Prerequisites:** [Load Balancing & Gateways](/synapse/system-design-from-first-principles/building-blocks/load-balancing-and-gateways), [Consensus & Coordination](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination) | **You'll be able to:** explain how a service finds a healthy instance of another service without hardcoding addresses; choose between client-side and server-side discovery and defend the pick; and say when a service mesh earns its keep and when it is expensive ceremony.

---

## 🤷 Why Bother?

You have two services, A and B, and A needs to call B. The obvious thing is to write B's address into A's configuration: `http://10.0.3.14:9001`. It works on your laptop, and it works in the demo. It survives roughly until something real happens.

Then real things happen:

- Autoscaling doubles B's fleet at 9 a.m. and halves it at midnight. Most of B's instances didn't exist when you deployed A.
- A deploy of B replaces every instance over ten minutes, and each new one has a new address.
- An instance crashes, and Kubernetes starts it again on another machine, at another address.
- The cloud provider takes back a virtual machine, and its replacement comes up somewhere else.

So the list of addresses where you can reach B isn't a fact you can write down. It's a *live quantity* that changes by the minute, and every change silently breaks what you wrote into A.

DDIA calls this the **service discovery** problem. A client needs to know the address of the service it's calling. The simplest approach, a fixed IP and port, breaks as soon as the server moves, goes offline, or gets overloaded, and then someone has to change the configuration by hand <abbr title="[p. 184]">[i]</abbr>. Doing that at 3 a.m., for dozens of callers, during an incident, isn't a plan.

A shouldn't ask *"what is B's address?"*, because that has no stable answer. It should ask "*where is a healthy instance of B, right now?*" That question has an answer, but only if something keeps track. This lesson is about that something:

- the registry that always knows, and the health checks that keep it honest;
- the two ways to consult it;
- the heavyweight option, a **service mesh**, which moves all of this out of your code (plus encryption, retries, and metrics) into a small proxy that rides along with every service.

---

## 💡 Intuition first

Forget servers for a second. You've moved to a new city, and you need a plumber. You could memorize one plumber's phone number. But plumbers retire, change numbers, go on vacation, or don't pick up. Memorizing one number is the hardcoded IP.

What you really do is check a *directory*. Plumbers add themselves, old entries eventually drop off, and you get whoever is available now. You look up the category, not the person.

Service discovery is that directory for programs. When an instance of B starts, it **registers** itself: *"I'm an instance of service B, and you can reach me at this IP and port."* Then it keeps proving that it's alive. When A wants to call B, it asks for healthy instances and gets a current list. B's fleet can change all it likes. A depends only on the *name* *"service B,"* never on an address.

Two questions follow from that picture, and they shape the lesson:

1. **Who does the looking-up?** Either A asks the directory itself and picks an instance (client-side), or A calls one stable front door, and something behind it checks the directory (server-side).
2. **What about everything else?** A also wants to *retry* failed calls, *time them out*, *encrypt* them, and *measure* them. So does every other service. A **service mesh** stops each service from building that list again. It runs a little proxy next to each one that does it all the same way.

---

## ⚙️ How it works

### 📇 The registry and the health-check loop

At the center is a **registry**, a store whose whole job is to know *"which instances of which services are up, and where."* Instances register their host and port, plus details such as which shards they own or which datacenter they're in, and send regular heartbeats. Clients ask for the available endpoints, and then connect to them directly <abbr title="[p. 185]">[i]</abbr>.

The classic choices are the coordination services from [Consensus & Coordination](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination): Apache ZooKeeper, etcd, and HashiCorp Consul. They're built to hold small, slow-changing data, safely copied through consensus <abbr title="[p. 438]">[i]</abbr>.

Five steps repeat, over and over:

```mermaid
flowchart LR
    subgraph Fleet["Service B instances"]
        B1["B at :9001"]
        B2["B at :9002"]
        B3["B at :9003"]
    end
    R[("Registry<br/>Consul / etcd / ZooKeeper")]
    C["Service A<br/>(caller)"]

    B1 -->|"1 register + heartbeat"| R
    B2 -->|"1 register + heartbeat"| R
    B3 -->|"1 register + heartbeat"| R
    R -.->|"2 health-check / TTL expiry"| B2
    C -->|"3 look up service B"| R
    R -->|"4 list of healthy endpoints"| C
    C ==>|"5 call a chosen instance"| B1

    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    class C client;
    class B1,B2,B3 svc;
    class R data;
```

**Register (step 1).** When an instance of B starts, it announces its address and details. In a coordination service, this is naturally an **ephemeral** entry, which exists only as long as the client's session. ZooKeeper removes it when the client's heartbeats stop for too long <abbr title="[p. 438]">[i]</abbr>. The app can register itself when it starts, or a helper can do it. Consul, for instance, runs an agent on each machine that registers the local services and checks their health [web: HashiCorp Consul docs].

**Health-check (step 2).** A dead instance that's still on the list is worse than useless, because it swallows traffic. So the registry must keep separating the living from the dead. There are two ways, and they're often combined:

- *Heartbeats with a time limit (TTL).* The instance must renew its entry within a set window, or the entry expires. Short interruptions are fine, but too long a silence isn't <abbr title="[p. 438]">[i]</abbr>.
- *Active checks.* The registry or its agent regularly calls a `/health` endpoint on the instance, and marks it unhealthy if that fails. Consul supports HTTP, TCP, and script checks [web: HashiCorp Consul docs].

Heartbeats catch a process that *vanished*. Active checks catch one that's *running but broken*: stuck, out of database connections, or out of disk. [Observability](/synapse/system-design-from-first-principles/production-engineering/observability) comes back to that difference.

**Look up (steps 3 and 4).** When A needs B, it asks for the current healthy list. This read **doesn't** need to be linearizable (guaranteed to be the very latest). Discovery usually doesn't need strong consistency, so caching is better: refresh the list regularly, and if a call fails, skip the cache and look again. ZooKeeper even has *observers*, extra nodes that serve slightly old reads without taking part in the voting, so it can handle many more of them <abbr title="[p. 440]">[i]</abbr>. A slightly old list is fine, because the caller retries. Asking a majority of nodes on every lookup isn't worth the price <abbr title="[p. 442]">[i]</abbr>.

**Call (step 5).** A picks an instance and sends the request directly. This isn't a function call. It can get lost, time out with an unknown outcome, or reach a slow machine. So you need retries, and any operation you retry must be [idempotent](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once), or it may run twice <abbr title="[p. 183]">[i]</abbr>.

### 🔀 Client-side vs server-side discovery

The loop above is **client-side discovery**. A talks to the registry, and spreads its calls over the instances itself. The alternative moves both jobs behind a stable front door.

In **server-side discovery**, A doesn't know that a registry exists. It sends every request for B to one stable address, and the component there finds a healthy instance. This is a [load balancer](/synapse/system-design-from-first-principles/building-blocks/load-balancing-and-gateways) whose list of servers updates itself.

Kubernetes is the example you'll meet everywhere. A `Service` gives you one stable virtual IP and a DNS name, and the platform sends each connection to a live pod (a running instance), as pods come and go. Your code just uses the service's name [web: Kubernetes docs].

**DNS-based discovery** is the oldest form, and it deserves a warning. DNS can return several IP addresses for a name, and the client picks one <abbr title="[p. 185]">[i]</abbr>. It works everywhere, with no extra library. But DNS was built for an internet that changes slowly, and its weak spot is caching. Changes spread slowly, and old answers sit in caches at many levels, so clients can keep calling an address long after the instance is gone <abbr title="[p. 185]">[i]</abbr>. Short expiry times help less than you'd hope: many clients ignore them, some Java setups cache DNS answers forever, and connection pools often look up an address once at startup and never again. Consul offers a DNS interface with very short expiry times to fight this [web: HashiCorp Consul docs]. DNS still fits poorly when your fleet changes by the second.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

**Rule of thumb, not from source:** if you run Kubernetes, you already have server-side discovery. The platform hands it to you.

Reach for a client-side library only when you need routing that the platform can't do: preferring nearby instances, retrying a single request on another instance, or custom weights.

</div>

### 🕸️ The service mesh: pull the cross-cutting concerns into a sidecar

Client-side discovery has a hidden tax. To do it well, A needs a discovery client, a load-balancing algorithm, retries, timeouts, circuit breaking (which stops calling a service that keeps failing), encryption, and metrics.

Now multiply that by every service *and* every language in your company. The Java team's retry logic and the Go team's drift apart. One change in policy means updating and redeploying a dozen libraries. These are **cross-cutting concerns**: every service needs them, and no service owns them.

A **service mesh** pulls all of it out. DDIA describes it as a combination of software load balancers and service discovery. It can be a library inside your process. More often it's a **sidecar**, a proxy in its own container that runs next to the client and next to the server.

Traffic flows through these local proxies, so they can encrypt connections without the apps knowing. They can also show you which services call which, what fails, and how busy everything is <abbr title="[pp. 185–186]">[i]</abbr>.

A sidecar is like giving every employee a personal assistant who handles the mail. The employees write and read letters. The assistants find the address, seal the envelope, resend what got lost, and keep a log.

```d2
direction: down
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge: {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc: {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data: {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}

control: "Control plane (istiod / Linkerd controller)" {
  class: edge
}

podA: "Pod A" {
  appA: "Service A" {class: svc}
  proxyA: "Sidecar proxy (Envoy)" {class: edge}
  appA -> proxyA: "localhost"
}

podB: "Pod B" {
  appB: "Service B" {class: svc}
  proxyB: "Sidecar proxy (Envoy)" {class: edge}
  proxyB -> appB: "localhost"
}

proxyA -> proxyB: "mTLS: retries, timeouts, metrics"
control -> proxyA: "policy + certs + endpoints"
control -> proxyB: "policy + certs + endpoints"
```

The architecture has two parts.

**The data plane** is the set of all the proxies, most commonly **Envoy**, one per pod. They intercept all traffic in and out. When Service A calls B, the request goes to A's *own* sidecar on the same machine. That sidecar finds B, picks an instance, opens an encrypted connection to B's sidecar, retries if needed, and records the metrics. B's sidecar hands the request to B. Neither application has a line of code about any of it [web: Envoy docs].

**The control plane** is the brain: `istiod` in Istio, or Linkerd's controller. It watches the platform's list of services, works out the routing and security rules, issues certificates for encryption, and sends the configuration to every sidecar [web: Istio docs]. (Linkerd uses its own small proxy, written in Rust, instead of Envoy. It's less configurable, and it needs fewer resources [web: Linkerd docs].)

For every service, in every language, a mesh gives you:

- **mutual TLS (mTLS)**: both sides of every connection prove who they are, and the traffic is encrypted [web: Istio docs];
- **resilience**: retries, timeouts, circuit breaking, and *outlier detection*, which stops using a misbehaving instance [web: Envoy docs];
- **traffic control**: send 5% of traffic to a new version, switch over all at once ([deployment strategies](/synapse/system-design-from-first-principles/production-engineering/deployment-strategies)), or inject faults on purpose for testing;
- **observability**: consistent metrics, tracing across services, and a live map of who calls whom [web: Envoy docs]. That's why a mesh and your [observability](/synapse/system-design-from-first-principles/production-engineering/observability) tools go well together.

The cost is just as concrete, and the next sections are about not kidding yourself about it.

---

## ⚖️ Trade-offs

| Dimension | Client-side discovery | Server-side discovery |
| --- | --- | --- |
| Who queries the registry | The caller's own process (a library) | A load balancer / platform in front of the pool |
| Load-balancing logic | In every client, every language | Centralized in one component |
| Extra network hop | No — caller connects directly to the instance | Yes — through the LB / virtual IP |
| Client complexity | High (discovery + LB + retries baked in) | Low (just dial one stable name) |
| Smart routing (locality, weighting, per-request retry) | Easy — client sees all instances + metadata | Limited to what the LB supports |
| Polyglot fleets | Painful — reimplement the library per language | Free — logic lives outside the app |
| Canonical example | Netflix Eureka + Ribbon (classic), gRPC client-side LB | Kubernetes Services, AWS ELB target groups, DNS |

The mesh is a third position. Like client-side discovery, it makes a smart decision for every request, but it keeps that logic *out* of your app by moving the *"client"* into a sidecar. You pay for it in other ways:

| | No mesh (libraries or platform LB) | Service mesh (sidecar per pod) |
| --- | --- | --- |
| Per-call latency | One hop | Two extra proxy hops (out of A, into B) |
| Resource overhead | None beyond the app | A proxy container's CPU/memory *per pod* |
| Cross-cutting features | Reimplemented per service/language | Uniform, config-driven, language-agnostic |
| Operational complexity | Low | High — a control plane to run, upgrade, debug |
| mTLS everywhere | Hand-rolled or absent | Built in |
| Earns its keep when | Few services, one or two languages | Many services, polyglot, zero-trust + rich traffic control needed |

---

## 🔢 Numbers that matter

**The registry stays small.** It's a coordination service, so it runs on a **fixed cluster of 3 or 5 nodes**, however many services it tracks. Three tolerate one failure, and five tolerate two <abbr title="[pp. 439–440]">[i]</abbr>. Don't grow it with your fleet. Its data changes over seconds or minutes, not milliseconds <abbr title="[p. 439]">[i]</abbr>.

**Reads are cheap, and writes aren't.** You can serve lookups from observers or local caches <abbr title="[p. 440]">[i]</abbr>. Writes, and reads that must be the very latest, need a round trip to a majority of nodes, which is expensive between regions <abbr title="[p. 442]">[i]</abbr>. So keep a registry in each region, and keep the number of writes low.

**The mesh's price is the sidecar tax.** Every call between services passes through two extra proxies (leaving A and entering B). And every pod runs a proxy that needs memory and CPU. On a call that takes a few milliseconds, even a few hundred microseconds per proxy is a real percentage. Across thousands of pods, the memory is a real bill.

These figures depend on the proxy, its version, and your configuration, so measure them in *your* cluster rather than trusting a blog. `Rule of thumb, not from source:` treat the overhead as a cost to benchmark before you commit, not a rounding error. For more on hops and percentiles, see [Latency, Throughput & Percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles).

---

## 🏭 In production

**Kubernetes with CoreDNS** is the default that many teams never look past. A `Service` is server-side discovery. Its virtual IP fronts a set of pods that the platform keeps current, and `CoreDNS` turns the service's name into that IP [web: Kubernetes docs]. For many systems, this *is* the whole answer, with no separate registry and no mesh.

**HashiCorp Consul** is a popular standalone registry, outside Kubernetes or across several clusters. Agents on each machine handle registration and health checks. You can look things up through DNS or an HTTP API, it spans several datacenters, and it has grown a mesh of its own (first called Consul Connect) [web: HashiCorp Consul docs].

**etcd and ZooKeeper** sit underneath other systems. Kubernetes keeps all its cluster state in etcd, including endpoints. ZooKeeper long did the same job for Hadoop and Kafka <abbr title="[p. 438]">[i]</abbr>.

**The client-side history** is worth knowing for interviews. Netflix's **Eureka** (the registry) and **Ribbon** (the client-side load balancer) set the pattern for a generation of Java microservices. Every service contained the discovery client, and balanced its own calls. Since then, much of the industry has moved that logic *out* of applications and into platforms and meshes, to stop rebuilding it in every language.

**On the mesh,** know two names. **Istio** uses Envoy proxies and the `istiod` control plane, and it has more features and more complexity. **Linkerd** uses its own small Rust proxy, and it's lighter and simpler [web: Istio docs][web: Linkerd docs]. Both give you encryption, retries, timeouts, traffic control, and consistent metrics.

The sidecar is no longer the only shape, either. Istio's **ambient mode**, stable since version 1.24, replaces the proxy in every pod with one shared proxy per machine for encryption, and adds full proxies only where you need richer routing [web: Istio blog, ambient mode GA]. It exists largely to cut the sidecar tax.

Whichever you pick, teams keep learning the same lesson. The control plane is itself a distributed system, which you now have to run, upgrade, and debug during incidents. The mesh solves a problem for application teams by handing a new one to the platform team.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **A registry is only as good as its health checks.** The classic outage goes like this. An instance dies *hard* (a kernel panic, or a cut network), so it never removes itself. If the checks are too lax or the TTL is too long, the registry keeps handing out that dead address, and live traffic disappears into it.

Protect yourself in three ways:

- short enough TTLs;
- active checks that catch processes that hang but stay registered;
- a retry on a *different* instance when a call fails.

Never assume that "listed" means "alive."

</div>

**"Just use DNS."** This tempting answer collapses under one follow-up: *what happens when an instance dies?* DNS answers sit in caches at many levels, so clients keep calling the dead address long after it should have expired <abbr title="[p. 185]">[i]</abbr>. DNS is fine for endpoints that change slowly. It fits poorly when they change every few seconds.

**Making the registry strongly consistent.** You don't need the very latest list on every lookup, because callers retry. Cache a lot, and accept slightly old reads that are always available <abbr title="[p. 440]">[i]</abbr>. And don't run consensus over your whole fleet. The registry is a *small* separate cluster of 3–5 nodes, not a node on every machine <abbr title="[pp. 439–440]">[i]</abbr>.

**Reaching for a mesh too early.** Setting up Istio for a **three-service system** is almost always a loss. You get a control plane to run, a proxy per pod to pay for and debug, and extra hops on every call, all to solve problems you barely have yet. A mesh pays off when you have many services in many languages, and when you specifically need encryption everywhere or fine control over traffic.

DDIA's own advice is that it depends on what you need. A Kubernetes environment that changes a lot often justifies a mesh. Specialized infrastructure may need its own kind of load balancer. For simpler deployments, plain software load balancers are the best fit <abbr title="[p. 186]">[i]</abbr>. *"When does a mesh earn its keep?"* is a favorite question because the right answer is usually *"later than you think."*

**The sidecar that starts too late.** This one is subtle. If your app starts before its sidecar is ready, its first calls fail, because no proxy is there to route them. It has burned many teams. The fix is to make the platform start the sidecar first [web: Istio docs].

---

## ✅ Check yourself

```quiz
{"prompt": "In client-side service discovery, which component decides which specific instance of service B a request goes to?", "options": ["A dedicated load balancer sitting in front of B's pool", "The caller (service A) itself, using the instance list it fetched from the registry", "The registry, which forwards the request to a chosen instance", "DNS, by returning a single IP"], "answer": "The caller (service A) itself, using the instance list it fetched from the registry"}
```

```quiz
{"prompt": "Your fleet autoscales constantly and instances are replaced every few minutes. Why is plain DNS-based discovery risky here?", "options": ["DNS cannot return more than one IP for a name", "DNS requires a consensus quorum on every lookup", "Caching at resolver/OS/runtime/pool layers means clients keep using stale IPs after an instance is gone", "DNS only works inside Kubernetes"], "answer": "Caching at resolver/OS/runtime/pool layers means clients keep using stale IPs after an instance is gone"}
```

```quiz
{"prompt": "A startup runs three backend services, all in Go, on Kubernetes. They want to add Istio 'for best practices.' What is the strongest reason to hold off?", "options": ["Istio does not support Go services", "The cross-cutting-concern problem a mesh solves is minimal at three same-language services, while the mesh adds a control plane, a proxy per pod, and two hops per call", "A mesh removes the need for a registry, which they still need", "Kubernetes cannot run a service mesh"], "answer": "The cross-cutting-concern problem a mesh solves is minimal at three same-language services, while the mesh adds a control plane, a proxy per pod, and two hops per call"}
```

```quiz
{"prompt": "Why is it acceptable for a service-discovery lookup to return a slightly stale list of endpoints, rather than a linearizable one?", "options": ["Because instances never actually change address", "Because the caller retries against another instance on failure, so occasional staleness is cheap to absorb — while a quorum read on every lookup is expensive", "Because staleness is impossible in a registry", "Because linearizable reads are not supported by any registry"], "answer": "Because the caller retries against another instance on failure, so occasional staleness is cheap to absorb — while a quorum read on every lookup is expensive"}
```

<details>
<summary>Client-side vs server-side discovery for a polyglot fleet (Java, Go, Python, Node) — which fits better and why?</summary>

**Server-side** (or a mesh) fits better.

Client-side discovery puts the discovery client, the load balancing, and the retry logic *into every service*. You'd maintain that library in four languages, and keep all four behaving the same way. Server-side discovery keeps the logic in one place, so every language just calls a stable name.

A mesh goes one step further. You get client-side's smart decision for each request, and the logic stays out of your apps, in a proxy that doesn't care about languages. That's exactly why meshes appeal most to large organizations with many languages.

</details>

<details>
<summary>An instance suffers a kernel panic and drops off the network without deregistering. Trace what the registry and callers do — and what prevents traffic from black-holing.</summary>

The dead instance never says goodbye, so the registry can't rely on a graceful shutdown. Two safety nets catch it:

1. **Heartbeats.** The instance stops renewing its entry. When no heartbeat arrives within the TTL, the registry removes it. (A ZooKeeper ephemeral node disappears when the session times out <abbr title="[p. 438]">[i]</abbr>.)
2. **Active checks.** The registry's call to the instance's `/health` endpoint fails, and it marks the instance unhealthy, perhaps before the TTL runs out.

Between the crash and the removal, callers may still get the dead address. So the last safety net is on their side: **retry on a different instance**. The call fails quickly, the caller tries another endpoint, and the request succeeds.

The lesson is that short TTLs and active checks make the dangerous window smaller, and retries cover what's left.

</details>

---

## 🔬 PoC — Proof of concepts

Discovery and the mesh, in the systems that implement them:

- [HashiCorp Consul](https://github.com/hashicorp/consul) — service registry, health checking and a
  service mesh in one; the clearest place to see discovery as a first-class concern.
- [Istio](https://github.com/istio/istio) — the widely-deployed service mesh: sidecar proxies, mTLS,
  traffic policy and telemetry, the control-plane/data-plane split this lesson describes.
- [Envoy](https://github.com/envoyproxy/envoy) — the data-plane proxy under most meshes; read it to
  understand what the sidecar actually does per request.

---

## 📚 Sources


- DDIA2 ch. 5 pp. 184–186 (load balancers, service discovery, service meshes; RPC network unpredictability p. 183).
- DDIA2 ch. 10 pp. 438–440, 442 (coordination services as the registry backbone: ephemeral nodes, heartbeats, observers/stale reads, 3–5 node clusters, quorum cost).
- [web: HashiCorp Consul docs — agents, health checks (HTTP/TCP/script), DNS interface, multi-datacenter].
- [web: Kubernetes docs — Services, virtual IPs, endpoints, CoreDNS].
- [web: Envoy docs — L7 sidecar proxy, retries/timeouts/circuit breaking/outlier detection, telemetry].
- [web: Istio docs — istiod control plane, mTLS, traffic shifting, sidecar injection/ordering].
- [web: Linkerd docs — Rust micro-proxy data plane].
- [web: Istio blog, ambient mode GA]: <a href="https://istio.io/latest/blog/2024/ambient-reaches-ga/" target="_blank" rel="noopener noreferrer">istio.io</a>, November 2024 — a shared proxy per node, stable since Istio 1.24.
