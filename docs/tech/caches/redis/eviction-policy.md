# Eviction Policy

When Redis runs out of the memory you gave it, the **eviction policy** decides what happens next: either some keys get deleted to make room, or new writes start failing.

This guide is the hands-on part: how to check, set and verify the policy. For the theory behind LRU, LFU and friends, see [Eviction Policies](../../../concepts/caching/eviction-policies.md).

## 1. Two settings that work together

| Setting            | What it controls                    | Default                         |
| ------------------ | ----------------------------------- | ------------------------------- |
| `maxmemory`        | **How much** memory Redis may use   | `0`, meaning no limit           |
| `maxmemory-policy` | **What to do** when the limit's hit | `noeviction`, meaning no evicts |

Redis only evicts when its used memory goes over `maxmemory`. With the default `maxmemory 0`, nothing is ever evicted, Redis just keeps growing until the machine (or the container) runs out of RAM.

:::warning
The default policy is `noeviction`. If you set a `maxmemory` limit but forget the policy, Redis won't evict anything when it's full. Instead, every write returns an error:

```
(error) OOM command not allowed when used memory > 'maxmemory'.
```

Reads still work. For a cache, that's almost never what you want.
:::

---

## 2. Check the current settings

```bash
CONFIG GET maxmemory
CONFIG GET maxmemory-policy
```

Example response:

```bash
1) "maxmemory"
2) "0"
1) "maxmemory-policy"
2) "noeviction"
```

To see the limit next to the actual usage, use `INFO memory`:

```bash
redis-cli INFO memory | grep -E "used_memory_human|maxmemory_human|maxmemory_policy"
```

```
used_memory_human:1.05M
maxmemory_human:0B
maxmemory_policy:noeviction
```

---

## 3. The policies

The policy name has 2 parts: **which keys** are candidates, and **how** to pick among them.

- `allkeys-*`: any key can be evicted.
- `volatile-*`: only keys that have a TTL (an expiration) can be evicted. Keys without a TTL are never touched.

| Policy            | Evicts                                                     |
| ----------------- | ---------------------------------------------------------- |
| `noeviction`      | Nothing. Writes fail when memory is full. **The default**  |
| `allkeys-lru`     | Least recently used (read or written) key                  |
| `allkeys-lfu`     | Least frequently used key                                  |
| `allkeys-lrm`     | Least recently modified (written) key. Redis 8.6+          |
| `allkeys-random`  | A random key                                               |
| `volatile-lru`    | Least recently used key, among keys with a TTL             |
| `volatile-lfu`    | Least frequently used key, among keys with a TTL           |
| `volatile-lrm`    | Least recently modified key, among keys with a TTL. 8.6+   |
| `volatile-random` | A random key, among keys with a TTL                        |
| `volatile-ttl`    | The key closest to expiring (shortest remaining TTL first) |

:::info

- If there are no keys with a TTL left, the `volatile-*` policies behave exactly like `noeviction`.
- **LRM vs LRU**: LRU updates a key's timestamp on every read and write. LRM only updates it on **writes**. So a key that's read constantly but never updated is still a candidate for eviction under LRM.

:::

---

## 4. Set the policy

### - A. At runtime

```bash
CONFIG SET maxmemory 100mb
CONFIG SET maxmemory-policy allkeys-lru
```

Both take effect immediately, with no restart. But they're **lost when Redis restarts**.

`maxmemory` accepts units: `100mb`, `1gb`, etc. A plain number means bytes.

### - B. Save the runtime change to the config file

```bash
CONFIG REWRITE
```

This writes the current settings back into the `redis.conf` that Redis was started with.

:::warning
`CONFIG REWRITE` only works if Redis was started with a config file. The official Docker image starts Redis **without** one, so you'll get:

```
(error) ERR The server is running without a config file
```

In that case, use option D below.
:::

### - C. In `redis.conf`

```bash
maxmemory 100mb
maxmemory-policy allkeys-lru
```

Where's the file?

- Homebrew on Apple Silicon: `/opt/homebrew/etc/redis.conf`
- Homebrew on Intel Macs: `/usr/local/etc/redis.conf`
- Linux packages: usually `/etc/redis/redis.conf`

Restart Redis after editing it (`brew services restart redis`).

### - D. With Docker

Any config directive can be passed to `redis-server` as a `--flag`:

```bash
docker run -d --name redis -p 6379:6379 redis redis-server --maxmemory 100mb --maxmemory-policy allkeys-lru
```

Or in a `docker-compose.yml`:

```yaml
services:
  redis:
    image: redis
    ports:
      - 6379:6379
    command: ['redis-server', '--maxmemory', '100mb', '--maxmemory-policy', 'allkeys-lru']
```

---

## 5. Which one should I pick?

| Your use case                                                               | Policy                             |
| --------------------------------------------------------------------------- | ---------------------------------- |
| A pure cache (everything in Redis can be rebuilt from the database)         | `allkeys-lru`                      |
| A pure cache where popularity is stable (some keys are always hot)          | `allkeys-lfu`                      |
| A cache **and** data that must never be evicted, on the same instance       | `volatile-lru`, TTLs on cache keys |
| Redis is the source of truth (queues, sessions with no backup, locks)       | `noeviction`, and alert on memory  |
| You want to find hot keys with `redis-cli --hotkeys` (see the next section) | Any `*-lfu` policy                 |

