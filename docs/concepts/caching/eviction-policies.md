# Eviction Policies

> **Memory is finite. When the cache is full, the eviction policy decides who gets kicked out.**

---

## 1. Expiration vs eviction

🗣️ "**Expiration** is about **time**. **Eviction** is about **space**. TTL bounds **staleness**, eviction bounds **memory**. I set TTLs based on how stale the data is allowed to be, and size the cache so evictions stay low."

### How expiration actually happens

**Caches don't run a timer per key**. Redis, for example, combines two approaches:

- **Lazy (passive) expiration**: when you read a key, check if it's expired. If yes, delete it and return a miss.
- **Active expiration**: a background task samples a few keys with a TTL every so often, and deletes the expired ones. This cleans up keys nobody reads anymore.

---

## 2. The policies

### - A. LRU: Least Recently Used

Evict the entry that **hasn't been accessed for the longest time**.

**How it's built**: a hash map (for O(1) lookup) + a doubly linked list (for O(1) "move to front" and "remove from back"). This is a classic coding interview question too.

- ✅ Great default: what you used recently, you'll probably use again (temporal locality)
- ❌ **Scan pollution**: a one-time job that reads 1 million keys (a report, a backup, a crawler) pushes out all your genuinely hot data, and fills the cache with keys nobody will read again

### - B. LFU: Least Frequently Used

Evict the entry with the **fewest accesses**.

- ✅ Resists scans: a key read once doesn't push out a key read 10,000 times
- ✅ Great for stable popularity (a product catalog where the bestsellers stay bestsellers)
- ❌ **Old popularity sticks around**: yesterday's viral post has a huge count and stays in the cache forever, even though nobody reads it today. Real implementations fix this with **decay**: counts shrink over time.
- ❌ New keys start with a count of 1, so they're the first to be evicted, even if they're about to become hot

### - C. FIFO: First In, First Out

Evict the **oldest inserted** entry, regardless of how often it's used.

- ✅ Dead simple, very cheap
- ❌ Evicts your hottest key just because it was inserted early

### - D. Random

Evict a random entry.

- ✅ Zero bookkeeping, surprisingly decent when access is fairly uniform
- ❌ Can evict anything, including the hottest key

### - E. TTL-based (volatile-ttl)

Among keys that have a TTL, evict the one **closest to expiring**. It was going to disappear soon anyway.

### - F. Modern hybrids: ARC, 2Q, W-TinyLFU

Production grade caches often **combine recency and frequency** to get the best of both:

- **Segmented LRU (SLRU)**: the cache is split into a "probation" area and a "protected" area. A key has to be read **twice** to get into the protected area, so a one-time scan can't push out your hot data. Explained step by step below. (**2Q** is a close cousin built on the same idea, and Memcached uses a segmented LRU too.)
- **Adaptive Replacement Cache (ARC)**: balances a recency list and a frequency list, and adapts the split to the workload.
- **W-TinyLFU**: a small LRU "window" for newcomers, then a frequency check with a compact counting sketch to decide if a newcomer deserves to replace an existing entry. Used by **Caffeine** (Java), and known for excellent hit ratios. Explained step by step below.

#### Segmented LRU, step by step

Plain LRU has one list, and **a single read is enough to put a key at the front**. That's exactly why a scan hurts: 1 million keys read once each all look "recently used", and together they push everything else out.

Segmented LRU fixes this by splitting the cache into **2 LRU lists**:

- **Probation** (small, e.g. 20% of the space): where every new key starts. "You're in, but you haven't proven anything yet."
- **Protected** (large, e.g. 80%): only for keys that **were read again** while on probation.

The rules:

1. **Miss**: the new key goes to the front of **probation**.
2. **Hit in probation**: this is the key's 2nd read, so it's **promoted** to the front of **protected**.
3. **Hit in protected**: move it to the front of protected (normal LRU).
4. **Protected is full**: its least recently used key **isn't evicted**. It's **demoted** to the front of probation, and gets a second chance: if it's read again soon, it's promoted back.
5. **Probation is full**: its last key is **evicted** from the cache. **Evictions only ever happen here.**

