# Topic 4: CDNs — Content Delivery Networks
### Getting Content Closer to Your Users

---

## The Problem: Speed of Light is a Real Constraint

Here's a physics fact that every system designer must internalize: **a round-trip from New York to London takes ~140ms minimum** — just because of the speed of light and the distance the packets must travel.

If your servers are in Virginia and your users are in Singapore, every request takes at least 200–250ms just in network transit. Before any processing, before any DB queries — just the physics of moving data across the planet.

For a global web app, this is unacceptable. You can't speed up light. But you can **move the content closer to your users**.

---

## What a CDN Is

A **CDN (Content Delivery Network)** is a geographically distributed network of servers (called **edge nodes** or **Points of Presence / PoPs**) that cache your content close to users around the world.

**Analogy:** Amazon's fulfillment network. Amazon doesn't have one giant warehouse in Seattle. They have hundreds of warehouses scattered across the country. When you order something, it ships from the warehouse closest to you — not from headquarters. That's why Prime delivery is fast.

A CDN is Amazon's warehouse network, but for internet content.

```
Without CDN:                     With CDN:
User (Singapore) ─────────────→  User (Singapore) ──→ CDN Edge (Singapore)
                 2,000 km+                                  ↑
                 ~200ms                            (cached content)
                 → Server (Virginia)               ~5ms to user
```

---

## What CDNs Cache

CDNs excel at serving **static content** — files that are the same for every user:
- Images, videos, audio files
- CSS and JavaScript bundles
- HTML files
- PDF documents, fonts
- Software downloads

CDNs are **not** the right tool for dynamic, personalized content that changes per user (your shopping cart, your user profile) — though modern CDNs are blurring this line with edge compute.

---

## Push CDN vs Pull CDN

This is the classic interview distinction.

### Pull CDN (Lazy Loading)

**How it works:** The CDN edge node fetches content from your origin server *the first time someone requests it*, caches it locally, and serves all subsequent requests from cache.

**Analogy:** A library that doesn't stock every book, but orders any book the moment a patron requests it and keeps it on the shelf for future patrons.

```
First request:
User → CDN Edge (cache MISS) → Origin Server → CDN Edge (caches it) → User

Subsequent requests:
User → CDN Edge (cache HIT) → User  ✓
```

**Cache TTL:** You set a TTL (Time To Live) on each resource. After TTL expires, the CDN fetches a fresh copy from origin.

**Pros:**
- Zero configuration — you don't need to push anything
- Only content that's actually requested gets cached
- Lower CDN storage costs (no caching unused content)

**Cons:**
- First user in a region always gets a slower response (cache miss)
- If TTL is wrong, users might see stale content

**Best for:** Unpredictable content access patterns, long-tail content

**Examples:** CloudFront (default mode), Cloudflare

---

### Push CDN (Proactive Distribution)

**How it works:** You proactively upload content to CDN edge nodes before anyone requests it. You control what gets cached and when.

**Analogy:** Amazon's proactive warehousing — they analyze sales data and pre-stock warehouses with products before you order, so it's already there when you do.

```
You → Upload content → All CDN Edge Nodes (worldwide)

User → CDN Edge (always a cache HIT) → User  ✓
```

**Pros:**
- No cache misses — content is always available
- You control exactly what's on edge nodes
- Ideal for predictable, high-traffic content releases

**Cons:**
- You must push updates every time content changes
- CDN storage used even if content isn't requested
- More complex to manage

**Best for:** Game releases, software downloads, known high-traffic events (sports finals, product launches), large video catalogs

**Examples:** Akamai (traditional model), some CloudFront configurations

---

### Pull vs Push Decision Guide

| Scenario | Use |
|----------|-----|
| Blog with 10,000 articles, unpredictable reads | Pull |
| New video game launching globally | Push |
| E-commerce product images | Pull |
| Annual Super Bowl live stream assets | Push |
| User-generated content | Pull |
| Software installer (100GB, released on a date) | Push |

---

## Cache Invalidation — The Hard Problem

