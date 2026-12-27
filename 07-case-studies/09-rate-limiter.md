---
title: "Design a Rate Limiter"
summary: "The infrastructure-component interview: one allow-or-deny decision a million times a second, where the algorithm zoo, a lost-update race in Redis, and the fail-open/fail-closed dilemma carry the whole design."
essential: true
---

# 🚦 Design a Rate Limiter

> **Prerequisites:** [Design Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster), [Latency, Throughput & Percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles) | **You'll be able to:** choose a rate-limiting algorithm from the accuracy/memory/burst trade-off and defend it; explain why read-check-write against Redis loses updates under concurrency and fix it with an atomic script; pick a failure mode — open or closed — from the system's risk profile rather than instinct.

---

## 🤷 Why Bother?

*"Design a rate limiter"* is a different *kind* of interview from the eight designs before it, and saying so out loud is the first point you score. Every earlier case study was a product. This is an **infrastructure component**. Its *"user"* is another engineer's service, and its entire API is a single decision: *may this request proceed?* It answers with a yes or no and a few headers.

In place of product features, you get a harder demand: **being correct under concurrency is the product**. A rate limiter that miscounts under load isn't a rate limiter with a bug. It isn't a rate limiter. Interviewers pitch this question anywhere from near-code design to distributed architecture. We'll take the most common path, which balances the two.

**The brief:** a rate limiter for a social media platform's API. It limits individual HTTP requests, on the server, because you can't trust clients to limit themselves.

**Functional requirements:**

1. Identify clients by user ID, IP address, or API key, and apply the right limits.
2. Limit requests by configurable rules (for example, 100 requests/minute per user).
3. When a client goes over the limit, reject with HTTP 429 and helpful headers (limit, remaining, reset time).

*Out of scope:* analytics on rate-limit data, storing counters long-term, and changing rules while running. (The last returns in the production section.)

**Non-functional requirements, with numbers:**

1. **Very little added latency**: under **5 ms** per check. The limiter sits in front of *every* request, so its latency taxes the whole platform.
2. **Highly available**, with eventual consistency acceptable. Small delays in enforcing limits across nodes are fine.
3. **Scale**: **1M requests/second**. That's the number that drives the design, whatever the exact count of daily users.

Notice the tension ([non-functional requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements)). **Accuracy** (exactly 100/minute, everywhere) pulls against everything else. Perfect accuracy wants global state that's always consistent.

Low latency and availability want state that's nearby, cached, and forgiving. Our requirements settle it by accepting eventual consistency. So the design becomes an exercise in deciding *how much* accuracy to trade away, on purpose, at each layer.

You've already met this component from the outside. [The web crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler) used a Redis limiter to keep its fetchers polite. Now we build the thing itself.

---

## 💡 Intuition first

The naive rate limiter is a hash map and an if-statement inside the API server:

```python
from typing import Dict, Tuple

# A hand-cranked clock, so the demo is reproducible. Production code
# calls time.monotonic() here — never wall-clock time, which can jump
# backwards and hand an abuser a free window.
CLOCK: Dict[str, float] = {"t": 0.0}

def now() -> float:
    return CLOCK["t"]


counters: Dict[str, Tuple[int, float]] = {}  # key -> (count, window_start)

def allow(key: str, limit: int = 100, window: int = 60) -> bool:
    count, start = counters.get(key, (0, now()))
    if now() - start >= window:
        count, start = 0, now()          # new window
    if count < limit:
        counters[key] = (count + 1, start)
        return True
    return False


if __name__ == "__main__":
    allowed = sum(1 for _ in range(105) if allow("user:42"))
    print("window 1 — allowed {} of 105".format(allowed))

    CLOCK["t"] = 59.0                    # still inside the first window
    print("at t=59s, one more allowed?", allow("user:42"))

    CLOCK["t"] = 60.0                    # the window rolls over
    print("at t=60s, one more allowed?", allow("user:42"))
```

It's genuinely correct on one server with one thread. In production it dies three deaths, and each names a real design problem.

**Death 1: several nodes.** Put five API servers behind a load balancer, and each has its own `counters` map and sees only its share of the traffic. A user limited to 100/minute sends 100 requests through *each* server, and every server waves them through. That's up to 500 where the rule says 100. Worse, the error depends on how the load balancer spreads traffic, so limits become unpredictable, not just loose. A limit is a *global* statement, so enforcing it takes *global* state. It's like five ticket booths that each believe they have all the tickets.

**Death 2: restarts.** The counters live in the process's memory. Every deploy, crash, or autoscaling event sets them to zero, and everyone gets a fresh allowance. Abusers notice when you deploy.

**Death 3: concurrency, even on one node.** Two threads run `allow()` for the same key at the same instant. Both read `count = 99`, both pass the check, and both write `100`. Two requests used the last slot, and the counter *lost an update* under exactly the load it exists to control. Hold that thought. The same race returns in the second deep dive, at distributed scale, in Redis.

**One corrected instinct for each death:**

- Move the state **out of the process**, into a store that all nodes share.
- Make it **survive restarts**, or accept explicitly that a restart briefly resets limits.
- Make the check and the increment **one atomic operation**, not a read followed by a write.

---

## ⚙️ How it works

### 🧱 Core entities: rules, clients, and counter state

A rate limiter looks too simple to have entities, but three kinds of state anchor the design:

- **Rule** — a policy: which clients and endpoints it covers, the limit, and the window or refill rate. *"Search API: 10/minute per IP."* Rules are tiny, read constantly, and rarely change. They're configuration, not data.
- **Client (the key)** — whom you're limiting: a user ID (from the auth token), an IP (`X-Forwarded-For`), or an API key (`X-API-Key`). Real systems layer several rules (per user, per IP, global, per endpoint) and enforce the *most restrictive* one. If Alice has budget left but her IP has hit its cap, she's blocked. (Trust `X-Forwarded-For` only when your own load balancer set it, because clients can fake that header.)
- **Counter/window state** — the part that changes. For each key, it holds whatever the algorithm must remember. A token bucket needs exactly two numbers; a sliding window log needs every recent timestamp. At 1M requests/second, *every allowed request* writes here, so everything hard about the design concentrates here.

### 🔌 The API: one decision and its headers

A component's interface is a contract with the services that call it ([API design](/synapse/system-design-from-first-principles/foundations/api-design)). This one is a single call:

