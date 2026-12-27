---
title: "Encoding & Schema Evolution"
summary: "Why deploys don't break: old and new code meet old and new data in every running system. Backward vs forward compatibility, the encoding ladder from language-native to Protobuf and Avro, and how each dataflow mode makes compatibility bite."
essential: true
---

# 🔀 Encoding & Schema Evolution

> **Prerequisites:** [Data Models](/synapse/system-design-from-first-principles/data-foundations/data-models), [API Design](/synapse/system-design-from-first-principles/foundations/api-design) | **You'll be able to:** define backward and forward compatibility precisely and say who reads and who writes in each direction; choose between JSON, Protocol Buffers, and Avro with reasons that survive scrutiny; and answer the senior follow-up *"how do you roll this schema change out?"* for databases, services, and event pipelines.

---

## 🤷 Why Bother?

You add a field. It's a single column, `deleted_at`, so rows can be soft-deleted (marked as deleted) instead of vanishing. You test it, and you ship it. In the middle of the deploy, a support ticket lands: a record the customer clearly deleted has come back from the dead.

**The cause isn't so much a bug in your code as a fact about how systems run.**

Your deploy is a **rolling upgrade**. The new version goes out a few nodes at a time, with monitoring and no downtime, because you cannot replace every process at once <abbr title="[p. 161]">[i]</abbr>. For several minutes, some nodes know about `deleted_at` and some have never heard of it. Then this happens:

1. A new node writes a record that carries the field.
2. An old node reads it, does its job, and writes it back.
3. The old node's version of the record has no `deleted_at`, so the field evaporates on the way back to disk <abbr title="[pp. 162–163]">[i]</abbr>.

A peer that meant no harm has undone the delete. It's like passing around a paper form and having someone copy it onto last year's template. The new box isn't on their template, so whatever you wrote in it is gone.

**The same collision also happens over years.**

A schema-on-read store enforces no structure and holds a mixture of formats written at different moments. Even a relational database, which you migrate only through ALTER, keeps old rows in place <abbr title="[p. 161]">[i]</abbr>. So a row you wrote five years ago still sits there in its original encoding, waiting for code you wrote this morning.

So there are two permanent conditions in any system that stays up and keeps changing:

- **Old code meets new data** during a rolling upgrade.
- **New code meets old data** as time passes.

Building systems that are easy to change is called **evolvability** <abbr title="[p. 161]">[i]</abbr>, and this lesson covers its mechanical core. How do you encode data so that two versions of your software, and two eras of your data, can coexist without corrupting each other?

Get it right and *"your application's evolution [is] rapid and your deployments [are] frequent"* <abbr title="[p. 192]">[i]</abbr>. You ship additions, all day, without fear.

---

## 🔄 Intuition first

Everything here rests on two terms that people constantly swap by accident. Let's get them right once.

**Backward compatibility: new code can read old data.** You look *backward* in time at data written by an earlier version. This is normally the easy direction, because the author of the new code knows the old format and handles it deliberately <abbr title="[p. 162]">[i]</abbr>.

**Forward compatibility: old code can read new data.** You ask code written *earlier* to cope with data from the *future*. This is the tricky direction. Old code must gracefully ignore additions it doesn't understand, rather than choke on them or discard them <abbr title="[p. 162]">[i]</abbr>.

Here's a picture that sticks: **backward is reading your ancestors' letters; forward is your ancestors reading yours.**

Which direction you need depends entirely on **who writes and who reads**, and that changes with the setup:

- **One database, during a rolling upgrade.** When a new node writes and an old node reads, you need forward. When an old node writes and a new node reads, you need backward. Both happen at once, so a database needs **both** <abbr title="[pp. 178–179]">[i]</abbr>.
- **A service API.** An older client calling a newer server needs backward compatibility on the request and forward compatibility on the response. A newer client flips both <abbr title="[p. 162]">[i]</abbr>.

Say *"who reads, who writes"* every time, and you'll never reverse the direction in an interview. That's exactly where candidates trip.

**The second intuition is about schemas.**

A **schema** is a contract that states which fields exist and what types they have. Formats differ in where they keep that contract:

- **JSON** carries it *inside every message*, writing `"userName"` next to the value.
- **Protobuf** keeps it *outside*, agreed in advance, and ships only the number `1`.
- **Avro** also keeps it outside, and ships nothing but the bare value.

