---
title: "Design Ticketmaster"
summary: "The canonical contention interview: what a double-sold seat actually is in isolation-level terms, the hold ladder from row locks to Redis TTLs, why fencing exists, and why 10M people versus 50k seats is an admission-control problem, not an autoscaling one."
essential: true
---

# 🎟️ Design Ticketmaster

> **Prerequisites:** [Design a URL Shortener](/synapse/system-design-from-first-principles/case-studies/url-shortener), [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) | **You'll be able to:** name the exact isolation anomaly behind a double-sold seat and kill it at the cheapest level that works; run the hold ladder — row locks → status-plus-expiry → distributed lock with TTL — and defend a choice, including what happens when the lock holder GC-pauses mid-flight; explain why an on-sale spike is an admission-control problem and design the waiting room.

---

## 🤷 Why Bother?

*"Let's design Ticketmaster."* Think concerts, sports, theater. Users browse events, search, and buy tickets to specific seats.

[The URL shortener](/synapse/system-design-from-first-principles/case-studies/url-shortener) was the classic *read-scaling* exercise. This is the classic *contention* exercise. When tickets go on sale, millions of people arrive at once to fight over a fixed number of seats. Selling the same seat to two people is the one unforgivable failure.

We'll follow [the delivery framework](/synapse/system-design-from-first-principles/foundations/the-interview-at-10000-feet) as always: requirements → entities → API → high-level design → deep dives. Detours marked **Going deeper** go past the usual interview answer, into DDIA's names for isolation anomalies and its fencing machinery. They matter here, because this question is *decided* by whether you understand what a double sale actually is.

**Functional requirements:**

1. Users can view events: details, venue, performers, and a seat map with availability.
2. Users can search for events.
3. Users can book tickets.

*Out of scope:* viewing your own bookings, admin event creation, dynamic pricing. Say so out loud, because [scoping is a graded skill](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements).

**Non-functional requirements, and the tension inside them:**

1. **Two consistency needs:** *availability* for viewing and searching, *strong consistency* for booking. **No double booking.** Consistency is a choice you make per operation, not a switch for the whole database. Saying so early is a cheap way to show experience.
2. **Spikes:** survive a single popular event that draws **10 million users**.
3. **Search latency:** under 500 ms.
4. **Read-heavy:** roughly **100:1** reads to writes.

Then name the fact those numbers hide. A stadium holds about 50k seats. (Venue capacity is a rule of thumb, not a sourced figure.) Ten million users against 50k seats is **200 people for every seat**, so over 99% of the spike *cannot possibly buy anything*.

You are really designing two systems disguised as one: a read-mostly catalog for the 99%, and a small, fiercely contended transactional core for the rest. Keeping them apart is most of the design.

---

## 💡 Intuition first

Start with the simplest thing that works, and find the exact line where it double-sells.

**One Postgres.**

When an event is created, insert one **ticket row per physical seat**: `ticket(id, event_id, seat, price, status)`, where status is `available` or `sold`. (This per-seat model will quietly turn out to be the most important schema decision here.) To book, read the ticket row. If it's `available`, set it to `sold`, insert a booking, and charge the card.

Now send two shoppers at the same seat:

1. Request A reads the row: `available`.
2. Request B reads the row: `available`.
3. A writes `sold` and commits.
4. B writes `sold` and commits.

Two confirmation emails, one seat. Notice what did *not* go wrong. There was no dirty read and no dirty write. Both reads saw committed data, so read committed, the default isolation level in Postgres and most of its peers, has no objection. The defaults kept every promise they make.

The race lives in the gap between the *check* and the *write*. The second write overwrites the first. DDIA calls this a **lost update**, and naming it precisely is the difference between fixing it and waving at it.

Three more cracks follow, in descending severity:

**Pay, then lose.** Even if the purchase itself is atomic, a shopper spends five minutes typing payment details, *then* learns that someone faster took the seat. That's correct, and miserable. The fix is to **hold** a seat during checkout. But a hold is a lock with a timeout, and locks with timeouts are one of the most dangerous tools in distributed systems. That's deep dive #1.

**The on-sale wall.** At sale time, 10M users arrive in the same minute. The seat map is out of date the instant it appears, and people refreshing hammer the database. No amount of extra servers changes the fact that everyone wants the same 50k rows. That's deep dive #2.

**Search by table scan.** `WHERE name LIKE '%taylor%'` can't use an ordinary index. It scans the full table, nowhere near 500 ms on a large catalog. That's deep dive #3.

**Name the crack that *doesn't* open too**, because your instincts will report it anyway: write volume. Selling out a 50k-seat stadium takes 50k successful writes. Even spread over a one-hour sale, that's ~14 writes/second, which any single node handles easily. The hard part was never write *throughput*. It's that the writes all aim at the same rows. **Contention, not load.** Say those three words, and the interviewer knows you've seen this before.

---

## ⚙️ How it works

### 🧱 Core entities

Say these as a list. The detail belongs in the design, not here.

- **Event** — date, description, links to venue and performer.
- **Venue** — location, capacity, the seat map.
- **Performer** — the act; deliberately generic.
- **Ticket** — *one row per seat per event*: event ID, seat details, price, status.
- **Booking** — a user's purchase attempt: user, ticket IDs, price, status (`in_progress` → `confirmed`).
- **User.**

One [data-modeling](/synapse/system-design-from-first-principles/data-foundations/data-models) observation is worth saying aloud: **Ticket is the unit of contention.** Every seat that two people can fight over exists as a row you can lock and update *before* the fight starts. Hold that thought, because deep dive #1 rests on it.

### 🔌 The API

Use [REST with obvious verbs](/synapse/system-design-from-first-principles/foundations/api-design), one endpoint per requirement:

```
GET /events/{eventId}
→ event details + venue + performers + seat availability

GET /events/search?keyword=&location=&date=&type=
→ list of matching events

POST /bookings
{ "ticketIds": [...], "paymentDetails": {...} }
→ { "bookingId": "..." }
```

Flag a change now, and make it later. Once we fix pay-then-lose, booking will split into *reserve* (claim a hold) and *confirm* (payment completes it). Start simple, and evolve the design out loud. Don't list every Event field; it spends minutes you'll want back.

### 🗺️ High-level design