```
check(key, rule) → { allowed: bool, limit, remaining, reset, retry_after? }
```

When the answer is no, the gateway returns **HTTP 429 Too Many Requests**, the status code that exists for exactly this. The headers tell the client what to do next:

- `X-RateLimit-Limit` — the ceiling;
- `X-RateLimit-Remaining` — what's left;
- `X-RateLimit-Reset` — when it refills, as a Unix timestamp;
- often `Retry-After` — how many seconds to wait.

With those headers, well-behaved clients can back off instead of hammering you with retries that can't succeed.

One decision hides in *"reject"*: should you reject or *queue*? Fail fast, and return the 429 immediately. Queuing uses memory, makes latency unpredictable, and leads clients to retry requests they think have failed. It suits only batch jobs that can genuinely wait.

### 🗺️ High-level architecture

The other structural decision is **where the limiter lives**. The third deep dive weighs three choices. The short version: build it into the **API gateway** at the edge, so blocked requests never reach your application servers. Back it with **Redis** as the shared counter store, which is fast enough for the budget and visible to every gateway.

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
clients: "Clients\nweb · mobile · API consumers" {class: client}
lb: "Load balancer" {class: edge}
gw: "API Gateway fleet\nrate-limiter middleware" {class: edge}
svc: "Application services\n(the thing being protected)" {class: svc}
redis: "Redis Cluster\ncounter state, sharded by key\n(hash slots)" {class: data}
rules: "Rule config store\nlimits per tier / endpoint" {class: data}
clients -> lb: "request"
lb -> gw
gw -> redis: "atomic check\n(Lua: read · refill · decide)"
gw -> svc: "allowed → forward"
gw -> clients: "denied → 429 +\nRetry-After" {style.stroke-dash: 3}
gw -> rules: "poll rules\n(~every 30 s)" {style.stroke-dash: 3}
```

Walk one request through:

1. The gateway extracts the key and looks up the rules in its cached config.
2. It makes **one atomic call to Redis**, which reads the key's state, updates it, and returns the decision.
3. An allowed request goes forward, with the rate-limit headers attached.
4. A denied request turns around at the edge as a 429. The application servers never see it.

That's the point of edge placement. It's a bouncer at the club door, not one standing at the bar. What *"one atomic call"* means, and why the obvious implementation gets it wrong, comes next.

---

## 🤿 Deep dives

### 🧮 1. The algorithm zoo: four ways to count

The core question is whether this key has exceeded its limit. There are four production-grade ways to answer. In an interview, list the options, choose one with reasons, and don't implement it unless pushed. Everyone is expected to know the menu; it isn't the destination.

**Fixed window counter.** Cut time into fixed windows (12:00:00–12:00:59, 12:01:00–12:01:59), and keep one counter per key per window. It costs almost nothing: a counter and a start time.

The flaw is the **boundary burst**. Spend the full limit at the *end* of one window and again at the *start* of the next. That's 100 requests at 12:00:59 and 100 more at 12:01:00, or 200 requests in two seconds under a *"100 per minute"* rule.

No window went over, but you broke the *rule as a user understands it* by 2×. It has a second quirk. Use up your budget in the first second of a window, and you wait out the other 59.

```mermaid
gantt
    title Fixed window, limit 100/min — the boundary burst
    dateFormat HH:mm:ss
    axisFormat %H:%M:%S
    section Windows
    Window A - counter resets at 12-01 :a, 12:00:00, 60s
    Window B - fresh counter :b, 12:01:00, 60s
    section One client
    100 requests at 12-00-59 :crit, r1, 12:00:59, 1s
    100 more at 12-01-00 :crit, r2, 12:01:00, 1s
