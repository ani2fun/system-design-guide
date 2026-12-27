---
title: "Design WhatsApp"
summary: "The realtime-messaging canonical: the connection-routing ladder at 200-million-concurrent scale, per-client inbox queues that make offline delivery and receipts honest, and the at-least-once-plus-dedup construction behind 'the message always arrives, exactly once.'"
essential: true
---

# 💬 Design WhatsApp

> **Prerequisites:** [Design a News Feed](/synapse/system-design-from-first-principles/case-studies/news-feed), [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials) | **You'll be able to:** defend a WebSocket-first API and walk the connection-routing ladder (load balancer → queue-per-user → consistent hashing → pub/sub), saying why each rung fails or holds; explain what *"sent / delivered"* receipts commit to; construct effectively-exactly-once delivery from at-least-once redelivery plus idempotent dedup.

---

## 🤷 Why Bother?

*"Design WhatsApp,"* or Messenger, or Telegram; interviewers use them interchangeably. Users send messages, one-to-one and in groups. Messages arrive fast when the recipient is online, and wait when they're not.

This is our fourth run of [the delivery framework](/synapse/system-design-from-first-principles/foundations/the-interview-at-10000-feet), and it breaks an assumption the first three never questioned. The [URL shortener](/synapse/system-design-from-first-principles/case-studies/url-shortener), [Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster), and the [news feed](/synapse/system-design-from-first-principles/case-studies/news-feed) are all request/response systems. A stateless server answers whoever asks, then forgets them.

Here, the *server* must start the delivery. A message for you has to find the one machine, out of hundreds, that currently holds your connection. State moves into the serving machines, and that change drives everything interesting in this design.

**Functional requirements**:

1. Users can start group chats with several participants, up to **100**. A 1:1 chat is just the case with 2 participants, so design the general case once.
2. Users can send and receive messages.
3. Users receive messages sent while they were offline, held for up to **30 days**.
4. Users can send and receive media in messages.

