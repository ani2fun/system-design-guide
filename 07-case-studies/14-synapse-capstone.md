---
title: "Capstone: Design Synapse — the Platform You're Reading"
summary: "The capstone inverts the book: design the interactive learning platform serving you this page — cache-first reads keyed by a git SHA, a sandbox that runs strangers' code without trusting a byte of it, async judging, and the honest napkin math from hundreds of users to millions."
essential: true
---

# 🎓 Capstone: Design Synapse — the Platform You're Reading

> **Prerequisites:** all of [Foundations](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs), [Caching](/synapse/system-design-from-first-principles/building-blocks/caching), [Design a Rate Limiter](/synapse/system-design-from-first-principles/case-studies/rate-limiter) | **You'll be able to:** run the delivery framework on a system you can actually inspect — every claim in this lesson is checkable against the live platform and its public repository; classify a workload into traffic classes and let that classification drive the whole architecture; and defend the two decisions that carry this design: content as version-addressed derived data, and untrusted code execution as a security tier, not a feature.

---

## 🤷 Why Bother?

Design an **interactive learning platform**. It serves books of technical lessons, with diagrams and
code that readers can edit and **run in the page**. It also has practice problems, judged against a
**hidden set of tests**. Authors write lessons as Markdown in a git repository. Readers anywhere in the
world get fast, searchable pages.

This is the fourteenth and final case study, and it plays by different rules, because it's the system
**serving you this page**. The decisions below aren't an interview sketch. People made them, shipped them,
and in several cases corrected them in production.