```

**Sliding window log.** Store the timestamp of every request per key. On each check, drop timestamps older than the window and count what's left. This is *exact*. It always covers precisely the last N seconds, with no boundary effects. But the cost grows with traffic. A client at 1000 requests/minute means 1000 stored timestamps for one key, pruned on every check. Multiply by millions of keys, and the exact answer becomes the expensive answer.

**Sliding window counter.** This is the engineer's compromise. Keep two fixed-window counters, current and previous, and *estimate* the sliding count. Weight the previous window by how much of it still overlaps. Thirty percent into the current minute, count 70% of the previous minute's requests plus all of the current minute's. You get nearly sliding accuracy from two counters per key.

Be honest about the catch: it *assumes that requests were evenly spread* across the previous window. Traffic bunched at the start or end skews the estimate. So it smooths the boundary burst, but it doesn't make the count exact.

**Token bucket.** Change the picture from *"count events in a window"* to *"spend from a budget that refills."* Each key has a bucket that holds up to *B* tokens and refills at rate *r*. Each request spends one token, and an empty bucket means 429. It's like a prepaid card that tops itself up slowly: you can spend the whole balance at once, but then you wait.

You store two numbers per key, the token count and the time of the last refill. You calculate the refill when a request arrives, from the time that has passed.

It's popular because **bursts become a setting you choose, not a bug**. Real API traffic is bursty, and *B* = 100, *r* = 10/minute says exactly *"burst to 100, sustain 10 a minute."* You now have to choose *B* and *r*. You also accept that every idle client has a full bucket, so every quiet client may send one burst.

**We choose the token bucket.** Companies like Stripe use it, because it fits bursty API traffic and still limits the sustained rate. Trade-offs has the full comparison. Carry one point out of the zoo: **the algorithms differ in what they promise, not just in what they cost.**

- Fixed window promises *"no window exceeds N"* (weak).
- The log promises *"no trailing interval exceeds N"* (exact).
- The sliding counter promises the same thing *approximately*.
- The bucket promises *"sustained rate ≤ r, burst ≤ B,"* a different and often more useful contract.

### 🏁 2. Distributed counting and the race

Death 1 made the counter shared, and Redis holds it. Here's the natural token-bucket implementation, which is wrong in a way worth naming precisely:

1. The gateway reads the bucket: `HMGET alice:bucket tokens last_refill`.
2. It works out the refill from the time that has passed, and decides.
3. It writes the new state back in a `MULTI`/`EXEC` transaction, plus an `EXPIRE`, so idle buckets disappear instead of leaking memory.

The transaction makes the *writes* atomic. That doesn't help, because **the read happened outside it**. Two requests for the same key land on two gateways in the same millisecond.

Both `HMGET` and see 1 token. Both decide *"allow."* Both write back a bucket based on what *they* read. Two requests passed on one token, and one gateway's update wiped out the other's.

**This anomaly has a name, and using it scores points: a lost update.** Two concurrent **read-modify-write cycles** read the same value, and one change overwrites the other as if it never happened <abbr title="[DDIA2 p. 299]">[i]</abbr>. DDIA opens its transactions chapter with exactly this: two clients increment a counter from 42 at the same time and produce 43 instead of 44 <abbr title="[p. 281]">[i]</abbr>. Counters are the classic victim <abbr title="[p. 299]">[i]</abbr>.

The race lives in the gap between the read and the write. No amount of atomic *writing* closes a gap that begins at the read. It's the sharpest example of the [contention](/synapse/system-design-from-first-principles/patterns/dealing-with-contention) that shared state invites.

**DDIA also names the fix: atomic write operations.** The store applies the whole change as one indivisible step, so there's no read-modify-write cycle left. Where it fits, it's usually the best solution <abbr title="[pp. 299–300]">[i]</abbr>. Almost every storage engine provides atomicity on a single object <abbr title="[p. 286]">[i]</abbr>.

Redis offers a powerful version: the **Lua script**. You send the entire sequence (read, refill, decide, write) to Redis, and it runs as one unit, with no other command in between. The decision moves *into* the store:

```lua
-- KEYS[1]=bucket key  ARGV: capacity, refill_rate, now
local t = redis.call('HMGET', KEYS[1], 'tokens', 'last_refill')
local tokens = tonumber(t[1]) or tonumber(ARGV[1])   -- cold start: full bucket
local last   = tonumber(t[2]) or tonumber(ARGV[3])
tokens = math.min(tonumber(ARGV[1]), tokens + (ARGV[3] - last) * ARGV[2])
local allowed = tokens >= 1
if allowed then tokens = tokens - 1 end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'last_refill', ARGV[3])
redis.call('EXPIRE', KEYS[1], 3600)
return { allowed and 1 or 0, tokens }
```

Two concurrent requests now take turns inside Redis, and the second sees the first's decrement. The atomic step finally covers the whole cycle.

(Two production details. The script takes `now` from the gateway, and gateways' clocks differ slightly, so many teams use Redis's own `TIME` inside the script instead. And the `EXPIRE` must be longer than the time an empty bucket needs to refill, or expiry hands out a full bucket early.)

Here's the check from end to end:

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as API Gateway (limiter)
    participant R as Redis shard (alice's key)
    participant S as App service
    C->>G: POST /tweets (user: alice)
    G->>R: EVALSHA rate_limit.lua alice:bucket
    Note over R: one atomic step - read tokens and last_refill,<br/>refill from elapsed time (cap at capacity),<br/>if tokens >= 1 decrement and allow, else deny
    alt tokens available
        R-->>G: allowed, remaining=41
        G->>S: forward request
        S-->>G: 200 OK
        G-->>C: 200 + X-RateLimit-Remaining: 41
    else bucket empty
        R-->>G: denied, retry after 12 s
        G-->>C: 429 + Retry-After: 12
    end
```

**Scaling the store.** One Redis instance handles ~100k–200k operations/second. Call it 50k–100k checks/second before it becomes a bottleneck. At 1M checks/second, you must **shard** the counters, and one rule isn't negotiable: *all of one key's traffic must land on one shard*. Otherwise the key's state splits, and you've rebuilt Death 1 inside the data layer.

Hash the key to pick the shard, with the same discipline as in [sharding and consistent hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing). In practice, Redis Cluster's 16,384 hash slots do the routing, and ten to twenty shards meet the target. It's the same idea as [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster)'s seats and [Uber](/synapse/system-design-from-first-principles/case-studies/uber)'s regions: state that must change together must live together.

**Hot keys.** Hashing spreads *keys* evenly, not *load*. DDIA calls a single key with extreme traffic a **hot key**; its example is a celebrity whose user ID is the partition key <abbr title="[p. 256]">[i]</abbr>. That key's shard can overload while its neighbors idle <abbr title="[pp. 255–256, 263]">[i]</abbr>. Here, the hot key is usually one aggressive client (a broken retry loop, a scraper, an attack, or a legitimate heavy user) sending tens of thousands of requests/second. Note the irony: every check costs Redis capacity, even though every answer is *"no."*

The textbook relief is **key salting**, which splits the key into N sub-keys across shards <abbr title="[p. 264]">[i]</abbr>. It has a catch here. Salting spreads *writes*, but reads must then combine all N sub-keys <abbr title="[p. 264]">[i]</abbr>, and each of our checks needs the *global* count.

You can give each sub-key a budget of limit/N instead. That avoids reads across shards, but uneven traffic makes some sub-keys run out early. It's another accuracy trade, made knowingly. These tools are more practical:

- **For abusers,** use an automatic **blocklist**. Ban a key that keeps hitting its limit, because checking a list is far cheaper. Add DDoS protection in front (Cloudflare, AWS Shield).
- **For legitimate heavy clients,** limit the rate inside your SDKs, batch requests, and offer higher tiers.

### 🩺 3. Failure modes and placement

**When Redis is down, what does the limiter say?** The question tests whether you see that the limiter is *tied to the platform's worst moments*. You can defend either answer:

- **Fail open**: if you can't check, allow. The API stays available, and the protection is gone. Suppose Redis failed *because* the platform is already drowning in traffic. Failing open pours that flood onto your backends. The limiter's outage becomes the platform's collapse, exactly when protection mattered most.
- **Fail closed**: if you can't check, reject (429 or 503). The backends stay protected, but the API is effectively offline while Redis is down, and users who retry make it worse. This makes sense where uncontrolled traffic is worse than downtime, such as payments and security.

No answer is right for everyone. It follows from how you weigh availability against protection in your [requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements).

**For this social platform, we choose fail closed**, and the argument is counterintuitive. Limiter failures *go together* with traffic spikes, because viral events are when Redis is most stressed. So the moments when you'd fail open are the moments when it's most dangerous. Brief rejections beat a cascading collapse.

Either way, the failure mode is damage control. The first answer is to keep Redis up, with a replica per shard and automatic failover, which Redis Cluster provides. State your choice, then say what you monitor to know that you've entered it.

**Where does the limiter live?** You have three options:

