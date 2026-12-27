---
title: "Design a Web Crawler"
summary: "The distributed-pipeline canonical: 10B pages against a 5-day clock, a frontier that is much more than a queue, a fetch pipeline where every stage must survive being killed mid-step, and an internet that actively fights back."
essential: true
---

# 🕷️ Design a Web Crawler

> **Prerequisites:** [Design YouTube](/synapse/system-design-from-first-principles/case-studies/youtube), [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) | **You'll be able to:** decompose a crawl into retry-safe pipeline stages and state exactly what visibility timeouts, acknowledgments, and DLQs each guarantee; design a frontier that enforces per-domain politeness without stalling global throughput; run the crawl-rate arithmetic that turns *"10 billion pages in 5 days"* into a machine count.

---

## 🤷 Why Bother?

*"Design a web crawler"* means designing a program that starts from a set of seed URLs. It downloads each page, extracts the text, finds the links, and follows them, until it has swept nearly the whole reachable web.

The modern reason to build one is clear: the text trains a large language model (LLM). The crawler is the front end of the data-preparation flow that DDIA describes, where raw website text lands in an object store and is then cleaned, deduplicated, and tokenized <abbr title="[DDIA2 p. 479]">[i]</abbr>. A search engine would add indexing and ranking on top, but either way the interview focuses on the crawl.

This is our eighth run of [the delivery framework](/synapse/system-design-from-first-principles/foundations/the-interview-at-10000-feet), and it breaks the mold in two ways:

- **There is no user.** Nobody clicks anything. The *"client"* is a data-science team that wants a pile of text. The systems we talk to are millions of web servers that we don't own, and they're unreliable and sometimes hostile.
- **The defining constraint is a deadline.** It isn't a latency target on a request. It's a hard time budget for a job.

**Functional requirements**:

1. Crawl the web, starting from a given set of seed URLs.
2. Extract the text from each page and store it for later processing.

*Out of scope*: processing the text (the actual training), images and video, pages rendered by JavaScript, and pages behind a login. State one assumption too. You can't reach every page, so *"crawl the web"* means the vast majority that you can reach. Confirming that with the interviewer is cheap insurance.

**Non-functional requirements, with numbers**:

1. **Fault tolerance**: handle failures gracefully, and resume without losing progress. With millions of external servers, failure isn't an edge case. It's the normal state.
2. **Politeness**: follow robots.txt, and never overload a website's servers.
3. **Efficiency**: finish the crawl in **under 5 days**.
4. **Scalability**: handle **10 billion pages**, **2 MB** each on average. (Ask for these numbers up front, because they drive everything.)

Notice the tension ([non-functional requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements)). Requirements 3 and 4 say to crawl as fast as possible. Requirement 2 says to crawl each site as *slowly* as it demands. A crawler is a race car with a separate speed limit on every street, and most of the design lives in that tension.

We leave out freshness, meaning crawling pages again as they change, because this is a one-time job. We'll return to it briefly in production.

---

## 💡 Intuition first

The naive crawler is a few lines of code, and you should write it in your head before you design anything:

```python
import re
from typing import Dict, List, Set

# A five-page stand-in for the web, so the crawl below actually runs.
# Only these three helpers are fake; the crawl loop is the real thing.
PAGES: Dict[str, str] = {
    "http://a.example/":  "<p>alpha</p>   <a href='http://a.example/b'>b</a> <a href='http://c.example/'>c</a>",
    "http://a.example/b": "<p>beta</p>    <a href='http://a.example/'>home</a> <a href='http://a.example/d'>d</a>",
    "http://a.example/d": "<p>delta</p>   <a href='http://a.example/b'>b</a>",
    "http://c.example/":  "<p>gamma</p>   <a href='http://c.example/e'>e</a>",
    "http://c.example/e": "<p>epsilon</p>",
}

corpus: List[str] = []
seed_urls: List[str] = ["http://a.example/"]

def fetch(url: str) -> str:                 # in reality: an HTTP GET
    return PAGES.get(url, "")

def extract_text(html: str) -> str:
    return " ".join(re.findall(r"<p>(.*?)</p>", html))

def extract_links(html: str) -> List[str]:
    return re.findall(r"href='([^']+)'", html)

def store_text(text: str) -> None:          # in reality: a write to blob storage
    corpus.append(text)


if __name__ == "__main__":
    # ── the naive crawler: a while-loop and a list ──────────────────
    frontier: List[str] = list(seed_urls)
    seen: Set[str] = set(seed_urls)   # seed it, or a link home re-crawls the seed
    while frontier:
        url = frontier.pop(0)
        html = fetch(url)             # network call to someone else's server
        store_text(extract_text(html))
        for link in extract_links(html):
            if link not in seen:
                seen.add(link)
                frontier.append(link)
    # ───────────────────────────────────────────────────────────────

    print("pages crawled:", len(seen))
    print("text captured:", " | ".join(t for t in corpus if t))
```

It's a while-loop with a list. It's genuinely correct on a small site. At web scale it dies three deaths, and each one names a deep dive.

**Death 1: it never finishes.** It has one process and one connection, and it fetches pages one at a time. Even at an optimistic 10 pages per second, 10 billion pages take 10^9 seconds, or over thirty years. Your [estimation](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) reflex should fire: this work mostly waits on the network, and pages don't depend on each other, so run many fetchers in parallel. But that instantly turns the innocent `frontier` list and `seen` set into *shared, distributed state*, and those are the actual design problems.

**Death 2: it gets banned.** The loop fetches URLs in the order it found them, and most links on a page point to the same site. After a few hops, the list holds thousands of URLs in a row from one site, and the loop hammers it as fast as the connection allows. To that site, this looks like an attack. The loop also ignores robots.txt, the file where a site tells crawlers what they may fetch and how fast. Real sites respond with "too many requests" errors (429s), IP bans, and complaints. Politeness isn't etiquette. It keeps the crawl legal, welcome, and unblocked.

**Death 3: it forgets everything, and it repeats itself.**

- *It forgets.* The list and the seen set live in memory. One crash at page 4 billion, and the crawl starts again from zero.
- *It repeats.* `seen` compares raw URLs. But `http://example.com`, `https://www.example.com/`, and `example.com/index.html` can be the same page, and completely different URLs often serve the same content. The crawler burns its 5-day budget fetching what it already has. On *"crawler trap"* pages, it can loop forever.

**One corrected instinct for each death:**

- Move the shared state out of memory. The list becomes a durable, distributed [queue](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers), and the seen set becomes a database.
- Make the list aware of domains, so requests to each site are spaced out no matter how many fetchers you run.
- Build a pipeline of small stages that are safe to retry, with durable checkpoints. Any machine can die at any moment and cost you one message, not the crawl.

---

## ⚙️ How it works

### 🧱 Core entities: a to-do list, a result, and a per-site contract

No user touches this system, so think in terms of the state it keeps. Crawlers call their to-do list the **frontier**.