Where the honest answer is *"we got this wrong first,"*
the lesson says so. You can't inspect YouTube's or Uber's internals, but this implementation is public
([ani2fun/synapse](https://github.com/ani2fun/synapse)). You can check the arithmetic and read the code.

**Functional requirements:**

1. Readers browse books and read lessons: text, diagrams, and highlighted code.
2. Readers run code in several languages, and see the output, errors, time, and memory.
3. Readers solve practice problems. They edit a starter, run it against visible cases, **submit** it
   against a hidden set, and get a verdict (accepted, or wrong answer with the first failing case).
4. Authors publish by pushing Markdown to git, with no CMS (content management system) and no redeploy.
5. Editing and submitting need a sign-in. **Reading never requires an account**.

*Out of scope:* comments and social features, organizations, and paid seats. The real system has an AI
tutor, which this lesson deliberately leaves out.

**Non-functional requirements, with numbers:**

1. Reading is fast worldwide: the first byte of a lesson arrives in **≤ 200 ms** from any region.
2. Running code feels interactive: **p95 ≤ 2 s** from click to output.
3. Availability goals are explicit and unequal: 99.9% for reading, 99.5% for running code. **If something
   must degrade, running code goes before reading, never the reverse.**
4. Scale to **1M monthly active users (MAU)** without a redesign.
5. This one makes the design interesting. Requirement 2 means executing **arbitrary code from anonymous
   strangers, on your own hardware**, and that must never compromise the platform. Security is a core
   requirement here, not an afterthought.

---

## 💡 Intuition first

The naive build is one server. It renders Markdown on every request. When a reader clicks Run, it
executes their code with something like `exec()`, inside the server's own process. Say that out loud in an
interview, then take it apart. Each half fails differently, and the two failures are this design's two big ideas.

**The reading half is wasteful, not dangerous.** Rendering the same lesson on every request computes an
answer that changes only when an author pushes. A lesson is **derived data**: it depends only on the
content repository at a specific commit. That one observation does most of the work. Every commit has a
unique ID (a git SHA). A cached copy tagged with that ID is *correct by construction*. The entire read
path becomes a cache-design problem. You don't *"invalidate"* so much as *move to the next version*.

**The running half is dangerous, not wasteful.** `exec()` in your own process hands the machine to
whoever types in the editor. They can read your secrets, open connections, crash the host, or mine coins.
One instinct saves the design: **the sandbox is its own tier, not a library call.** Deploy it separately,
let it fail separately, and scale it separately. Its *job* is to be the only place where untrusted code
ever runs, with nothing worth stealing inside. It works like a bank's blast-proof room for opening
suspicious packages. You don't open them at the front desk.

Split the work along those lines, and you get three classes of traffic:

| Class | Share of requests | Character | Scaling lever |
|---|---|---|---|
| Reads (lessons, index, media, the pages themselves) | ~99% | public, cacheable, version-addressed | the CDN |
| Runs (`POST /run`) | ~1% | CPU-bound, interactive, **untrusted** | a sandbox fleet |
| Writes (submissions, account, grants) | «1% | small rows, judged asynchronously | one Postgres, barely |

(The shares count every request, including pages, media, and data. One lesson takes many.) Ninety-nine
percent of the traffic is a caching problem. The compute bill and the security threats both live in the
other 1%. Design accordingly.

---

## ⚙️ How it works

### 🧱 Core entities

- **Book / Lesson** — content, versioned by the git SHA of its repository. These aren't rows in a
  database. They're files in a repo, plus a form derived for reading (a parsed index and a payload per lesson).
- **User** — an identity from an external sign-in service. The platform never stores passwords.
- **Run** — temporary. Source, language, and input go in; output, status, and cost come out. We deliberately
  don't store it. A run is a conversation, not a record.
- **Submission** — the durable one: user, problem, source, verdict, and results per case. It's the only
  entity that keeps growing.
- **Grant** — a row on an allowlist, saying which users may *save* submissions. It's a safety valve for a
  platform where strangers can execute code.

### 🔌 The API

```
GET  /api/synapse/index                  → the catalog tree            (public, cacheable)
GET  /api/synapse/{book}/{ch}/{lesson}   → one lesson's payload        (public, cacheable)
POST /api/run          {language, source, stdin}  → 200 {output, status, time, memory}   (rate-limited)
POST /api/submissions  {problem, language, source} → 202 {id}          (auth + allowlist)
GET  /api/submissions/{id}               → {status, verdict?, firstFailure?}   (poll)
GET  /api/me                             → the verified caller         (auth)
```

Two decisions here are worth defending.

**Running is synchronous.** A run is interactive feedback, with a 2-second budget. A queue would add a
hop that helps the operator, not the reader. If the system is overloaded, it answers honestly with a `429`
("too many requests"), not with a place in line.

**Submitting is asynchronous.** Judging runs a whole hidden set of tests. So the API answers `202` with an
ID, and the client polls. A verdict in 4 s instead of 2 s costs nothing, because the value is the verdict itself.

The same sandbox sits underneath both, with opposite contracts on top. The *latency budgets* differ, not the
technology.

### 🗺️ High-level design

Five components carry the whole system:

1. **The web tier** is this reader. The server sends the text you're reading as finished HTML. The
   interactive parts (the code editor, diagrams, the algorithm visualizer) are **islands**, separate bundles
   that load only on pages that use them. A lesson needs tens of KiB of JavaScript up front, and you can
   read it before any of that arrives. This tier holds no state and no secrets.
2. **The origin API** is stateless. It checks sign-in tokens against cached public keys, serves content,
   passes runs to the sandbox, and owns submissions. Any copy can serve any request, so you scale by adding copies.
3. **The content pipeline** is a small helper process that pulls the content repository. The origin reads
   the current git SHA on each request and exposes it as `contentVersion`. An author's `git push` *is* the
   deploy. Nothing is rebuilt or restarted, and every cache picks up the new version by its key.
4. **The sandbox** ([go-judge](https://github.com/criyle/go-judge)) is its own deployment. It isolates each
   program using Linux features (namespaces and cgroups), with no network and hard limits on CPU, memory,
   and time. The origin talks to it privately, and readers never do.
5. **Postgres and the identity provider (Keycloak).** Postgres holds submissions and grants. Keycloak
   handles all sign-ins. The app verifies tokens locally, so Keycloak is involved only when someone logs in,
   never on every request.

A CDN (Cloudflare) sits in front of everything. It caches static files permanently, and content data as
`max-age=60, stale-while-revalidate=600`. Authors may wait about a minute to see a change. In exchange,
reading no longer depends on how much the origin can handle.

Here is the whole design as a **walkthrough**: the system in context, then the containers inside it.
Click the **Synapse** box to go down a level. The ◀ ▶ ⌂ controls take you back out.

```d2 boards name="c4-synapse-capstone" root="System Context"
direction: right

classes: {
  client: { style: { fill: "#f3f4f6"; stroke: "#6b7280"; font-color: "#111827" } }
  data:   { style: { fill: "#ffedd5"; stroke: "#ea580c"; font-color: "#7c2d12" } }
  edge:   { style: { fill: "#dbeafe"; stroke: "#2563eb"; font-color: "#1e3a8a" } }
  external: { style: { fill: "#f8fafc"; stroke: "#94a3b8"; font-color: "#475569"; stroke-dash: 3 } }
  svc:    { style: { fill: "#dcfce7"; stroke: "#16a34a"; font-color: "#14532d" } }
}

reader: "Reader\n[Person]" {
  class: client
  shape: person
}

author: "Author\n[Person]" {
  class: client
  shape: person
}

content_repo: "Content repository\n[git (GitHub)]" {
  class: external
  shape: cylinder
}

sys: "Synapse\n[Software System]" {
  class: svc
  link: layers.container
}

reader -> sys: "HTTPS: read, run, submit"
author -> content_repo: "git push (publishing)"

layers: {
  container: {
    direction: down

    reader: "Reader\n[Person]" {
      class: client
      shape: person
    }

    author: "Author\n[Person]" {
      class: client
      shape: person
    }

    content_repo: "Content repository\n[git (GitHub)]" {
      class: external
      shape: cylinder
    }

    edge: "Edge cache\n[Cloudflare]" {
      class: edge
    }

    spa: "Web app\n[Astro SSR · TS islands]" {
      class: client
    }

    api: "Origin API\n[Rust · axum]" {
      class: svc
    }

    content_sync: "Content checkout\n[git-sync sidecar]" {
      class: svc
    }

    sandbox: "Code sandbox\n[go-judge]" {
      class: svc
    }

    db: "Submissions store\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    idp: "Identity provider\n[Keycloak]" {
      class: external
    }

    edge -> api: "cache fill: content JSON (keyed by contentVersion)"
    spa -> edge: "lesson reads (mostly edge-served)"
    spa -> api: "POST /run (sync, rate-limited) · POST /submissions (202 + poll)"
    api -> content_sync: "read checkout + HEAD SHA"
    api -> sandbox: "execute run · judge hidden suite (per case)"
    api -> db: "submissions: pending → completed · grants"
    spa -> idp: "OIDC sign-in (once per session)"
    author -> content_repo: "git push (publishing)"
    content_sync -> content_repo: "pull (content follows the repo, no redeploy)"
  }
}
```

---

## 🤿 Deep dives

### 📦 The sandbox: running strangers' code without trusting a byte of it

The threat model is blunt: **assume the code is hostile.** Every choice follows from that.

**Isolation comes in layers, and each one assumes that the last one failed.**

- *Inside,* go-judge runs each program in its own Linux namespaces, which give it a private view of
  processes, files, and network. Quotas cap its CPU, memory, running time, and output. (A program that
  prints forever is an attack on your disk.)
- *There is no network at all.* That one choice stops stolen data from leaving, coin miners from working,
  and "download the real attack" from starting.
- *Around it,* the sandbox runs in its own container on dedicated machines, and rules block all outgoing
  traffic. Even a full escape lands somewhere with nothing to read and nowhere to call.
- *At larger scale,* the outer wall becomes stronger still (gVisor or Firecracker, which put more than a
  shared kernel between programs). We follow a *ratchet rule*: every step that adds sandbox capacity also adds
  matching isolation.

**Decide in advance how much damage a break-in can do.** The platform's own audit found that the app held an
administrator credential for the identity provider, just to delete accounts. An attacker who took over the
app could have administered *everything* there. The fix, now shipped, was a credential with exactly one
permission in exactly one area. An attacker can now at worst delete users in that area. That's bad, limited,
and recoverable.

Apply this everywhere. For each credential a component holds, say what an attacker could do with it. If the
sentence contains *"everything,"* narrow it.

**Calculate the capacity, so the fleet is a number and not a feeling.** At 1M MAU, expect ~10k people at
once at peak. Perhaps 2k are actively coding, with one run per ~5 min each. That's **~7 runs/s at peak**. At
~1 CPU-second per run, plan for 10–20 dedicated cores, able to burst to 5× that. Then:

- autoscale on the number of runs in progress;
- keep **warm processes ready for each language**, because starting an interpreter from cold ruins the p95;
- limit how much one user can run at once, so nobody can take over the fleet.

This is the only line in the budget that grows faster than usage, so it gets its own dashboard.

### 📄 Content as derived data: the read path that never needed a database

Content lives in git, and the running system holds a **checkout** of it, not a copy in Postgres. The origin
reads the checkout's current SHA on each request, and stamps it on every response. Three things follow.

**1. Publishing is `git push`.** The helper pulls, the SHA changes, and every cache that used the old SHA is
simply *out of date by key*. Nobody has to clear caches around the world, and nobody gets paged to ask *"did
the cache clear?"* (We tested this mechanically. Pointing the helper at a different clone changed the live
site with zero redeploys.)

**2. Caching comes with a proof of correctness.** A cached lesson tagged `abc123` is the right answer for as
long as the version *is* `abc123`. So the TTL only sets how soon readers see a new push. It isn't a gamble on
correctness. Today it's about 60 seconds. For a million users, you'd put the SHA in the URL and cache each
file for a year (`max-age=1y`). The origin then serves each lesson roughly **once per push per region**. It's
the same idea as the [news feed](/synapse/system-design-from-first-principles/case-studies/news-feed)'s
materialized timelines: prepare the result in advance, and serve it from the cheapest place that can hold it.

**3. Consistency is very cheap.** Content has **one writer** (git) and any number of readers. You have no
conflicts to resolve and no replication protocol to design. The hardest question is *"may authors wait a
minute to see their push?"*, and the answer is yes. Compare what the other case studies paid for having many
writers, and appreciate a workload that lets you *not* buy it.

### ⚖️ Judging: the write path that stays boring on purpose

1. The reader submits, and gets `202 {id}`.
2. The judge runs the hidden tests in the sandbox, one by one.
3. The row moves from `pending` to `completed`, with a verdict.
4. The client's next poll picks it up.

Three design points are worth naming in an interview:

- **The hidden tests never leave the server.** They aren't in the lesson, the browser's code, or any
  response. A wrong answer reveals *one* failing case to help the reader learn, and the server makes that
  choice deliberately. Send hidden tests to the browser *"for speed,"* and they're public.
- **Polling, not WebSockets.** A verdict takes a few seconds, and the client asks about once a second. A
  permanent connection would add state to a server that's proudly stateless, for no benefit.
- **Recovery is derived-data thinking again.** If the judge dies halfway, the row still says `pending`. A
  cleanup job queues old pending rows again, and judging restarts from the top. Verdicts are **idempotent**
  (same source, same tests, same verdict), so running twice is harmless. You need no exactly-once machinery.

At full scale, that's less than one write per second. One partitioned Postgres can carry this for years.
Sharding has a written trigger (*"write volume breaks the napkin math"*), and until it fires, the topic
doesn't come up.

### 🪪 Identity off the hot path

Signing in is a full exchange with Keycloak, using a standard called OIDC (OpenID Connect). It happens once
per session. On each *request*, the origin only checks the token's signature against public keys that it has
cached. **No identity call ever happens during a read, a run, or a submission.** The identity provider only
needs to handle bursts of logins, and it can even go down without taking reading with it. *"Reading never
requires an account"* is an availability decision disguised as a product decision.

One correction from this system's audit is worth carrying to interviews. Always compare usernames in **one
standard form** (lowercase). Otherwise `Alice` and `alice` are silently two people. That kind of bug
surfaces as a confusing 403 error six weeks later.

---

## 🧱 Component reference

<details>
<summary>8 components — what each one owns, the invariant it protects, and where it breaks</summary>

### 📚 Content repository
`Source repository` · `git (GitHub)`

Books are Markdown files in git, and this is where the whole platform's writing happens. `git push` **is** the
act of publishing: no CMS, no rebuild, no redeploy.

**Why git is the right database for content**

- **One writer, many readers.** Conflicts, replication protocols, and consensus simply don't arise.
- **Versions for free.** Every state of the content has a SHA. The system stamps each response with the SHA
  it came from, which makes every cache above it correct by key.
- **Review and rollback are git.** You fix a bad push with a revert. Authorship, history, and comparisons
  come at no design cost.

The honest trade-off is that you give up a CMS's comforts: previews, visual editing, and drafts for
non-technical authors. When your authors write in Markdown anyway, that's the cheap side of the trade.

### 🌍 Edge cache
`CDN` · `Cloudflare`

This is the read path's real capacity. At 1M MAU, the platform sees ~80 lesson loads/s at peak. The edge
answers ≥95% of them, which leaves the origin a few requests per second.

**What gets cached, and for how long**

- **Page files** have a hash of their content in the filename, so they're cached permanently.
- **Content data** uses `max-age=60, stale-while-revalidate=600`, tied to `contentVersion` (the git SHA).
  Authors may wait a minute, and reading no longer depends on the origin's capacity. A cached lesson tagged
  with a SHA stays the right answer for that SHA.
- **Media** is cached for a long time. At larger scale, it moves to object storage behind the same CDN.

**The version for a million users**

Put the SHA in the URL, and cache each file for a year (`max-age=1y`). The origin then serves each lesson
roughly **once per push per region**. The only thing that can be out of date is the *pointer* (which SHA is
current), never the *data*.

### 💻 Web app
`Web application` · `Astro SSR · TS islands`

This is the reading interface. The server sends a lesson's text as HTML, so reading works before any
JavaScript arrives, and without it. The interactive parts load as **islands**. The code editor, diagrams,
algorithm visualizer, and search are separate bundles, and they load only on pages that use them. Each page
needs tens of KiB of JavaScript up front, and an automated check fails the build if a page exceeds its budget.

**Responsibilities**

- Render lessons on the server, from the same public API that the edge caches. This tier holds no state and
  no secrets.
- Provide the workbench: edit a starter, call `POST /run` for quick feedback, or `POST /submissions` and
  poll about once a second for the verdict.
- Handle signing in with the identity provider, once per session. The token then travels with API calls, and
  the origin checks it locally.

**Design notes**

Anonymous readers get the full experience of reading and running code. Signing in unlocks only saved edits
and submissions. The server sends the verdict, including the one failing case it chooses to reveal. The
hidden tests never reach this component.

### ⚙️ Origin API
`Service` · `Rust · axum`

The **Origin API** is stateless, and every step in scaling relies on that. It keeps no sessions. Identity
arrives as a signed token, which it checks against cached public keys with local math and no network call. So
any copy can serve any request, and scaling out means adding copies.

**Responsibilities**

- **Content reads.** Serve the catalog and lessons from the git checkout, and stamp every response with
  `contentVersion`, so every cache above uses the right key.
- **Runs.** For `POST /run`, check the rate limit, then execute in the sandbox within the ~2 s budget. When
  overloaded, answer `429`, never a queue.
- **Submissions.** For `POST /submissions`, return `202 {id}`, judge the hidden tests in the background,
  move the row from `pending` to `completed`, and answer polls. The hidden tests never leave this process.
- **Grants and accounts.** Check the allowlist for saving submissions. Delete accounts with a credential
  that has one permission in one area.

Inside, it's a **modular monolith**: one program with cleanly separated parts (catalog, execution,
submission, identity). If one part's scaling ever clearly differs, those boundaries are where you'd split it
off. Running code would go first.

### 🛠️ Content checkout
`Worker` · `git-sync sidecar`

A small helper keeps a read-only clone of the content repository next to every copy of the origin. It's the
physical form of the design's central idea: **content is derived data, and it depends only on a git SHA.**

**How publishing works**

An author pushes Markdown. The helper pulls it. On the next request, the origin reads the new SHA and stamps
it on every response as `contentVersion`. Nothing is rebuilt, restarted, or purged. Every cache that used the
old SHA is simply *out of date by key*, and the edge refreshes within its TTL.

**Why a checkout and not a database**

Content has exactly **one writer** (git) and any number of readers, so there are no conflicts and no
replication protocol. The hardest question is *"may authors wait a minute to see their push?"* (Yes.) Each
copy of the origin can have its own clone, because the clones are read-only.

### 🛠️ Code sandbox
`Worker` · `go-judge`

This is the only place where untrusted code ever runs, and the component that the threat model is about:
**assume the code is hostile.**

**Isolation in layers (each assumes that the last one failed)**

1. Every program gets its own Linux namespaces (processes, files, network) and quotas: hard limits on CPU,
   memory, running time, and output.
2. **No network at all.** That stops stolen data from leaving, coin miners from working, and attacks that
   download their next stage.
3. It runs on dedicated machines, with outgoing traffic blocked. A full escape lands somewhere with nothing
   to read and nowhere to call.
4. At larger scale, a stronger outer wall (gVisor or Firecracker). Every step up in capacity ships with
   matching isolation.

**Capacity (the napkin math)**

~7 runs/s at peak for 1M MAU × ~1 CPU-second per run → 10–20 dedicated cores, able to burst to 5×. Autoscale
on runs in progress. Keep **warm processes for each language**, because cold starts ruin the p95. Limit each
user, so nobody takes over the fleet. This is the only cost that grows faster than usage.

### 🗄️ Submissions store
`Relational database` · `PostgreSQL`

This holds the only data that keeps growing: submissions (user, problem, source, verdict, results per case),
plus the allowlist. Everything else is either derived from git or temporary.

**Why one Postgres is the whole answer**

At 1M MAU, expect <1 submission/s at ~2 KB per row, or under 200 MB/day. Partition the table by time, and one
primary holds years of that. Move older partitions to object storage. Sharding has a written trigger
(*"write volume breaks the napkin math"*). Until it fires, we deliberately don't buy the complexity of a
distributed database.

**How it anchors judging**

A row moves from `pending` to `completed` as the judge works through the hidden tests. If the judge dies
halfway, the row still says `pending`. A cleanup job queues it again, and judging restarts from the top.
That's safe because verdicts are **idempotent** (same source, same tests, same verdict).

### 🪪 Identity provider
`Identity provider` · `Keycloak`

The platform owns **zero passwords**. It hands everything about credentials to this service through OIDC, a
standard for signing in, including signing in with another account such as GitHub.

**The property that matters: it's involved only when someone logs in**

On each request, the origin checks the token's signature against this service's public keys, which it has
cached. No identity call happens during a read, a run, or a submission. So you size it for bursts of logins
(tens per second even at 1M MAU). If it goes down, *signing in* stops, and reading continues.

**Lessons from operating it**

- Compare usernames in **one standard form** (lowercase) everywhere. Otherwise `Alice` and `alice` silently
  become two people, and it surfaces later as a confusing 403.
- The platform's admin credential for this service has one permission in one area. If someone steals it, they
  can delete users there, not administer everything.

</details>

## ⚖️ Trade-offs

| Decision | Chosen | The price, paid knowingly |
|---|---|---|
| Run contract | synchronous, rate-limited | a 429 under burst instead of a queue — protects interactivity, sheds load honestly |
| Submit contract | async 202 + poll | client complexity (poll loop) for a stateless origin and a spike-proof write path |
| Content store | git + derived read model | ~60 s publish latency (until SHA-addressed URLs); no CMS ergonomics |
| Deployment unit | modular monolith (hexagonal contexts) | one blast radius per deploy — but extraction seams are package boundaries, exercised only when a context's scaling diverges (the sandbox path first) |
| Identity | delegated OIDC, local JWT verification | you own zero passwords and no auth hot path; you inherit the IdP's availability on *login* only |
| Database | one Postgres (partitioned later) | a deliberate refusal of distributed-database complexity that the write volume never justified |

---

## 🔢 Numbers that matter

This is the napkin math behind the architecture. Work it out live in an interview, because these numbers *are*
the argument:

- 1M MAU → ~100k daily users → **~10k at once at peak**.
- Reading: one lesson per ~2 min per reader ≈ **80 loads/s at peak**. The CDN serves ≥95%, so the origin sees
  **a few per second**. A read replica of *anything* would be decoration.
- Running code: **~7/s at peak** × ~1 CPU-second → **10–20 sandbox cores**, able to burst to 5×.
- Submissions: **<1/s** at ~2 KB per row → under 200 MB/day, or years on one partitioned primary.
- Identity: checking a token is local math (microseconds). The identity provider sees only logins, **tens per
  second** even at peak.

The imbalance is the lesson. Readers load roughly a hundred lessons for every submission, and each load is
many requests. The only component whose cost grows faster than usage is the sandbox.

---

## 🏭 In production

This design runs at [synapse.kakde.eu](https://synapse.kakde.eu). It's at Stage 0 of its own scaling plan: one
small Kubernetes node, one copy of the origin, and Cloudflare at the edge. A push to git triggers everything
from build to deployment. Production always grades the homework, so here are some field notes:

- **A security header ate the diagrams.** We shipped a strict `Content-Security-Policy` (a header that limits
  what a page may load and run), and tested it only against signing in. It broke fonts and the code editor.
  Then, in a second incident, it broke every D2 diagram. The diagram library starts a `blob:` worker, which
  *inherits the page's policy*, and runs its layout engine through `new Function`. That needs `'unsafe-eval'`,
  which `'wasm-unsafe-eval'` doesn't cover. There are two morals. Test such a policy against your *heaviest*
  pages. And if your development setup doesn't send production's headers, it hides exactly this kind of breakage.
- **Dropping root broke the launcher.** We changed the container to run as an unprivileged user, and it
  crashed on startup. The program file had permissions `0744`, so only its owner could run it, and the owner
  was no longer the user running it. Changes like this fail at *file permissions*, not at concepts.
- **The cheapest wins were cache headers.** Caching static files permanently, and content data with
  `max-age=60, stale-while-revalidate=600`, moved reading to the edge. No other change gave us so much for so
  few lines.
- **We rebuilt the read path once, and a measurement drove it.** The first reader rendered everything in the
  browser. It was correct and complete, and on a mid-range phone, it took ~7 s before you could read
  anything. Several hundred KiB of JavaScript stood between the reader and 2 KiB of text. The rebuild sends
  finished HTML and loads interactive parts only when needed. Each page now needs tens of KiB up front, and an
  automated check enforces a **per-page** budget. This book keeps repeating the moral: reads are 99% of
  traffic, so the read path must be designed for that number.

The full growth plan (what triggers each stage, and what deliberately never changes) is in the repo's
[scaling plan](https://github.com/ani2fun/synapse/blob/main/docs/architecture/scaling-plan.md). This lesson
tells the same story as a narrative.

---

## 🪤 Pitfalls & interview traps

**Treating code execution as a feature instead of a threat.** When an interviewer asks "and how do you run the
code?", they aren't asking about function calls. The strong answer names the layers: isolated processes, no
network, dedicated machines, and what a stolen credential could reach. It also *assumes an escape* when it
works out the damage. `docker run` alone is a mid-level answer. Containers share the machine's kernel, and the
real question is what happens when that isn't enough.

**Putting the interactive path behind a queue.** Queue the Run button *"for scalability,"* and you trade the
product's feel for the operator's comfort, inside a 2-second budget. On interactive paths, push back at the
edge with a 429 and a clear message. Queues belong where people already expect to wait, like judging.

**Purging caches instead of versioning them.** If your plan includes "and then we invalidate the CDN," you've
signed up for purges around the world, timing problems, and copies that stay old forever. Put the version in
the key, and correctness takes care of itself. Say *"addressed by content, never changes, and only the pointer
has a TTL,"* and watch the interview change tone.

**Shipping the hidden tests.** If the browser does the judging ("run the tests locally for speed"), you've
published the answer key. Judging belongs on the server, for the same reason that a store calculates prices there.

**The leveling bar:**

- **Mid-level:** a clean API split (run now, submit and wait), a sandbox that exists, and content cached somehow.
- **Senior:** the table of traffic classes drives the design. Isolation has layers, and the possible damage is
  named. Caches use versions, with the reasoning for why that's correct.
- **Staff+:** the napkin math produces the size of the fleet. What degrades first is a written product decision.
  And the choice of one program over many rests on measurements, not fashion.

---

## ✅ Check yourself

```quiz
{"prompt": "Synapse serves lesson JSON with a 60-second TTL. An author pushes a fix. What makes the cached copies safe to keep serving until they expire?", "options": ["The CDN purges them automatically on push", "Every cached response is keyed to the content version (a git SHA) it was derived from — it stays a correct answer for that version", "Postgres replication propagates the change to the edge", "They are not safe — a 60s TTL always risks serving wrong data"], "answer": "Every cached response is keyed to the content version (a git SHA) it was derived from — it stays a correct answer for that version"}
```

```quiz
{"prompt": "Why is POST /run synchronous while POST /submissions returns 202 + poll, when both execute code in the same sandbox?", "options": ["Runs are cheaper to execute than submissions", "Their latency budgets differ: a run is interactive feedback inside ~2s, a verdict is a result the reader will wait a few seconds for", "Submissions require authentication, which forces async processing", "The sandbox can only execute one submission at a time"], "answer": "Their latency budgets differ: a run is interactive feedback inside ~2s, a verdict is a result the reader will wait a few seconds for"}
```

```quiz
{"prompt": "The judge crashes halfway through a submission's hidden suite. What makes 'just re-run it from the top' a complete recovery story?", "options": ["The queue guarantees exactly-once delivery", "Each case's result was checkpointed, so it resumes mid-suite", "Verdict computation is idempotent — same source, same suite, same verdict — so at-least-once re-execution converges on the right answer", "Submissions are lost on crash and the user must resubmit"], "answer": "Verdict computation is idempotent — same source, same suite, same verdict — so at-least-once re-execution converges on the right answer"}
```

```quiz
{"prompt": "At 1M MAU the napkin math says ~80 lesson loads/s and ~7 runs/s at peak. Where does the engineering effort go, and why?", "options": ["Reads — 80/s is more than 7/s, so the read path needs sharding first", "Runs — reads are ≥95% CDN-served (origin sees single digits/s), while the sandbox fleet is real CPU, real cost, and a real threat model", "Both equally — traffic classes should be scaled together", "Neither — Postgres is the bottleneck at this scale"], "answer": "Runs — reads are ≥95% CDN-served (origin sees single digits/s), while the sandbox fleet is real CPU, real cost, and a real threat model"}
```

<details>
<summary><strong>Q:</strong> A security review assumes an attacker fully escapes the code sandbox. Walk the containment story outward and name the design rule that limits the damage.</summary>

**A:** Work outward, one layer at a time:

1. The attacker is in a container whose outgoing traffic is blocked. They have nothing to call home to.
2. That container runs on dedicated machines. No other workloads are there to attack.
3. What remains is the real question: which credentials can they reach?

The design rule is **least privilege, with the damage written down.** For every credential a component holds,
say what an attacker could do with it, and narrow it until the sentence no longer contains "everything."

The platform's own audit applied exactly this. It replaced an administrator credential for the identity provider
with one that has a single permission in a single area. "Administer everything" became "delete users here."

The senior signal is designing for *when* the sandbox fails, not arguing that it won't.

</details>

---

## 🔬 PoC — Proof of concepts

This capstone is unusual. Its proof of concept isn't a demo in `_proof-of-concepts/`. It's the *entire
platform you're reading this on*. Every repository below is public, and a whole book designs them from first
principles.

- [ani2fun/synapse](https://github.com/ani2fun/synapse) — the application: the Rust axum server, the
  Astro web tier, the visualization engine and the sandbox/judging/identity contexts this case study
  discusses.
- [ani2fun/system-design-guide](https://github.com/ani2fun/system-design-guide) — this book, and the
  [`_proof-of-concepts/`](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts)
  directory that backs every *other* case study above.
- [ani2fun/synapse-content](https://github.com/ani2fun/synapse-content) — the content spine: the blog,
  the category declarations and the shared D2 theme and component library every diagram in this book is drawn with.
  The platform reads its library from several repositories at once and merges them into a single
  catalog, which is how this book is maintained on its own without its URL moving.
- [Synapse — Part 2, the deep dive](/synapse/synapse-features/index) — the second half of the Synapse
  book, which documents this exact system in depth: architecture, the ten bounded contexts, the measured numbers,
  and the content pipeline that turned this lesson into a page.

---

## 📚 Sources

- <a href="https://github.com/ani2fun/synapse" target="_blank" rel="noopener noreferrer">ani2fun/synapse</a> — the implementation this lesson describes:
  the architecture decision records (`docs/adr/`), the architecture docs (`docs/architecture/`), and
  the <a href="https://github.com/ani2fun/synapse/blob/main/docs/architecture/scaling-plan.md" target="_blank" rel="noopener noreferrer">scaling plan</a> whose
  napkin math this lesson shares.
- <a href="https://github.com/criyle/go-judge" target="_blank" rel="noopener noreferrer">go-judge</a> — the sandbox: namespace/cgroup isolation, process
  pooling, and the quota model the run path builds on.
- [Design a News Feed](/synapse/system-design-from-first-principles/case-studies/news-feed) — the
  derived-data and materialized-view reasoning this lesson applies to content
  (per DDIA2's home-timeline case study).
- Production incidents referenced (CSP vs the diagram worker, the non-root launcher, cache
  headers) are from this deployment's own build log — documented forward in the repo's build book.
