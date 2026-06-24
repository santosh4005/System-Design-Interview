# Topic 2: The Journey of a URL Request
### What Really Happens When You Type a URL and Hit Enter

---

## The Story

Imagine you're sending a letter to a famous author. You know their name — "George R.R. Martin" — but not their address. You ask a directory service, get the address, write your letter in a specific format the postal service requires, seal it in a secure envelope, and send it off. The postal service routes it through several hubs before it reaches his door. He reads it, writes a reply in the same format, and sends it back.

That's exactly what happens when you type `https://www.google.com` and press Enter — except it all happens in ~200 milliseconds.

---

## The Full Journey

Let's trace a request to `https://www.google.com` step by step.

---

### Step 1: Browser Cache Check (0–1 ms)

Before doing anything, your browser checks:
- Did I recently visit this URL? Is my cached response still valid?
- Do I already know the IP address for `google.com`?

If yes to both → it can skip several steps and respond almost instantly.
If no → the journey begins.

---

### Step 2: DNS Resolution (1–100 ms)

Your browser needs to turn `www.google.com` into an IP address.

```
Browser cache → OS cache → /etc/hosts file → Recursive Resolver
→ Root Nameserver → .com TLD Nameserver → Google's Nameserver
→ Answer: 142.250.80.46
```

The recursive resolver (usually provided by your ISP or a public DNS like `8.8.8.8`) does the heavy lifting, querying nameservers up the chain until it gets a definitive answer.

**Result:** `www.google.com = 142.250.80.46`

---

### Step 3: TCP Connection (1–5 ms on a fast network)

Now your computer needs to establish a reliable connection to `142.250.80.46` on port 443.

```
Your computer → [SYN]         → Google's server
Your computer ← [SYN-ACK]    ← Google's server
Your computer → [ACK]         → Google's server
```

Three packets. One round trip. Connection established.

---

### Step 4: TLS Handshake (~1 round trip for TLS 1.3)

Since this is HTTPS, before any real data flows, TLS establishes encryption:

1. Your browser sends supported encryption algorithms + a random number
2. Google's server responds with its SSL certificate + chosen algorithm + another random number
3. Your browser verifies Google's certificate is signed by a trusted Certificate Authority (e.g., DigiCert)
4. Both sides independently derive the same encryption key from the exchanged random numbers
5. Both send a "Finished" message — encrypted with that key to prove it works

Now every byte from here on is encrypted.

**Analogy:** Like agreeing on a secret code language before sending classified messages, without ever saying the code out loud where someone could hear it. (This is essentially what Diffie-Hellman key exchange does.)

---

### Step 5: HTTP Request Sent

Your browser sends an HTTP GET request over the encrypted TLS connection:

```
GET / HTTP/2
Host: www.google.com
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)
Accept: text/html,application/xhtml+xml
Accept-Language: en-US,en;q=0.9
Cookie: CONSENT=YES+...; NID=511=...
```

This leaves your machine, travels through:
- Your home router
- Your ISP's network
- Multiple internet backbone routers (each hop routes the packet closer to Google)
- Google's edge network (Anycast routes you to the nearest Google data center)
- Google's load balancer

---

### Step 6: The Load Balancer

Google doesn't have one server handling all traffic — they have thousands. A **load balancer** at the edge receives your request and decides which backend server should handle it.

Think of it like an airline check-in counter with one queue feeding multiple agents. The queue manager (load balancer) assigns you to the next available agent (server).

The load balancer might:
- Check which servers are currently healthy
- Consider which server has the least active connections
- Hash your session cookie to ensure you keep going to the same server

---

### Step 7: Server Processing

The chosen server handles your request:
- Checks if there's a cached response it can return immediately
- Queries its databases for personalized content (your search history, preferences)
- Runs application logic
- Assembles an HTML response

For Google's homepage, this is actually very fast — mostly static HTML with some personalization.

---

### Step 8: HTTP Response Sent

Google's server sends back:

```
HTTP/2 200 OK
Content-Type: text/html; charset=UTF-8
Cache-Control: private, max-age=0
Content-Encoding: gzip
X-Frame-Options: SAMEORIGIN

<!doctype html><html...>
```

The response travels back through the same network path (not necessarily the same physical route — IP routing is dynamic).

---

### Step 9: Browser Renders the Page

Your browser receives the HTML and:
1. **Parses HTML** → builds the DOM (Document Object Model)
2. **Encounters CSS links** → fetches CSS files (more HTTP requests!)
3. **Builds CSSOM** from CSS
4. **Combines DOM + CSSOM** → Render Tree
5. **Encounters `<script>` tags** → fetches and executes JavaScript
6. **Layout** → calculates where every element goes on screen
7. **Paint** → draws pixels to the screen

Each external resource (images, fonts, scripts, stylesheets) triggers a new HTTP request. A single modern webpage can make 50–200 requests. This is why CDNs, caching, and HTTP/2 multiplexing matter so much.

---

## The Full Picture

```
[You type URL]
      ↓
[Browser cache check]
      ↓
[DNS: google.com → 142.250.80.46]
      ↓
[TCP handshake with 142.250.80.46:443]
      ↓
[TLS handshake — establish encryption]
      ↓
[HTTP GET / request sent]
      ↓
[Travels through routers → Google's edge]
      ↓
[Load balancer assigns request to a server]
      ↓
[Server processes, queries DB/cache, assembles response]
      ↓
[HTTP 200 OK + HTML sent back]
      ↓
[Browser parses HTML, fetches sub-resources]
      ↓
[Page renders on screen]
```

Total time for a fast connection: **100–500ms**

---

## Where Latency Hides

This journey reveals exactly where time is lost:

| Step | Latency source | How to reduce it |
|------|---------------|-----------------|
| DNS resolution | Multiple round trips to nameservers | DNS caching, low TTL, fast resolvers |
| TCP handshake | 1 round trip | Connection pooling, keep-alive |
| TLS handshake | 1–2 round trips | TLS 1.3 (1-RTT), session resumption |
| Network transit | Physical distance, router hops | CDN edge nodes closer to users |
| Server processing | DB queries, computation | Caching, faster DB queries, horizontal scaling |
| Response size | Large payloads take longer to transfer | Compression (gzip/brotli), minification |
| Sub-resource fetching | Each asset = another request | HTTP/2 multiplexing, bundling, inline critical CSS |

---

## System Design Implications

Every single step in this journey maps to a system design concern:

- **"We need low latency for global users"** → CDN, Anycast routing, edge compute
- **"We need to handle millions of simultaneous users"** → Load balancers, horizontal scaling
- **"Our API is slow"** → Likely DB queries or missing cache layer
- **"Page load is slow"** → Too many sub-resource requests, large assets, no CDN

Understanding this journey deeply means you can reason about *where* performance problems live — and which component to fix.

---

## Interview Tip

If an interviewer asks "walk me through what happens when a user opens your app," this is the level of depth they're hoping for. You don't need to cover every detail, but demonstrating you understand the full stack — DNS, TCP, load balancers, application servers, databases, and the browser — signals senior-level thinking.

---

*Next: Topic 3 — Load Balancers (deep dive)*