You need three services behind a gateway, and one database. Draw it, walk each requirement through it, then optimize.

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
client: "Client\nseat map · search · checkout" {class: client}
gw: "API gateway\nrouting · auth · rate limits" {class: edge}
event: "Event service\nstateless — view events" {class: svc}
search: "Search service" {class: svc}
booking: "Booking service" {class: svc}
db: "Events DB (Postgres)\nevents · venues · performers\ntickets · bookings" {class: data}
stripe: "Stripe\npayments" {class: edge}
client -> gw: "HTTPS"
gw -> event: "GET /events/{id}"
gw -> search: "GET /events/search"
gw -> booking: "POST /bookings"
event -> db: "read event · venue · performer"
search -> db: "query events (for now)"
booking -> db: "transactional ticket + booking writes"
booking <-> stripe: "charge · webhook"
```

- **View.** The event service assembles the event, venue, performer, and per-seat availability from the database.
- **Search.** The search service filters events by the request's parameters. It's a deliberate placeholder until deep dive #3.
- **Book.** The booking service runs a transaction. It checks that the ticket rows are available, marks them `sold`, inserts the booking, and handles payment.

This is the simple design from the last section, now with a real transaction. It covers every feature. It fixes the double sale *only at the instant of purchase*, and pay-then-lose remains. Say exactly that, then dive.

---

## 🤿 Deep dives

### 🪑 No double-booking: name the anomaly, then climb the ladder

Everything here follows from a question that candidates rarely answer precisely: *what kind of race is a double sale?*

**In our schema, it's a lost update.** Each seat has a ticket row in advance, so both buyers' transactions read **the same row** and write **the same row**.

**In a different schema, it would be worse.** Suppose we recorded bookings only as inserted rows, and checked availability by asking *"does any booking exist for seat 22A?"*

- Two transactions each see zero rows, and each insert one. They read the same data but write *different* rows, which is **write skew**.
- What they checked was the *absence* of rows, which makes it a **phantom**. You have nothing to lock, because you can't lock rows that don't exist yet.

DDIA's example of double-booking a meeting room has exactly this shape. Its way out is called **materializing conflicts**: create a row for each bookable thing in advance, so the phantom becomes an ordinary conflict on a single row you can lock.

The punchline: *our ticket-per-seat table is a materialized conflict, built into the data model.* DDIA treats the technique as a last resort, and this design makes it the foundation. That's why a system with terrifying traffic is the *easy* kind of contention at the data level. Every fight has an address.

**Now the ladder.** Each rung answers *"who may sell seat 22A?"* with different machinery.

**Rung 0: the atomic claim.** For the instant of purchase, one conditional write is enough:

```sql
UPDATE tickets SET status = 'sold'
WHERE id = :ticketId AND status = 'available';
```

This is a *conditional write* (compare-and-set). The database checks the `WHERE` against the row's latest committed state, even if this transaction's snapshot is older. So exactly one of two racing statements matches the row. The loser sees 0 affected rows, and that 0 *is* the rejection.

If the purchase takes several statements (check, update, insert booking), wrap them in a short transaction with an explicit lock, `SELECT ... FOR UPDATE`. The second transaction waits, sees `sold`, and gives up. Either way, you lock for milliseconds and the sale is correct.

Add a `UNIQUE` constraint on the ticket ID of confirmed bookings as a second safety net. DDIA notes that uniqueness constraints cleanly solve races to claim a unique thing. And no future code path can forget a constraint.

**Rung 1: the trap of stretching the lock across checkout.** To fix pay-then-lose, many candidates first propose holding that `FOR UPDATE` lock for the whole five-minute checkout. This is the *bad* solution to name and reject. Row locks are built to last as long as a statement, not as long as a person thinks. Held for minutes, they cause three problems:

- Each shopper ties up a database connection.
- Lock waits and deadlocks pile up behind popular seats. (In databases that use strict two-phase locking, readers get stuck too.)
- An abandoned hold has no natural timeout. A crash or a user who wanders off keeps the lock until something kills the connection.

Say "database locks are for milliseconds; holds need a *lease*," and climb.

**Rung 2: the hold as data, with a status and an expiry.** Make the hold a *fact in the row*, not a lock. Status becomes `available | reserved | booked`, plus a `reserved_until` timestamp.

- *To reserve,* run a short transaction. The seat is eligible if it's `available`, *or* if it's `reserved` and the reservation has expired. Set it to `reserved` with `now() + 10 minutes`.
- *To confirm,* check that the reservation is yours and hasn't expired.

The elegant part is that **expiry is data, not a job.** You can run a sweeper that flips stale `reserved` rows back, but it's just housekeeping. A late sweep changes nothing, because every transaction checks the timestamp for itself. (Some designs *depend* on the sweep, and tickets can't be claimed until it runs. That's strictly worse. You lose sales while the sweeper lags, and correctness depends on a scheduler.)

This rung has two costs. Availability checks filter on two fields, so you need a compound index. And the table lies a little, because some `reserved` rows have expired but haven't been swept.

**Rung 3: the hold as a lease, using a distributed lock with a TTL.** We choose this one, which moves holds out of the database. When a user picks a seat, the booking service writes `ticketId → userId` into **Redis with a 10-minute TTL** (time to live), using an atomic set-if-not-exists. The ticket table shrinks back to `available | sold`.

- *Complete the purchase:* confirm in the database, and drop the hold.
- *Walk away:* the TTL fires, and the seat frees itself. You need no sweeper, and no expired rows pile up.

It's like a restaurant holding your table for ten minutes. Show up, and it's yours. Don't, and they give it away without having to call you.

Why add new infrastructure? During a sale, people grab and abandon far more seats than they buy. That *churn* now lands in memory instead of on your transactional tables. The value also stores who holds the seat, so the confirm step can check that the right user is completing.

**Now the danger: the lease that lies.** A lock with a timeout is a **lease**, and DDIA warns that leases are a common source of serious bugs. Here's the classic failure:

1. Your booking server acquires the hold for 22A, then freezes. It could be a [garbage-collection pause or a virtual-machine migration](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time). Pauses of several seconds are realistic, and they can strike between any two instructions.
2. The TTL expires during the pause. Redis, correctly, gives the seat to someone else.
3. Your server resumes *with no idea that time has passed*, and continues a purchase it believes it still holds.

That server is a **zombie**: a former leaseholder acting on a lease it lost. You don't even need a pause. The zombie's write can simply be a delayed packet that arrives after the lease expires.

DDIA documents this as a real bug that corrupted data in HBase. Its general fix is the **fencing token**. The lock service hands out an increasing number with each grant, and every write carries the holder's number.

Storage rejects any write with a lower number than one it has already seen. So the zombie's token-33 write bounces off a store that has already processed token 34. The idea has many names: Chubby *sequencers*, Kafka *epochs*, Raft *terms*, ZooKeeper's `zxid`, etcd revisions.

**So is our design broken without a fencing token?** No, and explaining *why* is the senior moment of this interview. The final sale isn't *"whoever holds the Redis key wins."* It's the **rung-0 conditional write in Postgres**, which insists that the seat still be sellable, whatever any lease claims. DDIA explicitly allows this alternative: if storage supports conditional atomic writes, they can replace fencing tokens. The compare-and-set *is* the fence.

Say the layering out loud: **Redis is the experience; Postgres is the invariant.** Suppose you lose every hold, because Redis crashes or fails over to a replica that missed recent grants. Shoppers race, and some lose at the payment page. The experience gets worse, and you still get *zero* double sales. That beats a design that depends on a sweeper, where a dead sweeper makes tickets *look* unavailable. A visible race is better than invisible inventory.

```mermaid
sequenceDiagram
    autonumber
    participant U as Shopper
    participant B as Booking service
    participant R as Redis holds
    participant P as Postgres tickets and bookings
    participant S as Stripe
    U->>B: POST /bookings for seat 22A
    B->>R: SET hold 22A = user, if absent, TTL 10 min
    alt seat already held
        R-->>B: rejected — key exists
        B-->>U: 409 · seat is held, pick another
    else hold acquired
        R-->>B: OK
        B->>P: INSERT booking, status in_progress
        B-->>U: bookingId · proceed to payment
        alt purchase completed within the hold
            U->>S: submit payment, bookingId in metadata
            S-->>B: webhook · payment succeeded
            B->>P: UPDATE ticket SET sold WHERE id = 22A AND status = available · confirm booking
            P-->>B: 1 row updated — invariant intact
            B-->>U: booking confirmed
        else hold expired — abandoned, crashed, or GC-paused zombie
            R->>R: TTL fires · hold on 22A vanishes
            Note over R,P: seat claimable again — the DB row was never marked sold
            S-->>B: late webhook arrives after expiry
            B->>P: same conditional UPDATE, ticket already sold to the new holder
            P-->>B: 0 rows — conditional write fences the zombie · refund and apologize
        end
    end
