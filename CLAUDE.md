# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project Purpose

This is a personal system design mastery project for **Santosh Chintamaneni** (santosh.chintamaneni@gmail.com). The goal is to build system design skills for use on the job and in FAANG-level interviews. Santosh is a **beginner-level backend engineer** targeting big tech companies (Google, Meta, Amazon, etc.).

---

## Learner Profile

| Attribute | Value |
|-----------|-------|
| Role | Backend Engineer |
| Level | Beginner in system design |
| Interview target | FAANG / Big Tech |
| Learning style | **Analogies and stories** — always explain concepts through real-world comparisons |
| Material format | Study docs (Markdown) + interactive quizzes (HTML) |

This is critical context for any future content creation: **do not write dry, definition-heavy content**. Every concept should be introduced with a real-world analogy before the technical explanation.

---

## Repository Structure

```
System Design Interview/
├── CLAUDE.md                          ← This file
├── System Design Roadmap.md           ← Master 20-week learning plan
└── Week 1/
    ├── Topic 1 - How the Internet Works.md
    ├── Topic 2 - Journey of a URL Request.md
    ├── Topic 3 - Load Balancers.md
    ├── Topic 4 - CDNs.md
    ├── Topic 5 - Practice Design Exercise.md
    └── Week 1 Quiz.html
```

Each week follows the same pattern:
1. **Topic docs** — one per sub-topic, written with analogies and stories
2. **Practice Design Exercise** — an open-ended design problem with a full walkthrough and self-assessment checklist
3. **Quiz** — a gamified HTML file with scenario-based questions, XP scoring, and per-answer explanations

---

## Content Already Created

### System Design Roadmap.md
The master plan. 20 weeks across 5 phases:
- **Phase 1 (Weeks 1–4):** Foundations — Networking, Storage, Caching/Messaging, Scaling Patterns
- **Phase 2 (Weeks 5–8):** Distributed Systems — CAP theorem, coordination, data storage at scale, APIs
- **Phase 3 (Weeks 9–14):** Classic Design Problems — 12 canonical problems (URL shortener, news feed, YouTube, Uber, etc.)
- **Phase 4 (Weeks 15–18):** Deep Dives — DB internals, caching, Kafka, observability
- **Phase 5 (Weeks 19–20):** FAANG Interview Prep — format, common mistakes, mock practice

Also includes: resource recommendations, weekly habit checklist, and key latency/scale numbers to memorize.

### Week 1 — Networking & the Web
All 5 documents and the quiz are complete.

| File | Covers |
|------|--------|
| Topic 1 | IP addresses, ports, DNS (full resolution chain, record types), TCP vs UDP, TCP handshake, HTTP anatomy, status codes, HTTP/1.1 vs 2 vs 3, HTTPS/TLS |
| Topic 2 | Full request lifecycle from URL entry to page render — DNS, TCP, TLS, HTTP, load balancer, server, response, browser rendering. Latency sources table. |
| Topic 3 | L4 vs L7 load balancers, all routing algorithms (round robin, weighted, least connections, least response time, IP hash, cookie), health checks, SSL termination, horizontal vs vertical scaling |
| Topic 4 | Pull CDN vs Push CDN, GeoDNS, Anycast, cache invalidation strategies (versioned filenames best practice), modern CDN features, CDN provider overview |
| Topic 5 | Practice problem: design static asset delivery for 10M users. Includes: clarifying questions, back-of-envelope estimation, full architecture (S3 origin + CDN + upload pipeline + monitoring), tradeoffs, interview script, self-assessment checklist |
| Quiz | 20 scenario-based questions across 4 chapters (5 per topic). XP system (+100 per correct), badges, per-answer explanations, chapter-by-chapter or full-run mode |

---

## Content Creation Standards

When creating new week content, follow these conventions:

**Markdown study docs:**
- Open with a real-world analogy before any technical content
- Use ASCII diagrams for architecture flows (not mermaid — these are standalone files)
- Include a "System Design Relevance" or "Why This Matters" section connecting the concept to interview scenarios
- End each topic doc with a pointer to the next topic
- Include a quick-reference cheat sheet or summary table at the end where appropriate

**Practice Design Exercise (Topic 5 of each week):**
- Start with instructions telling Santosh to design it himself before reading the walkthrough
- Always include: clarifying questions section, back-of-envelope estimation, full design with components, tradeoffs/alternatives considered, a sample "what to say in an interview" paragraph, and a self-assessment checklist
- Checklist scoring: 7–8 ✓ Excellent → 5–6 ✓ Good → 3–4 ✓ Review → 0–2 ✓ Re-read

**HTML Quiz files:**
- Dark theme (CSS variables defined in `:root`)
- Scenario-based questions only — no trivia or pure definition recall
- 5 questions per chapter/topic
- Every answer (correct and incorrect) shows a detailed explanation
- XP system: +100 per correct answer
- Badges awarded at the end based on percentage
- Support both single-chapter mode and full-quiz mode
- The quiz for each week should be a single self-contained HTML file

---

## Week-by-Week Topics (from Roadmap)

| Week | Topic | Key Concepts |
|------|-------|-------------|
| 1 | Networking & the Web ✅ | DNS, TCP/IP, HTTP/HTTPS, load balancers, CDNs |
| 2 | Storage Fundamentals | SQL, NoSQL, ACID, indexes, replication |
| 3 | Caching & Messaging | Cache strategies, Redis, Kafka vs RabbitMQ |
| 4 | Scaling Patterns | Sharding, consistent hashing, rate limiting |
| 5 | CAP Theorem & Consistency | CAP, PACELC, eventual consistency, quorums |
| 6 | Distributed Coordination | Leader election, distributed locks, service discovery |
| 7 | Data Storage at Scale | LSM trees, blob storage, OLTP vs OLAP, time-series |
| 8 | APIs & Communication | REST vs GraphQL vs gRPC, WebSockets, idempotency |
| 9–14 | Classic Design Problems | URL shortener, rate limiter, news feed, YouTube, Uber, etc. |
| 15–18 | Deep Dives | DB internals, Kafka, caching, observability |
| 19–20 | FAANG Interview Prep | Format, estimation, mock practice |

---

## Tone & Voice Guidelines

- Write as a knowledgeable senior engineer talking to an eager junior
- Warm, direct, no padding
- Analogies before definitions, always
- "You" (second person) throughout
- Prefer short sentences over long ones
- System design tradeoffs should always be presented as "it depends" with clear conditions, never as absolutes
