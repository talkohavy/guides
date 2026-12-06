# Failure Modes

> **A cache that works at low traffic can take your database down at high traffic. These are the classic ways it happens, and their named fixes.**

---

## 1. The map

| Problem                      | What happens                                                    | Main fixes                                                           |
| ---------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------------- |
| **Cache stampede**           | A hot key expires, thousands of requests reload it at once      | Request coalescing, locks, early refresh, stale-while-revalidate     |
| **Cache penetration**        | Requests for keys that **don't exist** always miss              | Negative caching, Bloom filter, input validation                     |
| **Cache avalanche**          | **Many** keys expire together, or the whole cache goes down     | TTL jitter, high availability, protecting the database, warm-up      |
| **Hot key**                  | One key gets so much traffic that one cache node can't handle it | Local (L1) cache, key replication                                   |
| **Big key**                  | One huge value slows down everyone sharing the node             | Split, compress, or don't cache it                                   |
| **Cold start**               | An empty cache after a deploy or restart sends everything to the DB | Cache warming, gradual traffic shifting                          |

These names come up a lot in interviews, so it's worth knowing all of them. Penetration, breakdown (another name for a stampede on one hot key) and avalanche are often asked as a trio.

---

## 2. Cache stampede (thundering herd / dogpile)

### The problem

The homepage data is cached, and served 5,000 times per second. It expires. In the next 100ms, before anyone has reloaded it:

```text
                          ┌──► miss ──► DB query (2s) ─┐
key expires ──► 500 reqs ─┼──► miss ──► DB query (2s) ─┼──► DB overloaded 💥
                          └──► miss ──► DB query (2s) ─┘
```

Every one of those requests misses and runs the same expensive query. The database slows down, so the queries take even longer, so more requests pile up. **One expiring key can take down the database.**

### - A. Request coalescing (single-flight)

**Only one request loads the value. Everyone else waits for that same result.**

Inside one process, it's a map of in-flight promises:

```js
const inFlight = new Map();

function singleFlight(key, loader) {
  if (inFlight.has(key)) return inFlight.get(key); // join the existing load

  const promise = loader().finally(() => inFlight.delete(key));
  inFlight.set(key, promise);
  return promise;
}

const user = await singleFlight(`user:${id}`, () => loadUserIntoCache(id));
```

With 20 API servers, this cuts 500 database queries down to **at most 20** (one per server). Go has this built in (`golang.org/x/sync/singleflight`), and CDNs and Nginx have it too (`proxy_cache_lock`).

### - B. A distributed lock

To get it down to exactly **one** load across all servers, use a short lock in the cache itself:

```js
async function getOrLoad(key, ttlSeconds, loader) {
  for (let attempt = 0; attempt < 20; attempt++) {
    const cached = await cache.get(key);
    if (cached) return JSON.parse(cached);

    // NX = only if it doesn't exist, PX = auto-expire, so a crashed holder can't block forever
    const gotLock = await cache.set(`lock:${key}`, '1', 'PX', 5000, 'NX');

    if (gotLock) {
      try {
        const value = await loader();
        await cache.set(key, JSON.stringify(value), 'EX', ttlSeconds);
        return value;
      } finally {
        await cache.del(`lock:${key}`);
      }
    }

    await sleep(50); // someone else is loading, check again shortly
  }

  return loader(); // gave up waiting: load it ourselves rather than fail
}
```

- ✅ One query, no matter how many servers
- ❌ Waiters add latency. Always put a **limit** on the waiting, and an expiry on the lock.

### - C. Serve stale while one request refreshes

The best user experience: **don't let anyone wait**. Keep serving the old value while a single request refreshes it in the background (**stale-while-revalidate**). Store a "soft" expiry inside the value, and keep the real TTL longer:

```text
value: { data, softExpiresAt: 12:00:00 }     real TTL: 12:05:00

12:00:01  request → soft-expired → take a refresh lock → return the stale data immediately
                                    └── one background reload
12:00:01  other requests → return the stale data (a refresh is already running)
```

### - D. Probabilistic early expiration (XFetch)

Instead of all requests discovering the expiry at the same moment, **each read has a small chance to refresh the value early**, and that chance grows as the expiry gets closer. One lucky request refreshes it before it actually expires. No locks, no coordination.

```js
// delta = how long the last recompute took, beta = aggressiveness (1 is a good default)
function shouldRefreshEarly({ delta, expiresAt }, beta = 1) {
  return Date.now() - delta * beta * Math.log(Math.random()) >= expiresAt;
}
```