```

One honest wrinkle remains. Suppose a zombie's late confirm arrives while the seat is still *unsold*, because the new holder is mid-checkout. The zombie can win the row, and the new holder loses at payment time. That's annoying, visible, and refundable. What can never happen is two `sold` transitions on one row, because the conditional write admits exactly one.

**Going deeper: why not just use SERIALIZABLE?** The tempting shortcut is *"set SERIALIZABLE, and all of this vanishes."* It's *true*. Serializable isolation prevents every anomaly in DDIA's chapter: dirty reads, read skew, phantoms, lost updates, write skew. That's its definition. Now look at the price. There are three ways to implement it:

- **Actual serial execution** needs short, in-memory transactions on a single shard.
- **Two-phase locking** makes readers and writers block each other. Under contention, you get frequent deadlocks, and [tail latencies](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles) fall apart exactly when the sale starts.
- **Serializable snapshot isolation** (Postgres's `SERIALIZABLE`) is *optimistic*. It runs without blocking and aborts at commit if there's a conflict. DDIA is explicit that optimistic control performs badly under high contention, because aborts and retries add load to a system that's already saturated.

A ticket sale *is* the high-contention worst case, and locking wins precisely when conflicts are likely. So the best answer is to run **read committed**, the default, and *place the locks by hand*. Put `FOR UPDATE` and conditional writes on exactly the rows where the fight is. The ticket-per-seat model gave those rows addresses. You pay for coordination only where contention lives.

Two honest notes to finish:

- *"Serializable"* on the label isn't always serializable. Oracle's version implements snapshot isolation, which still permits write skew.
- Weak-isolation races aren't academic. One bankrupted a Bitcoin exchange. An attacker, or ten million fans, can create enough concurrency to trigger them.

### 🚧 The on-sale spike: admission control, not autoscaling

**One event, 10M users, and the sale opens at 10:00:00.** Why doesn't *"autoscale the booking path"* answer it?

1. **The spike outruns the scaler.** Demand jumps all at once instead of climbing. The crowd arrives inside the first minute, but autoscalers react to metrics in minutes. By the time new capacity arrives, the damage is done. (This is reasoning, not a sourced figure.)
2. **More servers buy more contention, not more seats.** The stateless event service scales freely. But every extra booking server adds more transactions aimed at the *same ~50k ticket rows*. Locks make them queue, and optimistic schemes abort them. Either way, 200 servers fighting over one row don't sell it faster than 2.
3. **Even infinite capacity leaves the product broken.** The seat map is out of date before it finishes drawing. Two hundred people click the same green seat, and one hundred ninety-nine get an error. Beyond a certain ratio of demand to supply, the *experience* is the outage.

The answer has two tiers, and the second is the interesting one.

**Tier 1: keep the seat map honest by pushing, not polling.** For popular events, hold a **Server-Sent Events** (SSE) stream open for each seat map, and push seat changes as they happen. SSE sends messages one way, from server to client, which fits a feed of *"22A just went away."* It also ends the refresh storm.

It reaches its limit in the *"Taylor Swift case."* When seats sell in seconds, real-time updates faithfully deliver a depressing blur of disappearing green. It's technically flawless and useless to the person watching.

**Tier 2: the virtual waiting room, which controls who gets in.** For extreme events, stop the crowd *before* the seat map. It works like a bouncer at a full club: people come in as fast as the room can handle them.

- Arriving users enter a queue, with one WebSocket connection per waiting user.
- The system lets people through at a controlled rate, either on a timer or as bookings complete.
- It notifies each admitted user and records that they're eligible, so the booking path can enforce it.

This turns an uncontrollable stampede of 10M users into a steady flow that the contended core can sustain. There's a quieter win too. The seat map an *admitted* user sees is fresh enough to act on, because only a few thousand others are looking at it. Push each person's queue position and estimated wait over the socket, because a wait with no information turns demand into rage.

This second tier is where senior and staff candidates separate. The waiting room isn't harder technology than SSE everywhere. It comes from seeing that the *business* problem (*"sell 50k seats without riots"*) has a product-shaped solution, while the technical problem (*"draw 10M live seat maps"*) has none.

Two other lessons cover these ideas in general: [dealing with contention](/synapse/system-design-from-first-principles/patterns/dealing-with-contention) and [real-time delivery](/synapse/system-design-from-first-principles/building-blocks/realtime-delivery).

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
}
label: "Normal day — browse mode"
client: "Clients" {class: client}
gw: "API gateway" {class: edge}
event: "Event service" {class: svc}
cache: "Cache\neventId → details" {class: data}
db: "Events DB" {class: data}
booking: "Booking service" {class: svc}
client -> gw: "browse · book"
gw -> event: "views"
gw -> booking: "bookings (few)"
event -> cache: "read-through"
event -> db: "on miss" {style.stroke-dash: 3}
booking -> db: "short transactions"
```

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
label: "On-sale — waiting room engaged (admin-enabled)"
crowd: "10M clients" {class: client}
gw: "API gateway" {class: edge}
wr: "Virtual waiting room\nWebSocket queue · position updates" {class: async}
event: "Event service + SSE\nlive seat map for admitted users" {class: svc}
booking: "Booking service" {class: svc}
redis: "Redis holds\nticketId → userId · TTL 10 min" {class: data}
db: "Events DB\nconditional writes = invariant" {class: data}
crowd -> gw
gw -> wr: "everyone queues first"
wr -> event: "admit at a controlled rate"
event -> booking: "admitted users book"
booking -> redis: "1 · take hold"
booking -> db: "2 · confirm sale (conditional)"
wr -> crowd: "position · ETA pushes" {style.stroke-dash: 3}
```

### 🔎 Read scaling for browse and search

With 100 reads per write, the catalog carries the volume, not booking. It suits [scaling reads](/synapse/system-design-from-first-principles/patterns/scaling-reads) very well, because event details are written once and read millions of times.

**Browse: cache aggressively.** Event details, venue information, performer bios, and seat-map geometry are read constantly and almost never change.

- Use Redis or Memcached, keyed `eventId → event object`, and fill entries on a miss.
- Give static fields long TTLs, and invalidate them when an event actually changes.
- Scale the stateless event service behind the load balancer. The cache absorbs the identical queries that would otherwise hammer Postgres.

The one thing you must *not* cache lazily is seat availability. That's the real-time part that dive #2 just built. So static details come from the cache, and availability comes over SSE or from reads with a short TTL.

**Search: precompute or perish.** The placeholder service filters with `LIKE '%keyword%'`. The leading wildcard defeats B-tree [indexes](/synapse/system-design-from-first-principles/data-foundations/indexing), so every query scans the table. Climb another ladder:

1. **Indexes and disciplined queries.** Put B-trees on event name, date, and venue. Avoid `SELECT *`, and cap the number of results. This handles structured filters. It does nothing for a keyword in the middle of a name, which is what users actually type.
2. **Database full-text indexes.** Postgres and MySQL ship full-text features that index individual words. *"Taylor"* becomes fast without new infrastructure, at the price of index storage, slower writes, and awkward maintenance.
3. **A search engine: Elasticsearch.** An inverted index maps each term to the documents that contain it, like the index at the back of a book. A keyword lookup no longer scans anything. Fuzzy matching absorbs typos (*"Tayler Swift"*) that SQL can't reasonably handle.

Keep Elasticsearch in sync with **change data capture** from Postgres, which streams inserts, updates, and deletes into the index in near real time. The costs are plain: a second stateful cluster, a sync pipeline that can lag or break, and an index that trails the catalog slightly.

For repeated queries, add caching on top. You can store query → results in Redis with TTLs, use Elasticsearch's own caches, and even use a CDN for searches that aren't personalized. [The Search building block](/synapse/system-design-from-first-principles/building-blocks/search) covers how inverted indexes work inside. The interview needs the shape and the costs.

Here is the whole design as a **walkthrough**, in three boards rather than one picture: the system in
context, its containers, and the code level inside the decisive service. Click any box with a link badge to go
down a level. The ◀ ▶ ⌂ controls and the board menu take you back out.

```d2 boards name="c4-ticketmaster" root="System Context"
direction: right

