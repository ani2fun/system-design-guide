---
title: "Design Uber"
summary: "The geospatial + matching canonical: a driver-ping firehose no relational table can absorb, the geo-index ladder up to TTL'd Redis GEO, a driver lock that is Ticketmaster's contention problem doing 50 km/h, and the trip as a durable workflow with a failure at every arrow."
essential: true
---

# 🚕 Design Uber

> **Prerequisites:** [Design Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster), [Design WhatsApp](/synapse/system-design-from-first-principles/case-studies/whatsapp) | **You'll be able to:** absorb millions of location writes per second with the right geo index and defend Redis GEO against quadtrees from first principles; run the driver-lock ladder and state precisely what a TTL lock does and does not guarantee; model the trip as a durable multi-step workflow that survives crashed services and silent drivers.

---

## 🤷 Why Bother?

*"Design Uber"* means designing a ride-hailing platform. Riders request a ride, the system matches a nearby available driver, and the driver accepts and drives.

This is our seventh run of [the delivery framework](/synapse/system-design-from-first-principles/foundations/the-interview-at-10000-feet), and it adds something no earlier case study had: **the hot data is physical reality**. In [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster), the contested seats sat still in rows. In [YouTube](/synapse/system-design-from-first-principles/case-studies/youtube), the bytes were big but didn't move.

Here, the design depends on where every driver is *right now*. That changes every few seconds for millions of drivers at once. It's out of date the moment you store it, and worthless an hour later. And you aren't allocating a row.

You're allocating a person, who can be in exactly one car at a time. So you face two hard problems in one system: a **flood of location data** on the write side, and **contention for drivers** on the matching side.

**Functional requirements:**

1. Riders can enter a start location and destination and get a **fare estimate**.
2. Riders can **request a ride** based on that estimate.
3. The system **matches the rider with a driver** who is nearby and available.
4. Drivers can **accept or decline** a request and navigate to pickup and drop-off.

*Out of scope*: ratings in both directions, scheduled rides, ride categories (XL, Comfort). Say so out loud. It's a cheap way to show product thinking.

**Non-functional requirements, with numbers:**

1. **Fast matching: under 1 minute to match, or to fail.** Riders get an answer either way, because someone staring at a spinner has already opened a competitor's app. The *"or fail"* part does real work ([non-functional requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements)). It puts a deadline on the matching loop.
2. **Strong consistency in matching: no driver is ever assigned two rides at once.** Likewise, one ride is offered to one driver at a time. This is a deliberate choice of consistency over speed, because a wrong match is worse than a slow one.
3. **High throughput at peak: 100k requests from the same place.** A stadium empties, and one small area produces a city's worth of demand in minutes.

Read them together, and you see the shape of the interview. Requirement 3 says the load is *concentrated in space*. Requirement 2 says allocation must be *exclusive*. Requirement 1 says both must resolve in *seconds*. The rest of this lesson works out that triangle.

---

## 💡 Intuition first

Build the naive version. Take one Postgres database, with a `drivers` table that has `lat` and `lng` columns. Every driver's phone sends its position every 5 seconds, and each ping runs `UPDATE drivers SET lat=?, lng=? WHERE id=?`. For a ride request, run `SELECT * FROM drivers WHERE available ORDER BY distance(lat, lng, ?, ?) LIMIT 10`, and offer the ride down the list.

It's honest, and it works fine with fifty drivers. At scale it dies twice, and those two deaths define the first two deep dives.

**Death 1: the write rate.** Roughly **10 million drivers** pinging every 5 seconds is about **2 million location updates per second**. Check that against your [estimation instincts](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers). A single powerful Postgres sustains tens of thousands of writes per second (rule of thumb, not from source). That's about a hundred times too few, before a single rider has asked for anything. DynamoDB *can* scale to this rate, but it would cost around **$100k per day** at ~100-byte items.

Notice what these writes are, too. Each ping *overwrites* the last one, and nobody will ever ask where driver 483 was 40 seconds ago. We'd be paying for durable storage (a write-ahead log, replication, [B-tree maintenance](/synapse/system-design-from-first-principles/data-foundations/storage-engines)) for data that loses its value in seconds. It's like engraving the daily weather in stone.

**Death 2: the shape of the query.** *"Nearest available drivers"* is a search in two dimensions, and a B-tree [index](/synapse/system-design-from-first-principles/data-foundations/indexing) handles one. An index on `lat` narrows the search to a horizontal band around the planet, and then you scan everything in that band. Vancouver shares a band with Newfoundland, on the other side of the continent. Without an index built for space, every match turns into a scan that computes millions of distances while a rider waits.

**So fix both:**

- **Location data** wants an **in-memory** store that's **indexed by space** and **forgets by itself**. It must absorb the flood and answer *"who's within this radius?"*
- **The durable database** holds only the **facts that last**: riders, drivers, fares, rides, and their states.

The naive version hasn't even met the third problem yet: making sure that two requests at the same moment don't both *"win"* the same driver.

---

## ⚙️ How it works

### 🧱 Core entities: four facts and one firehose

Five entities carry this design. What matters is how long each one stays true:

- **Rider** — profile, payment method.
- **Driver** — profile, vehicle details, availability.
- **Fare** — a priced quote: pickup, destination, estimated fare, and ETA (estimated time of arrival). It exists before the ride does, and it's what the rider says yes to.
- **Ride** — the durable spine: rider, driver, the fare it came from, **status**, route, timestamps. Every important step in this design changes this row.
- **Location** — a driver's latest lat/lng plus a timestamp. This is the odd one out: written 2M times a second, overwritten every time, and worthless when it's old. The first four are rows. This one is a firehose, and it wants a different store.

### 🔌 The API — and what never crosses it

The endpoints follow good [API design](/synapse/system-design-from-first-principles/foundations/api-design):

```
POST  /fare       { pickupLocation, destination }        → Fare (estimate + ETA)
POST  /rides      { fareId }                             → Ride (status: requested)
POST  /drivers/location   { lat, lng }                   → 200   // high-frequency
PATCH /rides/{rideId}     { action: accept | decline }   → Ride  // driver responds
```

One security point is worth saying in an interview: the client sends *nothing* that the server can compute or already knows.

- It sends no `userId`, because the session carries identity.
- It sends no timestamps, because the server has its own clock.
- Above all, it sends no `fareEstimate`. The server looks up the fare by `fareId`, because any price the client supplies is a price the client can edit.

### 🗺️ High-level architecture

Behind the gateway, the split follows the entities:

- a **Ride Service** owns the durable facts;
- a **Location Service** owns the firehose;
- a **Ride Matching Service** allocates drivers;
- a **Notification Service** delivers offers as phone push notifications (APN/FCM). It's the same last-mile problem that [WhatsApp](/synapse/system-design-from-first-principles/case-studies/whatsapp) solved with persistent connections. Here we use push, because drivers can't hold a request open for a whole shift.

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
rider: "Rider client" {class: client}
driver: "Driver client\npings location every ~5 s" {class: client}
gw: "API Gateway\nauth · rate limiting" {class: edge}
maps: "Third-party\nMapping API" {class: edge}
ride: "Ride Service\nfares · ride state" {class: svc}
loc: "Location Service\nabsorbs the ping firehose" {class: svc}
match: "Ride Matching Service\nranked candidates · offer loop" {class: svc}
notif: "Notification Service\nAPN / FCM" {class: svc}
db: "Ride DB (Postgres)\nriders · drivers · fares · rides" {class: data}
geo: "Geo index (Redis GEO)\nlatest position, TTL'd" {class: data}
locks: "Driver locks (Redis)\nSET NX, TTL 10 s" {class: data}
q: "Match queue (Kafka)\npartitioned by region" {class: async}
rider -> gw: "POST /fare · POST /rides"
driver -> gw: "pings · accept / decline"
gw -> ride: "fares, rides, accept"
gw -> loc: "location pings"
ride -> maps: "distance + ETA"
ride -> db: "Fare & Ride rows"
ride -> q: "enqueue match request"
q -> match: "consume; commit offset\nonly after match lands"
loc -> geo: "GEOADD driverId\n+ freshness TTL"
match -> geo: "GEOSEARCH around pickup"
match -> locks: "lock exactly one driver"
match -> notif: "offer to locked driver"
match -> db: "ride → matched / accepted"
notif -> driver: "push: ride offer" {style.stroke-dash: 3}
```

Walk through the two journeys.

**Fare and request.** The rider posts a pickup and destination. The Ride Service gets the distance and ETA from a mapping API, sets a price, saves a Fare, and returns it. When the rider accepts, the Ride Service creates a Ride with status `requested` and puts a match request on the queue.

Why a queue rather than a direct call? A surge then waits in line instead of overwhelming the matcher. And if a matcher crashes, its requests are processed again, because it commits the queue offset only after a match completes.

**Ping and match.** Drivers stream pings through the Location Service into the geo index. The matcher takes a request, searches for nearby available drivers, and ranks them. Then it walks the list *one driver at a time*: lock the driver, push the offer, and wait 10 seconds. If the driver declines or says nothing, it moves on.

Absorbing, locking, and walking each get a deep dive.

---

## 🤿 Deep dives

### 🌊 The location firehose: absorbing two million writes a second

The problem again: 2M writes/second of data that's always overwritten and lives for seconds, with one question to answer: "who is within *r* of this point *right now*?"

**Rung 1: keep the database, and soften the blows.** Collect pings and write them in batches, which means fewer transactions. Then replace the B-tree with a spatial index such as a **quadtree**. A quadtree divides the map into four squares, and divides again wherever data is dense, so a search goes straight to the small squares near the pickup. In Postgres, the **PostGIS** extension gives you spatial indexing.

This rung is the right answer to *a different problem*. For places that people read often and that rarely move, like businesses on a map or houses for sale, it's exactly right. Here it has two flaws. Every second you spend collecting a batch is a second in which the *"nearest"* drivers have moved. And a quadtree that keeps rebalancing under constant movement churns as fast as the data does.

**Rung 2: match the store to the data, with an in-memory geo index (our choice).** That's **Redis GEO**.

- `GEOADD` turns each driver's lat/lng into a **geohash**: the two coordinates interleaved into one sortable value. Nearby points usually share the start of that value. (Edge cases exist, at cell boundaries.)
- Redis keeps those values in a sorted set.
- `GEOSEARCH` (Redis 6.2 and later) answers radius and box searches directly against it.

Memory is fast enough that you don't need batches, so positions aren't out of date before you even store them.

**One node isn't enough, though.** The data is small, but the rate is not. At roughly 100k operations/second per Redis node (this book's standard figure), 2M writes/second needs about 20 of them. Shard by city or region. A rider in Paris never needs a driver in Tokyo, so most searches touch a single shard.

**Expiry is the freshness contract, and it's the most elegant part.** Give each driver's position a short life. If a driver's app crashes, their phone dies, or a tunnel swallows the signal, they simply *age out of matching*. You need no health checker and no separate protocol. It works like a parking meter: stop feeding it, and your time runs out.

**There's a catch in Redis itself.** Redis expires whole *keys*, and all of a city's drivers live in one GEO key, so you can't put a TTL on one driver inside it. The usual fix is a second, tiny key per driver that expires. Each ping runs `GEOADD` and also refreshes `seen:driverId` with a TTL of 10–15 seconds. Matching ignores any candidate whose `seen` key is gone, and a background job removes them from the GEO set. (This is common practice, not from DDIA.)

**What if Redis dies?** Redis has persistence (snapshots and an append-only file) and can fail over to a replica, but mostly *you don't need them here*. Every driver pings again within ~5 seconds, so an empty replacement node rebuilds everything in one ping interval. The data heals itself, because Redis was never the source of truth. Ten million phones are.

That's a general pattern worth naming. When writes are frequent, individually worthless, and constantly refreshed, absorb them in a volatile store shaped like the query. Save durability for facts that last. Ticketmaster did the same when it moved seat holds off the transactional tables.

**Geohash or quadtree?** A geohash is a *fixed* grid. It's cheap and uniform, it never rebalances, and it doesn't care how often things move, so it wins here. A quadtree *adapts*, with finer squares where data is dense. That's better for uneven data that sits still, and worse for a swarm in motion. When the interviewer asks *"why not a quadtree?"*, the answer is the update rate, not the quality of the search.

### 🤝 Matching and the driver lock: exactly one offer at a time

Turn requirement 2 into a mechanism. When the matcher offers a ride, that driver must receive **no other offer** until they respond or 10 seconds pass. And the ride goes to one driver at a time.

You've seen this exact problem in [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster): [one party may claim a scarce thing for a limited time](/synapse/system-design-from-first-principles/patterns/dealing-with-contention). The seat became a driver, ten minutes became ten seconds, and the inventory now drives around. The ladder is the same, so climb it.

**Rung 1: a lock in application memory.** Each matcher marks the driver *"offered"* in its own memory and starts a timer. It fails immediately. Matchers don't share memory, so two of them can both *"lock"* driver A. And if one crashes while holding a lock, no other matcher knows. Local locks can't coordinate a decision across machines.

**Rung 2: a lock as a status column.** Move it into Postgres. Set `driver.status = 'outstanding_request'` in a transaction when you make the offer. That solves coordination, because the database lets exactly one transaction win. But now *release* is the bug. The 10-second timer lives in some process's memory, and if that process dies, the driver stays locked forever. A scheduled sweep can clear old locks, but it adds moving parts, and drivers stay invisible until it runs.

**Rung 3: a lock as a lease, using Redis `SET NX` with a 10-second TTL (our choice).** To offer a ride, set `lock:driverId → rideId` only if it doesn't exist, with a 10-second TTL.

- *If you can't get the lock,* someone else is offering to that driver. Skip to the next one.
- *If the driver accepts in time,* update the ride in the database and delete the lock.
- *If they stay silent,* **the TTL releases the lock**, no matter which processes have crashed.

The status column solved coordination but left the release in a process's memory. The TTL moves the release into the store itself. Here's the full loop, including the failure branch:

```mermaid
sequenceDiagram
    autonumber
    participant R as Rider client
    participant M as Matching Service
    participant G as Geo index (Redis)
    participant L as Driver locks (Redis)
    participant N as Notifications (APN/FCM)
    participant A as Driver A
    participant B as Driver B
    R->>M: POST /rides {fareId} → status: requested
    M->>G: GEOSEARCH pickup, radius r
    G-->>M: ranked candidates [A, B, ...]
    M->>L: SET lock:A = rideId NX EX 10
    L-->>M: OK — A is exclusively ours for 10 s
    M->>N: offer ride to A
    N->>A: push: new ride request
    alt A accepts within the TTL
        A->>M: PATCH /rides/{id} accept
        M->>M: conditional write: ride → accepted, driver = A
        M->>L: DEL lock:A
        M-->>R: driver assigned — A en route
    else A declines, or 10 s pass in silence
        Note over L: lock:A expires — A matchable again
        M->>L: SET lock:B = rideId NX EX 10
        L-->>M: OK
        M->>N: offer ride to B
        N->>B: push: new ride request
    end