*Out of scope*: audio/video calling, business interactions, registration and profile management. (The real product allows bigger groups. 100 is this brief's cap, and it will turn out to matter.)

**Non-functional requirements, with numbers**:

1. Messages reach online users with **low latency, < 500 ms**.
2. **Guaranteed deliverability.** Messages reach users eventually, no matter what.
3. **Billions of users**, high throughput.
4. Messages stay on central servers **no longer than necessary**.
5. The system survives failures of individual components.

*Out of scope*: a full treatment of security, plus spam and scraping prevention. The first exclusion matters here, because WhatsApp is famously end-to-end encrypted. A short section at the end of the deep dives covers what that changes for the server. It's less than you'd think, and that's the point.

Notice the tension between requirements 1 and 2. *Fast* delivery and *guaranteed* delivery need different machines: a quick path over an open socket, and durable storage that survives every failure along the way. This design's central trick is refusing to make one mechanism do both jobs. And requirement 4 is a real constraint, not decoration. It will end up dictating that delivery *deletes*.

---

## 💡 Intuition first

Build it the way every previous case study would suggest: with HTTP. `POST /chats/{id}/messages` sends a message. And to receive one... there's the crack. HTTP works in one direction: the client asks, and the server answers.

But the recipient didn't ask for anything. So the naive design has every client **poll** every few seconds, and the server answers *"nothing new"* almost every time. It's like walking to your mailbox every five seconds, all day, in case a letter has arrived.

Two things kill it:

- **Latency.** With 5-second polling, the *average* message waits 2.5 seconds before its recipient even asks. To hit 500 ms, hundreds of millions of clients would have to poll more than once a second.
- **Waste.** DDIA names the problem precisely. The more often you poll, the smaller the share of polls that return anything, so the overhead climbs <abbr title="[ch. 12 p. 489]">[i]</abbr>. A chat app that needs 500 ms sits at the ruinous end of that curve.

DDIA describes a messaging system as one where a producer sends a message and the system **pushes** it to consumers. It exists because polling doesn't work for low delays <abbr title="[ch. 12 p. 489]">[i]</abbr>. WhatsApp *is* a messaging system whose producers and consumers are people.

So reverse the direction. Keep one connection open per client, and let the server push a message down it the moment the message exists. [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials) introduced the tool: a **WebSocket**, a long-lived, two-way channel over one TCP connection. (A plain TLS socket would do just as well.) What matters is that *the server can send without being asked*.

That decision has a price, and the price is the rest of this design: an open socket is **state**. Stateless HTTP servers can handle any request on any machine. Socket servers can't. The message for Bob must reach the specific machine holding Bob's connection.

---

## ⚙️ How it works

### 🧱 Core entities

You need four, and candidates reliably forget one of them:

- **User** — an account.
- **Chat** — a conversation with 2–100 participants.
- **Message** — sender, chat, content, and (we'll earn this later) a per-chat sequence number.
- **Client** — a *device*. One user may run WhatsApp on a phone, a tablet, and a laptop. Each holds its own socket and its own delivery state. It becomes essential in deep dive #2, because *"delivered"* is a fact about a device.

### 🔌 The API: a WebSocket contract, not REST

Every previous case study wrote `GET` and `POST` endpoints. Here, the honest interface is the set of **commands exchanged over the socket**. Both sides send, and both sides acknowledge:

```
// client → server
createChat        { participantIds }            → chatId
sendMessage       { chatId, clientMessageId, content }  → ack {messageId, seq}
getAttachmentTarget { chatId }                  → presigned upload URL
addUser / removeUser { chatId, userId }
ack               { messageId }                 // "this device has the message"

// server → client (pushed, unprompted — the reason WebSockets exist here)
newMessage        { messageId, chatId, seq, sender, content }
chatUpdated       { ... }
receiptUpdate     { messageId, status }
```

Two details in this contract carry the design:

- **`sendMessage` carries a message ID generated by the client.** A retry after a timeout is then recognized as a duplicate, not a second message. That's the sender's half of a construction we complete in deep dive #2.
- **Every push from server to client expects an ack back.** It isn't obvious, but it's crucial, and DDIA explains why. A TCP acknowledgment only proves that the remote *kernel* (the operating system) received the bytes. The app may crash before it handles them. So real receipt needs a positive response from the application itself <abbr title="[ch. 9 p. 349]">[i]</abbr>. The ack command is that response, and the delivery machinery below is built on it.

### 🗺️ High-level architecture

Start with a single server. For infrastructure problems, make the mechanics work on one machine before you scale, because designs that start with scale back you into corners.

One chat server holds every socket and keeps an in-memory map, `userId → connection`. Storage is a key-value store (DynamoDB) with four tables:

- **Chat**.
- **ChatParticipant**, keyed on `chatId, participantId`, plus a secondary index the other way. So *"who's in this chat"* and *"which chats am I in"* are each one lookup.
- **Message**.
- **Inbox**, the table that does the real work: one row per *undelivered message per recipient client*.

Sending a message:

1. The sender's socket delivers `sendMessage`.
2. The server looks up the chat's participants.
3. In one transaction, it writes the Message and an Inbox row for each recipient client. Only then does it acknowledge the sender with the final message ID. *"Sent"* *means* this transaction committed.
4. It pushes `newMessage` down each connected recipient's socket.
5. When a client acks, the server deletes that client's Inbox row.

Nothing happens at step 4 for offline recipients, so their Inbox rows wait. When a client reconnects, it drains its Inbox. The server replays every remaining row as `newMessage` and deletes each one on ack. A scheduled job deletes anything older than 30 days.

So functional requirement 3 and non-functional requirement 4 are one mechanism seen from two sides. Delivery *is* deletion, and the server holds a message exactly as long as necessary.

**Media takes a different road:**

- The client asks for a presigned URL (`getAttachmentTarget`), which is a temporary, signed permission to upload one object.
- It uploads the file **directly to blob storage**, so chat servers never touch the bytes.
- It sends the resulting URL as ordinary message content.
- Recipients download with presigned GETs, and the files expire after 30 days.

This design explicitly declines a [CDN](/synapse/system-design-from-first-principles/building-blocks/cdn-and-edge). With at most 100 recipients per attachment, too few people read each file to justify one. That's the opposite of the URL shortener, where thousands of reads per write made caching the whole game.

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  data:   {style: {fill: "#ffedd5"; stroke: "#ea580c"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}
alice: "Alice's phone" {class: client}
bob: "Bob's laptop" {class: client}
lb: "L4 load balancer\n(raw TCP pass-through\nfor WebSockets)" {class: edge}
csA: "Chat server A\nuserId → socket map" {class: svc}
csB: "Chat server B\nuserId → socket map" {class: svc}
ps: "Redis Pub/Sub\none topic per userId" {class: async}
db: "Chat store\nChat · Participant ·\nMessage · Inbox" {class: data}
blob: "Blob storage\nattachments, 30-day TTL,\npresigned URLs" {class: data}
alice -> lb: "wss:// (persistent)"
lb -> csA
bob -> lb: "wss:// (persistent)"
lb -> csB
csA -> db: "1 · txn: Message +\nInbox row per client"
csA -> ps: "2 · publish to each\nrecipient's topic"
ps -> csB: "3 · subscribed servers\nreceive"
csB -> bob: "4 · push newMessage;\nack deletes Inbox row" {style.stroke-dash: 3}
alice -> blob: "media: direct upload\nvia presigned URL" {style.stroke-dash: 3}
```

The load balancer works at **L4** (raw TCP), not L7 (HTTP). A WebSocket is a long-lived TCP connection, so the balancer picks a server once, at connect time, and then gets out of the way. The purple box, Redis Pub/Sub, answers a problem that a single server doesn't have yet. That's deep dive #1; the drawing shows the final answer.

---

## 🤿 Deep dives

### 🔌 Persistent connections at billions of users — routing a message to a socket

First, the numbers that make a single server impossible. With 1 billion users, roughly **200 million connected at once** is a reasonable estimate. WhatsApp's famous historical figure, from a purpose-built system written in Erlang, was **1–2 million connections per host** `[web: WhatsApp blog; High Scalability]`. Even that means **hundreds of chat servers**.

(Rule of thumb, not from source: plan for tens of thousands to low hundreds of thousands per ordinary server. Memory per connection, file descriptors, heartbeats, and TLS state all add up. Either way, you need a fleet, not a machine.)

**Now one assumption breaks silently.** Alice's socket lands on server A, and Bob's on server B. Alice's `sendMessage` arrives at A, which checks its in-memory map for Bob and doesn't find him. The servers share storage, but **they don't share sockets**. The message sits safely in Bob's Inbox, and *nothing will push it to him* until his server hears about it.

This is the routing problem. A ladder of four rungs solves it, and each failure teaches what the next rung must provide.

**Rung 1: just add servers behind the load balancer.** This is broken outright. The balancer chooses where *connections* live. It gives senders no way to reach the server that holds the *recipient's* connection.

**Rung 2: a queue per user.** The instinct is sound: *"Bob needs a mailbox that follows him."* So candidates reach for Kafka, with one topic per user, read by whichever server holds Bob's socket. Arithmetic kills it. Kafka isn't built for billions of topics. At an estimated **50 KB of overhead per topic**, you'd need tens of terabytes of bookkeeping before the first message flows. The deeper reason is that log-based brokers scale by splitting topics into partitions and assigning each one whole to a consumer <abbr title="[ch. 12 pp. 496–497]">[i]</abbr>. That suits a few topics with huge throughput. We're asking for billions of topics with tiny throughput.

**Rung 3: [consistent hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing), so each user has a known server.** Make placement *predictable*. Hash each user ID onto a ring of chat servers, keep the list of servers in a coordination service (ZooKeeper or etcd), and connect each user to the server that owns their part of the ring. Now any server can work out where Bob lives and call it directly. This *works*, and it has real costs:

- Every chat server needs a connection to every other one, which pushes you toward a few large servers.
- **Every change to the fleet moves users.** They must migrate without all reconnecting at once. During the handoff, messages must go to both the old and new owner, so nothing is dropped.

**Rung 4: pub/sub, where the subscription is the registry (our choice).** Redis Pub/Sub keeps a lightweight in-memory map from topics to subscribers.

1. When Bob's socket lands on server B, B subscribes to the topic `bob`.
2. When any server accepts a message for Bob, it publishes to `bob`.
3. Redis forwards it to the subscribers, and B pushes it down Bob's socket.

It works like a radio call sign. You don't need to know where Bob is; you call on his channel, and whoever is with him hears it. Nobody computes Bob's location. *The subscription itself is the answer*, and it updates as a side effect of connecting. Any server can hold any user again, and growing the fleet no longer moves people around.

**The catch is well known: Redis Pub/Sub is at-most-once.** If nobody is listening when you publish (Bob is offline, or his server is restarting), the message is simply gone from this layer.

That's *fine*, because durability never lived there. The Inbox row was committed before the publish. A delivery that misses the socket is retried from the Inbox on reconnect, and a periodic check of the Inbox catches short gaps too.

DDIA describes the trade we're making. Durability costs writes and waiting, while tolerating some loss buys throughput and latency <abbr title="[ch. 12 p. 490]">[i]</abbr>. So use the cheap, lossy thing for the fast path, and pay for durability exactly once, in storage.

Rung 4 has two costs of its own. Each message takes an extra hop through Redis, a few milliseconds. And the web of connections doesn't disappear; it moves to between chat servers and Redis nodes.

**What fails first as this grows?** Not steady throughput, but *everyone reconnecting at once*. When one chat server dies, hundreds of thousands of clients or more dial back in together. Each one takes the expensive path: TLS handshake, subscribe, drain the Inbox. Rung 3's rebalancing has the same hazard. The production section returns to it, because deploys trigger it deliberately.

### 📬 Offline delivery, receipts, and ordering — what the system actually promises

**The Inbox is a durable message queue for each client.** It matches [the classic broker model](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers) closely. DDIA describes traditional brokers as databases optimized for message streams. They hold messages until a consumer acknowledges them, then **delete on ack**, which makes them unsuitable for long-term storage <abbr title="[ch. 12 pp. 491–492]">[i]</abbr>. Here, that *"unsuitability"* gives us requirement 4 for free. Acknowledged messages vanish immediately, and the rest age out at 30 days. We didn't fight the limitation; we hired it.

**It's per *client*, not per user.** This is where the Client entity pays off. Your phone acknowledged a message, but your laptop, asleep in a bag, did not. A per-user inbox would call the message delivered and delete it, and the laptop would never see it. So:

- a Clients table maps each user to their devices (this design caps them at ~3);
- the send transaction writes one Inbox row *per recipient client*;
- each device acks and drains independently.

Routing doesn't change. Servers still subscribe to the *user's* topic, and push to whichever of that user's sockets they hold.

**What the ticks promise.** A receipt is honest only when it's tied to an event that a machine can check:

- **Sent (one tick):** the server acknowledged the sender, so *the Message + Inbox transaction committed*. It doesn't mean *"Bob has it."* It means *"the system can no longer lose it."*
- **Delivered (two ticks):** the recipient's app sent back its ack. Nothing less counts, not the TCP write and not the publish, because a kernel holding bytes proves nothing about the app <abbr title="[ch. 9 p. 349]">[i]</abbr>. In a group, delivery is a *set* of facts, per participant and per device, which the sender's app combines.
- **Read:** the same machinery, one level up. The client sends a read event when the message appears on screen. (This is our extension of the mechanism; the ack pipe carries a different verb.)

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice (sender)
    participant SA as Chat server A
    participant DB as Message + Inbox store
    participant PS as Redis Pub/Sub
    participant SB as Chat server B
    participant B as Bob's client
    A->>SA: sendMessage {chatId, clientMessageId, content}
    SA->>DB: txn — Message + Inbox row per recipient client
    SA-->>A: ack {messageId, seq} — sent ✓
    SA->>PS: publish to Bob's topic
    alt Bob online
        PS->>SB: forward to subscriber
        SB->>B: push newMessage
        B->>SB: ack (application-level)
        SB->>DB: delete Bob's Inbox row
        SB->>PS: publish receipt to Alice's topic
        PS->>SA: forward receipt
        SA->>A: receiptUpdate — delivered ✓✓
    else Bob offline
        Note over PS: no subscriber — publish lost (at-most-once, by design)
        Note over DB: Inbox row survives, up to 30 days
        B->>SB: (days later) connect + drain Inbox
        SB->>B: replay newMessage
        B->>SB: ack
        SB->>DB: delete Inbox row → receipt flows to Alice as above
    end
```

**Ordering, honestly.** First, refuse the trap. A distributed system like this has **no global order**, and this design doesn't need one. DDIA states exactly what you can get from a log-based broker: total order *within* a partition, and none across partitions <abbr title="[ch. 12 pp. 496–497]">[i]</abbr>. Events that must stay in order need to share an ordering key <abbr title="[ch. 12 p. 498]">[i]</abbr>.

People perceive order within a **conversation**, so the chat is our ordering key. The server gives each message an increasing **per-chat sequence number** when it commits. Clients display messages by sequence, not by arrival. It works like page numbers. Drop the pages, and you can still put them back in order.

Why sequence numbers and not timestamps? Candidates get this wrong under pressure:

- *You can't trust client clocks.* You don't control the devices, and some users set their clocks wrong on purpose <abbr title="[ch. 9 p. 361]">[i]</abbr>.
- *Even server clocks can't order events.* Network round trips limit how accurately NTP (the protocol that sets computer clocks) can work <abbr title="[ch. 9 p. 364]">[i]</abbr>. In DDIA's worked example, clocks less than 3 ms apart still give a later write the *smaller* timestamp <abbr title="[ch. 9 pp. 362–363]">[i]</abbr>. The safe tool is a **logical clock**, a counter that captures only relative order <abbr title="[ch. 9 p. 364]">[i]</abbr>. A per-chat sequence number is exactly that.
- *Sequence survives redelivery.* An unacknowledged message can be delivered again after newer ones <abbr title="[ch. 12 p. 494]">[i]</abbr>. By arrival order, the conversation scrambles. By sequence, it repairs itself.

**The guarantee stops at the edge of the chat.** Alice posts *"check the group"* in your 1:1 chat, and you see it before the group message it refers to. The answer arrives before the question. DDIA covers this under **consistent prefix reads**, and it's natural here, because separate chats have no order between them <abbr title="[ch. 6 pp. 213–214]">[i]</abbr>. This design accepts it rather than pay for ordering across chats. The second question at the end works through why that's the right trade.

**Building [exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once).** Requirement 2 says messages arrive. Users also expect them *once*. Here's the hard case. Bob's client receives a message and acks it, but server B crashes between the push and the Inbox delete. On reconnect, the row is still there, so the message replays. That's not a bug. A missing ack *must* trigger redelivery, or crashes lose messages <abbr title="[ch. 12 p. 493]">[i]</abbr>. TCP won't save you, because it removes duplicates only inside one connection, and a reconnect is a new connection <abbr title="[ch. 9 p. 349]">[i]</abbr>.

So delivery is unavoidably **at-least-once**, and the duplicate must die at the edges:

- **At the receiver.** Every message carries a unique ID, and the client remembers recently seen IDs. It acks a repeated ID but doesn't show it. That's an **idempotent** receive <abbr title="[ch. 12 p. 528]">[i]</abbr>.
- **At the sender.** Alice's `sendMessage` times out. The send may have succeeded with only the ack lost, and she can't tell the difference <abbr title="[ch. 9 p. 348]">[i]</abbr>. Her client retries with the same `clientMessageId`, and the server recognizes the duplicate instead of committing it twice.

Together, at-least-once transport and idempotent endpoints give you exactly-once *semantics*. DDIA prefers the more honest term *"effectively-once,"* because processing may repeat while the *effect* lands once <abbr title="[ch. 12 p. 527]">[i]</abbr>. Here users would notice every failure, one duplicate *"I love you"* at a time.

### 👥 Group chat fan-out — write amplification with a product-shaped safety valve

A group message is a fan-out event, and the arithmetic resembles the [news feed's](/synapse/system-design-from-first-principles/case-studies/news-feed), with one decisive difference at the extreme. One `sendMessage` to a full 100-person group becomes:

- **1** Message row;
- up to **99** recipient Inbox writes, or up to ~**300** with 3 devices each, all inside the send transaction;
- up to 99 publishes and socket pushes on the fast path.

So the writes multiply by group size × devices. The transaction suffers most. Its cost and its chance of failure grow with the number of participants, and the server can't acknowledge *"sent"* until it commits.

**One practical limit: 300 rows won't fit in one DynamoDB transaction**, which holds at most 100 actions `[web: DynamoDB TransactWriteItems]`. You have two ways around it. Write one Inbox row per *user*, and track each device's ack inside it. (A full group then takes 1 Message row plus 99 Inbox rows, exactly 100.) Or commit the Message first, fan out the Inbox rows from a durable queue, and let *"sent"* mean that the message and its fan-out job are safe.

**Compare that with the news feed.** There, push met accounts with 100M followers, so the design went hybrid: push for the many, pull for the huge. Here, **a product decision caps the multiplier at 100**, and that cap does structural work. It makes pure push workable, with no hybrid machinery, no celebrity path, and no merging at read time.

The lesson carries over to other designs. **An architecture that fans out on write lives or dies by the largest fan-out, and a product limit is a legitimate engineering tool for capping it.** The news feed couldn't cap followers, because unlimited reach was the product. A chat app can cap group size, because a huge group is a different product (a broadcast).

When an interviewer raises the limit, *"what if groups had 10,000 members?"*, they're asking whether you noticed that the cap was holding things up. At that size, the celebrity problem is back, and so are its answers. Move delivery off the synchronous path, or stop writing per-recipient state and pull at read time. (Rule of thumb, not from source.)

The multiplication also runs *backwards*. A message to N participants sends back about N delivered receipts and N read receipts. Real messengers may batch or slow them down. (That's our arithmetic and a rule of thumb.)

**A short, honest note on end-to-end encryption.** We scoped cryptography out, so this stays at the architecture level. End-to-end encryption (E2EE) means clients encrypt messages so the servers can't read them. The striking fact is how little of this design that changes. Look at what each mechanism uses:

- Routing needs the user ID and chat ID.
- The Inbox needs the recipient client and message ID.
- Ordering needs the chat's sequence number.
- Receipts need message IDs and statuses.

**None of it reads content.** The chat server was already a store-and-forward system for payloads it has no reason to open, like a mail carrier handling sealed envelopes. E2EE just makes that formal. The server gives up every feature that touches content (search, content-based moderation, previews) and keeps everything in this lesson.

Exchanging keys, changing keys when group members come and go, and managing keys across several devices are all real, hard problems outside this lesson. In the interview, name that boundary rather than improvising past it.

Here is the whole design as a **walkthrough**, in three boards rather than one picture: the system in
context, its containers, and the code level inside a chat server. Click any box with a link badge to go
down a level. The ◀ ▶ ⌂ controls and the board menu take you back out.

```d2 boards name="c4-whatsapp" root="System Context"
direction: right

classes: {
  async:  { style: { fill: "#f3e8ff"; stroke: "#9333ea"; font-color: "#581c87" } }
  client: { style: { fill: "#f3f4f6"; stroke: "#6b7280"; font-color: "#111827" } }
  data:   { style: { fill: "#ffedd5"; stroke: "#ea580c"; font-color: "#7c2d12" } }
  edge:   { style: { fill: "#dbeafe"; stroke: "#2563eb"; font-color: "#1e3a8a" } }
  svc:    { style: { fill: "#dcfce7"; stroke: "#16a34a"; font-color: "#14532d" } }
}

user: "User\n[Person]" {
  class: client
  shape: person
}

sys: "WhatsApp\n[Software System]" {
  class: svc
  link: layers.container
}

user -> sys: "WebSocket: send, receive, receipts"

layers: {
  container: {
    direction: down

    user: "User\n[Person]" {
      class: client
      shape: person
    }

    lb: "L4 load balancer\n[L4 / TCP]" {
      class: edge
    }

    chat: "Chat servers\n[Python · WebSockets]" {
      class: svc
      link: _.layers.code
    }

    pubsub: "Pub/sub bus\n[Redis pub/sub]" {
      class: async
      shape: queue
    }

    inbox: "Inbox store\n[Wide-column store]" {
      class: data
      shape: cylinder
    }

    blob: "Media store\n[Object storage]" {
      class: data
      shape: cylinder
    }

    lb -> chat: "pinned WebSocket traffic"
    chat -> pubsub: "publish to recipient channel"
    pubsub -> chat: "deliver to the socket holder"
    chat -> inbox: "write-then-delete-on-ack · drain on reconnect"
    user -> blob: "presigned media upload / download"
  }

  code: {
    direction: down

    chat: "Chat servers\n[Python · WebSockets]" {
      class: svc

      connection_registry: "ConnectionRegistry" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/04-whatsapp/domain/connection_registry.py"
      }
      message_router: "MessageRouter" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/04-whatsapp/domain/message_router.py"
      }
      receipt_tracker: "ReceiptTracker" {
        class: svc
        link: "https://github.com/ani2fun/system-design-guide/blob/main/_proof-of-concepts/07-case-studies/04-whatsapp/domain/receipt_tracker.py"
      }
    }

    pubsub: "Pub/sub bus\n[Redis pub/sub]" {
      class: async
      shape: queue
    }

    inbox: "Inbox store\n[Wide-column store]" {
      class: data
      shape: cylinder
    }

    chat.message_router -> chat.connection_registry: "where is the recipient?"
    chat.receipt_tracker -> chat.message_router: "receipt = reverse message"
    pubsub -> chat: "deliver to the socket holder"
    chat.message_router -> pubsub: "publish(recipient)"
    chat.message_router -> inbox: "write first (delete on ack)"
  }
}
```

### 🛠️ Hands-on: run this design

A **runnable implementation** lives at `_proof-of-concepts/07-case-studies/04-whatsapp/` in the book's repository. It runs **two** FastAPI WebSocket chat servers over one Redis. Its three classes (`ConnectionRegistry`, `MessageRouter`, `ReceiptTracker`) match the code board above one for one.

```bash
cd _proof-of-concepts/07-case-studies/04-whatsapp
./run            # build + start redis + chat1 (8351) + chat2 (8352)
./run test       # mypy --strict + WebSocket smoke
./run stop
```

`./run test` proves the two hard parts over real WebSockets:

- **Delivery across servers.** `alice` on **chat1** messages `bob` on **chat2**. chat1 can't see bob's socket. It looks him up in a presence store and publishes to chat2's channel, and chat2 delivers the message. A **delivered** receipt comes back the same way. (This is a small variation on the lesson: the demo uses one channel per *server* and a lookup, rather than one topic per *user*.)
- **Delivery to someone offline.** A message to an *offline* `carol` goes into her inbox, and **drains onto her socket when she reconnects**.

Write to the inbox first, and delete on ack. That's what lets a delivery survive a missing socket.

---

## 🧱 Component reference

<details>
<summary>10 components — what each one owns, the invariant it protects, and where it breaks</summary>

### 👤 User
`Actor` · `Human · WebSocket`

The **User** breaks the pattern of every previous case study. Users don't just make requests; they're **conversation partners**. They receive as much as they send, and they never asked for what they receive. HTTP has no verb for that, so this actor connects over a persistent WebSocket.

**Responsibilities**

- Hold one long-lived `wss://` connection per *device*. One user may have a phone, a tablet, and a laptop, each with its own socket and delivery state.
- Send messages with a **message ID generated by the client**, so a retry after a timeout is recognized as a duplicate.
- **Ack every push** from the application. That ack, not the TCP write, is what *"delivered"* means. Ignore repeated IDs.
- Upload and download media directly from blob storage with presigned URLs, so chat servers never touch the bytes.

The defining property of this actor is that **they may be offline for days.** The Inbox exists because a message to a powered-off phone must survive until that phone returns.

**Where it breaks.** Users are the reason delivery is at-least-once. Their networks die mid-ack, their apps crash after receiving, and you can't trust their clocks. The design answers each problem at the edge, with idempotent receives, redelivery from the Inbox, and sequence numbers from the server.

### 🏢 WhatsApp
`System` · `Persistent connections · store-and-forward`

**WhatsApp** is a real-time messaging system: two-way delivery, offline inboxes, and receipts, for billions of users. In structure, it's a **store-and-forward system for payloads it has no reason to open**. Every mechanism inside uses only metadata (user IDs, chat IDs, message IDs, sequence numbers). That's why end-to-end encryption changes almost nothing here.

**Responsibilities**

- Deliver a message within ~500 ms when both people are online, by *pushing* down an open socket. Polling that often is ruinously wasteful.
- Hold undelivered messages durably (up to 30 days) for offline recipients, and drain them on reconnect.
- Drive the sent → delivered → read receipts, each tied to an event that a machine can check.
- Move media as opaque, encrypted files, outside the message path.

The decisive fact is that WebSockets make the connection **state**. Stateless HTTP servers can handle any request anywhere; socket servers can't. The message for Bob must reach the specific machine holding Bob's socket. The L4 balancer, the pub/sub bus, and the Inbox all follow from that one decision.

**Where it grows.** You buy durability and speed separately. The Inbox transaction makes *"sent"* true. The lossy pub/sub hop makes delivery fast. The client's ack and duplicate check turn at-least-once delivery into an effectively-once conversation. Group fan-out stays manageable only because groups are capped at 100, a product decision doing structural work.

### 🛃 L4 load balancer
`Load balancer` · `L4 / TCP`

The **L4 load balancer** is the front door for every persistent connection. What stands out is what it *doesn't* do. It works at layer 4 and passes raw TCP through, rather than reading HTTP at layer 7.

**Responsibilities**

- Pick a chat server **once, at connect time**, for each incoming `wss://` connection.
- Then get out of the way. The WebSocket stays on its chat server for the connection's whole life.

Why L4 and not L7? An L7 balancer reads and routes individual HTTP requests. A WebSocket has none; it's one long-lived TCP connection carrying data both ways. The design depends on a stable place where the recipient's socket can be found. The balancer's job here is placement, not routing.

One consequence is worth saying out loud: this balancer does **not** solve message routing. It decides where *connections* live, and it gives senders no way to reach the server holding the *recipient's* connection. That's rung 1 of the ladder, and it's why the pub/sub bus exists.

**Where it breaks.** Everyone reconnecting at once. When a chat server dies, or a deploy drains one, all its orphaned clients dial back in through here together. Each takes the expensive path: TLS handshake, subscribe, drain the Inbox. The balancer must spread that crowd, not concentrate it.

### ⚙️ Chat servers
`Service` · `Python · WebSockets`

The **Chat servers** hold every persistent WebSocket and do the design's defining work: getting each message to the recipient's socket, *wherever that socket lives*. Each server keeps an in-memory map, `userId → connection`, for its own sockets. WhatsApp historically ran 1–2 million connections per host on a purpose-built Erlang system. Even at that density, you need a fleet of hundreds.

**Responsibilities**

- Accept `sendMessage`, commit the Message and the Inbox rows in one transaction, and only then ack the sender. *"Sent"* *means* that commit.
- Deliver. Push to a local socket if the recipient is here; publish to their channel otherwise. If nobody can receive the message now, the Inbox row carries it.
- When a client acks, delete its Inbox row and send the receipt back to the sender.

Three classes carry that flow, and the runnable demo has the same three:

```mermaid
classDiagram
    class ConnectionRegistry {
        +register(user_id, socket)
        +unregister(user_id)
        +locate(user_id) Socket
    }
    class MessageRouter {
        +route(msg)
    }
    class ReceiptTracker {
        +on_sent(message_id)
        +on_delivered(message_id)
        +on_read(message_id)
    }
    MessageRouter --> ConnectionRegistry : where is the recipient?
    ReceiptTracker --> MessageRouter : receipt = reverse message
    note for MessageRouter "route(): local socket if the recipient is here ·\npublish to the recipient's channel if elsewhere ·\nInbox is the surviving copy when nobody holds a socket"
```

Each class matches a file under `_proof-of-concepts/07-case-studies/04-whatsapp/domain/`.

**Where it breaks.** Not on steady throughput, but on **everyone reconnecting at once**. One server dying orphans all its sockets, and they all dial back in: TLS handshake, subscribe, Inbox drain. Deploys trigger this deliberately, so draining a chat server is a routine you must design.

### 🧩 ConnectionRegistry
`Code` · `Python`

**ConnectionRegistry** knows which user's socket lives on which chat server *right now*. It holds each server's in-memory `userId → connection` map. In the design, registering a user also subscribes this server to that user's pub/sub topic, and that side effect is what makes lookups across servers work.

**Responsibilities**

- `register(user_id, socket)`: record the connection, and subscribe to the user's channel so messages from other servers arrive here.
- `unregister(user_id)`: drop the mapping and the subscription on disconnect.
- `locate(user_id)`: the lookup that **every delivery starts with**. It returns the local socket if this server holds the recipient. Otherwise it returns nothing, and the router goes remote.

**The invariant it maintains:** every delivery consults the registry first, and its state changes only as a side effect of connecting and disconnecting. Nobody ever computes or assigns where a user goes. That's rung 4 of the ladder: the subscription *is* the registry, so growing the fleet doesn't move users around.

**Where it breaks.** The map is deliberately volatile. A crash forgets every socket the server held. That's safe only because durability lives in the Inbox. The risk is the gap between a disconnect and the next `register`. Messages published in that gap find no subscriber and vanish from the pub/sub layer, and the Inbox drain catches them later. See `_proof-of-concepts/07-case-studies/04-whatsapp/domain/connection_registry.py`.

### 🧩 MessageRouter
`Code` · `Python`

**MessageRouter** owns `route(msg)`, the decision at the heart of the chat server. It tries three paths, cheapest first.

**Responsibilities**

- **Local:** ask `ConnectionRegistry.locate()`. If the recipient's socket is on *this* server, push `newMessage` straight down it.
- **Remote:** otherwise, publish to the recipient's channel. Whichever chat server holds the socket is subscribed, and delivers.
- **Nobody:** if no server holds a socket, the message waits in the recipient's Inbox, where it was committed before any delivery was attempted.

**The invariant it maintains:** delivery is **at-least-once, never at-most-once.** The router may push a message twice. If the server crashes between the push and the Inbox delete, the message must replay, or crashes would lose messages. But the router never silently drops one, because the durable Inbox write comes before every delivery attempt.

The duplicate dies at the client, which acks a repeated ID but doesn't show it. That combination is what the lesson calls **effectively-once**: the *effect* lands once even when processing repeats. The router doesn't try to be smarter, because exactly-once transport isn't available.

**Where it breaks.** Groups multiply it. One message to a 100-person group means up to ~99 publishes and ~300 Inbox rows, all from one `route()` call. The product's cap on group size keeps that loop limited. See `_proof-of-concepts/07-case-studies/04-whatsapp/domain/message_router.py`.

### 🧩 ReceiptTracker
`Code` · `Python`

**ReceiptTracker** drives the sent → delivered → read ticks, with almost no machinery of its own. Its insight is that **a receipt is just a tiny message going the other way.** To tell Alice that her message was delivered, publish a `receiptUpdate` to *Alice's* channel and let the same `MessageRouter` carry it. You need no second delivery system.

**Responsibilities**

- `on_sent(message_id)`: show one tick when the Message + Inbox transaction commits. *"Sent"* means *the system can no longer lose it*, not *"the recipient has it."*
- `on_delivered(message_id)`: show two ticks when the recipient app's **own ack** arrives. Nothing less counts, because TCP holding the bytes proves nothing about the app.
- `on_read(message_id)`: the client sends a read event when the message appears on screen, and the same pipe carries it back.

**The invariant it maintains:** every tick is tied to an **event that a machine can check**: a transaction commit, an application ack, a display event. It never infers a receipt from the success of a lower layer.

**Where it grows.** Fan-out runs backwards here. A message to N group participants sends about N delivered and N read receipts back to the sender, so real messengers may batch them. In a group, *"delivered"* is a *set* of facts per participant and per device, which the sender's app combines. See `_proof-of-concepts/07-case-studies/04-whatsapp/domain/receipt_tracker.py`.

### 🚌 Pub/sub bus
`Event bus` · `Redis pub/sub`

The **Pub/sub bus** answers a question that the chat servers can't: *who holds Bob's connection right now?* Its trick is that nobody ever computes the answer. **The subscription itself is the registry.** When Bob's socket lands on server B, B subscribes to the topic `bob`. When any server accepts a message for Bob, it publishes to `bob`, and Redis forwards it to whoever is subscribed. Any server can hold any user, and growing the fleet doesn't move people around.

**Responsibilities**

- Keep a lightweight in-memory map from each user's topic to the chat servers subscribed to it, updated as clients connect and disconnect.
- Forward each published message to the subscribers. This adds a hop of a few milliseconds.

The lesson rejects two alternatives. A Kafka topic per user drowns in overhead (~50 KB × billions of users), because log brokers suit a few huge topics, not billions of tiny ones. Consistent hashing works, but every change to the fleet becomes a delicate migration of users.

The catch is that Redis Pub/Sub is **at-most-once**. If nobody is subscribed when you publish, the message is gone *from this layer*. That's fine, because the Inbox row was committed before the publish, and a reconnect drains it. Use the cheap, lossy thing for the fast path, and pay for durability exactly once, in storage.

**Where it breaks.** The web of connections doesn't disappear; it moves to between chat servers and Redis nodes. And a brief gap between a publish and a subscribe silently drops the push, which is why a periodic check of the Inbox backs up this bus.

### 🧱 Inbox store
`Wide-column store` · `Wide-column store`

The **Inbox store** is where durability lives. It's the only place in the design that promises a message won't be lost. It's a durable message queue per *client*, with one row per undelivered message per recipient device. The send transaction writes the rows, and that commit is what the sender's *"sent"* tick means. A row is **deleted the moment the device acks**.

**Responsibilities**

- Hold one Inbox row per recipient *client*. It's per device, not per user, because your phone acking a message says nothing about the laptop asleep in a bag.
- Survive a recipient who is offline for days. On reconnect, the client drains its rows as replayed `newMessage` pushes, and each is deleted on ack.
- Delete anything unacknowledged after 30 days.

This is the classic message-broker model: hold until acknowledged, delete on ack, and don't use it for long-term storage. Here, that limitation *is* the requirement. The server holds a message exactly as long as necessary. Delivery **is** deletion.

Deleting on ack is also half of the exactly-once construction. If the server crashes between the push and the delete, the row survives and the message replays. The client's check for repeated message IDs absorbs the duplicate.

**Where it grows.** With group size. One message to a full 100-person group writes up to ~300 rows (99 recipients × ~3 devices). The 100-member cap keeps that limited, but it still exceeds what one DynamoDB transaction can hold, so see the fan-out section for ways around that.

### 🪣 Media store
`Object storage` · `Object storage`

The **Media store** holds attachments as **opaque encrypted files**. Its defining property is that the chat servers never touch the bytes. Media takes a different road from messages entirely.

**Responsibilities**

- Receive uploads directly. The client asks the chat server for a presigned upload URL (`getAttachmentTarget`), uploads the file **here**, and sends the resulting URL as ordinary message content.
- Serve downloads to recipients through presigned GETs.
- Expire files after 30 days, matching the Inbox.

Why opaque? With end-to-end encryption, clients encrypt content that servers *cannot* read. Attachments already worked that way, because the message path only ever carried a URL. Routing, the Inbox, ordering, and receipts all use only metadata, so this container can hold encrypted data without anything else changing.

There's no CDN. With at most 100 recipients per attachment, too few people read each file to justify one. That's the exact opposite of the URL shortener, where thousands of reads per write made caching the whole game.

**Where it grows.** Media dominates the bytes, while messages dominate the operations. Text messages are tiny and frequent. Media files are large, and people read each one a limited number of times. Keeping the two on separate paths lets you size each for its own shape.

</details>

## ⚖️ Trade-offs

The connection-routing ladder is the decision that defines this design:

| Option | Gives you | Costs you | Use when |
| --- | --- | --- | --- |
| **Load balancer only** | Zero routing machinery | Undeliverable messages — no path from sender's server to recipient's socket | Never past one host; the broken baseline that reveals the problem |
| **Queue per user** (Kafka topic per userId) | Durable mailbox that follows the user | ~50 KB/topic × billions of users; brokers scale by sharding few topics, not hosting billions [ch. 12 pp. 496–497] | Don't — but know *why*: right tool, wrong cardinality |
| **Consistent hashing** — user co-located with a deterministic server | Direct server-to-server delivery; no per-message infrastructure | All-to-all server mesh; coordination registry (ZooKeeper/etcd); rebalancing = orchestrated migration with thundering-herd risk | Very large scale where the extra hop matters — the runner-up |
| **Pub/sub** (Redis) — subscription *is* the location registry | Free connection placement; fleet scaling without re-hashing | Extra single-digit-ms hop; chat-server↔Redis mesh; **at-most-once** — demands a durable Inbox beneath | The chosen answer here — a durable layer already guarantees delivery, so routing may be lossy |

The receipts rest on a ladder of delivery guarantees:

| Guarantee | Mechanism here | What can still go wrong | Grounding |
| --- | --- | --- | --- |
| **At-most-once** | Redis Pub/Sub publish; the socket push itself | Message vanishes if no subscriber / drop mid-push — acceptable *only* because a stronger layer backstops it | ch. 12 p. 490 |
| **At-least-once** | Inbox row deleted only on application-level ack; missing ack → redelivery | Duplicates — ack lost after processing means replay [ch. 12 p. 493]; TCP dedup doesn't span reconnects [ch. 9 p. 349] | ch. 12 p. 493; ch. 9 p. 349 |
| **Effectively exactly-once** | At-least-once + idempotent endpoints: client dedups by message id, server by clientMessageId | Nothing user-visible — processing may repeat, the *effect* lands once; the dedup state is yours to build and bound | ch. 12 pp. 527–528 |

Carry out one sentence of [trade-off thinking](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs): **make the hot path lossy and fast, make the durable path slow and certain, and let acks reconcile the two.** You pay for each guarantee exactly once, in the layer whose job it is.

---

## 🔢 Numbers that matter

There are fewer numbers to cite here than in the news feed, because the estimates come up only at the scaling bottleneck. The [estimation lesson's](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers) test still applies: each number ends in a decision.

| Quantity | Value | What it decides | Source |
| --- | --- | --- | --- |
| Concurrently connected | ~200M (of ~1B modeled users) | Connection tier is a fleet problem | Design estimate |
| Connections per host | 1–2M (WhatsApp's storied Erlang figure); plan tens–low hundreds of thousands | Hundreds of chat servers even at heroic density; don't promise 2M in an interview | Historical figure + rule of thumb, not from source |
| Delivery latency target | < 500 ms to online users | Kills polling; forces push over persistent sockets | Requirement (non-functional 1) |
| Kafka per-topic overhead | ~50 KB | Kills queue-per-user at 10⁹ users (tens of TB of bookkeeping — derived) | Design estimate |
| Pub/sub added latency | single-digit ms | The routing hop fits inside the 500 ms budget | Design estimate |
| Group size cap | 100 participants | Bounds fan-out; makes pure push viable — no hybrid, no CDN for media | Requirement (functional 1) |
| Client (device) cap | ~3 per account | Bounds Inbox amplification: ≤ ~300 rows per full-group message (derived) | Design estimate |
| Offline retention | 30 days | Inbox TTL; the deletion cron; non-functional requirement 4's number | Requirement (functional 3) |
| NTP sync floor | ~35 ms best, ~1 s spikes (internet) | Timestamps can't order messages; sequence numbers can | DDIA2 ch. 9 [p. 361] |

---

## 🏭 In production

This is what it's like to operate *this kind of design*, with stateful connection servers. It doesn't claim to describe how Meta runs WhatsApp.

**Deploys disconnect people, so drain, don't drop.** You deploy a stateless service by swapping instances. Deploying a chat server cuts live sockets. The same care applies here as in consistent hashing: move connections without a stampede. (Rule of thumb, not from source.)

1. Stop assigning new connections to the server you're draining.
2. Nudge its clients to reconnect on a randomized schedule.
3. Only then take it down.

The Inbox makes draining *safe*, because a message caught mid-disconnect is delivered again on reconnect. The schedule makes it *cheap*.

**Reconnect storms are the real capacity test.** Steady traffic flatters this system, because most sockets sit idle. The stress arrives all at once. A server crashes or the network blips, and a million clients dial back in within seconds, each taking the expensive path (TLS handshake, auth, subscribe, Inbox drain). These are rules of thumb, not from source:

- Ship randomized exponential backoff in the clients *before* the incident.
- Measure your spare capacity against reconnect throughput, not steady connections.
- Remember that *"online now"* updates ride the same wave.

**Measure delivery lag the way users feel it.** The 500 ms target is end to end. Measure from send-ack to delivered-ack at p99, since the receipts give you both timestamps, and look at the tail first ([percentiles lesson](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles)).

Also watch **the depth and age of the Inbox for connected users**. Offline users naturally collect rows. But a *connected* user with an aging Inbox row means the pub/sub path is dropping messages, and the backup check is doing its job for it. At-most-once losses are invisible by design, so you must measure the backup to see them. (Using the backup check's hit rate as your drop rate is a rule of thumb, not from source.)

**Dead connections lie.** A socket can be half open. The client vanished behind a network timeout, while the server still holds a *"connection."* The only sign of failure is silence, and a timeout can't tell a dead peer from a slow one <abbr title="[ch. 9 pp. 348, 352]">[i]</abbr>. So send application-level heartbeats on every socket, and tune them with care. Short timeouts cause needless reconnects, and long ones leave messages going to ghosts <abbr title="[ch. 9 p. 352]">[i]</abbr>.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **"Your sender and recipient are on different chat servers. Now what?" is the question this interview was built around.** Draw a second chat server, and routing is your problem. Climb the ladder:

- A plain load balancer is broken.
- A Kafka topic per user dies on per-topic overhead.
- Consistent hashing works, but costs a full mesh of connections and careful rebalancing.
- Pub/sub wins *because the Inbox already guarantees durability*, so the routing layer is allowed to lose messages.

Add pub/sub without the durable Inbox underneath, and you've built a machine that loses messages. The interviewer is listening for this: "durability lives in the Inbox, not the pipe."

</div>

**Confusing TCP's ack with delivery.** *"The write returned, so Bob has it."* No. The remote kernel received bytes, and the app may never see them <abbr title="[ch. 9 p. 349]">[i]</abbr>. Every receipt here is tied to an *application-level* event: a transaction commit or a client ack. *"When exactly do you show the second tick?"* checks whether your ticks mean anything.

**Ordering by timestamp.** You can't trust client clocks <abbr title="[ch. 9 p. 361]">[i]</abbr>. Server clocks can't be more accurate than the network allows <abbr title="[ch. 9 p. 364]">[i]</abbr>. And redelivery changes the order of arrival <abbr title="[ch. 12 p. 494]">[i]</abbr>. The answer is a per-chat sequence number from the server, which is a logical clock. Add the honest part too: you knowingly don't guarantee order *across* chats <abbr title="[ch. 6 pp. 213–214]">[i]</abbr>.

**Designing for one device per user.** The Inbox must track each *client*, or your laptop silently loses everything your phone acked. The Client entity looked like ceremony in minute five, and it's a data-loss bug by minute thirty-five.

**The leveling bar:**

- **Mid-level:** a working high-level design and API, and a quick admission that a single server can't scale. The interviewer drives the deep dives.
- **Senior:** fluent in consistent hashing and long-lived sockets. Raises the routing problem unasked, and argues pub/sub vs hashing.
- **Staff+:** two or three levels deeper on failures: fault tolerance in the routing layer, database optimization, multiple regions, cell-based architecture. The interviewer steps in only to focus the discussion.

The routing ladder is the spine of the conversation at every level. What changes is who is climbing it.

---

## ✅ Check yourself

```quiz
{"prompt": "A design keeps HTTP and has clients poll GET /messages every 5 seconds. Which requirement does this fail first, and why?", "options": ["Guaranteed deliverability — polls can be lost in the network", "The <500 ms delivery target — average delivery waits half the polling interval before the recipient even asks", "The 30-day offline retention — polling can't find old messages", "Billions of users — HTTP cannot serve that many clients"], "answer": "The <500 ms delivery target — average delivery waits half the polling interval before the recipient even asks"}
```

```quiz
{"prompt": "Redis Pub/Sub delivers at-most-once: if no chat server is subscribed to Bob's topic at publish time, the message is simply dropped from the pub/sub layer. Why is this acceptable in this design?", "options": ["It isn't — the design adds Kafka underneath pub/sub for durability", "Bob's client re-requests all recent messages from every chat server on reconnect", "Durability was already committed to Bob's Inbox before the publish; anything the socket path misses is redelivered from the Inbox on reconnect", "The sender retries the publish until a subscriber appears"], "answer": "Durability was already committed to Bob's Inbox before the publish; anything the socket path misses is redelivered from the Inbox on reconnect"}
```

```quiz
{"prompt": "Bob's client receives a message and acks it, but the chat server crashes before deleting the Inbox row. On reconnect, the Inbox replays the message. What prevents Bob from seeing it twice?", "options": ["TCP's built-in deduplication recognizes the retransmission", "The client dedups by message id — an idempotent receive that acks the replay without rendering it", "The new chat server checks with Redis Pub/Sub whether the message was already delivered", "Nothing — brief double-display is accepted as an at-least-once artifact"], "answer": "The client dedups by message id — an idempotent receive that acks the replay without rendering it"}
```

```quiz
{"prompt": "One message is sent to a full 100-participant group where every member has 3 registered devices. Roughly how many Inbox rows does the send transaction write, and what bounds that number?", "options": ["1 — the group shares a single inbox row", "99 — one per other participant; devices share their user's row", "About 300 — one per recipient device; the 100-participant cap and ~3-device cap bound it", "Unbounded — it depends on how many followers each participant has"], "answer": "About 300 — one per recipient device; the 100-participant cap and ~3-device cap bound it"}
```

<details>
<summary><strong>Q:</strong> TCP already retransmits lost packets and acknowledges delivery. Why does this design still require an application-level ack from the client before showing "delivered" and deleting the Inbox row?</summary>

**A:** Because TCP's guarantees stop at the wrong place, twice <abbr title="[ch. 9 p. 349]">[i]</abbr>:

- **They stop at the kernel.** A TCP acknowledgment proves that the recipient's *operating system* received the bytes. The app may crash before reading them. "The application has this message" needs a positive response from the application itself.
- **They stop at the connection.** TCP retransmits and removes duplicates only inside a single connection. Mobile clients reconnect constantly, and a new connection inherits nothing.

So the application's ack is the only event that can safely mean "delivered." That's why brokers tie deletion to the consumer's acknowledgment, not to transmission <abbr title="[ch. 12 p. 493]">[i]</abbr>. Delete on TCP success, and you lose messages. Delete on the app's ack, and the worst case is a duplicate, which an idempotent receive absorbs <abbr title="[ch. 12 p. 528]">[i]</abbr>.

</details>

<details>
<summary><strong>Q:</strong> Alice sends "look at the group chat 😱" in her 1:1 with Bob, seconds after posting a bombshell in their shared group. Bob receives the 1:1 message first. Which consistency guarantee is missing, and should you fix it?</summary>

**A:** The missing guarantee is **consistent prefix reads**: seeing writes in an order that respects cause and effect. The anomaly appears when independent shards share no global order of writes. Here, the shards are separate chats, each with its own sequence <abbr title="[ch. 6 pp. 213–214]">[i]</abbr>. This design guarantees order *within* each chat, and deliberately nothing *across* chats.

DDIA gives two fixes <abbr title="[ch. 6 p. 214]">[i]</abbr>. You can send causally related writes through one ordering point, or track the dependencies explicitly. Here, that means ordering all of a user's conversations together, or attaching dependency data to every message. Both cost a lot, and the anomaly is mild. It fixes itself when the group message arrives a moment later.

The senior answer names the guarantee, names the price, and declines to pay it. In the news feed, read-your-writes went the other way, because it was a *cheap, narrow* guarantee worth buying.

</details>

---

## 🔬 PoC — Proof of concepts

**Run it yourself.** [WhatsApp — realtime messaging](https://github.com/ani2fun/system-design-guide/tree/main/_proof-of-concepts/07-case-studies/04-whatsapp)
has persistent connections, delivery across two servers, and the offline mailbox that lets a message
survive a recipient being away. From `_proof-of-concepts/07-case-studies/04-whatsapp/`, run `./run`.

**Study real implementations.**

- [libsignal](https://github.com/signalapp/libsignal) — the Signal Protocol (Double Ratchet) that
  WhatsApp actually uses for end-to-end encryption; the reference for the crypto this lesson only
  mentions.
- [MDN — WebSockets API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) — the
  persistent-connection transport underneath any chat system, handshake and framing included.
- [Centrifugo](https://github.com/centrifugal/centrifugo) — a scalable connection/fan-out *server*:
  presence, channels and routing to millions of sockets, the operational half of the design.

---

## 📚 Sources

- `DDIA2 ch. 12 pp. 488–498, 527–528 (messaging systems, acks/redelivery, ordering, exactly-once)` — polling's overhead curve and push-based messaging [p. 489]; the durability-vs-latency trade [p. 490]; brokers deleting on ack [pp. 491–492]; ack-triggered redelivery [p. 493] and redelivery reordering [p. 494]; partition-scoped total order and ordering keys [pp. 496–498]; exactly-once as *"effectively-once"* [p. 527]; idempotence-based dedup [p. 528].
- `DDIA2 ch. 6 pp. 213–214 (ordering)` — consistent prefix reads, the cross-shard causality anomaly, its two fixes (co-location; explicit causal tracking).
- `DDIA2 ch. 9 pp. 348–364 (connection and clock reality)` — timeout indistinguishability [p. 348]; TCP's guarantees ending at the kernel and at connection scope [p. 349]; timeout tuning [p. 352]; untrustworthy device clocks [p. 361]; timestamp ordering failing under <3 ms skew, NTP's network-delay floor, logical clocks [pp. 362–364].
- Derived or flagged inline: the ~300-row group-write and receipt fan-in arithmetic; realistic connections-per-host planning; read receipts as an ack-pipe extension; the 10k-group extrapolation; drain/backoff/monitoring mechanics; the E2EE paragraph's architecture-level scope — all marked where they appear.
- `[web: WhatsApp blog; High Scalability]` — over 2 million connections on one server (<a href="https://blog.whatsapp.com/1-million-is-so-2011" target="_blank" rel="noopener noreferrer">blog.whatsapp.com</a>), and later about 1 million per server, because each one did more work (<a href="https://highscalability.com/how-whatsapp-grew-to-nearly-500-million-users-11000-cores-an/" target="_blank" rel="noopener noreferrer">highscalability.com</a>).
- `[web: DynamoDB TransactWriteItems]` — a transaction groups at most 100 actions: <a href="https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html" target="_blank" rel="noopener noreferrer">docs.aws.amazon.com</a>.
