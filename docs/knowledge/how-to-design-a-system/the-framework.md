# The Framework

> **Same 7 steps, same order, every interview. The structure is what makes you sound senior.**

---

## 1. The 45 minutes at a glance

| #   | Step                           | Time      | What you walk away with                         |
| --- | ------------------------------ | --------- | ----------------------------------------------- |
| 1   | Requirements                   | 5-8 min   | A short list of features + the quality goals    |
| 2   | Back-of-the-envelope estimates | 3-5 min   | QPS, storage, bandwidth, and **one conclusion** |
| 3   | API                            | 3-5 min   | 3-5 endpoints                                   |
| 4   | Data model                     | 3-5 min   | Entities, access patterns, database choice      |
| 5   | High-level design              | 8-10 min  | A diagram that works end to end                 |
| 6   | Deep dives                     | 10-15 min | 2-3 hard parts, solved properly                 |
| 7   | Wrap up                        | 3-5 min   | Bottlenecks, failures, what changes at 10x      |

Write these 7 steps in the corner of the whiteboard at the start. It shows the interviewer you have a plan, and it keeps **you** from jumping around.

### The opening line (memorize it)

> "Before I start drawing, here's how I'd like to approach this. First, I'll clarify the requirements and do some quick estimates. Then I'll define the API and the data model, sketch a high-level design that works, and then we can deep dive into the most interesting parts. Feel free to stop me at any point if you'd like me to focus somewhere specific."

That one sentence buys you a lot of trust, and it's the same in every interview.

---

## 2. Step 1: Requirements

**Goal**: turn a vague prompt ("design Twitter") into a small, concrete problem.

### - A. Functional requirements: what the system does

Pick **3-4 core features** and say out loud what you're leaving out.

> "For the core flow I'll focus on:
>
> 1. posting a tweet
> 2. following users
> 3. viewing the home timeline
>
> I'll treat search, DMs and ads as out of scope, unless you'd like me to include them."

**Saying what's out of scope is a senior move**. It shows you know the system is bigger, and that you're choosing on purpose.

### - B. Non-functional requirements: how well it does it

This is where most of the design decisions come from. Ask about:

| Ask about                       | Sample question to the interviewer                                       |
| ------------------------------- | ------------------------------------------------------------------------ |
| **Scale**                       | "How many daily active users are we designing for?"                      |
| **Read/write ratio**            | "Is this read-heavy? I'd assume people view far more than they post."    |
| **Latency**                     | "What's an acceptable latency for loading the feed? Under 200ms at p99?" |
| **Consistency vs availability** | "Is it OK if a new post shows up for followers a few seconds later?"     |
| **Durability**                  | "Can we ever lose data? For messages or payments, I'd assume never."     |
| **Geography**                   | "Are users global, or mostly in one region?"                             |

If the interviewer says "you decide", **decide out loud and write it down**:

> "I'll assume 100 million daily active users, a 100:1 read-to-write ratio, and that eventual consistency is acceptable for the feed."

### - C. The magic sentence

The most important non-functional decision is usually **consistency vs availability**. Say it like this:

> "For this part I'd favor **availability** over strong consistency. If a like count is off by a few for a second, nobody is hurt. But for the payment itself, I'd favor **consistency**, because a double charge is unacceptable."

Different parts of the same system can make **different choices**. Saying so is exactly what the interviewer wants to hear.

---

## 3. Step 2: Back-of-the-envelope estimates

**Goal**: get rough numbers so that the numbers make your decisions, not your gut.

> "Let me do some quick back-of-the-envelope math, just to get the order of magnitude."

Calculate 3 things:

1. **QPS**: requests per second, average and peak (reads and writes separately)
2. **Storage**: how much data per year
3. **Bandwidth**: only if there's media (images, video)

Then, and this is the part people forget, **end with a conclusion**:

> "So we're at about 1,000 writes per second and 100,000 reads per second. **Writes are easy for a single database primary, but reads are not, so caching will be a core part of this design.**"

