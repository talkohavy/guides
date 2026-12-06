# Caching: Introduction

> **A cache is a fast copy of slow data. Every caching decision is a trade between speed and freshness.**

---

## 1. What is a cache?

Let's say your API returns a user's profile. Every request runs a query against PostgreSQL that takes **20ms**. The profile changes maybe once a month, but it's requested **thousands of times per minute**.

So you're asking the database the same question, getting the same answer, thousands of times. That's wasted work.

A cache stores the answer **somewhere faster**, usually memory, so the next time someone asks, you answer in **under a millisecond** without touching the database.

```text
without a cache:   request ──► database (20ms) ──► response

with a cache:      request ──► cache (0.5ms) ── hit ──► response
                                  │
                                 miss
                                  ▼
                               database (20ms) ──► store in cache ──► response
```

That's it. Everything else in this guide is about the hard questions that come right after:

- **When** do I put data into the cache?
- **How long** do I keep it there?
- **What** do I throw away when memory is full?
- **How** do I keep the copy in sync with the source?
- **What goes wrong** under heavy load?

> **"There are only two hard things in Computer Science: cache invalidation and naming things."**
> Phil Karlton

---

## 2. The basic vocabulary

| Term                  | Meaning                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------- |
| **Cache hit**         | The data was in the cache. Fast path.                                                       |
| **Cache miss**        | The data wasn't in the cache, so we went to the source. Slow path.                          |
| **Hit ratio**         | Hits ÷ total requests. The single most important cache metric.                             |
| **Source of truth**   | Where the real data lives (usually a database). **The cache is only a copy.**              |
| **TTL** (time to live) | How long an entry stays in the cache before it expires.                                    |
| **Stale data**        | A cached value that no longer matches the source of truth.                                  |
| **Eviction**          | Removing entries to make room when the cache is full.                                       |
| **Invalidation**      | Removing or updating an entry because the source changed.                                   |
| **Cold cache**        | An empty cache (after a deploy or restart). Every request is a miss.                        |
| **Warm cache**        | A cache already full of the data people ask for.                                            |

---

## 3. Why caching works: locality

Caches work because real access patterns are **not random**:

- **Temporal locality**: something accessed now will probably be accessed again soon. (A trending post, a user who's currently logged in.)
- **Spatial locality**: something near what was accessed will probably be accessed too. (The next page of results, the next video segment.)
- **Power law (Pareto)**: a small portion of the data gets most of the traffic. Often around **20% of the keys get 80% of the requests**, and on social platforms it's even more extreme.

That last one is why a cache doesn't need to hold everything. **A cache holding 1% of your data can serve 90% of your requests**.

---

## 4. Hit ratio: the number that matters

The average latency of a cached read path:

```text
average latency = hit ratio × cache latency + (1 - hit ratio) × source latency
```

With a 1ms cache in front of a 20ms database:

| Hit ratio | Average latency | Database load (of 10,000 req/s) |
| --------- | --------------- | -------------------------------- |
| 0%        | 20 ms           | 10,000 req/s                     |
| 80%       | 4.8 ms          | 2,000 req/s                      |
| 95%       | 1.95 ms         | 500 req/s                        |
| 99%       | 1.19 ms         | 100 req/s                        |

Notice the last column. **Going from 95% to 99% cuts the database load by 5x**. That's why people obsess over the last few percent of hit ratio.

🗣️ "With a 99% hit ratio, the database only sees 1% of the reads, so the cache is effectively what lets us run on a single database primary."

---

## 5. Caching happens at every layer

When you say "we added caching", an interviewer will want to know **where**. A single request can pass through many caches:

```text
browser cache ──► CDN ──► reverse proxy ──► app (in-process) ──► distributed cache ──► database
  (HTTP)         (edge)    (Nginx, Varnish)   (a Map in memory)    (Redis, Memcached)    (buffer pool)
```

| Layer                         | Example                                 | What it caches                                | Latency       |
| ----------------------------- | --------------------------------------- | --------------------------------------------- | ------------- |
| **Browser**                   | HTTP cache, React Query, Service Worker | Static assets, API responses                  | ~0 (no network) |
| **CDN**                       | Cloudflare, CloudFront, Fastly          | Static files, images, video, public API responses | 10-50 ms (nearby edge) |
| **Reverse proxy / gateway**   | Nginx, Varnish                          | Full HTTP responses                           | ~1 ms         |
| **In-process (local)**        | A `Map`, LRU cache, Caffeine (Java)     | Hot objects, config, feature flags            | nanoseconds   |
| **Distributed cache**         | Redis, Memcached, Valkey                | Query results, sessions, computed objects     | ~0.5-1 ms     |
| **Database**                  | Postgres shared buffers, MySQL buffer pool | Recently read pages                        | (inside the DB) |
| **OS / hardware**             | Page cache, CPU L1/L2/L3                | Disk blocks, memory lines                     | ns to µs      |

**The rule of thumb: the closer the cache is to the user, the faster it is, and the harder it is to invalidate.** A value in your Redis can be deleted in a millisecond. A response cached in a million browsers can't be deleted at all, you can only wait for it to expire.

See [HTTP Caching](./http-caching.md) for the browser and CDN layers, and [Distributed Caching](./distributed-caching.md) for in-process vs Redis.

---

## 6. What should (and shouldn't) be cached?

A good candidate for caching is:

- ✅ **Read often**: the same data is requested many times
- ✅ **Expensive to get**: a slow query, a heavy computation, a call to a slow or paid external API
- ✅ **Changes rarely** compared to how often it's read
- ✅ **Tolerates some staleness**: showing a 30-second-old value is acceptable

A bad candidate:

- ❌ **Changes constantly** and must be exact: an account balance at checkout, seat availability at the moment of booking
- ❌ **Read once**: a one-time report, an audit log entry. You pay to store it and nobody reads it again.
- ❌ **Already cheap**: a primary key lookup on a small table may already be fast enough
- ❌ **Highly personalized and huge**: millions of variations, each read once, so the hit ratio would be terrible

🗣️ "I'd cache the product catalog, because it's read thousands of times per second and changes a few times a day. I would **not** cache stock levels at checkout. That read must be strongly consistent, so it goes to the database."

### What do we actually store?

- **Database query results**: `products:category:shoes:page:1`
- **Domain objects**: `user:42` → the serialized user
- **Computed results**: a dashboard aggregate that takes 3 seconds to compute
- **Rendered output**: an HTML fragment, a full HTTP response
- **External API responses**: exchange rates, weather, geocoding results
- **Sessions & tokens**: where the cache **is** the main store (and then it must not lose data, see the [Distributed Caching](./distributed-caching.md) page)

---

## 7. The costs of caching

Caching isn't free. Every cache adds:

- **Staleness**: the copy can be out of date. You now have a **consistency** problem.
- **Complexity**: more code paths (hit, miss, error), more things to invalidate, more bugs that only show up under load.
- **Another system to run**: monitoring, memory sizing, failover. If everything depends on the cache, **the cache can become a single point of failure**.
- **Harder debugging**: "I fixed it in the database but users still see the old value."
- **Cold start risk**: if the cache is emptied, all traffic hits the database at once. See [Failure Modes](./cache-failure-modes.md).

🗣️ "Before adding a cache, I'd check if the query itself can be fixed with an index. A cache hides a slow query, it doesn't fix it, and it adds a consistency problem we have to manage forever."

---

## 8. What to monitor

| Metric                    | Why it matters                                                              |
| ------------------------- | --------------------------------------------------------------------------- |
| **Hit ratio**             | Is the cache even helping? Watch for sudden drops.                          |
| **Latency** (p50, p99)    | A slow cache is worse than no cache, because you pay for it on every miss too. |
| **Eviction rate**         | High evictions = memory too small, and useful data is being thrown out.     |
| **Memory usage**          | How close you are to the limit.                                             |
| **Key count & big keys**  | A few huge values can hurt everyone. See [Failure Modes](./cache-failure-modes.md). |
| **Source load**           | The real goal: is the database actually getting fewer requests?            |

---

## 9. The rest of this guide

| Page                                                  | Answers                                                               |
| ----------------------------------------------------- | --------------------------------------------------------------------- |
| [Caching Strategies](./caching-strategies.md)         | When does data enter the cache, and what happens on a write? (cache-aside, read-through, write-through, write-behind, write-around, refresh-ahead) |
| [Eviction Policies](./eviction-policies.md)           | What do we throw out when memory is full? (LRU, LFU, TTL...)          |
| [Invalidation & Consistency](./cache-invalidation.md) | How do we keep the copy correct? (TTL, delete vs update, race conditions, key design) |
| [Failure Modes](./cache-failure-modes.md)             | What goes wrong under load? (stampede, penetration, avalanche, hot keys) |
| [Distributed Caching](./distributed-caching.md)       | Local vs shared caches, multi-level caching, sharding, Redis vs Memcached |
| [HTTP Caching](./http-caching.md)                     | Browser and CDN caching: `Cache-Control`, `ETag`, cache busting       |
| [Cheat Sheet](./cheat-sheet.md)                       | Every term in one line, plus how to say it in an interview            |

---

## Minimal mental model (keep this)

> **A cache is a fast copy of slow data. It's never the source of truth** (unless you decide it is, and then it's not really a cache).
>
> It works because of **locality** and **power-law** traffic: a small cache serves most requests.
>
> The **hit ratio** is everything. 95% → 99% means 5x less load on the database.
>
> Caches exist at **every layer**, from the browser to the CPU. **The closer to the user, the faster, and the harder to invalidate.**
>
> Cache what's **read often, expensive, and tolerates staleness**. Every cache buys speed with **staleness and complexity**.
