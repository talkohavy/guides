# Caching Cheat Sheet

> **Every caching term in one line, and short answers to the questions interviewers actually ask.**

---

## 1. Glossary

### Basics

| Term                  | One line                                                                     |
| --------------------- | ---------------------------------------------------------------------------- |
| **Cache hit / miss**  | Found in the cache / had to go to the source                                 |
| **Hit ratio**         | Hits ÷ requests. 95% → 99% cuts the source load by 5x                       |
| **Source of truth**   | Where the real data lives. The cache is a copy                               |
| **Working set**       | The data actively being accessed. Size the cache for this, not the whole dataset |
| **Cold / warm cache** | Empty (everything misses) / already full of popular data                     |
| **Cache warming**     | Pre-loading hot keys before sending traffic                                  |
| **Locality**          | Recently/nearby accessed data gets accessed again. Why caches work           |

### Strategies

| Term                | One line                                                                        |
| ------------------- | ------------------------------------------------------------------------------- |
| **Cache-aside**     | The app checks the cache, loads from the DB on a miss, and fills the cache     |
| **Read-through**    | The cache loads from the DB on a miss itself (the app only talks to the cache) |
| **Write-through**   | Write to the cache and the DB synchronously, together                          |
| **Write-behind / write-back** | Write to the cache now, flush to the DB later. Fast, can lose data   |
| **Write-around**    | Write only to the DB, skip the cache                                            |
| **Refresh-ahead**   | Reload hot keys before they expire                                              |
| **Write coalescing** | Many writes to one key collapse into one DB write (write-behind)              |
| **Cache pollution** | Filling the cache with data that's never read again                             |

### Expiration & eviction

| Term                 | One line                                                                     |
| -------------------- | ---------------------------------------------------------------------------- |
| **TTL**              | Time to live: how long until an entry expires. Bounds staleness             |
| **TTL jitter**       | Random extra TTL so keys don't expire together                               |
| **Eviction**         | Removing entries when memory is full. Bounds memory                          |
| **LRU / LFU / FIFO** | Evict least recently used / least frequently used / oldest inserted         |
| **Scan pollution**   | A one-time scan flushes the hot data out of an LRU cache                     |
| **W-TinyLFU / ARC**  | Modern policies combining recency + frequency (Caffeine uses W-TinyLFU)      |
| **Lazy expiration**  | Expired keys are removed when read (plus background sampling)                |

### Invalidation & consistency

| Term                          | One line                                                                   |
| ----------------------------- | -------------------------------------------------------------------------- |
| **Invalidation**              | Removing a cached entry because the source changed                         |
| **Delete-on-write**           | Update the DB, then delete the key. Deletes are idempotent                 |
| **Stale set**                 | A slow reader writes an old value back into the cache after the delete     |
| **Delayed double delete**     | Delete again after a short delay to catch stale sets                       |
| **Lease**                     | A token given on a miss. Invalidation voids it, so a stale set is rejected |
| **Dual-write problem**        | You can't update the DB and the cache atomically                           |
| **CDC (change data capture)** | Invalidate from the DB's change log (Debezium), so no change is missed     |
| **Namespace versioning**      | `products:v7:...`, bump the version to invalidate everything at once      |
| **Cache tags / surrogate keys** | Tag entries, purge everything with a tag                                 |
| **Negative caching**          | Cache "not found" too, with a short TTL                                    |
| **Stale-while-revalidate**    | Serve the stale value now, refresh in the background                       |
| **Stale-if-error**            | Serve the stale value when the source is down                              |
| **Soft TTL / hard TTL**       | Refresh after the soft TTL, delete after the hard TTL                      |
| **Read-your-writes**          | A user always sees their own latest write                                  |

### Failure modes

| Term                                   | One line                                                           |
| -------------------------------------- | ------------------------------------------------------------------ |
| **Cache stampede / thundering herd / dogpile** | A hot key expires, everyone reloads it at once              |
| **Cache breakdown**                    | Another name for a stampede on a single hot key                    |
| **Request coalescing / single-flight** | Only one request loads a key, the rest wait for its result         |
| **Probabilistic early expiration (XFetch)** | Each read has a growing chance to refresh before expiry       |
| **Cache penetration**                  | Requests for non-existent keys always miss and hit the DB          |
| **Cache avalanche**                    | Many keys expire together, or the cache dies                       |
| **Hot key**                            | One key overloads the single node that owns it                    |
| **Big key**                            | One huge value slows down its node                                 |
| **Fail open**                          | If the cache errors, treat it as a miss instead of failing        |

### Distributed caching

| Term                           | One line                                                                     |
| ------------------------------ | ---------------------------------------------------------------------------- |
| **Local / in-process cache**   | In the app's memory. Fastest, but one copy per server                        |
| **Distributed cache**          | A shared cache service (Redis, Memcached) over the network                   |
| **L1 / L2, near cache**        | A local cache in front of a distributed cache                                |
| **Consistent hashing**         | Adding a node moves only ~1/N of the keys                                    |
| **Virtual nodes**              | Each server appears many times on the ring, for even distribution           |
| **Hash slots**                 | Redis Cluster: 16,384 slots, `CRC16(key) % 16384`                            |
| **Hash tags**                  | `{user:42}:a` and `{user:42}:b` land in the same slot                        |
| **Client-side caching**        | Redis tracks what a client read, and pushes invalidations to it              |