Where the contract lives determines how compactly you can encode data and how gracefully you can change it. That's the ladder we climb next.

---

## ⚙️ How it works

In memory, data is objects, lists, and trees linked by pointers. A pointer means nothing on disk or across a network, so the data must become a **self-contained sequence of bytes** <abbr title="[p. 163]">[i]</abbr>.

Turning the in-memory shape into bytes is **encoding** (also called serialization). The reverse is **decoding** (parsing, deserialization) <abbr title="[p. 163]">[i]</abbr>.

Every claim about compatibility is a claim about a specific format. So we climb the ladder from worst to best, using one running record: `{userName, favoriteNumber, interests}`.

### 🚫 Rung 1 — Language-native serialization (the trap)

Java's `Serializable`, Python's `pickle`, and Ruby's `Marshal` save and restore a whole web of linked objects in a couple of lines <abbr title="[pp. 164–165]">[i]</abbr>. It's a trap, for four reasons that add up:

- **Language lock-in:** the bytes are tied to one language's object model.
- **Security holes:** decoding can create instances of arbitrary classes, which is a recurring path to remote code execution (an attacker running their code on your machine).
- **Versioning as an afterthought.**
- **Bad efficiency:** Java's is infamously slow and bloated.

The verdict: don't use it beyond a temporary purpose inside a single process <abbr title="[p. 165]">[i]</abbr>.

### 📄 Rung 2 — JSON, XML, CSV (the lingua franca, and what's lossy)

JSON, XML, and CSV are standardized, work across languages, and are human-readable. That's good enough for them to dominate data exchange *between* organizations, where agreeing on the format matters more than being pretty or fast <abbr title="[pp. 165–166]">[i]</abbr>.

But *"human-readable"* hides real losses <abbr title="[pp. 165–166]">[i]</abbr>:

- **Numbers are ambiguous.** Without a schema, XML and CSV can't tell a number from a string of digits. JSON separates strings from numbers, but not integers from floats. Worse, an IEEE 754 double (the standard 64-bit decimal number) can't represent integers above 2^53 exactly. So a language that parses JSON numbers as floats, like JavaScript, mangles them. That's why X (Twitter) returns 64-bit tweet IDs *twice*, once as a number and once as a decimal string <abbr title="[p. 165]">[i]</abbr>.
- **No binary strings.** JSON and XML carry Unicode text but not raw bytes. People work around it by Base64-encoding binary data, which is a hack and makes it about **33% larger** <abbr title="[p. 165]">[i]</abbr>.
- **CSV has no schema.** It's vague about commas, newlines, and escaping, and not every parser implements the rules correctly <abbr title="[p. 166]">[i]</abbr>.

**Schema languages exist, but evolving them is its own problem.** JSON Schema is widely adopted (OpenAPI, registries, databases), and it can validate rules like *"this port is 1 to 65,535"* <abbr title="[p. 166]">[i]</abbr>. But content models, conditional rules, and remote references make it genuinely hard to evolve those schemas compatibly <abbr title="[pp. 166–167]">[i]</abbr>.

**Binary JSON saves less than you'd hope.** Text takes up a lot of space, which led to variants like MessagePack, CBOR, and BSON <abbr title="[p. 167]">[i]</abbr>. But they keep JSON's model and still prescribe *no schema*, so they must embed every field name in the bytes <abbr title="[p. 167]">[i]</abbr>. MessagePack shrinks our record from 81 bytes to 66. The field names still ride along, so you've given up human-readability for a small win <abbr title="[p. 169]">[i]</abbr>.

### 🏷️ Rung 3 — Protocol Buffers (field tags earn their keep)

Protocol Buffers (Google) and its cousin Thrift (Facebook) require a schema, written in an IDL (interface definition language). A code generator then produces encode/decode classes in many languages. The schema is deliberately simple: just fields and types, with no value validation <abbr title="[p. 169]">[i]</abbr>.

**One move changes everything.** Instead of field *names*, the bytes carry **field tags**: the numbers `1`, `2`, `3` that you assign in the schema, which act as compact aliases <abbr title="[p. 170]">[i]</abbr>. It's like a paper form where everyone has the same instruction sheet. You only need to write *"box 2: 42,"* because we all know what box 2 means.

Two tricks keep the bytes small:

