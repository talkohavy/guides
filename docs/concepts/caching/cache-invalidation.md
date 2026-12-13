# Invalidation & Consistency

> **The moment you cache something, you have two copies. Invalidation is the art of keeping the copy from lying for too long.**

---

## 1. The problem

Why do we **need Invalidation**? Because **we want consistency**.

**The problem: We get stale data after an update.**

There are only 2 ways to make the cache stop "lying":

1. **Wait**: the entry **expires** (TTL)
2. **Act**: when the resource changes, do **invalidation** on the entry (delete or update it)

Real systems do **both**. Invalidation gives us freshness, and the TTL **bounds the damage** that can be caused up to a mere few minutes. The TTL is our **safety net** for whatever the invalidation misses.

:::info
Full scenario depiction:

1. At 12:00, user 42 fills cache ("Tal").
2. At 12:01, user 42 is being updated ("Tal K.").
3. At 12:02, user 42 is stale ("Tal").
   :::

---

## 2. TTL: invalidation by waiting

### Choosing a TTL

So how do we choose a TTL value? **TTL answers the question: "how stale is this data allowed to be?"** It's a product question, not a technical one. But there's what's called a "reasonable TTL" for every data type. For example, stock prices won't get a TTL of 1 year, and a book in a book store won't get a 5 seconds TTL.

:::info
Here are some good TTL value ranges:

| Data                                   | Reasonable TTL | Why                                            |
| -------------------------------------- | -------------- | ---------------------------------------------- |
| Exchange rates, stock prices (display) | 5-30 seconds   | Changes constantly, small staleness is fine    |
| Product details, user profile          | 5-60 minutes   | Changes rarely, invalidated on write anyway    |
| Config, feature flags                  | 30-60 seconds  | Must propagate quickly, but is read everywhere |
| Static content with versioned URLs     | 1 year         | The content at that URL never changes          |
| "Not found" results (negative cache)   | 30-60 seconds  | Short, so a newly created item appears quickly |

:::

### TTL jitter

TTL jitter is a nice solution for a problems mostly seen at server start up. Say you cache 100,000 keys at startup, all with the same TTL. **They would all expire at the same second**, and 100,000 misses hit the database together. That's called a **cache avalanche** (see [Failure Modes](./cache-failure-modes.md)).

The fix: add randomness.

```js
const ttl = 3600 + Math.floor(Math.random() * 300); // 60 to 65 minutes
await cache.set(key, value, 'EX', ttl);
```

### Pure TTL is a valid strategy

For some data, explicit invalidation isn't worth the complexity. "The leaderboard refreshes every 30 seconds" is a perfectly good product decision, and the code becomes trivial.

---

## 3. Invalidation on write

**When the resource changes**, delete the cached copy, so the next read reloads it.

And here we have very 2 critical design decisions we have to make:

1. The two operations run sequentially, not in parallel.
2. The DB write is executed first, cache is second.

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
5. Could a perfectly executed flow still fail to create a bug?

---

### - Answer for 1: Update the cache, or delete it?

**Delete. Almost always.**

The cost of delete is one extra miss. **Updating the cache on write may look smarter, because it prevents the next miss. But there is a real problem with it**. When you have 2 concurrent writers, the cache can end up with the **older** value:

1. Writer A says: DB, set name = "A"
2. Then, writer B says: DB, set name = "B" (**DB ends up with "B" being committed**)
3. DB "B" write could be faster than DB "A" write, and so next thing might be...
4. Writer B says: cache, set name = "B"
5. and then finally, Writer A says: cache, set name = "B" (**cache ends up with "A" ❌**)

The DB says "B", the cache says "A", and **nothing will fix it until the TTL expires**. The two systems applied the writes in a different order. With **delete**, order doesn't matter: deleting twice is the same as deleting once. Deletion is **idempotent**. The next reader loads whatever the database has.

