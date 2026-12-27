---
title: "Bloom Filters — Deep Reference"
summary: "The full Bloom filter reference: the false-positive formula derived step by step, a sizing recipe, runnable code measured against the theory, and the variants used in production."
essential: false
---

# 🧽 Bloom Filters — Deep Reference

> **Prerequisites:** [Probabilistic Data Structures](/synapse/system-design-from-first-principles/building-blocks/probabilistic-data-structures), [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) | **You'll be able to:** derive the false-positive formula rather than quote it, size `m` and `k` from a target error rate and expected volume, and say precisely which production systems put a Bloom filter in front of what, and why.

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **This is the deep dive, not the introduction.** [Probabilistic Data Structures](/synapse/system-design-from-first-principles/building-blocks/probabilistic-data-structures) teaches the Bloom filter together with its three siblings: HyperLogLog, Count-Min sketch, and t-digest. Start there if the idea of an *"error in only one direction"* is new to you.

This page goes further. It covers the math, how to choose a size, working code with measured results, and the variants.

</div>

---

## 🤷 Why Bother?

A Bloom filter answers exactly one question, *"have I seen this before?"*, in one of two ways:

- **definitely not**, which is always true, or
- **maybe**, which is usually true and sometimes wrong.

That difference is the entire product. You get a test that fits in memory when the full set doesn't. In return, you accept a small error that you can *tune*, and that goes in only one direction. Use it as a **gate** in front of something expensive, such as a disk read, a network call, or a database query:

- If it says **definitely not**, skip the expensive work.
- If it says **maybe**, do the full, exact check.

You save something only if misses are common. If almost every lookup finds something, the filter is pure overhead.

---

## 💡 Intuition first

Imagine a key-value store with billions of IDs, where you often ask *"is this key here?"* You could keep every ID in a hash set. That's exact, and enormous. Ten billion keys of 80 bytes take **800 GB**, far too much for the memory of an ordinary machine, and fitting in memory was the whole point.

A Bloom filter throws the keys away, and keeps only a **trace that you saw them**. It's a fixed row of bits, plus a few hash functions that decide which bits each key switches on.

Think of a wall with thousands of light switches, all off. Every guest who arrives flips the same few switches *on*, chosen by their name. Later, someone asks whether Alice came. You look at Alice's switches.

If even one is off, she was never here, because she would have flipped it. If all of them are on, she *probably* came. Or perhaps other guests happened to flip exactly those switches between them.

Three properties follow, and they're the ones to memorize:

- **Small.** The number of bits depends on the error that you accept and how many items you have, not on how big the items are.
- **Fast.** Each query needs a few hash calculations and a few bit checks.
- **Wrong in only one direction.** It can say *maybe* for something it never saw (a **false positive**). It can never say *definitely not* for something it did see (a **false negative**). The classic version also can't delete.

---

## ⚙️ How it works

### Structure

A classic Bloom filter has two parts:

- a row of `m` bits, all 0 at the start;
- `k` independent hash functions, `h₁ … h_k`. Each one turns an item into a position from `0` to `m-1`.

**To add `x`,** calculate `h₁(x) … h_k(x)`, and set those bits to 1.

**To test `x`,** calculate the same `k` positions. If **any** bit is 0, `x` is **definitely not there**. If **all** of them are 1, it's **maybe there**.

```mermaid
flowchart LR
    X["element x"]:::client
    subgraph BF["bit array of m bits"]
        direction LR
        b0["idx 0<br/>0"]:::data
        b1["idx 1<br/>1"]:::data
        b2["idx 2<br/>0"]:::data
        b3["idx 3<br/>1"]:::data
        b4["idx 4<br/>0"]:::data
        b5["idx 5<br/>1"]:::data
    end
    X -->|"h₁(x) = 1"| b1
    X -->|"h₂(x) = 3"| b3
    X -->|"h₃(x) = 5"| b5
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
```

False positives happen because different items can share bits. False *negatives* can't happen. You only ever switch bits on, never off, so every bit that an item set is still set.

### As a front gate

```mermaid
flowchart LR
    C["Client: get(key)"]:::client
    BF{"Bloom filter<br/>are all k bits set?"}:::edge
    NF["Return: not found<br/>0 disk I/O"]:::svc
    DB[("Database / index<br/>the exact check")]:::data
    R["Return: value, or not found<br/>(this was a false positive)"]:::svc
    C --> BF
    BF -->|"any bit is 0 — DEFINITELY NOT"| NF
    BF -->|"all bits are 1 — MAYBE"| DB
    DB --> R
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
```

