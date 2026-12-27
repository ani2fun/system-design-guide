---
title: "Real-time Delivery"
summary: "Pushing server-side changes to clients the instant they happen — the transport ladder from polling to WebSockets, and the harder problem of routing a message to a socket living on some other server."
essential: true
---

# 📡 Real-time Delivery

> **Prerequisites:** [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials), [API Design](/synapse/system-design-from-first-principles/foundations/api-design) | **You'll be able to:** pick the right transport (polling, SSE, WebSocket, WebRTC) for a given feature by reasoning about directionality and overhead; and explain how a message reaches the *one* server holding a specific user's live connection.

---

## 🤷 Why Bother?

Two people are messaging. Alice types *"on my way"* and hits send. A few milliseconds later, it's in the server's database. Bob, on the other side of the world, is staring at the same chat and sees nothing. The server *knows* there is a new message, but Bob's phone does not.

**The plain request/response web has no answer for this.**

In HTTP, the client always speaks first. The browser asks, the server answers, and that's the end of it. The server has no way to tap Bob on the shoulder and say *"something changed."*

So Bob's app does the only thing it can. It asks *"anything new? anything new? anything new?"* and hopes to catch the update shortly after it happens.

This lesson is about the gap between *when the server knows* and *when the client finds out*. Chat messages, live sports scores, a moving cursor in a Google Doc, a stock price, and a *"your driver is 2 minutes away"* banner all need changes to reach clients the moment they happen.

Once you can push, a second and harder problem appears. At scale, *which of your thousand servers* holds the connection to the one client that needs this update?

---

## 💡 Intuition first

You can learn that something changed in two ways: **pull** (you keep asking) or **push** (someone tells you). In a restaurant with no pager, you walk up to the counter every two minutes and ask *"is my order ready?"* That's polling. If they hand you a buzzer, you sit down, and it goes off the instant your food is up. That's push.

Push is better on latency and wastes less effort, but it costs the restaurant something. Someone has to track every buzzer and which table it belongs to.

**That bookkeeping is the crux.** Pull is stateless and easy: the server answers each question and forgets you. With push, the server must hold an open line to you and *remember* it. Holding millions of open lines, and knowing which line goes to which user, is where the real engineering lives.

Real-time delivery is really **two hops**, not one:

1. **Source → server.** An event enters your backend: a database write, a message on a queue, or another user's action.
2. **Server → client.** That event travels out to every connected client that should see it.

The transport protocols below (polling, SSE, WebSockets) only cover *hop 2*, the pipe between one server and one client. They don't say how the event got to *that* server, or what to do when your client is connected to a *different* one. Beginners often stop at hop 2 and think they're done. The second half of this lesson covers hop 1 and the routing problem that connects the two.

For now, remember one sentence: **stop making the client ask repeatedly; let the server push the moment it knows.**

---

## ⚙️ How it works

### 🪜 The transport ladder

**Each technique on this ladder adds capability, and cost, over the last.** Climb only as high as the feature needs.

**Short polling.** The client asks on a fixed timer. Every few seconds, it sends a normal HTTP request: *"any updates since I last checked?"* The server answers immediately, usually with nothing. It's trivial to build on any HTTP API and needs no special infrastructure. But it's wasteful in two ways:

- Most requests come back empty, which burns bandwidth, CPU, and battery.
- An update that lands right after a poll waits nearly a full interval before the next poll finds it.

You can't win. Poll faster to cut latency, and you multiply the wasted requests. Poll slower, and latency gets worse.

**Long polling.** This twist keeps the simplicity of HTTP and removes most of the waste. The client sends a request, and the server *doesn't answer right away*. It holds the request open until it has something to send, or until a timeout, commonly after 15–30 seconds. When an update arrives, the server responds, and the client immediately opens a new request.

Now the client learns of updates within a round trip, and a quiet period costs one open connection instead of a storm of empty replies. The price is a full request and response for every update. When updates come fast, you pay that overhead over and over.

