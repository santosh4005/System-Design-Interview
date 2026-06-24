# Practice Design Exercise
## Design a Static Asset Delivery System for 10 Million Users

---

## How to Use This Exercise

**First:** Spend 20–30 minutes designing this yourself. Open a blank doc, draw boxes and arrows, write your reasoning. Do this BEFORE reading the walkthrough below.

The discomfort of not knowing the "right answer" is exactly where learning happens.

**Then:** Read through the walkthrough and compare. Note every gap between your design and the canonical one — those gaps are your study targets.

---

## The Problem Statement

> A media company has a portfolio of websites with ~10 million daily active users globally (heavy in North America, Europe, and Southeast Asia). They serve images, CSS files, JavaScript bundles, fonts, and short video clips. Assets are updated infrequently (a few times per week). They want fast load times globally, low infrastructure cost, and to minimize load on their origin servers.
>
> **Design the asset delivery system.**

---

## Clarifying Questions (Practice Asking These)

Before designing anything, you should ask clarifying questions. Here are the ones that matter here:

1. **What types of assets?** Images, JS/CSS, video? (Different size/delivery characteristics)
2. **How large are assets on average?** Images might be 100KB–2MB, video clips much larger
3. **How often do they change?** "A few times a week" tells us caching strategy
4. **What are the latency requirements?** Sub-100ms? Sub-500ms?
5. **Budget constraints?** Self-hosted vs. managed CDN
6. **Compliance requirements?** Do any regions have data residency laws?
7. **How do uploads work?** Who creates the assets and how are they published?

---

## Back-of-Envelope Estimation

Before designing, estimate the scale. Interviewers love seeing this.

**Traffic estimation:**
- 10M DAU
- Each user loads ~20 assets per session on average (images, CSS, JS, etc.)
- Total asset requests per day: `10M × 20 = 200M requests/day`
- Requests per second: `200M / 86,400 ≈ 2,300 RPS` average
- Peak (10x average during business hours): `~23,000 RPS`

**Storage estimation:**
- Assume 50,000 unique assets total
- Average size: 500KB
- Total storage: `50,000 × 500KB = 25GB` (trivially small)
- With 3 size variants per image (thumbnail, medium, full): `75GB` — still small

**Bandwidth estimation:**
- 200M requests/day × 500KB average = `100TB/day` of egress
- ~1.2 GB/s sustained bandwidth
- That's a lot — CDN egress is much cheaper than origin egress, which is why CDN ROI is obvious here

---

## The Design

### High-Level Architecture

```
                              ┌─────────────────────────────┐
Upload flow:                  │   Content Management System  │
                              │  (internal, used by editors) │
                              └────────────┬────────────────┘
                                           │ Upload
                                           ▼
                              ┌────────────────────────────┐
                              │      Object Storage        │
                              │  (S3 or GCS — origin)      │
                              │  s3://assets.example.com/  │
                              └────────────┬───────────────┘
                                           │ Pull (on cache miss)
                                           ▼
                         ┌─────────────────────────────────────┐
                         │              CDN                     │
                         │  (CloudFront / Cloudflare / Fastly)  │
                         │                                      │
                         │  Edge Node    Edge Node    Edge Node │
                         │  (US-East)    (EU-West)    (AP-SE)  │
                         └────────────────┬────────────────────┘
                                          │ Serve
                              ┌───────────▼────────────┐
                              │         Users           │
                              │  NA     EU     SEA      │
                              └────────────────────────┘
```

### Component 1: Object Storage (Origin)

**Use:** AWS S3, Google Cloud Storage, or Azure Blob Storage

**Why:** Object storage is cheap ($0.023/GB/month on S3), infinitely scalable, highly durable (11 nines), and designed exactly for this use case.

**Structure:**
```
s3://assets.example.com/
  images/
    hero-banner-a1b2c3.jpg
    product-thumb-x9y8z7.jpg
  js/
    main-bundle-d4e5f6.js
    vendor-g7h8i9.js
  css/
    styles-j0k1l2.css
  fonts/
    inter-regular-m3n4o5.woff2
  videos/
    promo-clip-p6q7r8.mp4
```

**Key decision: versioned filenames**
Every asset filename includes a content hash (e.g., `styles-j0k1l2.css`). This means:
- The filename changes when the content changes
- We can set `Cache-Control: max-age=31536000, immutable` (1 year)
- No cache invalidation needed for assets — old URLs serve old content, new URLs serve new content

**Access permissions:** Bucket is private. CDN accesses it via an Origin Access Identity (OAI) — users cannot access S3 directly.