- **Inside each service, in memory.** The check is as fast as possible, with no network hop. It's also exactly the design that Death 1 killed. Limits are off by up to the number of servers, unpredictably. It's acceptable only on a single node, or where rough limits are fine.
- **A dedicated rate-limit service** that others call before doing work. It's the most flexible, because callers can pass rich context (tier, endpoint, business rules), and limits are precise. The cost is an extra round trip on *every request*, a new critical service, and another place to face the fail-open question. (A *sidecar*, a copy of the limiter running beside each service, avoids the hop but is harder to deploy. Rule of thumb, not from source.)
- **The API gateway, at the edge.** This is our choice, and the most common in production. Every request is checked before any application code runs, and rejected traffic costs your backends nothing. The limit is context. The gateway sees only the HTTP request, so *"premium users get 10× limits"* works only if it can read the tier, for example from the JWT (the signed login token).

**The latency budget.** The check sits on every request, against a budget of < 5 ms. The Redis operation takes well under a millisecond, so the budget goes to the *network*. Two optimizations do most of the work:

- **Connection pooling.** Keep connections to Redis open and reuse them. A fresh connection needs extra round trips before it can carry anything (more with TLS). Nearby, that multiplies the cost of a tiny check. To a distant Redis, the handshake alone can take 20–50 ms, several times the whole budget.
- **Co-location.** Keep Redis in the same region. A Tokyo gateway that checks a Redis in Virginia pays for an intercontinental round trip on every request ([networking essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials)).

You could go further and cache limits inside the gateway, syncing to Redis in the background. The check then takes nanoseconds. But each gateway decides from old, partial state, so the limit becomes approximate again, just as in Death 1. Now the sync interval limits the error, rather than the number of nodes. Reach for that only when pooling and co-location aren't enough.

**The expert layer: what does *"accurate"* even mean across regions?** Enforce 100/minute separately in three regions, and a client that spreads its traffic gets up to 300/minute. A *global* limit needs *global* state, and you can buy more or less of it:

1. **Separate limits per region.** This is cheapest. The worst error is limit × regions, which is fine when each client mostly uses one region.
2. **One home region per key**, chosen by hashing the key. Counts are exact, but distant clients pay cross-region latency on every check, which strains 5 ms.
3. **Local enforcement, with background replication between regions.** You get local latency back, and let through a few extra requests during the lag.
4. **Synchronous global coordination.** It's exact, and too slow for any interactive API.

This design uses rungs one and three: limiters and Redis in each region, with eventual consistency between them. (The ladder is a rule of thumb, not from source.)

There's an honest footnote even within one region. The Lua script is atomic *on the shard's primary*, and Redis [replication](/synapse/system-design-from-first-principles/distributed-data/replication) is asynchronous. A failover can promote a replica that missed the last moments of updates.

Recently spent tokens reappear, and a few extra requests slip through. **Race-free is not the same as exact under replication.** The script removed the concurrency problem, not the replication one. A few seconds of extra requests during a failover is a fine trade. What's being tested is whether you know you made it.

Here is the whole design as a **walkthrough**, in three boards rather than one picture: the system in
context, its containers, and the code level inside the limiter. Click any box with a link badge to go
down a level. The ◀ ▶ ⌂ controls and the board menu take you back out.

```d2 boards name="c4-rate-limiter" root="System Context"
direction: right

classes: {
  client: { style: { fill: "#f3f4f6"; stroke: "#6b7280"; font-color: "#111827" } }
  data:   { style: { fill: "#ffedd5"; stroke: "#ea580c"; font-color: "#7c2d12" } }
  edge:   { style: { fill: "#dbeafe"; stroke: "#2563eb"; font-color: "#1e3a8a" } }
  svc:    { style: { fill: "#dcfce7"; stroke: "#16a34a"; font-color: "#14532d" } }
}

caller: "Calling client\n[Person]" {
  class: client
  shape: person
}

sys: "Rate Limiter\n[Software System]" {
  class: svc
  link: layers.container
}

caller -> sys: "requests (429 + Retry-After when over limit)"

layers: {
  container: {
    direction: down

    caller: "Calling client\n[Person]" {
      class: client
      shape: person
    }

    gateway: "API gateway (enforcement point)\n[Gateway middleware]" {
      class: edge
    }

    limiter: "Limiter\n[Python middleware]" {
      class: svc
      link: _.layers.code
    }

    state: "Counter state\n[Redis]" {
      class: data
      shape: cylinder
    }

    rules: "Rule store\n[Config DB]" {
      class: data
      shape: cylinder
    }

    protected: "Protected services\n[Internal APIs]" {
      class: svc
    }

    gateway -> limiter: "allow(key)?"
    limiter -> state: "EVALSHA: atomic check-and-increment"
    limiter -> rules: "rule refresh (cached, async)"
    gateway -> protected: "allowed requests only"
  }

  code: {
    direction: down

    limiter: "Limiter\n[Python middleware]" {
      class: svc

      rule_resolver: "RuleResolver" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/09-rate-limiter/domain/rule_resolver.py"
      }
      window_algorithm: "WindowAlgorithm" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/09-rate-limiter/domain/window_algorithm.py"
      }
      atomic_counter: "AtomicCounter" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/09-rate-limiter/domain/atomic_counter.py"
      }
    }

    state: "Counter state\n[Redis]" {
      class: data
      shape: cylinder
    }

    rules: "Rule store\n[Config DB]" {
      class: data
      shape: cylinder
    }

    limiter.window_algorithm -> limiter.atomic_counter: "atomic check-and-increment"
    limiter.rule_resolver -> limiter.window_algorithm: "rule → algorithm + params"
    limiter.atomic_counter -> state: "Lua script, one round-trip"
    limiter.rule_resolver -> rules: "periodic refresh"
  }
}
```

### 🛠️ Hands-on: run this design

A **runnable implementation** lives at `_proof-of-concepts/07-case-studies/09-rate-limiter/` in the book's repository. It has the three classes from the code board (`RuleResolver`, `WindowAlgorithm`, `AtomicCounter`) over Redis, and each algorithm is a real atomic Lua script.

```bash
cd _proof-of-concepts/07-case-studies/09-rate-limiter
./run            # build + start api (8400) + Redis (8401)
./run test       # mypy --strict + smoke
./run stop
```

`./run test` proves that the decision holds under concurrency:

- A key with `limit=5` admits 5 requests, then denies.
- A `vip:` key (limit 100) admits them all, because rules are chosen by prefix.
- A token bucket admits a burst of 3, then denies the 4th.
- The main point: **20 requests fired at once at a `limit=5` key admit exactly 5**. The check and increment run as one Lua script, so there's no gap to race in.

---

## 🧱 Component reference

<details>
<summary>10 components — what each one owns, the invariant it protects, and where it breaks</summary>

### 👤 Calling client
`Actor` · `HTTP clients · SDKs · scripts`

The **Calling client** is any consumer of the API: a mobile app, a partner integration, a broken retry loop, a scraper, or an attacker. The limiter's founding assumption is that it *can't tell them apart by intent*. It counts requests per key (user ID, IP, or API key) and enforces the rule.

**Responsibilities**

- Identify itself through something the gateway can read: an auth token (user ID), `X-Forwarded-For` (IP), or `X-API-Key`.
- Respect a denial. A **429 Too Many Requests** arrives with `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, and `Retry-After`, which is enough to back off sensibly instead of hammering with retries that can't succeed.
- In well-built SDKs, limit the rate *on the client*, by reading `Remaining` and slowing down early. That's a real help, but never a substitute, because you can't trust clients for security.

**Where it breaks.** With the hostile few. A client that ignores every header and retries in a tight loop becomes a **hot key**. It concentrates load on one Redis shard, and each check costs capacity even when the answer is *"no."* That's why the design adds an automatic blocklist for repeat offenders, and DDoS protection in front. Past a certain rate, the cheapest correct answer is not to count at all.

### 🏢 Rate Limiter
`System` · `Gateway middleware + Redis counter state`

The **Rate Limiter** is an infrastructure *component*, not a product. It makes one decision, `allow(key)?`, a million times a second, correctly under concurrency, in under 5 ms. Everything inside exists because the naive version dies three deaths:

- counters on each node turn a 100/minute limit into 100 × the number of servers, so **counters must be shared**;
- process memory resets on every deploy;
- a read followed by a write **loses updates** under exactly the load it exists to control.

**Responsibilities**

- Check every request at the edge, inside the **API gateway**, before any application code runs. Denied traffic then costs the backends nothing.
- Work out which rule applies (per user, per IP, per endpoint; the most restrictive wins) from a local cache of the **rule store**.
- Run the check as **one atomic round trip** to the shared **counter state** in Redis. A Lua script reads, refills, decides, and writes in one indivisible step.
- Answer denials with a 429, `Retry-After`, and the `X-RateLimit-*` headers. Fail fast; never queue.

**Where it breaks.** At the platform's worst moments. Redis failures *go together* with traffic spikes, so this design **fails closed**. Brief rejections beat pouring a flood onto drowning backends. Raise an alert when it enters that mode. A limiter that has silently stopped limiting looks healthy until the backends fall over.

### 🚪 API gateway (enforcement point)
`API gateway` · `Gateway middleware`

The limiter lives in the **API gateway**, which is the most common choice in production, and the one that makes rejected traffic *free*. Every request passes here before routing, so a 429 turns around at the edge and the application never sees it. The alternatives either bring back the per-node counting bug or add a network hop and a new critical service to every request.

**Responsibilities**

- Read the limiting key from the HTTP request: auth token → user ID, `X-Forwarded-For` → IP, `X-API-Key`. Call the limiter before any routing decision.
- Forward allowed requests with `X-RateLimit-Limit` / `Remaining` / `Reset` attached. Answer denials immediately with **429 + Retry-After**. Reject, never queue.
- Keep the check inside the < 5 ms budget, with **pooled connections** to Redis (setting up a fresh one costs extra round trips) and **the counters in the same region**.

The honest limitation is *context*. The gateway sees only the HTTP request, so *"premium users get 10× limits"* works only if it can read the tier, for example from the JWT.

**Where it breaks.** When Redis is unreachable, the choice between fail-open and fail-closed plays out here. This design fails **closed**, because the moments when you'd fail open are precisely when it's most dangerous.

### ⚙️ Limiter
`Service` · `Python middleware`

The **Limiter** is where the three corrected instincts meet. State lives *outside the process*, in shared Redis. Rules come from a local cache. And the check and increment are **one atomic round trip**. A read followed by a write, however carefully you wrap it, leaves a gap where two checks both see the last token and both spend it (the **lost update**). Making exactly one trip to Redis is also what keeps the decision within a few milliseconds.

**Responsibilities**

- Work out which rule applies. The most restrictive wins across user, IP, and endpoint, and the limiter never waits on the rule store.
- Run the configured algorithm (we chose the token bucket) against the shared counters with `EVALSHA`, the Redis command that runs a stored script.
- Return the decision and the headers: limit, remaining, reset, and `Retry-After` on a denial.

Three classes carry that flow, and the runnable demo has the same three:

```mermaid
classDiagram
    class RuleResolver {
        +resolve(key) Rule
    }
    class WindowAlgorithm {
        +check(key, rule) Decision
    }
    class AtomicCounter {
        +check_and_increment(key, window) tuple
    }
    RuleResolver --> WindowAlgorithm : rule → algorithm + params
    WindowAlgorithm --> AtomicCounter : atomic check-and-increment
    note for RuleResolver "rules cached locally —\nnever blocks the decision path"
    note for WindowAlgorithm "strategy: fixed window · sliding\ncounter · token bucket"
    note for AtomicCounter "EVALSHA: the whole read-modify-write\nin ONE Redis round-trip"