**Server-Sent Events (SSE).** This is a *standardized* one-way stream from server to client over a single long-lived HTTP response. The client opens one request (`EventSource` in the browser). The server keeps the response open and writes events into it as a `text/event-stream` for as long as it likes `[web: MDN Server-Sent Events]`.

One connection carries any number of pushes. It's ordinary HTTP, so it gets along well with most proxies, load balancers, and firewalls. The browser handles **automatic reconnection** and can even resume from the last event ID `[web: MDN Server-Sent Events]`.

The catch is in the name: it's *server-sent* only. To send data back, the client makes a separate HTTP request. SSE is perfect for feeds that flow one way: notifications, live scores, an LLM streaming its words, a progress bar.

**WebSockets.** This is a persistent, **full-duplex** connection, meaning both sides can talk at any time. It starts as an HTTP request with an `Upgrade: websocket` header. If the server agrees, the same TCP connection switches to the WebSocket protocol, and either side can send messages with very low overhead `[web: RFC 6455]`. Polling is sending letters; a WebSocket is a phone call that stays connected.

Use it for features that are interactive in both directions: chat, multiplayer collaboration, live cursors, a trading terminal. The cost is that you've left plain HTTP behind. The connection is stateful and long-lived, and some older or misconfigured proxies mishandle the upgrade. *Your servers must also hold and manage every open socket*, which is the second half of this lesson.

**WebRTC.** The last rung is a different animal: **peer-to-peer**. It's designed for media (audio, video, low-latency data) that normally flows directly between clients, not through your servers. Peers find each other and get through home routers (NATs) with help from STUN/TURN servers, then stream to one another `[web: MDN WebRTC API]`.

It powers video calls and screen sharing. It's also heavy to operate, because you need signaling, NAT traversal, and relays for peers that can't connect directly. Reach for it only when you truly need peer-to-peer media.

This diagram compares how the first four behave over the same two updates:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: Short polling — ask on a timer, usually empty
    C->>S: GET /updates
    S-->>C: 200 (nothing yet)
    C->>S: GET /updates
    S-->>C: 200 (update A) — but A was ready earlier
    Note over C,S: Long polling — server holds the request open
    C->>S: GET /updates (held...)
    S-->>C: 200 (update A, sent the instant it exists)
    C->>S: GET /updates (reopened, held...)
    Note over C,S: SSE — one stream, many server pushes, one direction
    C->>S: GET /stream (EventSource)
    S-->>C: event: A
    S-->>C: event: B
    Note over C,S: WebSocket — one socket, both directions
    C->>S: Upgrade: websocket
    S-->>C: 101 Switching Protocols
    C->>S: send(typing…)
    S-->>C: push(message B)
```

### 🎯 The hard part: delivering to the *right* client at scale

Suppose you chose WebSockets for chat, and a message for Bob arrives. Which of your servers do you send it to?

A stateless HTTP API doesn't care, because any server can handle any request. But a persistent connection is **stateful**. Bob's socket is a live object in the memory of *one specific server*, the one he happened to connect to. Say that's server 7. The other servers have never heard of him.

Now Alice, who is connected to server 3, sends Bob a message. Server 3 has the message but *not the socket*. Server 7 has the socket but *not the message*. This mismatch is the central problem of real-time systems, and no transport protocol solves it. You need two pieces that work together.

**A connection registry.** Somewhere, the system must know *"user Bob → server 7."* You have two approaches:

- **A shared store** (Redis, ZooKeeper/etcd) maps each connected user to the server that holds their socket. The sender looks up the target and forwards the message. It's exact, but you must update it on every connect and disconnect.
- **Consistent hashing** maps the user ID onto a ring of servers, so any sender can *compute* which server owns a user, with no lookup. It's the technique from [Sharding & Consistent Hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing). The catch is that ownership shifts when the set of servers changes.

**A pub/sub backplane.** Instead of every server tracking every other server's connections, you put a message bus in the middle:

1. Each server *subscribes* to the channels of the users it currently holds.
2. A server that needs to deliver a message *publishes* it to that user's channel.
3. The bus passes the message to whichever server is subscribed, and that server writes it to the socket.

The sender doesn't need to know *where* the recipient is. It's like paging someone over an airport's loudspeakers: you don't need to know which gate they're at. Redis Pub/Sub and Kafka are the usual choices. It's the same decoupling idea as a [message broker](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers), applied to live connections instead of background jobs.

```d2
direction: right
classes: {
  client: {style: {fill: "#f3f4f6"; stroke: "#6b7280"}}
  edge:   {style: {fill: "#dbeafe"; stroke: "#2563eb"}}
  svc:    {style: {fill: "#dcfce7"; stroke: "#16a34a"}}
  async:  {style: {fill: "#f3e8ff"; stroke: "#9333ea"}}
}

