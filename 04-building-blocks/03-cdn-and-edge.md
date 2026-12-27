---
title: "CDN & Edge"
summary: "How a globally distributed cache serves your content from a city near the user — proximity and the speed-of-light budget, anycast/DNS routing to the nearest PoP, TTLs and pull-vs-push fill, global purge, signed URLs, and edge compute."
essential: true
---

# 🌍 CDN & Edge

> **Prerequisites:** [Caching](/synapse/system-design-from-first-principles/building-blocks/caching), [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials) | **You'll be able to:** explain why moving bytes physically closer to users is the only way to beat the speed of light; reason about cache-hit ratio as a business metric, not a vanity number; decide what is safe to cache at a shared edge and what must never be.

---

## 🤷 Why Bother?

You ship a product image, a JavaScript bundle, and a video from a single datacenter in Virginia. It's fast for people near Virginia. A user in Mumbai clicks play and waits. Your servers aren't slow. The request must cross an ocean and come back before the first frame even leaves the building.

The [networking lesson](/synapse/system-design-from-first-principles/foundations/networking-essentials) gave us the floor. Light in fiber travels at roughly two-thirds of *c*, the speed of light in a vacuum, which is about 200,000 km/s. So New York ↔ London (~5,600 km) has a minimum round trip of ~56 ms, and in practice you budget over 80 ms. A nearby server takes under 1 ms. Mumbai ↔ Virginia is more than twice that distance.

Faster code, a bigger database, or a smarter load balancer won't win back a millisecond of it. The bytes are simply too far away.

**And it adds up.** A modern web page is not one request but dozens: HTML, then the CSS and JS it references, then fonts and images. Every one pays the ocean-crossing tax. A 100 ms disadvantage per asset, multiplied across a page and a session, separates an app that feels instant from one users abandon.

Only one thing gets around the physics: **put a copy of the content in a city near the user**. That is what a CDN does.

---

## 💡 Intuition first

A **Content Delivery Network** is a globally distributed cache of your content. You rent it from someone who has already built hundreds of datacenters around the world. Users don't reach back to your **origin** (your own servers). They reach a nearby **edge location**, often called a **Point of Presence (PoP)**, that holds a copy of your files.

If the copy is there, the user gets it in a few milliseconds from a machine in their own metro area. If it isn't, the edge fetches it from your origin once, keeps it, and serves every later user nearby from that copy. It's the difference between one national warehouse and a corner store in every neighborhood.

This is the [caching lesson](/synapse/system-design-from-first-principles/building-blocks/caching) stretched across geography. A cache trades staleness for speed by keeping a copy close to the reader. A CDN does exactly that, except *"close"* means *physically close*, and every PoP can hold a copy. The three questions from caching return:

- **What do we cache?** A copy of a response, stored under a key.
- **How long?** For as long as its TTL.
- **How do we drop a bad copy?** By invalidating it, which gets genuinely hard when your cache lives in a thousand places at once.

If you remember one sentence, make it this: *a CDN serves your files from a city near the user, so the bytes have less distance to travel.* Everything below is the machinery that makes that true at scale. There's also a newer twist: edge locations are so close to users that it now pays to run a little of your *logic* there too.

---

## ⚙️ How it works

### 🧭 Finding the nearest edge

The first problem is routing. A user in Mumbai opens your URL. How does the request reach the Mumbai PoP rather than the Virginia one?

The CDN is in the path from the very first step, DNS. You point your domain's DNS at the provider, and its nameservers answer with the address of a nearby edge. Two mechanisms make *"nearby"* happen, and large providers combine them.

**DNS-based geo-routing.** The CDN's DNS looks at *where the query came from* (the resolver's IP, or a hint about the client's subnet) and returns the IP of a close PoP. Different users who look up the same hostname get different answers, each pointed at their own metro [web: AWS CloudFront developer docs]. This is the *"DNS as client-side load balancing"* idea from the networking lesson, applied to geography. Its weakness comes from DNS. The answer is only as fresh as the TTL, and it reflects the *resolver's* location, which is usually but not always near the user.

