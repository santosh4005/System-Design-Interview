# Topic 1: How the Internet Works
### DNS · TCP/IP · HTTP/HTTPS

---

## The Big Picture

Think of the internet as a postal system — a massive global network for delivering messages between computers. To understand it, you need to understand three things: **how addresses work** (IP + DNS), **how messages are reliably delivered** (TCP/IP), and **what language the messages are written in** (HTTP/HTTPS).

---

## Part 1: IP Addresses — The Street Address of the Internet

Every device connected to the internet has an **IP address** — a unique number that identifies it, like a street address identifies a house.

**IPv4** looks like: `192.168.1.1` — four numbers (0–255) separated by dots  
**IPv6** looks like: `2001:0db8:85a3::8a2e:0370:7334` — longer, because we ran out of IPv4 addresses

**Analogy:** If the internet is a city, IP addresses are street addresses. You can't send a letter without one.

**Ports** are like apartment numbers in a building. The building (IP address) is at `93.184.216.34`, but you might be visiting apartment 80 (HTTP) or apartment 443 (HTTPS) or apartment 22 (SSH). The same machine can run many services — the port tells you which one you're talking to.

**Common ports to know:**
| Port | Service |
|------|---------|
| 80   | HTTP |
| 443  | HTTPS |
| 22   | SSH |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 3306 | MySQL |

---

## Part 2: DNS — The Internet's Contact List

Nobody memorizes `142.250.80.46`. We type `google.com`. **DNS (Domain Name System)** is what translates human-readable names into IP addresses.

**Analogy:** DNS is your phone's contacts app. You search for "Mom" and the app looks up her number `+1-555-867-5309`. You don't remember the number — the contacts app does. DNS is the contacts app for the entire internet.

### How a DNS Lookup Works (The Resolution Chain)

When you type `www.google.com`, here's what happens behind the scenes:

```
You → Recursive Resolver → Root Nameserver → TLD Nameserver → Authoritative Nameserver
```