An estimate without a conclusion is just arithmetic. See [Back-of-the-Envelope Math](./back-of-the-envelope.md) for the numbers to memorize.

:::tip
Round aggressively. 86,400 seconds in a day becomes 100,000. Nobody cares if it's 1,157 or 1,000 QPS. They care that it's thousands and not millions.
:::

---

## 4. Step 3: API

**Goal**: agree on the contract before building anything behind it.

> "Let me define the API first. It forces us to agree on exactly what the system does."

Keep it to the core endpoints. REST is fine for almost everything:

```text
POST   /v1/tweets                      { text, mediaIds }        → 201 { tweetId }
GET    /v1/feed?cursor=abc&limit=20                              → 200 { tweets, nextCursor }
POST   /v1/users/{userId}/follow                                 → 204
```

Small details that earn points:

- **The user comes from the auth token**, not from the body: "The user ID comes from the JWT, so a client can't post as someone else."
- **Cursor-based pagination** for anything that grows: "I'd use cursor pagination rather than offset, because offset gets slow and skips items when new ones arrive." (See [Offset and Cursor Pagination](../offset-and-cursor-based-pagination.md).)
- **Idempotency key** on anything that must not happen twice (payments, bookings, sending a message): "The client sends an `Idempotency-Key` header, so a retry after a timeout doesn't create a second order."
- **Versioning**: `/v1/`.