**Anycast.** Here, every PoP announces the *same IP address* at once through BGP, the protocol networks use to share routes. The internet's own routing then delivers each user's packets to the nearest announcement, measured by network path. Cloudflare built its network on anycast for exactly this reason [web: Cloudflare *"What is Anycast?"* learning center]. Anycast also copes well with failure. If a PoP goes down, BGP moves traffic to the next-nearest one, with no DNS change to wait for.

Here is the routing decision, end to end:

```mermaid
flowchart TD
    U["User in Mumbai<br/>opens cdn.example.com"]:::client
    R["Recursive DNS resolver<br/>(carries client subnet)"]:::client
    A["CDN authoritative DNS<br/>+ anycast BGP"]:::edge
    P1["Mumbai PoP"]:::edge
    P2["Virginia PoP"]:::edge
    O["Origin<br/>(your servers / object store)"]:::data

    U -->|"1 . resolve hostname"| R
    R -->|"2 . who serves this?"| A
    A -->|"3 . return nearest edge<br/>(geo-DNS) / anycast IP"| R
    R -->|"4 . nearest edge address"| U
    U -->|"5 . GET /video.mp4"| P1
    P1 -->|"cache HIT: serve locally (~few ms)"| U
    P1 -.->|"cache MISS: origin-fill (once)"| O
    P2 -.->|"other regions use their own PoP"| O

    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef async fill:#f3e8ff,stroke:#9333ea,color:#581c87;
```

### 🔑 Cache keys and what "the same" means

Once a request lands on a PoP, the edge must decide whether it already holds the answer. Like any cache, it uses a **cache key**. By default, it builds the key from the hostname, the path, and usually the query string.

So `/img/logo.png` is one key, and `/img/logo.png?v=2` is a *different* one. That's exactly why *"cache busting"* works: adding a version to the URL forces a fresh key and a fresh fetch.

The subtle part, and a rich source of bugs, is deciding when two requests are really the same:

- **Two requests that look identical may need *different* copies.** You can't serve a response compressed for `Accept-Encoding: gzip` to a client that didn't ask for gzip. CDNs let you add specific request headers to the key, through the HTTP `Vary` mechanism.
- **Two requests that look different may safely share one copy.** You can *strip* parts that don't matter, so `?utm_source=twitter` and `?utm_source=email` collapse to one cached object [web: MDN HTTP `Vary` documentation].

Every part you add to the key creates more distinct objects and *lowers your hit ratio*. Every part you wrongly strip risks serving the wrong body. Much of CDN tuning is really cache-key design.

### ⏳ TTLs, and pull vs push

How long may the edge keep a copy? That is the **TTL**, and the origin sets it with an HTTP header. `Cache-Control: max-age=3600` says *"good for an hour"* [web: MDN `Cache-Control` documentation].

Within the TTL, the edge answers from its copy without contacting you. After it expires, the object is **stale**, and the edge checks with the origin. It sends a conditional request with the copy's version tag (`ETag`). If nothing changed, the origin answers *"still good"* with a tiny `304` instead of resending the whole body.

Content gets *into* the edge in one of two ways:

- **Pull (origin-fill on miss).** This is the default, and by far the most common. The edge caches lazily. The *first* user to request an object in a metro takes a cache miss, the edge fetches it from the origin once, and everyone after them is served locally. You publish content simply by making it available at the origin. The cost is that first miss. After a purge, or at a cold PoP, someone pays the trip to the origin again.
- **Push.** You upload content to the CDN ahead of demand, so even the first request in a region is a hit. This pays off for a few large files that everyone wants at a predictable moment, like a game patch or a launch-day video. The first user in every metro doesn't have to wait on a cross-ocean fetch, and a thousand PoPs don't stampede your origin when the file goes live.

A corner store works on pull: it orders an item after somebody asks for it. Before a holiday, it stocks up early, and that's push. **The overwhelming default is pull.** Push is a deliberate optimization for known, hot, heavy content.

### 🛣️ The whole path, hit and miss

The edge is a cache in front of your origin, so there are only two outcomes, hit and miss:

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  hit:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  miss:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}

user: User (Mumbai) {class: client}
pop: Nearest edge PoP {class: edge}