Computer science legend Phil Karlton said: *"There are only two hard things in computer science: cache invalidation and naming things."*

CDN cache invalidation is exactly this problem. Your CDN is happily serving `logo.png` from its edge nodes. You update your logo. Now what?

### Options:

**1. Wait for TTL expiry**
Set a short TTL (e.g., 5 minutes). Bad logo serves for max 5 minutes, then is refreshed.
- ✅ Simple
- ❌ Users see stale content until TTL expires

**2. Versioned file names (best practice)**
Instead of `logo.png`, name it `logo-v2.png` or `logo.abc123.png` (content hash). Since the filename changed, the CDN treats it as a new file — instant propagation.
- ✅ Instant, zero stale content risk
- ✅ Long TTLs are safe (files never change)
- ❌ Requires build pipeline to rename files
- This is how bundlers like Webpack work — `bundle.js` becomes `bundle.a1b2c3.js`

**3. CDN-level purge API**
Most CDNs let you call an API to forcibly invalidate a cached file immediately.
- ✅ Instant
- ❌ Propagation delay (might take 30s–5 min to reach all edge nodes)
- ❌ Costs money (CloudFront charges per invalidation)

**In production:** Use versioned filenames for assets, short TTL for HTML files (so your HTML always fetches the latest versioned asset URLs).

---

## How CDNs Make DNS Work for Them

CDNs use **Anycast routing** and **GeoDNS** to route users to the nearest edge node.

**GeoDNS example:**
- User from Singapore resolves `cdn.example.com` → gets `IP of Singapore edge node`
- User from London resolves `cdn.example.com` → gets `IP of London edge node`
- Same domain name, different answers based on where the user is

**Anycast:** Multiple edge nodes share the same IP address. The internet's routing protocol (BGP) automatically sends traffic to the nearest one.

---

## CDN Providers (Know These)

| Provider | Notes |
|----------|-------|
| **Cloudflare** | Most popular, free tier, also a DDoS protection layer |
| **AWS CloudFront** | Tightly integrated with AWS services |
| **Akamai** | Enterprise, one of the oldest and largest |
| **Fastly** | Popular for real-time cache control, used by GitHub, Stripe |
| **Google Cloud CDN** | Integrated with GCP |

---

## Beyond Static Files: Modern CDN Features

Modern CDNs have grown far beyond file caching:

- **DDoS protection:** Absorb attack traffic at the edge before it reaches your servers
- **WAF (Web Application Firewall):** Block malicious requests at the edge
- **Edge Compute / Workers:** Run code at the CDN edge (Cloudflare Workers, Lambda@Edge) — enables personalization at the edge
- **Video streaming:** Adaptive bitrate, chunked delivery (used by Netflix, YouTube)
- **Bot protection:** Detect and block bots before they hit your servers

---

## System Design Application

**When to mention CDN in an interview:**
- Any system serving media (images, video, audio) → CDN is the answer for delivery
- Global user base → CDN reduces latency worldwide
- High read traffic → CDN offloads requests from origin servers
- DDoS concern → CDN absorbs attack traffic

**A good answer sounds like:**
> "Static assets will be served through a CDN like CloudFront. We'll use versioned filenames for long TTLs on assets, and a short 60-second TTL on the HTML itself. This reduces latency for global users and takes 80-90% of the read traffic off our origin servers."

---

## The Numbers

- CDN hit rates in production: typically **85–99%** of requests are cache hits
- Latency reduction: From 200ms+ to **5–30ms** for users near edge nodes
- Origin load reduction: A CDN can offload **10x–100x** the traffic your origin would otherwise see

---

## Quick Summary

```
CDN = Distributed cache network, geographically close to users

Pull CDN → edge fetches on first miss, caches for TTL
Push CDN → you upload proactively, edge always has it

Cache invalidation → use versioned filenames (best) or TTL or purge API

Modern CDNs → also do DDoS protection, WAF, edge compute
```

---

*Next: Topic 5 — Practice: Design a Static Asset Delivery System for 10M Users*
