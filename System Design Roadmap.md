# System Design Mastery Roadmap
**Goal:** Backend Engineer → FAANG-ready system design  
**Estimated timeline:** 20 weeks (can compress or stretch based on pace)

---

## How to Use This Roadmap

System design is a skill, not just knowledge. Reading alone won't get you there — you need to **practice designing systems out loud** (or in writing) regularly. For every concept you learn, try to apply it by designing something.

FAANG interviews test your ability to:
1. Clarify requirements and scope a problem
2. Estimate scale (users, QPS, storage)
3. Propose a high-level design
4. Deep-dive on components (databases, caching, messaging)
5. Identify and address bottlenecks

---

## Phase 1: Foundations (Weeks 1–4)
*Build the vocabulary and mental models everything else depends on.*

### Week 1: Networking & the Web
- How the internet works: DNS, TCP/IP, HTTP/HTTPS
- What happens when you type a URL in a browser
- Load balancers: L4 vs L7, round-robin, least connections
- CDNs: how they work, push vs pull
- **Practice:** Design a system to serve static assets globally to 10M users

### Week 2: Storage Fundamentals
- SQL databases: ACID, indexes (B-tree), query planning
- NoSQL databases: document (MongoDB), key-value (Redis/DynamoDB), wide-column (Cassandra), graph (Neo4j)
- When to use SQL vs NoSQL (and why it's not just "SQL scales worse")
- Database replication: primary-replica, synchronous vs asynchronous
- **Practice:** For each of these — URL shortener, user profiles, product catalog — pick SQL or NoSQL and justify it

### Week 3: Caching & Messaging
- Cache strategies: cache-aside, write-through, write-behind, read-through
- Eviction policies: LRU, LFU, TTL
- Redis deep-dive: data structures, pub/sub, persistence modes
- Message queues: Kafka vs RabbitMQ, when to use each
- Event-driven architecture basics
- **Practice:** Design a notification delivery system

### Week 4: Scaling Patterns
- Vertical vs horizontal scaling
- Database sharding: range-based, hash-based, directory-based
- Consistent hashing (critical for FAANG interviews)
- Connection pooling, read replicas
- Rate limiting algorithms: token bucket, leaky bucket, fixed window, sliding window
- **Practice:** Design a rate limiter API (classic FAANG question)

---

## Phase 2: Distributed Systems Concepts (Weeks 5–8)
*The theoretical backbone that separates senior engineers from juniors.*

### Week 5: CAP Theorem & Consistency
- CAP theorem: what it actually means (partition tolerance is not optional)
- Consistency models: strong, eventual, causal
- PACELC theorem (a more nuanced model)
- Quorum reads/writes
- **Practice:** Explain why DynamoDB, Cassandra, and Zookeeper make different tradeoffs

### Week 6: Distributed Coordination
- Leader election (Raft, Paxos at a high level)
- Distributed locks
- Consensus algorithms (you don't need to implement them, just understand why they exist)
- Service discovery: Zookeeper, Consul, etcd
- **Practice:** Design a distributed job scheduler

### Week 7: Data Storage at Scale
- Log-structured storage (LSM trees) vs B-trees — why Cassandra and RocksDB use LSM
- Blob storage: how S3 works internally
- Data warehousing vs OLTP vs OLAP
- Time-series databases
- **Practice:** Design a metrics/monitoring system (like Datadog)

### Week 8: APIs & Communication
- REST vs GraphQL vs gRPC — tradeoffs, not just definitions
- Long polling, WebSockets, Server-Sent Events
- Idempotency and exactly-once semantics
- API versioning strategies
- **Practice:** Design a real-time chat system

---

## Phase 3: Classic System Design Problems (Weeks 9–14)
*The core interview problems. Design each one, then study canonical solutions.*

Work through each problem in this order. For every problem:
1. Spend 30–45 min designing it yourself (on paper or a doc)
2. Then read/watch the canonical solution
3. Note what you missed and why

| # | Problem | Key concepts tested |
|---|---------|-------------------|
| 1 | URL Shortener (TinyURL) | Hashing, DB design, redirects, caching |
| 2 | Rate Limiter | Algorithms, distributed counters, Redis |
| 3 | Key-Value Store | Consistent hashing, replication, compaction |
| 4 | Unique ID Generator | Snowflake IDs, clock skew, monotonicity |
| 5 | Web Crawler | BFS/DFS, deduplication, politeness, robots.txt |
| 6 | Notification System | Fanout, push vs pull, mobile push, queues |
| 7 | News Feed (Twitter/Instagram) | Fanout on write vs read, celebrity problem |
| 8 | Search Autocomplete | Trie, top-k, distributed prefix tree |
| 9 | YouTube / Video Streaming | Blob storage, transcoding pipelines, CDN |
| 10 | Uber / Ride-sharing | Geo-indexing (QuadTree/H3), matching, surge pricing |
| 11 | Google Docs (collaborative editing) | OT/CRDT, WebSockets, conflict resolution |
| 12 | Distributed Message Queue | Kafka internals, partitions, consumer groups |

---

## Phase 4: Deep Dives (Weeks 15–18)
*Go deep on the components that show up in every system.*

### Database Deep Dive
- Postgres internals: MVCC, WAL, vacuum
- Cassandra: SSTable, memtable, compaction strategies, consistent hashing ring
- Redis: single-threaded event loop, persistence (RDB vs AOF), cluster mode
- DynamoDB: partition keys, sort keys, GSI/LSI, hot partitions

### Caching Deep Dive
- Cache invalidation strategies (the hard problem)
- Distributed caching: Redis Cluster, Memcached
- Cache stampede / thundering herd — and how to prevent it
- CDN cache invalidation

### Messaging Deep Dive
- Kafka: topics, partitions, offsets, consumer groups, compacted topics
- Delivery guarantees: at-most-once, at-least-once, exactly-once
- Backpressure handling
- Dead letter queues

### Observability
- Metrics, logging, tracing (the three pillars)
- What to monitor in distributed systems
- Alert design (avoid alert fatigue)

---

## Phase 5: FAANG Interview Prep (Weeks 19–20)
*The meta-skill: performing under pressure.*

### The FAANG Interview Format (45–60 minutes)
1. **Requirements (5 min):** Ask clarifying questions — functional requirements, non-functional (scale, latency, availability)
2. **Estimation (5 min):** QPS, storage, bandwidth — back-of-envelope math
3. **High-level design (15 min):** Boxes and arrows, core data flow
4. **Deep dive (20 min):** Interviewer steers you to tricky areas — be ready to go deep on any component
5. **Wrap-up (5 min):** Discuss tradeoffs, what you'd improve

### What Interviewers Actually Look For
- **Communication:** Can you explain your reasoning as you go?
- **Tradeoffs:** Do you acknowledge what you're giving up with each choice?
- **Scalability thinking:** Do you start simple and evolve the design?
- **Back-of-envelope math:** Can you validate your design handles the stated scale?
- **Depth:** Can you go deep when pushed, without handwaving?

### Common Mistakes to Avoid
- Jumping to solutions before clarifying requirements
- Over-engineering from the start (start simple, scale when needed)
- Ignoring failure modes and edge cases
- Not knowing numbers: learn your latency numbers, storage units, and order-of-magnitude estimates

### Mock Interview Practice
- Do 2–3 mock interviews/week in weeks 19–20
- Use a timer — 45 minutes is short
- Practice talking through your design as you draw it
- Record yourself once to hear how you sound

---

## Resources

### Books (Priority Order)
1. **System Design Interview Vol 1 & 2** — Alex Xu | Start here. Covers the classic problems with clear explanations.
2. **Designing Data-Intensive Applications (DDIA)** — Martin Kleppmann | The bible. Read this for deep theoretical foundations. Chapters 5–9 are gold.
3. **The System Design Primer** — GitHub (free) | Good supplemental reference.

### Online
- **ByteByteGo** (bytebytego.com) — Alex Xu's newsletter/YouTube. Excellent visual explanations.
- **High Scalability** (highscalability.com) — Real-world architecture writeups from actual companies.
- **Engineering blogs:** Uber, Netflix, Airbnb, Stripe, Discord engineering blogs — read how real systems were built.
- **Grokking System Design** (Educative.io) — Good structured course if you want guided practice.

### Practice Platforms
- **Excalidraw** or **draw.io** — For drawing diagrams during practice
- **Pramp** — Free mock interviews with peers
- **Interviewing.io** — Mock interviews with FAANG engineers (paid)

---

## Weekly Habit Checklist

Each week you should:
- [ ] Read/study the week's topics (~3–4 hrs)
- [ ] Design at least one system from scratch without looking at solutions (~1 hr)
- [ ] Review one real-world engineering blog post (~30 min)
- [ ] Add any new concepts to your personal notes

---

## Key Numbers to Memorize

| Thing | Number |
|-------|--------|
| L1 cache | ~1 ns |
| L2 cache | ~4 ns |
| RAM | ~100 ns |
| SSD random read | ~100 µs |
| HDD seek | ~10 ms |
| Network round-trip (same DC) | ~0.5 ms |
| Network round-trip (cross-continent) | ~150 ms |
| 1 million seconds | ~11.5 days |
| 1 billion bytes | ~1 GB |
| Characters in a tweet | 280 |
| Daily active users, Twitter | ~250M |
| Daily active users, WhatsApp | ~2B |

---

*Last updated: June 2026*
