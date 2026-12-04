# Back-of-the-Envelope Math

> **You don't need precise numbers. You need the right order of magnitude, and a conclusion.**

---

## 1. Why bother?

Estimates turn opinions into decisions:

- "Do we need a cache?" → **yes, because we have 50,000 reads per second**
- "Do we need to shard?" → **no, 2 TB over 5 years fits on one machine**
- "Can we store videos in the database?" → **no, it's petabytes**

The interviewer doesn't check your arithmetic. They check whether you **use** the numbers.

---

## 2. Numbers to memorize

### - A. Time

| Fact                     | Exact     | Round it to       |
| ------------------------ | --------- | ----------------- |
| Seconds in a day         | 86,400    | **~100,000** (10⁵) |
| Seconds in a month       | 2,592,000 | **~2.5 million**  |
| Seconds in a year        | 31.5M     | **~30 million**   |

So:

| Per day       | ≈ per second |
| ------------- | ------------ |
| 1 million     | ~12          |
| 10 million    | ~120         |
| 100 million   | ~1,200       |
| 1 billion     | ~12,000      |

**Peak ≈ 2-3x the average.** For events like a flash sale or a big match, peak can be 10x or more.

### - B. Sizes

| Thing                                 | Rough size        |
| ------------------------------------- | ----------------- |
| A character (ASCII)                   | 1 byte            |
| An integer / timestamp (64-bit)       | 8 bytes           |
| A UUID                                | 16 bytes          |
| A short text row (tweet, message, URL) | 200 B - 1 KB     |
| A compressed image                    | 200 KB - 2 MB     |
| 1 minute of 1080p streaming video     | ~40 MB            |

| Multiply                | Gives |
| ----------------------- | ----- |
| 1 KB × 1 million        | 1 GB  |
| 1 KB × 1 billion        | 1 TB  |
| 1 MB × 1 million        | 1 TB  |
| 1 MB × 1 billion        | 1 PB  |

### - C. Latency

| Operation                                  | Roughly    |
| ------------------------------------------ | ---------- |
| Read from memory (RAM)                     | 100 ns     |
| Random read from SSD                       | 100 µs     |
| Round trip inside the same data center     | 0.5 ms     |
| Redis GET over the network                 | under 1 ms |
| Simple indexed database query              | 1-10 ms    |
| HDD seek                                   | 10 ms      |
| Round trip Europe ↔ US                     | ~100 ms    |

The takeaways to say out loud:

- **Memory is ~1,000x faster than SSD**, that's why caches exist.
- **Crossing an ocean costs ~100ms**, that's why CDNs and multi-region deployments exist.

### - D. What one machine can handle

Very rough orders of magnitude for a decent server. Interviewers accept these:

| Component                                  | Roughly                                 |
| ------------------------------------------ | --------------------------------------- |
| Stateless API server (Node, Go, Java)      | 1,000 - 10,000 requests/sec             |
| PostgreSQL / MySQL primary                 | a few thousand to ~10,000+ writes/sec   |
| Same, simple indexed reads                 | tens of thousands/sec                   |
| Redis node                                 | ~100,000 operations/sec                 |
| Kafka cluster                              | hundreds of thousands to millions of messages/sec |
| WebSocket server                           | tens of thousands to hundreds of thousands of open connections |

### - E. Availability ("the nines")

| Availability | Downtime per year | Downtime per month |
| ------------ | ----------------- | ------------------ |
| 99%          | ~3.65 days        | ~7.3 hours         |
| 99.9%        | ~8.8 hours        | ~44 minutes        |
| 99.99%       | ~53 minutes       | ~4.4 minutes       |
| 99.999%      | ~5 minutes        | ~26 seconds        |

🗣️ "Four nines means less than an hour of downtime a year. That rules out any manual failover. It has to be automatic."

---

## 3. The recipe

### - A. QPS

```text
writes/sec = daily active users × writes per user per day ÷ 100,000
reads/sec  = writes/sec × read:write ratio
peak       = average × 2 or 3
```

### - B. Storage

```text
storage per year = writes per day × size per record × 365
```

Then multiply by **3 for replication** if you want to impress, and by the number of years you plan to keep data.

### - C. Bandwidth (only with media)

```text
egress per second = reads per second × average response size
```

---

## 4. A worked example, said out loud

Prompt: "Design Instagram."

> "Let's assume **500 million** daily active users.
>
> Say **10%** of them post one photo a day. That's 50 million posts a day. Divided by 100,000 seconds, that's about **500 writes per second**, maybe **1,500 at peak**.
>
> Each user opens the feed 10 times a day. That's 5 billion feed loads a day, so about **50,000 reads per second** on average, and over 100,000 at peak.
>
> Storage: a photo is about 2 MB after compression, with thumbnails. 50 million × 2 MB is **100 TB per day**, so about **35 PB per year**.
>
> **So what does this tell us?** Three things:
>
> 1. The write rate of metadata is small. A sharded relational database, or even a single primary at first, can handle it.
> 2. Reads are 100x the writes, so the feed must come from a cache. We can't compute it per request.
> 3. Photos are petabytes, so they go to object storage like S3 and are served through a CDN. They never touch our database."

The last part, **"so what does this tell us?"**, is what makes the estimate worth doing.

---

## 5. Tips

- 🧮 **Round everything.** 86,400 → 100,000. 365 → 400 if it helps. Say "roughly" and move on.
- 🗣️ **Do the math out loud.** A silent calculation is a wasted opportunity to show reasoning.
- ⏱️ **Timebox it** to 3-5 minutes. It's a tool, not the goal.
- ❓ **If the interviewer says "skip the estimates"**, skip them. Some do. Just state the scale you assume, and keep going.

---

## Minimal mental model (keep this)

> **1 day ≈ 100,000 seconds. 1 million per day ≈ 12 per second. Peak ≈ 2-3x average.**
>
> **1 KB × 1 billion = 1 TB.** Memory is ~1,000x faster than SSD. An ocean costs ~100ms.
>
> Redis: ~100k ops/sec. Postgres: thousands of writes/sec. API server: thousands of requests/sec.
>
> **Every estimate ends with "so this means..."**
