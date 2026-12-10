# Caching Strategies

**A caching strategy answers 2 questions:**

1. **Who loads** data into the cache **on a read**?
2. **What happens** to the cache **on a write**?

---

## 1. The strategies in one line

There are 6 named patterns, and they're all **server-side** strategies: they describe how a backend cache (like Redis) sits in front of a database. They split into **3 read strategies** and **3 write strategies**, and in real systems you combine one of each.

| Pattern           | Type  | One line                                                                          |
| ----------------- | ----- | --------------------------------------------------------------------------------- |
| **Cache-aside**   | Read  | The **app** checks the cache, and on a miss loads from the DB and fills the cache |
| **Read-through**  | Read  | The **cache itself** loads from the DB on a miss. The app only talks to the cache |
| **Refresh-ahead** | Read  | Hot entries are reloaded **before** they expire                                   |
| **Write-through** | Write | Write to the cache **and** the DB, synchronously, together                        |
| **Write-behind**  | Write | Write to the cache now, flush to the DB **later**, asynchronously                 |
| **Write-around**  | Write | Write to the DB only, and **skip the cache** (or just invalidate it)              |

The most common combination in the real world, by far: **cache-aside for reads + write-around with invalidation for writes**.

---

## 2. Cache-aside (lazy loading)

**The application is in charge**. The cache is a dumb key-value store sitting **aside**, and the app decides when to read from it and when to fill it.

```text
         ┌──────── 1. get(key) ────────►┌───────┐
         │◄─────── 2. hit? return ──────│ Cache │
┌─────┐  │                              └───────┘
│ App │──┤                                  ▲
└─────┘  │ 3. miss → query                  │ 5. set(key, value, ttl)
         └──────────────►┌──────────┐       │
                         │ Database │───────┘ 4. result (back to the app, which writes it)
                         └──────────┘
```

| ✅ Pros                                            | ❌ Cons                                                    |
| -------------------------------------------------- | ---------------------------------------------------------- |
| Simple to reason about                             | The first request for every key is slow (a miss)           |
| Works with any cache and any database              | Stale data is possible between a DB write and invalidation |
| Only data that's actually requested gets cached    | Prone to **cache stampede** when a hot key expires         |
| If the cache is down, the app falls back to the DB | Cache logic is spread around the application code          |

🗣️ "I'd use **cache-aside**: the service checks Redis first, and on a miss loads from Postgres and populates the cache with a TTL. On writes, I update the database and **delete** the key, so the next read reloads a fresh value. If Redis goes down, we fall back to the database, slower but still working."

**When to use**: the default for read-heavy data. User profiles, product pages, configuration, anything with a clear key.

---

## 3. Read-through

Same flow as cache-aside, but **the loading logic lives inside the cache layer**, not in the app. The app just calls `cache.get(key)`, and the cache knows how to load a missing key (you give it a **loader** function once).

```text
┌─────┐  get(key)  ┌───────────────────┐  miss → load(key)  ┌──────────┐
│ App │ ─────────► │ Cache (+ loader)  │ ─────────────────► │ Database │
└─────┘ ◄───────── └───────────────────┘ ◄───────────────── └──────────┘
          value
```

```js
const users = new LoadingCache({
  ttl: 300_000,
  load: (userId) => db.users.findById(userId), // the cache calls this on a miss
});

const user = await users.get(42); // the app never talks to the DB directly
```

Real examples:

- **Caffeine** (Java) and Guava's `LoadingCache`
- **DataLoader** (Node / GraphQL) is a per-request read-through cache with batching
- **Amazon DAX**, a read-through / write-through cache in front of DynamoDB
- A shared helper in your codebase like `cached(key, ttl, loader)` is effectively read-through

