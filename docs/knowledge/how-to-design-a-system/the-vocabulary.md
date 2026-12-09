# The Vocabulary

> **Every term here comes with a sentence you can say out loud. Read the sentences, not just the definitions.**

This page is a phrase bank. For each building block:

- **What it is**, in one line
- 🗣️ **Say it like this**: a sentence that sounds natural in an interview

---

## 1. Scaling basics

### - A. Vertical vs horizontal scaling

- **Vertical scaling (scale up)**: a bigger machine. More CPU, more RAM. Simple, but it has a ceiling, and the machine is still a single point of failure.
- **Horizontal scaling (scale out)**: more machines. No real ceiling, but now you need a load balancer, and the machines must be **stateless**.

🗣️ "I'd scale the API tier horizontally. The servers are stateless, so we can add instances behind the load balancer and autoscale on CPU."

### - B. Stateless services

A server is **stateless** when it keeps nothing in memory between requests. Sessions live in a token (JWT) or in Redis. Any server can handle any request.

🗣️ "The API servers are stateless, so any request can go to any instance. That makes scaling and deployments trivial."

### - C. Load balancer

Spreads traffic across servers, and stops sending traffic to unhealthy ones (**health checks**).

- **L4** (transport layer): routes by IP and port. Very fast, doesn't look at the request.
- **L7** (application layer): understands HTTP. Can route by path (`/api` vs `/static`), header, or cookie.

🗣️ "An L7 load balancer in front, with health checks, so a dead instance is taken out of rotation automatically."

See [How to design a load balancer?](../how-to-design-a-load-balancer.md).

### - D. Autoscaling

Add or remove instances automatically based on a metric (CPU, request count, queue length).

🗣️ "The workers autoscale on queue depth. If the backlog grows, we add consumers."

---

## 2. Caching

### - A. Cache-aside (lazy loading)

The most common pattern. The app checks the cache first. On a **cache miss**, it reads from the database and writes the result into the cache.

```text
read:  app ──► cache ── hit ──► return
                 │
                miss
                 ▼
              database ──► write to cache ──► return
```

🗣️ "I'd use a cache-aside pattern with Redis, with a TTL of a few minutes."

### - B. Write-through and write-behind

- **Write-through**: every write goes to the cache **and** the database, synchronously. The cache is always fresh, writes are slower.
- **Write-behind (write-back)**: write to the cache, flush to the database later. Very fast writes, but you can lose data if the cache dies.

🗣️ "For view counters I'd use write-behind: increment in Redis and flush to the database every few seconds. Losing a few views on a crash is acceptable."

### - C. TTL, eviction and invalidation

- **TTL** (time to live): the entry expires after N seconds. The simplest way to bound staleness.
- **Eviction policy**: what to throw out when memory is full. **LRU** (least recently used) is the usual default.
- **Cache invalidation**: deleting or updating the cached value when the source changes.

🗣️ "On update, I'd **delete** the cache key rather than update it, so the next read repopulates it. Combined with a TTL, that bounds how stale the data can get."

### - D. Hit ratio

The percentage of reads served from the cache. This is the number that tells you if the cache is worth it.

🗣️ "Since link popularity follows a power law, a small cache holding the hottest 20% of links should give us a hit ratio well above 90%."

### - E. Cache stampede (thundering herd)

A popular key expires, and 10,000 requests miss at the same moment and all hit the database together.

Fixes:

- **Request coalescing**: only one request rebuilds the key, the rest wait for it
- **A lock** around the rebuild
- **Jittered TTLs**: random expiry, so keys don't expire together

🗣️ "To avoid a cache stampede on viral items, I'd add request coalescing, so only one request goes to the database per key."

### - F. Hot key

