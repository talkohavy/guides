# Invalidation & Consistency

> **The moment you cache something, you have two copies. Invalidation is the art of keeping the copy from lying for too long.**

---

## 1. The problem

```text
12:00  user:42 → { name: "Tal" }     in the DB and in the cache
12:01  user renames to "Tal K."      the DB is updated
12:01  GET /users/42                 the cache still says "Tal"  ← stale
```

There are only 2 ways to make the cache stop lying:

1. **Wait**: the entry **expires** (TTL)
2. **Act**: when the source changes, **invalidate** the entry (delete or update it)

Real systems use **both**: act on writes for freshness, and keep a TTL as a **safety net** for whatever the invalidation misses.

🗣️ "I always set a TTL, even when I invalidate on writes. Invalidation gives us freshness, the TTL **bounds the damage** of any invalidation bug or race to a few minutes."

---

## 2. TTL: invalidation by waiting

### Choosing a TTL

**The TTL is the answer to: "how stale is this data allowed to be?"** It's a product question, not a technical one.

| Data                                   | Reasonable TTL | Why                                            |
| -------------------------------------- | -------------- | ---------------------------------------------- |
| Exchange rates, stock prices (display) | 5-30 seconds   | Changes constantly, small staleness is fine    |
| Product details, user profile          | 5-60 minutes   | Changes rarely, invalidated on write anyway    |
| Config, feature flags                  | 30-60 seconds  | Must propagate quickly, but is read everywhere |
| Static content with versioned URLs     | 1 year         | The content at that URL never changes          |
| "Not found" results (negative cache)   | 30-60 seconds  | Short, so a newly created item appears quickly |

### TTL jitter

If you cache 100,000 keys at startup, all with a TTL of exactly 1 hour, **they all expire at the same second**. Then 100,000 misses hit the database together. That's a **cache avalanche** (see [Failure Modes](./cache-failure-modes.md)).

The fix: add randomness.

```js
const ttl = 3600 + Math.floor(Math.random() * 300); // 60 to 65 minutes
await cache.set(key, value, 'EX', ttl);
```

🗣️ "I'd add **jitter** to the TTLs, so keys written together don't expire together."

### Pure TTL is a valid strategy

For some data, explicit invalidation isn't worth the complexity. "The leaderboard refreshes every 30 seconds" is a perfectly good product decision, and the code becomes trivial.

---

## 3. Invalidation on write

When the source changes, remove the cached copy, so the next read reloads it.

```js
async function updateUser(userId, changes) {
  await db.users.update(userId, changes); // 1. the source of truth first
  await cache.del(`user:${userId}`);      // 2. then invalidate
}
```

Simple. But there are 4 subtle questions in these 2 lines, and each one is a favorite interview follow-up:

1. Should we **update** the cache or **delete** the key?
2. Why the **database first**, and not the cache first?
3. Can a reader still put a stale value back?
4. What if the app **crashes between** line 1 and line 2?

---

## 4. Update the cache, or delete it?

**Delete. Almost always.**

Updating the cache on write (`cache.set(key, newValue)`) looks smarter, it saves the next miss. But with 2 concurrent writers, the cache can end up with the **older** value:

```text
Writer A                         Writer B
─────────                        ─────────
DB: set name = "A"
                                 DB: set name = "B"      ← the DB ends with "B"
                                 cache: set name = "B"
cache: set name = "A"                                    ← the cache ends with "A" ❌
```

The DB says "B", the cache says "A", and **nothing will fix it until the TTL expires**. The two systems applied the writes in a different order.

With **delete**, order doesn't matter: deleting twice is the same as deleting once. Deletion is **idempotent**. The next reader loads whatever the database has.

🗣️ "On writes I **delete** the key instead of updating it. Deletes are idempotent and order-independent, so concurrent writers can't leave the cache with an older value. The cost is one extra miss, which is nothing."

**When updating is OK**: when there's a single writer per key, or when you write a value with a **version** and the cache only accepts newer versions (see section 6).

---

## 5. Why the database first?

What if we delete the cache first, then update the DB?

```text
Writer                              Reader
──────                              ──────
cache: delete user:42
                                    cache: miss
                                    DB: read → old value (the write hasn't happened yet)
                                    cache: set user:42 = old value  ❌
DB: update → new value
```

The reader slipped in between and **put the old value back**. Now it stays stale until the TTL.

**DB first, then delete** shrinks that window dramatically. But it doesn't close it completely...

---

## 6. The remaining race: the stale set

Even with "DB first, then delete", there's one rare interleaving left:

```text
Reader                                  Writer
──────                                  ──────
cache: miss
DB: read → old value
   (reader is slow: a GC pause, a slow network)
                                        DB: update → new value
                                        cache: delete user:42   (nothing to delete)
cache: set user:42 = old value  ❌
```