- The type and the tag pack into one byte.
- Integers use **variable-length encoding** (a varint). The top bit of each byte says whether more bytes follow, so small numbers cost one byte and large ones grow only as needed <abbr title="[p. 170]">[i]</abbr>.

Our record drops to **33 bytes**. There's no array type, so a `repeated` field is just the same tag appearing several times <abbr title="[pp. 169–170]">[i]</abbr>.

Now watch the evolution rules follow from that one choice, that tags, not names, identify fields <abbr title="[p. 171]">[i]</abbr>:

- **Rename a field freely.** Names aren't in the bytes, so a rename is invisible to encoded data.
- **Never change a tag.** It would orphan every record ever written.
- **Add a field with a new tag.** When old code hits an unknown tag, it reads the datatype annotation, learns how many bytes to skip, and skips them, *preserving* the unknown field. That's forward compatibility, for free.
- **Expect defaults when new code reads old data.** The added field is missing, so the new code fills in a default for its type (empty string, 0). That's backward compatibility.
- **Remove a field like adding one, in reverse**, and reserve the dead tag forever.
- **Be careful when you change a type.** Widening `int32`→`int64` lets new code read old values, because the missing bits become 0. But when old code reads a new 64-bit value into a 32-bit variable, a value that's too big gets truncated.

### 🪶 Rung 4 — Avro (no tags, two schemas)

Avro started in 2009 as a Hadoop subproject, because Protobuf didn't fit Hadoop's needs. Remarkably, it carries **no field tags and no type markers at all** <abbr title="[p. 172]">[i]</abbr>.

Our record is **32 bytes**, the most compact of the lot. A string is just a length prefix plus UTF-8 bytes, with *nothing* marking it as a string <abbr title="[p. 172]">[i]</abbr>.

**If nothing in the bytes says what anything is, how does decoding work?**

You walk through the fields in schema order and let the schema supply each type. So the reader must have the exact schema the writer used, or the bytes decode to garbage <abbr title="[p. 172]">[i]</abbr>. It's like a row of numbers with no column headings. It's perfectly clear if you have the heading row, and meaningless if you don't.

Avro's central idea is that two schemas may differ <abbr title="[p. 173]">[i]</abbr>:

- the **writer's schema**, which encoded the data;
- the **reader's schema**, which the consumer expects.

To decode, Avro holds both and **resolves** the differences <abbr title="[pp. 173–174]">[i]</abbr>:

- It matches fields **by name**, so the order can differ.
- It ignores a writer field that the reader doesn't want.
- When the reader expects a field the writer lacks, it fills in a **default from the reader's schema**.

That resolution *is* the evolution story, and it restates our two terms exactly <abbr title="[p. 175]">[i]</abbr>:

- **Forward** means the writer is on a *newer* schema than the reader. **Backward** means the writer is on an *older* schema.
- **You may add or remove only a field that has a default value** <abbr title="[p. 175]">[i]</abbr>. Without a default, adding a field breaks backward compatibility, and removing one breaks forward.
- **Nullability is explicit.** `null` is never a valid default alone. To allow null, you use a **union type** like `union { null, long }`, with `null` first. It's verbose, but it stamps out a class of bugs <abbr title="[p. 175]">[i]</abbr>.
- **Renaming works through aliases** in the reader's schema. That's backward compatible but not forward compatible, and the same is true of adding a branch to a union <abbr title="[p. 175]">[i]</abbr>.

**So how does the reader get the writer's schema?**

Shipping the schema in every record would erase the savings, so the solution depends on the setting <abbr title="[pp. 175–176]">[i]</abbr>:

- **A big file** (a Hadoop dump) writes the schema once at the front. These are Avro's **object container files**.
- **A database of individual records** tags each record with a **version number** and keeps a table of schema versions to look up. Confluent's Kafka registry and LinkedIn's Espresso work this way.
- **A network connection** negotiates the version when the two sides connect <abbr title="[p. 176]">[i]</abbr>.

That version table is worth having anyway. It documents history and lets you *check* compatibility before deploying <abbr title="[p. 176]">[i]</abbr>.

**Avro is also uniquely friendly to dynamically generated schemas.** It matches by name, with no tags to assign by hand. So you can dump a relational database and have a program generate a schema with one field per column. When someone adds or drops a column, you just regenerate, and matching by name still lines up old readers with new writers <abbr title="[pp. 176–177]">[i]</abbr>. Protobuf can't do that, because someone must assign its tags by hand and look after them on every change <abbr title="[p. 177]">[i]</abbr>.

