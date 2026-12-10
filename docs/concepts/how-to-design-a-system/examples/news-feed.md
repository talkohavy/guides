# Design a News Feed

> **Archetype: fan-out.** The core skills: fan-out on write vs fan-out on read, the celebrity problem, timeline caching, and cursor pagination.

Prompt: _"Design the home timeline of Twitter / Instagram. Users follow other users, and see their posts in a feed."_

---

## 1. Requirements

### Functional

1. A user can create a post (text, optionally with media)
2. A user can follow / unfollow other users
3. A user sees a **home feed**: posts from the people they follow, newest first
4. The feed is paginated (infinite scroll)

**Out of scope**: ranking with machine learning (we'll do reverse-chronological), ads, comments, search. I'll mention where ranking would plug in.

### Non-functional

- **Scale**: 200 million daily active users
- **Read-heavy**: people scroll far more than they post
- **Fast feed loads**: under 200ms at p99
- **Eventual consistency is fine**: a post appearing for followers a few seconds later is acceptable
- **Highly available**: an empty feed is a terrible experience

🗣️ "This is a read-heavy system where **availability matters more than consistency**. If a post shows up 5 seconds late, nobody notices. If the feed doesn't load, everybody notices."

---

## 2. Estimates

```text
feed reads:   200M users × 5 feed loads per day = 1B per day  ≈ 12,000 per second (peak ~30,000)
posts:        say 25% post once a day           = 50M per day ≈ 600 per second    (peak ~1,500)

average followers: 200
fan-out:      600 posts/sec × 200 followers     ≈ 120,000 timeline inserts per second

storage (posts):    50M × 1 KB = 50 GB per day ≈ 18 TB per year (media goes to object storage)
```

🗣️ "Two conclusions. First, we **can't build the feed at read time** with a big query, 30,000 times a second. We need precomputed timelines. Second, precomputing means **120,000 cache writes per second**, which is fine for a Redis cluster, but tells us the **fan-out is the hard part** of this design."

---

## 3. API

```text
POST   /v1/posts                          { text, mediaIds }   → 201 { postId }
POST   /v1/users/{userId}/follow                               → 204
DELETE /v1/users/{userId}/follow                               → 204
GET    /v1/feed?cursor=...&limit=20                            → 200 { posts, nextCursor }
```

🗣️ "The feed uses **cursor-based pagination**. The cursor is the ID of the last post seen. With offsets, new posts arriving at the top would shift everything and cause duplicates while scrolling."

See [Offset and Cursor Pagination](../../offset-and-cursor-based-pagination.md).

---

## 4. Data model

```text
users      (user_id PK, name, avatar_url, follower_count, ...)
posts      (post_id PK, author_id, text, media_urls, created_at)
follows    (follower_id, followee_id, created_at)
             PK (follower_id, followee_id)
             index on (followee_id, follower_id)   ← "who follows X?" for fan-out
```

Plus, the important one, **not in the database**:

```text
timeline:{user_id}  →  Redis sorted set of post IDs, newest first, capped at ~800
```

Access patterns:

1. **Get a user's feed** → read their timeline from Redis (hot path)
2. **Get all followers of X** → needed for fan-out
3. **Get recent posts of X** → needed for the pull model (see deep dive)

**Post IDs are Snowflake-style**: 64-bit, roughly ordered by time. So "newest first" is just "highest ID first", and the cursor is a post ID.

🗣️ "Posts and follows live in a relational database, sharded by user ID once we outgrow one primary. The timelines themselves are a **derived, precomputed view** in Redis. If we lose them, we can rebuild them."

---

## 5. High-level design

```text
                ┌──────────────┐     ┌─────────┐
POST /posts ──► │ Post Service │ ──► │ Posts DB│
                └──────┬───────┘     └─────────┘
                       │ PostCreated event
                       ▼
                 ┌───────────┐      ┌──────────────────┐      ┌──────────────────┐
                 │   Queue   │ ───► │ Fan-out Workers  │ ───► │ Timeline Cache   │
                 └───────────┘      │ (get followers,  │      │ (Redis, per user)│
                                    │  push post ID)   │      └────────▲─────────┘
                                    └──────────────────┘               │
                                                                       │ post IDs
                ┌──────────────┐                                       │
GET /feed ────► │ Feed Service │ ──────────────────────────────────────┘
                └──────┬───────┘
                       │ hydrate IDs → full posts
                       ▼
               Post cache + User cache (multi-get)
```

Tracing a post:

> "Alice posts. The Post Service saves it in the Posts DB and publishes a `PostCreated` event, then returns 201 right away. Alice doesn't wait for the fan-out. A fan-out worker consumes the event, fetches Alice's followers, and pushes the post ID into each follower's timeline in Redis."

Tracing a feed read:

> "Bob opens the app. The Feed Service reads the top 20 post IDs from `timeline:bob`, then **hydrates** them: a single multi-get to the post cache for the content, and to the user cache for author names and avatars. It returns the posts and a cursor. That's 2-3 cache round trips, well within 200ms."

---

## 6. Deep dives

### - A. Fan-out on write vs fan-out on read (the main event)

**Fan-out on write (push)**: when someone posts, push it into every follower's timeline right away.

- ✅ Reading the feed is a single cache lookup. Super fast.
- ❌ A user with 50 million followers → **50 million writes for one post**. That's the **celebrity problem**.
- ❌ Wasted work for followers who never log in.

**Fan-out on read (pull)**: store nothing per user. When Bob opens his feed, fetch the recent posts of everyone he follows, and merge them.

- ✅ Posting is cheap, no matter how many followers.
- ❌ Reading is expensive: following 500 people means 500 lookups and a merge, 30,000 times per second.

**Hybrid (the answer)**:

- **Regular users** (most people): **push**. Their posts are fanned out to followers' timelines.
- **Celebrities** (say, over 100k followers): **pull**. Their posts are not fanned out.
- At read time, the Feed Service takes the precomputed timeline, **merges in recent posts from the few celebrities** Bob follows, and sorts by ID.

```text
Bob's feed = timeline:bob (pushed)  ∪  recent posts of celebrities Bob follows (pulled)
```

🗣️ "I'd use a **hybrid fan-out**. Fan-out on write for regular users, because it makes reads a single lookup. Fan-out on read for celebrities, to avoid writing to millions of timelines for one post. At read time we merge both, and since the number of celebrities a user follows is small, the merge is cheap."

Extra optimization worth mentioning:

🗣️ "We can also **skip inactive users** in the fan-out. If someone hasn't logged in for 30 days, we don't maintain their timeline. When they come back, we rebuild it with a pull."

### - B. The timeline cache

- **Structure**: a Redis sorted set per user, score = post ID (which is time-ordered). `ZADD` to insert, `ZREVRANGEBYSCORE` with the cursor to paginate.
- **Store only IDs**, not the posts. A post is stored once in the post cache, not copied into thousands of timelines. Edits and deletes only touch one place.
- **Cap the size** at ~800 IDs per user. Nobody scrolls further. Older pages fall back to a pull from the database.
- **Memory**: 200M users × 800 IDs × 8 bytes ≈ **1.3 TB**. Sharded across a Redis cluster by user ID, a few dozen nodes.
- **Idempotent fan-out**: `ZADD` of the same post ID twice is a no-op. So if a worker crashes and the event is redelivered, nothing breaks.

🗣️ "Timelines store **only post IDs**, and we **hydrate** at read time with a multi-get. That keeps memory small, and a post edit or delete is reflected everywhere instantly."

### - C. Counters (likes, followers)

A viral post gets 10,000 likes per second. `UPDATE posts SET likes = likes + 1` on one row is a hot row and a lock fight.

- Increment a counter in Redis (`INCR`), and flush to the database every few seconds (**write-behind**).
- For extreme cases, split one counter into N sub-counters (`likes:post123:0..9`) and sum them on read.

🗣️ "Like counts are **eventually consistent**. We increment in Redis and batch the writes to the database, because nobody needs an exact like count in real time."

### - D. Where ranking would plug in

🗣️ "If we wanted a ranked feed instead of chronological, the timeline becomes a **candidate set**. The Feed Service fetches a few hundred candidates, a ranking service scores them, and we return the top 20. The rest of the architecture stays the same."

---

## 7. Wrap up: bottlenecks & failures

| What fails                     | What happens                                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------------ |
| **Fan-out workers lag**        | New posts appear in feeds later. The queue absorbs the spike. Alert on queue lag, autoscale workers on queue depth. |
| **A Redis timeline node dies** | Those users' timelines are rebuilt from a pull (recent posts of who they follow). Slower for a moment, still correct. |
| **Posts DB slow**              | Feed reads barely notice: they're served from caches. Posting slows down.                        |
| **Unfollow**                   | Remove the followee's posts from the timeline lazily, or filter them at read time.              |
| **Delete a post**              | Delete it from the post store. Hydration skips IDs that no longer exist. No need to touch millions of timelines. |

At 10x: shard the Posts DB by author ID, put the hot post cache in front of everything, and add more fan-out workers.

---

## 8. Variations the interviewer may throw

- **"What about a notifications system?"** → Same archetype: an event fanned out to many users, with a per-user inbox. Add per-user preferences and channel workers (push, email, SMS).
- **"A celebrity posts, how fast do followers see it?"** → "Immediately on their next refresh, because celebrity posts are pulled at read time. No fan-out delay at all."
- **"How do you show new posts at the top while scrolling?"** → "The client polls `GET /feed?since=latestId` every 30 seconds, or we push a 'new posts' signal over SSE, and the user taps to load."

---

## Lines to say (keep this)

> "Read-heavy, and **availability over consistency**: a post appearing a few seconds late is fine."
>
> "We **precompute timelines** in Redis, because we can't build a feed with a big query 30,000 times per second."
>
> "**Hybrid fan-out**: **fan-out on write** for regular users, **fan-out on read** for celebrities, merged at read time. That solves the **celebrity problem**."
>
> "Timelines store **only IDs**, and we **hydrate** with a **multi-get**."
>
> "Fan-out is **asynchronous** through a queue, and **idempotent**, because `ZADD` of the same ID twice is a no-op."
>
> "**Cursor-based pagination** with **Snowflake IDs**, which are time-ordered."
>
> "Timelines are a **derived view**: if we lose them, we **rebuild** them."
