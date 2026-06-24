# Topic 3: Load Balancers
### Distributing Traffic at Scale

---

## The Problem

Imagine you open a wildly popular restaurant. On day one, you have one chef handling every order. It works fine. Then you get featured in a food magazine, and suddenly 500 people show up. One chef cannot handle 500 orders. You hire more chefs.

But now you have a new problem: how do customers know which chef to order from? You need a **host at the front** who receives every customer and directs them to the right station.

That host is your **load balancer**.

---

## What a Load Balancer Does

A load balancer sits in front of a pool of servers and:
1. **Receives** all incoming requests
2. **Decides** which server should handle each request
3. **Forwards** the request to that server
4. **Returns** the server's response to the client

The client only ever sees the load balancer's address. The individual servers are invisible to the outside world.

```
                    ┌──────────────┐
                    │              │──→ Server 1
Client → Request →  │ Load Balancer│──→ Server 2
                    │              │──→ Server 3
                    └──────────────┘
```

---

## L4 vs L7 Load Balancing

This is one of the most common interview topics. The "L" refers to the **OSI model layer** the balancer operates at.

### L4 (Transport Layer) — The Traffic Cop

An L4 load balancer routes based on **IP address and TCP port** only. It does NOT look at the content of the request.

**Analogy:** A traffic cop directing cars at an intersection. They see the car (IP packet) and wave it left or right, but they have no idea if there's a CEO or a pizza delivery person inside. They just route the vehicle.

**How it works:**
- Sees: Source IP, Destination IP, Port, Protocol (TCP/UDP)
- Does NOT see: HTTP headers, cookies, URL paths, request bodies
- Routes: Based purely on network-level info
- Speed: Very fast — minimal processing
- Use case: High-volume, low-latency routing where content doesn't matter

**Example tools:** AWS Network Load Balancer (NLB), HAProxy (in TCP mode)

### L7 (Application Layer) — The Smart Concierge

An L7 load balancer actually reads the HTTP request — headers, URL, cookies, everything.

**Analogy:** A hotel concierge who reads your request and directs you accordingly. "You want the gym? That's on floor 2. You want the restaurant? Floor 15. You have a VIP badge? The executive lounge is this way." They read what you're asking for and route accordingly.

**How it works:**
- Sees: Full HTTP headers, URL paths, cookies, request bodies
- Can route: Based on URL path, user type, geographic location, A/B test bucket
- Can do: SSL termination, request transformation, response caching
- Use case: Smart routing, API gateways, microservices

**Example tools:** AWS Application Load Balancer (ALB), Nginx, HAProxy (in HTTP mode)

### L4 vs L7 Comparison

| Feature | L4 | L7 |
|---------|----|----|
| What it inspects | IP + Port | Full HTTP content |
| Speed | Faster | Slower (more work) |
| SSL termination | No | Yes |
| Path-based routing | No | Yes |
| Cookie-based routing | No | Yes |
| Cost | Lower | Higher |
| Example: route `/api` to one server, `/static` to another | ❌ | ✅ |

**When to use which in system design:**
- L4: Raw throughput, TCP-level balancing, non-HTTP protocols
- L7: Web apps, APIs, microservices, anything requiring content-aware routing

---

## Load Balancing Algorithms

How does the load balancer decide *which* server gets the next request?

### Round Robin
**The simplest approach.** Requests go to servers in rotation: 1, 2, 3, 1, 2, 3...

**Analogy:** A card dealer at a poker table — deals one card to each player in turn, going around the table.

- ✅ Simple, even distribution
- ❌ Ignores server load — a slow server gets requests at the same rate as a fast one
- Best for: Servers with similar capacity and stateless requests

### Weighted Round Robin
Same as round robin, but some servers get more requests based on their weight.

Server A (weight 3): gets 3 requests  
Server B (weight 1): gets 1 request  

- Use when: Servers have different hardware capacities

### Least Connections
Routes to the server with the **fewest active connections** at this moment.

**Analogy:** Choosing the shortest checkout line at a grocery store.

