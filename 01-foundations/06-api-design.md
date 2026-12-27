---
title: "API Design"
summary: "Designing the contract: REST semantics, where GraphQL and gRPC actually earn their keep, pagination that survives scale, and the compatibility rules that keep old clients alive."
essential: true
---

# 🔌 API Design

> **Prerequisites:** [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials) | **You'll be able to:** state a clean REST API for any system in under five minutes; choose between REST, GraphQL, and gRPC with reasons an interviewer will accept; design pagination and versioning that survive both scale and time.

---

## 🤷 Why Bother?

Your booking service works. Then two things happen in the same week.

**First, a user on hotel Wi-Fi taps Book, the request times out, and their app retries.**

That's sensible behavior, since networks drop packets. But the original request had actually reached the server, and only the response was lost. Now there are two bookings and one angry customer, and nothing in HTTP stopped it.

**Second, your team renames a response field from `start` to `startTime` because it reads better.**

The web app updates that afternoon. But a third of your users run a mobile build from last year, and that build crashes on the missing field. You can't force them to update. Your servers change on your schedule, while client-side software changes only when users choose to install the new version.

**Both failures share a root cause: an API is not an implementation detail.**

It is a **contract with code you do not control and cannot upgrade in lockstep**. Inside one service you can refactor freely, because the caller and the function it calls ship in the same deploy. Across an API boundary, the two sides change at different times, and the wire between them fails in ways a local function call never does.

So the contract must survive two hostile forces:

- **The network**, which loses, duplicates, and delays messages.
- **Time**, which guarantees that old and new versions of clients and servers run side by side.

Interviews compress this into a five-minute step: *"define your API."* Most candidates either rush past it with sloppy endpoints or burn twenty minutes gold-plating it. This lesson gives you the mechanics to do it well *and* fast.

---

## 🍜 Intuition first

**Think of an API as a restaurant menu.**

The menu names *dishes* (resources), not kitchen procedures. You order *"the ramen,"* not *"boil stock for six hours."* The kitchen can change its recipe, its staff, or its whole stove layout. Regulars notice nothing, as long as the dish that arrives still matches the menu.

The menu can also grow. Adding a dessert section doesn't confuse a customer who only ever orders ramen. They simply ignore what they don't recognize.

That analogy carries the three questions every API design must answer:

1. **What are the things?** Name the nouns clients care about, such as users, events, and bookings. These become your resources. Verbs come from a small standard set, not from your imagination.
2. **What happens when the network lets you down?** A request can vanish, or it can succeed while its *response* vanishes. From the client's side those look identical. The contract must say what a retry means: which operations are safe to repeat, and how the server recognizes a repeat.
3. **How does the contract change without breaking anyone?** Old clients will call new servers. In the middle of a rollout, new clients will also call old servers. Shape your changes so each side can tolerate the other being from a different era, like the regular ignoring the new dessert section.

Everything in this lesson is a worked answer to one of those three questions: REST conventions, GraphQL, gRPC, pagination, versioning, and idempotency keys.

> Get the nouns right, make retries safe, and only ever add to the menu, and you've internalized 90% of API design.

---

## ⚙️ How it works

Three protocol families cover essentially the whole design space. Choose by who calls you and what shape of data they need:

```mermaid
flowchart TD
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef svc    fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef async  fill:#f3e8ff,stroke:#9333ea,color:#581c87;

    Q1{Who calls this API?}
    Q2{Do different clients need<br/>differently shaped data?}
    REST["REST — the default<br/>(resources + HTTP verbs)"]
    GQL["GraphQL<br/>(client-shaped queries)"]
    RPC["gRPC / RPC<br/>(binary, typed, fast)"]
    RT["WebSockets / SSE<br/>(covered in a later lesson)"]

    Q1 -->|"browsers, mobile apps,<br/>third parties"| Q2
    Q1 -->|"your own services,<br/>inside the network"| RPC
    Q2 -->|"no — standard CRUD"| REST
    Q2 -->|"yes — over/under-fetching hurts"| GQL
    REST -.->|"server-initiated push needed"| RT

    class Q1,Q2 client
    class REST,GQL,RPC svc
    class RT async
```