classes: {
  client: { style: { fill: "#f3f4f6"; stroke: "#6b7280"; font-color: "#111827" } }
  data:   { style: { fill: "#ffedd5"; stroke: "#ea580c"; font-color: "#7c2d12" } }
  edge:   { style: { fill: "#dbeafe"; stroke: "#2563eb"; font-color: "#1e3a8a" } }
  external: { style: { fill: "#f8fafc"; stroke: "#94a3b8"; font-color: "#475569"; stroke-dash: 3 } }
  svc:    { style: { fill: "#dcfce7"; stroke: "#16a34a"; font-color: "#14532d" } }
}

fan: "Fan\n[Person]" {
  class: client
  shape: person
}

pay: "Payment provider\n[External System]" {
  class: external
}

sys: "Ticketing Platform\n[Software System]" {
  class: svc
  link: layers.container
}

fan -> sys: "HTTPS: browse, queue, book"

layers: {
  container: {
    direction: down

    fan: "Fan\n[Person]" {
      class: client
      shape: person
    }

    gate: "API gateway + waiting room\n[Gateway + queue]" {
      class: edge
    }

    browse: "Browse & search service\n[Python · FastAPI]" {
      class: svc
    }

    search: "Search index\n[Postgres FTS (POC) / Elasticsearch]" {
      class: data
      shape: cylinder
    }

    cache: "Event & seat-map cache\n[Redis]" {
      class: data
      shape: cylinder
    }

    booking: "Booking service\n[Python · FastAPI]" {
      class: svc
      link: _.layers.code
    }

    holds: "Seat-hold store\n[Redis]" {
      class: data
      shape: cylinder
    }

    orders: "Orders DB\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    pay: "Payment provider\n[External System]" {
      class: external
    }

    gate -> browse: "browse & search traffic"
    gate -> booking: "admitted checkout traffic"
    browse -> cache: "event pages, seat maps"
    browse -> search: "queries"
    booking -> holds: "acquire / release seat hold (TTL)"
    booking -> orders: "confirm booking (transactional write)"
    booking -> pay: "authorize & capture payment"
  }

  code: {
    direction: down

    booking: "Booking service\n[Python · FastAPI]" {
      class: svc

      seat_hold_service: "SeatHoldService" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/02-ticketmaster/domain/seat_hold_service.py"
      }
      booking_confirmer: "BookingConfirmer" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/02-ticketmaster/domain/booking_confirmer.py"
      }
      payment_client: "PaymentClient" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/02-ticketmaster/domain/payment_client.py"
      }
    }

    holds: "Seat-hold store\n[Redis]" {
      class: data
      shape: cylinder
    }

    orders: "Orders DB\n[PostgreSQL]" {
      class: data
      shape: cylinder
    }

    pay: "Payment provider\n[External System]" {
      class: external
    }

    booking.booking_confirmer -> booking.seat_hold_service: "verify hold before confirm"
    booking.booking_confirmer -> booking.payment_client: "capture on success"
    booking.seat_hold_service -> holds: "SET NX PX / DEL"
    booking.booking_confirmer -> orders: "BEGIN … COMMIT"
    booking.payment_client -> pay: "PSP API"
  }
}
```

### 🛠️ Hands-on: run this design

A **runnable implementation** lives at `_proof-of-concepts/07-case-studies/02-ticketmaster/` in the book's repository. It uses FastAPI, Postgres, and Redis through docker-compose. Its three classes (`SeatHoldService`, `BookingConfirmer`, `PaymentClient`) match the code board above one for one. It isolates the one thing this design exists to protect: no double booking.

```bash
cd _proof-of-concepts/07-case-studies/02-ticketmaster
./run            # frees ports 8320–8322, builds, starts, waits healthy
./run test       # smoke + the concurrency stampede
./run stop
```

`./run test` fires **25 concurrent confirms at a single seat**. It proves that the `SELECT … FOR UPDATE` path lets **exactly one** win (`double_sold_seats == 0`).

Then it repeats the stampede on a deliberately unsafe path, with `FOR UPDATE` removed, and sells the same seat ~20 times. That's the anomaly the row lock prevents, made concrete. The seat holds (`SET … NX PX`) slow the rush into checkout. The lock guarantees correctness.

---

## 🧱 Component reference

<details>
<summary>13 components — what each one owns, the invariant it protects, and where it breaks</summary>

### 👤 Fan
`Actor` · `Web / mobile client`

The **Fan** browses events, joins sales, and books seats. The most important fact about fans is that they arrive in crowds. When a popular event opens, ~10 million show up in the same minute for roughly 50k seats. That's 200 people per seat, so over 99% of them *cannot possibly buy anything*.

**Responsibilities**

- Browse event pages and search the catalog. This is the 100:1 read-heavy traffic that dominates the system.
- Join a sale: queue in the waiting room, watch a live seat map, pick a seat.
- Book: hold a seat, spend a few human minutes typing payment details, confirm.

That human thinking time is an input to the design, not a detail. A fan may hold a seat for up to ten minutes. So the design uses holds with a TTL, which release themselves when the fan wanders off, instead of a database lock that lasts through checkout.

**Where it breaks.** Not every *"fan"* is a fan. Bots join the queue under thousands of identities to resell tickets. So the entrance to the waiting room needs rate limits, verified-fan checks, and anomaly scoring. And when a real fan loses a race, fail *visibly and politely*. *"This seat is held, pick another"* beats a mystery error at the payment page.

### 🌐 Payment provider
`External system` · `External PSP (e.g. Stripe)`

This is an external **payment service provider** (PSP). The booking service authorizes and captures the card here during checkout. Confirmation comes back **asynchronously, as a webhook** (a call the provider makes to us), and webhooks can be delivered more than once.

**Responsibilities**

- Charge the card when the booking service asks.
- Deliver a payment-succeeded webhook that triggers the final confirm transaction.
- Honor **idempotency keys**. The PaymentClient sends one key per checkout attempt, so a retried capture does nothing instead of charging twice.

The PSP sits *outside* the correctness boundary on purpose. A successful payment doesn't sell the seat. The confirm transaction in Postgres does, and it checks again that the ticket row is still sellable. That order matters, because you don't control the PSP's timing. A webhook can arrive minutes late, after the ten-minute hold expired and the seat went to someone else.

**Where it breaks.** Exactly there. A late webhook for an expired hold reaches the conditional `UPDATE`, matches 0 rows, and fails cleanly. You refund and apologize, and never double-sell. The production sin to avoid is a webhook handler that sends email, increments something, or charges *outside* that guarded transaction. A repeated webhook then repeats those side effects, even though the sale itself stays correct.

### 🏢 Ticketing Platform
`System` · `Gateway + FastAPI services + Redis + PostgreSQL`

**Contention is the product**: many fans, one seat. One rule decides the whole design: *never sell a seat twice*. With 10M users for ~50k seats, over 99% of the crowd can't buy anything. So this is really **two systems disguised as one**, and keeping them apart is most of the architecture.

**Responsibilities**

- **The read-mostly catalog** (browse, search, cache) serves the 99% with event pages, seat maps, and keyword search. It favors availability, caches aggressively, and may be seconds out of date.
- **The contended transactional core** (booking, holds, orders) serves the few. It's strongly consistent, never double-books, and coordinates only on the rows where the fight is.
- **Admission control at the edge** (the waiting room) turns an uncontrollable stampede into a flow the core can sustain.

Notice what is *not* hard here: write volume. Selling out a stadium is ~50k successful writes, a trickle. The problem is that they all aim at the same rows. It's **contention, not load**. So you set consistency per endpoint: availability for viewing, strong consistency for booking.

**Where it grows.** Each half scales in its own way. The catalog scales out, with stateless services, a cache, and a search index. The core scales by *narrowing*: shorter transactions, holds moved to memory, and fewer people let in at once. Adding servers to the core only multiplies the transactions fighting over the same 50k rows.

### 🚪 API gateway + waiting room
`API gateway` · `Gateway + queue`

This is **admission control**. *"Autoscale the booking path"* fails for a ticket sale, for three reasons. The spike arrives faster than any autoscaler can react. More booking servers just add transactions aimed at the same ~50k rows. And even infinite capacity leaves the seat map a depressing blur. So this container doesn't absorb the crowd. It *meters* it.

**Responsibilities**

- Route ordinary traffic: browse and search requests to the browse service, admitted checkout traffic to the booking service.
- During a sale (an admin turns this on per event), place arriving fans in a **virtual waiting room**, with one connection per waiting user, and let them through at a controlled rate.
- Push queue position and estimated wait to those in line. A wait with no information turns demand into rage.
- Record who has been admitted, so the booking path can enforce that only they book.

There's a quiet win. The seat map an *admitted* user sees is fresh enough to act on, because only a few thousand others are looking at it. Drawing 10M live seat maps has no technical solution, and admission control is the product-shaped one.

**Where it breaks.** The queue attracts abuse. Bots join under thousands of identities, so entry needs rate limits, verification, and anomaly scoring. Holding millions of live connections is also a scaling problem in itself. The trade is deliberate: cheap connection state at the edge instead of contention in the core.

### ⚙️ Browse & search service
`Service` · `Python · FastAPI`

This is the storefront for the 99% who never buy. At ~100 reads per write, this path carries the volume, not booking. It's a friendly workload, because event details are written once and read millions of times.

**Responsibilities**

- Assemble event pages (event, venue, performers, seat map) from the **cache** first. On a miss, read the database and fill the cache.
- Answer keyword search through the **search index**. Never scan.
- Treat seat *availability* differently from static detail. Never cache it lazily: push it fresh over SSE, or read it with a short TTL. Venue geometry and bios can have long TTLs.

The service is deliberately stateless. Scale it out behind the gateway, and let the cache absorb millions of identical queries that would otherwise hammer Postgres. Its correctness bar is low by design. A browse page that's a few seconds old costs nothing, because the booking path checks everything that matters again.

**Where it breaks.** The *"Taylor Swift case."* When seats sell in seconds, even perfect real-time updates deliver a blur of disappearing green. Freshness alone can't fix 200 people per seat; that's the waiting room's job. Short of that, this service's failure mode is the refresh storm. Without the cache and push updates, 10M fans polling the seat map would flatten the database long before anyone booked.

### 🔎 Search index
`Search index` · `Postgres FTS (POC) / Elasticsearch`

This is an **inverted index** over events, venues, and dates. The naive alternative, `WHERE name LIKE '%taylor%'`, starts with a wildcard, which defeats a B-tree index. It becomes a full scan, nowhere near the 500 ms search budget on a large catalog.

**Responsibilities**

- Map each term to the documents that contain it, so a keyword lookup doesn't scan.
- Serve the queries users actually type: keywords in the middle of a name, plus filters on date, location, and type.
- (With Elasticsearch) absorb typos with fuzzy matching, so *"Tayler Swift"* still finds the show.

The technology is a ladder, so say which rung you're on. The demo uses **Postgres full-text search**, which indexes individual words with no new infrastructure, at the price of index storage and slower writes. At scale, a dedicated **Elasticsearch** cluster takes over, kept in sync by **change data capture** from Postgres. Repeated queries get caching on top: query → results in Redis, plus Elasticsearch's own caches.

**Where it breaks.** Elasticsearch buys speed with operational weight: a second stateful cluster, a sync pipeline that can lag or break, and **eventual consistency** between catalog and index. A newly created event may be unsearchable for a moment. That's acceptable, because search is on the availability side of this design. Nothing in the booking rule depends on it.

### ⚡ Event & seat-map cache
`Cache` · `Redis`

The **Event & seat-map cache** carries the volume of the 100:1 read traffic: event details, venue information, performer bios, and seat-map geometry. This data is written once and read millions of times, the friendliest workload a cache can get.

**Responsibilities**

- Serve event pages to the **browse service**, keyed `eventId → event object`. On a miss, read Postgres and fill the entry.
- Keep long TTLs on static fields, and invalidate them when an event actually changes.
- Absorb millions of identical queries during a sale, which would otherwise hit the same database the booking path needs healthy.

This cache is allowed to be **seconds out of date**. Outside checkout, a browse page that lags reality by a few seconds costs nothing. In exchange, those reads stay off Postgres.

**Where it breaks.** The one thing this cache must *not* serve lazily is **seat availability**. That belongs to the SSE push channel and, during extreme sales, behind the waiting room. Cache the seat map with a casual TTL, and you rebuild the failure that admission control exists to prevent: two hundred fans clicking a seat that sold seconds ago. Static details come from the cache. Availability is pushed, or read with a TTL that matches how fast seats actually move.

### ⚙️ Booking service
`Service` · `Python · FastAPI`

The **Booking service** is the critical section of the entire platform. It acquires a seat hold, takes payment, and confirms the order. Everything else in the design (waiting room, cache, search) exists to keep traffic *away* from it, so its short transactions stay short.

**Responsibilities**

- When a user picks a seat, acquire a **TTL hold** for it in Redis. If they walk away or their browser crashes, the hold expires by itself.
- Take payment through the PSP, with one idempotency key per checkout attempt.
- Confirm the order in a **row-locked Postgres transaction**. It verifies the hold again, marks the seats sold, and writes the order. This is the final word against double sales.

Three classes carry that sequence:

```mermaid
classDiagram
    class SeatHoldService {
        +acquire(seat, user, ttl) bool
        +release(seat, user)
        +holder(seat) str
    }
    class BookingConfirmer {
        -use_locking: bool
        +confirm(seat, user) Order
    }
    class PaymentClient {
        +capture(amount, idempotency_key) Receipt
    }
    BookingConfirmer --> SeatHoldService : verify hold before confirm
    BookingConfirmer --> PaymentClient : capture on success