```

**Now the honest part: what this lock does and doesn't guarantee.** A lock with a timeout is a **lease**, which one node holds at a time and which expires unless renewed <abbr title="[pp. 366–367]">[i]</abbr>. DDIA is blunt that people often misuse distributed locks and leases, and that they're a common source of serious bugs <abbr title="[p. 373]">[i]</abbr>. The classic failure goes like this:

1. Your matcher locks driver A, then freezes. It could be [a garbage-collection pause, a virtual-machine migration, or paging](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time). Pauses of several seconds can strike between any two instructions, and the process wakes with no idea that time passed <abbr title="[pp. 367–369]">[i]</abbr>.
2. The TTL expires during the pause. Another matcher, correctly, locks A for a different ride.
3. Your matcher wakes as a **zombie**, a former leaseholder that hasn't learned it lost the lease <abbr title="[p. 374]">[i]</abbr>. It keeps offering or, worse, assigning.

DDIA's verdict is that it isn't safe to assume only one node holds a lease at any moment <abbr title="[p. 377]">[i]</abbr>. It gives two robust fixes:

- a **fencing token**: a number that increases with every grant and travels with every write, so storage can reject a lower number than one it has already seen <abbr title="[p. 375]">[i]</abbr>;
- storage that supports a conditional, atomic compare-and-set write <abbr title="[p. 376]">[i]</abbr>.

**Our design has the second one.** The assignment that *counts* isn't the Redis key. It's the change to the ride row, written conditionally: set `driver = A, status = accepted` only where the ride is still unassigned. Pair it with a constraint that a driver can have only one active ride. A zombie's late write then matches zero rows, or violates the constraint, and bounces.

Say the layering the way Ticketmaster taught it:

- **The Redis lock is the experience.** No driver gets three offers at once, and no matcher wastes offers.
- **The conditional write in Postgres is the invariant.** Each ride gets one driver, and each driver one ride, even if every lease lies.

Lose Redis entirely, and you get messy offers for a few seconds, not double-booked drivers.

### 🧵 The trip is a workflow: failures at every arrow

Zoom out from one offer to the whole ride: `requested → matched → offered → accepted → en route → in ride → completed → paid`. Every arrow crosses the network, most involve a human, and the whole thing can last an hour.

The offer loop alone must survive its own process dying. Here's the pointed question. The driver drops the phone on the passenger seat and takes a break. Who moves on to driver B if the matcher that was counting the 10 seconds has crashed?

**Rung 1: a delayed message to yourself.** When you offer to A, also schedule a message for 10 seconds later: *"if this ride is still unassigned, offer to the next driver."* Now the timeout is durable, and any matcher can pick it up. It has costs:

- When the driver accepts, you must cancel the pending timer or make it harmless.
- A may accept at second 9.8, while the delayed message is already firing.
- The workflow's real state ends up spread across queues, timers, and database columns.

**Rung 2: durable execution.** The pattern we're reaching for has a name. A multi-step operation across services is a **workflow**, a graph of tasks. A workflow engine decides when and where each task runs, and what happens when one fails <abbr title="[p. 187]">[i]</abbr>.

**Durable-execution** engines (Temporal, Restate, AWS Step Functions) run the workflow and log every call and state change to durable storage. If the process crashes, the engine runs the workflow again and *skips* every step that already completed, returning the logged result instead. That gives you exactly-once semantics for the workflow as a whole <abbr title="[p. 188]">[i]</abbr>.

The matching loop becomes a few readable lines: offer to A, wait 10 seconds for an accept, and on timeout move to B. The timer, the position in the loop, and the retries all survive a crash, because another worker picks the workflow up. Long processes that wait on people are the classic use case. Engineers at Uber built Cadence, the project that Temporal was later forked from.

**DDIA adds two pieces of fine print, and both are interview gold:**

- **Outside services must be idempotent.** Replay only removes duplicates that the framework logged. The payment gateway at `completed → paid` must offer an [**idempotent**](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once) API, and you must supply a unique ID so a retried call is safe <abbr title="[pp. 188–189]">[i]</abbr>. This is true of retries in general. A request that timed out may have succeeded, so a retry can perform the action twice <abbr title="[p. 183]">[i]</abbr>. Charging the rider is where that stops being abstract. The [payments case study](/synapse/system-design-from-first-principles/case-studies/stripe-payments) covers it in full.
- **Workflow code must be deterministic.** Replay runs your code again, so random numbers and reading the clock break it. Frameworks supply safe substitutes that you must remember to use, plus tools such as Temporal's Workflow Check that catch mistakes <abbr title="[p. 189]">[i]</abbr>.

Here is the whole design as a **walkthrough**, in three boards rather than one picture: the system in
context, its containers, and the code level inside the matching service. Click any box with a link badge to go
down a level. The ◀ ▶ ⌂ controls and the board menu take you back out.

```d2 boards name="c4-uber" root="System Context"
direction: right