`Math.log(Math.random())` is a negative number, usually small, occasionally large. So most reads see "not yet", and as `expiresAt` approaches, one read will say "refresh now". Values that are slow to compute (big `delta`) refresh earlier.

### - E. Refresh-ahead

For a handful of known hot keys, **never let them expire**: a background job reloads them on a schedule. See [Caching Strategies](./caching-strategies.md#7-refresh-ahead).

🗣️ "To prevent a **cache stampede** on hot keys, I'd use **request coalescing**, so only one request per key goes to the database, and serve **stale-while-revalidate**, so users get the old value instantly while one background request refreshes it."

---

## 3. Cache penetration

### The problem

Requests for **keys that don't exist** in the database:

```text
GET /users/99999999   → cache miss → DB: not found → nothing to cache
GET /users/99999999   → cache miss → DB: not found → nothing to cache
... 10,000 times per second
```

Since there's nothing to cache, **every request goes to the database**. It can be a bug (a client looping over deleted IDs), or an **attack**: random IDs on purpose, to bypass your cache and hit the database directly.

### - A. Negative caching

**Cache the "not found" too**, with a short TTL:

```js
const NOT_FOUND = '__NOT_FOUND__';

async function getUser(id) {
  const cached = await cache.get(`user:${id}`);
  if (cached === NOT_FOUND) return null;
  if (cached) return JSON.parse(cached);

  const user = await db.users.findById(id);
  if (!user) {
    await cache.set(`user:${id}`, NOT_FOUND, 'EX', 60); // short: the user might be created soon
    return null;
  }

  await cache.set(`user:${id}`, JSON.stringify(user), 'EX', 300);
  return user;
}
```

- ✅ Repeated lookups of the same missing key are free
- ❌ Doesn't help against **random** keys (every key is new), and wastes memory on them
- ⚠️ When the item is created, delete the negative entry (or keep its TTL short)

### - B. Bloom filter

Keep a [Bloom filter](../bloom-filter.md) of **all the IDs that exist**. Before touching the cache or the DB, ask it:

- "**Definitely not**" → return 404 immediately. No cache, no database.
- "**Maybe**" → continue as usual.

A Bloom filter holding 100 million IDs takes only about 120 MB at a 1% false positive rate, and never says "no" for an ID that exists.

### - C. Validate input, and rate limit

- Reject malformed IDs before any lookup (wrong format, negative, out of range).
- **Rate limit** clients that produce lots of 404s. See [How to design a rate limiter?](../how-to-design-a-rate-limiter.md).

🗣️ "To protect against **cache penetration**, I'd add **negative caching** with a short TTL for missing keys, and for random-key attacks, a **Bloom filter** in front, so IDs that definitely don't exist never reach the database."

---

## 4. Cache avalanche

### The problem

Not one key, but **a big part of the cache** misses at the same time:

1. **Synchronized expiry**: you loaded 1 million keys during startup or a batch job, all with a TTL of exactly 1 hour. One hour later, they all expire in the same second.
2. **The cache goes down**: a Redis node crashes or restarts, and its whole keyspace is suddenly a miss.

Either way, the database gets the full, uncached traffic at once, and it was never sized for that.

### The fixes

- **TTL jitter**: `ttl = base + random(0, 10%)`, so expiries spread out. See [Invalidation](./cache-invalidation.md#ttl-jitter).
- **High availability**: run the cache with **replicas and automatic failover** (Redis Sentinel, Redis Cluster, or a managed service like ElastiCache), so a node crash doesn't empty the cache.
- **Protect the database**: limit how many concurrent queries can reach it during a miss storm (a connection pool limit, a **circuit breaker**, or load shedding). Better to serve some errors than to lose the database for everyone.
- **Multi-level caching**: a small local cache on each server absorbs part of the traffic even when the shared cache is gone.
- **Serve stale**: if you have stale values (soft TTL), return them while the cache recovers.

🗣️ "To avoid an **avalanche**, I'd add **jitter** to the TTLs, run Redis with **replicas and automatic failover**, and put a **concurrency limit** in front of the database, so that if the cache does go down, the database degrades instead of collapsing."

---

## 5. Hot keys

### The problem

In a distributed cache, each key lives on **one node**. A celebrity's profile, a viral post, or the global config key gets 200,000 reads per second. That single node maxes out its CPU or network, while the other nodes sit idle. Sharding doesn't help: **one key can't be split across shards**.

### The fixes

- **Local (L1) cache**: keep hot keys in each API server's memory for a few seconds. 50 servers × one read every 5 seconds is nothing, instead of 200,000 reads per second on one node.
- **Key replication (key splitting)**: store N copies under different keys that land on different nodes, and read a random one:

  ```text
  config:global:0   config:global:1   ...   config:global:9
  read:  config:global:{random 0-9}
  write: update all 10 copies
  ```

- **Read replicas** of the cache node, and spread reads across them.

**Detecting hot keys**: Redis has `redis-cli --hotkeys` (works with an LFU eviction policy), and most managed services show per-key metrics. In an interview, say you'd monitor per-node load, because an uneven node is the symptom.

🗣️ "For **hot keys**, sharding doesn't help, since a key lives on a single node. I'd add a short-lived **in-process cache** on each server for those keys, or **replicate the key** under several suffixes so reads spread across nodes."

---

## 6. Big keys

### The problem

A single cached value of 10 MB: a huge JSON list, a whole user's history, a set with millions of members.

- Every read moves 10 MB over the network. At 1,000 reads per second, that's **10 GB per second** from one node.
- In Redis, which handles commands one at a time per thread, a slow operation on a huge value **blocks everyone else** on that node for a moment.
- Deleting it with `DEL` can block too (use `UNLINK`, which frees the memory in the background).

### The fixes

- **Split it**: paginate (`feed:42:page:1`), or use a structure you can read partially (a hash, a sorted set with range reads) instead of one big blob.
- **Compress** large values (gzip, zstd). Trades a little CPU for a lot of memory and bandwidth.
- **Cache less**: only the fields the client actually needs.
- **Find them**: `redis-cli --bigkeys` and `MEMORY USAGE key`.

🗣️ "I'd keep cached values small. For something like a user's full history, I'd cache **pages** or use a sorted set, so a read fetches only what it needs instead of moving a huge blob on every request."

---

## 7. Cold start & cache warming

### The problem

You deploy a new cache cluster, flush the cache, or change the key format (`user:v2:...`). Now the cache is empty, the hit ratio is **0%**, and the database takes 100% of the read traffic, possibly 20x more than usual.

### The fixes

- **Cache warming**: before sending traffic, pre-load the hottest keys (from yesterday's access logs, or the top N products) with a script.
- **Shift traffic gradually**: move 5%, then 20%, then 100% of traffic to the new cache or the new key version, so it fills up slowly.
- **Don't flush on deploy**. Use **versioned keys** for format changes, and let old keys expire on their own.
- Stampede protection (section 2) keeps the warm-up from turning into a stampede.

🗣️ "Before switching traffic to a new cache cluster, I'd **warm it** with the hottest keys from the access logs, and shift traffic **gradually**, so the database never sees the full cold-cache load at once."

---

## 8. When the cache itself is down or slow

A cache should make you faster. **It should never be the reason you're down.**

- **Short timeouts** on cache calls (say 50-100ms). A slow cache is worse than a missing one, because every request waits for it **and then** goes to the database.
- **Fail open**: if the cache errors, treat it as a miss and go to the database (with the database protection from section 4).
- **Circuit breaker**: if the cache keeps failing, stop calling it for a while, instead of paying the timeout on every request.
- **Don't let the cache become the database**. If losing the cache would lose data (sessions, carts, rate-limit counters you can't afford to reset), then it's a **data store**, and it needs persistence, replication and backups like one. Be explicit about which one you're running.

```js
async function cacheGet(key) {
  try {
    return await withTimeout(cache.get(key), 50);
  } catch {
    metrics.increment('cache.error');
    return null; // fail open: behave like a miss
  }
}
```

🗣️ "Cache calls have **tight timeouts**, and on errors we **fail open** and treat it as a miss, with a **circuit breaker** so we don't pay the timeout on every request. The cache is an optimization: if it's down, we should be slower, not broken."

---

## Minimal mental model (keep this)

> **Stampede**: one hot key expires, everyone reloads it. → **Coalesce** (one loader per key), **lock**, **refresh early**, **serve stale**.
>
> **Penetration**: keys that don't exist always miss. → **Negative caching**, **Bloom filter**, input validation.
>
> **Avalanche**: many keys expire together, or the cache dies. → **TTL jitter**, **replicas + failover**, **protect the database**.
>
> **Hot key**: one key overloads one node. → **Local L1 cache**, **key replication**.
>
> **Big key**: one huge value blocks a node. → **Split, compress, cache less**.
>
> **Cold start**: empty cache after a deploy. → **Warm it**, shift traffic **gradually**.
>
> The cache must make you **faster, never down**: tight timeouts, **fail open**, circuit breaker.