1. **Your browser** checks its own cache first. If it has a recent answer, done.
2. **Your OS** checks its local DNS cache and the `/etc/hosts` file.
3. **Recursive Resolver** (usually your ISP's server): "I'll look this up for you."
4. **Root Nameserver**: "I don't know `google.com`, but I know who handles `.com` — ask them."
5. **TLD Nameserver** (.com): "I don't know `google.com` specifically, but Google's authoritative server is at this IP."
6. **Authoritative Nameserver** (Google's): "Yes! `www.google.com` = `142.250.80.46`." ✓

The recursive resolver caches this answer for the duration of the record's **TTL (Time To Live)** — often minutes to hours — so it doesn't have to repeat this dance every time.

### Key DNS Record Types

| Record | Purpose | Example |
|--------|---------|---------|
| **A** | Domain → IPv4 address | `google.com → 142.250.80.46` |
| **AAAA** | Domain → IPv6 address | `google.com → 2607:f8b0:...` |
| **CNAME** | Alias to another domain | `www.google.com → google.com` |
| **MX** | Mail server for a domain | `google.com → smtp.google.com` |
| **TXT** | Arbitrary text (used for verification) | SPF, DKIM records |

### Why DNS Matters for System Design
- **DNS caching** can cause delays when you change an IP address — users might still hit the old server for hours until TTL expires
- **DNS-based load balancing**: you can return multiple IPs for one domain and have clients round-robin between them
- **CDNs use DNS** to route users to the nearest edge server

---

## Part 3: TCP/IP — The Reliable Delivery System

**IP (Internet Protocol)** handles routing — it figures out how to get a packet from A to B across many hops (routers). But IP alone is "best effort" — packets can arrive out of order, get dropped, or get duplicated.

**TCP (Transmission Control Protocol)** sits on top of IP and adds reliability.

**Analogy:** Imagine you're shipping 100 pages of a novel overseas.
- **IP** is the postal service — it delivers packages but doesn't guarantee order or completeness.
- **TCP** is you numbering every page (1 of 100, 2 of 100...) and requiring a signed receipt for each one, with a policy of resending any page that isn't acknowledged within a timeout.

### The TCP Three-Way Handshake

Before any data flows, TCP establishes a connection with a "handshake":

```
Client → Server:  "SYN" (I want to connect, starting at sequence #100)
Server → Client:  "SYN-ACK" (OK, I'm ready, starting at sequence #300)
Client → Server:  "ACK" (Got it, let's go)
```

Now both sides are synchronized and data can flow. This handshake takes ~1 round trip — which matters for latency.

### TCP vs UDP

| | TCP | UDP |
|-|-----|-----|
| Reliability | Guaranteed delivery, ordering | Best-effort, no guarantees |
| Speed | Slower (overhead of ACKs) | Faster |
| Use cases | Web, email, file transfers | Video streaming, gaming, DNS |

**Why UDP for video?** A dropped frame is better than pausing to resend it — by the time it arrives, it's useless anyway.

---

## Part 4: HTTP — The Language of the Web

Once TCP gives you a reliable connection, you need a language to communicate. **HTTP (HyperText Transfer Protocol)** is that language — a set of rules for how browsers and servers talk to each other.

**Analogy:** If TCP is a phone call (establishing the connection), HTTP is the conversation script — who speaks first, how you ask for things, and what format the answers come in.

### Anatomy of an HTTP Request

```
GET /api/users/123 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGc...
Accept: application/json
```

- **Method**: What you want to do (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`)
- **Path**: What resource you're acting on (`/api/users/123`)
- **Headers**: Metadata about the request (auth token, content type, etc.)
- **Body**: Data you're sending (for POST/PUT)

### Anatomy of an HTTP Response

```
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=3600

{"id": 123, "name": "Santosh", "email": "..."}
```

- **Status code**: How did it go?
- **Headers**: Metadata about the response (caching instructions, content type, etc.)
- **Body**: The actual data

### HTTP Status Codes (The Ones You Must Know)

| Code | Meaning | When you'll see it |
|------|---------|-------------------|
| 200  | OK | Successful request |
| 201  | Created | POST that made a new resource |
| 301  | Moved Permanently | URL redirects (cached by browser) |
| 302  | Found (Temporary Redirect) | Temporary redirects |
| 400  | Bad Request | Client sent malformed data |
| 401  | Unauthorized | Not authenticated |
| 403  | Forbidden | Authenticated but not allowed |
| 404  | Not Found | Resource doesn't exist |
| 429  | Too Many Requests | Rate limit hit |
| 500  | Internal Server Error | Server bug |
| 503  | Service Unavailable | Server overloaded or down |

### HTTP/1.1 vs HTTP/2 vs HTTP/3

| Version | Key improvement |
|---------|----------------|
| HTTP/1.1 | One request per TCP connection (workaround: connection pooling) |
| HTTP/2 | **Multiplexing** — many requests over one connection simultaneously |
| HTTP/3 | Built on **QUIC** (UDP-based) — eliminates TCP head-of-line blocking |

---

## Part 5: HTTPS — The Sealed Envelope

HTTP sends everything in plain text. Anyone between you and the server — your ISP, a router, a coffee shop network — can read it. **HTTPS** adds **TLS (Transport Layer Security)** encryption.

**Analogy:** HTTP is a postcard — anyone handling it can read what's written. HTTPS is a sealed, tamper-evident envelope — only the recipient can open it.

### What TLS Does
1. **Authentication**: Proves you're talking to the real server (via SSL certificates signed by a trusted Certificate Authority)
2. **Encryption**: Encrypts all data in transit so it can't be read if intercepted
3. **Integrity**: Ensures data wasn't tampered with in transit

### The TLS Handshake (High Level)
1. Client says hello and lists encryption algorithms it supports
2. Server responds with its SSL certificate and chosen algorithm
3. Client verifies the certificate is valid and signed by a trusted CA
4. Both sides derive a shared encryption key
5. Encrypted communication begins

This adds latency (~1–2 round trips) before data flows. **TLS 1.3** (current) reduced this to 1 round trip.

---

## System Design Relevance

When designing systems, these concepts show up constantly:

| Decision | Why it matters |
|----------|---------------|
| **Always use HTTPS** | Never send user data unencrypted |
| **DNS TTL tuning** | Low TTL = faster failover, more DNS queries. High TTL = better performance, slower changes |
| **HTTP/2 for APIs** | Multiplexing reduces latency under high request volume |
| **TCP handshake overhead** | Motivates connection pooling and long-lived connections |
| **Status codes in APIs** | Correct codes enable proper client-side retry/error handling |

---

## Quick Reference Cheat Sheet

```
URL: https://api.example.com:443/users/123?format=json

https    → Protocol (HTTPS = HTTP + TLS encryption)
api      → Subdomain
example  → Domain name
.com     → TLD (Top Level Domain)
:443     → Port (443 is default for HTTPS, often omitted)
/users/123 → Path
?format=json → Query string
```

---

*Next: Topic 2 — The Journey of a URL Request (putting it all together)*