classes: {
  async:  { style: { fill: "#f3e8ff"; stroke: "#9333ea"; font-color: "#581c87" } }
  client: { style: { fill: "#f3f4f6"; stroke: "#6b7280"; font-color: "#111827" } }
  data:   { style: { fill: "#ffedd5"; stroke: "#ea580c"; font-color: "#7c2d12" } }
  edge:   { style: { fill: "#dbeafe"; stroke: "#2563eb"; font-color: "#1e3a8a" } }
  svc:    { style: { fill: "#dcfce7"; stroke: "#16a34a"; font-color: "#14532d" } }
}

rider: "Rider\n[Person]" {
  class: client
  shape: person
}

driver: "Driver\n[Person]" {
  class: client
  shape: person
}

sys: "Uber\n[Software System]" {
  class: svc
  link: layers.container
}

rider -> sys: "request ride · live status"
driver -> sys: "location pings · offers"

layers: {
  container: {
    direction: down

    rider: "Rider\n[Person]" {
      class: client
      shape: person
    }

    driver: "Driver\n[Person]" {
      class: client
      shape: person
    }

    gw: "API gateway\n[Gateway]" {
      class: edge
    }

    loc: "Location service\n[Python · FastAPI]" {
      class: svc
    }

    geo: "Geo index\n[Redis GEO]" {
      class: data
      shape: cylinder
    }

    match: "Matching service\n[Python · FastAPI]" {
      class: svc
      link: _.layers.code
    }

    locks: "Driver locks\n[Redis (SET NX PX)]" {
      class: data
      shape: cylinder
    }

    trip: "Trip service\n[Python · FastAPI]" {
      class: svc
    }

    trip_db: "Trip DB\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    notify: "Notification & live channel\n[APN/FCM push + WebSocket]" {
      class: async
    }

    gw -> loc: "driver pings"
    loc -> geo: "TTL'd position writes"
    gw -> match: "ride requests"
    match -> geo: "nearby-driver queries"
    match -> locks: "acquire / release offer lock"
    match -> notify: "push offer to driver"
    match -> trip: "accepted → create trip"
    trip -> trip_db: "state transitions"
    trip -> notify: "status to rider"
  }

  code: {
    direction: down

    match: "Matching service\n[Python · FastAPI]" {
      class: svc

      nearby_driver_query: "NearbyDriverQuery" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/07-uber/domain/nearby_driver_query.py"
      }
      driver_lock: "DriverLock" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/07-uber/domain/driver_lock.py"
      }
      offer_flow: "OfferFlow" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/07-uber/domain/offer_flow.py"
      }
    }

    geo: "Geo index\n[Redis GEO]" {
      class: data
      shape: cylinder
    }

    locks: "Driver locks\n[Redis (SET NX PX)]" {
      class: data
      shape: cylinder
    }

    trip: "Trip service\n[Python · FastAPI]" {
      class: svc
    }

    notify: "Notification & live channel\n[APN/FCM push + WebSocket]" {
      class: async
    }

    match.offer_flow -> match.nearby_driver_query: "candidates"
    match.offer_flow -> match.driver_lock: "lock before offering"
    match -> notify: "push offer to driver"
    trip -> notify: "status to rider"
    match.driver_lock -> locks: "SET NX PX / DEL"
    match.nearby_driver_query -> geo: "GEOSEARCH"
    match.offer_flow -> trip: "create trip (idempotent)"
  }
}
```

### 🛠️ Hands-on: run this design

A **runnable implementation** of the matching core lives at `_proof-of-concepts/07-case-studies/07-uber/` in the book's repository. It has the three classes from the code board (`NearbyDriverQuery`, `DriverLock`, `OfferFlow`), over Redis GEO, Redis locks, and Postgres.

```bash
cd _proof-of-concepts/07-case-studies/07-uber
./run            # build + start api (8380) + Redis (8381) + Postgres (8382)
./run test       # mypy --strict + smoke
./run stop
```

`./run test` makes the contention concrete:

- Retry the same ride request, and you get the **same trip** back, thanks to `UNIQUE(request_id)`.
- Have 8 riders scramble for 5 drivers at the same moment, and you get exactly **5 matches to 5 different drivers**. The other 3 riders get a clean *"no driver available."*

The `SET NX` lock per driver is what forces offers to happen one at a time. (The demo doesn't expire old positions, so it won't show drivers aging out.)

---

## 🧱 Component reference

<details>
<summary>14 components — what each one owns, the invariant it protects, and where it breaks</summary>

### 👤 Rider
`Actor` · `Human · rider app`

The **Rider** asks for one thing, *"get me from here to there,"* and then *waits, watching*. From the tap on *"request"* until a driver is assigned, the rider stares at a live status screen. So matching is a promise users can see, measured in seconds, not a background job. A quote comes first: the rider says yes to a **priced** trip, not an open-ended meter.

**Responsibilities**

- Request a fare quote (pickup and destination) and accept it. The ride is created from that `fareId`, never from a price the client supplies.
- Send *nothing* the server can compute or already knows. Identity comes from the session, timestamps from the server, and the fare from a server-side lookup. Any price the client supplies is a price the client can edit.
- Watch the ride's status live: requested → matched → en route → in ride → completed.

**Where it breaks.** Impatience and retries. A rider who taps *"request"* twice, or whose app retries a timed-out request, must not create two rides. So creating a ride is idempotent per request. Riders also cluster. A stadium that empties puts a hundred thousand of them in one small area at once, and the queue in front of matching exists to absorb that burst.

### 👤 Driver
`Actor` · `Human · driver app, GPS on`

The **Driver** is two very different clients in one phone.

- *As a sensor,* the app sends its location every ~5 seconds all shift. Across roughly 10 million drivers, that's about 2 million writes per second of data that's worthless within seconds.
- *As a scarce resource,* the driver is what we allocate. They must see **exactly one offer at a time**, with 10 seconds to accept or decline.

**Responsibilities**

- Send location pings at a fixed interval while available.
- Receive at most one offer at a time (the TTL lock enforces it), and answer within the window. Silence counts as a decline.
- Accept or decline through the ride endpoint. It's safe to retry an accept, because assignment is idempotent.

**Where it breaks.** This phone is the least reliable component in the system. Apps crash, batteries die, and tunnels swallow the signal. The design refuses to build a health protocol around that. A driver who stops pinging simply *ages out* of matching. An offer to a driver who went dark expires with its own lock.

### 🏢 Uber
`System` · `Gateway + FastAPI services + Redis + PostgreSQL`

This is **matching by location, under contention**: find nearby drivers fast, offer to exactly one, and survive the hot zone. One observation shapes the architecture. Four of the entities (rider, driver, fare, ride) are *facts that last*, so they belong in rows. The fifth, driver location, is a **firehose**: written ~2M times a second, always overwritten, worthless when old. Putting those two kinds of data in different stores is most of the design.

**Responsibilities**

- **Absorb the firehose** on its own write path. Pings flow through the Location service into an in-memory geo index where positions expire. Nothing durable ever sees them.
- **Allocate under contention.** The Matching service finds candidates, locks one driver at a time so nobody gets two offers at once, and walks down the ranked list.
- **Own the durable facts.** The Trip service moves the ride through its states. PostgreSQL is the system of record and has the final word on who got the ride.
- **Deliver in real time**: offers to drivers, live status to riders.

Say the layering out loud: **Redis is the experience; Postgres is the invariant.** TTLs make freshness and lock release automatic. The conditional write makes *"one driver per ride"* true even if every lease lies.

**Where it breaks.** Hot zones. A stadium that empties concentrates riders and a few drivers in one map cell, and even sharding can't fix that. The answers are a queue in front of matching, splitting hot cells, and separating regions so one city's meltdown stays local.

### 🚪 API gateway
`API gateway` · `Gateway`

The **API gateway** fronts both apps and holds the real-time connections. Behind one entry point are two very different kinds of traffic. Rider traffic is low-rate and matters individually: a quote, a request, an occasional cancel. Driver traffic is the firehose. The gateway's most important job is keeping them apart. Pings go straight to the Location service, ride requests go to Matching, and neither blocks the other.

**Responsibilities**

- Authenticate every request and attach the identity on the server. The client never supplies a `userId`, a timestamp, or (above all) a fare.
- Limit the rate per client. This matters most for pings, where a broken app sending 10× too often must be stopped at the edge.
- Route by kind of traffic: location writes to the Location service, ride calls to Matching and Trip. Hold the persistent connections that the Realtime channel uses.

**Where it grows.** It scales out easily, because it holds no ride state. The pressure point is the number of connections, not CPU. Size it by how many drivers are online and how many riders are waiting, not by request rate.

### ⚙️ Location service
`Service` · `Python · FastAPI`

The **Location service** exists for one reason: the ping firehose must not touch anything else. Roughly 10 million drivers pinging every 5 seconds is about **2 million writes per second**, around a hundred times more than a durable relational store sustains. The naive design dies here first.

These writes are also unlike everything else in the system. Each ping *overwrites* the last, nobody ever asks where a driver was 40 seconds ago, and the value fades in seconds. Durable storage is the wrong home for that. So this container is a thin, stateless write path that nothing else shares.

**Responsibilities**

- Accept every ping from the gateway, write it to the geo index with `GEOADD`, and refresh the driver's expiring `seen` key. No batching, so positions aren't old before you store them.
- Do nothing else: no reads, no ride logic, no durable writes. Its isolation *is* the design decision.

**Where it grows.** It scales out easily, because it holds no state. The better lever is at the source. If parked drivers ping rarely and fast ones ping often, you cut the write rate before it reaches you.

**Where it breaks.** If it falls behind, the geo index goes out of date and matching quietly gets worse. Offers go to drivers who have moved on. Expiry limits the damage, because positions that stop refreshing disappear instead of lying.

### ⚡ Geo index
`Cache` · `Redis GEO`

The **Geo index** is a store shaped like the question "who's nearby, *right now*?" `GEOADD` turns each driver's lat/lng into a **geohash**, one sortable value where nearby points usually share a prefix, and keeps it in a sorted set. `GEOSEARCH` answers radius queries directly against that. A B-tree would scan a band around the planet. A quadtree suits uneven data that *sits still*, and would churn endlessly here. A geohash's fixed grid doesn't care how often things move, so it wins.

**Responsibilities**

- Hold each driver's latest position, overwritten on every ping, never a history.
- Enforce **freshness by expiry**. Redis can't expire one driver inside a GEO key, so each ping also refreshes a small `seen:driverId` key with a TTL. Matching ignores drivers whose key is gone. Crashed apps and tunnels remove their drivers with no health checker.
- Answer the Matching service's radius queries.

**Where it breaks, and why that's fine.** It's volatile, and the design leans into that. An empty replacement node rebuilds everything in one ~5-second ping interval, because the source of truth is ten million phones, not Redis.

The honest costs are three. One node can't absorb 2M writes/second, so you shard by city or region. Searches near a cell boundary need care. And a hot cell (a stadium) concentrates load that sharding can't spread, so you split the cell instead.

### ⚙️ Matching service
`Service` · `Python · FastAPI`

The **Matching service** is where a scarce, moving inventory (drivers) meets many simultaneous claims (ride requests). You've seen the shape in Ticketmaster: one party may claim a thing for a limited time. The seat became a driver, and ten minutes became ten seconds.

**Responsibilities**

- Search the geo index for nearby available drivers, and rank them by ETA and rating.
- Take a **TTL lock** on a driver before every offer. No driver ever sees two offers at once, and a crashed matcher's lock releases itself.
- Walk the list *one driver at a time*: offer, wait 10 seconds, and move on after a decline or silence.
- On accept, hand off to the Trip service, whose conditional write has the **final word**. The Redis lock is the experience; the trip row is the invariant.

Three classes carry that loop:

```mermaid
classDiagram
    class NearbyDriverQuery {
        +find(location, radius) list~Candidate~
    }
    class DriverLock {
        +acquire(driver_id, request_id, ttl) bool
        +release(driver_id, request_id)
    }
    class OfferFlow {
        +run(request) Trip
    }
    OfferFlow --> NearbyDriverQuery : candidates
    OfferFlow --> DriverLock : lock before offering
    note for OfferFlow "offer → accept | expire → next candidate ·\naccept idempotent · trip created exactly once"
    note for DriverLock "SET NX PX per driver · TTL is the release ·\nadvisory — the trip row is final"
