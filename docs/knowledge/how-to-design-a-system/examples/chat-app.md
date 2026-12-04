# Design a Chat App

> **Archetype: real-time.** The core skills: persistent connections, routing messages between servers, ordering, delivery guarantees, and presence.

Prompt: _"Design WhatsApp / Messenger."_

---

## 1. Requirements

### Functional

1. 1:1 messaging
2. Group chats (up to a few hundred members)
3. Message status: sent ✓, delivered ✓✓, read
4. Online / last seen (presence)
5. Message history, synced across devices
6. Offline users get a push notification, and receive the messages when they come back

**Out of scope**: voice and video calls, end-to-end encryption details (I'll mention where it fits), media (it would follow the same upload pattern as the [Video Platform](./video-platform.md)).

### Non-functional

- **Scale**: 100 million daily active users
- **Low latency**: a message is delivered in under ~500ms when both users are online
- **No message loss, ever**: durability is non-negotiable
- **Ordering**: messages within a conversation appear in the same order for everyone
- **Highly available**

🗣️ "Two things matter most: **messages are never lost**, and **order is preserved within a conversation**. Global ordering across conversations doesn't matter, and that's what makes this scalable."

---

## 2. Estimates

```text
messages:     100M users × 40 messages per day = 4B per day ≈ 46,000 per second (peak ~100,000+)
storage:      4B × 200 bytes                    ≈ 800 GB per day ≈ 300 TB per year
connections:  ~30% of users online at peak      ≈ 30M concurrent connections
              at ~50,000 connections per server ≈ 600 gateway servers
```

🗣️ "Three conclusions. **100k writes per second** of append-only data is beyond a single relational primary, and the pattern is 'append and read by conversation', which points to a **wide-column store like Cassandra**. **30 million open connections** means a dedicated, horizontally scaled gateway tier. And 300 TB per year means we'll need a retention or tiering policy."

---

## 3. API

Two channels:

**REST** for everything that isn't real-time:

```text
GET  /v1/conversations                                  → list with last message
GET  /v1/conversations/{id}/messages?before=seq&limit=50 → history (pagination)
POST /v1/conversations                                  → create group
```

**WebSocket** for real-time, with small JSON frames:

```text
client → server   { type: "send", clientMsgId, conversationId, text }
server → client   { type: "ack", clientMsgId, seq, serverTs }       ← "sent ✓"
server → client   { type: "message", conversationId, seq, from, text }
client → server   { type: "delivered", conversationId, seq }        ← "delivered ✓✓"
client → server   { type: "read", conversationId, seq }
```

🗣️ "Chat is **bidirectional** and **latency-sensitive**, so I'd use **WebSockets** for the real-time path, and plain REST for history and management. Long polling would work as a fallback, but it's heavier on the server."

Notice the `clientMsgId`: a UUID generated on the phone. It's the **idempotency key** for sending, see deep dive B.

---

## 4. Data model

```text
messages        (Cassandra)
  partition key:   conversation_id
  clustering key:  seq DESC
  columns:         message_id, sender_id, text, created_at

conversations   (Postgres)  conversation_id, type (direct / group), created_at
members         (Postgres)  conversation_id, user_id, last_read_seq, joined_at

inbox / sync    per user:   last delivered seq per conversation
```

🗣️ "Messages are partitioned by **conversation ID**, and sorted by **sequence number** inside the partition. Loading a chat is a **single-partition range read**, which is exactly what Cassandra is good at. Conversation metadata and memberships are small and relational, so they stay in Postgres."

---

## 5. High-level design

```text
 Alice's phone                                                       Bob's phone
      │ WebSocket                                                         ▲ WebSocket
      ▼                                                                   │
┌─────────────┐     ┌──────────────┐     ┌───────────────┐     ┌─────────────┐
│ Gateway  A  │ ──► │ Chat Service │ ──► │ Message Store │     │ Gateway  B  │
│ (stateful)  │     │              │     │  (Cassandra)  │     │ (stateful)  │
└─────────────┘     └──────┬───────┘     └───────────────┘     └──────▲──────┘
                           │                                          │
                           │ where is Bob?  ┌────────────────────┐    │
                           ├──────────────► │ Session Registry   │    │
                           │                │ (Redis: user →     │    │
                           │                │  gateway server)   │    │
                           │                └────────────────────┘    │
                           │                                          │
                           ├──── pub/sub: "deliver to Bob" ───────────┘
                           │
                           └──── Bob offline? ──► Push Notification Service (APNs / FCM)
```

Tracing a message:

> "Alice sends 'hi' over her WebSocket to Gateway A. The gateway forwards it to the Chat Service, which assigns the next sequence number for the conversation and **persists the message first**. Only then does it ACK back to Alice, and her phone shows one checkmark. Then the Chat Service looks up Bob in the session registry: he's connected to Gateway B. It publishes the message to Gateway B, which pushes it down Bob's socket. Bob's phone ACKs, and Alice gets the second checkmark. If Bob isn't connected anywhere, we send a push notification instead, and he'll fetch the message when he reconnects."

🗣️ "The key rule: **persist before acknowledging**. Once Alice sees the checkmark, the message is durable, even if every server crashes right after."

---

## 6. Deep dives

### - A. Routing between gateways

**The problem**: Alice is connected to gateway server 17, Bob to server 342. A WebSocket is a connection to **one specific server**. How does the message get from one to the other?

- **Session registry**: when Bob connects, Gateway B writes `user:bob → gateway-342` in Redis, with a TTL refreshed by heartbeats. When he disconnects, it's removed (or it expires).
- **Delivery**: the Chat Service publishes to a **pub/sub channel** for gateway-342 (Redis pub/sub, or a message broker). Each gateway subscribes only to its own channel.
- **Multiple devices**: the registry maps a user to a **set** of connections (phone + laptop), and we deliver to all of them.

🗣️ "Gateways are **stateful**, they hold the connections, but they hold **no business logic**. A **session registry** maps users to gateways, and we route through **pub/sub**. That keeps the gateway tier dumb and horizontally scalable."

The load balancer in front of the gateways must support long-lived connections (L4, or L7 with WebSocket support), and new connections go to the least-loaded gateway.

### - B. Ordering & delivery guarantees

**Ordering**:

- ❌ **Don't use client timestamps**. Phone clocks are wrong all the time.
- ❌ Server wall-clock time across many servers isn't reliable either.
- ✅ **A sequence number per conversation**, assigned by the server when the message is persisted (for example, an atomic `INCR` on `seq:{conversationId}` in Redis, or a counter owned by the conversation's partition).

**Delivery: at-least-once + deduplication**:

- The phone **retries** sending until it gets an ACK. A retry after a lost ACK would create a duplicate.
- So the server **deduplicates by `clientMsgId`**: if it already has that ID, it returns the existing ACK instead of storing it twice.
- Same on the receiving side: the client ignores a message whose `seq` it already has.

🗣️ "We get **at-least-once delivery** with retries, and make it **effectively exactly-once** with an **idempotency key**: the client generates a message ID, and the server dedupes on it. Ordering comes from a **per-conversation sequence number**, never from client clocks."

**Sync on reconnect** (this is how no message is ever lost):

```text
Bob reconnects:  "for conversation 42, the last seq I have is 1,203"
Server:          "here are 1,204 to 1,219"
```

🗣️ "The **sequence number doubles as a sync cursor**. On reconnect, the client says the last seq it has per conversation, and the server sends the gap. Real-time push is the fast path. Sync is the safety net."

### - C. Group chats

- **Small groups** (up to a few hundred): **fan-out on write** to members. Store the message **once** in the conversation's partition, then deliver to each online member's gateway. Members are looked up from the `members` table (cached).
- **Huge channels** (thousands+, like Slack or Telegram channels): don't push to everyone. Push a lightweight "channel X has new messages" signal only to users who have it open, and let clients **pull**.

🗣️ "Messages are **stored once per conversation**, not once per recipient. The fan-out is only for **delivery**, and for very large channels we switch to a **pull model**, same idea as celebrities in a news feed."

### - D. Presence (online / last seen)

- Each client sends a **heartbeat** every ~30 seconds. The gateway updates `presence:{userId}` in Redis with a TTL of ~60 seconds. No heartbeat → the key expires → offline. "Last seen" = when it expired.
- **Don't broadcast every presence change to every contact**. That's a fan-out storm (one user with 500 contacts going online and offline all day). Instead, a client **subscribes** to the presence of the users currently on its screen, and only those updates are pushed.

🗣️ "Presence is **ephemeral** and **eventually consistent**, so it lives in Redis with a TTL driven by heartbeats. We only push presence for the conversations the user is actually looking at, to avoid a fan-out storm."

---

## 7. Wrap up: bottlenecks & failures

| What fails                    | What happens                                                                                                    |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **A gateway server dies**     | Its ~50k clients reconnect to other gateways, with **exponential backoff and jitter**, so they don't stampede. On reconnect, they sync the gap by seq. No message is lost, because messages were persisted before being ACKed. |
| **Bob is offline**            | The message is stored. A push notification goes out through APNs / FCM. He syncs when he opens the app.        |
| **Cassandra node dies**       | Data is replicated (replication factor 3). Writes and reads at `QUORUM` keep working with one node down.        |
| **Session registry is stale** | Delivery to the wrong gateway fails. The Chat Service falls back to a push notification, and the client's sync on reconnect catches it. |

**Storage growth**: 300 TB per year. Keep recent months on fast storage, move older messages to cheaper tiers, or (like WhatsApp) delete from the server once delivered to all devices.

**End-to-end encryption** fits in without changing the architecture: the server stores and routes **encrypted blobs** it can't read. Only the clients have the keys.

---

## 8. Variations the interviewer may throw

- **"Live comments on a live stream?"** → Same real-time archetype, but a huge one-to-many room. Don't store-and-deliver per user. Gateways subscribe to the room's channel, and you sample or rate-limit comments when the room is huge.
- **"Typing indicators?"** → Ephemeral, fire-and-forget over the WebSocket, never persisted. Losing one is fine.
- **"Why not just HTTP polling?"** → "30 million clients polling every 2 seconds is 15 million requests per second, mostly answering 'nothing new'. A persistent connection is far cheaper at this scale."

---

## Lines to say (keep this)

> "**WebSockets** for the real-time path, REST for history. The **gateway tier is stateful** but holds **no business logic**."
>
> "A **session registry** in Redis maps users to gateways, and we route between gateways with **pub/sub**."
>
> "**Persist before acknowledging**: once the sender sees a checkmark, the message is durable."
>
> "**At-least-once delivery** plus **deduplication by a client-generated message ID** gives us effectively exactly-once."
>
> "Ordering comes from a **per-conversation sequence number**, never from client clocks. The same number is the **sync cursor** on reconnect."
>
> "Messages are **partitioned by conversation ID** in Cassandra, so loading a chat is a **single-partition range read**."
>
> "Presence is **ephemeral**: heartbeats + TTL in Redis, pushed only to who's looking."