### HTTP

| Term                         | One line                                                                    |
| ---------------------------- | --------------------------------------------------------------------------- |
| **`max-age` / `s-maxage`**   | Freshness for all caches / for shared caches (CDNs) only                    |
| **`public` / `private`**     | CDNs may store it / only the browser may                                    |
| **`no-cache` vs `no-store`** | Store but always revalidate / never store                                   |
| **`immutable`**              | Never changes, don't revalidate                                             |
| **`ETag` → `304`**           | Revalidate with a content hash, get "not modified" with no body             |
| **`Vary`**                   | Which request headers are part of the cache key                             |
| **Cache busting**            | Change the URL (content hash in filename) instead of invalidating           |
| **Origin shield**            | A middle CDN layer that collapses misses before the origin                  |

---

## 2. Questions you'll get, and how to answer

### "How would you add caching to this service?"

> "I'd start with **cache-aside** in front of the database, using Redis. On a read, check the cache, and on a miss, load from the database and set the key with a TTL. On writes, update the database and **delete** the key. The TTL is a safety net for anything the invalidation misses. I'd add **jitter** to the TTLs, and **request coalescing** for hot keys to avoid stampedes."

### "How do you keep the cache consistent with the database?"

> "A cache gives us **eventual consistency**, so the question is how stale we can be, and for how long. I update the database first, then delete the key. Deletes are idempotent, so concurrent writers can't leave an older value behind. There's still a rare **stale set** race and the **dual-write** problem if we crash between the two steps. For most data the **TTL bounds** that. For data where it matters, I'd drive invalidation from **CDC** on the database's change log. And for reads that must be strongly consistent, like stock at checkout, I bypass the cache."

### "Why delete the key instead of updating it?"

> "Two concurrent writers can update the database in one order and the cache in the other, leaving the cache with the older value until the TTL. A delete is **idempotent and order-independent**: the next reader always loads whatever the database has."

### "What happens if Redis goes down?"

> "We **fail open**: cache calls have tight timeouts, errors are treated as misses, and a **circuit breaker** stops us from paying the timeout on every request. The real risk is the database receiving the full traffic, so I'd run Redis with **replicas and automatic failover**, keep a small **local cache** on each server, and put a **concurrency limit** in front of the database so it degrades instead of collapsing."

### "How do you pick a TTL?"

> "It's a product question: how stale can this data be? Seconds for prices, minutes for profiles, a year for content-hashed assets. When we invalidate on write, the TTL is mostly a safety net, so it can be longer. And I always add jitter."

### "A key gets 200,000 reads per second. What do you do?"

> "That's a **hot key**. Sharding won't help, because one key lives on one node. I'd cache it **in-process** on each server for a few seconds, or **replicate it** under several suffixes so reads spread across nodes."

### "Someone is requesting random IDs that don't exist."

> "That's **cache penetration**: every request misses and hits the database. **Negative caching** handles repeated misses, and for random IDs, a **Bloom filter** of existing IDs rejects them before the cache or the database. Plus **rate limiting** clients that generate lots of 404s."

### "How do you cache a paginated list when items change?"

> "I cache **lists of IDs** separately from the **items**, and hydrate with a **multi-get**. An item update invalidates one key, and every list containing it shows the new data. The ID lists get a short TTL, or I bump a **namespace version** when membership changes."

### "Local cache or Redis?"

> "Both, as **L1 and L2**. A small in-process cache with a short TTL for the hottest, rarely-changing data, Redis as the shared cache for everything else. L1s are synced with **pub/sub invalidations**, with the short TTL covering missed messages."

### "How do you deploy a new frontend version without users getting stale files?"

> "Assets get **content-hashed filenames** and are cached as `public, max-age=31536000, immutable`. `index.html` is served with `no-cache`, so the browser revalidates it on every load and picks up the new hashes right away."

---

## 3. The one-breath summary

> "A cache is a **fast copy** of slow data, and the **hit ratio** is what matters. I default to **cache-aside** with **delete-on-write** and a **TTL as a safety net**. I protect the database from **stampedes** with request coalescing and stale-while-revalidate, from **penetration** with negative caching and Bloom filters, and from **avalanches** with TTL jitter and a highly available cache. The cache must make us **faster, never down**, so we **fail open**. And everything that changes the response goes in the **cache key**."

---

## Minimal mental model (keep this)

> **Strategy**: cache-aside + delete on write + TTL.
> **Consistency**: eventual, bounded by the TTL. Bypass the cache for strongly consistent reads.
> **Failures**: stampede → coalesce. Penetration → negative cache + Bloom filter. Avalanche → jitter + HA.
> **Scale**: L1 + L2, consistent hashing, multi-get.
> **HTTP**: hashed assets forever, HTML `no-cache`, user data `private`, secrets `no-store`.