### 🧱 Resources and REST semantics

REST is not a wire protocol. It's a design philosophy that sits on top of HTTP. It uses simple data formats (almost always JSON), URLs to identify resources, and HTTP's built-in features for caching, authentication, and content negotiation (client and server agreeing on a format). Designing a REST API comes down to three decisions.

**Decision 1 — name the resources.**

- Resources are your core entities as plural nouns: `/events`, `/venues`, `/bookings`.
- They are *things, not actions*, so no `/createBooking` and no `/cancel`.
- If a request makes no sense without a relationship, nest it in the path. In `/events/{id}/tickets`, tickets always belong to an event.
- If the relationship is an optional filter, use a query parameter: `/tickets?event_id=123&section=VIP`.

**Decision 2 — pick verbs from the standard set.** HTTP's methods carry precise meanings. The property interviewers probe is **idempotency**: can you repeat the operation and get the same effect on server state? An elevator button is idempotent, because pressing it five times still calls one elevator. A vending machine button is not.

| Method | Meaning | Idempotent? |
| --- | --- | --- |
| `GET` | Read; never changes state ("safe") | Yes |
| `POST` | Create a new resource; server assigns the ID | **No** — two calls, two resources |
| `PUT` | Replace a resource wholesale at a known URL | Yes — same document, same final state |
| `PATCH` | Modify part of a resource | Only if the patch is absolute ("set email to X"), not relative ("add 1 to counter") |
| `DELETE` | Remove a resource | Yes — the resource ends up gone either way |

**Two precision points worth having ready.**

**Idempotency is about the effect on server state**, not about identical responses. The second `DELETE` may return `404` where the first returned `200`, and it's still idempotent.

**PATCH is not guaranteed to be idempotent.** Interview material often rounds it up to *"idempotent,"* but the HTTP spec deliberately does not promise that [web: RFC 5789]. It depends on what the patch document says. Say *"PATCH with an absolute update"* and you're both fast and correct.

**Decision 3 — place the data.**

- **Path parameters** identify: *which* event.
- **Query parameters** modify: *filtered how, sorted how, which page*.
- **The request body** carries the payload: the booking details themselves, or anything structured, large, or sensitive.

For responses, what matters is the status-code *family*:

- `2xx` means success: `200` OK, `201` created.
- `4xx` means the client's fault: `400` malformed, `401` unauthenticated (we don't know who you are), `403` forbidden (we know, and you're not allowed), `404` missing, `429` rate-limited.
- `5xx` means your fault: `500`.

Interviewers care that you can tell client errors from server errors, not that you've memorized the registry.

### 🔷 When GraphQL earns its keep

**GraphQL came out of Facebook (2012) to fix a concrete pain.**

The mobile app and the web app needed differently shaped data from the same backend. With fixed REST endpoints, every choice was bad:

- create a separate endpoint for every screen;
- return everything to everyone, and let phones download fields they never render (over-fetching);
- force clients to stitch together several calls per screen (under-fetching).

**GraphQL replaces resource endpoints with one endpoint that accepts a query describing exactly the JSON the client wants.**

REST is a set menu: each dish comes as the kitchen designed it. GraphQL is a buffet order form: you tick exactly the items you want, and one plate arrives with those and nothing else.

The response mirrors the query's structure and contains exactly the requested fields. The server doesn't need to know which fields each screen renders. A frontend team can add a field (say, `imageUrl`) to a screen without any server change, as long as the field exists in the schema. That is the actual selling point: **client-shaped aggregation** and frontend iteration speed, not *"it's newer than REST."*

```mermaid
sequenceDiagram
    autonumber
    box rgb(243,244,246) Client
        participant App as Mobile feed screen
    end
    box rgb(220,252,231) Backend
        participant API as REST API
        participant GQL as GraphQL endpoint
    end

    rect rgb(243,244,246)
        Note over App,API: REST — three round-trips, server-shaped responses
        App->>API: GET /events/123
        API-->>App: 200 · full event object (all fields)
        App->>API: GET /venues/456
        API-->>App: 200 · full venue object
        App->>API: GET /events/123/tickets?limit=3
        API-->>App: 200 · first page of tickets
    end

    rect rgb(219,234,254)
        Note over App,GQL: GraphQL — one round-trip, client-shaped response
        App->>GQL: POST /graphql · query event(id 123) with name, date, venue name, first 3 ticket prices
        GQL-->>App: 200 · exactly the requested fields, nothing more
    end
```

On a high-latency mobile link, turning three back-to-back round trips into one is a real win. Recall from [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials) that each one costs a full RTT (round-trip time).

**Now the costs, because they're why GraphQL is not the default.**

- **The language is *deliberately restrictive*.** Queries arrive from untrusted clients, so GraphQL disallows anything expensive: no recursive queries, and no arbitrary search conditions beyond what the schema explicitly offers. This stops a hostile query from becoming a denial-of-service attack.
- **Responses repeat data.** The same sender name may appear on every message. That's a design choice that keeps client rendering simple.
- **You can only follow declared relationships.** The server may store data normalized and join it at query time. Despite the *"graph"* name, GraphQL runs fine over relational, document, or graph databases. But only relationships declared in the schema can be followed.
- **You take on more operational work.** That means query parsing and validation, and per-field authorization (a user may see an event's name but not its revenue). You also have to rate-limit by query cost rather than request count, and caching no longer falls out of HTTP for free.
- **You risk the N+1 problem.** Resolvers are the functions that fetch each field. Written naively, they query 100 events with their venues by firing 1 query for the events plus 100 for the venues. That's 101 queries instead of 2, until you add batching (the dataloader pattern).

The N+1 problem is like going to the store once for every item on your shopping list. Batching is taking the whole list in one trip.

### 🛰️ RPC and gRPC — and the lie of location transparency

**Between your own services, thinking in resources stops paying off.**

When the booking service asks the auth service a question, `checkPermission(userId, resource)` is the honest shape. It's an action, not a noun. That's <abbr title="Remote Procedure Call — calling a function that runs on another machine as if it were local">RPC</abbr>: making a network call look like calling a function.

The dominant modern framework is gRPC, which uses Protocol Buffers for binary encoding and HTTP/2 for transport. You write a `.proto` contract file. A code generator then produces typed client and server stubs in every language your teams use, which catches type mismatches at compile time. (Apache Thrift, originally from Facebook, plays the same role elsewhere.)

Binary encoding is dramatically tighter than JSON, as the numbers below show. That efficiency matters when one user request fans out into dozens of internal calls.

**But RPC was founded on an idea called location transparency: that you can make a remote call indistinguishable from a local one. That idea is a lie, and DDIA is blunt about it.**

Four decades of frameworks built on that promise (Java RMI, DCOM, CORBA, SOAP) collapsed under it. The two kinds of call differ in basic ways:

- **Predictability.** A local call succeeds or fails based on arguments you control. A network call can fail because the request was lost, the response was lost, or the remote machine is slow or dead.
- **Unknown outcomes.** A **timeout tells you nothing about whether the operation happened**. Retrying may run the action twice, unless the protocol has deduplication (idempotence) built in.
- **Speed.** Latency swings from sub-millisecond to seconds.
- **Data passing.** You must encode parameters into bytes rather than pass them by reference.
- **Types.** When client and server are written in different languages, types don't line up cleanly.

Part of REST's lasting appeal is that it *doesn't pretend*. It treats moving state across a network as visibly different from calling a function.

> So the working rule: **REST (or GraphQL) at the edge, gRPC inside**. Even inside, write every handler as if it will be called twice, because it will be.

### 📄 Pagination done right

Any endpoint that returns a list must be paginated. *"Return all events"* is gigabytes waiting to happen. There are two schemes, and the difference shows up exactly at scale.

**Offset pagination** (`/events?offset=20&limit=10`) works by position: skip 20 rows, return 10.

It's trivial to implement, and it supports *"jump to page 5."* As data grows, it fails in two ways:

- **Correctness.** The offset counts against a live, shifting list. Suppose three posts arrive while a user reads page 1 of a newest-first feed. Page 2 then shows the end of page 1 again (duplicates). Deletions do the opposite, and rows silently vanish between pages.
- **Cost.** An offset is a count of rows to discard. To serve `offset=100000`, the database must read and throw away 100,000 rows, so deep pages get linearly slower. This follows from addressing by position, not from a quirk of one database.

**Cursor pagination** fixes both by replacing the position with a **pointer to the last item seen**.

Offset is like telling a friend *"I'm on page 212"* of a book that keeps gaining and losing pages. A cursor is a bookmark: it stays with your place no matter what changes around it.

The response carries an opaque cursor, which is an encoded ID or timestamp that clients pass back without interpreting (e.g. `cmd9atj3p0000...`). The next request says *"everything after this."* Because the cursor names a *record* rather than a *position*, inserts and deletes elsewhere in the list can't shift it. The database can also jump straight to it through an index and read only one page, so the cost stays constant at any depth. This is the keyset technique: `WHERE (created_at, id) < (cursor) ORDER BY created_at DESC, id DESC LIMIT n`.

Cursors ask two things of you:

- **A stable total order.** Timestamps collide, so you need a unique tie-breaker column.
- **Giving up *"jump to page N."***

Every large feed-shaped system ends up here.

**Filtering and sorting** use the same query string: `/events?city=NYC&date_from=2026-07-01&sort=-start_time&limit=20`. Two conventions keep this sane:

- Multiple filters combine as AND.
- The fields you can sort and filter by are an explicit allow-list, not *"any column."* Every combination you accept is a query you must be able to serve efficiently with an index. It also defines the sort key your cursors encode.

### 🧬 Versioning and compatibility — evolvability at the contract

DDIA gives us formal names for the `startTime` disaster from the opening.

- **Backward compatibility**: newer code can read data written by older code.
- **Forward compatibility**: older code can read data written by newer code. This is the harder direction, because someone must have written the old code to *ignore* additions it can't understand.

A new game console that plays last generation's discs is backward compatible. An old console that can still run a new disc, skipping the features it doesn't know, is forward compatible.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

ℹ️ **Who reads whose data?** When services talk to each other, the standard simplifying assumption is that servers deploy first and clients upgrade later.

- **Requests** are then *old-code-writes, new-code-reads* → the server needs **backward compatibility on requests**.
- **Responses** are *new-code-writes, old-code-reads* → clients need **forward compatibility on responses**.

When you *can't* control deploy order (public APIs, mid-rollout servers), you need both directions on both messages.

</div>

**For JSON REST APIs, this gives you concrete rules for change:**

- **Normally safe:** **adding optional request parameters and adding response fields**.
- **Breaking:** removing fields, renaming them, changing their types, or making optional things required.

**The round-trip data-loss hazard.** One subtle trap deserves respect. A client GETs a full object, modifies one field, and PUTs the whole thing back. If the schema gained a field since that client was built, the client silently *deletes* it. You have two defenses: prefer PATCH for partial updates, and have clients preserve fields they don't recognize.

**For gRPC, the compatibility rules come from Protocol Buffers' field tags.**

Every field has a number, and the encoded data carries those numbers (tags), not the names. So:

- You may rename fields freely.
- You may add fields with *fresh* tag numbers. Old code skips unknown tags, and new code fills in defaults for missing ones.
- You may never change or reuse a tag number. A removed tag is reserved forever.

**When a breaking change is truly unavoidable, you version explicitly.**

- **URL versioning** (`/v2/events`) is explicit, easy to route, and easy to test. It's the interview-safe answer.
- **Header versioning** (`Accept-Version: 2`) keeps URLs clean but is less visible. Some providers even pin a version on the server for each API key.

The industry has no consensus on the mechanism, but it does agree on the burden. You can't force clients in other organizations to upgrade, so old versions must keep working for a long time, possibly indefinitely. Every version you ship is a promise you'll be keeping for years. That is why the add-only discipline above is worth so much.

### 🔑 Idempotency keys

**REST's verb semantics leave one hole.**

The most important operation in most systems is *create*. Create is a POST, and POST is not idempotent. The network guarantees that some client will eventually retry a create whose response was lost.

The fix belongs in the contract, and it's called an **idempotency key**:

1. The client generates a unique key per logical operation, not per HTTP attempt, and sends it with the request.
2. The server runs the operation the first time it sees the key, and remembers key → result.
3. For any repeat of that key, the server replays the stored result instead of running the operation again.

It works like a coat-check ticket. Hand over the same ticket twice, and you get the answer for the same coat, not a second coat.

The retry becomes safe *by contract*, because deduplication is built into the protocol rather than hoped for. Payment APIs made this pattern famous (Stripe's `Idempotency-Key` header). The full mechanics, including key storage, expiry, and races between concurrent retries, get their own treatment in the patterns module later in this book.

At this stage, the design skill is simply *noticing which endpoints need one*: anything unsafe to run twice.

### 🪝 Webhooks vs polling

You'll face this contract question constantly: how does a client learn that something happened, such as a payment settling or a job finishing?

**Polling** means the client asks again on a timer. It's simple, and it keeps the client in control. But news can be as late as the poll interval, and at scale most polls return *"nothing yet,"* which is wasted load.

**A webhook** reverses the direction. The consumer registers a callback URL, and the provider POSTs events to it as they occur. Polling is calling the repair shop every hour; a webhook is leaving your number so they call you when the car is ready.

Webhooks are near-real-time and quiet in between. The price is that the consumer now operates a public endpoint, which must:

- verify signatures, because anyone can POST to it;
- respond fast;
- treat deliveries as at-least-once, because providers retry deliveries that nobody acknowledged.

So webhook handlers need the same deduplication discipline as any retried request, which is why webhook payloads carry event IDs.

**Rule of thumb:** server-to-server integrations across organizations use webhooks, often with polling as a backstop to catch anything missed. Real-time updates in browsers and mobile apps use the push transports from the realtime lesson later in this book.

### ⏲️ The five-minute version (interview angle)

In the interview, the API step is a checkpoint, not a destination. Here is an efficient script:

1. **Pick the protocol in one sentence.** *"I'll use REST — standard CRUD, well-understood tooling."* (CRUD means create, read, update, delete.) Elaborate only if there's a real trigger: diverse clients → GraphQL; internal high-QPS hops → *"services talk gRPC internally."*
2. **Write one endpoint per core entity action**, as verb + path + payload sketch: `POST /events/{id}/bookings {seats} → 201 {bookingId}`.
3. **Add the hygiene line:** *"List endpoints are cursor-paginated; mutating endpoints take an idempotency key; auth via <abbr title="JSON Web Token — a signed token the server can check to know who the caller is">JWT</abbr> — happy to go deeper if useful."*
4. **Move on.** That's the senior signal: completeness *and* time discipline.

---

## ⚖️ Trade-offs

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **REST** | Ubiquity, human-readable JSON, HTTP caching/auth for free, evolves safely by adding fields, trivial to state in an interview | Fixed response shapes → over/under-fetching; one round-trip per resource; no compile-time contract by default (bolt on OpenAPI) | Default. Public/client-facing CRUD APIs — most systems, most interviews |
| **GraphQL** | Client-shaped responses in one round-trip; frontend adds fields with zero server change; one endpoint aggregating many sources | Resolver complexity, N+1 unless batched, per-field authz, cost-based rate limiting, HTTP caching lost, DoS-guard restrictions | Many client types with genuinely different data needs; read-heavy aggregation UIs (feeds, dashboards) |
| **gRPC (RPC)** | Binary compactness (~2.5× smaller payloads), HTTP/2 multiplexing, codegen with compile-time types, streaming | Not browser-native; binary is opaque to debug; tempts you to treat network calls as local; schema/tag discipline required | Service-to-service inside your perimeter, high call volume, polyglot teams |

And within any of the three, for list endpoints:

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Offset pagination** | Dead-simple; random page access ("page 5 of 40") | Duplicates/skips as data shifts; cost grows linearly with depth | Small, mostly-static datasets; admin tables; interview default unless probed |
| **Cursor pagination** | Stable under concurrent writes; constant cost at any depth | Opaque to users (no page jumping); needs a stable unique sort key | Feeds, infinite scroll, anything high-volume or real-time |

Every row of these tables pairs a gain with a cost, and none of them is a free lunch. That idea runs through this whole book; see [Thinking in Trade-offs](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs).

---

## 🔢 Numbers that matter

These are honest figures for this topic: payload sizes and pagination limits, not padded tables. Calibrate them against [Estimation and Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers).

| Figure | Value | Why it matters |
| --- | --- | --- |
| Same sample record: JSON / MessagePack / Protobuf / Avro | 81 B / 66 B / 33 B / 32 B | Schema-driven binary halves the payload vs JSON — the concrete case for gRPC on high-volume internal hops (DDIA's measured example) |
| Base64-encoding binary into JSON | ~+33% size | Why blob data goes in object storage with URLs in the API, not inline |
| Largest integer JSON survives everywhere | 2^53 | IEEE-754 doubles: 64-bit IDs get silently corrupted in JavaScript — send them as strings too |
| GraphQL N+1 at 100 events | 101 queries instead of 2 | The default resolver cost you must name (and fix with batching) whenever you propose GraphQL |
| Typical page sizes | 10–20 per page in this lesson's examples; *rule of thumb, not from source:* production APIs commonly cap `limit` at ~100 | Uncapped limits are a self-DoS vector — `?limit=1000000` is a full table scan on demand |
| Interview budget for the API step | ~5 minutes | Candidates fail this step by overspending far more often than by underspecifying |

---

## 🏭 In production

**The compatibility rules above aren't theory. You can see them in the APIs you already use.**

- **X (Twitter)** returns every 64-bit post ID **twice** in its JSON, once as a number and once as a decimal string. JavaScript clients silently corrupt integers above 2^53, so the contract bends around the weakest decoder.
- **Stripe** holds the industry benchmark for both idempotency keys and versioning. Every mutating call accepts an `Idempotency-Key`. Each account is also pinned to a dated API version, so Stripe can evolve without breaking a client integrated years ago. Stripe has turned the *"maintain old versions possibly indefinitely"* burden into a product feature.

**Contract tooling has consolidated onto two interface-definition languages:**

- **OpenAPI** (Swagger) for JSON/REST services;
- **Protocol Buffers** for gRPC.

Teams generate client SDKs, documentation, and test consoles from the definition. Frameworks differ on direction: FastAPI derives the spec from code, while gRPC generates code from the spec.

Mature setups wire **compatibility checks into CI**. The build compares a proposed schema change against the published contract. If the change removes a field or reuses a protobuf tag, the build fails before it ships. That's cheap insurance, because rolling upgrades guarantee mixed versions in production on every single deploy.

**The GraphQL story in industry matches its origin.**

Facebook built it for mobile clients, and its production home is still the **aggregation gateway**: a GraphQL layer in front of internal REST/gRPC services. GitHub's public API v4 is GraphQL, and Shopify runs storefront APIs on it. Dedicated tooling handles query-cost limits, per-field authorization, and translating queries into backend calls.

**REST outside and gRPC inside is the standard setup at scale.** Public traffic ends at an API gateway that speaks JSON, then fans out over binary RPC.

**Webhooks round out the picture** as the way organizations send each other events (Stripe, GitHub, Slack). They use signed payloads, retries with backoff, and consumer-side deduplication by event ID. That is at-least-once delivery, by contract.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The two ways the network makes a liar of your API.**

- **Treating a remote call like a local call.** A timeout is *not* a failure; it's an unknown. If your booking POST has no idempotency key, the interviewer's next question ("the client retried — how many bookings exist?") sinks the design.
- **Offset pagination on a live feed.** At depth, it repeats and skips items as data shifts, and the database burns linear work discarding skipped rows.

Both traps work perfectly in the demo and fail at scale, which is exactly why interviewers probe them.

</div>

Here are the recurring mistakes, roughly in the order interviewers see them:

- **Verbs in URLs**, like `/createBooking` and `/cancelBooking`. Resources are things; the verb is the HTTP method. Model the noun (`POST /bookings`, `DELETE /bookings/{id}`) and the API stops sprawling into a function list.
- **Status-code trivia in either direction.** Some candidates return `200` with `{"error": ...}` for everything. Others burn interview time reciting the registry. Know the families cold (4xx client, 5xx server), name the handful that matter, and move on.
- **Breaking changes in disguise**, like renaming a response field, changing a type, or making an optional parameter required. State the discipline: add fields, never remove or repurpose them, and for protobuf, never reuse a tag number. Expect this follow-up: *"an old client PUTs back an object it fetched before your new field existed — what happens to that field?"* (It's silently erased, unless clients preserve unknown fields or you use PATCH.)
- **GraphQL by reflex.** You propose it *"for flexibility"* with no story about diverse clients, then have no answer for N+1, query-cost limits, or per-field authorization. Name the trigger (over/under-fetching across client types) or stay on REST.
- **Pagination amnesia**, meaning any unbounded list endpoint. Interviewers care more that you paginated at all than which kind you chose. Saying *"cursor-based, because this feed is write-heavy"* is the senior version.
- **Spending 15 minutes here.** The most common failure isn't a bad API. It's a good API that ate the deep-dive time. State it, flag idempotency and pagination, and move.

---

## ✅ Check yourself

```quiz
{"prompt": "A client sends POST /events/123/bookings, the connection times out, and the client retries. The original request actually reached the server. With no special handling, what happens?", "options": ["Nothing — POST is idempotent, so the server ignores the duplicate", "The server creates a second booking; the user ends up with two", "The retry fails with 409 Conflict because HTTP detects the duplicate", "The load balancer deduplicates the retry automatically"], "answer": "The server creates a second booking; the user ends up with two"}
```

```quiz
{"prompt": "Your team always deploys API servers before rolling out new client versions. Per DDIA's dataflow-through-services rule, what must you maintain?", "options": ["Backward compatibility on requests, forward compatibility on responses", "Forward compatibility on requests, backward compatibility on responses", "Backward compatibility on both requests and responses", "Nothing — controlling deploy order removes the compatibility problem"], "answer": "Backward compatibility on requests, forward compatibility on responses"}
```

```quiz
{"prompt": "A newest-first feed uses offset pagination. While a user reads page 1 (items 1–10), three new posts are published. What does the request for page 2 (offset=10, limit=10) return?", "options": ["Items 11–20 as expected — offsets are computed against a snapshot", "The last three items of page 1 again, because every row shifted down by three", "An error, because the result set changed between requests", "Items 14–23, silently skipping three posts"], "answer": "The last three items of page 1 again, because every row shifted down by three"}
```

```quiz
{"prompt": "A gRPC service's protobuf schema contains `string email = 2;`. Which change keeps old and new binaries interoperable?", "options": ["Delete the field, then later reuse tag 2 for `string phone`", "Change the field to `int64 email = 2` for compactness", "Rename it to `contact_email`, keeping tag 2", "Move it to tag 1 for tidiness, keeping the name `email`"], "answer": "Rename it to `contact_email`, keeping tag 2"}
```

**Prose questions** — answer out loud before expanding.

<details>
<summary><strong>Q1. State the API for a Ticketmaster-style booking system in under a minute, the way you would in an interview.</strong></summary>

"I'll use REST — this is standard CRUD from web and mobile clients. Core entities are events, venues, tickets, bookings, so:

- `GET /events?city=&date_from=&cursor=&limit=` — search/browse, cursor-paginated
- `GET /events/{id}` — event details (venue embedded or linked)
- `GET /events/{id}/tickets?section=` — available inventory
- `POST /events/{id}/bookings` with `{ticketIds}`, an `Idempotency-Key` header, auth required → `201 {bookingId, status}`
- `DELETE /bookings/{id}` — cancel, idempotent

Booking is the one unsafe operation, hence the idempotency key. A client will retry a create that timed out, and that must not double-book. Internal services would talk gRPC, but that's high-level design. Moving on to the architecture."

That's the whole step: the protocol and why, endpoints mapped to entities, the retry hole plugged, and an exit line.

</details>

<details>
<summary><strong>Q2. Your interviewer pushes: "gRPC is faster — why not use it for the public mobile API too?" Give three grounded reasons.</strong></summary>

1. **You don't control public clients or their upgrade schedule.** Old app builds live for years, so the contract must grow by addition and stay debuggable across versions. JSON's self-describing, human-readable responses fit that constraint, and so does REST's habit of evolving by adding fields. A binary contract raises the coordination cost with every client you can't force to update.
2. **REST uses HTTP's native machinery:** cache control, content negotiation, auth headers, and status semantics. Edge infrastructure (CDNs, gateways, browser tooling) is built around exactly those. gRPC's HTTP/2 binary framing isn't browser-native and generally needs a translation layer (gRPC-Web/proxy) at the edge, which adds complexity where you least want it.
3. **The performance win is real but in the wrong place.** Binary encoding cuts payloads by more than half (DDIA's measured record: 33 B protobuf vs 81 B JSON). That matters where call volume is enormous: the internal fan-out, where one user request becomes dozens of service calls you fully control. At the public edge, one mobile RTT dwarfs the difference between JSON and binary, so you'd be taking on client-compatibility risk to fix the wrong bottleneck.

Then the redirect: "so public REST, internal gRPC — which is the standard split."

</details>

---

## 🔬 PoC — Proof of concepts

The style guides and frameworks real APIs are actually built against:

- [Google API Design Guide](https://docs.cloud.google.com/apis/design) — resource-oriented design,
  naming, versioning and error models, as one of the largest API surfaces on the planet standardizes
  them.
- [Zalando RESTful API Guidelines](https://opensource.zalando.com/restful-api-guidelines/) — an
  opinionated, public MUST/SHOULD/MAY style guide you can adopt wholesale rather than writing your own.
- [gRPC](https://github.com/grpc/grpc) — the reference implementation of contract-first RPC over
  protobuf, the main alternative to REST this lesson weighs.

---

## 📚 Sources

- **DDIA2 ch. 5 pp. 161–186 (REST/RPC, compatibility)** — backward/forward compatibility definitions and request/response directions [pp. 161–163]; round-trip unknown-field loss [pp. 162–163]; encoding sizes and the 2^53 / base64 / X dual-ID facts [pp. 165–172]; protobuf field-tag evolution rules [p. 171]; services, OpenAPI/protobuf IDLs and frameworks [pp. 180–182]; RPC history, location transparency's flaws, idempotence under retry [pp. 182–184]; servers-first compatibility rule, safe JSON evolution, versioning approaches, indefinite cross-org support [p. 186].
- **DDIA2 ch. 3 pp. 98–101 (GraphQL)** — deliberately restrictive query language for untrusted clients; response mirrors query exactly; client-side field additions without server change; accepted duplication; schema-declared joins over any backing database.
- [web: RFC 5789] — PATCH is not guaranteed idempotent by HTTP; idempotency depends on the patch document.
- *Rule of thumb / practice knowledge, flagged inline:* ~100-item page-size caps; Stripe/GitHub/Shopify/Slack production examples (verifiable public API documentation, cited as illustrations rather than sourced claims).
