---
title: "System Design from First Principles"
summary: "A definitive system-design book — beginner to expert, interview-ready, production-real."
essential: true
---

# 🧭 System Design from First Principles

This book teaches you to think about large systems from first principles. It goes deep enough for a senior design interview, and it's honest about how these systems really behave in production. Every lesson starts where a beginner can follow, and ends at expert depth. Each one names its sources, and marks its own rules of thumb.

**How to read it:**

- **You're new to this.** Read from front to back: Foundations → Data Foundations → Distributed Data → Building Blocks → Key Technologies → Patterns.
- **You have an interview soon.** Start with Foundations and skim Patterns. Then work through the Case Studies, with the Interview Playbook open next to you.
- **You run systems for a living.** Go to Distributed Data and Production Engineering, where this book earns its keep.

## 🧱 01 · Foundations

How to think in trade-offs, how to talk about requirements, and a feel for the numbers. Everything else builds on this.

- [Thinking in Trade-offs](/synapse/system-design-from-first-principles/foundations/thinking-in-tradeoffs)
- [Nonfunctional Requirements](/synapse/system-design-from-first-principles/foundations/nonfunctional-requirements)
- [Latency, Throughput & Percentiles](/synapse/system-design-from-first-principles/foundations/latency-throughput-percentiles)
- [Estimation & the Numbers](/synapse/system-design-from-first-principles/foundations/estimation-and-numbers)
- [Networking Essentials](/synapse/system-design-from-first-principles/foundations/networking-essentials)
- [API Design](/synapse/system-design-from-first-principles/foundations/api-design)
- [The Interview at 10,000 Feet](/synapse/system-design-from-first-principles/foundations/the-interview-at-10000-feet)

## 🗄️ 02 · Data Foundations

How one machine models, stores, finds, and changes data. This is the machinery beneath every conversation about databases.

- [Data Models](/synapse/system-design-from-first-principles/data-foundations/data-models)
- [Storage Engines](/synapse/system-design-from-first-principles/data-foundations/storage-engines)
- [Indexing](/synapse/system-design-from-first-principles/data-foundations/indexing)
- [Analytics & Column Stores](/synapse/system-design-from-first-principles/data-foundations/analytics-and-column-stores)
- [Encoding & Schema Evolution](/synapse/system-design-from-first-principles/data-foundations/encoding-and-evolution)

## 🌐 03 · Distributed Data

What really happens when data lives on more than one machine, and which promises survive. This is the deepest part of the book.

- [Replication](/synapse/system-design-from-first-principles/distributed-data/replication)
- [Sharding & Consistent Hashing](/synapse/system-design-from-first-principles/distributed-data/sharding-and-consistent-hashing)
- [Transactions & Isolation](/synapse/system-design-from-first-principles/distributed-data/transactions-and-isolation)
- [Distributed Transactions](/synapse/system-design-from-first-principles/distributed-data/distributed-transactions)
- [Faults, Clocks & Time](/synapse/system-design-from-first-principles/distributed-data/faults-clocks-and-time)
- [Linearizability & Ordering](/synapse/system-design-from-first-principles/distributed-data/linearizability-and-ordering)
- [Consensus & Coordination](/synapse/system-design-from-first-principles/distributed-data/consensus-and-coordination)
- [CAP & PACELC, Honestly](/synapse/system-design-from-first-principles/distributed-data/cap-and-pacelc-honestly)

## 🧰 04 · Building Blocks

The parts that you build systems from: what each one is, how it works inside, and when to use it.

- [Load Balancing & Gateways](/synapse/system-design-from-first-principles/building-blocks/load-balancing-and-gateways)
- [Caching](/synapse/system-design-from-first-principles/building-blocks/caching)
- [CDN & Edge](/synapse/system-design-from-first-principles/building-blocks/cdn-and-edge)
- [Object Storage & Blobs](/synapse/system-design-from-first-principles/building-blocks/object-storage-and-blobs)
- [Queues & Brokers](/synapse/system-design-from-first-principles/building-blocks/queues-and-brokers)
- [Batch Processing](/synapse/system-design-from-first-principles/building-blocks/batch-processing)
- [Stream Processing](/synapse/system-design-from-first-principles/building-blocks/stream-processing)
- [Search](/synapse/system-design-from-first-principles/building-blocks/search)
- [Real-time Delivery](/synapse/system-design-from-first-principles/building-blocks/realtime-delivery)
- [Specialized Stores: Geo, Time-series & Vectors](/synapse/system-design-from-first-principles/building-blocks/specialized-stores)
- [Probabilistic Data Structures](/synapse/system-design-from-first-principles/building-blocks/probabilistic-data-structures)

## 🧰 05 · Key Technologies

The products that you'll really name in a design: what each one is underneath the label, the one mechanism worth knowing, and what you commit to when you choose it.

