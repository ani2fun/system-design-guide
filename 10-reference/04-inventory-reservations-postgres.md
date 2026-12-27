---
title: "Inventory Reservations at Scale in PostgreSQL"
summary: "A worked port of Shopify's row-per-unit reservation design to PostgreSQL — SKIP LOCKED, a bounded pool, advisory-lock replenishment, and the bloat and connection-hold hazards that decide whether it survives production."
essential: false
---

# 🎟️ Inventory Reservations at Scale in PostgreSQL

> **Prerequisites:** [Dealing with Contention](/synapse/system-design-from-first-principles/patterns/dealing-with-contention), [Transactions & Isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation) | **You'll be able to:** explain why a hold that lives in a different system from the ledger can never be made atomic, size and operate a row-per-unit reservation pool with `SKIP LOCKED`, and name the two PostgreSQL-specific failure modes (dead-tuple bloat, connection hold time) that will bite you before locks ever do.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **What this is.** This is a worked example to look things up in, not one of the main lessons. The problem and the four main decisions come from Shopify's post about scaling inventory reservations [web: shopify.engineering/scaling-inventory-reservations].

Shopify runs on **MySQL/InnoDB**, and some of those decisions make sense only there. The PostgreSQL schema, functions, and operating advice are this book's own work. **We ran every SQL block on this page on PostgreSQL 17**, including a race between 64 clients (see *Verify it yourself*).

</div>

---

## 🤷 Why Bother?

Checkout has a race. Seconds pass between *"the buyer clicks pay"* and *"the payment goes through."* In that time, someone else can try to buy the same last item. You can get it wrong in two ways:

- You **oversell**. You have to cancel an order, apologize, and pay for the support call.
- You **undersell**. You tell a buyer that it's gone when it isn't.

The fix is a **reservation**, a short hold that you place when payment starts. If the payment succeeds, the hold becomes a permanent sale. If it fails or takes too long, you release the hold. It's like a shop assistant who puts the last coat behind the counter while you find your wallet.