- **Frontier entry (a URL to crawl)** — the unit of work. It holds the URL plus some bookkeeping: status, retry count, how many links deep we found it, and later, where its HTML and text are stored. It's a row in the Metadata DB's URL table. The queue carries only its ID (more on why below).
- **Page (the result)** — the raw HTML and the extracted text, stored as files in object storage that never change. The URL row points to them. The text files *are* what we were asked to build.
- **Domain state (the politeness contract)** — one row per domain, holding its robots.txt rules (what's forbidden, how long to wait between requests) and when we last crawled it. This lets a thousand fetchers behave like one polite visitor per site.

### 🔌 The API — mostly internal, and say so

There's no public API to design, and saying so with confidence is itself a good signal. For data-processing questions, define the **system interface** instead:

- **Input:** a set of seed URLs.
- **Output:** text extracted from web pages, in blob storage, for the training pipeline.

Everything else, such as messages between stages, is internal plumbing. Good [API design](/synapse/system-design-from-first-principles/foundations/api-design) habits still help with one thing, the *data flow*: take a URL from the frontier → resolve DNS → fetch the HTML → extract the text → store it → extract the links → enqueue the new URLs → repeat.

### 🗺️ High-level architecture

The architecture is that data flow, made durable. You put a queue between the expensive steps, blob storage behind every large file, and a metadata database in the middle as shared memory.

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
web: "The web\n(external servers)" {class: client}
dns: "DNS providers\ncached, round-robin" {class: edge}
frontier: "Frontier queue (SQS)\nURL ids only" {class: async}
dlq: "Dead-letter queue\nunfetchable URLs" {class: async}
fetch: "URL Fetcher fleet\npoliteness gate + GET" {class: svc}
rl: "Rate limiter (Redis)\nper-domain sliding window" {class: data}
meta: "Metadata DB (DynamoDB)\nURL table · Domain table" {class: data}
rawhtml: "Blob store (S3)\nraw HTML" {class: data}
procq: "Processing queue (SQS)" {class: async}
parse: "Parser workers\ntext + link extraction" {class: svc}
text: "Blob store (S3)\nextracted text corpus" {class: data}
frontier -> fetch: "receive URL id"
fetch -> meta: "robots rules ·\nlast-crawl time"
fetch -> rl: "this domain,\nthis second?"
fetch -> dns: "resolve host"
fetch -> web: "GET page"
fetch -> rawhtml: "put raw HTML"
fetch -> procq: "enqueue parsed-me-next"
frontier -> dlq: "after 5 failed receives" {style.stroke-dash: 3}
procq -> parse: "receive page id"
parse -> rawhtml: "read HTML"
parse -> text: "put extracted text"
parse -> meta: "normalize + seen-check\ndiscovered links"
parse -> frontier: "enqueue unseen URLs"
```

Walk through the loop:

1. The **frontier queue** holds the URLs waiting to be crawled. You fill it with the seeds, and the parsers keep adding to it. We'll choose SQS (Amazon's managed queue), for reasons that the second deep dive makes precise.
2. A **fetcher** takes a URL. It checks the domain's rules in the Metadata DB and the rate limiter in Redis. This is the politeness gate.
3. The fetcher resolves the host through cached **DNS**, fetches the page, writes the raw HTML to **blob storage**, and enqueues a pointer for parsing.
4. A **parser worker** reads the HTML back and writes the extracted text to blob storage.
5. The parser checks every link it found against the Metadata DB and enqueues only the new ones. That closes the loop.

Why blob storage (S3) for the pages? 10B × 2 MB is petabytes of HTML, which wants cheap, durable object storage. The same instinct sent [YouTube](/synapse/system-design-from-first-principles/case-studies/youtube)'s video bytes and [Dropbox](/synapse/system-design-from-first-principles/case-studies/dropbox)'s file chunks there.

One tip: ask where the seed URLs come from. They're almost always given, but asking shows that you're thinking about the whole problem. If pressed, suggest major directories, news sites, and popular domains.

---

## 🤿 Deep dives

### 🗺️ 1. The frontier is much more than a queue

The naive design treats the frontier as a first-in, first-out (FIFO) list. At scale, it's the **scheduler of the entire system**. It must answer a question that a plain queue can't: *of all the URLs I could crawl right now, which am I allowed to crawl, and which is worth crawling first?*

**Allowed: robots.txt and the crawl delay.** The first time you meet a domain, fetch its robots.txt, parse it, and store the rules in the Domain table. (We assume you do this once. Real crawlers refresh it, so expect that to come up.) Then, for every URL you take off the queue:

- *If the path is forbidden,* acknowledge the message, which deletes it, and move on.
- *If it's allowed, but the site's `Crawl-delay` hasn't passed yet,* **put the URL back with a delay**. SQS's `DelaySeconds` keeps the new message hidden until the wait is over.
- *If enough time has passed,* fetch the page and update the timestamp.

The queue itself becomes the waiting room. URLs that arrived too early come around again instead of blocking a worker. One detail matters: send a *new*, delayed message and delete the old one. If you just let the old one time out, every polite wait counts as a failed attempt, and good URLs end up in the dead-letter queue.

**Allowed: the global rate limit.** Following robots.txt doesn't stop your own fleet from piling on. With N fetchers working independently, all N can hit the same domain at the same instant. We use a common rule of thumb, **1 request per second per domain**, and enforce it *globally* with a central rate limiter in Redis. It keeps one sliding-window counter per domain, and every fetcher checks it before making a request.

Add one production detail: **jitter**. If many fetchers wait on the same domain, they all retry the instant its window resets. One wins, and the rest stampede again, in step. A small random delay per fetcher breaks the rhythm.

**Shard the frontier by domain.** Politeness limits throughput, and that shapes the frontier. At 1 request/second, a domain with a million pages needs a million seconds, or about 11.6 days. That one domain breaks the 5-day budget by itself. (This is our arithmetic, from the politeness rule above.)

So throughput per domain is *capped*, and total speed can only come from **breadth**: crawling many thousands of domains at once, with one polite stream each. The frontier must mix domains rather than serve them in the order it found them.

The clearest way to picture this is a supermarket with one checkout lane per site. Every URL of a site waits in that site's lane. Workers go around the lanes, and a lane that has to wait delays only itself. Classic crawlers build exactly this, with one queue per host.

Our design gets the same effect from three simpler parts: a shared queue, a rate window per domain in Redis, and delayed messages for URLs that must wait. Know both versions, because the interviewer may push on either.

**Worth crawling first: priorities.** For a one-time crawl that builds a training set, FIFO plus politeness is defensible. You'll fetch every page you can reach eventually, and coverage is what counts. Say that, then say what would change. A search engine needs fresh pages, so it wants a **priority frontier** that orders URLs by importance and by when they're due again. You'd add a **URL Scheduler** that decides what enters the frontier and when, instead of letting parsers enqueue directly. The trade-offs table prices that choice.

### ⛓️ 2. The fetch pipeline: a fault-tolerant multi-step process

The first deep dive decided *what* to crawl next. This one makes the crawl **unkillable**.

The naive crawler does everything in one place (DNS, fetch, extract, enqueue), so any failure loses all progress on that page. The fix is to **split the work into stages** connected by queues, each small enough to retry cheaply.

DDIA describes the same idea for batch processing. Keep parallel tasks independent, so you can retry **one task** instead of the whole job: delete its partial output and run it again <abbr title="[DDIA2 pp. 465–466]">[i]</abbr>.

MapReduce survived constant machine failures by writing every intermediate result to durable storage before the next stage read it <abbr title="[DDIA2 p. 466]">[i]</abbr>. Each of our stages does the same. It saves its output before it acknowledges the message that triggered it.

We use two stages:

- **URL Fetcher:** fetch the HTML, and store it raw in blob storage.
- **Text & URL Extraction:** read the HTML, store the text, and find the links.

(You *could* split text and link extraction further, but it isn't worth the overhead.) The boundary between the stages pays off beyond fault tolerance. Suppose the machine-learning team later wants image descriptions included. You run the cheap parsing stage again over the stored HTML, without fetching a single page.

**Two rules make the stages safe:**

1. **The queue carries pointers, not payloads.** Queues aren't built for 2 MB messages. So the message is just the URL's ID in the Metadata DB.
2. **Acknowledge only after the output is durable.** The consumer tells the broker that it has finished, so the message can be deleted. If that acknowledgment never comes, the broker gives the message to another consumer <abbr title="[DDIA2 p. 493]">[i]</abbr>.

In SQS, receiving a message starts a **visibility timeout**, during which other consumers can't see it. The fetcher deletes the message only once the HTML is safely in blob storage. If a fetcher dies mid-page, it never deletes the message.

The message reappears after the timeout, and another fetcher picks it up `[web: SQS visibility timeout]`. Crash recovery is nobody's job. The queue does it by default. The parsing stage uses the same contract.

Watch one URL survive the pipeline:

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
step: "Step 1 of 3 — claim, politeness gate, fetch, checkpoint" {shape: text; near: top-center; style: {font-size: 20; bold: true}}
frontier: "Frontier (SQS)" {class: async}
fetch: "Fetcher" {class: svc}
meta: "Metadata DB\nrobots rules · last crawl" {class: data}
web: "example.com" {class: client}
rawhtml: "S3: raw HTML" {class: data}
frontier -> fetch: "1 · receive url-42\n(visibility timeout starts)"
fetch -> meta: "2 · allowed? delay elapsed?"
fetch -> web: "3 · GET /page"
fetch -> rawhtml: "4 · put HTML —\nidempotent, keyed by URL"
```

```d2
direction: right
classes: {
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
step: "Step 2 of 3 — ack, hand off, extract" {shape: text; near: top-center; style: {font-size: 20; bold: true}}
frontier: "Frontier (SQS)" {class: async}
fetch: "Fetcher" {class: svc}
procq: "Processing queue (SQS)" {class: async}
parse: "Parser worker" {class: svc}
text: "S3: extracted text" {class: data}
fetch -> frontier: "5 · delete url-42\n(ack — HTML is durable)"
fetch -> procq: "6 · enqueue page-42"
procq -> parse: "7 · receive page-42\n(its own visibility timeout)"
parse -> text: "8 · put extracted text"
```

```d2
direction: right
classes: {
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
step: "Step 3 of 3 — discover, dedup, re-enter the frontier" {shape: text; near: top-center; style: {font-size: 20; bold: true}}
parse: "Parser worker" {class: svc}
meta: "Metadata DB\nURL table (seen-set)" {class: data}
frontier: "Frontier (SQS)" {class: async}
procq: "Processing queue (SQS)" {class: async}
parse -> meta: "9 · normalize 30 links ·\nseen-check → 12 unseen"
parse -> frontier: "10 · enqueue the 12 —\nthe loop closes"
parse -> procq: "11 · delete page-42 (ack)"
```

**Retries, backoff, and the dead-letter queue.** Fetching fails more than anything else here. Servers are down, pages have moved, connections crawl. So design for failure. You have three options:

- *A timer in memory.* A crash loses it, and waiting a few seconds rarely helps.
- *Retry topics on Kafka,* with a retry time in each message. It works, but you build and maintain it.
- *SQS redelivery (our choice).* The queue brings unacknowledged messages back by itself. You add the backoff: after each failure, the consumer sets a longer wait before the message reappears, such as 30 seconds → 2 minutes → 5 minutes → 15 minutes.

Retries must also end. SQS counts how often a message has been received. After 5 attempts, it moves the message to a **dead-letter queue** (DLQ), and we treat the page as unreachable.

The DLQ handles what's often called a **poison message**, one that crashes its consumer every time. Without a DLQ, it would come back forever, wasting resources or blocking progress. Moving it aside unblocks the pipeline. Someone watches the DLQ and can inspect, fix, or drop what collects there <abbr title="[DDIA2 pp. 494–495]">[i]</abbr>.

Crawlers meet their own kinds of poison: malformed HTML that crashes the parser, a 2 GB *"page,"* a server that answers one byte per second. Each uses up its retries and lands in the DLQ instead of eating the fleet.

```mermaid
sequenceDiagram
    autonumber
    participant F as Frontier (SQS)
    participant C as Fetcher
    participant W as example.com
    participant B as Blob store (S3)
    participant D as Dead-letter queue
    C->>F: receive url-42 (visibility timeout starts)
    C->>W: GET /page
    alt 200 OK
        W-->>C: HTML
        C->>B: put raw HTML (keyed by URL)
        C->>F: delete url-42 (ack)
    else timeout / 5xx / fetcher crash
        Note over F: no ack before the visibility timeout expires
        F->>C: redeliver url-42 — backoff 30s, 2m, 5m, up to 15m
    end
    opt receive count exceeds 5
        F->>D: move url-42 to DLQ
        Note over D: operator triages — site declared offline, unscrapable
    end
```

**Name the guarantee honestly.** Visibility timeouts give you **at-least-once** delivery, not exactly-once. Suppose a fetcher stores the HTML and then dies *before it deletes the message*. The URL is delivered again and fetched again. DDIA describes the same window for log consumers that fail between processing a message and recording their offset <abbr title="[DDIA2 p. 498]">[i]</abbr>.

The pipeline absorbs duplicates through [**idempotence**](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once): doing something many times has the same effect as doing it once <abbr title="[DDIA2 p. 528]">[i]</abbr>.

- HTML is stored under a key made from the URL, so writing it again just overwrites it.
- Updating the URL's status a second time changes nothing.
- The seen check catches links that we find again.

A duplicate costs one wasted fetch, never a corrupted result.

With Kafka, you'd get the same at-least-once shape through different mechanics. Messages stay in the log, and consumers advance their offsets only after processing <abbr title="[DDIA2 p. 498]">[i]</abbr>. So the choice between SQS and Kafka here is about convenience (delays per message, built-in DLQs), not guarantees. A question at the end runs that comparison properly.

If this feels familiar, it should. It's [Uber](/synapse/system-design-from-first-principles/case-studies/uber)'s durable workflow with the humans removed. Every arrow is a place where a machine can die, every step saves its work, and every retry is safe.

### 🧽 3. Dedup at scale: seen URLs and seen content

Redundant work quietly kills efficiency, and it comes in two layers.

**Layer 1: don't crawl the same URL twice.** Before a link enters the frontier, the parser looks it up in the URL table and enqueues it only if it's new. The subtle part is **normalization**, which turns different spellings of a URL into one standard form:

- lowercase the scheme and host;
- remove fragments (`#top`) and default ports;
- resolve relative paths;
- treat trailing slashes consistently.

The check then compares standard forms rather than raw strings, which solves the repetition in Death 3.

**This check is busier than it looks.** At ~23,000 pages/second and, say, 30 links per page, that's roughly 700,000 checks per second. (Our arithmetic; the 30 is illustrative.) Each is a simple lookup by key, which a hash [index](/synapse/system-design-from-first-principles/data-foundations/indexing) handles well. But no single node takes that rate. Shard the table by a hash of the URL, send lookups in batches, and cache the popular links that appear on every page of a site.

**Layer 2: don't keep the same content twice.** Different URLs often serve identical pages: `example.com` and `www.example.com`, mirrors, syndicated articles. Whole domains can be copies of others. URL dedup can't see this; only the bytes can. So **hash the (normalized) content** of each page and check whether you've already stored that hash. If so, skip extraction and storage.

This matters twice as much for LLM training, where near-duplicate documents get removed during data preparation anyway <abbr title="[DDIA2 p. 479]">[i]</abbr>. Filtering exact copies early shrinks everything downstream. [Dropbox](/synapse/system-design-from-first-principles/case-studies/dropbox) used the same move, fingerprinting a chunk to avoid uploading it again.

**Exact set or Bloom filter?** For content, you have two options:

- **An indexed column.** Store each hash in the Metadata DB, and look it up once per page. A 10-billion-row index with ~23,000 lookups a second sounds scary. Push back on that. Modern databases handle large indexes well, and the cost is reasonable at this scale.
- **A Bloom filter.** This probabilistic set (Redis offers one) answers *"definitely not seen"* or *"probably seen"* in constant time, using a fraction of the memory. The price is **false positives**. *"Probably seen"* is sometimes wrong, and each mistake silently skips a page you've never seen. For someone building a corpus, that's quiet data loss.

Our verdict is refreshingly boring. Candidates reach for the Bloom filter because it's famous, and the indexed lookup is the more practical choice here. If you do use one, use it as a *first check* on the busy URL path. *"Definitely not seen"* is always right, so you can skip the lookup.

Confirm every *"probably seen"* against the exact set. You save most of the work and lose no pages. [Probabilistic Data Structures](/synapse/system-design-from-first-principles/building-blocks/probabilistic-data-structures) covers them in full.

Here is the whole design as a **walkthrough**, in three boards rather than one picture: the system in
context, its containers, and the code level inside the frontier. Click any box with a link badge to go
down a level. The ◀ ▶ ⌂ controls and the board menu take you back out.

```d2 boards name="c4-web-crawler" root="System Context"
direction: right

classes: {
  async:  { style: { fill: "#f3e8ff"; stroke: "#9333ea"; font-color: "#581c87" } }
  client: { style: { fill: "#f3f4f6"; stroke: "#6b7280"; font-color: "#111827" } }
  data:   { style: { fill: "#ffedd5"; stroke: "#ea580c"; font-color: "#7c2d12" } }
  external: { style: { fill: "#f8fafc"; stroke: "#94a3b8"; font-color: "#475569"; stroke-dash: 3 } }
  svc:    { style: { fill: "#dcfce7"; stroke: "#16a34a"; font-color: "#14532d" } }
}

operator: "Operator\n[Person]" {
  class: client
  shape: person
}

web: "The Web\n[External System]" {
  class: external
}

sys: "Web Crawler\n[Software System]" {
  class: svc
  link: layers.container
}

operator -> sys: "seed · budget · policy"

layers: {
  container: {
    direction: down

    operator: "Operator\n[Person]" {
      class: client
      shape: person
    }

    frontier: "URL frontier\n[Queue + Redis state]" {
      class: async
      shape: queue
      link: _.layers.code
    }

    fetchers: "Fetcher fleet\n[Python workers]" {
      class: svc
    }

    parser: "Parser / extractor\n[Python workers]" {
      class: svc
    }

    seen: "Seen stores\n[Indexed metadata DB / KV]" {
      class: data
      shape: cylinder
    }

    store: "Page store\n[S3-style object store]" {
      class: data
      shape: cylinder
    }

    dlq: "Retry & DLQ\n[Queue (DLQ)]" {
      class: async
      shape: queue
    }

    web: "The Web\n[External System]" {
      class: external
    }

    frontier -> fetchers: "next URL (politeness-gated)"
    fetchers -> store: "checkpoint raw page (ack only after durable)"
    fetchers -> parser: "page pointer — never the payload"
    fetchers -> dlq: "repeated failures"
    parser -> store: "read raw · store extracted text"
    parser -> seen: "content hash check"
    parser -> frontier: "discovered URLs"
    frontier -> seen: "URL-seen check"
    fetchers -> web: "HTTP GET (rate-limited per host)"
  }

  code: {
    direction: down

    frontier: "URL frontier\n[Queue + Redis state]" {
      class: async
      shape: queue

      frontier_scheduler: "FrontierScheduler" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/08-web-crawler/domain/frontier_scheduler.py"
      }
      politeness_gate: "PolitenessGate" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/08-web-crawler/domain/politeness_gate.py"
      }
      url_deduper: "UrlDeduper" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/08-web-crawler/domain/url_deduper.py"
      }
    }

    fetchers: "Fetcher fleet\n[Python workers]" {
      class: svc
    }

    seen: "Seen stores\n[Indexed metadata DB / KV]" {
      class: data
      shape: cylinder
    }

    frontier.frontier_scheduler -> frontier.politeness_gate: "may I fetch this host?"
    frontier.url_deduper -> frontier.frontier_scheduler: "fresh URLs only"
    frontier -> fetchers: "next URL (politeness-gated)"
    frontier.url_deduper -> seen: "seen?"
  }
}
```

### 🛠️ Hands-on: run this design

A **runnable implementation** of the frontier lives at `_proof-of-concepts/07-case-studies/08-web-crawler/` in the book's repository. It has the three classes from the code board (`FrontierScheduler`, `PolitenessGate`, `UrlDeduper`), over Redis.

```bash
cd _proof-of-concepts/07-case-studies/08-web-crawler
./run            # build + start api (8390) + Redis (8391)
./run test       # mypy --strict + smoke
./run stop
```

`./run test` exercises the frontier's three jobs:

- **Admission.** Of five seed URLs, three normalize to the same page and robots.txt forbids one, so only **two** get in.
- **Rotation.** `/next` **rotates across hosts**, so none of them takes over the fetchers.
- **Politeness.** Once a host has been served, asking again returns nothing until its interval has passed. A `SET NX PX` key per host keeps the crawl polite.

---

## 🧱 Component reference

<details>
<summary>12 components — what each one owns, the invariant it protects, and where it breaks</summary>

### 👤 Operator
`Actor` · `Human · crawl operations`

The **Operator** is the only human in a system whose *"users"* are ten billion web pages. They don't sit in the request path like a rider or an uploader. They set the rules, then watch the crawl run itself. The rules are the seed URLs (usually given), the hard **5-day time budget**, and the politeness policy (1 request/second/domain, and follow robots.txt).

**Responsibilities**

- Fill the frontier with seeds, and declare when the crawl is *"done."* This is a job with an end, not a service that runs forever.
- Set the policy that machines enforce: the time budget, which fixes the fleet's rate at ~23,000 pages/second, and the politeness rules, which limit each host to one polite stream.
- Watch the dashboards (see In production): **fetch success rate**, **DLQ depth**, **frontier depth and how fast it grows**, crawl rate against the budget, and **duplicate ratio**.
- Go through the dead-letter queue. Declaring a site unreachable is a human judgment.

**Where it grows.** If the text must stay fresh, this one-time job becomes a schedule: crawl again by age and importance. The operator then runs a continuous system instead of a deadline.

### 🌐 The Web
`External system` · `Billions of external HTTP hosts`

**The Web** is the outside system that every other box exists to survive. It isn't ours, it made no promises, and it behaves accordingly. Servers are down, pages have moved, connections trickle one byte per second, *"pages"* turn out to be 2 GB files, and malformed HTML crashes parsers. Every earlier case study worked with *one* third party under contract. This one works with **a huge number of strangers**.

**Responsibilities** (as the crawler must picture them)

- Serve pages, at whatever speed and quality each host chooses. That's why fetching fails more than any other stage.
- Publish the rules in **robots.txt**: forbidden paths and a `Crawl-delay`. The crawler fetches it on first contact and must obey it.
- Push back when crawled too hard, with slower responses, 429 or 503 errors, and finally blocks. Your reputation is an asset. One abusive incident can get your IP addresses blocked by CDNs that sit in front of a large share of sites.
- Set traps, on purpose or by accident: pages that link to themselves, calendars with a *"next month"* forever, and session IDs that create endless URLs for one page. That's why you limit depth and normalize URLs aggressively.

**Where it breaks the crawler.** Never in just one place, and that's the point. So the design answers with a gate per host, retries per message, and a DLQ. It never assumes that a fetch will succeed.

### 🏢 Web Crawler
`System` · `Queue-pipelined fetch/parse loop`

The **Web Crawler** takes a handful of seed URLs and turns them into the text of **10 billion pages (~20 PB of raw HTML) within 5 days**. That's roughly 23,000 pages/second, sustained, without ever hammering a single host. Those goals pull in opposite directions, and the architecture reconciles them. Politeness *caps* each domain at ~1 request/second. So speed can only come from **breadth**: a great many domains at once, one polite stream each.

**Responsibilities**

- *Schedule.* The **URL frontier** decides which URL a fetcher gets next: one that's allowed now, and worth crawling. That makes it the system's brain, not its buffer.
- *Fetch durably.* Stateless **fetchers** claim work under a visibility timeout, and acknowledge only after the HTML is safe in the **page store**. If a worker crashes, its message reappears for someone else.
- *Extract, and close the loop.* **Parsers** pull text and links from stored pages. New URLs pass through dedup, back into the frontier.
- *Remember.* The **seen stores** answer *"have we met this URL, or this content, before?"* That stops the crawl from going in circles.
- *Fail sideways.* Temporary errors retry with backoff, and poison pages move to the **DLQ** instead of blocking the pipeline.

**Where it breaks.** Delivery is at-least-once, never exactly-once. Idempotence absorbs the duplicates, so a double fetch costs bandwidth and never corrupts the result. The numbers have a punchline: about four large machines are enough to fetch everything. This is a *bandwidth* problem, not a compute problem.

### 📮 URL frontier
`Message queue` · `Queue + Redis state`

The **URL frontier** is where the naive answer, *"it's a queue,"* is most wrong. A queue answers *"what arrived first?"* The frontier answers something harder: *of all the URLs I could crawl right now, which am I **allowed** to crawl, and which is **worth** crawling first?* It schedules the entire system.

**Responsibilities**

- Mix domains rather than serve URLs in the order found. Think of it as **sharded by domain**: each host's URLs wait in one lane, workers go around the lanes, and a lane that must wait delays only itself. (This design gets the same effect from a shared queue, a rate window per domain in Redis, and delayed messages.)
- Enforce politeness *before* a URL leaves, using robots.txt and the rate limit per host. At ~1 request/s, a domain with 1M pages needs ~11.6 days alone, so speed must come from breadth.
- Admit only new work. Links are normalized and checked against the seen set before they enter.

Three classes carry that logic, and the runnable demo has the same three:

```mermaid
classDiagram
    class FrontierScheduler {
        +next_url(fetcher) URL
    }
    class PolitenessGate {
        +allow(host) bool
        +robots(host) Rules
    }
    class UrlDeduper {
        +add_if_new(url) bool
    }
    FrontierScheduler --> PolitenessGate : may I fetch this host?
    UrlDeduper --> FrontierScheduler : fresh URLs only
    note for FrontierScheduler "rotates domains: no host starves the\nbudget, no fetcher hammers one site"
    note for UrlDeduper "normalizes before checking —\nthe loop-breaker"
```

Each class matches a file under `_proof-of-concepts/07-case-studies/08-web-crawler/domain/`.

**Where it grows.** For a one-time crawl, FIFO plus politeness is defensible. Add a need for fresh pages, and the frontier gains **priorities**: a URL Scheduler that orders by importance and by when each page is due again.

### 🧩 FrontierScheduler
`Code` · `Python`

**FrontierScheduler** answers the question that makes the frontier more than a queue: *which URL does this fetcher get next?* FIFO would say *"whatever arrived first."* But parsers enqueue all of a page's links together, so arrival order puts URLs from the same site side by side. That's exactly the order that politeness forbids.

**Responsibilities**

- `next_url(fetcher) → URL`: give the fetcher its next piece of work, **rotating across domains** rather than draining them in order. Speed comes from many hosts at once, not from pushing one host harder.
- Ask **PolitenessGate** *"may I fetch this host?"* before releasing anything. If the gate is closed, step past that host. It delays only its own lane.
- Accept new work only from **UrlDeduper**, so the scheduler never sees a URL the crawl already knows.

**The invariant it protects:** **no host uses up the budget, and no fetcher hammers one site.** Rotation keeps a million-page domain, which needs ~11.6 days alone, from deciding the crawl's fate. The gate check keeps a thousand independent fetchers from piling onto one server.

**Where it breaks.** If rotation slips back to FIFO, because of a bug or because one domain floods the list, the front of the frontier fills with URLs that the gate keeps refusing. Workers then spin on *"not yet"* instead of fetching. See `_proof-of-concepts/07-case-studies/08-web-crawler/domain/frontier_scheduler.py`.

### 🧩 PolitenessGate
`Code` · `Python`

**PolitenessGate** turns the crawl's manners into code: the rules each site publishes, plus the limits we put on ourselves. Politeness is **per host** by nature. Each host has its own robots.txt and its own delay, and a thousand fetchers must together look like *one* polite visitor. So everything here is keyed by host, never globally, and never per fetcher.

**Responsibilities**

- `robots(host) → Rules`: on first contact, fetch and parse the host's robots.txt, and remember the forbidden paths and `Crawl-delay`. (We assume you do this once; real crawlers refresh it.)
- `allow(host) → bool`: give one verdict. The path isn't forbidden, the crawl delay has passed, and the host's rate window is open. This must be **central**, because N fetchers checking on their own is how N requests hit one server at once.
- Refuse without blocking. A *"no"* delays only that host's lane.

**The invariant it protects:** **a URL leaves the frontier only when its host's gate opens.** There's no way around it. Fetchers never limit themselves; they trust the gate.

**Where it breaks.** On the stampede. Fetchers waiting for one host all retry the instant its window resets. One wins, and the rest stampede again, in step. The fix is **jitter**, a small random delay per fetcher. See `_proof-of-concepts/07-case-studies/08-web-crawler/domain/politeness_gate.py`.

### 🧩 UrlDeduper
`Code` · `Python`

**UrlDeduper** breaks the loop. A crawler feeds itself: pages contain links, links become fetches, and fetches find more links. Pages link to each other so heavily that without a check at the entrance, the crawl would go in circles forever. Every link passes through this class before it may enter the frontier.

**Responsibilities**

- `add_if_new(url) → bool`: **normalize first, then check and add** in one step. Return `True` only for a URL that's genuinely new.
- Normalize, which is the half that does the real work. Lowercase the scheme and host, remove fragments and default ports, resolve relative paths, and treat trailing slashes consistently. `Example.com/a/` and `example.com/a#top` are one page, and only normalization lets the set know it.
- Stay **exact**. The final answer always comes from the seen store. A Bloom filter alone would silently skip new pages, which is the wrong trade when you're building a corpus.

**The invariant it protects:** **no URL enters the frontier twice, under any spelling.** That's what lets the crawl finish.

**Where it breaks.** On what normalization can't see. Session IDs and tracking parameters create endless URLs that *look* different for one page. As a backup, strip known tracking parameters, limit depth, and set a page budget per domain. See `_proof-of-concepts/07-case-studies/08-web-crawler/domain/url_deduper.py`.

### 🛠️ Fetcher fleet
`Worker` · `Python workers`

The **Fetcher fleet** is the muscle of the crawl, and deliberately nothing more. Each worker is **stateless**. It claims a URL, resolves DNS, makes one HTTP request, saves the raw HTML in the page store, and passes a pointer on for parsing. Everything it knows lives in the message it holds and the stores it writes. Kill one mid-page, and the system loses nothing.

**Responsibilities**

- **Claim, don't take.** Receiving a URL starts a **visibility timeout**, which hides the message from other workers without deleting it. The fetcher **acknowledges only after the HTML is durably stored**. If it dies first, the message reappears, and another worker picks it up.
- Fetch politely. Every URL has already passed the gate for its host, so a thousand fetchers behave like one polite visitor per site.
- Save before handing off. Write the raw HTML to the page store under a key made from the normalized URL, so a duplicate just overwrites itself. Then enqueue it for parsing.
- Give up gracefully. After a failure, wait longer each time (30 s → 2 m → 5 m → up to 15 m). After 5 attempts, the message goes to the DLQ.

**Where it breaks.** This contract is **at-least-once**, not exactly-once. Store the HTML and die before deleting the message, and the URL is fetched twice. We accept that. A duplicate wastes bandwidth and never corrupts anything. The fleet's real limit is bandwidth, not CPU, and about four network-optimized machines cover the whole crawl.

### 🛠️ Parser / extractor
`Worker` · `Python workers`

The **Parser / extractor** turns raw HTML into the two things we want: the **text**, and the **next set of URLs**. It's deliberately a separate stage. A parser crash never costs you another fetch. And if the machine-learning team later wants image descriptions, you run this cheap stage again without touching the web.

**Responsibilities**

- Read raw HTML from the page store (the queue carries pointers, never 2 MB payloads), extract the text, write it back, and only then acknowledge the message.
- **Remove duplicate content.** Hash each page's content and check it against the seen stores. Mirrors and syndicated articles serve identical bytes under different URLs, and *only the bytes can reveal it*. On a match, skip storage.
- Close the loop. **Normalize** every link, check it, and enqueue only the new ones. This feedback makes the crawler sustain itself.

**Where it breaks.** On poison pages. Malformed HTML that crashes the worker every time would come back forever, but the retry limit and the DLQ turn it into a list for someone to look at. You don't need to calculate this fleet's size. Autoscale it on queue depth, and let it follow the fetchers.

### 🔑 Seen stores
`Key-value database` · `Redis / KV`

The **Seen stores** are the crawl's memory. They answer two questions that beginners merge into one:

- **"Have we seen this URL?"** The frontier side asks this before a link may enter, using normalized URLs.
- **"Have we seen this content?"** The parser asks this after a fetch, using a content hash, because the web serves the same bytes under many names.

**Responsibilities**

- Hold the **set of seen URLs**. Every link needs a lookup, which adds up to hundreds of thousands per second at full speed. Each one is simple, so shard by URL hash and send them in batches.
- Hold the **content hashes**, one per stored page, checked before extraction and storage.
- Stay **exact**. A Bloom filter alone uses far less memory, but its false positives silently skip pages you've never seen. Use one only as a first check, with the exact store confirming every *"probably seen."*

**Where it breaks.** Usually on normalization bugs. If two spellings of one URL arrive unnormalized, the set calls them different, and the crawler does the work twice. When the duplicate ratio spikes on your dashboard, suspect exactly that, or a crawler trap creating endless URLs. The internet didn't suddenly become repetitive.

### 🪣 Page store
`Object storage` · `S3-style object store`

The **Page store** is what we were asked to deliver. Everything else is machinery. The extracted text here *is* what the training pipeline was promised. The store holds both results of every fetch: the **raw HTML** (fetchers write it, parsers read it) and the **extracted text** (parsers write it, the training team reads it).

**Responsibilities**

- Absorb petabytes. 10B pages × ~2 MB is **~20 PB of raw HTML**, and that number decides the storage choice. It belongs in an object store, not a database.
- Act as the **checkpoint between stages**. A fetcher acknowledges its message only after the HTML lands here, and a parser reads from here, never from another worker's memory. That's why each stage can retry on its own.
- Store files under a key made from the normalized URL, so a duplicate write is a harmless overwrite, never a second copy.
- Keep the raw HTML *after* extraction. It's cheap insurance that lets you run new extraction logic without fetching a single page again.

**Where it grows.** Raw HTML dominates the bill at ~20 PB. A crawler that lives long enough must decide how long to keep raw pages before moving them to cheaper storage. That's a question of cost, not correctness.

### 📮 Retry & DLQ
`Message queue` · `Queue (DLQ)`

**Retry & DLQ** is where the crawler's optimism ends and its accounting begins. Fetching fails more than any other stage, so we design for failure instead of hoping. Temporary failures get **exponential backoff**: the message comes back after 30 seconds, then 2 minutes, 5 minutes, up to 15. The queue does the redelivery, and the consumer sets the wait. No timer lives in memory, where a crash would lose it.

**Responsibilities**

- Limit the retries. After **5 attempts**, stop. Retries without a limit are how one bad page eats a fleet.
- Set aside **poison messages**: HTML that crashes its parser every time, a 2 GB *"page,"* a server that sends one byte per second. Otherwise they'd come back forever.
- Keep a record of what we gave up on. A URL here means we declared it unreachable. That's a *decision*, written down, not a silent drop.

**Where it breaks.** If nobody watches it, a DLQ is just a slower way to lose data. Its depth tells the operator how much of the web the crawl is abandoning. Investigate a sudden climb. It might be one huge site in trouble, a problem with our own IP reputation, or a parser bug that looks like a hostile internet.

</details>

## ⚖️ Trade-offs

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| FIFO frontier (+ politeness gate) | Simplicity; full coverage; no ranking logic to build or tune | No control over *what* gets crawled first; important pages wait behind trivia | One-shot corpus crawl where coverage is the goal (this design) |
| Priority frontier (URL Scheduler) | Important/fresh pages first; foundation for recrawl scheduling | A scoring pipeline to build; a scheduler component; risk of starving low-priority domains | Search-engine crawls; any freshness requirement (the continual-updates extension above) |
| Exact URL/content dedup (indexed DB lookup) | Zero false positives — no page silently lost | A 10B-row index; a lookup per link/page (modern DBs handle it) | Correctness matters; scale within DB comfort (the pick here) |
| Probabilistic dedup (Bloom filter) | O(1) checks in a fraction of the memory | False positives = new pages silently skipped; needs sizing/tuning | Memory is the binding constraint and small loss is tolerable |
| One-shot crawl (this design) | Bounded job; simple "done" condition; no scheduler | Corpus stales immediately; recrawl = rerun everything | Training-corpus builds on a deadline |
| Continuous recrawl (URL Scheduler by last-crawl time/importance) | Freshness; incremental effort | Scheduling policy, priority logic, per-page recrawl state | Search indexes; monitoring; anything ongoing |

---

## 🔢 Numbers that matter

The arithmetic is shown so you can redo it live, which is worth more than reciting conclusions. Don't put the math first. Do it at the moment it decides something, such as when someone asks *"how many machines?"*

- **The workload**: 10B pages × 2 MB average = **~20 PB of raw HTML**. That's why blob storage holds the pages, not a database. Budget: **5 days**.
- **Required rate**: 10B pages / 5 days (432,000 s) ≈ **~23,000 pages/second**, sustained, across the fleet.
- **What one machine can do**: a network-optimized AWS instance offers ~400 Gbps ÷ 8 bits/byte ÷ 2 MB/page = **25,000 pages/second** in theory. Slow servers, DNS, politeness, and retries mean you'll use only part of that. Assume **30%** (a rough guess), which gives **7,500 pages/second per machine**.
- **How many machines**: 10B / 7,500 pages/s ≈ 1.33M seconds ≈ **15.4 days on one machine**. The work splits evenly, so **4 machines ≈ 3.85 days**, inside the budget. Four large machines to crawl the web is a punchline worth pausing on. This is a *bandwidth* problem, not a compute problem.
- **Parsers**: don't estimate them. Autoscale on the depth of the processing queue (Lambda or containers), and let them follow the fetchers.
- **Politeness**: at 1 request/s per domain, a 1M-page domain needs ~11.6 days alone (our arithmetic). So speed comes from many domains, never from one site.
- **Retries**: wait 30 s → 2 m → 5 m → 15 m, then the DLQ after **5** attempts.
- **DNS, the hidden bottleneck**: ~23k pages/s could mean ~23k lookups/s, and DNS providers limit your rate. Cache lookups per domain, since all of a host's URLs share one, and rotate among several providers. Paying a provider for higher limits is legitimate too, given the deadline. ([Networking essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials) covers how DNS works.)

---

## 🏭 In production

Where this section doesn't cite a source, treat it as a rule of thumb.

**The internet fights back.** **Crawler traps** are pages that keep a crawler busy forever, by design or by accident. The first defense is a **maximum crawl depth**. Each URL row records how many links deep it is, and past a limit, you stop following. The trap family is wide (rule of thumb, not from source):

- calendars with a link to *"next month"* forever;
- session IDs and tracking parameters that create endless URLs for one page;
- search filters that combine into millions of URLs.

Depth limits, page budgets per domain, and aggressive URL normalization are the standard defenses. Networks of auto-generated spam pages are real too, and they're pure poison for a training set. Use lists of known bad domains during the crawl, and quality filters afterward <abbr title="[DDIA2 p. 479]">[i]</abbr>.

**Adjust to each domain.** 1 request/s and stored crawl delays are only the starting point. Production crawlers also slow down when a site responds slowly or returns 429 or 503 errors, obey `Retry-After` headers, and pause domains that look distressed (rule of thumb, not from source). Your reputation is an asset. One abusive incident can get your IP addresses blocked by CDNs that sit in front of a large share of sites.

**Watch the right signals** (rule of thumb):

- **Fetch success rate.** If it dips everywhere, the problem is yours: DNS, your network, or your IP reputation. If it dips for one domain, the problem is theirs, so skip it and move on.
- **DLQ depth** shows how much of the web you're giving up on. DDIA points out that DLQs exist to be *monitored* <abbr title="[DDIA2 p. 495]">[i]</abbr>.
- **Frontier depth, and how fast it grows.** Finding URLs faster than you fetch them is normal early and alarming late.
- **Crawl rate against the ~23k pages/s budget.**
- **Duplicate ratio.** A spike often means a trap or a normalization bug.

**What we left out, and you'd meet.**

- *JavaScript-heavy sites* look mostly empty to a plain fetcher. To crawl them, you run a real browser without a screen (such as Puppeteer), at a much higher cost per page.
- *Oversized files* are easy to avoid by checking `Content-Length` before you download.
- *robots.txt files change*, so a long-lived crawler must refresh them.
- *Freshness.* If the text must stay current, add the URL Scheduler. Parsers write discoveries to the Metadata DB, and the scheduler decides what enters the frontier, by age and importance.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The classic failure is designing only for when everything works.** A crawler that fetches, parses, and stores is the *starting point*. You win the interview in the failures:

- What happens when a fetcher dies mid-page?
- When a page crashes the parser every time?
- When one domain limits your rate?
- When retries never end?

Without a visibility timeout, a DLQ, and an answer to "who cleans up after a crashed worker?", you've designed a script, not a system. The queue's redelivery contract <abbr title="[DDIA2 p. 493]">[i]</abbr> does more work in this design than any box on the diagram.

</div>

- **Putting page content in queue messages.** Queues aren't built for 2 MB payloads. Files go to blob storage, and messages carry IDs. (The same instinct kept video bytes out of [YouTube](/synapse/system-design-from-first-principles/case-studies/youtube)'s metadata path.)
- **Claiming exactly-once because you use a queue.** A crash after storing and before acknowledging guarantees occasional duplicates <abbr title="[DDIA2 p. 498]">[i]</abbr>. The right sentence is short and senior: *"at-least-once delivery with idempotent stages, so duplicates are harmless."* Either way, expect *"walk me through the crash window."*
- **Limiting the rate per fetcher instead of per domain.** If each of 50 fetchers politely sends 1 request/s to the same site, that's 50 requests/s of abuse. The limit is global state, and *that's why* the Redis limiter exists. Expect *"what happens when the window resets?"* The answer is jitter.
- **Mixing up URL dedup and content dedup.** URL dedup, before you enqueue, stops you from *crawling* a page again. Content dedup, after you fetch, stops you from *storing* what different URLs serve identically. Name both without being asked.
- **Showing off with a Bloom filter.** Candidates suggest it because it's famous, and an indexed exact lookup is usually more practical here. Being precise about false positives (new pages *silently lost*) impresses more than the data structure.
- **Doing the bandwidth math too early, or never.** Do it when scaling comes up, and reach the surprising conclusion: ~4 machines, because bandwidth is the limit, not compute.

