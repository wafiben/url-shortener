# URL Shortener

> A service that converts long URLs into short, unique aliases and redirects users to the original URL when they visit them.

## 1. Problem Statement

Design a service like Bitly or TinyURL: users submit a long URL and receive a short one; visiting the short URL redirects to the original. The system is heavily **read-dominated** (far more redirects happen than new URLs get created), which shapes almost every decision below.

## 2. Requirements

### Functional
- [ ] Shorten a long URL into a unique short code
- [ ] Redirect a short URL to its original long URL
- [ ] Allow optional custom aliases (e.g. `short.ly/my-brand`)
- [ ] Support link expiration (optional TTL)
- [ ] Basic analytics: click count per link

### Non-functional
- **Scale**: 100M URLs created total, 1B redirects/day
- **Latency**: redirect must be < 100ms p99 — this is on the critical path of someone's click
- **Availability**: 99.99% for redirects (creation can tolerate slightly lower availability)
- **Consistency**: eventual consistency is fine — a slight delay in a new URL becoming available everywhere is acceptable; redirects should never point to the wrong destination

## 3. Back-of-Envelope Estimation

| Metric | Estimate |
|---|---|
| New URLs created/day | ~1M/day (100M total over ~100 days early growth, then steady) |
| Redirects/day | 1B/day → ~11,500/sec average, ~50,000/sec peak |
| Read:write ratio | ~1000:1 — massively read-heavy |
| Storage per record | ~500 bytes (long URL + metadata) |
| Total storage (100M URLs) | 100M × 500B = 50GB — small enough to fit in memory eventually, but keep on disk with heavy caching |
| Short code space needed | Base62 (a-z, A-Z, 0-9), 7 characters = 62^7 ≈ 3.5 trillion combinations — comfortably covers 100M+ URLs |

The read:write ratio is the single number that drives this whole design — this system lives or dies on caching, not on write throughput.

## 4. API Design

```
POST /api/v1/shorten
  body: { long_url, custom_alias?, expires_at? }
  returns: { short_url, code }

GET /{code}
  returns: 301/302 redirect to the long URL

GET /api/v1/stats/{code}
  returns: { click_count, created_at, expires_at }
```

`301` (permanent redirect) is tempting for caching, but `302` (temporary) is usually the right choice in production — it keeps every redirect passing through your server, which is what makes click analytics possible. `301` gets cached by browsers, silently breaking analytics and making expiration/removal invisible to returning users.

## 5. High-Level Architecture

```mermaid
graph LR
  Client --> LB[Load Balancer]
  LB --> API[API Service]
  API --> Cache[(Redis Cache)]
  API --> DB[(Database - source of truth)]
  API --> Queue[(Async Queue)]
  Queue --> Analytics[Analytics Service]
```

**Flow of a redirect (the hot path):**
1. Request hits the API service with a short code.
2. Check Redis cache first — cache hit means near-instant response, no DB touch at all.
3. On cache miss, look up the database, populate the cache, then redirect.
4. Click event is pushed to an async queue — analytics processing happens completely off the critical path so it never adds latency to the user-facing redirect.

**Flow of URL creation (the cold path, much lower volume):**
1. Generate a unique short code (see deep dive).
2. Write to the database.
3. Optionally pre-warm the cache for immediate availability.

## 6. Data Model

```
urls(code PK, long_url, user_id, created_at, expires_at, click_count)
```

- A simple key-value shape — this barely needs a relational database at all. A **NoSQL key-value store (DynamoDB, or even just Redis-backed with a durable store behind it)** fits naturally, since lookups are always by exact code, never by complex query.
- If custom analytics/reporting is needed later (e.g. "top 10 URLs this week"), a secondary analytics store (columnar DB or a data warehouse fed by the async queue) handles that — keep it out of the hot-path database entirely.

## 7. Deep Dive: Generating Unique Short Codes

This is the one genuinely interesting problem in an otherwise simple system. Three approaches:

**Option A — Hash the long URL (MD5/SHA256), take first 7 characters**
Simple, but collisions are possible (two different URLs hashing to the same prefix), and you can't easily support "shorten the same URL twice into different codes" if a user wants that.

**Option B — Base62 encode an auto-incrementing ID**
A central counter (e.g. a DB sequence, or a dedicated ID-generation service) hands out a unique integer, which gets base62-encoded into the short code. Guarantees uniqueness by construction — no collision checking needed at all. The downside is the counter becomes a single point of coordination.

**Option C — Pre-generated code pool**
A background service generates and stores unused random codes ahead of time in a pool; each new URL just pops one off the pool. Removes the write-time coordination bottleneck, at the cost of needing to manage and replenish the pool.

**Chosen approach: Option B (base62-encoded counter), with the counter sharded across ranges.**

Rather than one global counter (a bottleneck and single point of failure), each API server is handed a **range of IDs** to consume locally (e.g. server A gets IDs 1–10,000, server B gets 10,001–20,000) via a lightweight coordination service. Each server then generates codes from its local range without needing to talk to anything else per-request. When a server exhausts its range, it requests a new one. This gets the simplicity and guaranteed-uniqueness of counter-based generation without making every single URL creation wait on a shared, contended resource.

## 8. Trade-offs & Alternatives Considered

| Decision | Chosen approach | Alternative | Why chosen over alternative |
|---|---|---|---|
| Code generation | Sharded counter + base62 | Hash-based (MD5 prefix) | Avoids collision handling entirely; guaranteed uniqueness by construction |
| Redirect type | 302 (temporary) | 301 (permanent) | 301 gets cached by browsers, silently breaking click analytics and link expiration |
| Database | NoSQL key-value store | Relational (Postgres/MySQL) | Access pattern is pure key lookup — no joins or complex queries needed; NoSQL scales horizontally more naturally for this shape |
| Analytics | Async via queue | Synchronous increment on each redirect | Synchronous writes on every redirect would add latency and DB load directly on the critical path |

## 9. Failure Modes & Recovery

| Failure | Impact | Detection | Mitigation |
|---|---|---|---|
| Redis cache goes down | Every redirect falls through to the DB | Health check / error rate spike | DB should be provisioned to handle full read load on its own as a fallback; cache is an optimization, not a dependency for correctness |
| ID-range coordinator is down | Servers can't get new ID ranges | Failed range request | Servers hold a buffer of unused IDs from their current range; only fails if the coordinator is down long enough to exhaust every server's buffer simultaneously |
| Analytics queue backs up | Click counts lag behind reality | Queue depth monitoring | Acceptable — analytics is explicitly eventual-consistency; redirects themselves are unaffected |
| Malicious URL submitted (phishing, malware links) | Reputational/safety risk | URL safety-check integration (e.g. Google Safe Browsing API) at creation time | Reject or flag known-malicious URLs before short code is even issued |

## 10. Scaling Further (10x / 100x)

At 10x (10B redirects/day), a single-region cache and DB setup starts to strain — I'd move to **multi-region deployment** with the cache and read replicas placed close to users geographically, since redirects are latency-sensitive and don't require strong consistency across regions.

At 100x, I'd reconsider the database layer entirely — sharding the key-value store by a hash of the short code so no single node holds the whole dataset, and treating the cache layer as a multi-tier system (local in-memory cache per server, plus a shared Redis layer) to squeeze out every bit of the read-heavy advantage this system has.

## What I'd Do Differently

- I'd build in URL safety checking (phishing/malware detection) from day one rather than as an afterthought — a URL shortener is a natural target for abuse, and this is exactly the kind of requirement that's easy to skip in a "toy" design but matters immediately in production.
- I'd load-test the cache-miss path specifically (not just the cache-hit path) to understand true worst-case latency, since cache-hit numbers alone can be misleadingly good.
- I'd add rate limiting on URL creation early — this is a natural place to plug in the Rate Limiter system from this same portfolio, protecting the ID-range coordinator from abuse.