pop.hit: "Cache HIT\nserve local copy\n~ few ms" {class: hit}
pop.miss: "Cache MISS\nfetch + store" {class: miss}

origin: Origin\n(your servers / object store) {class: data}

user -> pop: "GET /video.mp4"
pop.hit -> user: "bytes, fast"
pop.miss -> origin: "origin-fill (once)\ncross-region round trip"
origin -> pop.miss: "object + Cache-Control TTL"
pop.miss -> user: "bytes (slow this once)"
```

The whole business case lies in the ratio between those two boxes. The **cache-hit ratio** is the fraction of requests that the edge serves without touching the origin.

At 95%, only 1 in 20 requests pays the trip to the origin and uses its bandwidth and compute. The other 19 are served locally, fast and nearly free. Nudge that from 95% to 98%, and you cut origin load, and your bill for outgoing traffic, by more than half. That is why the hit ratio is a business metric, not just a diagnostic. It tells you how much traffic you serve cheaply and how much infrastructure you must run yourself.

### 🧹 Purging: easy to want, hard to do globally

Suppose you shipped a broken CSS file. It's now cached in every PoP on earth, with a one-day TTL, and you can't wait a day. You issue a **purge** (or **invalidation**), a command that tells the CDN to drop that object everywhere so the next request fetches your fixed version.

Purging is hard for the same reason the CDN is valuable: the cache lives in hundreds of independent locations. The instruction has to reach every PoP, and until it does, that PoP keeps serving the old bytes.

It's like recalling a product from every store in the country. Providers make this fast. Cloudflare documents a typical global purge on the order of seconds [web: Cloudflare cache-purge documentation]. But *"fast"* is not *"instant,"* and it's not free to do constantly.

That shapes real designs in two ways:

1. **Prefer versioned URLs over purging.** Don't overwrite `/app.js` and purge it. Publish `/app.<contenthash>.js` and change the reference in your HTML. The new URL is a new cache key that was never cached, so it's correct everywhere the instant you point at it. There's no purge and no waiting, and the old version can expire on its own. Files that never change and are named by their content are the single most effective CDN pattern, because they avoid invalidation entirely.
2. **Keep purging for mistakes and for URLs you can't version**, like a broken deploy or a fixed API path. For content that changes on its own schedule, use short TTLs plus `stale-while-revalidate`. That directive lets the edge serve a slightly stale copy instantly while it refreshes in the background [web: MDN `stale-while-revalidate` documentation].

### 🔏 Private content: signed URLs and signed cookies

A CDN's cache is shared by design; that's what makes it cheap. So how do you serve a *private* object through it, like a paid video or a user's file in [object storage](/synapse/system-design-from-first-principles/building-blocks/object-storage-and-blobs)?

You don't put a login check at the edge. You give the authorized user a **signed URL** or **signed cookie**: a normal-looking link that carries a cryptographic signature and an expiry, produced by your origin with a secret key. The edge verifies both before serving, and it refuses anyone without a valid, unexpired signature [web: AWS CloudFront signed URLs and signed cookies documentation]. It works like a concert ticket. The door staff don't need to know who you are; they check that the ticket is real and that it's for tonight.

The [object-storage lesson](/synapse/system-design-from-first-principles/building-blocks/object-storage-and-blobs) uses the same mechanism for presigned URLs. Your application server authorizes *once* and creates a short-lived signed link. The heavy bytes then flow from the nearest edge to the user, without touching your application servers.

- **Signed URLs** suit one-off links, like a download button.
- **Signed cookies** suit access to *many* objects at once, like every segment of a streamed video, without signing each URL.

### 🧠 Edge compute, briefly

The provider already runs machines in hundreds of locations next to your users. The natural next step is to let *you* run a little logic there too. **Edge compute** (Cloudflare Workers, AWS Lambda@Edge, Fastly Compute) runs small functions at the PoP, before or instead of reaching your origin [web: Cloudflare Workers documentation; AWS Lambda@Edge documentation].

It's good for work that is *cheap, stateless, and latency-sensitive*:

- **Request manipulation and routing:** rewrite headers, split traffic for A/B tests, redirect by country, or normalize the cache key.
- **Authentication at the door:** validate a token or signed cookie, and reject bad requests at the edge instead of forwarding them.
- **Personalization on a cached page:** serve one cached HTML page to everyone, then insert the user's name or locale, so the expensive part stays cacheable.

**It is *not* a place to run your whole backend.** Edge functions have tight CPU and memory limits and short time limits. They also have no cheap access to your primary database, which still lives in one or a few regions. Reach across the ocean to that database from the edge, and you've brought back the very latency you came to remove.

The rule: **push compute to the edge only when it needs to be near the user and can act on data that is also near the user** (or on the request itself). Everything stateful and central stays central.

---

## ⚖️ Trade-offs

| Decision | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Long TTL | High hit ratio, minimal origin load, cheapest egress | Stale content lingers; purges become necessary | Immutable/versioned assets; content that rarely changes |
| Short TTL + `stale-while-revalidate` | Fresh content, no purge storms | More revalidation traffic, slightly lower hit ratio | Content that updates on its own schedule (feeds, prices) |
| Pull (origin-fill) | Zero pre-publishing work; fills on demand | First request per metro is a miss; cold-PoP penalty | The default — almost everything |
| Push (pre-warm) | Even the first request is a hit; no origin stampede | Operational effort; wasted storage for cold objects | Large, hot, predictable files (launch video, game patch) |
| Anycast routing | Instant failover, no DNS TTL wait | Less control over exact PoP selection | Provider-managed networks (e.g. Cloudflare) |
| DNS geo-routing | Fine-grained, per-metro answers | Failover bounded by DNS TTL; reflects resolver location | Multi-CDN, or where you steer traffic yourself |
| Versioned URLs | Correct everywhere instantly; no purge | Build tooling must rewrite references | Any deployable static asset — strongly preferred |
| Global purge | Fixes a bad object without a redeploy | Propagation delay; rate-limited; not instant | Broken deploys; un-versionable fixed paths |

---

## 🔢 Numbers that matter

- **The physics floor.** Light covers ~200,000 km/s in fiber, so a round trip grows ~1 ms per ~100 km. An edge in the same metro (<1 ms) versus an origin across an ocean (80+ ms) is a 50–100× latency gap that you cannot close any other way.
- **Tail delay is worse than the mean.** Cross-region round trips have reached several *minutes* at high percentiles. Even delay within a datacenter can exceed a minute during a switch reconfiguration <abbr title="[p. 350]">[i]</abbr>. A cache miss exposes the user to all of that. Serving from the edge limits it.
- **Hit ratio is leverage, not vanity.** Going from a 90% to a 99% hit ratio cuts requests to the origin roughly tenfold (10% → 1%). The miss path is the expensive one, so the hit ratio maps almost directly onto your latency and your infrastructure bill.
- **Page fan-out multiplies everything.** One page is dozens of assets, and a session is many pages. The gain per asset is small alone and enormous in total. That's why *"static assets on a CDN"* is the most universal optimization on the web.

---

## 🏭 In production

Nearly every large web property runs behind a CDN. The named providers (Cloudflare, Akamai, Fastly, AWS CloudFront, Google Cloud CDN) collectively sit in front of a large share of internet traffic [web: Cloudflare, Akamai company documentation]. A few patterns recur in how teams operate them.

**The two-tier cache.** Big CDNs don't run one flat layer of PoPs. They put many small edge PoPs close to users, and a smaller number of larger **regional/shield** caches behind them. A miss at a small edge checks the regional cache before crossing to your origin.

So your origin sees traffic from a handful of shields rather than every edge on earth. This is **origin shielding**. Without it, a popular object that expires everywhere at once would send a thundering herd to your origin [web: AWS CloudFront origin shield documentation].

**Video, as in the [YouTube](/synapse/system-design-from-first-principles/case-studies/youtube) case study.** Streaming is the classic CDN workload. Video is chopped into many small segment files, a few seconds each. Every segment never changes, is cacheable, and has a stable URL, and the player fetches them in sequence from the nearest edge. Because segments never change, the cache is trivially correct. Because they're close, startup is fast and rebuffering is rare.

Netflix took this to its logical end with Open Connect, which places its own cache appliances *inside* internet providers' networks. That's one step closer than a normal PoP [web: Netflix Open Connect documentation].

**File sync, as in the [Dropbox](/synapse/system-design-from-first-principles/case-studies/dropbox) case study.** Sometimes the heavy object is a user's file rather than public media. The CDN still carries the bytes, but signed URLs control access, and the origin is object storage rather than an application server. The application authorizes, creates a signed link, and steps out of the way, while the edge serves the file. This is where this lesson meets [object storage](/synapse/system-design-from-first-principles/building-blocks/object-storage-and-blobs).

**What operators watch:**

- **Cache-hit ratio per property.** A drop usually means a cache-key change, or a bad `Cache-Control` header that quietly disabled caching.
- **Origin traffic and request rate.** This drives the bill, and it shows how exposed you are if the CDN has a bad day.
- **Purge volume.** Constant purging means the team hasn't adopted versioned URLs.

The CDN also doubles as DDoS defense and TLS termination. TLS usually ends at the edge, so even fully dynamic, uncacheable traffic benefits. The handshake round trips happen on the short client↔edge path.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The private-data leak.** The single most dangerous CDN mistake is caching personalized or private content at a shared edge.

Take a page that shows *this* user's name, balance, or cart. Suppose it goes out with a `Cache-Control` header that allows caching, and a cache key that doesn't include the user's identity. The edge stores one user's private page and serves it to the *next* person who requests that URL. This has caused real, public data exposures.

The rule is absolute:

- **Mark responses that vary per user `Cache-Control: private, no-store`.** `private` keeps shared caches out, and `no-store` tells every cache not to keep a copy. `no-cache` alone is not enough, because it lets a shared cache store the response as long as it revalidates before reuse [web: MDN `Cache-Control` documentation].
- **If you *do* cache something per user, put the user's identity in the cache key.**

When in doubt, do not cache authenticated responses at a shared edge.

</div>

Interviewers reach for a few more traps:

- **"Just purge it" as a way to publish changes.** Global purge is not instant, and providers limit how often you can do it. The senior answer is versioned URLs, with purge reserved for mistakes. Expect the follow-up: *"Your CSS is cached with a one-day TTL and you just shipped a bug — fix it in production."* A strong answer names both the immediate purge and the structural fix (content-hashed filenames), so it never happens again.
- **Confusing a low hit ratio with a slow CDN.** A CDN that's *"not helping"* is almost always a caching-*configuration* problem. The cache key may be too specific, so a session cookie or `utm_` parameter splits every object into millions of variants. Or the origin may send `Cache-Control: no-cache` on things that are actually static. The fix is in the headers and the key.
- **Putting stateful logic at the edge.** An edge function that calls a single-region database on every request loses the latency win and adds a way to fail.
- **Forgetting the cold-cache cost.** *"Everything is served from the edge"* is only true once caches are warm. The first request per object per metro is a miss, and a mass invalidation makes *every* PoP cold at once. Origin shielding and staggered TTLs exist to soften that.
- **Treating the CDN as only for images.** It also terminates TLS, absorbs DDoS attacks, and increasingly runs compute. Reach for a CDN by default for any workload that is read-heavy, geographically spread out, and mostly static.

---

## ✅ Check yourself

```quiz
{"prompt": "Which of these is the SAFEST thing to cache at a shared CDN edge with a long TTL?", "options": ["A logged-in user's account dashboard HTML", "A product image referenced by a content-hashed URL like /img/shoe.a1b2c3.jpg", "The JSON response of GET /api/cart for the current user", "A Set-Cookie response that establishes a new session"], "answer": "A product image referenced by a content-hashed URL like /img/shoe.a1b2c3.jpg"}
```

```quiz
{"prompt": "A user in Mumbai requests a video for the first time and the nearest PoP has never seen it. What happens?", "options": ["The request fails until you push the file to that PoP", "A cache miss: the edge fetches it from origin once, stores it, and serves it — subsequent nearby users get a hit", "Every PoP worldwide fetches the file simultaneously to stay consistent", "The user is redirected to the origin in Virginia for the whole session"], "answer": "A cache miss: the edge fetches it from origin once, stores it, and serves it — subsequent nearby users get a hit"}
```

```quiz
{"prompt": "You shipped a broken /app.css (TTL: 24h) that is now cached in every PoP. What is the BEST durable fix going forward?", "options": ["Wait for the 24-hour TTL to expire everywhere", "Issue a global purge and keep overwriting /app.css on every deploy", "Purge once to stop the bleeding, then switch to content-hashed filenames like /app.<hash>.css so future deploys never need purging", "Lower every asset's TTL to a few seconds permanently"], "answer": "Purge once to stop the bleeding, then switch to content-hashed filenames like /app.<hash>.css so future deploys never need purging"}
```

<details>
<summary><strong>Q:</strong> Anycast and DNS geo-routing both send a user to a nearby edge. What does anycast give you that plain DNS geo-routing does not?</summary>

**A:** Failover that doesn't wait for a DNS TTL.

With DNS geo-routing, if the PoP you handed out goes down, clients keep dialing the dead address until their cached DNS answer expires. With anycast, every PoP announces the *same* IP over BGP. When one fails, the internet's routing shifts and delivers packets to the next-nearest PoP, with no DNS change to wait for.

The trade is control. You give up precise choice over which PoP a user hits, because BGP decides what "nearest" means. Large providers often combine both: anycast for the network, and DNS for coarser steering.

</details>

<details>
<summary><strong>Q:</strong> Your CDN hit ratio silently dropped from 96% to 40% overnight, origin load spiked, and nobody changed the CDN config. What do you investigate first?</summary>

**A:** Look for a change in the *cache key* or in the origin's caching *headers*. The CDN itself didn't change, so something upstream made objects stop matching or stop being cacheable. The prime suspects:

1. The origin started sending `Cache-Control: no-cache`/`private`. A framework upgrade or misconfigured middleware commonly does this to *all* responses.
2. A new query parameter or request header became part of the cache key and split one hot object into millions of variants. A tracking parameter like `utm_source`, or a per-request cookie, is the classic culprit.
3. A deploy changed asset URLs, so everything is cold at once.

You diagnose this by inspecting headers and cache-key configuration. The CDN isn't broken.

</details>

<details>
<summary><strong>Q:</strong> Why is running your primary application logic at the edge usually a mistake, even though the edge is closest to the user?</summary>

**A:** Because most application logic is *stateful*. It reads and writes a primary database that lives in one or a few regions. An edge function that calls that database on every request pays the full cross-region round trip anyway, which is the latency the edge was supposed to remove. It also adds a new way to fail and a new place to reason about consistency.

Edge compute wins only for work that is local to the *request* (header rewriting, routing, token validation, cache-key normalization) or that acts on data already copied to the edge. Push compute to the edge only when both the compute *and* the data it needs are near the user.

</details>

---

## 🔬 PoC — Proof of concepts

A CDN is mostly an HTTP cache placed close to users, so you can read the open building blocks:

- [MDN — HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) — the
  `Cache-Control`, `Vary` and revalidation semantics every edge decision rests on.
- [Apache Traffic Server](https://github.com/apache/trafficserver) — a production caching proxy that
  powered a real CDN; the open-source thing closest to what a CDN edge node actually runs.
- [Envoy](https://github.com/envoyproxy/envoy) — increasingly the edge/mid-tier proxy of choice;
  useful for seeing routing, TLS termination and cache filters as configuration.

---

## 📚 Sources

- DDIA2 ch. 9 p. 350 (cross-region round-trip tail latency reaching minutes at high percentiles; intra-DC delay exceeding a minute during topology reconfiguration — the tail a cache miss exposes).
- CDN internals (Tier-3, web): [web: Cloudflare *"What is Anycast?"* learning center] (anycast routing and failover); [web: AWS CloudFront developer documentation] (geo-DNS routing, signed URLs and signed cookies, origin shield); [web: MDN `Cache-Control`, `Vary`, and `stale-while-revalidate` documentation] (TTLs, cache-key headers, background revalidation); [web: Cloudflare cache-purge documentation] (global purge propagation on the order of seconds); [web: Cloudflare Workers and AWS Lambda@Edge documentation] (edge compute capabilities and constraints); [web: Netflix Open Connect documentation] (ISP-embedded caching appliances).