---

## ✅ Check yourself

```quiz
{"prompt": "A fetcher stores a page's HTML to blob storage, then crashes before deleting the message from the frontier queue. What happens next?", "options": ["The URL is lost — the crawl silently skips that page", "The message becomes visible again after the visibility timeout and another fetcher re-fetches the URL; the idempotent blob write makes the duplicate harmless", "SQS detects the duplicate and drops the redelivered message automatically", "The message moves straight to the dead-letter queue"], "answer": "The message becomes visible again after the visibility timeout and another fetcher re-fetches the URL; the idempotent blob write makes the duplicate harmless"}
```

```quiz
{"prompt": "Why does the frontier queue carry URL ids rather than the fetched HTML itself?", "options": ["Queue messages are encrypted, and HTML would break the encryption", "SQS cannot deliver messages larger than 1 KB", "Queues are not designed for multi-megabyte payloads — large blobs belong in blob storage, with messages carrying pointers", "HTML in the queue would violate robots.txt"], "answer": "Queues are not designed for multi-megabyte payloads — large blobs belong in blob storage, with messages carrying pointers"}
```

```quiz
{"prompt": "Your crawl uses a Bloom filter for content dedup. What is the concrete cost of its false positives?", "options": ["Some already-crawled pages are stored twice, wasting storage", "Some genuinely new pages are wrongly marked as seen and silently never stored — quiet data loss in the corpus", "The filter grows unboundedly until Redis runs out of memory", "Lookups slow down as the filter fills"], "answer": "Some genuinely new pages are wrongly marked as seen and silently never stored — quiet data loss in the corpus"}
```