The reader read **before** the write, but wrote to the cache **after** the delete. It's rare, because it needs the read to be slower than an entire write, but at high traffic, rare things happen every day.

Ways to deal with it, from simplest to strongest:

### - A. Accept it, and rely on the TTL

For most data, "stale for at most 5 minutes, once in a blue moon" is fine. **This is the most common answer, and it's a legitimate one.** Say it explicitly.

### - B. Delayed double delete

Delete, then delete **again** after a short delay (say 1 second), which catches a stale set that landed in between.

```js
await db.users.update(userId, changes);
await cache.del(key);
setTimeout(() => cache.del(key), 1000); // or a delayed job, more reliable
```

Cheap and effective, but it's a heuristic: it assumes slow readers finish within the delay.

### - C. Versioned values

Store a version with the cached value (the row's `version` or `updated_at`), and only write to the cache if the new version is **newer** than what's there. This needs an atomic compare-and-set, for example a small Lua script in Redis.

### - D. Leases

When a reader misses, the cache gives it a **lease token**. If the key is deleted (invalidated) before the reader comes back, the token becomes invalid, and the reader's `set` is **rejected**. Facebook described this in their "Scaling Memcache at Facebook" paper. It solves stale sets **and** stampedes at the same time, since only the lease holder loads the value.

🗣️ "Cache-aside with delete-on-write still has a rare **stale set** race: a slow reader can write an old value back after the delete. For most data, the TTL bounds it and that's acceptable. Where it isn't, I'd use **versioned writes** or **leases**, so a cache write based on an older read gets rejected."

---

## 7. The replication lag trap

Your reads go to a **read replica**. Now:

```text
1. Writer updates the primary, then deletes the cache key
2. A reader misses, and reads from a replica that hasn't received the update yet
3. The reader caches the OLD value  ❌   (and it stays there until the TTL)
```

The invalidation was perfect, and you still cached stale data, because **the source you reloaded from was itself stale**.

Fixes:

- **Read from the primary when repopulating** a key that was recently invalidated
- **Delayed double delete**, with a delay longer than the typical replication lag
- Invalidate from the **replication stream** itself (next section), so the delete happens after the change is visible

🗣️ "If cache misses are served from read replicas, invalidation alone isn't enough: a miss can reload a stale value from a lagging replica. I'd either reload from the primary after a recent write, or drive invalidation from the change stream."

---

## 8. The dual-write problem: what if we crash in between?

```js
await db.users.update(userId, changes); // ✅ committed
// 💥 the process crashes, or the network to the cache fails
await cache.del(`user:${userId}`);      // never happens
```

The database and the cache are **two systems**, and you can't update both atomically. This is the **dual-write problem**. Options:

- **Retry the delete** (with a queue), and rely on the TTL as the last line of defense
- **Transactional outbox**: write an "invalidate user:42" event into an outbox table **in the same DB transaction**. A relay processes it and deletes the key, with retries. See [Transactional Outbox](../../tech/devops/kafka/transactional-outbox.md).
- **Change Data Capture (CDC)**: a tool like **Debezium** tails the database's write-ahead log (the WAL in Postgres, the binlog in MySQL) and publishes every committed change. An invalidator service consumes the stream and deletes the matching keys.

```text
App ──► DB ──► WAL ──► Debezium ──► Kafka ──► Cache Invalidator ──► cache.del(...)
```

With CDC, **every committed change is guaranteed to produce an invalidation**, even if the app crashed, and even if someone updated the database by hand with a SQL script. And since the change comes from the log, it's applied **after** the commit.

🗣️ "Updating the database and deleting the cache is a **dual write**, so a crash in between leaves stale data. For data where that matters, I'd drive invalidation from **change data capture**: every committed change in the WAL produces an invalidation event, no matter which service or script made the change."

---

## 9. Invalidating many keys at once

Deleting `user:42` is easy. But what about:

- `products:category:shoes:page:1`, `page:2`, ... `page:37`
- `search:q=red+shoes&sort=price`
- Every cached response that includes product 42?

You can't easily know every key that contains a changed item. Strategies:

### - A. Cache IDs and objects separately

Instead of caching the full list, cache **the list of IDs** and **each object** separately:

```text
products:category:shoes:page:1  → [17, 42, 93, ...]        (short TTL)
product:42                      → { id: 42, name, price }  (invalidated on write)
```

When product 42 changes, you delete **one key**, and every list that includes it shows the new price on the next read. The lists themselves only need to change when membership changes, and a short TTL covers that.

🗣️ "I'd cache **lists of IDs** separately from the **objects**, and hydrate with a multi-get. An update to one product then invalidates exactly one key, not every page that shows it."

### - B. Namespace versioning (generation keys)

Put a **version number** in the key prefix, and store the current version in its own key:

```text
products:version            → 7
products:v7:category:shoes:page:1
products:v7:search:red-shoes
```

To invalidate **everything** under `products`, just `INCR products:version`. All new reads use `v8` and miss. The old `v7` keys are never read again, and expire through their TTL (or get evicted).

- ✅ Invalidates millions of keys in one O(1) operation
- ❌ Coarse: one product change invalidates every product key

### - C. Tags

Track which keys belong to which **tag** (for example, a Redis set `tag:product:42` containing every key that included product 42). On change, delete every key in the set. CDNs offer the same idea as **surrogate keys** or **cache tags** (Fastly, Cloudflare): purge everything tagged `product-42` in one call.

### - D. Never do this: `KEYS products:*`

Scanning the keyspace to find keys by pattern is O(N) over **all keys**. `KEYS` blocks Redis while it runs. `SCAN` doesn't block, but it's still a full scan. Fine for a one-off script, never in a request path.

---

## 10. Invalidating local (in-process) caches

If each of your 20 API servers keeps a small in-memory cache, deleting a key in one server leaves 19 stale copies.

Options:

- **Short TTLs** for local caches (5-30 seconds), and accept the staleness. The simplest and most common.
- **Broadcast invalidations** over pub/sub: on write, publish `invalidate user:42`, and every instance deletes its local copy.
- **Redis client-side caching** (Redis 6+): with `CLIENT TRACKING`, the Redis server remembers which keys each client has read, and **pushes an invalidation message** when one of them changes.

More in [Distributed Caching](./distributed-caching.md).

---

## 11. Cache key design

A lot of invalidation pain is really **key design** pain.

```text
{service}:{entity}:{id}[:{variant}]

user-svc:user:42
user-svc:user:42:profile-card
catalog:product:42:he-IL           ← locale is part of the key
catalog:v7:search:3f2a9c...        ← long query params hashed
tenant:acme:invoice:1001           ← tenant ID always in the key
```

Rules:

- **Everything that changes the result must be in the key**: locale, currency, tenant, user role, API version, feature flag variant. Forgetting one means serving one user's data to another. Forgetting the tenant ID is a **data leak**, not just a bug.
- **Namespace** keys by service and entity, so you can find, measure and invalidate them.
- **Hash long inputs** (search queries with many filters) to keep keys short.
- **Version the format**: if you change the shape of the cached object, change the key (`user:v2:42`). Otherwise, new code deploys and reads the old shape from the cache.
- **Never put secrets** (tokens, passwords) in keys. Keys show up in logs and monitoring.

🗣️ "Every input that affects the response must be part of the cache key. Especially the **tenant ID**: missing it turns a caching bug into a **data leak** across customers."

---

## 12. What consistency can you actually promise?

Be precise about this in an interview:

| Guarantee                             | How you get it                                                                                                      |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Eventual, bounded by the TTL**      | TTL only. "At most 5 minutes stale."                                                                                |
| **Usually fresh, bounded by the TTL** | Delete on write + TTL. The standard setup.                                                                          |
| **Read-your-writes**                  | After a user writes, serve **that user's** reads from the source (or from a write-through cache) for a few seconds. |
| **Strong consistency**                | Don't cache that read. Or use write-through with versioned compare-and-set and accept the complexity.               |

🗣️ "A cache in front of a database gives you **eventual consistency**. I can make it fresh in practice with delete-on-write, and **bound** the worst case with the TTL. Where I need strong consistency, like stock at checkout, I bypass the cache for that read."

---

## 13. Serving stale on purpose

Sometimes stale is **better** than slow or broken:

- **Stale-while-revalidate**: when an entry has expired, return the stale value **immediately**, and refresh it in the background. The user gets a fast response, the next user gets a fresh one. The same idea exists in HTTP (`stale-while-revalidate`) and in frontend libraries like SWR and React Query.
- **Stale-if-error** (serve stale on failure): if the database is down, return the last known value instead of an error. Keep a copy beyond the normal TTL (a "soft" TTL for freshness, a longer "hard" TTL for emergencies).

🗣️ "I'd use a **soft TTL and a hard TTL**. After the soft TTL we refresh in the background but still serve the cached value. If the database is down, we keep serving it until the hard TTL. That's **graceful degradation**: slightly stale beats an error page."

---

## Minimal mental model (keep this)

> **Two ways to fix staleness: wait (TTL) or act (invalidate). Use both.** The TTL is the safety net.
>
> On write: **update the DB first, then delete the key**. Delete, don't update: deletes are **idempotent** and order-independent.
>
> Known races: **stale set** (a slow reader writes an old value after the delete), **replication lag** (reloading from a stale replica), and **dual writes** (crashing between the DB and the cache). Fix with TTLs, **delayed double delete**, **versions/leases**, and **CDC**.
>
> For lists: cache **IDs and objects separately**, or bump a **namespace version**.
>
> **Everything that changes the response goes in the key**, especially the tenant ID.
>
> Stale can be a feature: **stale-while-revalidate** and **stale-if-error**.