Shopify kept its holds in Redis, with one key per item: `DECR` to reserve, and `INCR` to release. Redis handled the traffic without trouble. The problem was the structure. **The hold lived in a different system from the inventory ledger** (the record of what you really own), so the final step could never be one atomic operation. (There were two smaller reasons. The Redis model didn't know about multiple locations, and a separate cluster is one more thing to run.)

```d2
direction: right

title: "Broken: the holds and the ledger live in separate systems" {
  shape: text
  near: top-center
  style.font-size: 26
  style.bold: true
}

checkout: "Checkout Service" {
  shape: rectangle
  style.fill: "#e8eef7"; style.stroke: "#4a6fa5"; style.stroke-width: 2
}

redis: "Redis — the holds\n\nitem:42:available = 7\nDECR to reserve · INCR to release" {
  shape: cylinder
  style.fill: "#fdecea"; style.stroke: "#c0392b"; style.stroke-width: 2
}

mysql: "MySQL — the ledger\n\ninventory_levels\nthe source of truth" {
  shape: cylinder
  style.fill: "#fdecea"; style.stroke: "#c0392b"; style.stroke-width: 2
}

checkout -> redis: "1. DECR — place the hold" {style.stroke: "#4a6fa5"; style.stroke-width: 2}
checkout -> mysql: "2. UPDATE ledger — claim it\n(seconds later, once payment settles)" {style.stroke: "#4a6fa5"; style.stroke-width: 2}
checkout -> redis: "3. release the hold" {style.stroke-dash: 3; style.stroke: "#c0392b"; style.stroke-width: 2}

note: "No transaction spans this boundary.\n\nSteps 2 and 3 are two independent operations against two systems.\nA crash between them leaves the two stores permanently disagreeing —\nand no retry can fix it, because neither store knows what the other did." {
  shape: text
  near: bottom-center
}
```

**No order of those two writes saves you.** Both cases below show the *same* crash at the *same* moment. Only the order of the earlier writes differs.

```d2
shape: sequence_diagram

buyer: Buyer
app: "Checkout Service" {style.fill: "#e8eef7"; style.stroke: "#4a6fa5"}
redis: "Redis (holds)" {style.fill: "#fdecea"; style.stroke: "#c0392b"}
db: "MySQL (ledger)" {style.fill: "#fdecea"; style.stroke: "#c0392b"}

buyer -> app: "Complete purchase"
app -> redis: "DECR item:42"
redis -> app: "ok — hold placed"
app -> app: "process payment (seconds)"

order_a: "Ordering A — deduct the ledger first" {
  app -> db: "UPDATE ledger SET available = available - 1"
  db -> app: "committed"
  app -> app: "CRASH" {style.stroke: "#c0392b"; style.bold: true}
  app."UNDERSELL: the ledger is deducted but the Redis hold\nis never released, so those units stay invisible until\nthe TTL expires — or forever, if there is no TTL."
}

order_b: "Ordering B — release the hold first" {
  app -> redis: "INCR item:42 — release the hold"
  redis -> app: "ok"
  app -> app: "CRASH" {style.stroke: "#c0392b"; style.bold: true}
  app."OVERSELL: the hold is gone so another buyer can take\nthe same unit, but the ledger was never decremented.\nTwo orders, one unit."
}

verdict: "There is no safe ordering" {
  app -> app: "The bug is the boundary, not the sequence." {style.stroke: "#c0392b"; style.stroke-width: 2}
}
```

Put the holds in the same database as the ledger, and reserving and claiming become ordinary ACID transactions. The whole class of bugs disappears. That raises an obvious question: why didn't everyone always do that?

---

## 💡 Intuition first — why the obvious schema doesn't scale

The obvious schema has one row per item, with a quantity column:

```sql
UPDATE inventory SET available = available - 3
WHERE item_id = 42 AND available >= 3;
```

This is **correct**. It's also a **strict single-file line**. Every reservation for item 42 waits for the lock on one row. So that item can handle at most `1 / lock_hold_time` reservations per second.

That's a few thousand at best, and far fewer if the transaction does anything else while it holds the lock. During a flash sale, that limit is your whole system.

The way out is **one row per unit that you can sell, instead of one row per item.** Ten units in stock means ten rows. To reserve three, you claim three rows. With `SELECT … FOR UPDATE SKIP LOCKED`, transactions that run at the same time each grab *different* rows, and never wait for each other. One row per item is a store with a single checkout. One row per unit is a pile of numbered tickets, where everyone takes whichever one is free.

```d2
direction: right

bad: "Doesn't scale — one row per item" {
  style.fill: "#fdecea"; style.stroke: "#c0392b"; style.stroke-width: 2
  direction: right

  w1: "worker 1" {shape: circle; style.fill: "#ffffff"}
  w2: "worker 2" {shape: circle; style.fill: "#ffffff"}
  w3: "worker 3" {shape: circle; style.fill: "#ffffff"}
  w4: "worker 4" {shape: circle; style.fill: "#ffffff"}

  row: "item_id = 42\navailable = 7\n\nONE ROW LOCK" {
    shape: rectangle
    style.fill: "#c0392b"; style.stroke: "#7b241c"; style.stroke-width: 2
    style.font-color: "#ffffff"; style.bold: true
  }

  w1 -> row: "holds the lock" {style.stroke: "#27803a"; style.stroke-width: 3}
  w2 -> row: WAIT {style.stroke: "#c0392b"; style.stroke-dash: 3}
  w3 -> row: WAIT {style.stroke: "#c0392b"; style.stroke-dash: 3}
  w4 -> row: WAIT {style.stroke: "#c0392b"; style.stroke-dash: 3}

  cap: "Ceiling ≈ 1 / lock_hold_time for the whole item.\nAdding workers adds queueing, not throughput." {shape: text}
}

good: "Scales — one row per unit + SKIP LOCKED" {
  style.fill: "#eaf5ea"; style.stroke: "#27803a"; style.stroke-width: 2
  direction: right

  w1: "worker 1" {shape: circle; style.fill: "#ffffff"}
  w2: "worker 2" {shape: circle; style.fill: "#ffffff"}
  w3: "worker 3" {shape: circle; style.fill: "#ffffff"}
  w4: "worker 4" {shape: circle; style.fill: "#ffffff"}

  pool: "bounded pool — cap 1,000 rows" {
    style.fill: "#ffffff"; style.stroke: "#27803a"
    u1: "unit 1" {style.fill: "#d4efd8"; style.stroke: "#27803a"}
    u2: "unit 2" {style.fill: "#d4efd8"; style.stroke: "#27803a"}
    u3: "unit 3" {style.fill: "#d4efd8"; style.stroke: "#27803a"}
    u4: "unit 4" {style.fill: "#d4efd8"; style.stroke: "#27803a"}
    more: "…" {style.fill: "#f4f6f6"; style.stroke-dash: 3}
  }

  w1 -> pool.u1: "locks unit 1" {style.stroke: "#27803a"; style.stroke-width: 2}
  w2 -> pool.u2: "skips 1, locks 2" {style.stroke: "#27803a"; style.stroke-width: 2}
  w3 -> pool.u3: "skips 1-2, locks 3" {style.stroke: "#27803a"; style.stroke-width: 2}
  w4 -> pool.u4: "skips 1-3, locks 4" {style.stroke: "#27803a"; style.stroke-width: 2}

  cap: "Nobody waits. Contention drops from one writer per ITEM\nto one writer per UNIT, so throughput scales with pool size." {shape: text}
}
```

### The bounded pool

You can't simply create a row for everything. With 50,000 units in each of 10 locations, you'd have 500,000 rows, and the `SKIP LOCKED` scan gets slower as it walks past locked ones.

So Shopify limits the pool to **1,000 rows per item and location**, and refills it from the ledger. They chose that size from their busiest flash sales. It's big enough to absorb a burst, and small enough to keep the scan fast [web: shopify.engineering]. **The pool is a buffer, not a copy of your stock.** Think of the shelf in a store, and the warehouse behind it.

If the pool runs empty in the middle of a sale, the reservation refills it on the spot, under a lock. One transaction does the refill, and the others wait, instead of all rushing in.

---

## 🔀 How it works — porting the design to PostgreSQL

Shopify made four technical decisions. Two exist only because of InnoDB. One carries over unchanged. One carries over too, but PostgreSQL has a better tool for it. Knowing which is which is most of the value here.

| Shopify's decision | Why InnoDB needed it | PostgreSQL equivalent |
|---|---|---|
| Composite PK `(shop_id, inventory_item_id, inventory_group_id, id)` to take 1 lock per row instead of 2 | InnoDB tables are **index-organized**. With a plain auto-increment PK, a lookup filtered by other columns locks the secondary-index record *and* the clustered record. Folding the filter columns into the PK collapses that to one lock. | **Not needed.** PostgreSQL uses heap tables; indexes carry no locks. A row lock is a mark on the heap tuple, taken once regardless of access path. Still use a composite key — but for *scan locality*, not lock count. |
| `READ COMMITTED` to escape gap locks | InnoDB's default `REPEATABLE READ` takes gap locks, including on the supremum pseudo-record — which blocked replenishment `INSERT`s and deadlocked. | **Free.** `READ COMMITTED` is already PostgreSQL's default, and PostgreSQL takes **no gap locks at all** below `SERIALIZABLE`. The problem does not exist. |
| Consistent lock ordering across reserve/claim | Two tables touched in different orders → circular wait → deadlock. | **Applies identically.** PostgreSQL deadlocks the same way, detects it after `deadlock_timeout` (1s default), and kills a victim. Same fix: fix the order. |
| `UNION ALL` batching for multi-line carts | Fewer round trips, better latency under load. | Applies, but PostgreSQL has a **better idiom**: `LATERAL` over `unnest()` of parameter arrays. One statement, any cart size, no SQL string building. |

PostgreSQL also adds one danger that InnoDB doesn't have in this form:

| New in PostgreSQL | Why it matters |
|---|---|
| **Dead-tuple bloat is the primary operational risk** | This design churns rows at enormous rates — every reservation deletes rows and inserts rows. PostgreSQL's MVCC leaves a dead tuple behind on every `DELETE` and `UPDATE`. Untuned autovacuum means the `SKIP LOCKED` scan walks growing piles of dead tuples, and latency degrades on a timescale of hours. **This is the thing that will bite you** (see *bloat*, below). |

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **A note on names.** Shopify calls its third key column `inventory_group_id`. This page calls it `location_id`, because *"the same item in a different warehouse"* is the case that makes the key easy to understand.

</div>

---

## 🗄️ Schema

Here's where we're going: the same three jobs, now as three tables inside one database transaction.

```d2
direction: right

title: "Working: one database, one transaction" {
  shape: text
  near: top-center
  style.font-size: 26
  style.bold: true
}

checkout: "Checkout Service" {
  shape: rectangle
  style.fill: "#e8eef7"; style.stroke: "#4a6fa5"; style.stroke-width: 2
}

pg: PostgreSQL {
  style.fill: "#eaf5ea"; style.stroke: "#27803a"; style.stroke-width: 3

  units: "reservation_units\n\nbounded pool — one row per unit,\nclaimed with FOR UPDATE SKIP LOCKED" {
    style.fill: "#ffffff"; style.stroke: "#27803a"
  }
  holds: "reserved_quantities\n\nactive holds, each with expires_at" {
    style.fill: "#ffffff"; style.stroke: "#27803a"
  }
  ledger: "inventory_levels\n\nthe source of truth" {
    style.fill: "#ffffff"; style.stroke: "#27803a"
  }

  units -> holds: reserve {style.stroke: "#27803a"; style.stroke-width: 2}
  holds -> ledger: claim {style.stroke: "#27803a"; style.stroke-width: 2}
  holds -> units: "release / expire" {style.stroke-dash: 3; style.stroke: "#7f8c8d"}
  ledger -> units: replenish {style.stroke-dash: 3; style.stroke: "#27803a"}
}

checkout -> pg: "BEGIN … COMMIT" {style.stroke: "#27803a"; style.stroke-width: 3}

note: "The boundary is gone.\n\nEvery state transition is a local write inside one ACID transaction.\nA crash rolls the whole thing back, so there is no intermediate state\nfor two stores to disagree about — the Redis failure modes above are\nnot mitigated, they are unrepresentable." {
  shape: text
  near: bottom-center
}
```

```sql
-- The sequence must exist before the table that defaults to it.
CREATE SEQUENCE reservation_units_id_seq AS bigint CACHE 100;

-- The bounded pool of available units.
-- One row = one sellable unit, capped per (shop, item, location).
CREATE TABLE reservation_units (
    shop_id           bigint      NOT NULL,
    inventory_item_id bigint      NOT NULL,
    location_id       bigint      NOT NULL,
    id                bigint      NOT NULL DEFAULT nextval('reservation_units_id_seq'),
    created_at        timestamptz NOT NULL DEFAULT clock_timestamp(),
    PRIMARY KEY (shop_id, inventory_item_id, location_id, id)
) PARTITION BY HASH (shop_id);

-- Create partitions up front; 16-64 is a reasonable starting point.
-- Storage and autovacuum parameters MUST be set here, on the leaf
-- partitions -- a partitioned parent has no storage, and
-- ALTER TABLE reservation_units SET (fillfactor = ...) is a hard error:
--   ERROR: cannot specify storage parameters for a partitioned table
DO $$
BEGIN
  FOR i IN 0..15 LOOP
    EXECUTE format(
      'CREATE TABLE reservation_units_p%s PARTITION OF reservation_units
         FOR VALUES WITH (MODULUS 16, REMAINDER %s)
         WITH (fillfactor = 70,
               autovacuum_vacuum_scale_factor  = 0.0,
               autovacuum_vacuum_threshold     = 1000,
               autovacuum_analyze_scale_factor = 0.0,
               autovacuum_analyze_threshold    = 5000,
               autovacuum_vacuum_cost_delay    = 0,
               autovacuum_vacuum_cost_limit    = 10000)', i, i);
  END LOOP;
END $$;
```

**The primary key.** The order of the columns matters, but not for MySQL's reason. With `(shop_id, inventory_item_id, location_id, id)`, all units of one item in one location sit **next to each other in the index**, so the reserve query touches only a few pages. In InnoDB, the key also decides where the rows are stored. In PostgreSQL, the rows themselves have no order, which is why controlling bloat matters more here.

**The sequence.** `bigserial` would work too. An explicit sequence with `CACHE 100` reduces the competition for the sequence itself when you insert a lot. It leaves gaps in the IDs, and that's fine, because the IDs mean nothing.

```sql
-- Active holds. This is what "reserved" means to the rest of the system.
CREATE TABLE reserved_quantities (
    id                bigserial   PRIMARY KEY,
    shop_id           bigint      NOT NULL,
    inventory_item_id bigint      NOT NULL,
    location_id       bigint      NOT NULL,
    checkout_id       uuid        NOT NULL,
    quantity          integer     NOT NULL CHECK (quantity > 0),
    expires_at        timestamptz NOT NULL,
    created_at        timestamptz NOT NULL DEFAULT clock_timestamp(),

    -- Idempotency: a retried reserve for the same checkout+item is a no-op,
    -- not a second hold. Non-negotiable; clients WILL retry on timeout.
    UNIQUE (checkout_id, inventory_item_id, location_id)
);

-- Drives the expiry sweeper.
CREATE INDEX idx_reserved_expiry ON reserved_quantities (expires_at);

-- Replenishment sums outstanding holds for one (shop, item, location).
CREATE INDEX idx_reserved_scope
    ON reserved_quantities (shop_id, inventory_item_id, location_id);

-- The source of truth. Reservations never write here; only claims do.
CREATE TABLE inventory_levels (
    shop_id           bigint  NOT NULL,
    inventory_item_id bigint  NOT NULL,
    location_id       bigint  NOT NULL,
    available         integer NOT NULL CHECK (available >= 0),
    PRIMARY KEY (shop_id, inventory_item_id, location_id)
);
```

**Why `clock_timestamp()` and not `now()`?** `now()` returns the time when the transaction started, so every row in it gets the same value. When you investigate how fast rows come and go, you want the real time. It's a small thing, but you'll be glad of it at 3 a.m.

---

## ⚙️ Reserve

### The core query

```sql
CREATE FUNCTION take_units(
    p_shop_id bigint, p_item_id bigint, p_location_id bigint, p_quantity integer
) RETURNS integer LANGUAGE sql AS $$
    WITH picked AS (
        SELECT shop_id, inventory_item_id, location_id, id
        FROM reservation_units
        WHERE shop_id           = p_shop_id
          AND inventory_item_id = p_item_id
          AND location_id       = p_location_id
        ORDER BY id
        LIMIT p_quantity
        FOR UPDATE SKIP LOCKED
    ),
    consumed AS (
        DELETE FROM reservation_units u
        USING picked p
        WHERE (u.shop_id, u.inventory_item_id, u.location_id, u.id)
            = (p.shop_id, p.inventory_item_id, p.location_id, p.id)
        RETURNING u.id
    )
    SELECT count(*)::integer FROM consumed;
$$;

-- The inverse: hand units back to the pool.
CREATE FUNCTION return_units(
    p_shop_id bigint, p_item_id bigint, p_location_id bigint, p_count integer
) RETURNS void LANGUAGE sql AS $$
    INSERT INTO reservation_units (shop_id, inventory_item_id, location_id)
    SELECT p_shop_id, p_item_id, p_location_id FROM generate_series(1, p_count);
$$;
```

Four details matter, and two are easy to get wrong:

1. **`FOR UPDATE SKIP LOCKED` goes after `LIMIT`.** The syntax requires it. The database reads rows, skips the ones that others have locked, and stops when it has enough.
2. **Without `SKIP LOCKED`, the design is pointless.** With a plain `FOR UPDATE`, everyone waits for the same first row. You'd have the single-row bottleneck again, with extra steps.
3. **You may get fewer rows than you asked for.** That's the point of skipping, and it's why the count check below is mandatory.
4. **The order isn't guaranteed.** `ORDER BY id` pushes toward first in, first out. But another transaction may hold row 1 while you take row 2. That's fine for identical units, and wrong for anything that needs a strict order.

### All-or-nothing, with inline replenishment

Never keep a partial reservation. If a buyer wants 3 units and you hold 2, a *"yes"* is a promise that you can't keep. So this function either gets everything, or gives everything back.

```sql
CREATE FUNCTION reserve_units(
    p_shop_id     bigint,
    p_item_id     bigint,
    p_location_id bigint,
    p_quantity    integer,
    p_checkout_id uuid,
    p_ttl         interval DEFAULT '15 minutes'
) RETURNS boolean
LANGUAGE plpgsql
AS $$
DECLARE
    v_taken integer;
BEGIN
    -- Idempotency short-circuit: this checkout already holds these units.
    PERFORM 1 FROM reserved_quantities
     WHERE checkout_id       = p_checkout_id
       AND inventory_item_id = p_item_id
       AND location_id       = p_location_id;
    IF FOUND THEN
        RETURN true;
    END IF;

    v_taken := take_units(p_shop_id, p_item_id, p_location_id, p_quantity);

    -- Pool ran dry. Refill inline and retry once.
    IF v_taken < p_quantity THEN
        -- Put back what we grabbed so replenishment sees a clean count.
        PERFORM return_units(p_shop_id, p_item_id, p_location_id, v_taken);
        PERFORM replenish_pool(p_shop_id, p_item_id, p_location_id);

        v_taken := take_units(p_shop_id, p_item_id, p_location_id, p_quantity);
        IF v_taken < p_quantity THEN
            PERFORM return_units(p_shop_id, p_item_id, p_location_id, v_taken);
            RETURN false;   -- genuinely out of stock
        END IF;
    END IF;

    INSERT INTO reserved_quantities
        (shop_id, inventory_item_id, location_id, checkout_id, quantity, expires_at)
    VALUES
        (p_shop_id, p_item_id, p_location_id, p_checkout_id, p_quantity,
         clock_timestamp() + p_ttl)
    -- The short-circuit above is a fast path, not the guarantee. Two
    -- concurrent retries of the same checkout can both miss it; the
    -- unique constraint is what actually makes this idempotent.
    ON CONFLICT (checkout_id, inventory_item_id, location_id) DO NOTHING;

    RETURN true;
END $$;
```

One detail is worth knowing. If two retries of the same checkout really do collide, the second one has already taken units from the pool when `ON CONFLICT` turns its insert into nothing. That's safe. Those units are still in the ledger, so the next refill puts them back. Until then, the pool is a little smaller than it could be.

### Deadlock avoidance — the one rule that carries over

Shopify hit deadlocks because reserving and claiming touched two tables in opposite orders. **The fix is the same in PostgreSQL: every path locks existing rows in the same order.**

```text
reserve:  reservation_units (DELETE)  ->  reserved_quantities (INSERT)
release:  reservation_units (INSERT)  ->  reserved_quantities (DELETE)
claim:                                    reserved_quantities (DELETE)  ->  inventory_levels (UPDATE)
```

The function above follows this. It takes units from the pool *before* it inserts into `reserved_quantities`. (The sweeper below deletes the hold first, and inserts the units second. That can't cause a deadlock, because nobody can be waiting for a row that doesn't exist yet.)

**For carts with several items, sort the lines by `(inventory_item_id, location_id)` first.** Two carts with the same two items in opposite orders are the classic deadlock, and sorting is the whole fix. Do it **in your application, where you control the order**, and not with an `ORDER BY` inside a CTE. PostgreSQL doesn't promise that a subquery's order decides the order of its locks.

PostgreSQL notices a deadlock after `deadlock_timeout` (1 second by default), and stops one of the transactions with `SQLSTATE 40P01`. Your client must retry on `40P01` and `40001`. Plan for it, and don't pretend that it won't happen.

---

## 📦 Batching multi-item carts

Shopify used `UNION ALL`. PostgreSQL's `LATERAL` is cleaner. One prepared statement handles a cart of any size, through array parameters, and you never build SQL from strings:

```sql
WITH req(item_id, location_id, qty) AS (
    -- Arrays are built pre-sorted by the application (see above).
    SELECT * FROM unnest($2::bigint[], $3::bigint[], $4::int[])
),
picked AS (
    SELECT u.*
    FROM req r
    CROSS JOIN LATERAL (
        SELECT shop_id, inventory_item_id, location_id, id
        FROM reservation_units
        WHERE shop_id           = $1
          AND inventory_item_id = r.item_id
          AND location_id       = r.location_id
        ORDER BY id
        LIMIT r.qty
        FOR UPDATE SKIP LOCKED
    ) u
),
consumed AS (
    DELETE FROM reservation_units t
    USING picked p
    WHERE (t.shop_id, t.inventory_item_id, t.location_id, t.id)
        = (p.shop_id, p.inventory_item_id, p.location_id, p.id)
    RETURNING t.inventory_item_id, t.location_id
)
SELECT inventory_item_id, location_id, count(*) AS taken
FROM consumed
GROUP BY 1, 2;
```

Compare the result with what you asked for, in the application or in a wrapping function. If any line came up short, cancel the whole transaction.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **`FOR UPDATE` inside `CROSS JOIN LATERAL` works.** We ran it on PostgreSQL 17, and it returned the locked rows. PostgreSQL *does* refuse row locks in some kinds of subquery, such as the optional side of an outer join. So test it on your version before you ship. If it doesn't work there, generate `UNION ALL` branches, as Shopify did.

</div>

---

## 🔄 Replenish, claim, release, expire

This diagram shows every state that a unit can be in, and every way to move between them. The sections below implement each arrow:

```d2
direction: down

ledger: "In the ledger only\n\ncounted in inventory_levels.available,\nbut not yet in the pool" {
  style.fill: "#f4f6f6"; style.stroke: "#7f8c8d"; style.stroke-width: 2
}

pool: "In the pool\n\na reservation_units row —\navailable and unlocked" {
  style.fill: "#eaf5ea"; style.stroke: "#27803a"; style.stroke-width: 2
}

locked: "Locked by a transaction\n\nheld by FOR UPDATE SKIP LOCKED —\ninvisible to every other reserver" {
  style.fill: "#fff4e5"; style.stroke: "#d68910"; style.stroke-width: 2
}

held: "Reserved\n\na reserved_quantities row\nwith an expires_at" {
  style.fill: "#e8eef7"; style.stroke: "#4a6fa5"; style.stroke-width: 2
}

claimed: "Claimed\n\ndeducted from inventory_levels\n— terminal" {
  style.fill: "#d4efd8"; style.stroke: "#27803a"; style.stroke-width: 3
}

ledger -> pool: "replenish — background at low water,\nor inline when the pool runs dry" {style.stroke: "#27803a"; style.stroke-width: 2}
pool -> locked: "SELECT … FOR UPDATE SKIP LOCKED"
locked -> held: "DELETE the unit, INSERT the hold\n(same transaction)" {style.stroke: "#4a6fa5"; style.stroke-width: 2}
locked -> pool: "transaction rolled back" {style.stroke-dash: 3; style.stroke: "#7f8c8d"}
held -> claimed: "payment succeeded" {style.stroke: "#27803a"; style.stroke-width: 3}
held -> pool: "payment failed, or expires_at passed" {style.stroke-dash: 3; style.stroke: "#7f8c8d"}

note: "The safety invariant:  pool_size + outstanding_holds ≤ available\n\nEnforced by least() in replenish_pool(). Hold it and you cannot oversell —\nevery other rule in this design exists to serve it." {
  shape: text
  near: bottom-center
}
```

### Replenish — advisory locks are PostgreSQL's best answer

When the pool runs dry, exactly one transaction should refill it while the others wait. An **advisory lock** is a lock on a number that you choose, not on a row. PostgreSQL has one that belongs to a transaction, so it does this in one line, and releases itself at the end.

```sql
CREATE FUNCTION replenish_pool(
    p_shop_id     bigint,
    p_item_id     bigint,
    p_location_id bigint,
    p_cap         integer DEFAULT 1000
) RETURNS integer
LANGUAGE plpgsql
AS $$
DECLARE
    v_current   integer;
    v_available integer;
    v_reserved  integer;
    v_to_add    integer;
BEGIN
    -- Serialize replenishment for this (shop, item, location).
    -- Concurrent callers block here instead of all racing to INSERT.
    PERFORM pg_advisory_xact_lock(
        hashtextextended(p_shop_id::text     || ':' ||
                         p_item_id::text     || ':' ||
                         p_location_id::text, 0)
    );

    -- Another transaction may have refilled while we waited, so count now.
    -- Read all three numbers in ONE statement: one statement sees one
    -- snapshot. With three statements, a claim or a release could commit
    -- in between, and its units would be missed -- and handed out twice.
    --
    -- Count EVERY hold, even an expired one. Its units go back to the pool
    -- when the sweeper runs. Skip them here, and they'd be added twice.
    SELECT l.available,
           (SELECT count(*)
              FROM reservation_units u
             WHERE u.shop_id           = p_shop_id
               AND u.inventory_item_id = p_item_id
               AND u.location_id       = p_location_id),
           (SELECT coalesce(sum(r.quantity), 0)
              FROM reserved_quantities r
             WHERE r.shop_id           = p_shop_id
               AND r.inventory_item_id = p_item_id
               AND r.location_id       = p_location_id)
      INTO v_available, v_current, v_reserved
      FROM inventory_levels l
     WHERE l.shop_id           = p_shop_id
       AND l.inventory_item_id = p_item_id
       AND l.location_id       = p_location_id;

    -- No ledger row means nothing to sell -- not "sell without a limit".
    IF v_available IS NULL THEN
        RETURN 0;
    END IF;

    -- Pool + outstanding holds must never exceed real stock.
    v_to_add := least(p_cap - v_current,
                      v_available - v_reserved - v_current);

    IF v_to_add <= 0 THEN
        RETURN 0;
    END IF;

    PERFORM return_units(p_shop_id, p_item_id, p_location_id, v_to_add);
    RETURN v_to_add;
END $$;
```

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Use `pg_advisory_xact_lock`, never `pg_advisory_lock`.** The second kind belongs to the session, and outlives the transaction. If a pooler such as PgBouncer shares connections between clients, the lock leaks to whoever gets that connection next. Locks that belong to the transaction disappear on `COMMIT` or `ROLLBACK`, so they're safe with a pooler.

</div>

**This function carries the safety of the whole system.** The rule is **pool size + outstanding holds ≤ available stock.** While that's true, you can't oversell. The `least()` call enforces it, but only if its three inputs are right:

- **Count expired holds too.** An expired hold still owns its units until the sweeper returns them. If the refill ignores it, you add those units now, and the sweeper adds them again later.
- **Read all three numbers in one statement.** At PostgreSQL's default isolation level, each statement sees its own snapshot. With three separate queries, a release can commit between them. The refill then counts its units nowhere, and hands them out twice.

We tested both mistakes with 50 units in stock, and each one put 60 units in the pool.

Refill in the background when the pool gets low, say at 30% of its limit. The refill during a reservation should be a rare fallback, because a buyer waits for it. Nobody waits for the background one. And if something else *lowers* the ledger, such as a stock correction, remove units from the pool in the same transaction, or the rule breaks.

### Claim

The payment succeeded, so deduct the units for good. It's one transaction, which is exactly what Redis couldn't give you:

```sql
BEGIN;

WITH released AS (
    DELETE FROM reserved_quantities
    WHERE checkout_id = $1
    RETURNING shop_id, inventory_item_id, location_id, quantity
)
UPDATE inventory_levels l
SET available = l.available - r.quantity
FROM released r
WHERE l.shop_id           = r.shop_id
  AND l.inventory_item_id = r.inventory_item_id
  AND l.location_id       = r.location_id;

COMMIT;
```

Claimed units **don't** go back to the pool, because you've sold them. The `CHECK (available >= 0)` constraint is your last line of defense if the counting is ever wrong. Let it fail loudly. You can recover from a failed claim, and you can't recover from overselling.

Always check how many rows the claim changed. If it's zero, the hold expired before the payment finished, and someone else may own those units by now. Try to reserve them again, or refund the buyer.

### Release and expire

The payment failed, or the hold got too old. The units go back to the pool.

```sql
-- Sweeper: run every 30-60s. Batched, so it never holds a long transaction.
--
-- NOTE: DELETE does not accept LIMIT in PostgreSQL --
--   ERROR: syntax error at or near "LIMIT"
-- Bound the batch by selecting ctids first, then deleting those.
-- FOR UPDATE SKIP LOCKED lets several sweepers run without colliding.
WITH batch AS (
    SELECT ctid
    FROM reserved_quantities
    WHERE expires_at < clock_timestamp()
    ORDER BY expires_at
    LIMIT 500
    FOR UPDATE SKIP LOCKED
),
expired AS (
    DELETE FROM reserved_quantities r
    USING batch b
    WHERE r.ctid = b.ctid
    RETURNING r.shop_id, r.inventory_item_id, r.location_id, r.quantity
)
INSERT INTO reservation_units (shop_id, inventory_item_id, location_id)
SELECT shop_id, inventory_item_id, location_id
FROM expired, generate_series(1, expired.quantity);
```

**Work in small batches, and keep each transaction short.** After an outage, a plain `DELETE … WHERE expires_at < now()` could hold locks and a connection for minutes. (The section on connections explains why that's so harmful.) The sweeper is background work, and it must never compete with checkout.

---

## 🧹 The PostgreSQL-specific hazard: bloat

You won't find this in Shopify's post, because their database works differently. **In PostgreSQL, it's the biggest operational risk of this design, and a short load test won't show it.**

Every reservation deletes rows from `reservation_units`. PostgreSQL doesn't remove a deleted row right away. It leaves a **dead tuple**, which takes up space until a cleanup process called *vacuum* removes it.

At 10,000 reservations per second, you create tens of thousands of dead tuples every second. But this table is fast only while the scan touches few pages. If the dead ones pile up, the scan has to climb over them to find the live ones. Latency climbs slowly, and then not slowly.

The `autovacuum_*` settings in the schema are the fix. They start a vacuum after a **fixed number of changes**, not after a percentage of the table, and they don't slow it down. Set them on the individual partitions. The parent table stores nothing, so PostgreSQL rejects them there.

These settings for the whole cluster matter just as much:

```ini
autovacuum_max_workers = 6        # with hash partitioning, workers run in parallel
autovacuum_naptime = 10s          # the 1min default is too slow for this churn
```

Monitor it as carefully as your error rate:

```sql
SELECT relname,
       n_live_tup,
       n_dead_tup,
       round(100.0 * n_dead_tup / nullif(n_live_tup + n_dead_tup, 0), 1) AS pct_dead,
       last_autovacuum,
       autovacuum_count
FROM pg_stat_user_tables
WHERE relname LIKE 'reservation_units%'
ORDER BY n_dead_tup DESC;
```

**Raise an alarm when `pct_dead` stays above ~20% on any partition for more than a few minutes.** That tells you that vacuum has fallen behind, well before your latency does.

Two related notes:

- **Watch your transaction IDs.** This table uses them up quickly. PostgreSQL must clean up before they run out, so watch `age(datfrozenxid)`. Never let that emergency cleanup be the first vacuum that a busy partition gets.
- **This is where hash partitioning earns its place.** Autovacuum gives each *table* one worker. With 16 partitions, several can run at the same time. One giant table gets exactly one.

---

## 🔌 Connection attribution — the actual lesson

Locks, queries, and CPU didn't limit Shopify. **They ran out of connections at ProxySQL, the layer in front of the database, because of code that nobody was looking at.** Other parts of checkout held database connections longer than they needed. Nobody had improved that code, because it had never been the first to hit the limit. Reservations simply got there first.

Cleaning it up **removed 50% of the reads and 33% of the transactions on the primary**. A setting for InnoDB's threads, which nobody had revisited in years, was part of the same story. Afterward, during large flash sales, the writer's CPU stayed under 50% and the readers' under 16% [web: shopify.engineering].

This matters *more* in PostgreSQL than in MySQL. PostgreSQL starts a separate process for each connection, so a few hundred is already a lot. MySQL uses threads, and handles thousands. **You need a connection pooler. It isn't optional.**

### Tag every statement with its business process

Shopify added a tag to its SQL, and read it at the proxy. PostgreSQL gives you two ways, so use both:

```sql
-- Per-connection, visible in pg_stat_activity and logs:
SET application_name = 'checkout_completion';

-- Per-statement, sqlcommenter style: survives into pg_stat_statements
-- and log lines even when connections are reused across processes.
SELECT /* app='checkout',route='reserve' */ count(*) FROM reservation_units;
```

Many frameworks can do this for you (marginalia in Rails, sqlcommenter for Django and SQLAlchemy). Set `application_name` when your code takes a connection from the pool. Turn on `pg_stat_statements.track = all` and `compute_query_id = on`.

### Measure connection *hold* time, not query time

The whole story turns on this difference, and most teams miss it. `pg_stat_statements` shows you slow queries. It won't show you a transaction that runs three fast queries, and then sits `idle in transaction` for 400 ms while it waits for a payment provider. That's the pattern that really eats your pool. It's like a customer who has paid, and stays at the counter to make a phone call.

Look at `pg_stat_activity` every second, and add it up:

```sql
SELECT coalesce(nullif(application_name, ''), 'untagged') AS caller,
       state,
       count(*)                              AS sessions,
       max(clock_timestamp() - xact_start)   AS oldest_xact,
       max(clock_timestamp() - state_change) AS longest_in_state
FROM pg_stat_activity
WHERE backend_type = 'client backend'
  AND xact_start IS NOT NULL
GROUP BY 1, 2
ORDER BY sessions DESC;
```

**`state = 'idle in transaction'` is the smoking gun.** Such a connection does nothing. Meanwhile it occupies a place in the pool, keeps every lock that it took, and keeps its snapshot, which stops vacuum from cleaning up. Treat every one of these as a bug.

Put a hard limit on it:

```ini
idle_in_transaction_session_timeout = 15s     # kill the leak, loudly
statement_timeout = 5s                        # per-role, for OLTP paths
lock_timeout = 1s                             # fail fast rather than pile up
log_min_duration_statement = 200ms
log_lock_waits = on
```

Watch the pooler too, because that's where you see the shortage. In PgBouncer, look at `SHOW POOLS` (`cl_waiting` is the number that matters) and `SHOW STATS`. Clients that wait for a connection are the equivalent of what Shopify saw at ProxySQL.

In short: **tag in the application, add it up at the proxy or by sampling, and raise alarms on connection-seconds for each business process.** Knowing that the pool is empty doesn't tell you who emptied it.

---

## 🏭 In production — rolling it out

Copy Shopify's rollout. Most teams improvise this part, and regret it.

- **Run both systems side by side.** Write every reservation to the old system and to the new one, and keep trusting the old one. Compare the results, *both* correctness and speed, on real traffic.
- **Skip the migration.** Holds live for minutes, so there's nothing to move. The old system's holds run out by themselves, while the new one builds up its own. It's worth *designing for* this, because a short lifetime makes the switch easy.
- **Keep the way back open.** After you switch, keep writing to both. The old system still knows everything, so going back means changing one setting, not running a recovery.
- **Start with the smallest customers.** Shopify moved one group of shops at a time, from the quietest to the busiest. Your riskiest customer should come last, not be the one who finds the bug.

---

## ⚖️ Trade-offs — should you build this?

**Probably not.** This design was built for a platform that reached **$5.1 million in sales per minute** on Black Friday 2025 [web: shopify.engineering]. Be honest about how much contention you really have.

Start here:

```sql
UPDATE inventory_levels
SET available = available - $1
WHERE shop_id = $2 AND inventory_item_id = $3 AND location_id = $4
  AND available >= $1
RETURNING available;
```

If no row comes back, there isn't enough stock. This is correct, easy to understand, and handles **low thousands of reservations per second on one busy row**. Most systems never exceed that for any single item.

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Single-row `UPDATE … WHERE available >= n` | Correctness in one statement; nothing to operate | Ceiling of `1 / lock_hold_time` per item | Contention spreads across a catalog — almost always |
| Row-per-unit + `SKIP LOCKED` | Throughput scales with pool size; atomic with the ledger | Bloat management, replenishment, a pool to size and monitor | One SKU genuinely saturates one row lock |
| Hold in a separate store (Redis) | Fast, simple, familiar | **Cannot be atomic with the ledger** — oversell or undersell on crash | Holds are advisory and a wrong answer is cheap |

Move to one row per unit when you can show **all three**:

- one item in one location really needs more than a single row lock can handle, **and**
- the pressure falls on a few items (flash sales, product drops, tickets) instead of spreading over the catalog, **and**
- reservations must be atomic with a ledger in the same database.

If the pressure is spread over many items, one row per item already lets them run in parallel. One row per unit would give you only bloat, and more to operate.

**Whichever you choose,** remember what Shopify really found: the bottleneck was where nobody was looking. Measure how long each business process holds a connection *before* you optimize anything. Perhaps the fix has nothing to do with the system that you planned to rewrite.

---

## 🔢 Numbers that matter

These figures come from Shopify's post, or from the tests on this page. Two are our own rules of thumb: the low thousands per second for a single row, and the 20% alarm for bloat.

| Quantity | Value |
| --- | --- |
| Pool cap per (item, location) | 1,000 rows |
| Single hot row, `UPDATE … WHERE available >= n` | low thousands of reservations/sec |
| Row-per-unit ceiling | scales with pool size, not lock hold time |
| Checkout-path cleanup — read reduction on the primary | 50% of reads |
| Checkout-path cleanup — transaction reduction | 33% of transactions |
| Writer CPU during high-volume flash sales | under 50% |
| Reader CPU during high-volume flash sales | under 16% |
| Peak sales rate the design sustains | $5.1M per minute (Black Friday 2025) |
| Bloat alarm threshold | `pct_dead` above ~20% for more than a few minutes |
| Verification result (64-client pgbench, PG 17.10) | 50 holds / 50 units, zero oversell, zero deadlocks |

Remember the two rows about CPU. More than half of the writer's CPU was free at peak, and more than 84% of the readers'. That's what "this design isn't the bottleneck" looks like on a dashboard.

---

## 🪤 Pitfalls & traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The trap that this whole page exists to name: improving the system that you suspect, instead of the one that's slow.** The big win came from how long checkout held its connections, not from the reservation algorithm. Measure first. The section on **connection attribution** matters most, and most readers will skip it.

</div>

The rest are specific to this design, and the sections above cover each one:

- **Keeping holds outside the database.** Redis is fast and familiar, but a hold there **can't be atomic with the ledger**. A crash between the two oversells or undersells. Accept that only when a wrong answer is cheap.
- **Getting the refill count wrong.** Skip expired holds, or read the numbers in separate queries, and the pool grows beyond your stock. Nothing fails until a buyer has already paid.
- **Ignoring bloat until it hurts.** This design creates dead tuples faster than the default autovacuum expects.
- **Choosing the pool size once.** 1,000 rows fits Shopify's traffic, and it isn't a law of nature. A pool that's too small brings back the waiting that you wanted to remove.
- **Moving the riskiest customer first.** Start small. Your busiest customer should be the last to move.
- **Building this without the three conditions.** You need all of them. If even one is missing, the single-row `UPDATE` is the better design.

---

## 🧪 Verify it yourself

We ran every SQL block above on **PostgreSQL 17**. To repeat the race, start a database:

```bash
docker run -d --name pgverify -e POSTGRES_PASSWORD=x -e POSTGRES_DB=inv -p 55444:5432 postgres:17-alpine
```

Load the schema and the functions, add 50 units, and let 64 clients fight for them:

```sql
INSERT INTO inventory_levels VALUES (1, 42, 7, 50);
SELECT replenish_pool(1, 42, 7);
```

```bash
pgbench -d inv -f reserve.sql -c 64 -j 8 -t 20 -n
```

Here `reserve.sql` calls `reserve_units` with a new checkout ID each time. In our run, 1,280 transactions raced for 50 units. The result was exactly **50 holds for 50 units, with no overselling and no deadlocks**: `pool + held = 50 = available`. That equation *is* the safety rule, so check it after every load test.

That race only reserves, so it can't catch a mistake in the refill. Mix in claims, releases, and expired holds as well, and check the rule *while* the test runs. With such a mix, 32 clients ran 27,766 transactions against the functions on this page, and `pool + held` never exceeded `available`.

Bloat and empty connection pools appear only under **steady** load. So run a real test for hours, not minutes, and watch three things together:

```sql
-- 1. Is vacuum keeping up?
SELECT relname, n_dead_tup, last_autovacuum FROM pg_stat_user_tables
 WHERE relname LIKE 'reservation_units%' ORDER BY n_dead_tup DESC LIMIT 5;

-- 2. What are backends actually waiting on?
SELECT wait_event_type, wait_event, count(*) FROM pg_stat_activity
 WHERE backend_type = 'client backend' GROUP BY 1, 2 ORDER BY 3 DESC;

-- 3. Are we deadlocking or rolling back?
SELECT deadlocks, xact_commit, xact_rollback FROM pg_stat_database
 WHERE datname = current_database();
```

Suppose that throughput stays flat, the CPU is mostly free, and `wait_event_type` shows `Client` or `IPC` instead of `Lock`. Then locks are **not** your problem. Go and look at your connections.

---

## ✅ Check yourself

```quiz
{"prompt": "Reservations live in Redis and the ledger in MySQL. You must (a) decrement the ledger and (b) release the Redis hold. Which ordering is safe against a crash between the two?", "options": ["Ledger first, then release the hold", "Release the hold first, then the ledger", "Neither — one ordering undersells and the other oversells", "Either, as long as both operations are retried"], "answer": "Neither — one ordering undersells and the other oversells"}
```

```quiz
{"prompt": "Why does the reserve query use FOR UPDATE SKIP LOCKED rather than plain FOR UPDATE?", "options": ["SKIP LOCKED is faster because it takes no locks at all", "Plain FOR UPDATE makes every concurrent worker queue on the same first row, recreating the single-row bottleneck", "SKIP LOCKED guarantees FIFO ordering across transactions", "Plain FOR UPDATE cannot be combined with LIMIT"], "answer": "Plain FOR UPDATE makes every concurrent worker queue on the same first row, recreating the single-row bottleneck"}
```

```quiz
{"prompt": "You port this design to PostgreSQL and copy Shopify's switch to READ COMMITTED to escape gap locks. What does that buy you?", "options": ["Nothing — READ COMMITTED is already PostgreSQL's default, and PostgreSQL takes no gap locks below SERIALIZABLE", "It halves the number of row locks per reservation", "It prevents the replenishment deadlock, which PostgreSQL has too", "It is required for SKIP LOCKED to work"], "answer": "Nothing — READ COMMITTED is already PostgreSQL's default, and PostgreSQL takes no gap locks below SERIALIZABLE"}
```

```quiz
{"prompt": "Reserve latency has been degrading for hours. CPU is low, no deadlocks, and pg_stat_statements shows the reserve query itself is unchanged. What should you look at FIRST?", "options": ["Increase the bounded pool cap from 1,000 to 10,000", "n_dead_tup on the reservation_units partitions — the SKIP LOCKED scan is walking dead tuples autovacuum hasn't reclaimed", "Switch the isolation level to SERIALIZABLE", "Add more hash partitions"], "answer": "n_dead_tup on the reservation_units partitions — the SKIP LOCKED scan is walking dead tuples autovacuum hasn't reclaimed"}
```

<details>
<summary><strong>Q:</strong> The reserve function short-circuits on an existing hold for the same checkout, yet it <em>also</em> carries a unique constraint and <code>ON CONFLICT DO NOTHING</code>. Isn't one of those redundant?</summary>

No, they do different jobs.

- **The check at the top is a shortcut.** When a retry arrives after the first attempt succeeded, it avoids taking units again. But it reads first and writes later, with no lock in between. Two retries at the same moment can both find nothing, and both go on.
- **The `UNIQUE` constraint is the guarantee.** Only one insert can win. `ON CONFLICT DO NOTHING` lets the loser finish quietly instead of failing.

The general rule is that checks in your code make the common case cheap, and constraints make the rare case correct. Never let the first do the second one's job.

</details>

<details>
<summary><strong>Q:</strong> Replenishment computes <code>least(cap - current, available - reserved - current)</code>. What breaks if you drop the second term and just refill to the cap?</summary>

You oversell. Units in the pool and units on hold are all still part of the ledger's stock, because nobody has deducted them yet. If you always fill up to the limit, you create pool rows for units that someone else already holds. Two buyers can then reserve the same physical item.

The second term keeps `pool_size + outstanding_holds ≤ available` true. That's the entire safety of the design. `SKIP LOCKED` only makes it fast.

</details>

<details>
<summary><strong>Q:</strong> Your reservation table is bloating despite aggressive per-partition autovacuum settings. Vacuum runs constantly but <code>n_dead_tup</code> keeps climbing. What is the likely cause?</summary>

There's probably a long transaction somewhere else. Vacuum may remove a dead row only when **no** open snapshot can still see it. A single connection that sits `idle in transaction` is enough to block it, however often vacuum runs. So is a long analytics query on a replica with `hot_standby_feedback = on`.

So the bloat problem and the connection problem are really one problem wearing two hats. Look for the oldest `xact_start` in `pg_stat_activity`, and set `idle_in_transaction_session_timeout`.

</details>

---

## 📚 Sources

- [web: shopify.engineering/scaling-inventory-reservations] — the origin of the problem framing and of four decisions: the composite primary key and its InnoDB lock-count rationale, the `READ COMMITTED` switch to escape gap locks, consistent lock ordering across reserve/claim, and `UNION ALL` batching. Also the source of every figure quoted here: the 1,000-row pool cap per item/location, the checkout-path cleanup removing **50% of reads and 33% of transactions** on the primary, writer CPU under **50%** and reader CPU under **16%** during high-volume flash sales, and **$5.1M in sales per minute** at peak on Black Friday 2025.
- [web: postgresql.org/docs — *The Locking Clause* (`FOR UPDATE … SKIP LOCKED`), *Advisory Locks*, *Routine Vacuuming*, *Table Partitioning*, `pg_stat_activity`] — for the PostgreSQL semantics this port relies on.
- **Executed, not assumed.** Every SQL block was run against PostgreSQL 17, including the 64-client pgbench race and a mixed load with claims, releases and expiry. Four defects were found and fixed that way: `replenish_pool` skipped expired holds and read its three counts in separate statements, and both let the pool outgrow the stock; `DELETE … RETURNING … LIMIT` is a syntax error; storage and autovacuum parameters cannot be set on a partitioned parent; and a `DEFAULT nextval(…)` needs its sequence created first.

Related lessons: [Dealing with Contention](/synapse/system-design-from-first-principles/patterns/dealing-with-contention) · [Transactions & Isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation) · [Idempotency & Exactly-Once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once) · [Scaling Writes](/synapse/system-design-from-first-principles/patterns/scaling-writes)