- [Redis](/synapse/system-design-from-first-principles/key-technologies/redis)
- [Kafka](/synapse/system-design-from-first-principles/key-technologies/kafka)
- [PostgreSQL](/synapse/system-design-from-first-principles/key-technologies/postgresql)

## 🧩 06 · Patterns

Solutions that come back in design after design, each built on the theory from modules 02 and 03.

- [Scaling Reads](/synapse/system-design-from-first-principles/patterns/scaling-reads)
- [Scaling Writes](/synapse/system-design-from-first-principles/patterns/scaling-writes)
- [Dealing with Contention](/synapse/system-design-from-first-principles/patterns/dealing-with-contention)
- [Fan-out: Push vs Pull](/synapse/system-design-from-first-principles/patterns/fan-out-push-vs-pull)
- [Multi-step Processes & Sagas](/synapse/system-design-from-first-principles/patterns/multi-step-processes-and-sagas)
- [Long-running Tasks](/synapse/system-design-from-first-principles/patterns/long-running-tasks)
- [Idempotency & Exactly-once](/synapse/system-design-from-first-principles/patterns/idempotency-and-exactly-once)
- [Event-driven: CQRS, Outbox & CDC](/synapse/system-design-from-first-principles/patterns/event-driven-cqrs-outbox-cdc)

## 🏗️ 07 · Case Studies

Thirteen classic interview systems, designed from beginning to end: requirements, entities, API, high-level design, and the deep dives that decide the interview. The capstone uses the same framework on the platform that's serving you this book, so you can check the design against the real thing.

- [Design a URL Shortener](/synapse/system-design-from-first-principles/case-studies/url-shortener)
- [Design Ticketmaster](/synapse/system-design-from-first-principles/case-studies/ticketmaster)
- [Design a News Feed](/synapse/system-design-from-first-principles/case-studies/news-feed)
- [Design WhatsApp](/synapse/system-design-from-first-principles/case-studies/whatsapp)
- [Design Dropbox](/synapse/system-design-from-first-principles/case-studies/dropbox)
- [Design YouTube](/synapse/system-design-from-first-principles/case-studies/youtube)
- [Design Uber](/synapse/system-design-from-first-principles/case-studies/uber)
- [Design a Web Crawler](/synapse/system-design-from-first-principles/case-studies/web-crawler)
- [Design a Rate Limiter](/synapse/system-design-from-first-principles/case-studies/rate-limiter)
- [Design an Ad-Click Aggregator](/synapse/system-design-from-first-principles/case-studies/ad-click-aggregator)
- [Design Google Docs](/synapse/system-design-from-first-principles/case-studies/google-docs)
- [Design a Payment System](/synapse/system-design-from-first-principles/case-studies/stripe-payments)
- [Design a Distributed Job Scheduler](/synapse/system-design-from-first-principles/case-studies/job-scheduler)
- [Capstone: Design Synapse — the Platform You're Reading](/synapse/system-design-from-first-principles/case-studies/synapse-capstone)

## 🏭 08 · Production Engineering

Beyond the whiteboard: how teams ship, watch, scale, and rescue real systems.

- [Service Architecture: Monoliths to Microservices](/synapse/system-design-from-first-principles/production-engineering/service-architecture)
- [Service Discovery & Mesh](/synapse/system-design-from-first-principles/production-engineering/service-discovery-and-mesh)
- [Authentication & Authorization](/synapse/system-design-from-first-principles/production-engineering/authn-authz)
- [Observability](/synapse/system-design-from-first-principles/production-engineering/observability)
- [Deployment Strategies](/synapse/system-design-from-first-principles/production-engineering/deployment-strategies)
- [Capacity & Autoscaling](/synapse/system-design-from-first-principles/production-engineering/capacity-and-autoscaling)
- [Resilience & Incident Response](/synapse/system-design-from-first-principles/production-engineering/resilience-and-incidents)

## 🎯 09 · Interview Playbook

How to drive a 45-minute design interview, at any level.

- [The Delivery Framework](/synapse/system-design-from-first-principles/interview-playbook/delivery-framework)
- [Level Calibration](/synapse/system-design-from-first-principles/interview-playbook/level-calibration)
- [Traps & Follow-ups](/synapse/system-design-from-first-principles/interview-playbook/traps-and-followups)
- [The Practice Ladder](/synapse/system-design-from-first-principles/interview-playbook/practice-ladder)

## 📖 10 · Reference

Pages to look things up in, from quick lists to two deep dives.

- [Glossary](/synapse/system-design-from-first-principles/reference/glossary)
- [Numbers Quick Reference](/synapse/system-design-from-first-principles/reference/numbers-quick-reference)
- [Bloom Filters — Deep Reference](/synapse/system-design-from-first-principles/reference/bloom-filters)
- [Inventory Reservations at Scale in PostgreSQL](/synapse/system-design-from-first-principles/reference/inventory-reservations-postgres)