```quiz
{"prompt": "The fleet must sustain roughly 23,000 pages/second overall, and politeness caps each domain at 1 request/second. What follows for the frontier's design?", "options": ["Politeness must be relaxed for large domains or the deadline is impossible", "Fetchers should be scaled up until each domain finishes faster", "Throughput must come from breadth — the frontier has to interleave tens of thousands of domains concurrently, since per-domain rate is capped", "The crawl must be scheduled during off-peak hours to raise the per-domain limit"], "answer": "Throughput must come from breadth — the frontier has to interleave tens of thousands of domains concurrently, since per-domain rate is capped"}
```

<details>
<summary><strong>Q: Kafka or SQS for the frontier — and what actually changes?</strong></summary>

Not the delivery guarantee. Both give you at-least-once, so you need idempotent stages either way. What changes is how you retry, and how you split the work.

- **SQS** tracks each message separately. A failed message comes back by itself, the consumer can choose how long it stays hidden (30 s → 2 m → 5 m → 15 m), `DelaySeconds` handles polite waits, and SQS moves a message to a DLQ after a set number of receives. We chose it for exactly that machinery.
- **Kafka** keeps messages in a partitioned log and tracks each consumer's offset. After a crash, the next consumer resumes from the last committed offset, so a few messages are processed twice <abbr title="[DDIA2 p. 498]">[i]</abbr>. In an ordinary consumer group, you build backoff and DLQs yourself, with retry topics and timestamps.