If real-time is needed, say which protocol and why (WebSocket, SSE, long polling). See [The Vocabulary](./the-vocabulary.md#7-real-time-communication).

---

## 5. Step 4: Data model

**Goal**: list the entities, then choose a database **from the access patterns**.

> "Let me list the main entities, and more importantly, the access patterns, because the database choice should follow from how we read and write the data."

1. **Entities**: `User`, `Tweet`, `Follow`...
2. **Access patterns**: "get the latest 20 tweets of a user", "get everyone user X follows"...
3. **Database choice**, justified:

| If the access pattern is...                                                      | Lean towards                                  |
| -------------------------------------------------------------------------------- | --------------------------------------------- |
| Relationships, joins, transactions, strong consistency (orders, bookings, money) | **Relational** (PostgreSQL, MySQL)            |
| Simple lookups by key, huge scale, flexible schema                               | **Key-value / document** (DynamoDB, MongoDB)  |
| Massive write throughput, time-ordered data per key (messages, events)           | **Wide-column** (Cassandra, ScyllaDB)         |
| Hot data, counters, sessions, leaderboards                                       | **In-memory** (Redis)                         |
| Full-text search                                                                 | **Search engine** (Elasticsearch, OpenSearch) |
| Files, images, video                                                             | **Object storage** (S3), never the database   |

> "I'd start with PostgreSQL here. The data is relational, we need transactions for bookings, and the write volume we estimated fits comfortably on one primary with read replicas."

**Default to Postgres unless you have a reason not to.** "I chose NoSQL because it scales" is a red flag. "I chose Cassandra because we write 100k messages per second and always read them by conversation ID" is a great answer.

---

## 6. Step 5: High-level design

**Goal**: a diagram that satisfies **every functional requirement**, end to end. Not optimized yet. Just correct.

> "Let me start with the simplest design that satisfies the requirements, and then we'll find the bottlenecks and scale it."

The starting skeleton for almost every system:

```text
client ──► CDN (static assets)
   │
   ▼
load balancer ──► API servers (stateless) ──► cache ──► database
                        │
                        └──► message queue ──► background workers
```

Then **trace a request end to end**, out loud:

> "Let me walk through what happens when a user posts a tweet. The request hits the load balancer, which routes it to one of the stateless API servers. The server validates the token, writes the tweet to the database, publishes a `TweetCreated` event to the queue, and returns 201. Asynchronously, a fan-out worker picks up that event and..."

Tracing a request is the best way to show the design actually works, and it's where you naturally discover what's missing.

:::tip
**Don't start with microservices**. Draw logical services (Post Service, Feed Service) as boxes if it helps to explain, but say: "These could start as modules in one deployable, and be split out when the teams or the scale require it."
:::

---

## 7. Step 6: Deep dives

**Goal**: show depth. This is the part that separates senior from mid-level.

Don't wait to be asked. **Propose** the deep dives yourself:

> "I think the 3 most interesting parts of this design are the fan-out for celebrities, the cache strategy for the timeline, and pagination. I'd like to start with the fan-out, since I think it's the hardest part, unless you'd prefer a different one?"

For each deep dive, use the same mini-structure:

1. **The problem**: "With 50 million followers, a single tweet becomes 50 million writes."
2. **Options**: 2-3 approaches, each with a trade-off.
3. **Decision**: "I'd go with the hybrid approach, because..."
4. **What it costs us**: "The price is more complexity in the read path."

**Options → trade-offs → decision** is the pattern. Never present a single option as if it's the only one.

---

## 8. Step 7: Wrap up

**Goal**: show you think like someone who'll be paged at 3am.

Cover a few of these, briefly:

- **Bottlenecks**: "The first thing to break at 10x would be..."
- **Single points of failure**: "Redis is a single point of failure here. I'd run it with replicas and automatic failover."
- **Failure scenarios**: "If the payment provider is down, we keep the seat held and retry, with a circuit breaker so we don't hammer them."
- **Monitoring**: "I'd track p99 latency, error rate, and queue lag, with alerts on each."
- **Evolution**: "For v2, I'd add a search index fed by change data capture."

### The closing line (memorize it)

> "To summarize: we have a design that handles the core requirements, scales reads with caching and replicas, handles the hardest part with [your deep dive], and degrades gracefully when [component] fails. If we had more time, I'd look at [next topic]. Is there an area you'd like me to go deeper on?"

---

## 9. Habits during the whole interview

- 🗣️ **Think out loud**. Silence is the worst thing in a design interview. Even "I'm weighing two options here, let me think about the trade-off for a second" is better than 30 seconds of quiet.
- ✅ **Check in every few minutes**: "Does this make sense so far?" / "Is this the level of detail you're looking for?"
- 🎯 **Follow the interviewer's hints**. If they ask "what about consistency here?", that's not small talk, **that's the deep dive they want**.
- 🔢 **Justify with numbers**: "...because we only have 50 writes per second" beats "...because it should be fine".
- ⚖️ **"It depends" is fine, only when followed by "on X, and here's how I'd decide"**.
- 🏷️ **Name the pattern**: say "cache-aside", "fan-out on write", "optimistic locking", "idempotency key". Named patterns sound like experience.

---

## 10. Common mistakes

| Mistake                                                     | Instead                                                     |
| ----------------------------------------------------------- | ----------------------------------------------------------- |
| Starting with "I'd use Kafka, Kubernetes and microservices" | Start with requirements. Technology comes last.             |
| Designing for 1 billion users from minute one               | Start simple, then say what breaks and how you'd evolve it. |
| Spending 20 minutes on requirements                         | Timebox. Make assumptions, write them down, move on.        |
| A single option for every decision                          | Options → trade-offs → decision.                            |
| "This is the best database"                                 | "This fits our access pattern better, at the cost of X."    |
| Ignoring failure                                            | For every box, ask yourself: what if it dies?               |
| Drawing silently                                            | Narrate every box as you draw it.                           |

---

## Minimal mental model (keep this)

1. **Requirements** → scope it, and say what's out of scope.
2. **Estimates** → rough numbers, ending with a conclusion.
3. **API** → the contract.
4. **Data model** → access patterns first, database second.
5. **High-level design** → simplest thing that works, traced end to end.
6. **Deep dives** → propose them yourself: problem, options, trade-offs, decision.
7. **Wrap up** → bottlenecks, failures, monitoring, what's next.

Think out loud, check in often, and name the patterns.