- ✅ Better for long-lived connections or variable request times
- ❌ More complex — load balancer needs to track connection counts
- Best for: Connections of highly variable duration (e.g., file uploads, long-polling)

### Least Response Time
Routes to the server currently responding fastest.

- ✅ Sends traffic to the healthiest, least-loaded servers naturally
- ❌ More overhead to track
- Best for: When minimizing user-perceived latency is critical

### IP Hash (Sticky Sessions)
Hash the client's IP address to consistently route them to the same server.

**Analogy:** "You always deal with your designated account manager." Same customer, same rep, every time.

- ✅ Ensures same user hits same server — great for session state stored locally on server
- ❌ Uneven distribution if some IPs generate more traffic. Fails if server goes down.
- Best for: Legacy apps that store session state on disk (bad design, but sometimes you inherit it)

### Cookie-Based Routing (L7 only)
Set a cookie on the user's first visit that tells the load balancer which server to use.

- More reliable than IP hash (IP can change, cookie doesn't)
- Common in production for stateful sessions

---

## Health Checks

A load balancer regularly pings each server to verify it's alive and healthy.

**Analogy:** A manager who calls each employee every 30 seconds to ask "are you okay?" If someone doesn't pick up three times in a row, they're taken off the duty roster.

Types of health checks:
- **TCP check**: Can I open a connection to port 80? (is the server alive at all?)
- **HTTP check**: Does `GET /health` return 200? (is the app responding correctly?)
- **Deep health check**: Does `/health` also verify DB connectivity? (is the whole stack healthy?)

If a server fails health checks, the load balancer stops sending it traffic. When it recovers and starts passing again, it's automatically added back.

This is how you achieve **zero-downtime deployments**: take servers out of rotation one at a time, update them, add them back.

---

## SSL Termination

One common L7 load balancer job: handle HTTPS encryption/decryption so backend servers don't have to.

```
Client ←(HTTPS/encrypted)→ Load Balancer ←(HTTP/plain)→ Backend Servers
```

**Benefits:**
- Centralizes certificate management (one cert, not one per server)
- Reduces CPU load on backend servers (TLS is compute-intensive)
- Easier to update SSL certificates

**Security note:** Traffic between load balancer and backend is unencrypted — only acceptable inside a trusted private network (VPC). For maximum security, you can re-encrypt on the backend leg too ("end-to-end TLS").

---

## Horizontal vs Vertical Scaling

Load balancers enable **horizontal scaling** — adding more servers instead of buying a bigger one.

| | Vertical Scaling | Horizontal Scaling |
|-|-----------------|-------------------|
| What you do | Upgrade one server (more RAM, CPU) | Add more servers |
| Requires load balancer? | No | Yes |
| Limit | Hardware maximums | Theoretically unlimited |
| Cost | Expensive beyond a point | More predictable |
| Failure risk | Single point of failure | One server fails, others continue |
| Complexity | Simple | Complex (state management, consistency) |

For FAANG-scale systems, horizontal scaling is almost always the answer. The load balancer is what makes it possible.

---

## Common Interview Questions on Load Balancers

**Q: What's the difference between L4 and L7 load balancing?**  
L4 routes at the network layer using IP and port — fast, no content inspection. L7 routes at the application layer — reads HTTP headers, URLs, cookies, enabling content-aware routing.

**Q: How do you handle session state with a load balancer?**  
Three options: (1) sticky sessions — route same user to same server; (2) shared session store — store sessions in Redis so any server can access them; (3) stateless design — put all state in a JWT token or cookie. Option 2 or 3 is preferred.

**Q: What happens if the load balancer goes down?**  
Single point of failure. Solution: run load balancers in HA (high availability) pairs with a virtual IP that fails over between them. Or use DNS-based redundancy across multiple load balancers.

**Q: How does a load balancer enable zero-downtime deployments?**  
Rolling deploy: take one server out of rotation, update it, health check passes, add it back. Repeat. At no point are all servers down simultaneously.

---

*Next: Topic 4 — CDNs (Content Delivery Networks)*