| ✅ Pros                                                                                                   | ❌ Cons                                                 |
| --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| Loading logic in one place, the app code stays clean                                                      | Needs a cache library or provider that supports loaders |
| [Stampede protection](./cache-failure-modes.md#2-cache-stampede-thundering-herd--dogpile) is written once | Same first-request penalty as cache-aside               |
| Metric gathering logic written once                                                                       | Less control per call site                              |

🗣️ "Cache-aside and read-through have the same data flow. The difference is **who owns the loading logic**: in cache-aside it's the application, in read-through it's the cache layer. **What I like to do, is wrap `cache-aside` in a small `read-through` helper**, so every call site gets the same TTL handling and stampede protection for free."

---

## 4. Write-through

Every write goes both to the cache **AND** the database, **synchronously**. The DB being the first in line.

Then, there are 3 possible cases:

1. If the DB write fails, the whole write fails.
2. If both DB write & cache write succeed - Best case scenario.
3. If only DB write succeeds, and cache write fails, bummer, but still success.

It comes in 2 flavors, depending on **who** does the second write.

### - A. The cache layer writes to the database (the textbook version)

The app only talks to the cache. The cache layer writes to the database, and stores the value **only if the database write succeeded**. It's the twin brother of `read-through`, only for write.

```text
┌─────┐  1. write                       2. write to DB
│ App │ ─────────► ┌─────────────────┐ ───────────────► ┌──────────┐
└─────┘            │   Cache layer   │                  │ Database │
   ▲     4. ack    └─────────────────┘ ◄─────────────── └──────────┘
   └───────────────┘                    3. DB OK → store in memory
```

### - B. The app writes to both (what you'll usually write yourself)

The application does both writes: **database first, then cache**.

```text
          1. write       ┌──────────┐
┌───────┐ ─────────────► │ Database │
│       │ ◄───────────── └──────────┘
│  App  │
│       │ 2. DB OK → write ┌───────┐
└───────┘ ───────────────► │ Cache │
            the new value  └───────┘
```

```js
async function updateUser(userId, changes) {
  const user = await db.users.update(userId, changes); // 1. source of truth first
  await cache.set(`user:${userId}`, JSON.stringify(user), 'EX', 3600); // 2. then the copy
  return user;
}
```

### Why the database always commits first

Look at what happens when the **second** write fails, in each order:

| Order                       | Second write fails                              | Result                                                                                                                       |
| --------------------------- | ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **DB first, then cache** ✅ | The cache write fails                           | The cache has the **old** value (or nothing). Stale until the TTL, or fixed by a delete. Annoying, but safe.                 |
| **Cache first, then DB** ❌ | The DB write fails (constraint, timeout, crash) | The cache has a value that **was never saved**. Users see data that doesn't exist, and it disappears when the entry expires. |

**Stale data is a bug you can bound with a TTL. However, Phantom data that never existed is much worse.** So the database, the source of truth, commits first, whether you write the code yourself or a cache provider does it for you.

🗣️ "In write-through, the database is still the source of truth, so it commits first. If the cache write fails afterwards, the worst case is a stale entry that the TTL cleans up. Writing the cache first could expose data that never got committed."

### What if the DB write succeeds, but the cache write fails?

**You don't roll back the database.** The DB commit **is** the write. The cache is only a copy, and a failed copy doesn't mean a failed write. Rolling back is the wrong move for 3 reasons:

1. **It's often impossible**: once committed, other requests, replicas, and CDC consumers may have already seen the new value. "Rolling back" really means a second, compensating write, and that one can fail too.
2. **It makes the cache a hard dependency**: a 2-second Redis blip would make **every write in the system fail**. A cache is supposed to be optional, so losing it should make you slower, not broken.
3. **It doesn't fix anything**: the goal is for the cache to match the database, and you can get there without undoing a perfectly good write.

The TTL is the last line of defense: if every retry fails, the stale entry still expires on its own.

🗣️ "If the database commits but the cache write fails, I don't roll back. The write really happened, and the cache is just a copy. I fall back to deleting the key so the next read reloads it, retry the delete if Redis is down, and keep a TTL as the safety net. Rolling back would turn every cache hiccup into a failed write."

| ✅ Pros                                          | ❌ Cons                                                                                                                                       |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| The cache is (almost) always fresh after a write | **Slower writes**: every write pays for 2 systems                                                                                             |
| Reads right after a write are hits               | Caches data that may never be read (**cache pollution**)                                                                                      |
| Simple read path                                 | Not atomic: if the cache write fails after the DB write, they diverge (see [above](#what-if-the-db-write-succeeds-but-the-cache-write-fails)) |
|                                                  | Concurrent writers can leave the cache with the older value (see [Invalidation](./cache-invalidation.md#4-update-the-cache-or-delete-it))     |

🗣️ "Write-through keeps the cache warm for data that's read right after it's written, like a user's own profile after they edit it. The price is higher write latency, and I'd still keep a TTL as a safety net in case the two ever diverge."

**When to use**: data that's read soon after being written, and where read freshness matters more than write speed.

---

## 5. Write-behind (write-back)

Write to the cache **only**, acknowledge immediately, and flush to the database **later**, asynchronously, often in batches.

```text
┌─────┐  write  ┌───────┐        later, in batches        ┌──────────┐
│ App │ ──────► │ Cache │ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ► │ Database │
└─────┘ ◄────── └───────┘                                 └──────────┘
        ack (immediately)
```

Example: view counters. A viral video gets 10,000 views per second.

```js
// on every view: a super cheap in-memory increment
await cache.incr(`views:${videoId}`);

// every 10 seconds, a background job flushes the counters to the database
async function flushViews() {
  for (const videoId of await getDirtyVideoIds()) {
    const count = await cache.getdel(`views:${videoId}`); // read and reset atomically
    if (count) await db.query('UPDATE videos SET views = views + $1 WHERE id = $2', [count, videoId]);
  }
}
```

10,000 updates per second to one row became **one update every 10 seconds**. That's called **write coalescing**.

The database ends up doing far less work, in 2 different ways:

- **Coalescing** (same key): 100,000 increments to one counter become a single `UPDATE`. Fewer writes in total.
- **Batching** (different keys): the dirty keys that are left can be flushed together, in one multi-row statement or one transaction, instead of one round trip and one commit each. Fewer round trips, fewer transactions, fewer disk flushes.

| ✅ Pros                                                                    | ❌ Cons                                                                 |
| -------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Extremely fast writes** (memory speed)                                   | **Data loss**: if the cache dies before flushing, those writes are gone |
| **Much less database workload**: writes are coalesced per key, and batched | **The database lags behind**: other systems reading it see stale data   |
| **Absorbs write spikes**: the DB sees a steady flush rate, not the peak    | **More moving parts**: flush jobs, retries, ordering                    |

🗣️ "For counters like views and likes I'd use **write-behind**: increment in Redis and flush to the database every few seconds. It coalesces thousands of writes into one, and losing a few seconds of view counts on a crash is an acceptable trade-off. I would **never** use it for orders or payments."

**When to use**: high-volume writes where losing a little data is acceptable. Counters, analytics, "last seen" timestamps, rate data.

---

## 6. Write-around

Writes go **straight to the database**, bypassing the cache. The cache is only filled on reads (usually by cache-aside).

```text
writes:  App ──────────────────────────► Database        (cache untouched, or the key deleted)
reads:   App ──► Cache ── miss ──► Database ──► fill cache
```

There are two flavors:

1. **Pure write-around**: don't touch the cache at all, and rely on the TTL. Simple, but readers see stale data until the entry expires.
2. **Write-around + invalidate**: write to the DB, then **delete** the cache key. This is what most people mean by "cache-aside" in practice, and it's the code from section 2.

| ✅ Pros                                                | ❌ Cons                                                        |
| ------------------------------------------------------ | -------------------------------------------------------------- |
| **No cache pollution**: never read? never enters cache | **100% miss**: A read right after a write is a miss            |
| Writes are as fast as the database alone               | **Shows stale**: Without invalidation, stale until TTL expires |

**When to use**: data that's written a lot but rarely read right away. Logs, bulk imports, chat messages. All three examples rely on one idea. **Write-around fits when putting freshly written data into the cache would be wasteful**, because most of it won't be read soon, or won't be read by key at all. Cache memory is limited. Every entry you add pushes something else out. If you write data nobody reads, you pay for a cache write and you evict hot data that was serving real reads. That's cache pollution. Write-around avoids it: write only to the database, and let cache-aside cache the few items that actually get read.

1. Example 1: Logs
   - Written constantly: every request, every event, maybe thousands of lines per second.
   - Almost never read. Most log lines are never looked at by anyone.
   - When they are read, it isn't by key. You don't ask for "log line 8,213,442". You search: "all errors for user 42 between 10:00 and 10:05". That's a search or range query that runs in a log tool (Elasticsearch, Loki, ClickHouse), not a key lookup a cache can answer.

   Caching each log line on write would fill memory with entries that are never looked up, and push out your real hot data (user profiles, products) in the process.

2. Example 2: Bulk imports
   Let's say you chose **write-through** instead of **write-around** for Bulk imports. What would happen?
   Consider a case where you import 5 million products from a supplier's CSV, or migrate a table.
   - If you also wrote all 5 million into the cache, they'd push out a few thousand products people are browsing right now.
   - As a direct result, **the hit ratio would collapse. Real traffic would start missing and hitting the database, at exactly the moment it's already busy with the import**.
   - Meanwhile, none of those 5 million products will be viewed any time soon.

🗣️ "For bulk imports I'd use **write-around**: we write millions of rows, but only a small part will ever be read, so there's no point in pushing them all into the cache."

---

## 7. Refresh-ahead

For hot keys, **reload the value before it expires**, in the background. Users never see the miss.

```text
TTL = 60s, refresh threshold = 80%

0s ─────────────────────── 48s ──────────── 60s
 stored                     │                expires
                            └── a read here triggers a background reload,
                                and the current value is returned immediately
```

Ways to do it:

- **On read**: if the entry is past 80% of its TTL, return it and trigger an async reload (Caffeine's `refreshAfterWrite` does exactly this).
- **On a schedule**: a job reloads a known list of hot keys every N seconds (the homepage, top 100 products).
- **Probabilistic early expiration**: each read has a small, growing chance to refresh the value as expiry gets closer. See [Failure Modes](./cache-failure-modes.md#2-cache-stampede-thundering-herd--dogpile).

| ✅ Pros                                 | ❌ Cons                                                 |
| --------------------------------------- | ------------------------------------------------------- |
| Hot keys never miss, latency stays flat | Wasted work if you refresh something nobody reads again |
| Prevents stampedes on expiry            | You need to predict what's hot                          |

🗣️ "For the homepage feed, I'd add **refresh-ahead**: when the entry is close to expiring, a background job rebuilds it while users keep getting the current value. Users never hit a cold miss on the hottest key we have."

---

## 8. Side by side

| Pattern           | Read latency                 | Write latency     | Freshness                     | Risk                               | Typical use                      |
| ----------------- | ---------------------------- | ----------------- | ----------------------------- | ---------------------------------- | -------------------------------- |
| **Cache-aside**   | Fast on hit, slow on miss    | DB only           | Stale until invalidated / TTL | Stampede on hot keys               | The default for read-heavy data  |
| **Read-through**  | Same as cache-aside          | -                 | Same as cache-aside           | Depends on the provider            | Same, with cleaner code          |
| **Write-through** | Fast (warm after writes)     | Slower (2 writes) | Fresh after writes            | Cache pollution, 2-system failures | Read-after-write data            |
| **Write-behind**  | Fast                         | **Fastest**       | DB lags behind                | **Data loss on crash**             | Counters, analytics              |
| **Write-around**  | Miss after a write           | DB only           | Stale without invalidation    | Read-after-write misses            | Write-heavy, rarely re-read data |
| **Refresh-ahead** | **Always fast** for hot keys | -                 | Fresh for hot keys            | Wasted refreshes                   | Homepages, top-N lists           |

---

## 9. Choosing, in one breath

- 👉 **Read-heavy, has a clear key** → **cache-aside** (+ delete on write)
- 👉 **Read right after write, must look fresh** → **write-through**
- 👉 **Massive writes, can lose a little** → **write-behind**
- 👉 **Written a lot, rarely read** → **write-around**
- 👉 **A few super-hot keys** → add **refresh-ahead** on top

---

## Minimal mental model (keep this)

> **Read strategies** decide who fills the cache: the **app** (cache-aside), the **cache** (read-through), or a **background refresh** (refresh-ahead).
>
> **Write strategies** decide what happens on a write: update both now (**write-through**), update the cache now and the DB later (**write-behind**), or skip the cache (**write-around**).
>
> The real-world default is **cache-aside + delete on write + a TTL as a safety net**.
>
> Write-behind is the fastest and the only one that can **lose data**. Use it for counters, never for money.
