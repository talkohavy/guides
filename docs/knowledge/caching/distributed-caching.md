# Distributed Caching

> **A local cache is the fastest thing you have, but every server has its own copy. A distributed cache is shared, but every read crosses the network. Most large systems use both.**

---

## 1. Local (in-process) vs distributed

### Local cache

A data structure **inside your application's memory**: a `Map`, an LRU cache, Caffeine in Java.

### Distributed cache

A **separate service** that all your application servers share over the network: Redis, Memcached, Valkey, Hazelcast.

```text
LOCAL                                     DISTRIBUTED

┌──────────────┐  ┌──────────────┐        ┌──────────┐  ┌──────────┐  ┌──────────┐
│ Server A     │  │ Server B     │        │ Server A │  │ Server B │  │ Server C │
│ ┌──────────┐ │  │ ┌──────────┐ │        └────┬─────┘  └────┬─────┘  └────┬─────┘
│ │ cache    │ │  │ │ cache    │ │             └─────────────┼─────────────┘
│ │ user:42  │ │  │ │ user:42  │ │                           ▼
│ └──────────┘ │  │ └──────────┘ │                    ┌─────────────┐
└──────────────┘  └──────────────┘                    │ Redis       │
  each server has its own copy                        │ user:42     │  one shared copy
                                                      └─────────────┘
```

| | Local (in-process) | Distributed |
| --- | --- | --- |
| **Latency** | Nanoseconds, no network | ~0.5-1 ms, a network round trip |
| **Serialization** | None, it's the actual object | Serialize on write, parse on read |
| **Consistency between servers** | ❌ Each server has its own, possibly different, copy | ✅ One shared copy |
| **Survives a deploy / restart** | ❌ Lost | ✅ Kept |
| **Capacity** | Limited by the app server's RAM (and GC pressure) | Scales out to hundreds of GB |
| **Hit ratio** | Lower: 20 servers each warm up separately | Higher: one warm cache for everyone |
| **Operational cost** | Zero | Another system to run, monitor and secure |

🗣️ "A local cache is unbeatable for latency, but with 20 instances you get 20 copies that can disagree. So I'd keep **local caches small and short-lived**, for very hot, rarely-changing data like config and feature flags, and use **Redis as the shared cache** for everything else."

---

## 2. Multi-level caching (L1 + L2)

Use both: a small local cache (**L1**) in front of a shared distributed cache (**L2**), in front of the database. This is also called a **near cache**.

```text
request ──► L1: local memory (ns) ── miss ──► L2: Redis (~1ms) ── miss ──► database (~10ms+)
                ▲                                  │
                └──────── fill L1 ◄────────────────┘
```