DDIA's rule of thumb agrees with the pick. Traditional brokers suit messages that are expensive to process one by one, where exact order doesn't matter. Log-based brokers suit high-throughput streams where order does <abbr title="[DDIA2 p. 497]">[i]</abbr>. A crawl is the first kind: every URL is independent, and order is irrelevant.

</details>

<details>
<summary><strong>Q: The interviewer asks: "Where is exactly-once in your pipeline?" What's the honest answer?</strong></summary>

Nowhere, and it doesn't need to be. Delivery is at-least-once. The gap between "output stored" and "message acknowledged" guarantees occasional duplicates <abbr title="[DDIA2 pp. 493, 498]">[i]</abbr>.

The pipeline is *effectively* once, because every stage is idempotent <abbr title="[DDIA2 p. 528]">[i]</abbr>:

- HTML and text are stored under a key made from the normalized URL, so writing them again overwrites the same file.
- Updating a status twice changes nothing.
- The seen check absorbs links that we find again.

Duplicates cost a wasted fetch, never a corrupted result.

For extra depth: true exactly-once *appearance* would need the output and the acknowledgment to commit atomically <abbr title="[DDIA2 pp. 527–528]">[i]</abbr>. This design avoids that machinery by making duplicates harmless.

</details>

<details>
<summary><strong>Q: How do you stop the crawler from spending a week inside one hostile website?</strong></summary>