One key gets a huge share of traffic (a celebrity's profile, a viral link). One cache node can't handle it alone.

🗣️ "For hot keys, I'd replicate them across several cache nodes, or keep a tiny in-process cache on each API server for a few seconds."

### - G. CDN (Content Delivery Network)

Servers spread around the world that cache content close to the users. Used for static files, images, video, and sometimes API responses.

🗣️ "Static assets and media are served from a CDN, so most of that traffic never reaches our servers, and users get low latency from a nearby edge location."

For the full picture (every strategy, eviction policy, invalidation race and failure mode), see the [Caching guides](../caching/introduction.md).

---

## 3. Databases

### - A. Replication (leader-follower)

One **primary** (leader) takes all the writes. **Read replicas** (followers) copy its data and serve reads.

🗣️ "Since we're read-heavy, I'd add read replicas and route reads to them, keeping the primary for writes."

See [How to scale a database?](../how-to-scale-a-database.md).

### - B. Replication lag & read-your-writes

Replicas are a little behind the primary. So a user writes something, reads from a replica, and doesn't see it.

**Read-your-writes consistency**: a user always sees their own writes.

🗣️ "To avoid replication lag surprises, I'd route a user's reads to the primary for a few seconds after they write. That gives us read-your-writes consistency."

### - C. Partitioning & sharding

- **Partitioning**: splitting a big table into smaller pieces (for example, by month), usually on the same server.
- **Sharding**: splitting the data across **multiple servers**. Each server (shard) owns a portion.
- **Shard key**: the field that decides which shard a row lives on.
- **Hot shard**: a bad shard key sends most of the traffic to one shard.

🗣️ "I'd shard messages by `conversation_id`. All messages of a conversation live on one shard, so reading a chat is a single-shard query, and the load spreads evenly across conversations."

### - D. Consistent hashing

A way to map keys to servers so that adding or removing a server only moves a small portion of the keys (about 1/N), instead of almost all of them like `hash(key) % N` would.

🗣️ "I'd use consistent hashing to assign keys to cache nodes, so adding a node only remaps a fraction of the keys."

### - E. Indexes

A data structure (usually a B-tree) that makes lookups by a column fast, at the cost of slower writes and more storage.

🗣️ "Before adding any infrastructure, I'd make sure we have a composite index on `(user_id, created_at)`, since that's our main access pattern."

### - F. Denormalization

Storing the same data in more than one place to avoid joins. Faster reads, but you have to keep the copies in sync.

🗣️ "I'd denormalize the author's name and avatar into the post record, so rendering a feed doesn't need a join per post."

### - G. ACID & transactions

**A**tomic (all or nothing), **C**onsistent (constraints hold), **I**solated (concurrent transactions don't see each other's half-done work), **D**urable (committed means saved).

🗣️ "The booking needs ACID guarantees: either the seat is reserved and the payment is recorded, or neither. That's why I'd keep this part in Postgres."

### - H. SQL vs NoSQL, the honest version

🗣️ "I'd start with Postgres, because the data is relational and we need transactions. If we later hit a write-throughput wall on a specific access pattern, like message storage, I'd move **that** part to a wide-column store like Cassandra."

---

## 4. Consistency in distributed systems

### - A. Strong vs eventual consistency

- **Strong consistency**: every read sees the latest write. Needs coordination, so it's slower and less available.
- **Eventual consistency**: reads may be stale for a short time, but all copies converge.

🗣️ "Likes and follower counts can be eventually consistent. Seat availability at checkout must be strongly consistent."

### - B. CAP theorem

When the network **partitions** (servers can't talk to each other), you must choose: keep answering with possibly stale data (**Availability**), or refuse to answer until it heals (**Consistency**).

The correct way to say it, which signals you really understand it:

🗣️ "Partitions will happen, so the real choice is what we do during one. For the feed I'd choose availability, an AP system. For the booking flow I'd choose consistency, a CP system, because showing a seat as free when it's taken is worse than showing an error."

### - C. Quorum

With N replicas, a write waits for W of them, a read asks R of them. If **R + W > N**, every read overlaps with the latest write.

🗣️ "In Cassandra, using `QUORUM` for both reads and writes gives us strong consistency per key, at the cost of some latency."

---

## 5. Asynchronous processing

### - A. Message queue

A buffer between a producer and a consumer. The producer drops a message and moves on. Workers process it later. (SQS, RabbitMQ.)

🗣️ "Sending the email doesn't need to happen inside the request. I'd push a job to a queue, return immediately, and let a worker handle it. That **decouples** the services and keeps the request latency low."

### - B. Event stream / log

Like a queue, but messages are **kept** (for days), many consumer groups can read the same stream independently, and you can **replay**. (Kafka, Kinesis.)

🗣️ "I'd publish a `VideoUploaded` event to Kafka. The transcoder, the search indexer and the notification service each consume it independently, and adding a new consumer later doesn't touch the producer."

See the [Kafka guides](../../tech/devops/kafka/introduction.md).

### - C. Pub/sub

One message, many subscribers. Each subscriber gets its own copy.

🗣️ "The chat gateways subscribe to a pub/sub channel per user, so a message can reach the right gateway no matter which server the sender is on."

### - D. Delivery guarantees

- **At-most-once**: may lose messages, never duplicates.
- **At-least-once**: never loses, may duplicate. **The practical default**.
- **Exactly-once**: very hard end to end. In practice: at-least-once + an idempotent consumer.

🗣️ "The queue gives us at-least-once delivery, so the consumer must be **idempotent**. I'd dedupe by message ID, so processing the same message twice has no extra effect."

See [Delivery Guarantees](../../tech/devops/kafka/delivery-guarantees.md) and [Idempotent Consumers](../../tech/devops/kafka/idempotent-consumers.md).

### - E. Dead letter queue (DLQ)

Messages that keep failing after N retries are moved aside, so they don't block the queue, and someone can inspect them.

🗣️ "After 5 failed attempts, the job goes to a dead letter queue with an alert, so one bad message doesn't block the rest."

### - F. Back-pressure

When consumers can't keep up, slow down the producers (or buffer) instead of crashing.

🗣️ "The queue absorbs the spike. It acts as a buffer, so a burst of uploads turns into a longer backlog instead of an outage."

### - G. Transactional outbox

Writing to the database and publishing an event can't be atomic across two systems. So: write the event into an `outbox` table **in the same transaction**, and a separate process publishes it.

🗣️ "To avoid the dual-write problem, I'd use the transactional outbox pattern: the order and its event are committed in one transaction, and a relay publishes the event to Kafka."

See [Transactional Outbox](../../tech/devops/kafka/transactional-outbox.md).

---

## 6. Reliability & resilience

| Term                                          | One line                                                   | 🗣️ Say it like this                                                                                                 |
| --------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Single point of failure (SPOF)**            | One component whose death takes the system down            | "The database primary is a single point of failure, so I'd set up a standby with automatic failover."               |
| **Redundancy**                                | Running more than one of everything                        | "We run at least 2 instances of every service, across 2 availability zones."                                        |
| **Failover**                                  | Switching to a standby when the primary dies               | "If the primary dies, a replica gets promoted automatically."                                                       |
| **Timeouts**                                  | Never wait forever for a dependency                        | "Every outgoing call has a timeout, so a slow dependency can't tie up all our threads."                             |
| **Retries with exponential backoff + jitter** | Retry after 1s, 2s, 4s... plus randomness                  | "Clients retry with exponential backoff and jitter, so a recovering service isn't hit by a synchronized wave."      |
| **Circuit breaker**                           | After many failures, stop calling a dependency for a while | "If the payment provider starts failing, the circuit breaker opens and we fail fast instead of piling up requests." |
| **Graceful degradation**                      | Lose a feature instead of the whole system                 | "If the recommendation service is down, we show trending items instead of an error page."                           |
| **Bulkhead**                                  | Isolate resources so one failure can't drain everything    | "Separate connection pools per dependency, so a slow search service can't starve checkout."                         |
| **Rate limiting**                             | Cap requests per client                                    | "I'd rate limit per user at the gateway, to protect against abuse and noisy neighbors."                             |
| **Idempotency**                               | Doing it twice has the same effect as once                 | "The payment endpoint takes an idempotency key, so a client retry never double-charges."                            |

See [How to design a rate limiter?](../how-to-design-a-rate-limiter.md).

---

## 7. Real-time communication

| Technique                    | How it works                                                  | Use it when                                        |
| ---------------------------- | ------------------------------------------------------------- | -------------------------------------------------- |
| **Short polling**            | Client asks "anything new?" every few seconds                 | Updates are rare and latency doesn't matter        |
| **Long polling**             | Client asks, server holds the request open until there's data | Simple real-time, works everywhere                 |
| **SSE** (Server-Sent Events) | One long-lived HTTP response, server pushes events            | Server → client only (notifications, live scores)  |
| **WebSocket**                | A persistent, bidirectional connection                        | Both sides send often (chat, games, collaboration) |

🗣️ "Chat is bidirectional and latency-sensitive, so I'd use WebSockets. For a live scoreboard where only the server pushes, SSE would be simpler, and it works over plain HTTP."

See [Long-Polling](../long-polling.md) and [HTTP 1, 2, 3](../http-1-http-2-http-3.md).

---

## 8. Concurrency control

### - A. Race condition

Two requests read the same state, both decide based on it, and both write. One of them is wrong. (Two users both see seat 12A as free and both book it.)

### - B. Pessimistic locking

Lock the row while you work on it: `SELECT ... FOR UPDATE`. Others wait.

🗣️ "Pessimistic locking is safe, but under heavy contention everyone queues behind the lock, so I'd keep the transaction very short."

### - C. Optimistic locking

Don't lock. Each row has a `version`. Update only if the version didn't change: `UPDATE ... WHERE id = ? AND version = ?`. If 0 rows changed, someone else won, so retry or fail.

🗣️ "I'd use optimistic concurrency control with a version column. Conflicts are rare for most seats, so we avoid holding locks, and the database's atomic conditional update guarantees only one writer wins."

### - D. Distributed lock

A lock shared by many servers, usually in Redis (`SET key value NX PX 30000`). Always with an expiry, so a crashed server doesn't hold it forever.

🗣️ "A distributed lock in Redis can reduce contention, but I wouldn't rely on it for correctness. The database constraint stays the source of truth."

---

## 9. IDs

| Approach                                                | Pros                                               | Cons                                                 |
| ------------------------------------------------------- | -------------------------------------------------- | ---------------------------------------------------- |
| **Auto-increment**                                      | Simple, small, ordered                             | Single source, doesn't work across shards, guessable |
| **UUID v4**                                             | Generated anywhere, no coordination                | 128 bits, random, so bad for index locality          |
| **Snowflake-style** (timestamp + machine ID + sequence) | 64 bits, roughly time-sortable, generated anywhere | Needs a unique machine ID, depends on clocks         |
| **UUID v7**                                             | Like UUID, but time-ordered                        | Still 128 bits                                       |

🗣️ "I'd use Snowflake-style IDs. They're 64-bit, generated without coordination, and roughly sorted by time, so sorting by ID is sorting by creation time, which makes cursor pagination trivial."

---

## 10. Storage for files

- **Object storage** (S3, GCS): cheap, practically unlimited, extremely durable. Files go here, **never** into the database. The database stores only the **URL / key**.
- **Presigned URL**: a temporary URL that lets the client upload or download directly to/from S3, without the bytes passing through your servers.
- **Multipart upload**: a big file uploaded in chunks, in parallel, resumable.

🗣️ "The client gets a presigned URL and uploads straight to S3. Our API servers never touch the bytes, so they stay small and fast."

---

## 11. Observability

- **Metrics, logs, traces**: the 3 pillars. Metrics tell you **that** something is wrong, logs tell you **what**, traces tell you **where** across services.
- **Percentiles**: **p50** is the typical user, **p99** is the unlucky 1%. Always talk about p99, never the average.
- **SLI / SLO / SLA**: the metric you measure (SLI, "p99 latency"), your internal target (SLO, "under 200ms"), and the contract with customers (SLA, "or we refund you").

🗣️ "I'd define an SLO of 99.9% availability and p99 latency under 200ms for the feed, and alert when we burn through the error budget too fast."

---

## 12. Trade-off pairs (the heart of every answer)

Every design decision is one of these. Name the pair, then say which side you choose **and why**:

| You gain                | You pay                           | Example                                                 |
| ----------------------- | --------------------------------- | ------------------------------------------------------- |
| Read speed              | Write speed + storage             | Indexes, denormalization, fan-out on write              |
| Availability            | Consistency                       | Eventually consistent feed                              |
| Consistency             | Latency + availability            | Synchronous replication, distributed transactions       |
| Low latency             | Freshness                         | Caching with a TTL                                      |
| Decoupling & resilience | Complexity + eventual consistency | Queues and events instead of direct calls               |
| Simplicity              | Scale ceiling                     | Monolith + one Postgres                                 |
| Accuracy                | Memory / cost                     | Exact counts vs approximate (HyperLogLog, Bloom filter) |

🗣️ "This is a classic read vs write trade-off. We do more work at write time, so reads become a single lookup. Since reads outnumber writes 100 to 1, that's a good deal."

---

## 13. Power phrases

Sentences that work in almost every interview:

- "Let me start simple and evolve the design as we find bottlenecks."
- "The access pattern here is..., so the natural choice is..."
- "This is on the critical path, so it must be fast. That part can happen asynchronously."
- "I'm trading X for Y here, and given our requirements, that's the right call because..."
- "What's the failure mode here? If this component dies, then..."
- "This is a single point of failure, so..."
- "At our scale this is fine, but at 10x the first thing to break would be..."
- "I'd rather not introduce this until we need it. It adds operational complexity."
- "To make retries safe, this operation needs to be idempotent."
- "We can tolerate eventual consistency here, but not there."
- "Let me sanity-check that with a quick estimate."
- "There are a few ways to do this. Let me compare them quickly, then pick one."

---

## Minimal mental model (keep this)

> **Scale**: stateless servers behind a load balancer, scaled horizontally.
> **Reads**: cache (cache-aside + TTL), CDN, read replicas.
> **Writes**: sharding by a good shard key, queues to absorb spikes.
> **Correctness**: transactions, optimistic locking, idempotency keys.
> **Resilience**: no single points of failure, timeouts, retries with backoff, circuit breakers, graceful degradation.
>
> Name the pattern, then name the trade-off.