alice: Alice's client {class: client}
lb: Load balancer {class: edge}
s3: Gateway server 3\n(holds Alice's socket) {class: svc}
s7: Gateway server 7\n(holds Bob's socket) {class: svc}
bus: Pub/Sub backplane\n(Redis / Kafka) {class: async}
bob: Bob's client {class: client}

alice -> lb: send msg for Bob
lb -> s3: routed to Alice's server
s3 -> bus: publish to channel user:bob
bus -> s7: fan-out to the subscriber
s7 -> bob: push down Bob's socket
```

**Presence and heartbeats.** How does the system know Bob is still there? A phone loses signal or a laptop lid closes, and the TCP connection dies without ever telling the server. So both sides exchange periodic **heartbeats** (ping/pong frames). If the server hears nothing for a couple of intervals, it declares the connection dead, closes it, and marks Bob *"offline."* Heartbeats also keep proxies in between from closing an *"idle"* connection. The little green *"online"* dot is built directly on this signal.

**Scaling persistent connections (C10K → C10M).** Holding many idle connections is a different challenge from serving many requests. The classic **C10K problem** was handling ten thousand connections at once on one machine. Modern event-driven servers (epoll/kqueue, async runtimes) push a single node toward hundreds of thousands or more. The frontier is now **C10M**: ten million connections on commodity hardware `[web: The C10K problem, Dan Kegel]`. Each idle socket still costs memory, so you size the fleet by *concurrent connections*, not request rate.

**Deploys are painful.** The connections are long-lived, so restarting a server drops every socket it holds. Production systems use **connection draining**. On shutdown, a server stops accepting new connections, lets clients reconnect elsewhere gradually, and only then exits. That way, a rolling deploy doesn't turn into everyone reconnecting at once.

---

## ⚖️ Trade-offs

The transport choice comes first, and it's mostly mechanical once you know what the feature needs:

| Transport | Direction | Overhead | Reconnect | Use when |
| --- | --- | --- | --- | --- |
| Short polling | Client pulls | High (many empty requests) | N/A — new request each time | Updates are rare and seconds of latency are fine; you want zero new infra |
| Long polling | Client pulls, server holds | Medium (one round-trip per update) | Reconnect after every message | You need low latency but must stay on plain HTTP and updates are infrequent |
| SSE | Server → client only | Low (one stream, many pushes) | Automatic, built into browser | One-directional feed: notifications, live scores, streaming tokens, progress |
| WebSocket | Full-duplex both ways | Very low per message | Manual — you implement it | Genuinely interactive two-way: chat, collaboration, live cursors, games |
| WebRTC | Peer-to-peer | High setup, low media latency | Manual, plus NAT traversal | Direct client-to-client media: video/audio calls, screen share |

Every rung up gives you capability at the cost of state and operational weight. Short polling adds nothing to your infrastructure. WebSockets force you to build a connection registry, a pub/sub backplane, heartbeats, and draining for deploys. Don't pay for a rung you don't stand on.

---

## 🔢 Numbers that matter

Carry these rough figures into an interview. They're rules of thumb, not hard limits:

- **Long-polling latency stacks up.** Assume ~100 ms of latency each way and two updates 10 ms apart. The second can arrive up to ~290 ms after it occurred. It waits for the first response to finish (~90 ms), then for a fresh request (~100 ms), then for its own response (~100 ms). Long polling is *"near real-time,"* not instant.
- **SSE / streaming connections** are often deliberately capped at **30–60 seconds** and then reconnected, to avoid stale intermediaries and spread load again.
- **A pub/sub backplane** adds only single-digit milliseconds (**< 10 ms** typical) to delivery.
- **Ticketmaster-style long-poll intervals** of **15–30 seconds** are common for low-urgency updates like *"is a better seat available yet?"*
- **Connection density:** one modern node can hold **hundreds of thousands** of idle WebSocket/SSE connections. Reaching **millions per node (C10M)** is an engineering feat, not a default `[web: The C10K problem, Dan Kegel]`. Budget memory per connection, and size the fleet by concurrent connections, not QPS.

---

## 🏭 In production

**WhatsApp** famously ran on a small fleet of servers, and reported **over 2 million connections on a single one** [web: WhatsApp blog, *"1 million is so 2011"*]. An efficient event-driven stack (Erlang/BEAM) kept the cost per connection tiny. It's the classic proof that for chat, connection density matters more than request throughput. The [WhatsApp case study](/synapse/system-design-from-first-principles/case-studies/whatsapp) treats the registry and delivery problem end to end.

**Live comments** under a livestream are the extreme case of fan-out. One event must reach hundreds of thousands of viewers at essentially the same time. The pub/sub backplane earns its keep here. A publisher writes once, and a tier of connection-holding servers, each subscribed for its own viewers, passes the comment to every socket. If every server polled a database instead, the read load would crush it.

**Google Docs** and other collaborative editors stream keystrokes and cursor movements over a persistent two-way channel, with sub-second latency, and reconcile concurrent edits on top (see the [Google Docs case study](/synapse/system-design-from-first-principles/case-studies/google-docs)).

**Slack and Discord** keep a WebSocket per active client for messages, typing indicators, and presence, backed by pub/sub across their gateway servers.

They all have one thing in common. The transport is the *easy* part. The hard engineering is the registry, the backplane, presence, and graceful deploys behind it.

---

## 🪤 Pitfalls & interview traps

<div style="border-left:4px solid #da5233;background:rgba(218,82,51,0.08);padding:0.6rem 1rem;border-radius:0 0.5rem 0.5rem 0;margin:1.25rem 0">

⚠️ **Reaching for WebSockets when SSE would do.** WebSockets are the flashy answer, so candidates default to them for *every* real-time feature. But if data flows only one way (a notification feed, a live score, an LLM streaming its response, a progress indicator), SSE is simpler. It uses plain HTTP and gives you automatic reconnection for free.

Interviewers are testing whether you can tell the two apart. Name SSE for a one-directional feed, and WebSocket only for interaction that really goes both ways.

</div>

Other traps separate a shallow answer from a real one:

- **Forgetting connection state on deploys.** *"Just use WebSockets"* ignores that every deploy drops every socket. If you don't mention draining and graceful reconnection, a good interviewer will ask what happens when you ship a new version at 5pm. *"All ten million clients reconnect at once"* is the wrong answer.
- **Answering hop 2 and stopping.** Picking a transport is half the problem. The follow-up is always *"the message is on server 3 but the recipient's socket is on server 7 — now what?"* You need a connection registry (or consistent hashing) plus a pub/sub backplane.
- **Load balancers that buffer or time out.** Many L7 load balancers and proxies buffer responses or kill *"idle"* connections after ~60 seconds, which silently breaks SSE and long polling. Tune idle timeouts, disable response buffering on streaming routes, or use L4 balancing for WebSockets (see [Load Balancing & Gateways](/synapse/system-design-from-first-principles/building-blocks/load-balancing-and-gateways)).
- **Heartbeats too aggressive or too lax.** Too frequent, and you burn battery and bandwidth on millions of clients. Too rare, and you push messages into dead connections and show stale *"online"* dots.
- **Assuming delivery is guaranteed.** Writing to a socket is not an acknowledgment. If the client is briefly offline, the message can vanish. Durable real-time systems save messages and let clients catch up on what they missed. Delivery semantics (at-least-once, ordering) are the same concerns as with any [message broker](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers).

---

## ✅ Check yourself

```quiz
{"prompt": "You're building a live sports-score ticker: the server pushes score updates to millions of viewers, and viewers never send anything back over this channel. Which transport is the best fit?", "options": ["WebSockets, because real-time always means WebSockets", "Server-Sent Events, because the flow is one-directional and SSE rides plain HTTP with automatic reconnection", "Short polling every second, because it's simplest", "WebRTC, because it has the lowest latency"], "answer": "Server-Sent Events, because the flow is one-directional and SSE rides plain HTTP with automatic reconnection"}
```

```quiz
{"prompt": "A message for user Bob arrives at server 3, but Bob's WebSocket is held in the memory of server 7. What component lets server 3 get the message to Bob without knowing where he's connected?", "options": ["A bigger load balancer", "A pub/sub backplane that server 7 subscribes to on Bob's behalf, so server 3 just publishes to Bob's channel", "A faster database", "A CDN edge cache"], "answer": "A pub/sub backplane that server 7 subscribes to on Bob's behalf, so server 3 just publishes to Bob's channel"}
```

```quiz
{"prompt": "Why is short polling a poor choice for low-latency updates?", "options": ["It requires WebSocket infrastructure", "It can't work through firewalls", "An update that arrives just after a poll waits nearly a full interval, and most polls return empty — you can't cut latency without multiplying wasted requests", "It only works server-to-client"], "answer": "An update that arrives just after a poll waits nearly a full interval, and most polls return empty — you can't cut latency without multiplying wasted requests"}
```

```quiz
{"prompt": "Why are deploys uniquely painful for a fleet of servers holding millions of persistent connections?", "options": ["The code takes longer to compile", "Restarting a server drops every socket it holds, so a careless rolling deploy causes a synchronized reconnect storm", "Persistent connections can't be load-balanced at all", "Databases must be taken offline during deploys"], "answer": "Restarting a server drops every socket it holds, so a careless rolling deploy causes a synchronized reconnect storm"}
```

<details>
<summary>Why is a persistent connection "stateful" in a way an ordinary HTTP request is not — and what does that force you to build?</summary>

**An ordinary HTTP request** is self-contained. Any server in the fleet can handle it, so a load balancer can send it anywhere.

**A WebSocket (or SSE stream)** is a live object in the memory of *one specific server*, the one the client connected to. Only that server can write bytes to that socket.

So to deliver a message to a given user, you need two things a stateless API never needs:

- a way to *know which server holds their connection*: a connection registry, or consistent hashing;
- a way to get the message to that server: a pub/sub backplane.

</details>

<details>
<summary>Long polling and SSE both keep a request "open." What's the essential difference?</summary>

**Long polling** holds *one* request open until *one* update is ready, then responds and ends. The client must immediately open a new request for the next update.

**SSE** holds a *single* response open and streams *many* events down it, with no new request per message.

Long polling is a clever hack on top of ordinary request/response. SSE is a purpose-built streaming standard, with browser-native `EventSource`, automatic reconnection, and resume from the last event ID. For a steady stream of updates, SSE avoids the overhead that long polling pays for every message.

</details>

---

## 🔬 PoC — Proof of concepts

The transports and the servers that route real-time messages to millions of connections:

- [MDN — WebSockets API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) — the
  primary reference for the handshake and framing behind persistent connections (with SSE as the
  lighter one-way alternative).
- [Socket.IO](https://github.com/socketio/socket.io) — the widely used client/server library that adds
  reconnection, rooms and fallbacks on top of raw WebSockets.
- [Centrifugo](https://github.com/centrifugal/centrifugo) — a scalable real-time messaging *server*:
  channels, presence and horizontal fan-out, which is exactly the connection-routing problem this
  lesson frames.

---

## 📚 Sources

[web: MDN — Server-Sent Events / EventSource] · [web: MDN — WebRTC API] · [web: RFC 6455 — The WebSocket Protocol] · [web: *"The C10K problem"*, Dan Kegel] · [web: WhatsApp blog, *"1 million is so 2011"*] (<a href="https://blog.whatsapp.com/1-million-is-so-2011" target="_blank" rel="noopener noreferrer">blog.whatsapp.com</a>)