```

Say the layering out loud: **Redis is the experience; Postgres is the invariant.** Holds make checkout humane. The locked, conditional confirm makes *"never sell a seat twice"* true even if every hold lies. (`BookingConfirmer` has a `use_locking` flag that lets you see the difference.) Each class matches a file in the runnable demo, under `_proof-of-concepts/07-case-studies/02-ticketmaster/domain/`.

**Where it breaks.** You can't fix it by scaling out. More instances just add transactions aimed at the same ~50k ticket rows. That's why admission control upstream answers the spike, not autoscaling here.

### 🧩 SeatHoldService
`Code` · `Python`

**SeatHoldService** manages the hold a user needs before checkout: one per seat, tied to one user, stored in Redis with a TTL.

**Responsibilities**

- `acquire(seat, user, ttl)`: one atomic set-if-not-exists with an expiry (`SET NX PX`). When two fans race for the same seat, exactly one wins. Redis runs commands one at a time, so there's no gap between checking and setting.
- `holder(seat)`: report who holds a seat, so the confirm step can check that the right user is completing.
- `release(seat, user)`: drop the hold on success or explicit abandonment. Otherwise, the TTL fires and the seat frees itself.

The class is small because the design put the hard guarantees elsewhere. It deliberately does **not** try to be a correct distributed lock, with fencing tokens or consensus. It doesn't need to. The hold is the *experience*: your seat won't vanish while you pay. The *invariant* belongs to `BookingConfirmer`'s row-locked transaction.

**The invariant it protects:** each seat has at most one live holder at any instant, and no hold outlives its TTL. So crashed or abandoned checkouts release their seats automatically, without a sweeper.

**Where it breaks.** The lease that lies. A garbage-collection pause can leave a caller acting on a hold that has already expired, and an async Redis failover can forget grants. Both only hurt the experience, because the conditional confirm downstream limits the damage. See `_proof-of-concepts/07-case-studies/02-ticketmaster/domain/seat_hold_service.py`.

### 🧩 BookingConfirmer
`Code` · `Python`

**BookingConfirmer** is the one place in the platform where *"never sell a seat twice"* is actually enforced.

**Responsibilities**

- `confirm(seat, user)`: open a short Postgres transaction and lock the seat row (`SELECT … FOR UPDATE`). Check that the caller still holds the seat, move it from `available` to `sold` *conditionally*, write the order row, and commit.
- Call `PaymentClient.capture` only for a confirm that can succeed. If the conditional write matches zero rows, treat that as a rejection: refund, don't retry.

The conditional write does the work of a fencing token. A zombie whose Redis hold expired during a pause can still arrive here. But once another buyer owns the row, its `UPDATE … WHERE status = 'available'` matches nothing. Storage that supports conditional atomic writes can replace fencing tokens, because the compare-and-set *is* the fence.

**The invariant it protects:** the row-locked transaction is the **final word**. Each seat row becomes `sold` exactly once, no matter what any hold, cache, or late webhook claims. Losing every hold in Redis produces races and apologies, never a double sale.

**Where it breaks.** Turn the lock off and watch. The class has a `use_locking` flag, so the demo can show the failure. Without the lock, two concurrent confirms both read `available`, and both sell the seat. The flag is there for teaching. In production, the lock isn't optional, and neither is keeping the transaction milliseconds short. See `_proof-of-concepts/07-case-studies/02-ticketmaster/domain/booking_confirmer.py`.

### 🧩 PaymentClient
`Code` · `Python`

**PaymentClient** is the booking service's boundary with the outside world. The payment provider sits across a network that times out, retries, and delivers webhooks late.

**Responsibilities**

- `capture(amount, idempotency_key)`: authorize and capture the charge, with **one idempotency key per checkout attempt**, so a retried request can never become a second charge.
- Be honest with the caller about uncertainty. A timeout means *unknown*, not *failed*, because the charge may have gone through. The webhook, not the immediate response, often holds the truth.

The idempotency key is the whole design of this class. You can't atomically *"charge the card and mark the seat sold,"* because the two live in different systems. What you *can* do is make the charge safe to repeat: same key, same attempt, at most one capture. `BookingConfirmer`'s conditional write then decides who gets the seat, whenever the payment confirmation arrives. If a webhook lands *after* the hold expired, the update matches zero rows. You refund and apologize, and never double-sell.

**The invariant it protects:** one checkout attempt produces **at most one capture**, however many times the request is retried or the webhook is delivered.

**Where it breaks.** In the scope of the key. Reuse a key across *different* attempts (new seat, new price), and you silently get the old result. Create a fresh key for each retry, and you silently charge twice. The demo stubs this class in `_proof-of-concepts/07-case-studies/02-ticketmaster/domain/payment_client.py`.

### ⚡ Seat-hold store
`Cache` · `Redis`

The **Seat-hold store** keeps one small fact per contested seat, `seat → holder`, with a TTL. That TTL is the whole reason it exists. A hold is a **lease**, not a lock, so it expires by itself. A shopper who wanders off, a browser that crashes, or a booking server that dies mid-checkout all free the seat automatically. You need no sweeper, no expired rows pile up, and correctness doesn't depend on a scheduler.

**Responsibilities**

- Grant a hold atomically, with set-if-not-exists and a ~10-minute TTL (`SET NX PX`). Two fans who click seat 22A in the same instant get exactly one winner.
- Store the holder's identity as the value, so the confirm step can check who is completing.
- Expire silently, or drop the key on explicit release after purchase.

Why not keep holds in Postgres rows? During a sale, people grab and abandon far more seats than they buy. That **churn** would land on the transactional tables, whose transactions must stay short. Here it lands in memory, and the ticket table shrinks back to `available | sold`.

**Where it breaks.** Leases lie. A paused server can resume believing it still holds an expired hold (the zombie), and a failover to an async replica can forget recent grants entirely. The design survives both. The final sale is the row-locked, conditional write in the orders DB, which insists that the seat still be sellable. Lose every hold, and some shoppers lose a race at the payment page: a worse experience, and **zero double sales**. Never let this store decide who owns a seat.

### 🗄️ Orders DB
`Relational database` · `PostgreSQL`

The **Orders DB** is the system of record, and the last word on the only rule that matters: each seat becomes `sold` once, ever. Everything upstream (waiting room, holds, payment) is choreography. This container decides.

**Responsibilities**

- Hold one ticket row per seat. This schema decision matters most. Creating a row per bookable seat in advance is a *materialized conflict*. It turns a phantom, where you'd guard on the absence of rows, into an ordinary conflict on a single row you can lock. Every fight has an address.
- Run the confirm as a short transaction with explicit locks: `SELECT … FOR UPDATE` on the seat rows, a conditional move from `available` to `sold`, and the order row in the same commit.
- Reject the loser. A racing confirm, or a zombie whose hold expired, matches zero rows, and that zero *is* the fence.

The isolation choice is deliberate: **read committed plus hand-placed locks**, not `SERIALIZABLE`. Postgres's serializable mode is optimistic, so it aborts and retries under contention, and a ticket sale is the worst case. Locking exactly the contended rows means you pay for coordination only where the fight is.

**Where it breaks.** Long transactions. The classic trap is stretching the row lock across a five-minute human checkout, which ties up connections, causes deadlocks, and leaves locks behind. Locks here last milliseconds; human thinking time lives in the hold store. Keep confirms short, and this container scales further than intuition suggests. ~50k rows per event is small. It's *hot*, not big.

</details>

## ⚖️ Trade-offs

This decision defines the interview: **how do you hold a seat?**

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Row lock held through checkout (interactive transaction) | Trivially correct; no new parts | Connections pinned minutes per shopper; deadlocks on hot seats; no lease timeout — crashes strand locks | Never at on-sale scale — name it to kill it ("bad") |
| Status + `reserved_until` expiry in the row | Correctness and holds in one database; expiry is data, sweeper optional | Two-field availability checks; expired-row clutter; hold churn lands on the DB | The mid-level pass bar ("good"); moderate contention |
| Redis lease w/ TTL **over conditional DB writes** | Hold churn served from memory; native expiry; two-state ticket table | New infrastructure; leases breed zombies — safe *only* because the DB conditional write is the fence | The pick used here; high-contention on-sales |
| `SERIALIZABLE` everywhere | Machine-checked correctness for every query, present and future | 2PL: blocking + deadlocks; SSI: abort storms under exactly this contention; per-DB meaning varies | Contention rare, correctness surface wide — not here |

**How do you survive the sale?**

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Autoscale + cache only | Simple; no product change | Contended rows still serialize; stale seat map; step-spike outruns scaler | Ordinary demand |
| SSE seat-map updates | Fresh map, no refresh storm | Connection fan-out; futile when the map empties in seconds | Popular events ("good") |
| Virtual waiting room | Admission control — drain at a sustainable rate; fresh map for the admitted | Queue infrastructure (WebSocket state at 10M scale); wait frustration — needs position/ETA feedback | Extreme demand, admin-enabled per event ("great") |

---

## 🔢 Numbers that matter

By the [estimation lesson's](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) test, every number ends in a decision:

| Estimate | Value | Decision it bought | Source |
| --- | --- | --- | --- |
| Spike population | 10M users, one event | Admission control (waiting room), not just autoscale | Non-functional requirement |
| Venue capacity | ~20k arena · ~50–100k stadium | The contended core is *small*; the crowd is not | Rule of thumb, not from source |
| Demand : supply | 10M vs ~50k ≈ 200:1 | >99% of the spike never buys — design for browsers, admit buyers slowly | Derived from the two rows above |
| Successful sale writes | 50k over a ~1h on-sale ≈ ~14/s | Write throughput was never the problem; **contention** is | Derived here |
| Read : write ratio | ~100:1 | Cache event details aggressively; scale the read path independently | Non-functional requirement |
| Search latency budget | < 500 ms | Precomputed search index (full-text / Elasticsearch), never `LIKE` scans | Non-functional requirement |
| Hold TTL | 10 minutes | Hold state is one small key per held seat — trivial for Redis *or* a row column; the choice is churn placement, not size | Design choice |

---

## 🏭 In production

Here's what operating this design looks like. Anything that goes beyond DDIA is marked as industry practice.

**Watch the invariant, not just the latency.** The one alert that can't wait is a double sale. Run a cheap SQL check regularly that no ticket has more than one confirmed booking, and raise an alarm on any hit. (That's industry practice.) DDIA supplies the justification. Weak-isolation races have done real financial damage, including bankrupting a Bitcoin exchange. An attacker can trigger them on purpose with bursts of concurrent requests, and ten million fans at 10:00:00 look much the same.

**Sweepers are housekeeping, but watch how far they lag.** With status plus expiry, the sweep keeps the data readable; it doesn't make it correct. The design survives a dead sweeper. Monitor its lag anyway, because unswept `reserved` rows mislead any dashboard that reads the table naively. With Redis holds, check the other direction: a hold that outlives its finished booking points to a leak.

**Webhooks retry, so confirms must be idempotent.** Payment confirmation arrives as a Stripe webhook, and webhooks can be delivered again. The confirm transaction is already safe to repeat. Its conditional update depends on the booking's current state, so a replay does nothing. That's how DDIA gets [exactly-once effects](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once) without distributed transactions. The production sin is a confirm handler that increments, sends email, or charges *outside* that guarded transaction.

**The queue attracts unfairness and abuse.** An admin turns the waiting room on for an event, and then the unglamorous war begins. Bots join under thousands of identities to resell tickets. The standard defenses are industry practice: rate limits per account and device at entry, CAPTCHAs or verified-fan checks, and anomaly scoring on how people join. Raise the problem rather than claiming to have solved it.

As in the last case study, this section describes how to operate *this* design. It's not a claim about how Ticketmaster runs its systems.

---

## 🪤 Pitfalls & interview traps

**"It's ACID, so double-booking can't happen."** The C in ACID is *your* invariant, and *your* transactions must uphold it. The default isolation level, read committed, permits the lost update outright. *"Postgres is ACID"* answers a different question. This answers the right one: *"at read committed, check-then-write can race, so I make the write conditional."*

**The five-minute `FOR UPDATE`.** Holding a transaction open across checkout is the classic mid-level stumble. The follow-ups write themselves:

- What happens to the connection pool at 50k concurrent shoppers?
- Who releases the lock when the app server dies?
- Why is a human's thinking time inside your lock?

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The Redis lock is not your correctness.** The tempting wrong summary of this design is "Redis prevents double-booking." It doesn't. A lease holder can pause past its TTL and resume as a zombie, or its write can arrive as a delayed packet after expiry. By then, Redis has already given the seat to someone else. Real systems have corrupted data exactly this way.

There are two safe versions:

- a **fencing token**: an increasing grant number, where storage rejects lower numbers;
- what this design uses: a **conditional write at the database**, which acts as a fence.

Say the layering out loud: *Redis is the experience, and the database write is the invariant.* "What if the lock holder pauses?" is exactly the follow-up this interview exists to ask.

</div>

**"SERIALIZABLE fixes it."** True, and the follow-up is *"at what cost, here?"* In a contended sale, SSI answers with a storm of aborts, and 2PL answers with deadlocks and collapsing tail latencies. The word is unreliable anyway: Oracle's SERIALIZABLE is snapshot isolation, which still permits write skew. The senior version names the anomaly and buys the *cheapest* mechanism that kills it, on the rows that need it. Save serializable isolation for systems where you can't list all the possible conflicts.

**Forgetting the 99%.** Spend forty minutes on the lock ladder and never scale browse or search, and you've designed a box office with no storefront. The read path is most of the traffic *and* the easy points: cache the catalog, push seat-map changes, precompute search.

**The leveling bar:**

- **Mid-level** candidates run the framework, produce the functional design, and reach at least status-plus-expiry with some prompting.
- **Senior** candidates move quickly through the breadth, then go deep without being asked: on double booking (a distributed lock or an equally strong design, *with its failure story*), on search, and on the popular-event experience.
- **Staff+** candidates show judgment and look ahead. The waiting room is the test, because it means recognizing when the winning solution is a product change. The interviewer should come away having learned something.

---

## ✅ Check yourself

```quiz
{"prompt": "A booking server acquires the Redis hold for seat 22A, then GC-pauses for 45 seconds. The TTL expires mid-pause; another user holds and buys the seat. The paused server resumes and proceeds to confirm its user's purchase. In this lesson's design, what prevents a double-sell?", "options": ["The final database UPDATE is conditional on the ticket still being sellable — the zombie's write matches 0 rows and fails", "Redis detects the server resumed and re-grants the original lock", "The API gateway deduplicates the two purchase requests", "Nothing — the seat is double-sold, which is why fencing tokens are mandatory in every design"], "answer": "The final database UPDATE is conditional on the ticket still being sellable — the zombie's write matches 0 rows and fails"}
```

```quiz
{"prompt": "Two transactions each read ticket row 22A (status 'available'), then each set it to 'sold' and insert their own booking. Both commit under read committed with no explicit locks. In DDIA's vocabulary, the race on the ticket row is a…", "options": ["Lost update — a read-modify-write cycle where the second write clobbers the first", "Dirty write — one transaction overwrote uncommitted data", "Write skew — the transactions updated disjoint objects", "Dirty read — a transaction read uncommitted data"], "answer": "Lost update — a read-modify-write cycle where the second write clobbers the first"}
```

```quiz
{"prompt": "An on-sale brings 10 million users for ~50,000 seats. Why doesn't 'autoscale the booking service' solve the problem on its own?", "options": ["The contention is on the seat rows themselves — added servers multiply transactions fighting over the same rows, and the step-shaped spike outruns the scaler anyway", "Booking services are stateful and therefore cannot be horizontally scaled", "Postgres can only execute one transaction at a time regardless of load", "Redis TTLs become unreliable above one million keys"], "answer": "The contention is on the seat rows themselves — added servers multiply transactions fighting over the same rows, and the step-shaped spike outruns the scaler anyway"}
```

```quiz
{"prompt": "You switch Postgres to SERIALIZABLE (SSI) instead of using explicit locks, then run a maximum-contention on-sale. What failure mode should you predict?", "options": ["An abort-and-retry storm — optimistic concurrency control degrades under high contention, and retries add load to an already saturated system", "Dirty reads leak uncommitted seat states to the seat map", "SSI silently downgrades to read uncommitted under load", "Deadlocks become impossible but writes are lost instead"], "answer": "An abort-and-retry storm — optimistic concurrency control degrades under high contention, and retries add load to an already saturated system"}
```

<details>
<summary><strong>Q:</strong> DDIA's canonical double-booking example — meeting rooms — requires either serializable isolation or "materializing conflicts" to fix. Why does plain <code>SELECT ... FOR UPDATE</code> work for Ticketmaster seats when it can't for meeting rooms?</summary>

**A:** Because of what exists to be locked.

**Meeting-room bookings are *inserted rows*.** The check is "no conflicting booking exists," a condition on the **absence** of rows. Two transactions both see zero conflicts, and both insert. That's write skew caused by a phantom, and `FOR UPDATE` has nothing to grab, because you can't lock rows that don't exist. DDIA's way out is to materialize the conflict: create a row in advance for every room and time slot, purely as something to lock.

**Ticketmaster's model does this *natively*.** Every seat of every event exists as a ticket row from the start. The check is on the **presence** of a specific row, so a row lock or conditional write settles the race.

It's the same family of anomalies with a different schema. "One row per bookable unit" is this design's quiet superpower.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Ticketmaster — no double-booking](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/07-case-studies/02-ticketmaster)
is a real Postgres and a 25-way concurrent stampede for one seat. Exactly one booking wins, and the rest
get a clean rejection. From `_proof-of-concepts/07-case-studies/02-ticketmaster/`, run `./run`.

**Study real implementations.**

- [PostgreSQL — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) —
  `SELECT … FOR UPDATE` and `SKIP LOCKED`, the exact primitives that make the seat-hold critical
  section correct under contention.
- [Redis](https://github.com/redis/redis) — where a short-lived *hold* (a key with a TTL) usually
  lives, so an abandoned checkout releases the seat automatically.
- [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
  — the caveats if you reach for a distributed lock instead of the database's own row lock.

---

## 📚 Sources

- `DDIA2 ch. 8 pp. 288–335 (isolation anomalies, locks, serializability)` — retry duplicates and idempotence (pp. 288, 334); exploitable weak-isolation bugs, the bankrupted exchange (p. 289); read committed as default, row locks vs dirty writes (pp. 290–292); lost updates, atomic/conditional writes, `FOR UPDATE`, MVCC's WHERE-clause visibility exception (pp. 299–302); write skew degenerating to lost update on the same object (pp. 303–304); double-booking, uniqueness constraints, phantoms, materializing conflicts (pp. 305–308); the three serializability implementations, 2PL blocking/deadlock/tail costs, SSI aborts, optimistic-vs-pessimistic under contention (pp. 308–318); Oracle's *"serializable"* = snapshot isolation (p. 281); the anomaly-by-level table (p. 335).
- `DDIA2 ch. 9 pp. 366–377 (locks/leases/fencing)` — leases and their misuse (pp. 366–367, 373); process pauses as a realistic hazard (pp. 367–369); the HBase split-brain bug and delayed-write variant (pp. 373–374); zombies and STONITH's inadequacy (pp. 374–375); fencing tokens and their aliases — Chubby sequencers, Kafka epochs, Raft terms, ZooKeeper zxid, etcd revisions (pp. 375–376); conditional/CAS writes as an accepted fencing alternative (p. 376).
- Derived here, flagged inline: 200:1 demand-to-supply; ~14 sale-writes/second. Rules of thumb, flagged inline: venue capacities; autoscaler reaction lag; bot-defense shapes; the oversell-invariant monitor.