```text
            miss                      2nd read
new key ──────────► ┌───────────┐ ─────────────► ┌───────────┐ ◄─┐ hit: move to front
                    │ Probation │                │ Protected │ ──┘
 evicted ◄───────── └───────────┘ ◄───────────── └───────────┘
                                   demoted (when protected is full)
```

- ✅ One-time reads can never push out keys that were read more than once
- ✅ Still just LRU lists, so every operation stays O(1)
- ❌ The split is a tuning knob. If probation is too small, a new key can be evicted before its 2nd read ever comes. If it's too big, scans pollute more of the cache.

Memcached's version has 3 segments (**HOT**, **WARM**, **COLD**) instead of 2, but it's the same idea: a key has to be read again to reach the protected part (WARM), and evictions come from the tail of COLD.

#### W-TinyLFU, step by step

Every policy so far asks one question: **"who do I evict?"** W-TinyLFU asks a second one first: **"does this new key even deserve to get in?"** That's called an **admission policy**.

Why ask it? In plain LRU and SLRU, **every new key is admitted**, and something else pays for it. Most new keys are read once and never again, so admitting them evicts a useful key for nothing. W-TinyLFU only lets a newcomer in if it's **more popular than the key it would replace**.

It has 3 parts:

- **Window** (small LRU, about 1% of the space): every new key lands here first, no questions asked.
- **Main** (an SLRU, about 99% of the space): where the established keys live, split into probation and protected exactly like the section above.
- **TinyLFU** (the admission filter): a compact counter that estimates **how often each key was requested recently**. It counts **every** request, including requests for keys that **aren't in the cache**.

The rules:

1. **Every request**: increment the key's counter in the filter, hit or miss.
2. **Miss**: the new key goes to the front of the **window**.
3. **Window is full**: its least recently used key falls off. It's now a **candidate** for main.
4. **The duel**: compare the candidate's frequency with main's **victim** (the last key in main's probation). **The more popular one stays, the other is evicted.**
5. **Hits inside main** behave like SLRU: a hit in probation promotes the key to protected, and so on.

```text
            ┌──────────────┐  falls off   ┌────────────────────────┐  wins   ┌───────────────┐
new key ──► │ Window (LRU) │ ───────────► │ Admission filter:      │ ──────► │ Main (SLRU)   │
            │ ~1% of space │  candidate   │ freq(candidate) vs     │         │ ~99% of space │
            └──────────────┘              │ freq(main's victim)    │         └───────────────┘
                                          └────────────────────────┘
                                                      │ the loser is evicted
                                                      ▼
```

**Why the window?** Without it, a brand new key always has a frequency of about 1, so it would lose every duel against established keys, even if it's about to become hot (a breaking news article). The window gives newcomers a short grace period to collect a few reads before they have to compete.

**How does it count every key without using tons of memory?** With a **Count-Min Sketch**: a small, fixed-size array of tiny counters (4 bits each in Caffeine). Each key is hashed to a few counters. A request increments all of them, and the estimate is the **smallest** of them. Different keys can share a counter, so the estimate can be a bit too high, but never too low. The memory is a few bytes per cache entry, no matter how many distinct keys you see.

**What about old popularity?** That was LFU's big weakness. Here, after a fixed number of requests (about 10× the cache size), **every counter is halved**. Yesterday's viral post fades out by itself, and the counts always reflect **recent** popularity.

**Example**: main is full of hot keys that were each read around 50 times recently.

- **A scan** reads `X1` to `X1000` once each. Every `X` passes through the window, falls off, and duels main's victim: frequency 1 vs 50. **The `X` loses every time**, and main isn't touched at all. Only the tiny window got churned.
- **A key becoming hot**, `D`, gets rejected in its first duel with a frequency of 3. But the filter **remembers its count even after it's evicted**. By the time it's requested again and falls off the window, it's at 60 vs the victim's 50. **It wins, and gets in.**

That last part is the big difference from plain LFU, which forgets a key's count the moment it's evicted.

- ✅ **Near-optimal hit ratio** across very different workloads (scans, bursts, stable popularity)
- ✅ Scan resistant, **and** gives new keys a fair chance (the window)
- ✅ Built-in decay, and tiny memory overhead for the frequency counts
- ❌ **Complex**. Don't write it yourself: use **Caffeine** (Java), or **Ristretto** (Go) for the same TinyLFU admission idea
- ❌ Frequencies are estimates, and the window size matters. Caffeine handles that by **resizing the window automatically** based on the hit ratio it observes.

🗣️ "Plain LRU is vulnerable to **scan pollution**, so for a local cache I'd use something like Caffeine's **W-TinyLFU**, which only admits a new entry if it's likely to be accessed more than the one it replaces."

---

## 3. Comparison

| Policy              | Evicts                       | Good at                            | Weakness                                    |
| ------------------- | ---------------------------- | ---------------------------------- | ------------------------------------------- |
| **LRU**             | Least recently accessed      | General workloads, recency         | One-time scans flush the cache              |
| **LFU**             | Least frequently accessed    | Stable popularity, resisting scans | Old popularity lingers (needs decay)        |
| **FIFO**            | Oldest inserted              | Simplicity                         | Ignores usage completely                    |
| **Random**          | Anything                     | Zero overhead                      | Can evict hot keys                          |
| **TTL**             | Closest to expiry            | Short-lived data                   | Only works with TTLs set                    |
| **W-TinyLFU / ARC** | Combines recency + frequency | Near-optimal hit ratio             | More complex (but someone already built it) |

---

## 4. Real-world examples

### Redis: `maxmemory-policy`

Redis only evicts when it hits `maxmemory`. You choose **what** it can evict and **how**:

| Policy            | Meaning                                                          |
| ----------------- | ---------------------------------------------------------------- |
| `noeviction`      | Don't evict, **return errors on writes** when full. The default. |
| `allkeys-lru`     | LRU over all keys                                                |
| `allkeys-lfu`     | LFU over all keys (with decay)                                   |
| `allkeys-random`  | Random over all keys                                             |
| `volatile-lru`    | LRU, but only among keys **with a TTL**                          |
| `volatile-lfu`    | LFU, only among keys with a TTL                                  |
| `volatile-random` | Random, only among keys with a TTL                               |
| `volatile-ttl`    | Keys with a TTL, shortest remaining TTL first                    |

Two details worth knowing:

- **Redis LRU is approximate**. Instead of a perfect linked list over millions of keys, it **samples** a few keys (`maxmemory-samples`, default 5) and evicts the best candidate among them. Close to real LRU, at a fraction of the memory.
- **The `volatile-*` policies only touch keys with a TTL**. That lets you mix cache data (with TTLs, evictable) and important data (no TTL, never evicted) in the same instance. If there are no keys with a TTL left, they behave like `noeviction`.

🗣️ "For a pure cache I'd set `allkeys-lru`, or `allkeys-lfu` if popularity is stable. `noeviction` is the default, and it's a classic mistake: when memory fills up, **writes start failing** instead of old keys being evicted."

### Memcached

Memory is divided into **slab classes** by item size, and each slab class has its own **segmented LRU**. So a burst of large items can only evict other large items. Nice isolation, but memory can get stuck in the wrong slab class (the **slab calcification** problem, which modern versions rebalance automatically).

### In-process caches

- **Node**: `lru-cache` (LRU, with TTL support)
- **Java**: Caffeine (W-TinyLFU)
- **Go**: `ristretto` (TinyLFU-based admission)
- **Python**: `functools.lru_cache`, `cachetools`

---

## 5. Sizing the cache

Rule of thumb: **cache the working set**, the data that's actively being accessed, not the whole dataset.

```text
1M daily active users × 2 KB per cached profile = 2 GB
```

Then watch:

- **Eviction rate rising + hit ratio falling** → the working set doesn't fit. Add memory, or cache less per key.
- **Hit ratio flat even after adding memory** → the problem isn't size. It's the access pattern (data read once) or the keys (too fine-grained).

🗣️ "I'd size the cache for the **working set**, not the full dataset. Thanks to the power-law distribution, that's usually a small fraction of the data."