- **L1** absorbs the hottest keys, and protects Redis from **hot keys** (see [Failure Modes](./cache-failure-modes.md#5-hot-keys)).
- **L2** gives a high shared hit ratio and survives deploys.
- The database sees only what misses both.

### The catch: keeping L1 copies in sync

When `user:42` changes, deleting it from Redis isn't enough. 20 servers still hold it in L1. Options:

1. **Very short L1 TTLs** (5-30 seconds), and accept that staleness. The most common choice, and often good enough.
2. **Broadcast invalidations** with pub/sub: on write, publish `invalidate:user:42`, and every server deletes its L1 copy.

   ```text
   writer ──► DB update ──► Redis DEL user:42 ──► PUBLISH invalidations "user:42"
                                                        │
                       ┌────────────────────────────────┼───────────────────────┐
                       ▼                                ▼                       ▼
                  Server A: L1.delete            Server B: L1.delete     Server C: L1.delete
   ```

   Pub/sub is fire-and-forget: a server that's briefly disconnected misses the message. So **keep a TTL on L1 anyway**.

3. **Redis client-side caching** (Redis 6+): the client library keeps an L1, and with `CLIENT TRACKING` turned on, **the Redis server remembers which keys each client has read**, and pushes an invalidation message when any of them changes. It's option 2, built into the protocol.

🗣️ "I'd use a **two-level cache**: a small in-process L1 with a short TTL for the hottest keys, and Redis as L2. To keep the L1s in sync, writes **broadcast an invalidation over pub/sub**, and the short TTL covers any missed messages."

---

## 3. Partitioning: spreading keys across nodes

One cache node has a limit (memory, CPU, network). To go beyond it, split the keys across many nodes. **Which node owns which key?**

### - A. The naive way: `hash(key) % N`

```text
node = hash("user:42") % 3   → node 1
```

Works fine, until you add a 4th node. Now `% 4` gives a different answer for **almost every key**. About 75% of the keys move to a different node, which means **75% of your cache is a miss at once**: a self-inflicted avalanche.

### - B. Consistent hashing

Put both the nodes and the keys on a **ring** (the hash space bent into a circle). Each key belongs to the **first node clockwise** from it.

```text
                 node A
              ●
         key1 ·        · key2
                         ●  node B
       ●
   node C      · key3
```

When you **add a node**, it only takes over keys from **its neighbor**: about **1/N** of the keys move, instead of almost all of them. Removing a node works the same way.

**Virtual nodes**: each physical node is placed on the ring at many points (say 100-200). This spreads the keys evenly, and when a node leaves, its load is shared by all the others instead of dumped on a single neighbor.

Memcached clients typically use consistent hashing (the classic "ketama" algorithm): **the client** decides which server holds a key. The Memcached servers don't know about each other at all.

### - C. Hash slots (Redis Cluster)

Redis Cluster uses a fixed number of **16,384 hash slots**:

```text
slot = CRC16(key) % 16384
nodes own ranges of slots:  A: 0-5460   B: 5461-10922   C: 10923-16383
```

Adding a node means **moving some slots** to it, with their keys, while the cluster keeps serving. Same goal as consistent hashing (move only a fraction of the data), with explicit control over which slots go where.

**Hash tags**: multi-key operations (`MGET`, transactions, Lua scripts) only work when all keys are in the same slot. Wrap the part that should decide the slot in braces: `{user:42}:profile` and `{user:42}:settings` both hash only `user:42`, so they land in the same slot.

🗣️ "With plain modulo hashing, adding a node remaps almost every key, and that's effectively a cache flush. **Consistent hashing** with virtual nodes only moves about 1/N of the keys. Redis Cluster gets the same effect with **16,384 hash slots** that are moved between nodes."

---

## 4. Replication & availability

Partitioning gives you **capacity**. Replication gives you **availability**: each partition has a primary and one or more replicas.

```text
slots 0-5460:       primary A  ──► replica A'
slots 5461-10922:   primary B  ──► replica B'
slots 10923-16383:  primary C  ──► replica C'
```

- **Replication is asynchronous** in Redis: when a primary fails and a replica is promoted, the last few writes may be lost. For a cache, that's acceptable: a lost cache write is just a future miss.
- **Failover** is automatic with **Redis Sentinel** (for a non-sharded setup) or built into **Redis Cluster**. Managed services (ElastiCache, MemoryStore, Upstash) handle it for you.
- **Reads from replicas** add read capacity, but replicas can be slightly behind.
- **Memcached** has no built-in replication. A dead node means its keys are gone and become misses. That's by design: it's a pure cache.

🗣️ "Each cache shard runs with a replica and **automatic failover**. Replication is asynchronous, so a failover can lose a few recent writes, but for a cache that just means a few extra misses."

---

## 5. Redis vs Memcached

| | Redis (and its fork Valkey) | Memcached |
| --- | --- | --- |
| **Data types** | Strings, hashes, lists, sets, sorted sets, streams, bitmaps, HyperLogLog, geo | Strings (blobs) only |
| **Threading** | Commands run on a single main thread (I/O can be threaded) | Multi-threaded |
| **Persistence** | Optional (RDB snapshots, AOF log) | None |
| **Replication & failover** | Built in | None (client-side sharding only) |
| **Clustering** | Redis Cluster (hash slots) | Client-side consistent hashing |
| **Extras** | TTL per key, pub/sub, Lua scripts, transactions, atomic counters | TTL per key, CAS (check-and-set) |
| **Best at** | A cache **plus** rate limiters, leaderboards, queues, sessions, locks | Simple, huge, multi-threaded key-value caching |

🗣️ "Memcached is a great pure cache: simple, multi-threaded, and predictable. I'd usually pick **Redis**, because the same cluster can also handle rate limiting, sessions, leaderboards and distributed locks, thanks to its data structures and atomic operations."

---

## 6. The network is the cost

With a distributed cache, the round trip is often the biggest cost, not the cache itself:

- **Batch reads**: fetching 50 products one by one = 50 round trips. `MGET` (or a pipeline) = **1 round trip**.
- **Pipelining**: send many commands without waiting for each answer.
- **Connection pooling**: reuse connections, don't open one per request.
- **Serialization**: JSON is easy but large and slow to parse. MessagePack or Protobuf are smaller and faster. Compress big values.
- **Keep the cache close**: same region and availability zone as the app servers. A cross-region cache call costs 50-100ms, which defeats the purpose.

```js
// ❌ N round trips
const products = await Promise.all(ids.map((id) => cache.get(`product:${id}`)));

// ✅ 1 round trip
const products = await cache.mget(ids.map((id) => `product:${id}`));
```

🗣️ "To hydrate a feed of 20 posts, I'd use a single **multi-get**, one round trip instead of 20. At 1ms per round trip, that's the difference between 1ms and 20ms."

---

## 7. When the cache is also a data store

Redis is often used for things that **aren't** just copies of the database: sessions, shopping carts, rate-limit counters, job queues, leaderboards.

Then the rules change:

- **Losing it loses data**, so turn on persistence (AOF), replication, and backups.
- **Eviction must not touch it**: use a separate instance, or a `volatile-*` eviction policy and no TTL on the important keys (see [Eviction Policies](./eviction-policies.md#redis-maxmemory-policy)).
- **Size it for all the data**, not for a working set.

🗣️ "I'd keep the **cache** and the **session store** on separate Redis instances. The cache can evict anything at any time. The session store must never evict, and needs persistence. Mixing them means one day eviction logs everybody out."

---

## 8. Multi-region

With users on several continents, each region gets **its own cache**, close to its app servers. A cross-ocean cache read (~100ms) is slower than the database in your own region.

The hard part is invalidation: a write in Europe must invalidate the cache in the US too.

- Publish invalidations through a **replicated event stream** (Kafka with cross-region replication, or CDC from a globally replicated database), and each region's invalidator deletes its local keys.
- Or rely on **short TTLs** for data that's written in one region and read everywhere.

🗣️ "Each region has its own cache. Writes publish invalidation events that are replicated across regions, so every regional cache drops the key, with TTLs as the safety net if an event is delayed."

---

## Minimal mental model (keep this)

> **Local cache**: nanoseconds, but one copy per server. Keep it **small and short-lived**.
> **Distributed cache**: one shared copy, a network hop away. The default for shared data.
> **L1 + L2**: local in front of Redis. Sync the L1s with **pub/sub invalidation + short TTLs**.
>
> **Modulo hashing** remaps almost every key when a node is added. **Consistent hashing** (with **virtual nodes**) or **hash slots** move only a fraction.
>
> **Replication** gives availability. Async replication can lose recent writes, which is fine for a cache.
>
> **Batch** with multi-get and pipelines: the network round trip is the real cost.
>
> If losing it loses data, **it's not a cache, it's a data store**. Run it like one.