If you're not sure, `allkeys-lru` is a good default for a cache.

---

## 6. LFU and hot keys

Under an LFU policy, Redis keeps an **access counter** for every key. That's what makes 2 extra tools work.

### - A. `OBJECT FREQ`

```bash
OBJECT FREQ some-key
```

Returns the access counter of a single key.

### - B. `redis-cli --hotkeys`

```bash
redis-cli --hotkeys
```

Scans the whole keyspace (using `SCAN`, so it doesn't block the server) and prints the keys with the highest counters.

If the policy isn't LFU, both fail, because Redis isn't counting accesses:

```
ERR An LFU maxmemory policy is not selected, access frequency not tracked.
```

The fix is to switch to an LFU policy. On a local instance, there's no need to set `maxmemory`, the policy alone turns the counting on:

```bash
CONFIG SET maxmemory-policy allkeys-lfu
```

:::info
`OBJECT IDLETIME` (seconds since a key was last accessed) works the other way around: it **fails** under an LFU policy, because LFU stores a counter instead of the last access time.
:::

### - C. Reading the counter

The counter isn't a simple "number of hits":

- **It's logarithmic**, from 0 to 255. The more hits a key already has, the less likely the next hit is to increase it. With the defaults, it takes around **1 million hits** to reach 255. So a key read a few thousand times shows a small number.
- **New keys start at 5**, so they aren't evicted the moment they're created.
- **It decays**: by default, it drops for every minute the key isn't accessed. Yesterday's hot key doesn't stay hot forever.
- **Switching policies at runtime**: keys that existed before the switch need some time (and some traffic) before their counters mean anything.

2 settings let you tune it:

| Setting          | Default | Meaning                                                                            |
| ---------------- | ------- | ---------------------------------------------------------------------------------- |
| `lfu-log-factor` | `10`    | Higher = more hits needed to reach 255. Lower = better resolution for small counts |
| `lfu-decay-time` | `1`     | Minutes of no access before the counter drops. `0` = drop on every check           |

---

## 7. Try it: watch evictions happen

Run these against a local Redis (not production!).

**Step 1: give Redis a tiny limit and an evicting policy**

```bash
redis-cli CONFIG SET maxmemory 5mb
redis-cli CONFIG SET maxmemory-policy allkeys-lru
```

**Step 2: write way more than 5 MB**

`redis-benchmark` comes with Redis (it's installed by `brew install redis`, and exists inside the Docker image):

```bash
redis-benchmark -t set -n 200000 -r 100000 -d 100 -q
```

This sends 200,000 `SET` commands, to up to 100,000 different keys, with 100-byte values.

**Step 3: see what got evicted**

```bash
redis-cli INFO stats | grep evicted_keys
redis-cli DBSIZE
```

`evicted_keys` is in the tens of thousands, and `DBSIZE` is far below 100,000. Redis made room by deleting the least recently used keys.

**Step 4: now try `noeviction`**

Switch the policy, and lower the limit below what Redis is already using:

```bash
redis-cli CONFIG SET maxmemory-policy noeviction
redis-cli CONFIG SET maxmemory 2mb
redis-cli SET one-more-key "hello"
```

```
(error) OOM command not allowed when used memory > 'maxmemory'.
```

Redis is over the limit, but isn't allowed to evict anything, so the write fails. Reads like `GET` still work.

**Step 5: clean up**

```bash
redis-cli CONFIG SET maxmemory 0
redis-cli FLUSHALL
```

---

## 8. What to monitor

All of these come from `INFO`:

| Metric                              | Section  | What it tells you                                                                             |
| ----------------------------------- | -------- | --------------------------------------------------------------------------------------------- |
| `evicted_keys`                      | `stats`  | Keys evicted so far. A steadily rising number means the cache is too small                    |
| `keyspace_hits` / `keyspace_misses` | `stats`  | Your hit ratio: `hits / (hits + misses)`. Falling together with rising evictions = add memory |
| `used_memory` / `maxmemory`         | `memory` | How close you are to the limit                                                                |
| `mem_not_counted_for_evict`         | `memory` | Memory used by replication and AOF buffers, which `maxmemory` doesn't count                   |

:::tip
Because replication and AOF buffers aren't counted toward `maxmemory`, don't set `maxmemory` to the full RAM of the machine. Leave some headroom for those buffers.
:::

### Accuracy vs CPU: `maxmemory-samples`

Redis doesn't track every key perfectly. To pick a victim, it **samples** a few random keys and evicts the best candidate among them. This applies to the LRU, LFU, LRM and TTL policies.

```bash
CONFIG SET maxmemory-samples 10
```

The default is `5`. A higher number gets closer to "true" LRU/LFU, at the cost of a bit more CPU per eviction. The default is good enough for most workloads.