```

Each class matches a file under `_proof-of-concepts/07-case-studies/09-rate-limiter/domain/`.

**Where it breaks.** When Redis is unreachable, the limiter can't answer honestly, so it **fails closed**. Raise an alert when that happens. Don't discover it later.

### 🧩 RuleResolver
`Code` · `Python`

**RuleResolver** answers *"which policy governs this key?"* It maps a user ID, IP, or API key to a rule: tier, limit, and window or refill rate. If several rules cover one request, the **most restrictive** wins. Alice may have budget left, but she's still blocked if her IP has hit its cap.

**Responsibilities**

- `resolve(key) → Rule`: look up the rule in a **local in-memory cache**, refreshed from the rule store in the background (about every 30 s).
- Layer rules correctly: check every one that matches, and enforce the tightest.
- Hand `WindowAlgorithm` its settings (algorithm, limit, window or refill), so policy and mechanism stay separate.

**The invariant it protects:** a check **never waits on the rule store**. Rules are configuration: tiny, read constantly, rarely changed. If the rule store goes down, rules get older, but checks keep working. The cost is honest and limited. A rule change takes up to one polling interval (~30 s) to spread, and that's your worst-case delay for an emergency cut. If seconds matter, push changes instead.

**Where it breaks.** On old rules. A limiter that can't reach the rule store keeps enforcing the last ones it knew. That's usually right, but a bad rule also *lingers* for up to one interval after you fix it. Keep versions of your rules, so you can roll back. See `_proof-of-concepts/07-case-studies/09-rate-limiter/domain/rule_resolver.py`.

### 🧩 WindowAlgorithm
`Code` · `Python`

**WindowAlgorithm** puts the algorithm zoo behind one interface: `check(key, rule) → Decision`. The algorithms differ in **what they promise, not just what they cost**, so choosing one means choosing a contract:

- **Fixed window** promises only *"no window exceeds N."* Its weakness is the **boundary burst**. Spend the full limit at 12:00:59 and again at 12:01:00, and 200 requests pass in two seconds under a *"100/minute"* rule.
- **Sliding window counter** smooths that by weighting the previous window. But it *assumes an even spread*, so it's an estimate, and the senior move is to say so.
- **Token bucket** (our pick) makes bursts **a setting, not a bug**. Capacity *B* is the burst, and refill rate *r* is the sustained rate. Its quirk is that idle clients always hold a full bucket, so every quiet client may send one burst.

**Responsibilities**

- Turn the rule into settings for the algorithm, and let `AtomicCounter` change the state. This class computes *nothing* from local state, because counters must be shared.
- Return the full decision: allowed, remaining, reset, retry-after.

**Where it breaks.** Only by misuse. Put the read-refill-decide logic *here*, in application code, and you reopen the gap that `AtomicCounter` exists to close. See `_proof-of-concepts/07-case-studies/09-rate-limiter/domain/window_algorithm.py`.

### 🧩 AtomicCounter
`Code` · `Python + Redis Lua`

**AtomicCounter** kills the race. The natural implementation reads the bucket (`HMGET`), works out the refill, decides, and writes back in a `MULTI`/`EXEC` transaction. The transaction makes the *writes* atomic, but the read happened outside it. Two requests for one key land on two gateways in the same millisecond. Both read one token, both allow, and both write back. That's a **lost update**: one change overwrites the other as if it never happened.

**Responsibilities**

- `check_and_increment(key, window) → (allowed, remaining)`: send the *entire* sequence (read, refill, decide, write) to Redis as a Lua script, run with `EVALSHA`. It executes as one step, with no other command in between.
- Set `EXPIRE` (~1 hour, renewed on each check) in the same script, so idle keys delete themselves.
- Make exactly one trip to Redis, over a pooled connection. The check's cost is the network, not Redis.

**The invariant it protects:** the atomic step covers the **whole read-modify-write cycle**. Concurrent checks take turns inside Redis, and the second sees the first's decrement. A bigger transaction can't fix a gap that begins at the read. Moving the cycle *into* the store does.

**Where it breaks.** It's atomic *on the shard's primary*, and replication is asynchronous. So a failover can bring back recently spent tokens, and a few extra requests get through. We accept that knowingly. See `_proof-of-concepts/07-case-studies/09-rate-limiter/domain/atomic_counter.py`.

### ⚡ Counter state
`Cache` · `Redis`

**Counter state** is the part of the design that changes: the windows and buckets per key, written on *every allowed request* at 1M checks/second. It exists because a limit is a **global statement**. To cap a user at 100/minute across five gateways, all five must consult one counter. Otherwise each sees only its share, and the real limit becomes 100 × the number of nodes, depending on the load balancer's luck.

**Responsibilities**

- Hold exactly what the algorithm must remember per key. For the token bucket, that's two numbers: the tokens left and the time of the last refill.
- Run the Lua script (`EVALSHA`) as **one atomic unit** on a single thread, so concurrent checks take turns instead of losing updates.
- Clean up after itself, with an `EXPIRE` of ~1 hour renewed on each check.
- Scale by **sharding on the key**, using Redis Cluster's 16,384 hash slots. All of one key's traffic must land on one shard. One instance handles ~100k–200k operations/second, so ten to twenty shards meet 1M checks/second. Memory isn't the problem: 10M active buckets fit in roughly 1.5 GB.

**Where it breaks.** On hot keys, because one aggressive client lands on one shard no matter how many you have. And on failover, because a promoted replica can forget recently spent tokens. Race-free isn't the same as exact under replication, and this design accepts a few seconds of extra requests knowingly.

### 🗄️ Rule store
`Relational database` · `Config DB`

The **Rule store** holds the policies: which clients and endpoints a rule covers, the limit, and the window or refill rate. *"Search API: 10/minute per IP."* Rules are configuration: tiny, read constantly, rarely changed. So they're the one piece of state we deliberately keep **off** the decision path. Limiters cache them locally and refresh in the background (about every ~30 s), and a check never waits for this container.

**Responsibilities**

- Express layered policy: rules per user, per IP, per endpoint, and global, evaluated together, where the **most restrictive wins**. Search gets tight limits, cheap reads get loose ones, and premium tiers buy more.
- Support changes *without a deploy*. A launch needs a temporary raise; an attack needs an emergency cut. Polling is the default. Pushing changes earns its complexity only when seconds matter.
- Keep versions of rules, so you can roll back a bad limit. A mistyped rule is an outage you cause yourself.

**Where it grows.** You never finish tuning limits. Your rules encode a guess about what *"abusive"* means, and production teaches you the real answer. Start generous, watch how traffic spreads across keys, and tighten. If ~30 s is too slow for an emergency, add a push channel.

### ⚙️ Protected services
`Service` · `Internal APIs`

The **Protected services** are why the limiter exists. They're the applications whose capacity, database connections, and latency goals it defends from traffic they never agreed to serve. They're deliberately passive here. By the time a request reaches them, the edge has already made the decision.

**Responsibilities**

- Serve only *admitted* traffic. The gateway turns denials around at the edge, so a rejected request costs these services nothing: no thread, no connection, no database read. That's the entire argument for edge placement.
- Stay out of the limiting business. Any counting done here, in local memory, brings back the per-node bug that this design exists to kill.
- Supply the *signal* for tuning. Set limits just above what legitimate heavy users of these services actually do.

**Where it breaks.** In one scenario: the limiter's own failure. If Redis goes down and the platform fails *open*, the flood arrives here at the worst possible moment. That's why this design fails **closed**. Raise an alert if you ever enter fail-open mode, because from here, a limiter that's silently switched off looks just like a healthy one, until it doesn't.

</details>

## ⚖️ Trade-offs

This one table is the centerpiece of the component interview:

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Fixed window counter | Simplest state (counter + window start); cheapest checks | Boundary burst: up to 2× the limit around a window edge; end-of-window starvation | Rough protection where 2× overshoot is tolerable |
| Sliding window log | Exact enforcement over any trailing window | One timestamp per request — memory and scan cost scale with request rate | Low-volume, high-value limits (e.g., login attempts) |
| Sliding window counter | Near-sliding accuracy from two counters per key | An approximation — assumes even spread in the previous window; fiddly math | High-volume APIs wanting better-than-fixed accuracy at fixed-window cost |
| Token bucket (the pick here) | Bursts allowed *by design*, separately tunable (capacity vs refill); two numbers per key | Two parameters to choose and defend; idle clients always hold a full burst | Public/developer APIs with naturally bursty legitimate traffic |
| Fail open (on limiter failure) | API stays available when Redis is down | Protection gone — during correlated spikes, converts limiter outage into platform collapse | Backends have headroom; limiter failures uncorrelated with load |
| Fail closed (the pick here) | Backends protected in exactly the moments failure is likely | API effectively down during limiter outages; retry storms | Overload worse than downtime: viral-traffic platforms, payments, security |

---

## 🔢 Numbers that matter

The arithmetic is shown, so you can redo it live.

- **Load**: 1M checks/second, < **5 ms** of added latency per check.
- **Redis throughput**: ~100k–200k operations/second per instance. Plan for ~50k–100k checks/second per shard, so **~10–20 shards** for 1M/second.
- **Memory per key, token bucket**: two numbers (tokens, last refill). With the key and Redis's own overhead, call it ~100–150 bytes (rule of thumb, not from source). 10M active keys × ~150 B ≈ **1.5 GB**. The platform's entire rate-limit state fits in one machine's memory. You shard for *throughput*, not space.
- **Memory per key, sliding window log**: one 8-byte timestamp per request. A key at 1000 requests/minute holds 1000 timestamps ≈ 8 KB, about **50× the bucket's size**. It also grows with traffic, not with the number of keys. That's the memory argument in one line.
- **Why you must pool connections**: every fresh connection adds round trips before the check can start. To a distant Redis, that's 20–50 ms, or 4–10× the *entire* budget. With a pooled connection in the same region, the check is a sub-millisecond Redis operation plus one short round trip.
- **Cleanup**: an `EXPIRE` of ~1 hour per bucket, renewed on each check, so idle state deletes itself.
- **Rule changes**: polling every ~30 s is your worst-case delay for an emergency change. If you need it faster, push changes instead.

---

## 🏭 In production

**You never finish tuning limits.** Your rules encode a guess about what *"abusive"* means, and production teaches the real answer. Standard practice (rule of thumb, not from source):

1. Start generous.
2. Watch how traffic spreads across keys.
3. Tighten toward just above what legitimate heavy users do.
4. Run each new limit in log-only mode before you enforce it.

Real platforms layer rules (per user, per IP, global, per endpoint) and let the most restrictive win. Search gets tight limits, cheap reads get loose ones, and premium tiers buy more.

**Watch the right signals:**

- the health of each Redis shard, and the latency of checks;
- an alert on *entering fail-open mode*, if you ever use it, because a limiter that has silently stopped limiting looks healthy until the backends fall over;
- the **429 rate**, from both ends (rule of thumb, not from source). A spike means an attack, a client stuck in a retry loop, or a bad rule. A rate stuck at zero means your limits do nothing;
- which keys get the most 429s. Repeat offenders are what the blocklist is for.

**Change rules without a deploy.** A launch needs a temporary raise, and an attack needs an emergency cut. You can **poll**, where gateways re-read the config every ~30 s. That's simple and standard, at the cost of a delay. Or you can **push**, where ZooKeeper or Redis pub/sub notifies gateways instantly. That's faster, but now you must handle lost connections and gateways with different rules. Poll by default, and push only when seconds matter, such as during an active attack.

**The client holds half the contract.** Well-built SDKs read `X-RateLimit-Remaining` and `Retry-After`, and back off *before* they hit the wall. That smooths traffic and keeps legitimate heavy users from becoming hot keys. It's never a substitute, though, because you can't trust clients for security.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The most common trap: "I'll wrap it in a Redis transaction."** `MULTI`/`EXEC` makes the *writes* atomic. But the race is a **lost update**, born in the gap between read and write <abbr title="[DDIA2 p. 299]">[i]</abbr>, and the `HMGET` happened before the transaction began.

A bigger transaction won't fix it. Move the *entire read-modify-write cycle* into one atomic step: a Lua script, or any single-object atomic operation that removes the cycle <abbr title="[DDIA2 pp. 299–300]">[i]</abbr>. Say "transaction" in this interview, and expect the follow-up: *"where does the read happen?"*

</div>

- **Designing it like a product.** The entities here are a rule, a key, and two numbers. Spend fifteen minutes on them, and you show that you didn't recognize the kind of question. The depth is in the algorithm choice, the race, and the failure modes. Don't linger on how the algorithms work either, because the distributed problems are the destination.
- **Not knowing the boundary burst.** Saying *"fixed window is fine"* without naming the 2× flaw costs you credibility fast. In the other direction, calling the sliding window *counter* exact misses its assumption of even traffic. Saying *"it's an estimate"* is the senior move.
- **Limiting per node.** Enforce limits from each node's memory, and you're back at Death 1. Suggest local state only together with what limits its error.
- **Forgetting that keys must expire.** Without a TTL, counters grow with every key you've ever seen, a slow memory leak in Redis. `EXPIRE` is one line. Forget it, and it pages you at 3 a.m. (Rule of thumb.)
- **"Fail open, obviously" (or *"fail closed, obviously"*).** Either answer is wrong when you call it *obvious*. The whole point is the trade between availability and protection, plus the fact that limiters fail most often during spikes. State both, choose from the risk, and name the monitoring that tells you when you're in that mode.
- **Claiming global exactness for free.** Several regions, or asynchronous Redis replicas, make enforcement approximate somewhere. The follow-up is *"what happens to the counts when the shard fails over?"* The answer isn't *"nothing."* It's *"recently spent tokens can reappear, and we accept a limited number of extra requests."*

---

## ✅ Check yourself

```quiz
{"prompt": "A fixed-window limiter enforces 100 requests/minute with windows aligned to clock minutes. A client sends 100 requests at 12:00:59 and 100 more at 12:01:00. What happens?", "options": ["The second batch is rejected — the client already used its 100 for the minute", "All 200 requests are allowed — each batch lands in a different window whose own counter never exceeds 100", "Exactly 100 of the 200 are allowed, spread across both windows", "The limiter detects the burst and blocks the client for the next window"], "answer": "All 200 requests are allowed — each batch lands in a different window whose own counter never exceeds 100"}
```

```quiz
{"prompt": "Two gateways check the same user's token bucket simultaneously: each runs HMGET (reads 1 token), computes locally, then updates Redis inside a MULTI/EXEC transaction. Both requests get allowed on a single token. What is this anomaly, and what's the fix?", "options": ["Write skew — fix it with snapshot isolation on Redis", "A lost update — the read-modify-write cycle spans the read outside the transaction; fix it by moving the whole cycle into one atomic step (a Lua script)", "A dirty read — fix it by having gateways read from replicas", "A phantom read — fix it by locking the whole keyspace during checks"], "answer": "A lost update — the read-modify-write cycle spans the read outside the transaction; fix it by moving the whole cycle into one atomic step (a Lua script)"}
```

```quiz
{"prompt": "A token bucket has capacity 100 and refills at 10 tokens/minute. A client idle for an hour suddenly sends 150 requests in one second, then continues at 30 requests/minute. What does it experience?", "options": ["All 150 succeed — the hour of idling banked 600 tokens", "The first 100 succeed (full bucket), 50 are rejected, and thereafter only ~10/minute succeed as the refill rate becomes the binding limit", "All 150 are rejected — bursts violate the 10/minute rate", "The first 10 succeed and the rest are rejected — the bucket enforces 10/minute at all times"], "answer": "The first 100 succeed (full bucket), 50 are rejected, and thereafter only ~10/minute succeed as the refill rate becomes the binding limit"}
```

```quiz
{"prompt": "During a viral traffic spike, the Redis cluster backing the rate limiter becomes unreachable. Why does this design choose fail-closed for this social platform?", "options": ["Fail-closed is always correct for infrastructure components", "Rejected requests are cheaper to serve than allowed ones", "Limiter failures correlate with traffic spikes — failing open would release the flood onto the backends at exactly the moment protection matters most", "Redis outages are usually too short for users to notice rejections"], "answer": "Limiter failures correlate with traffic spikes — failing open would release the flood onto the backends at exactly the moment protection matters most"}
```

<details>
<summary><strong>Q: The interviewer asks: "Your platform runs in three regions. Is the 100/minute limit still 100/minute?" What's the honest answer?</strong></summary>

Only if you pay for it. A global limit needs global state, and you can buy more or less of that:

- **Separate limits per region** allow up to 300/minute for a client that spreads its traffic. That's often acceptable, since most clients stick to one region.
- **One home region per key** restores exact counts. But distant clients pay cross-region latency on every check, which strains a < 5 ms budget.
- **Background replication between regions** brings back local latency, and lets extra requests through during the lag.
- **Synchronous global coordination** is exact and unusably slow.

We accept eventual consistency between regions in exchange for latency. The senior move is to say *which option you chose and how big the error can be*, rather than claiming exactness you don't have. (The ladder is a rule of thumb, not from source.)

</details>

<details>
<summary><strong>Q: One API key starts sending 50,000 requests/second. Every check hits the same Redis shard. What breaks, and what do you actually do?</strong></summary>

The key's hash pins it to one shard. This is DDIA's hot-key problem: spreading keys evenly doesn't spread load evenly, so one busy key can saturate its shard while others idle <abbr title="[DDIA2 pp. 255–256, 263]">[i]</abbr>. Denying the requests doesn't save the shard, because every check still runs a script.

The textbook fix, key salting <abbr title="[p. 264]">[i]</abbr>, fights with what a limiter does. Reads must combine all N sub-keys <abbr title="[p. 264]">[i]</abbr>, and each check needs the global count. You can give each sub-key limit/N instead, which trades accuracy for spread.

In production, the answer is usually cheaper:

- An automatic blocklist. Ban repeat offenders, and an expensive bucket check becomes a cheap lookup.
- DDoS protection in front.
- For *legitimate* heavy clients, limits inside the SDK, batching, and a premium tier.

</details>

<details>
<summary><strong>Q: Why not put the limiter in a dedicated service instead of the gateway? Give the real trade.</strong></summary>

It's context versus cost.

**A dedicated service** is called from application code, which can pass rich context: subscription tier, account status, "allow extra during Black Friday." It can enforce limits that the gateway can't express. The price is an extra round trip on *every* request, another critical service, and a second place to face the fail-open question.

**The gateway** is the reverse. Rejected traffic dies at the edge and costs the backends nothing. But the limiter sees only the HTTP request, so limits by tier work only if the tier travels in it, for example in the JWT.

Many platforms use both. The gateway provides blunt protection against volume, and checks inside services handle the few limits that need business context. (Rule of thumb, not from source.)

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Rate limiter](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/07-case-studies/09-rate-limiter)
puts token-bucket, fixed-window, and sliding-window limiters side by side, so you can see the boundary
bursts that a fixed window allows and a sliding window smooths. From
`_proof-of-concepts/07-case-studies/09-rate-limiter/`, run `./run`.

**Study real implementations.**

- [Redis](https://github.com/redis/redis) — `INCR`/`EXPIRE` and sorted sets are how distributed rate
  limiters keep a shared counter across many app servers; the standard backing store.
- [Envoy](https://github.com/envoyproxy/envoy) — global rate limiting at the proxy: a dedicated
  rate-limit service the edge consults, so limits hold across a fleet.
- [System Design Primer](https://github.com/donnemartin/system-design-primer) — where the algorithms
  sit relative to the rest of an API gateway.

---

## 📚 Sources


- DDIA2 ch. 8 pp. 281–302 (lost updates, read-modify-write cycles, atomic single-object operations).
- DDIA2 ch. 7 pp. 255–264 (skew, hot keys, key salting).