**A second, smaller reason is _cache pollution_**. Updating puts a value in the cache on every write, whether anyone reads it or not. A key that's written 10 times between reads pays for 9 useless sets, and a key that's written but never read takes memory away from hot data. With delete, the cache is only filled on reads, so it holds only what's actually being read. This is an efficiency argument, not a correctness one, and it doesn't apply when keys are read right after they're written (that's when [write-through](./caching-strategies.md#4-write-through) makes sense).

**When updating is OK**: when there's a single writer per key, or when you write a value with a **version** and the cache only accepts newer versions.

---

### - Answer for 2: Why the database first?

Let's try a reverse order: we **delete the cache first**, then update the DB.

1. Writer says: cache, delete user:42
2. A Reader comes along, sees cache miss, performs DB read, stores old value ❌ (write hasn't happened yet)
3. Writer says: DB, update → new value

The reader slipped in between and **put the old value back**. Now it stays stale until the TTL.

**DB first, then delete** shrinks that window dramatically. But it doesn't close it completely...

(that very rare case is explained in the next section)

---

### - Answer for 3: Can a reader still put a stale value back in cache?

Even with "DB first, then delete", there's still one very rare race condition that might happen and break it. It's famously called a **stale set race**.

When a reader and a writer run at the same time:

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

The reader read **before** the write, but wrote to the cache **after** the delete. **It's rare because it needs the read to be slower than an entire write**, but at high traffic, rare things happen every day.

Ways to deal with it, from simplest to strongest:

#### - A. Accept it, and rely on the TTL

For most data, "stale for at most 5 minutes, once in a blue moon" is fine. **This is the most common answer, and it's a legitimate one.** Say it explicitly.

#### - B. Delayed double delete

Delete, then delete **again** after a short delay (say 1 second), which catches a stale set that landed in between.

```js
await db.users.update(userId, changes);
await cache.del(key);
setTimeout(() => cache.del(key), 1000); // or a delayed job, more reliable
```

Cheap and effective, but it's a heuristic: it assumes slow readers finish within the delay.

🗣️ "Cache-aside with delete-on-write still has a rare **stale set** race: a slow reader can write an old value back after the delete. For most data, the TTL bounds it and that's acceptable. Where it isn't, I'd use **versioned writes** or **leases**, so a cache write based on an older read gets rejected."

---

### - Answer for 4: What if the app **crashes between** line 1 and line 2?

What if we crash in between?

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

### - Answer for 5: Could a perfect flow still fail?

Yes, with a DB **replication lag**.

Assume your reads go to a **read replica**. Now:

```text
1. Writer updates the primary, then deletes the cache key
2. A reader misses, and reads from a replica that hasn't received the update yet
3. The reader caches the OLD value  ❌   (and it stays there until the TTL)
```

**The invalidation was perfect!** and you **still cached stale data**, because **the source you loaded from was itself stale**.

Fixes:

- **Read from the primary when repopulating** a key that was recently invalidated
- **Delayed double delete**, with a delay longer than the typical replication lag
- Invalidate from the **replication stream** itself (next section), so the delete happens after the change is visible

🗣️ "If cache misses are served from read replicas, **invalidation alone isn't enough**: a miss can reload a stale value from a lagging replica. I'd either reload from the primary after a recent write, or drive invalidation from the change stream."

---

## 4. Invalidating local (in-process) caches

If each of your 20 API servers keeps a small in-memory cache, deleting a key in one server leaves 19 stale copies.

Options:

- **Short TTLs** for local caches (5-30 seconds), and accept the staleness. The simplest and most common.
- **Broadcast invalidations** over pub/sub: on write, publish `invalidate user:42`, and every instance deletes its local copy.
- **Redis client-side caching** (Redis 6+): with `CLIENT TRACKING`, the Redis server remembers which keys each client has read, and **pushes an invalidation message** when one of them changes.

More in [Distributed Caching](./distributed-caching.md).

---

## 5. What consistency can you actually promise?

Be precise about this in an interview:

| Guarantee                                       | How you get it                                                                                                      |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Eventual consistency (upper bounded by TTL)** | TTL only. "At most 5 minutes stale."                                                                                |
| **Usually fresh (upper bounded by TTL)**        | Delete on write + TTL. The standard setup.                                                                          |
| **Read-your-writes**                            | After a user writes, serve **that user's** reads from the source (or from a write-through cache) for a few seconds. |
| **Strong consistency**                          | Don't cache that read. Or use write-through with versioned compare-and-set and accept the complexity.               |

🗣️ "A cache in front of a database gives you **eventual consistency**. I can make it fresh in practice with delete-on-write, and **bound** the worst case with the TTL. Where I need strong consistency, like stock at checkout, I bypass the cache for that read."

---

## 6. Soft TTL and Hard TTL

Sometimes, serving stale is **better** than slow or broken:

Cases for that are:

1. When a **key expired**.
2. When **service is down**.

**Terms:**

Soft TTL & Hard TTL are numbers that creates gap windows:

- **between 0 and Soft TTL**: The cache entry is **considered fresh**, serve it.
- **between Soft TTL and Hard TTL**: The cache entry is **considered stale**, serve it, but revalidate in BG.
- **Hard TTL and onwards**: Don't serve it. The cache entry is no longer usable.

**Concepts:**

With Soft TTL & Hard TTL in our toolset, we got concepts like: **Stale-while-revalidate** & **Stale-if-error**.

- **Stale-while-revalidate**: when an entry has expired, return the stale value **immediately**, and refresh it in the background. The user gets a fast response, the next user gets a fresh one.
- **Stale-if-error**: if the service is down, return the last known value instead of an error. Keep a copy beyond the normal TTL (a "soft" TTL for freshness, a longer "hard" TTL for emergencies).

🗣️ "I'd use a **soft TTL and a hard TTL**. After the soft TTL we refresh in the background but still serve the cached value. If the database is down, we keep serving it until the hard TTL. That's **graceful degradation**: slightly stale beats an error page."
