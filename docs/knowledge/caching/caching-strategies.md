# Caching Strategies

> **A caching strategy answers 2 questions: who loads data into the cache on a read, and what happens to the cache on a write.**

---

## 1. The map

There are 6 named patterns. They split into **read strategies** and **write strategies**, and in real systems you combine one of each.

| Pattern            | Type  | One line                                                                 |
| ------------------ | ----- | ------------------------------------------------------------------------ |
| **Cache-aside**    | Read  | The **app** checks the cache, and on a miss loads from the DB and fills the cache |
| **Read-through**   | Read  | The **cache itself** loads from the DB on a miss. The app only talks to the cache |
| **Refresh-ahead**  | Read  | Hot entries are reloaded **before** they expire                          |
| **Write-through**  | Write | Write to the cache **and** the DB, synchronously, together               |
| **Write-behind**   | Write | Write to the cache now, flush to the DB **later**, asynchronously        |
| **Write-around**   | Write | Write to the DB only, and **skip the cache** (or just invalidate it)     |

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

```js
async function getUser(userId) {
  const key = `user:${userId}`;

  const cached = await cache.get(key);
  if (cached) return JSON.parse(cached); // hit

  const user = await db.users.findById(userId); // miss
  if (user) await cache.set(key, JSON.stringify(user), 'EX', 300);

  return user;
}

async function updateUser(userId, changes) {
  await db.users.update(userId, changes);
  await cache.del(`user:${userId}`); // invalidate, the next read reloads it
}
```

| ✅ Pros                                                        | ❌ Cons                                                              |
| ------------------------------------------------------------- | ------------------------------------------------------------------- |
| Only data that's actually requested gets cached               | The first request for every key is slow (a miss)                    |
| **Resilient**: if the cache is down, the app falls back to the DB | Cache logic is spread around the application code               |
| Works with any cache and any database                         | Stale data is possible between a DB write and the invalidation     |
| Simple to reason about                                        | Prone to **cache stampede** when a hot key expires                 |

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

| ✅ Pros                                                          | ❌ Cons                                                     |
| --------------------------------------------------------------- | ---------------------------------------------------------- |
| Loading logic in one place, the app code stays clean            | Needs a cache library or provider that supports loaders    |
| The cache can deduplicate concurrent misses (**one load per key**) | Same first-request penalty as cache-aside               |
| Easy to add stampede protection centrally                       | Less control per call site                                 |

🗣️ "Cache-aside and read-through have the same data flow. The difference is **who owns the loading logic**: in cache-aside it's the application, in read-through it's the cache layer. I like wrapping cache-aside in a small read-through helper, so every call site gets the same TTL handling and stampede protection for free."

---

## 4. Write-through

Every write goes to the cache **and** the database, **synchronously**, as part of the same operation. The write is only acknowledged after both succeed.

```text
┌─────┐  write  ┌───────┐  write (synchronously)  ┌──────────┐
│ App │ ──────► │ Cache │ ──────────────────────► │ Database │
└─────┘ ◄────── └───────┘ ◄────────────────────── └──────────┘
          ack (after both)
```

```js
async function updateUser(userId, changes) {
  const user = await db.users.update(userId, changes); // returns the updated row
  await cache.set(`user:${userId}`, JSON.stringify(user), 'EX', 3600);
  return user;
}
```

| ✅ Pros                                               | ❌ Cons                                                                       |
| ---------------------------------------------------- | ---------------------------------------------------------------------------- |
| The cache is (almost) always fresh after a write     | **Slower writes**: every write pays for 2 systems                            |
| Reads right after a write are hits                   | Caches data that may never be read (**cache pollution**)                     |
| Simple read path                                     | Not atomic: if the cache write fails after the DB write, they diverge        |
|                                                      | Concurrent writers can leave the cache with the older value (see [Invalidation](./cache-invalidation.md#4-update-the-cache-or-delete-it)) |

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

| ✅ Pros                                                    | ❌ Cons                                                                    |
| --------------------------------------------------------- | ------------------------------------------------------------------------- |
| **Extremely fast writes** (memory speed)                  | **Data loss**: if the cache dies before flushing, those writes are gone    |
| Absorbs write spikes, protects the database               | The database is behind: other systems reading it see stale data          |
| Many writes to the same key collapse into one             | More moving parts: flush jobs, retries, ordering                         |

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

| ✅ Pros                                                                 | ❌ Cons                                                     |
| ---------------------------------------------------------------------- | ---------------------------------------------------------- |
| No cache pollution: data written but never read never enters the cache | A read right after a write is a miss                       |
| Writes are as fast as the database alone                               | Without invalidation, stale reads until the TTL expires    |

**When to use**: data that's written a lot but rarely read right away. Logs, bulk imports, chat messages that are mostly read once.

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

| ✅ Pros                                                 | ❌ Cons                                                         |
| ------------------------------------------------------ | -------------------------------------------------------------- |
| Hot keys never miss, latency stays flat                | Wasted work if you refresh something nobody reads again        |
| Prevents stampedes on expiry                           | You need to predict what's hot                                 |

🗣️ "For the homepage feed, I'd add **refresh-ahead**: when the entry is close to expiring, a background job rebuilds it while users keep getting the current value. Users never hit a cold miss on the hottest key we have."

---

## 8. Side by side

| Pattern            | Read latency          | Write latency  | Freshness            | Risk                             | Typical use                       |
| ------------------ | --------------------- | -------------- | -------------------- | -------------------------------- | --------------------------------- |
| **Cache-aside**    | Fast on hit, slow on miss | DB only    | Stale until invalidated / TTL | Stampede on hot keys     | The default for read-heavy data   |
| **Read-through**   | Same as cache-aside   | -              | Same as cache-aside  | Depends on the provider          | Same, with cleaner code           |
| **Write-through**  | Fast (warm after writes) | Slower (2 writes) | Fresh after writes | Cache pollution, 2-system failures | Read-after-write data         |
| **Write-behind**   | Fast                  | **Fastest**    | DB lags behind       | **Data loss on crash**           | Counters, analytics               |
| **Write-around**   | Miss after a write    | DB only        | Stale without invalidation | Read-after-write misses    | Write-heavy, rarely re-read data  |
| **Refresh-ahead**  | **Always fast** for hot keys | -       | Fresh for hot keys   | Wasted refreshes                 | Homepages, top-N lists            |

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