<div style="border-left:4px solid #195045;background:rgba(25,80,69,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

💡 **The ladder in brief.** *Where the schema lives decides everything.*

- **Inline in every message (JSON)** → readable, but bulky and loosely typed.
- **A number fixed in the schema (Protobuf tags)** → compact, and the evolution rules follow from the tag.
- **Nothing in the bytes, separate reader's and writer's schemas (Avro)** → most compact, matches by name, best for generated schemas.

</div>

### 🎯 The genuine merits of schemas

The idea isn't new. It echoes ASN.1 from 1984, which still encodes SSL's X.509 certificates but is too complex to pick today <abbr title="[p. 177]">[i]</abbr>. Modern schema-based binary formats give you concrete benefits <abbr title="[pp. 177–178]">[i]</abbr>:

- They are **more compact** than binary JSON, because they carry no field names.
- The schema doubles as **documentation that is always current**, because you can't decode without it.
- A registry can **check compatibility before you deploy**.
- In typed languages, you get **generated code with compile-time checks**.

You get much of the flexibility of schema-on-read JSON with far better guarantees, as long as you keep the number of live schema versions small <abbr title="[p. 178]">[i]</abbr>.

### 🌊 The dataflow modes — where compatibility actually bites

Compatibility is a relationship between a process that encodes and a process that decodes. It matters anywhere you send data to something that doesn't share your memory <abbr title="[p. 178]">[i]</abbr>. Four modes matter.

**1. Through databases**

Storing a value is *"sending a message to your future self,"* which needs backward compatibility <abbr title="[p. 178]">[i]</abbr>. During a rolling upgrade, old and new processes also run at the same time, which adds the forward direction <abbr title="[pp. 178–179]">[i]</abbr>.

A database holds values written five milliseconds ago next to values written five years ago. When you deploy new code, the old *data* keeps its original encoding. DDIA's phrase for this is **"data outlives code"** <abbr title="[p. 179]">[i]</abbr>. Rewriting every row is expensive, so databases avoid it <abbr title="[p. 179]">[i]</abbr>:

- Adding a nullable column needs no rewrite, because missing values read as null.
- LSM engines rewrite records to the latest format during compaction.

So schema evolution makes the database *look* as if it has one schema, even though its storage is a museum of versions. When you take an immutable snapshot, that's the moment to re-encode everything consistently, into Avro container files or Parquet <abbr title="[pp. 179–180]">[i]</abbr>.

**2. Through services**