```

Each class matches a file in the runnable demo, under `_proof-of-concepts/07-case-studies/07-uber/domain/`.

**Where it breaks.** On the lease that lies. A paused matcher can wake as a zombie, still acting on a lock that expired. The design survives, because assignment never trusts the lock, and the zombie's late write matches zero rows. And in hot zones. When one stadium's requests all arrive at once, the queue in front turns the overload into waiting instead of dropped requests.

### 🧩 NearbyDriverQuery
`Code` · `Python`

**NearbyDriverQuery** answers the question that kills the naive design: "which available drivers are within *r* of this pickup, *right now*?" It runs a `GEOSEARCH` and ranks the results by ETA and rating. It's deliberately read-only.

**Responsibilities**

- `find(location, radius)`: search the geo index and return ranked candidates.
- Rank, don't reserve. This class never touches locks or trips. It produces candidates, and `DriverLock` and `OfferFlow` decide what happens to them.

**The invariant it relies on:** freshness comes from **expiry in the index, not from the query**. `find` never contacts a driver to check that they're alive. A driver who hasn't pinged recently has already dropped out. That keeps matching down to a quick read, with no health checks while a rider waits.

**Where it breaks.** Its answers are always slightly old. A driver at ~50 km/h moves ~70 m between 5-second pings. That's nothing against a radius of a kilometer or more, but it matters at the exact pickup spot. Searches near a geohash cell boundary also need care. We accept both. Candidates are only *offers to attempt*, and the lock and the conditional write downstream absorb any staleness. See `_proof-of-concepts/07-case-studies/07-uber/domain/nearby_driver_query.py`.

### 🧩 DriverLock
`Code` · `Python`

**DriverLock** is the lease for one offer: a single atomic `SET NX PX` per driver. It's Ticketmaster's `SeatHoldService` in a different hat, with the hold cut from ten minutes to ten seconds.

**Responsibilities**

- `acquire(driver_id, request_id, ttl)`: set `lock:driverId → rideId` only if it's absent, with an expiry. When two matchers race for one driver, exactly one wins, with no gap between checking and setting.
- `release(driver_id, request_id)`: drop the lock on an accept or an explicit decline. Otherwise, do nothing, and let it expire.

**The invariants it protects:** a driver has at most **one outstanding offer at a time**, and no lock outlives its TTL. So a matcher that crashes mid-offer releases its driver by *expiry, not by cleanup code*. You need no sweeper, and drivers don't sit invisible waiting for one.

**And the one it deliberately doesn't:** this lock is **advisory, not final**. It's a lease, and leases lie. A paused matcher can wake after its TTL and still believe it holds the lock. The class has no fencing tokens and no consensus, because the real guarantee lives elsewhere, in the conditional write in Postgres. Lose this class entirely, and drivers get duplicate offers, but never two rides.

**Where it breaks.** Exactly at that seam. If you treat a `True` from `acquire` as proof of an exclusive assignment, you've rebuilt the bug that the layering prevents. See `_proof-of-concepts/07-case-studies/07-uber/domain/driver_lock.py`.

### 🧩 OfferFlow
`Code` · `Python`

**OfferFlow** is the allocation loop as readable code. Get candidates, then walk them one at a time: lock, offer, wait for an accept, and move on after a decline or a timeout. It combines the other two classes and owns the order of events.

**Responsibilities**

- `run(request) → Trip`: get ranked candidates from `NearbyDriverQuery`. For each one, call `DriverLock.acquire` first, because an offer without a lock could reach a driver who already has one. Then push the offer, wait, and either create the trip or move on. If you can't get the lock, someone else is offering to that driver, so skip; don't wait.
- Keep **accept idempotent**. A retried accept (a flaky network, a double tap) gives the same result instead of an error or a duplicate.
- Create the trip **exactly once per request**. The write goes through the Trip DB's unique constraint, so even a zombie replaying an assignment changes nothing.

**The invariant it protects:** every ride request produces at most one trip, however many retries, duplicate accepts, or crashes happen along the way. *Progress* (who moves on to driver B if this process dies?) is the workflow problem, solved with durable timeouts or durable execution. *Safety* never depends on this process surviving, because it rests on the database constraint.

**Where it breaks.** On the deadline. In under a minute, you can afford only ~5 silent drivers at 10 seconds each. So the quality of the ranking, not the mechanics of the loop, decides whether you finish in time. See `_proof-of-concepts/07-case-studies/07-uber/domain/offer_flow.py`.

### ⚡ Driver locks
`Cache` · `Redis (SET NX PX)`

This store holds one key per driver, set with `SET NX PX`: the **offer lock** that guarantees a driver receives exactly one offer at a time. It's Ticketmaster's seat hold again, and it beat two rivals:

- *A lock in the matcher's memory* fails immediately. Matchers don't share memory, so two can both *"lock"* driver A, and a crash strands the driver.
- *A status column in Postgres* fixes coordination but breaks *release*. The 10-second timer lives in memory, so a dead process locks the driver until a sweep runs.

The TTL lease moves the release into the store itself.

**Responsibilities**

- Acquire atomically: set `lock:driverId → rideId` only if absent, with a 10-second TTL. When two matchers race, exactly one wins.
- **Release by expiry.** If the driver accepts or declines in time, the matcher deletes the lock. After silence or a crash, the lock expires by itself.
- Stay **advisory**. The transaction that assigns the trip has the final word.

**Where it breaks.** A lease isn't a guarantee. A paused matcher can outlive its TTL and wake as a zombie, and a failover can forget grants. Both only hurt the experience, with a stray duplicate offer for a few seconds. Lose this store entirely, and you get messy offers, never a double-booked driver.

### ⚙️ Trip service
`Service` · `Python · FastAPI`

The **Trip service** owns the ride's durable states: `requested → matched → accepted → en route → in ride → completed`, with a possible failure at every step. Each step crosses the network, most involve a human, and the whole process can last an hour. That makes a ride a **workflow**, not a request.

Here's the pointed case. A driver drops the phone on the passenger seat, and the matcher counting the 10 seconds has crashed. Who moves on? Timers, position in the loop, and retries must all survive a dead process. Use durable timeouts (delayed messages), or a durable-execution engine that logs every step and skips completed ones on recovery.

**Responsibilities**

- Change state with **conditional writes**. Assign a driver only where the ride is still unassigned. This, not the Redis lock, makes *"exactly one driver per ride"* true. A zombie's late write matches zero rows and bounces.
- Create each trip **exactly once per request**, backed by the Trip DB's unique constraint, so it's safe to retry an accept.
- Push the status to the rider at every change.

**Where it breaks.** At the edges, where the workflow calls the outside world. Replay only removes duplicates of what the system itself logs. So any outside call, above all payment at `completed → paid`, needs an idempotent API with a key you supply, or a retry becomes a second charge.

### 🗄️ Trip DB
`Relational database` · `PostgreSQL`

The **Trip DB** is the system of record for facts that last: riders, drivers, fares, trips, and their states. It's deliberately boring. Location data gets an unusual in-memory store because of its write rate and short life. Durable facts arrive at human speed, since a trip changes state a handful of times in an hour. They need exactly what a relational database sells: transactions, constraints, and conditional writes.

**Responsibilities**

- Hold the trip row, the ride's single durable record. Every state change in the design ends as a change to this row.
- Enforce **one trip per request** with a unique constraint. A retried accept hits the constraint instead of creating a duplicate.
- Back the **conditional write** that is the design's true invariant. Assign a driver only where the trip is still unassigned, so a zombie acting on an expired lease matches zero rows.

Everything upstream (the geo index, the locks, the offers) is *experience*. This container is the *invariant*. Lose Redis, and you get a few seconds of messy offers. Lose the constraint here, and you double-book drivers.

**Where it breaks.** Not on write volume, because successful matches are a trickle next to the pings. It breaks on contention in hot zones, where thousands of changes arrive at once. The queue ahead of matching slows arrivals, so the short transactions here stay short.

### 🔔 Realtime channel
`Notification service` · `WebSocket / push`

The **Realtime channel** solves the last mile in both directions. The *offer* must reach one driver's phone within a 10-second window. The *status* must reach a rider who is staring at the screen. Polling can't do either, so the server must be able to reach out first. Drivers get push notifications (APN/FCM), because they can't hold a request open all shift. Riders watching a live screen get persistent connections.

**Responsibilities**

- Deliver each offer to the one locked driver, fast enough that delivery doesn't eat the 10-second window.
- Stream status changes to the waiting rider: requested, matched, driver en route.
- Carry no decisions. This container is transport. Locks decide who gets the offer, and the trip row decides who got the ride.

**Where it breaks.** Delivery is best-effort. A push can arrive late or never, and the design doesn't depend on it. An offer that never arrives expires with the driver's lock, and the matcher moves on. A missed status update is repaired by the next one. Every failure here ends in waiting, never in inconsistency.

</details>

## ⚖️ Trade-offs

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Postgres/PostGIS, batched writes | One database; durable locations; real spatial index | Staleness = batch interval; write ceiling still looms; index churn under movement | Modest fleet, or spatial data that rarely moves |
| Quadtree-based index | Adaptive resolution where data is dense; strong for skewed, static datasets | Rebalances constantly under a moving swarm; another service to run | Read-heavy spatial search over slowly-changing entities |
| Redis GEO + TTL | Absorbs the write rate once sharded by region; radius queries native; a TTL per driver gives liveness; rebuilds in one ping interval | Volatile (needs RDB/AOF/Sentinel if you care); one more store; cell-boundary queries need care | High-frequency, self-refreshing location data — this problem |
| Driver lock: DB status column | Correct coordination via transactions; no new infra | Release depends on in-memory timers or sweep-lag crons; stranded locks on crash | Low contention, coarse windows, minimal stack |
| Driver lock: Redis `SET NX` + TTL | Atomic acquire; expiry survives any crash; lock churn off the DB | A lease, not a guarantee — zombies possible <abbr title="[p. 377]">[i]</abbr>; needs the DB conditional write as backstop | Short exclusive windows at scale — this problem |
| Fixed 5 s ping interval | Simple; bounded staleness everywhere | 2M writes/s at fleet scale; battery + bandwidth burn for parked drivers | Small fleets, or as the baseline you then optimize |
| Adaptive ping interval | Big write reduction — stationary drivers ping rarely, fast movers often | On-device logic to design, test, and trust | Fleet scale, where the write rate is a cost center |

---

## 🔢 Numbers that matter

- **~10M drivers × 1 ping / 5 s ≈ 2M location writes/second.** This number kills the naive design. Recite the arithmetic, not just the conclusion.
- **~$100k/day** is the DynamoDB estimate for absorbing that rate naively (~100-byte items). *"Technically possible"* isn't *"defensible."*
- **Match or fail in < 1 min; offer window 10 s.** So the loop gets at most ~5 silent drivers before the deadline. Rank candidates well. (Our arithmetic, not from source.)
- **100k requests from one location** at a peak event. This justifies the queue in front of matching, and the hot-zone discussion below.
- **Staleness ≈ speed × ping interval** (our arithmetic). A car at ~50 km/h (~14 m/s) moves ~70 m between 5-second pings, and ~140 m in 10 seconds. Against a 1 km search radius, either is noise. You need precision at pickup, not when choosing candidates, so slower pings cost less than you'd expect.
- **Geo index size**: 10M entries × ~100 B ≈ ~1 GB, which fits in one Redis node's memory. The write *rate* is what forces you to shard: 2M/s ÷ ~100k operations/s per node ≈ 20 nodes. (Rule of thumb, not from source.)

---

## 🏭 In production

**Hot zones are the real test.** The stadium empties, and tens of thousands of riders share one map cell with a few drivers. DDIA calls this **skew**. A *hot spot* is a shard with far more load than the others, and a *hot key* is a single key with extreme load <abbr title="[pp. 255–256]">[i]</abbr>. Hashing doesn't save you, because spreading keys evenly does nothing when the traffic itself aims at one key <abbr title="[p. 263]">[i]</abbr>. Several layers help:

- **Isolate or split the hot cell.** Give it dedicated capacity, or divide it into smaller cells across shards. That's the map version of key salting, and you pay by reading several shards <abbr title="[p. 264]">[i]</abbr>.
- **Queue the burst.** The queue in front of matching absorbs the arrivals, so riders wait longer instead of being dropped.
- **Separate regions.** Split services, queues, and stores by geography, so one city's meltdown doesn't slow another. You search two shards only when a pickup sits on a boundary.
- **Use price.** Ride-hailing platforms raise prices at these moments (*"surge"*), which lowers demand and attracts drivers. It's a product lever doing the job of load shedding. (Rule of thumb, not from source; don't claim to know any company's actual pricing.)

**GPS lies a little.** Signals bounce off glass towers, so raw pings put drivers inside buildings or rivers. Production systems snap each ping to the road network before using it, which is called *map matching*. The phone is part of the design too. Parked drivers can ping rarely and fast movers often, which cuts the firehose at its source. (Rule of thumb, not from source.)

**Watch the outcomes, not just the servers.** This system's health is a chain of matching results, so track these:

- time to match, as [percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles), against the 1-minute promise;
- how often the first offer is accepted, because every decline burns 10 of your 60 seconds;
- how often matchers compete for the same driver, because a rise means drivers are running short;
- how old positions are when a search uses them.

(These are operational rules of thumb, not from source.) The workflow problem is real enough that engineers at Uber built Cadence, a durable-execution engine, for uses like this one.

---

## 🪤 Pitfalls & interview traps

- **Quoting the fix without the numbers.** *"I'd use Redis GEO"* earns nothing by itself. Do the arithmetic first: 10M drivers / 5 s → 2M writes/s, against what a relational database can take. *Then* give the fix, and compare quadtrees with geohashes when asked.
- **Treating the driver lock as correctness.** The follow-up is predictable: *"your matcher pauses for 12 seconds while holding the lock. What happens?"* If your answer depends on the lock being exclusive, you've lost. Leases expire on schedule, and zombies wake without noticing <abbr title="[p. 374]">[i]</abbr>. Only a fencing token or a conditional write downstream keeps the invariant <abbr title="[pp. 375–376]">[i]</abbr>.
- **Forgetting to expire locations.** Without expiry, you match riders with drivers whose app died an hour ago. The store must enforce freshness. And know the detail: Redis can't expire one member of a GEO set, so you need a key per driver or a timestamp check.
- **Keeping the offer timer in memory.** It's rung 2 of the lock ladder in disguise. Any timeout that matters must be durable or expire by itself: a TTL, a delayed message, or a workflow timer <abbr title="[p. 188]">[i]</abbr>. Never keep it in the memory of a process that might die.
- **Trusting the client.** Accepting `fareEstimate`, or any price, identity, or timestamp, from the request body is a red flag. If the server can work it out, the server must.

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The lock is not the invariant.** A TTL lock is a *lease*, and DDIA's warning is unconditional: it isn't safe to assume that only one node holds a lease at a time <abbr title="[p. 377]">[i]</abbr>.

The Redis driver lock buys a clean experience for drivers. The guarantee that no driver is ever assigned twice must come from a fenced or conditional write at the system of record <abbr title="[pp. 375–376]">[i]</abbr>. Say both halves in the interview. If you say only the first, expect the question about the paused matcher.

</div>

---

## ✅ Check yourself

```quiz
{"prompt": "Your naive design writes every driver ping as an UPDATE to a Postgres drivers table. At 10M drivers pinging every 5 seconds, what breaks first, and why?", "options": ["Storage volume — location rows accumulate faster than disks grow", "Write throughput — ~2M updates/sec is orders of magnitude beyond a relational database, before query costs even start", "Read latency — riders' SELECTs block behind the writes", "Nothing, if you add a read replica for the proximity queries"], "answer": "Write throughput — ~2M updates/sec is orders of magnitude beyond a relational database, before query costs even start"}
```

```quiz
{"prompt": "Why does this design give each driver's location a short expiry (TTL)?", "options": ["To cap Redis memory usage as the fleet grows", "To force drivers to re-authenticate periodically", "So a driver whose app crashed or lost signal ages out of matching automatically — freshness enforced by the data's own lifecycle, with no health-check protocol", "To comply with location-data retention regulations"], "answer": "So a driver whose app crashed or lost signal ages out of matching automatically — freshness enforced by the data's own lifecycle, with no health-check protocol"}
```

```quiz
{"prompt": "A matcher acquires the Redis lock on driver A (TTL 10 s), then GC-pauses for 15 seconds. A second matcher locks A for a different ride. The first matcher resumes and tries to assign A. What actually prevents a double assignment?", "options": ["Redis rejects the zombie because it remembers the original lock holder", "Nothing — this design double-assigns drivers under GC pauses", "The TTL guarantees the lock stays valid while its holder is processing", "The conditional write on the ride row: the zombie's late update matches zero rows, so the lease's lie never reaches the system of record"], "answer": "The conditional write on the ride row: the zombie's late update matches zero rows, so the lease's lie never reaches the system of record"}
```

```quiz
{"prompt": "The matching workflow runs on a durable-execution engine and crashes right after driver A accepted but before the payment step. What happens on recovery?", "options": ["The workflow restarts from the beginning, re-offering the ride to driver A", "The framework replays the workflow, skipping logged steps and returning their recorded results, then continues from the payment step — which must be idempotent since it calls an external gateway", "The ride is lost, because workflow state lived in the crashed worker's memory", "The payment is exactly-once by the engine alone, with no requirements on the gateway"], "answer": "The framework replays the workflow, skipping logged steps and returning their recorded results, then continues from the payment step — which must be idempotent since it calls an external gateway"}
```

**Prose questions:**

1. *A stadium empties and 100k ride requests hit one geohash cell within minutes. Walk the failure from geo index to matcher to driver supply, naming one mitigation per layer.*

<details>
<summary>Answer</summary>

The cell is a textbook hot spot <abbr title="[pp. 255–256]">[i]</abbr>. Hashing can't help, because the traffic itself aims at one key <abbr title="[p. 263]">[i]</abbr>.

- **Index layer:** every search hits the same cell. Give it dedicated capacity, or split it into smaller cells across shards. Reads then have to gather results from several shards <abbr title="[p. 264]">[i]</abbr>.
- **Matching layer:** requests arrive faster than matchers can handle. The Kafka queue absorbs the burst, so requests wait instead of being dropped. Add matchers as the queue grows. Offsets are committed only after a match, so a crashed matcher loses nothing.
- **Supply layer:** no architecture conjures cars. Raising prices lowers demand and attracts drivers (rule of thumb, not from source).

An answer that covers the index, the service, and the marketplace is a systems answer. "Add more servers" isn't.

</details>

2. *Product asks you to halve location-write volume by pinging every 10 seconds instead of 5. What does it cost, and is there a better cut?*

<details>
<summary>Answer</summary>

Staleness ≈ speed × interval. At ~50 km/h, a driver moves ~70 m between 5-second pings, and ~140 m in 10 seconds (our arithmetic). Against a ~1 km search radius, 140 m barely changes which drivers you pick. You feel the damage elsewhere: precision at *pickup*, the quality of ETAs, and how long a vanished driver still looks available (one TTL, now twice as long).

The better cut is an adaptive interval, where the ping rate depends on movement. A parked driver pings rarely, and one on the highway every few seconds. Many drivers are slow or parked at any moment, so you can save as much or more, with almost no loss where it matters. The price is logic on the phone that you must design and trust.

Both fixes happen *on the client*, which is a reminder that the client is part of the system.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Uber — geospatial matching](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/07-case-studies/07-uber)
matches riders and drivers under contention, so two riders never grab the same driver. You see
the proximity search and the concurrency guard together. From
`_proof-of-concepts/07-case-studies/07-uber/`, run `./run`.

**Study real implementations.**

- [Uber H3](https://github.com/uber/h3) — the hexagonal geospatial index Uber built for exactly this:
  bucket the world into cells so *"drivers near me"* is a cell lookup, not a full scan.
- [PostGIS](https://github.com/postgis/postgis) — the alternative if you stay in SQL: spatial types
  and GiST indexes for `ST_DWithin` proximity queries.
- [Redis](https://github.com/redis/redis) — geospatial commands (`GEOADD`/`GEOSEARCH`) for the
  fast-moving, in-memory index of live driver positions.

---

## 📚 Sources


- DDIA2 ch. 9 pp. 366–369, 373–377 (locks, leases, process pauses, zombies & fencing).
- DDIA2 ch. 5 pp. 183, 187–189 (retries & idempotence, workflows & durable execution).
- DDIA2 ch. 7 pp. 255–256, 263–264 (skew, hot spots & key salting).