Notice where the exact answer comes from. When the filter says *maybe*, it never decides anything by itself. All it ever does is save work.

---

## 🧮 The false-positive math, derived

The whole subject is how these four quantities relate:

| symbol | meaning |
| --- | --- |
| `m` | number of bits in the array |
| `n` | number of elements inserted |
| `k` | number of hash functions |
| `p` | probability a **non-member** is reported as *maybe present* |

### Step 1 — the chance a given bit is still 0

Each item sets `k` bits, so `n` items make `k·n` attempts to set a bit. Assume that the hashes spread evenly. Then one attempt misses a particular bit with probability `1 - 1/m`. After all of them:

```text
P(bit is 0) = (1 - 1/m)^(k·n)
P(bit is 1) = 1 - (1 - 1/m)^(k·n)
```

When `m` is large, `(1 - 1/m)^m ≈ e⁻¹`. That gives the form that everyone quotes:

```text
P(bit is 0) ≈ e^(-k·n/m)
P(bit is 1) ≈ 1 - e^(-k·n/m)
```

### Step 2 — the false-positive probability

Testing an item that was never added checks `k` positions. It's a false positive if all `k` happen to be 1:

```text
p = (1 - (1 - 1/m)^(k·n))^k  ≈  (1 - e^(-k·n/m))^k
```

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **This formula is a very good approximation, but it isn't exact.** It treats the `k` positions as independent, and they aren't quite. The exact expression is much harder, and at practical sizes the difference is tiny. Bose and colleagues give the correct version, and show why the simple formula is still safe to design with [web: Bose et al., *"On the false-positive rate of Bloom filters"*, Information Processing Letters, 2008].

</div>

### Step 3 — the optimal number of hashes

More hash functions pull in two directions. Each item sets more bits, so the row fills up faster. But a false positive now needs more bits to match at once. The best balance is:

```text
k_opt = (m/n) · ln 2 ≈ 0.693 · (m/n)
```

Put that back into the formula, and you get one that's easy to remember: `p_min ≈ 0.6185^(m/n)`. The error falls **exponentially** as you add bits per item.

### Step 4 — sizing from a target

In practice, you know `n`, and you know which `p` you can accept. Solve for the rest:

```text
m = -(n · ln p) / (ln 2)²
k = (m/n) · ln 2
```

Two things are worth remembering:

- **`p` depends only on the ratio `m/n`,** never on the total size. With the same bits per item, a filter for a thousand items and one for a billion have the same error. (That's why the demo below can use 200,000 items, and still tell you about a million.)
- **~10 bits per item gives you ~1% error,** and every ~5 bits more divides the error by about 10. That's ten *bits*, not bytes, however large the items are.

| target `p` | bits per element (`m/n`) | `k` | 1M elements needs |
| --- | --- | --- | --- |
| 10% | 4.79 | 3 | ~0.6 MB |
| 1% | 9.59 | 7 | ~1.2 MB |
| 0.1% | 14.38 | 10 | ~1.8 MB |
| 0.01% | 19.17 | 13 | ~2.4 MB |

---

## 🔢 Numbers that matter — a worked sizing

Let's design a filter for one database shard, with up to `n = 1,000,000` keys and a target of `p = 1%`.

```text
ln(0.01)  = -4.6052
(ln 2)²   =  0.4809

m = -(1,000,000 × -4.6052) / 0.4809 = 9,585,058 bits ≈ 1.2 MB
k = (9,585,058 / 1,000,000) × 0.6931 = 6.64 → 7
```

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Round `k`. Don't cut it off.** `int(6.64)` is 6, so many homemade filters aren't the filter that their author designed. Here, the damage is small: 6 hashes give an error of 1.014%, and 7 give 1.004%. But the habit will hurt you elsewhere, and nobody ever means to do it.

</div>

**What you gain.** Say that you get 1,000,000 queries per minute for keys that don't exist. Without the filter, that's 1,000,000 checks of an index or a disk. With it, memory rejects ~99% of them, and only the ~1% of false positives reach storage: about **10,000 checks**. The filter costs you 1.2 MB, and seven hash positions per query.

### Per-SSTable filters in an LSM tree

This is the classic use, and the reason that LSM-tree engines come with Bloom filters. Their data sits in many sorted files, called SSTables. To say *"not found,"* a read might have to check *every* one, which makes it the most expensive answer of all. With a filter for each SSTable, memory alone rejects almost all of them.

```mermaid
flowchart TB
    C["get(key) — key does not exist"]:::client
    MT["Memtable (RAM)"]:::svc
    F1{"filter<br/>SSTable 1"}:::edge
    F2{"filter<br/>SSTable 2"}:::edge
    F3{"filter<br/>SSTable 3"}:::edge
    S1["SSTable 1"]:::data
    S2["SSTable 2"]:::data
    S3["SSTable 3"]:::data
    R["not found"]:::svc
    C --> MT
    MT -->|"miss"| F1
    MT -->|"miss"| F2
    MT -->|"miss"| F3
    F1 -->|"no — skip, 0 I/O"| R
    F2 -->|"no — skip, 0 I/O"| R
    F3 -->|"maybe — read it"| S3
    S1 -.->|"never touched"| R
    S2 -.->|"never touched"| R
    S3 --> R
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
```

The read of SSTable 3 is the false positive. The filter said *maybe*, and the file said no. That's one wasted read instead of three.

---

## 🐍 Theory vs measurement

Here's a complete implementation, plus an experiment that compares the formula with reality. It runs in about a second.

```python
import hashlib
import math


class BloomFilter:
    """Teaching implementation. Production filters use MurmurHash or
    xxHash rather than SHA-256, which is far slower than necessary here
    (a Bloom filter needs uniformity, not cryptographic strength)."""

    def __init__(self, capacity: int, error_rate: float) -> None:
        self.capacity = capacity
        self.error_rate = error_rate
        # m = -n ln(p) / (ln 2)^2   and   k = (m/n) ln 2
        self.m = int(-capacity * math.log(error_rate) / (math.log(2) ** 2))
        # round(), not int(): int() truncates 6.64 to 6 and silently
        # ships a filter that is not the one you designed.
        self.k = max(1, round((self.m / capacity) * math.log(2)))
        # m BITS, packed 8-to-a-byte. The space claim is only true if you
        # actually store bits -- a list of 0/1 ints costs ~8 bytes each.
        self._bits = bytearray((self.m + 7) // 8)

    def _positions(self, item: str):
        # Double hashing: one SHA-256 yields two 64-bit base hashes, from
        # which we derive k positions as h1 + i*h2. Cheaper than k
        # independent hashes and, in practice, indistinguishable in
        # false-positive rate (Kirsch & Mitzenmacher, 2006).
        digest = hashlib.sha256(item.encode("utf-8")).digest()
        h1 = int.from_bytes(digest[:8], "big")
        h2 = int.from_bytes(digest[8:16], "big") | 1  # odd, so it is never 0
        for i in range(self.k):
            yield (h1 + i * h2) % self.m

    def add(self, item: str) -> None:
        for pos in self._positions(item):
            self._bits[pos >> 3] |= 1 << (pos & 7)

    def might_contain(self, item: str) -> bool:
        return all(
            (self._bits[pos >> 3] >> (pos & 7)) & 1
            for pos in self._positions(item)
        )

    def theoretical_fp_rate(self, n_inserted: int) -> float:
        return (1 - math.exp(-self.k * n_inserted / self.m)) ** self.k


if __name__ == "__main__":
    # p depends only on the ratio m/n, so 200k items at 1% behaves
    # exactly like 1M items at 1% -- and finishes in about a second.
    N_INSERT = 200_000
    N_PROBE = 50_000
    TARGET_P = 0.01

    bf = BloomFilter(capacity=N_INSERT, error_rate=TARGET_P)

    for i in range(N_INSERT):
        bf.add(f"key_{i}")

    # No false negatives, ever. This is a guarantee, not a measurement.
    missing = sum(1 for i in range(N_INSERT) if not bf.might_contain(f"key_{i}"))

    # Probe keys that were definitely never inserted.
    hits = sum(
        1 for i in range(N_INSERT, N_INSERT + N_PROBE)
        if bf.might_contain(f"key_{i}")
    )

    print(f"m (bits)            : {bf.m:,}  ({bf.m / 8 / 1024 / 1024:.2f} MiB)")
    print(f"k (hash functions)  : {bf.k}")
    print(f"bits per element    : {bf.m / N_INSERT:.2f}")
    print(f"false negatives     : {missing}   <- must be 0")
    print(f"empirical  p        : {hits / N_PROBE:.5f}")
    print(f"theoretical p       : {bf.theoretical_fp_rate(N_INSERT):.5f}")
```

Running it prints:

```text
m (bits)            : 1,917,011  (0.23 MiB)
k (hash functions)  : 7
bits per element    : 9.59
false negatives     : 0   <- must be 0
empirical  p        : 0.01030
theoretical p       : 0.01004
```

The program measured **1.030%**, and the formula predicted **1.004%**. That's within the noise you'd expect from 50,000 tests. It found zero false negatives, as promised. So the formula isn't a vague rule of thumb. It describes what the structure really does.

---

## 🧬 Variants and practical hardening

### Deriving `k` hashes without `k` hash functions

You don't need `k` separate hash functions. The usual trick is **double hashing**, which the code above uses. Calculate two hashes, and build the rest from them, as `h₁ + i·h₂ mod m` for `i = 0 … k-1`. For large filters, the error rate stays the same [web: Kirsch & Mitzenmacher, *"Less Hashing, Same Performance"*, ESA 2006].

Pick a fast hash that spreads evenly, such as MurmurHash3 or xxHash. You don't need a cryptographic one, unless an attacker can choose your keys. (The pitfalls below cover that.)

### Counting Bloom filters — supporting deletion

If you switched bits off to delete an item, you'd damage other items that share those bits. You'd create false *negatives*, the one error that must never happen. The fix is to replace each bit with a small counter, typically 4 bits. Adding an item raises its counters, deleting it lowers them, and a query treats *"more than 0"* as a set bit.

```mermaid
flowchart LR
    subgraph CBF["counting Bloom filter — 4-bit counters, not bits"]
        direction LR
        c0["idx 0<br/>0"]:::data
        c1["idx 1<br/>2"]:::data
        c2["idx 2<br/>1"]:::data
        c3["idx 3<br/>0"]:::data
        c4["idx 4<br/>3"]:::data
    end
    ADD["add(x)"]:::svc
    DEL["remove(y)"]:::svc
    Q["test(z)"]:::edge
    ADD -->|"increment k counters"| CBF
    DEL -->|"decrement k counters"| CBF
    CBF -->|"all k counters greater than 0 — MAYBE"| Q
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
```

It costs roughly **4× the space**. A 4-bit counter can also overflow when many items share it. Then it should stop at its maximum, not start again from 0. That way, the worst you get is extra false positives, and never a false negative.

### When you don't know `n` in advance

To choose a size, you need to know `n`. Go beyond it, and `p` gets worse quietly. Nothing fails. You just do more expensive work than you planned.

**Scalable Bloom filters** solve this. They add bigger filters as the set grows, each with a stricter error target, so the total error stays limited.

**Cuckoo filters** solve a different problem. They can delete, and they usually need less space than a Bloom filter when you want an error below about 3% [web: Fan, Andersen, Kaminsky, Mitzenmacher, *"Cuckoo Filter: Practically Better Than Bloom"*, CoNEXT 2014].

---

## ⚖️ Trade-offs

**The choice is rarely "Bloom filter or nothing."** There are several ways to ask *"is this thing probably in the set?"* Three questions decide: do you need to delete, do you know the size in advance, and how expensive is the lookup that you want to avoid?

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Bloom filter** | ~10 bits/element at 1% error; no false negatives; constant-time add and test | No deletion, no resize, no enumeration; `n` must be known to size it | The set is append-only and roughly sized in advance — the common case |
| **Counting Bloom filter** | Deletion, by replacing bits with small counters | ~4× the space; counters can saturate under skew | Elements genuinely leave the set and space is not the binding constraint |
| **Cuckoo filter** | Deletion natively, and better space efficiency below ~3% error | More complex; inserts can fail once the table is loaded | You need deletion *and* a tight error rate |
| **Scalable Bloom filter** | Bounded error as the set grows past its original estimate | Layered lookups get slower as chains lengthen | `n` is genuinely unknown up front |
| **Exact hash set** | A definite answer — no false positives at all | Stores the elements themselves, so space grows with element size | The set fits comfortably in memory, or a wrong "maybe" is expensive |
| **No filter at all** | Zero complexity | Every lookup pays full cost | The lookup you would skip is already cheap — see the pitfall below |

<div style="border-left:4px solid #15448e;background:rgba(21,68,142,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

📘 **The economics in one line.** A Bloom filter pays off when *(share of misses) × (cost of the lookup you avoid)* is more than the cost of asking the filter.

In front of a map in local memory, that's rarely true. In front of a disk read or a network trip, it pays enormously. That's exactly why LSM-tree engines put one in front of every SSTable.

</div>

---

## 🏭 In production

- **LSM-tree storage engines** (RocksDB, LevelDB, Cassandra, HBase) keep a filter for each SSTable, so a read skips files that can't contain the key. Thanks to that, *"key not found"* doesn't cost much more than finding one.
- **Caches and CDNs** use them to spot *"one-hit wonders,"* objects that people request exactly once. They're worth serving, but not worth caching. A filter of URLs seen before answers *"has anyone asked for this already?"* cheaply enough to run on every request.
- **Crawlers and pipelines** ask *"have I fetched this URL?"* across billions of URLs, where the full set doesn't fit in memory. The [web crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler) case study has this problem.
- **Safe-browsing and password checks** can keep a local filter of dangerous URLs or leaked passwords. The most common answer, *"this is fine,"* then needs no network call. Only a *maybe* does.
- **Redis** offers `BF.RESERVE`, `BF.ADD`, and `BF.EXISTS`. You give it a capacity and an error rate, and it chooses the size for you [web: redis.io — Bloom filter].

There's one more pattern, which protects a database from requests for things that don't exist:

```mermaid
flowchart LR
    C["Client: get(id)"]:::client
    BF{"Bloom filter of<br/>all ids that exist"}:::edge
    RJ["404 — reject at the edge<br/>cache and DB untouched"]:::svc
    CA[("Cache")]:::data
    DB[("Database")]:::data
    C --> BF
    BF -->|"DEFINITELY NOT — never existed"| RJ
    BF -->|"MAYBE"| CA
    CA -->|"hit"| C
    CA -->|"miss"| DB
    DB --> CA
    classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef edge fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef svc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
```

It's a defense against **cache penetration**. An ID that never existed is never in the cache, so every request for it reaches the database. That's exactly what an attacker would send. A filter with all the valid IDs turns that load into a quick check in memory.

---

## 🪤 Pitfalls & traps

**Using one where a false positive is expensive.** The design assumes that *maybe* costs you one extra check. If *maybe* means "charge the customer" or "skip the security scan," no tuning will help. It's the wrong tool.

**Forgetting that you have to build it and maintain it.** Fill the filter from the same data that it guards, and rebuild it when that data is rebuilt. If someone adds data without updating the filter, you get false *negatives*, the one failure that was supposed to be impossible. Treat a filter like a cache that you can always regenerate, and never as the source of truth.

**Sizing it for today's `n`.** As the set outgrows the design, the error rises silently. You get no exception and no alert, just more and more expensive work. Watch how full the filter is (the share of bits that are 1), and rebuild or extend it before that passes ~50%.

**Assuming that it's safe against attackers.** If they know your hash function, they can craft keys that land on bits that are already set. Your false positives climb toward 100%, and the filter stops protecting anything. If strangers can choose the input, use a hash with a secret key, such as SipHash.

**Sharing one filter across shards.** A filter speaks only for the set that it was built from. One global filter tells you that an item exists *somewhere*, and you usually wanted to know where. Build one for each shard, each SSTable, or whatever unit you want to skip.

---

## ✅ Check yourself

```quiz
{"prompt": "A Bloom filter returns 'maybe present' for a key. What do you know?", "options": ["The key is present, with probability 1 - p", "Nothing definite — you must do the exact lookup to find out", "The key is present, since false negatives are impossible", "The filter is over capacity and needs rebuilding"], "answer": "Nothing definite — you must do the exact lookup to find out"}
```

```quiz
{"prompt": "You have a filter sized for 1M elements at 1% error, using ~9.6 bits per element. You now need 0.1% error for the same 1M elements. Roughly what happens to memory?", "options": ["It multiplies by 10, tracking the error rate", "It grows by about 50% — from ~9.6 to ~14.4 bits per element", "It doubles, since each 10x in accuracy costs one extra bit per element", "It is unchanged; you only increase k"], "answer": "It grows by about 50% — from ~9.6 to ~14.4 bits per element"}
```

```quiz
{"prompt": "Which of these is the WRONG job for a Bloom filter?", "options": ["Skipping SSTables that cannot contain a key", "Deciding whether a URL has already been crawled", "Confirming a username is free so you can create the account immediately", "Rejecting requests for object ids that have never existed"], "answer": "Confirming a username is free so you can create the account immediately"}
```

```quiz
{"prompt": "Your filter was sized for n = 1,000,000 but the dataset has quietly grown to 4,000,000 entries. What do you observe?", "options": ["Lookups start returning false negatives for some inserted keys", "The false-positive rate climbs sharply, so more queries fall through to the expensive exact check", "Inserts begin to fail once the array is full", "Nothing changes; the rate depends only on k"], "answer": "The false-positive rate climbs sharply, so more queries fall through to the expensive exact check"}
```

<details>
<summary><strong>Q:</strong> Why can a classic Bloom filter never support deletion by clearing the bits an element set?</summary>

Items share bits. Any of the `k` bits that your item set may belong to another item too. Clear it, and the test for that other item fails. That's a **false negative**, the one error that the structure promises can't happen. Everything depends on *"definitely not"* being true. A filter that can produce false negatives has lost its whole point.

A counting Bloom filter solves this with small counters instead of bits. Deleting then removes only *your* share, at roughly 4× the space.

</details>

<details>
<summary><strong>Q:</strong> Adding more hash functions means more bits must match for a false positive. So why isn't a larger <code>k</code> always better?</summary>

Every item also sets `k` bits, so a larger `k` fills the row faster. The two effects work against each other. At first, a larger `k` makes false positives rarer. Past a certain point, the row is so full that `p` rises again.

The best value is `k = (m/n)·ln 2`, which leaves the row about **half full**. Going too low or too high costs you. But near the best value the curve is fairly flat, so rounding to a whole number does no harm.

</details>

<details>
<summary><strong>Q:</strong> You put a Bloom filter in front of a database and measured no improvement. What's the most likely explanation?</summary>

Most of your queries probably find something. The filter saves work only when the answer is *no*. Every *maybe* still pays for the full lookup, plus the hashing that you just added. If 95% of your queries are for keys that exist, you've made 95% of your traffic slower to help the other 5%.

A filter pays off in proportion to your misses. Measure those first, before you think about `m` and `k`.

</details>

---

## 📚 Sources

- **DDIA2 ch. 4** pp. 122–123 (Bloom filters: mechanism, one-sided error, ~10 bits per item ≈ 1% false positives), p. 129 (Bloom filters cutting LSM-tree point-read I/O).
- [web: Bloom, B. H., *"Space/time trade-offs in hash coding with allowable errors"*, CACM 13(7), 1970] — the original paper.
- [web: Broder & Mitzenmacher, *"Network Applications of Bloom Filters: A Survey"*, Internet Mathematics, 2004] — the standard reference for the derivation and the optimal-`k` result.
- [web: Bose, Guo, Kranakis et al., *"On the false-positive rate of Bloom filters"*, Information Processing Letters, 2008] — why the familiar formula is an approximation, and the exact expression.
- [web: Kirsch & Mitzenmacher, *"Less Hashing, Same Performance: Building a Better Bloom Filter"*, ESA 2006] — double hashing in place of `k` independent hashes.
- [web: Fan, Andersen, Kaminsky, Mitzenmacher, *"Cuckoo Filter: Practically Better Than Bloom"*, CoNEXT 2014] — deletion support and better space below ~3% error.
- [web: redis.io — Bloom filter (`BF.RESERVE` capacity and error-rate sizing)].
- **Measured, not assumed.** The empirical figures in *Theory vs measurement* are the actual output of the program on this page, run twice for determinism.

Related lessons: [Probabilistic Data Structures](/synapse/system-design-from-first-principles/building-blocks/probabilistic-data-structures) · [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines) · [Caching](/synapse/system-design-from-first-principles/building-blocks/caching) · [Web Crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler)