Clients call servers that expose an application-specific API, which we call a *service*. Services are meant to be **independently deployable**. So old and new clients and servers run at once, and they must stay compatible across API versions <abbr title="[pp. 180–181]">[i]</abbr>. (The [API Design](/synapse/system-design-from-first-principles/foundations/api-design) lesson covers REST versus RPC, IDLs, and why you can't make a network call look local.)

The one fact to carry here is the **compatibility direction**. Services get a simplifying assumption that databases don't: servers upgrade *first* and clients *second*. So you need only **backward compatibility on requests and forward compatibility on responses** <abbr title="[p. 186]">[i]</abbr>.

It's harder across organizational boundaries. A provider can't force clients to upgrade, so compatibility may have to hold indefinitely. Breaking changes then force you to run multiple API versions side by side <abbr title="[p. 186]">[i]</abbr>.

**3. Through workflows and durable execution**

Split an app across services, and one operation, such as a payment, becomes a **workflow**. That's a graph of **tasks** (fraud check → debit card → deposit funds) run by a **workflow engine** <abbr title="[pp. 186–187]">[i]</abbr>.

**Durable execution** engines (Temporal, Restate) give exactly-once semantics. If the workflow fails partway through, the framework runs the code again but *skips* the RPCs and state changes that already completed. It replays their logged results from a write-ahead log <abbr title="[p. 188]">[i]</abbr>. It's like resuming a recipe from your checked-off list: you don't add the salt twice.

That replay imposes a hard **determinism constraint**. The engine expects a re-run to make the same calls in the same order, so reordering function calls yields undefined behavior <abbr title="[p. 189]">[i]</abbr>. In practice, that means:

- You deploy a new version *separately*.
- You avoid nondeterministic ingredients like random numbers or the clock. Frameworks supply deterministic substitutes, plus analyzers that catch violations.

(We revisit determinism under faults in Distributed Data.)

**4. Event-driven, through a broker**

Here a request is an **event**, sent through a **message broker** that stores it temporarily, and the sender doesn't wait <abbr title="[p. 189]">[i]</abbr>.

The encoding rules carry straight over. A message is bytes plus metadata. The common pattern is Protobuf/Avro/JSON with a **schema registry** beside the broker that checks compatibility <abbr title="[p. 190]">[i]</abbr>.

The same trap returns, too. A consumer that republishes to another topic must **preserve unknown fields**, or it re-creates the field-loss corruption on the stream <abbr title="[p. 191]">[i]</abbr>. The Patterns module's event-driven lesson goes deeper.

**Back to the opening story**

Here is the database collision from the start of the lesson, drawn as the rolling upgrade that causes it:

```mermaid
flowchart TD
    classDef svc    fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef data   fill:#ffedd5,stroke:#ea580c,color:#7c2d12;

    V2["v2 node<br/>(knows deleted_at)"]
    DB[("shared database<br/>row: {id, name, deleted_at}")]
    V1["v1 node<br/>(no deleted_at)"]

    V2 -->|"1 write row WITH deleted_at"| DB
    DB -->|"2 v1 reads — needs FORWARD compat"| V1
    V1 -->|"3 v1 writes back, drops deleted_at<br/>⚠️ field lost unless preserved"| DB
    DB -->|"4 v2 reads — needs BACKWARD compat"| V2

    class V1,V2 svc
    class DB data
```

Step 2 demands forward compatibility, because old code reads new data. Step 4 demands backward compatibility, because new code reads old data. That is why a database always needs both.

---

## ⚖️ Trade-offs

| Format | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| Language-native | Trivial object-graph save/restore | One language; RCE-prone; weak versioning; slow & bloated | Never beyond a transient same-process cache <abbr title="[pp. 164–165]">[i]</abbr> |
| JSON / XML / CSV | Human-readable; universal; cross-org | Bulky; ambiguous numbers; 2^53 corruption; +33% Base64 | Public APIs, config, debugging, cross-org exchange <abbr title="[pp. 165–166]">[i]</abbr> |
| Binary JSON (MessagePack) | Slightly smaller; keeps JSON's model | Names still inline (66 B); loses readability for little gain | Rarely worth it — prefer a schema format <abbr title="[pp. 167–169]">[i]</abbr> |
| Protocol Buffers / Thrift | Compact (33 B); tag-based evolution; strong codegen | Not readable; tags hand-assigned; hard to auto-generate | Service RPC (gRPC), typed internal contracts you control <abbr title="[pp. 169–172]">[i]</abbr> |
| Avro | Most compact (32 B); by-name; great for generated schemas | Reader must obtain the writer's schema | Big-data dumps, Kafka pipelines, dynamic schemas <abbr title="[pp. 172–177]">[i]</abbr> |

One contrast cuts across the whole table <abbr title="[pp. 165–178]">[i]</abbr>:

- **Text** is readable and needs no schema sharing, but it's bulky and loosely typed.
- **Schema-driven binary** cuts the payload by more than half. It also turns the schema into live documentation and a compatibility check. The costs are readability and having to share the schema.

---

## 🔢 Numbers that matter

These are DDIA's measured or stated values for the running record and its formats:

| Figure | Value | Why it matters | Page |
| --- | --- | --- | --- |
| JSON, whitespace stripped | 81 bytes | The text baseline | p. 169 |
| MessagePack (binary JSON) | 66 bytes | Names still inline → only ~19% smaller | p. 169 |
| Protocol Buffers | 33 bytes | Tags + varints drop names → ~60% off JSON | p. 169 |
| Avro | 32 bytes | No tags/type markers → most compact shown | p. 172 |
| Base64 overhead | ~+33% | Cost of binary through JSON/XML | p. 165 |
| Exact-integer ceiling, IEEE 754 double | 2^53 | Above it, JSON numbers corrupt in float languages | p. 165 |
| Protobuf varint ranges | −64..63 (1 B), −8,192..8,191 (2 B) | Small numbers cost fewer bytes | p. 170 |
| ASN.1 first standardized | 1984 | Tag-based evolution is ~40 years old | p. 177 |

The headline for interviews: **binary schema formats cut the payload by more than half compared with JSON** (33 B vs 81 B). That win compounds in the internal service fan-out, where one request becomes dozens of calls you control. At a public mobile edge, one round trip dwarfs the difference, so JSON's debuggability usually wins.

*Rule of thumb, not from source:* keep the number of live schema versions in the low single digits. DDIA says only to keep the number small <abbr title="[p. 178]">[i]</abbr>.

---

## 🏭 In production

**Kafka pipelines run on a schema registry.** Confluent's Schema Registry (and Red Hat's Apicurio) sits beside the broker and stores every schema version. If a producer's new schema would break the configured compatibility mode, the registry *rejects* it before a bad message ships <abbr title="[pp. 176, 190]">[i]</abbr>.

