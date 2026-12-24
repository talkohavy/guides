# NATS - JetStream

## 1. Why JetStream?

Core NATS **stores nothing**, not on disk and not in memory: a message is delivered to whoever is subscribed right now, and that's it. If a subscriber is down, it misses the message, and it's gone forever.

**JetStream** is the part of NATS that **stores messages durably**. Messages are written to disk (the NATS servers' disks), replicated across servers, and stay there until a consumer confirms it has processed them. It's built into the same server, and turned on with `--jetstream`.

```text
publisher ── "orders.created" ──► Stream "ORDERS" (on disk, replicated)
                                  [1] [2] [3] [4] [5] ...
                                           │
                       ┌───────────────────┴───────────────────┐
                       ▼                                       ▼
             consumer "billing"                     consumer "analytics"
             (its own position, acks, retries)      (its own position, acks, retries)
```

If you know Kafka: a **stream** is like a topic, and a **consumer** is like a consumer group, except the server tracks each message's acknowledgement, not just an offset.

## 2. The concepts

**Stream**: stores messages published to a set of subjects.

- `subjects`: which subjects it captures, wildcards allowed (`orders.>`). The publisher just publishes to `orders.created` as usual, and the stream catches it.
- **Limits**: how long and how much to keep: `max_age`, `max_bytes`, `max_msgs`. Always set at least one.
- `retention`: when messages are deleted:
  - `limits` (default): when a limit is hit. Messages stay even after they're consumed, so new consumers can replay history.
  - `workqueue`: as soon as a consumer acks it. See [Work queues](#8-work-queues).
  - `interest`: once every consumer has acked it.
- `storage`: `file` (durable) or `memory` (fast, lost on restart). A memory stream is still a stream, with acks, consumers and `js.publish()`. Don't confuse it with Core NATS, which doesn't keep messages anywhere.
- `num_replicas`: how many servers keep a copy. 3 in production.

**Consumer**: a cursor over a stream, with its own position and acknowledgements.

- **Durable** (has a name, remembered across restarts) or **ephemeral** (gone when unused).
- **Pull** (your code asks for messages, recommended) or **push** (the server pushes them).
- `filter_subject`: read only part of the stream, like `orders.created`.
- `ack_policy: explicit`: each message must be acked.
- `ack_wait`: how long the server waits for an ack before redelivering.
- `max_deliver`: how many times to try before giving up.

**Acknowledgements**: what a consumer says about each message:

| Call          | Meaning                                                    |
| ------------- | ---------------------------------------------------------- |
| `m.ack()`     | Done, don't send it again                                  |
| `m.nak(ms)`   | Failed, redeliver it (optionally after a delay)            |
| `m.term()`    | Never redeliver this one: it's poison, retrying won't help |
| `m.working()` | Still on it, reset the `ack_wait` timer (for long jobs)    |

## 3. Create a stream

```js title="src/jetstream/setup.js"
import { nanos } from '@nats-io/transport-node';
import { RetentionPolicy, StorageType, jetstreamManager } from '@nats-io/jetstream';
import { nc } from '../nats.js';

const jsm = await jetstreamManager(nc);

await jsm.streams.add({
  name: 'ORDERS',
  subjects: ['orders.>'],
  storage: StorageType.File,
  retention: RetentionPolicy.Limits,
  max_age: nanos(7 * 24 * 60 * 60 * 1000), // keep 7 days
  duplicate_window: nanos(2 * 60 * 1000), // dedupe window, see below
  num_replicas: 1, // 3 in production
});
```

- **Durations are in nanoseconds.** `nanos(ms)` converts from milliseconds.
- Calling `add()` again with the **same** config succeeds, so it's safe to run on every deploy. A **different** config fails. Use `jsm.streams.update()` to change it.

## 4. Publishing to a stream

### - A. `nc.publish()` vs. `js.publish()`

A stream stores **every** message published to its subjects, no matter how it was sent. Even a plain `nc.publish('orders.created', ...)` lands in the `ORDERS` stream: the stream listens on the subject, and doesn't care which function sent the message.

So the difference between the two calls is **what you get back**:

|                                                            | `nc.publish()`          | `js.publish()`                                        |
| ---------------------------------------------------------- | ----------------------- | ----------------------------------------------------- |
| Is stored if a stream captures the subject?                | Yes                     | Yes                                                   |
| Waits for the stream to confirm?                           | **No**, fire-and-forget | **Yes**, returns `{ stream, seq, duplicate }`         |
| You find out if storing failed (server down, stream full)? | No                      | Yes, it throws                                        |
| Deduplication with `msgID`                                 | No                      | Yes                                                   |
| Sending to a subject that no stream captures               | Works: plain Core NATS  | **Fails**: nobody confirms it (see the warning below) |

The rule:

- **The subject belongs to a stream** → `js.publish()`. With `nc.publish()` the message is _probably_ stored, but if it isn't, you'll never know. That defeats the point of having a stream.
- **The subject has no stream** (requests, live updates, cache invalidation) → `nc.publish()`. `js.publish()` would just fail in 100% of such cases.

Receiving works the same way: `nc.subscribe('orders.created')` still sees new messages live, even though the stream also stores them. A JetStream consumer reads them **from the stream**, with acks and redelivery.

### - B. Publish with an acknowledgement

`js.publish()` waits until the stream has **stored** the message, and returns where it was stored:

```js title="src/jetstream/publisher.js"
import { jetstream } from '@nats-io/jetstream';
import { nc } from '../nats.js';

const js = jetstream(nc);

const ack = await js.publish('orders.created', JSON.stringify(order), { msgID: order.id });
// { stream: 'ORDERS', seq: 1, duplicate: false }
```

### - C. Deduplication with `msgID`

If you publish twice with the same `msgID` within the stream's `duplicate_window`, the second one is **not stored again**:

```text
first publish  → { stream: 'ORDERS', seq: 1, duplicate: false }
second publish → { stream: 'ORDERS', seq: 1, duplicate: true }    ← same seq, not stored twice
```

That makes retries safe: if a publish times out and you retry it, you won't get a duplicate order.

:::warning
Remember how we created a stream?

```ts
const jsm = await jetstreamManager(nc);

await jsm.streams.add({
  name: 'ORDERS',
  subjects: ['orders.>'],
});
```

It captures `orders.>`, and nothing else. If you publish to a subject that **no stream captures**, for example `order.created` (a typo: "order", not "orders"), `js.publish()` fails with:

```text
jetstream is not enabled
```

Don't go checking the server: JetStream is running fine. `js.publish()` is a request under the hood, waiting for a stream to confirm. No stream listens to `order.created`, so nobody answers, and the client reports that as "JetStream isn't there".

When you see this error, compare the subject you published to with your streams' subjects (`nats stream info ORDERS` shows them). It's almost always a typo, or a new subject that needs to be added to a stream.
:::

## 5. Create a durable consumer

### - A. What a consumer is

A stream only **stores** messages. To **read** them, you need a consumer: an object that lives **on the NATS server** and remembers, for one reader:

- **where it is** in the stream (which messages it has already been given)
- **which messages are still waiting for an ack**, and when each one should be redelivered
- **its rules**: which subjects it reads, how many retries, how long to wait for an ack

Because all of that is on the server, your workers stay stateless. A worker can crash, restart, or be scaled to 10 copies, and the consumer still knows exactly what's done and what isn't.

A stream can have **many consumers**, each with its own position. `billing` and `analytics` both read the `ORDERS` stream, and each gets **every** message, independently. A slow `analytics` doesn't hold back `billing`.

A **durable** consumer has a name, and keeps existing when nobody is reading from it. That's what you want for a service. The alternative, an ephemeral consumer, is deleted automatically after it's been unused for a while.

### - B. Create it

Creating a consumer is a **setup step**, like creating the stream. Do it once, in a setup script or at service startup. The workers then attach to it by name, which is covered by the next section.

```js title="src/jetstream/setup.js"
import { AckPolicy, DeliverPolicy } from '@nats-io/jetstream';

await jsm.consumers.add('ORDERS', {
  durable_name: 'billing',
  filter_subject: 'orders.created',
  ack_policy: AckPolicy.Explicit,
  ack_wait: nanos(30_000), // redeliver if not acked within 30s
  max_deliver: 5, // give up after 5 attempts
  max_ack_pending: 1000, // at most 1,000 unacked messages out at once
  deliver_policy: DeliverPolicy.All, // start from the first message in the stream
});
```

**This call is idempotent.** If `billing` already exists with the same config, nothing happens: no error, no second consumer, and its position isn't reset. So it's safe to run on every startup, even from several instances at once. It fails only if the config is **different** from the existing one (see [Changing a consumer later](#--d-changing-a-consumer-later)).

### - C. The options, one by one

**`durable_name`**: the consumer's name. Every worker that uses the name `billing` **shares** this consumer, and each message goes to only one of them. That's how you scale a consumer: run more workers with the same name.

**`filter_subject`**: which part of the stream to read. The `ORDERS` stream captures `orders.>`, but billing only cares about `orders.created`. Without a filter, **the consumer reads every subject in the stream**. For several subjects, use `filter_subjects: ['orders.created', 'orders.paid']`.

**`ack_policy`**: how messages are acknowledged:

| Policy               | Meaning                                                                                       |
| -------------------- | --------------------------------------------------------------------------------------------- |
| `AckPolicy.Explicit` | Every message must be acked on its own. **Use this one.**                                     |
| `AckPolicy.All`      | Acking message 50 also acks everything before it. Only safe if you process strictly in order. |
| `AckPolicy.None`     | No acks. A message counts as done the moment it's sent. Fast, but a crash loses it.           |

**`ack_wait`**: how long the server waits for an ack before it assumes the worker died, and redelivers the message. Pick something comfortably longer than the slowest normal processing time. Too short, and messages get processed twice while the first attempt is still running. Too long, and a crashed worker's messages sit stuck until it expires. For jobs that occasionally run long, call `m.working()` to reset the timer.

**`max_deliver`**: the maximum number of delivery attempts, including the first one. After that, the server stops redelivering that message. It doesn't delete it from the stream, the consumer just skips it. Without this limit, a message that always fails (a "poison message") is retried forever.

**`backoff`**: instead of one fixed `ack_wait`, a list of delays, one per retry:

```js
max_deliver: 4,
backoff: [nanos(1_000), nanos(10_000), nanos(60_000)], // retry after 1s, then 10s, then 60s
```

`max_deliver` must be **larger** than the number of backoff values, or the server rejects the config. In a test with `backoff: [200ms, 400ms, 800ms]` and a worker that never acked, the redeliveries came at 205 ms, 606 ms and 1,408 ms. Each gap matches the backoff list.

**`max_ack_pending`**: how many messages can be **out at the same time without an ack**, across **all** workers sharing the consumer. When the limit is reached, the server stops handing out new messages until some are acked. It's the consumer's main brake. The default is 1,000. Lower it if each message is expensive (calling a payment provider), so a burst can't send 1,000 charges in flight at once.

**`deliver_policy`**: where a **new** consumer starts reading:

| Policy                                                               | Starts from                                                                                                         |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `DeliverPolicy.All` (default)                                        | The first message still in the stream                                                                               |
| `DeliverPolicy.New`                                                  | Only messages published **after** the consumer was created                                                          |
| `DeliverPolicy.Last`                                                 | The last message in the stream                                                                                      |
| `DeliverPolicy.LastPerSubject` + a `filter_subject`                  | The last message of **each** subject: "the current state of everything". The filter is required, `'orders.>'` works |
| `DeliverPolicy.StartSequence` + `opt_start_seq: 1500`                | A specific stream sequence number                                                                                   |
| `DeliverPolicy.StartTime` + `opt_start_time: '2026-12-01T00:00:00Z'` | A point in time                                                                                                     |

The starting point applies **only once**, when the consumer is created. After that, the consumer continues from its own position, even after every worker restarts.

For example, say the `ORDERS` stream already holds messages 1 to 100, and you create `billing` with `DeliverPolicy.All`:

1. **The consumer is created.** It has no position yet, so the server uses the policy: `All` means start at message 1.
2. **Workers process and ack messages 1 to 60.** The server records that `billing` is done up to 60.
3. **All the workers go down**, maybe because of a deploy or maybe a crash, and in the meantime, messages 101 to 120 are published.
4. **The workers come back** and attach to `billing` by name. They continue from **message 61**, not from message 1, even though the policy says `All`.

The workers restarted, but the consumer didn't. It lives on the NATS server, along with its position. That clears up two common worries:

- **"If I set DeliverPolicy option to `All`, will every deploy reprocess the whole stream?"** No. `All` only applied when the consumer was created.
- **"If I set DeliverPolicy option to `New`, will I miss messages published while my workers were down?"** No. `New` only skips what was published before the consumer was **created**. Messages 101 to 120 would still be waiting.

Messages that were handed to a worker but not acked before it went down are delivered again after `ack_wait`, so a few may be processed twice.

If you **delete** the consumer and create it again, it's a new consumer with no position, so the policy applies again. With `All`, that means reprocessing everything still in the stream.

### - D. Changing a consumer later

- Calling `jsm.consumers.add()` with a **different** config doesn't change the consumer. It fails with `consumer already exists`. To change settings, use `update()`:

```js
await jsm.consumers.update('ORDERS', 'billing', { max_deliver: 10 });
```

- Some settings can't be changed after creation. `deliver_policy` is one of them: the update fails with `deliver policy can not be updated`. To start from a different point, delete the consumer and create it again.

### - E. Checking on a consumer

```js
const info = await jsm.consumers.info('ORDERS', 'billing');

info.num_pending; // in the stream, not yet given to any worker: the backlog
info.num_ack_pending; // given to a worker, not yet acked: in progress, or stuck
info.num_redelivered; // messages that needed more than one attempt
```

From the terminal, `nats consumer info ORDERS billing` shows the same numbers. A `num_pending` that keeps growing means the workers can't keep up. Add workers.

### - F. When you don't need a durable consumer

To just read through a stream once (a script, a debugging tool, rebuilding a cache), skip the setup and ask for an **ordered consumer**, by giving only the stream name:

```js
const consumer = await js.consumers.get('ORDERS'); // no consumer name: a temporary, ordered consumer
```

It delivers every message strictly in order, needs no acks, and the server deletes it automatically once you stop using it.

## 6. Consume continuously

```js title="src/jetstream/billing-worker.js"
import { jetstream } from '@nats-io/jetstream';
import { nc } from '../nats.js';

const js = jetstream(nc);
const consumer = await js.consumers.get('ORDERS', 'billing');

const messages = await consumer.consume({ max_messages: 100 });

for await (const m of messages) {
  try {
    await chargeCustomer(m.json());
    m.ack();
  } catch (err) {
    if (err instanceof ValidationError) {
      m.term(); // bad data, retrying won't help
    } else {
      const delay = 1000 * 2 ** (m.info.deliveryCount - 1); // 1s, 2s, 4s, 8s...
      m.nak(delay);
    }
  }
}
```

- `max_messages` is **flow control**: the client keeps at most 100 messages buffered, and asks for more as you process them. Unlike Core NATS, a slow worker never gets flooded.
- `m.info.deliveryCount` is 1 on the first delivery, 2 on the first retry, and so on. Here's a message that was nak'ed once:

```text
consume got orders.created seq 1  redelivered false  deliveryCount 1
consume got orders.created seq 1  redelivered true   deliveryCount 2
```

- After `max_deliver` attempts, the server stops redelivering. JetStream has no built-in dead letter queue. A common pattern: when `deliveryCount` reaches the limit, publish the message to a `dlq.orders` subject captured by another stream, then `term()` it.
- **Scaling**: run the same worker several times. All instances share the `billing` consumer, and each message goes to one of them.

:::info
**Dead Letter Queue** (DLQ)

A **dead letter queue** is a separate place for messages that failed every attempt, so someone can inspect them, fix the problem, and maybe send them again.

"No built-in" means **JetStream won't move failed messages there for you**. In SQS, for example, you configure "after 5 failed attempts, move the message to this other queue", and the server does it. JetStream has no such setting.

What happens instead, with `max_deliver: 5`:

1. Order `o-1` fails 5 times.
2. The server stops delivering it to `billing`.
3. Your code isn't told that it was given up on. The message is still in the `ORDERS` stream until the stream's limits remove it, but `billing` will never see it again.

So that order is never charged, and unless you're watching for it, nobody notices.

That's why you build the DLQ yourself, in the worker. On the last attempt, it saves a copy elsewhere before giving up:

```js
} catch (err) {
  if (m.info.deliveryCount >= 5) { // same number as max_deliver
    await js.publish('dlq.orders', m.data); // save a copy for a human to look at
    m.term(); // tell the server: don't deliver this again
  } else {
    m.nak(5000); // try again in 5 seconds
  }
}
```

`dlq.orders` is just a regular subject, so **you need to create a stream that captures it**, for example `ORDERS_DLQ`. Otherwise `js.publish()` fails with the misleading "jetstream is not enabled" error from before.

There's one gap: if the worker **crashes** on the 5th attempt, the `catch` never runs, and no copy is saved. For that case, the server publishes a notification when a message hits `max_deliver`, on a subject starting with `$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES`. It contains the message's sequence number, not its content, so you can use it for an alert or to fetch the original from the stream.

Kafka brokers don't have a built-in DLQ either, which is why your Kafka guide has a page on building one.
:::

## 7. Fetch a batch

For batch jobs or cron-style processing, `fetch()` gets up to N messages and returns:

```js
const consumer = await js.consumers.get('ORDERS', 'analytics');
const batch = await consumer.fetch({ max_messages: 10, expires: 1000 }); // wait at most 1s

for await (const m of batch) {
  await saveToWarehouse(m.json());
  await m.ackAck(); // like ack(), but waits until the server confirms the ack
}
```

## 8. Work queues

### - A. What a work queue is

A **work queue** is a _stream_ with `retention: RetentionPolicy.Workqueue`. Each message goes to one worker at a time, and is **deleted from the stream as soon as it's acked**:

```js
await jsm.streams.add({
  name: 'EMAILS',
  subjects: ['emails.send'],
  retention: RetentionPolicy.Workqueue,
  storage: StorageType.File,
});
```

You read from it like from any other stream: create a durable consumer, and run several workers that share it.

If a worker crashes mid-email, the message isn't lost: it's redelivered to another worker after `ack_wait`. That also means a message **can be processed twice**, if a worker sends the email but crashes before the ack. So handlers should tolerate duplicates.

A work queue is for **one kind of worker**. Two consumers can't read the same subject, and the server refuses to create the second one. If `billing` and `analytics` both need every message, use a regular stream.

### - B. Queue groups vs. work queues

The names are easy to mix up, because both share work between workers. The difference is whether there's a stream:

- A [**queue group**](./publish-subscribe.md#5-queue-groups-share-the-work) is a **Core NATS** feature: subscribers that share a `queue` name. It stores nothing.
- A **work queue** is a **JetStream** feature: a retention setting on a stream. The messages are stored until they're acked.

There's also a third option, which this page has used all along: several workers sharing one consumer on a **regular** stream, like `billing`.

|                                           | Work is shared? | Survives a worker crash? | When is a message deleted?       |
| ----------------------------------------- | --------------- | ------------------------ | -------------------------------- |
| **Queue group**                           | Yes             | **No**                   | It's never stored                |
| **Regular stream** + a shared consumer    | Yes             | Yes                      | When the stream's limits are hit |
| **Work queue stream** + a shared consumer | Yes             | Yes                      | As soon as it's acked            |

How to choose:

- **Losing a message is fine, or the caller is waiting for a reply and can retry** → queue group. This is what [request/reply services](./request-reply.md#1-the-responder-a-service) use.
- **The job must happen, and nobody needs the message afterwards** (send an email, resize an image) → work queue.
- **The job must happen, and others need the message too, or you may want to replay it** (`orders.created`) → regular stream.

:::info
A queue group can subscribe to a subject that a stream also captures, but that doesn't make the group durable. The stream stores its copy, while the group still gets only the live one. To benefit from the stream, read through a consumer.
:::

## 9. The same from the CLI

```bash
nats stream add ORDERS --subjects 'orders.>' --storage file --retention limits --max-age 7d --replicas 1 --defaults
nats stream ls
nats stream info ORDERS

nats pub orders.created '{"id":"o-1"}'   # a plain publish, but ORDERS stores it anyway

nats consumer add ORDERS billing --filter orders.created --ack explicit --pull --defaults
nats consumer next ORDERS billing      # fetch one message and ack it
nats consumer info ORDERS billing      # pending and unacked counts

nats stream rm ORDERS -f
```
