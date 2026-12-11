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
- **W-TinyLFU**: a small LRU "window" for newcomers, then a frequency check with a compact counting sketch to decide if a newcomer deserves to replace an existing entry. Used by **Caffeine** (Java), and known for excellent hit ratios.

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

---

## Minimal mental model (keep this)

> **Expiration = time** (you set a TTL). **Eviction = space** (the policy picks a victim when full).
>
> **LRU** is the default: recently used = likely to be used again. Its weakness is **scan pollution**.
>
> **LFU** resists scans, but needs **decay** so old popularity doesn't stick forever.
>
> Modern caches (**W-TinyLFU**, **ARC**, **segmented LRU**) combine recency and frequency.
>
> In Redis, set **`maxmemory-policy`** on purpose. The default **`noeviction`** makes writes fail when memory is full.