With several layers:

- **A maximum crawl depth.** Each URL records how many links deep it is, and you stop past a limit. That breaks chains of pages that link to themselves.
- **Aggressive URL normalization.** It folds the endless URLs created by session IDs and tracking parameters back into one page. (Rule of thumb.)
- **A page budget per domain**, which caps any one site's share of the crawl. (Rule of thumb, not from source.)
- **The politeness gate itself.** At 1 request/s per domain, even an endless trap gets one request per second while the rest of the fleet crawls the real web. The trap wastes one lane, not the fleet.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Web crawler — the URL frontier](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/07-case-studies/08-web-crawler)
is the part that makes a crawler polite and productive: rotation across hosts, politeness delays, robots.txt,
and dedup. From `_proof-of-concepts/07-case-studies/08-web-crawler/`, run `./run`.

**Study real implementations.**

- [Apache Nutch](https://github.com/apache/nutch) — a scalable, distributed crawler (the project
  Hadoop grew out of); the reference for a production frontier and fetch/parse/index loop.
- [Scrapy](https://github.com/scrapy/scrapy) — a smaller, very readable crawling framework: schedulers,
  duplicate filters and politeness settings you can trace end to end.
- [System Design Primer — web crawler](https://github.com/donnemartin/system-design-primer) — the
  design exercise, with the dedup and freshness trade-offs laid out.

---

## 📚 Sources


- DDIA2 ch. 12 pp. 489–500, 527–528 (acknowledgments & redelivery, poison messages & dead-letter queues, log-based brokers & consumer offsets, broker-choice rule of thumb, exactly-once & idempotence).
- DDIA2 ch. 11 pp. 464–466, 479 (workflow pipelines, fault handling at task granularity, durable intermediate outputs, LLM data prep & dedup).
- `[web: SQS visibility timeout]` — unacknowledged messages reappear after the timeout: <a href="https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html" target="_blank" rel="noopener noreferrer">docs.aws.amazon.com</a>. Consumers add backoff themselves, for example with a delay per message: <a href="https://aws.amazon.com/blogs/compute/using-amazon-sqs-dead-letter-queues-to-replay-messages/" target="_blank" rel="noopener noreferrer">AWS Compute Blog</a>.