---

### Component 2: CDN (Primary Serving Layer)

**Use:** CloudFront, Cloudflare, or Fastly — all suitable at this scale

**Configuration:**

```
Origin: s3://assets.example.com (private)
Domain: assets.example.com (custom domain with HTTPS)

Cache behaviors by path:
  /images/*   → TTL: 1 year (versioned filenames)
  /js/*       → TTL: 1 year (versioned filenames)
  /css/*      → TTL: 1 year (versioned filenames)
  /fonts/*    → TTL: 1 year (rarely change)
  /videos/*   → TTL: 7 days (larger files, less frequent updates)
```

**Expected cache hit rate:** 90–95% (most popular assets are always warm in edge caches)

**What this means for scale:**
- Origin requests: 5–10% of 23,000 peak RPS = 1,150–2,300 RPS to S3
- CDN handles the rest: ~21,000 RPS from edge caches at low latency

---

### Component 3: Upload Pipeline

When a content editor uploads a new image:

```
Editor uploads raw image
  → Image processing service:
      - Resize to thumbnail (200px), medium (800px), full (1600px)
      - Optimize/compress (WebP conversion, JPEG quality tuning)
      - Generate content hash for filename
  → Upload all variants to S3 with versioned names
  → Return new CDN URLs to the CMS
  → CMS stores new URLs in its database
  → Next HTML deployment references new asset URLs
```

**Why this matters:** Old asset URLs still work and are cached. New HTML (with new asset URLs) triggers the CDN to fetch the new assets on first access. Zero downtime, no cache invalidation needed.

---

### Component 4: Monitoring & Observability

- **CDN analytics:** Cache hit rate, origin requests, bandwidth, error rates per region
- **Core Web Vitals:** LCP, CLS, FID for real user performance
- **Cost dashboard:** Egress costs, storage costs, CDN costs
- **Alerts:** Cache hit rate dropping below 80% (something is wrong with caching), error rate spikes

---

## Tradeoffs and Alternatives Considered

### Why Pull CDN over Push CDN?
50,000 assets that change a few times a week — we don't know which assets users will request most. Pull CDN means only requested content gets cached. If we used push, we'd have to push 50,000 files globally on every publish cycle.

**Exception:** If there were a known high-traffic event (new product launch, video premiere), we'd pre-warm the CDN by hitting the CDN URLs for those specific assets before launch — essentially simulating pull requests to populate cache.

### Why Object Storage over our own servers?
- Cost: S3 is $0.023/GB/month vs. running EC2 instances
- Reliability: S3 is 99.999999999% (11 nines) durable
- Scalability: No capacity planning needed
- Operational overhead: Zero servers to manage

### Why not serve from origin servers directly?
25GB of assets × 10M users is not feasible from a single origin server cluster. You'd need enormous bandwidth capacity (100TB/day). CDN egress is ~10x cheaper than origin egress, and performance would be far worse for global users.

---

## What to Say in an Interview

"I'd use a pull CDN like CloudFront in front of S3 as the origin. Every asset gets a content-hashed filename — `styles-abc123.css` — so we can set 1-year cache headers and never need to invalidate. When we update a CSS file, we upload `styles-xyz789.css` and deploy new HTML that references the new filename. Old cached versions are fine to serve; they just become unreachable when the HTML is updated.

For video clips, since they're larger and less accessed, I'd use a shorter 7-day TTL to balance cache efficiency against storage at the edge.

The CDN handles ~90-95% of requests at 5–30ms for global users. The 5-10% of cache misses go to S3, which is cheap, durable, and infinitely scalable. At 10M DAU we're looking at peak ~23,000 RPS, which is well within CDN capacity."

---

## Self-Assessment Checklist

After doing your own design, check:

- [ ] Did you use object storage (S3/GCS) as the origin?
- [ ] Did you mention a CDN for global distribution?
- [ ] Did you address cache invalidation (versioned filenames)?
- [ ] Did you estimate scale (RPS, bandwidth, storage)?
- [ ] Did you consider the upload pipeline?
- [ ] Did you explain Pull vs Push CDN and justify your choice?
- [ ] Did you mention monitoring?
- [ ] Did you discuss tradeoffs?

**Score yourself:**
- 7–8 ✓ → Excellent, you understood the core concepts
- 5–6 ✓ → Good, review the areas you missed
- 3–4 ✓ → Re-read Topics 3 and 4, then retry this exercise
- 0–2 ✓ → Re-read all of Week 1 before moving on

---

*Week 1 complete! Test your knowledge with the Week 1 Quiz.*