Each message carries a schema ID. Consumers fetch the writer's schema by that ID and resolve it against their own reader's schema <abbr title="[p. 176]">[i]</abbr>. This is DDIA's *"database of schema versions"* turned into standard infrastructure. It's also the reference answer to *"how would you evolve events in a Kafka system?"* (AsyncAPI plays the role of OpenAPI for messages <abbr title="[p. 190]">[i]</abbr>.)

**gRPC is Protobuf on the wire**, so it inherits Protobuf's evolution rules: add a tag, never reuse one, and reserve the dead ones <abbr title="[pp. 181, 186]">[i]</abbr>. Teams enforce this with schema linters (Buf) in CI that fail the build on a breaking change. That turns *"don't reuse tag 2"* from advice into a gate.

**"Data outlives code" is a daily reality.**

- LSM engines (Cassandra, RocksDB) rewrite records to the latest format during compaction, so old encodings age out on their own <abbr title="[p. 179]">[i]</abbr>.
- Relational teams add nullable columns without a rewrite to ship changes on live multi-terabyte tables <abbr title="[p. 179]">[i]</abbr>.
- Some migrations are genuinely hard, like splitting a column into a table or a value into a list. Those fall to application-level backfills, which DDIA flags as an open research problem <abbr title="[p. 179]">[i]</abbr>.

**Durable execution is spreading for exactly-once workflows.** Temporal and Restate back payment flows, where a crash in the middle must never charge a card without delivering the goods. Once a third-party gateway is involved, you can't wrap all of that in one database transaction <abbr title="[p. 188]">[i]</abbr>.

The catch is the determinism constraint. The engine replays logged history, so you can't reorder workflow code, and you must deploy new versions *separately*. Sneaking a `now()` or `rand()` into it is the classic outage <abbr title="[p. 189]">[i]</abbr>.

### 🛠️ Hands-on: evolve a schema

A runnable, from-first-principles demo lives at `_proof-of-concepts/02-data-foundations/05-encoding-and-evolution/` in the repo root. It's a tiny **tag/type/value binary codec** (the essence of Protobuf/Thrift) with no external libraries.

```bash
cd _proof-of-concepts/02-data-foundations/05-encoding-and-evolution
./run            # the three evolution scenarios
./run test       # mypy --strict + unit tests + demo
```

It writes a record with schema v1 and reads it back with an evolved v2, and vice versa:

- **A new reader reads old data.** The added field falls back to its default, and a field renamed on the same tag still resolves.
- **An old reader reads new data.** It skips the unknown tag.
- **Someone reuses a tag for a *different type*.** That raises `EvolutionError`, because it's the one change compatibility can't survive.

The rule that emerges: add fields on new tags, give them defaults, and never reuse a tag.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **The read-modify-write field-drop.** New code adds a field and writes a record. Old code that doesn't know the field reads the record, updates something else, and writes the whole thing back. It silently discards the field it never understood <abbr title="[pp. 162–163]">[i]</abbr>.

This is the bug in the opening story, and the encoding format alone does *not* fix it. Your application code must **preserve unknown fields** through a read-modify-write cycle. A stream consumer that reads an event, enriches it, and republishes it causes the same data loss on the pipeline <abbr title="[p. 191]">[i]</abbr>.

</div>

Interviewers probe these other traps:

- **Reversing the direction.** Hold onto *who reads, who writes*. New code reading old data is backward; old code reading new data is forward <abbr title="[p. 162]">[i]</abbr>.
- **Reusing a Protobuf tag.** Suppose you delete `email = 2` and then ship `phone = 2`. Old records now decode their `email` bytes as `phone`, which is silent corruption. Reserve dead tags forever <abbr title="[p. 171]">[i]</abbr>.
- **Assuming `int32`→`int64` is always safe.** New code reads old data fine, but *old* code that reads a large new value into a 32-bit variable truncates it <abbr title="[p. 171]">[i]</abbr>.
- **Forgetting Avro needs the writer's schema.** *"Just use Avro, it's compact"* is half an answer. Without an object container file or registry to carry the writer's schema, nobody can decode the bytes <abbr title="[pp. 175–176]">[i]</abbr>.
- **Avro defaults and null.** Adding or removing a field is compatible only if the field *has a default*. And `null` isn't a default unless the field is a union with `null` first <abbr title="[p. 175]">[i]</abbr>.

**The senior follow-up: *"how do you roll this schema change out?"***

Start with *additive change only*, then answer for the setting:

- **For a database,** ship the compatible schema and backfill asynchronously. You rely on both directions during the rollout <abbr title="[p. 179]">[i]</abbr>.
- **For a service,** use the servers-first ordering (backward requests, forward responses). Version only when a break is unavoidable, and run the versions side by side <abbr title="[p. 186]">[i]</abbr>.
- **For events,** register the new schema and let the registry enforce compatibility <abbr title="[p. 190]">[i]</abbr>.

For anything genuinely breaking, use **expand-then-contract**. Add the new form, migrate the readers, and remove the old form in a *later* deploy. It's how you replace a bridge: build the new one, move the traffic, and only then take down the old one. And always preserve unknown fields.

---

## ✅ Check yourself

```quiz
{"prompt": "During a rolling upgrade, a node still running the OLD code reads a record that a NEW node just wrote with an extra field. For this to work, which property must the system have — and relative to what?", "options": ["Backward compatibility: new code reading old data", "Forward compatibility: old code reading new data", "Backward compatibility: old code reading new data", "Forward compatibility: new code reading old data"], "answer": "Forward compatibility: old code reading new data"}
```

```quiz
{"prompt": "You need the most compact encoding for a nightly dump of a relational table to a data lake, and the table's columns change occasionally. Which format fits best, and why?", "options": ["JSON — human-readable, so ops can inspect the dump", "Protocol Buffers — tags make it the most compact and evolution-safe", "Avro in an object container file — most compact, and its schema can be auto-generated from the table and matched by name", "MessagePack — binary JSON needs no schema management"], "answer": "Avro in an object container file — most compact, and its schema can be auto-generated from the table and matched by name"}
```

```quiz
{"prompt": "A gRPC service's schema has `string email = 2;`. Which change keeps old and new binaries interoperable?", "options": ["Rename the field to `contact_email`, keeping tag 2", "Delete the field and later reuse tag 2 for `string phone`", "Move it to tag 1 for tidiness, keeping the name `email`", "Change it to `int64 email = 2` to save space"], "answer": "Rename the field to `contact_email`, keeping tag 2"}
```

```quiz
{"prompt": "In a workflow run by a durable-execution engine like Temporal, why is it unsafe to reorder the function calls in an already-deployed workflow?", "options": ["Reordering changes the payload encoding and breaks the schema registry", "The engine replays logged calls in order on re-execution; a reordered sequence produces undefined behavior, so new versions must deploy separately", "Workflow engines forbid any code change once a workflow is running", "Reordering only matters if the workflow uses random numbers or the clock"], "answer": "The engine replays logged calls in order on re-execution; a reordered sequence produces undefined behavior, so new versions must deploy separately"}
```

**Prose questions** — answer out loud before expanding.

<details>
<summary><strong>Q1. Protobuf identifies fields by numeric tag; Avro carries no tags and matches by name. Give one concrete capability each choice enables that the other makes hard.</strong></summary>

**Protobuf's tags** let you rename a field with zero risk. Names aren't in the bytes, so a rename is invisible to every record ever written <abbr title="[p. 171]">[i]</abbr>. Avro renames only through reader-schema aliases, and even then the change is backward- but not forward-compatible <abbr title="[p. 175]">[i]</abbr>.

**Avro's by-name matching** makes *dynamically generated schemas* painless. You dump a relational table and generate a schema with one field per column. When a column is added or dropped, you just regenerate, and old readers still line up with new writers by name <abbr title="[pp. 176–177]">[i]</abbr>. Protobuf would need hand-assigned tags looked after on every change, which is why dynamic schema generation was never a Protobuf goal <abbr title="[p. 177]">[i]</abbr>.

So tags buy cheap renames and self-contained decoding. Going without tags buys machine-generated schemas and maximum compactness, at the price of needing the writer's schema on hand.

</details>

<details>
<summary><strong>Q2. Why does a database need both compatibility directions, while a service often needs only backward-on-requests and forward-on-responses?</strong></summary>

**A service** gets an assumption a database can't. You control the deploy order and upgrade *all servers first, then all clients* <abbr title="[p. 186]">[i]</abbr>. When an old client calls a new server, only two things must work:

- the server reads an old request (backward);
- the client reads a new response (forward).

A new client never meets an old server, so the other directions don't arise.

**A database** has no such ordering. During a rolling upgrade, an old node may read a new write (forward) and a new node may read an old write (backward), in the same window <abbr title="[pp. 178–179]">[i]</abbr>. "Data outlives code" also means new code reads rows written years ago (backward), while old code reads rows that new code just wrote (forward) <abbr title="[p. 179]">[i]</abbr>. You can't avoid either direction, so both must hold.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [Encoding & schema evolution](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/02-data-foundations/05-encoding-and-evolution)
runs three evolution scenarios (add a field, drop a field, change a type) through a real encoder. It
shows exactly when old and new readers/writers stay compatible and when they break. From
`_proof-of-concepts/02-data-foundations/05-encoding-and-evolution/`, run `./run`.

**Study real implementations.**

- [Protocol Buffers — proto3 guide](https://protobuf.dev/programming-guides/proto3/) — field-number
  rules, `reserved`, and the forward/backward-compatibility guarantees this lesson turns on.
- [Apache Avro](https://github.com/apache/avro) — the writer-schema/reader-schema model, the other
  major approach to evolution and the one that leans hardest on a schema registry.
- [Confluent Schema Registry](https://github.com/confluentinc/schema-registry) — how compatibility is
  actually *enforced* in a streaming pipeline: you register a schema, and the registry rejects
  incompatible changes at publish time.

---

## 📚 Sources

- **DDIA2 ch. 5 pp. 161–163 (compatibility & rolling upgrades)** — rolling upgrades and client-update lag; schema-on-read holding mixed formats; backward vs forward definitions and request/response directions; the read-modify-write field-loss hazard (Fig. 5-1).
- **DDIA2 ch. 5 pp. 163–169 (encoding, language-native, JSON/XML, binary JSON)** — encode/decode terms; the four failings of language-native serialization; JSON/XML/CSV losses (numbers, 2^53, Base64 +33%, CSV); JSON Schema; MessagePack 66 B vs 81 B.
- **DDIA2 ch. 5 pp. 169–172 (Protocol Buffers)** — IDL + codegen; field tags; packed type+tag byte and varints; 33 B; `repeated`; tag-based evolution (rename, add, remove/reserve, type-widening truncation).
- **DDIA2 ch. 5 pp. 172–178 (Avro & merits of schemas)** — no tags, 32 B; writer's vs reader's schema resolution by name; add/remove-with-default rule; union types for null; aliases; object container files, version tables, negotiation; dynamic schemas; ASN.1 lineage; the merits of schema-based encodings.
- **DDIA2 ch. 5 pp. 178–181 (dataflow: databases & services intro)** — *"message to your future self"*; concurrent access needing both directions; *"data outlives code"*; nullable-column adds and LSM compaction; archival snapshots and Parquet; independent deployability.
- **DDIA2 ch. 5 pp. 186–191 (RPC, durable execution, event-driven)** — servers-first direction (backward requests / forward responses); cross-org indefinite compatibility and side-by-side versions; workflows, durable execution's replay and determinism constraint; brokers, schema registries, AsyncAPI, preserving unknown fields on republish.
- REST/RPC framing and the network-call reasoning are developed in the sibling [API Design](/synapse/system-design-from-first-principles/foundations/api-design) lesson; service-transport detail is deferred there.
- *Flags:* *"Low single digits of live schema versions"* is a rule of thumb, not sourced. Buf, Confluent/Apicurio, and Cassandra/RocksDB are cited as industry illustrations of DDIA's mechanisms, not as DDIA claims.
