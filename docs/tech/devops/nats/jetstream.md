# NATS - JetStream

## 1. Why JetStream?

Core NATS **stores nothing**. If a subscriber is down, it misses the message. If it crashes mid-way, the message is gone.

**JetStream** is the part of NATS that **stores messages durably**. Messages are written to disk, replicated across servers, and stay there until a consumer confirms it has processed them. It's built into the same server, and turned on with `--jetstream`.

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
  - `workqueue`: as soon as a consumer acks it. Each message is processed once.
  - `interest`: once every consumer has acked it.
- `storage`: `file` (durable) or `memory` (fast, lost on restart).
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

## 4. Publish, with an acknowledgement

`js.publish()` waits until the stream has **stored** the message, and returns where it was stored:

```js title="src/jetstream/publisher.js"
import { jetstream } from '@nats-io/jetstream';
import { nc } from '../nats.js';

const js = jetstream(nc);

const ack = await js.publish('orders.created', JSON.stringify(order), { msgID: order.id });
// { stream: 'ORDERS', seq: 1, duplicate: false }
```

**Deduplication with `msgID`.** If you publish twice with the same `msgID` within the stream's `duplicate_window`, the second one is **not stored again**:

```text
first publish  → { stream: 'ORDERS', seq: 1, duplicate: false }
second publish → { stream: 'ORDERS', seq: 1, duplicate: true }    ← same seq, not stored twice
```

That makes retries safe: if a publish times out and you retry it, you won't get a duplicate order.

:::warning
If **no stream captures the subject** you publish to, `js.publish()` fails with `jetstream is not enabled`. That message is misleading: JetStream is enabled, there's just no stream for that subject. Check the stream's `subjects`.
:::

## 5. Create a durable consumer

```js title="src/jetstream/setup.js"
import { AckPolicy, DeliverPolicy } from '@nats-io/jetstream';

await jsm.consumers.add('ORDERS', {
  durable_name: 'billing',
  filter_subject: 'orders.created',
  ack_policy: AckPolicy.Explicit,
  ack_wait: nanos(30_000), // redeliver if not acked within 30s
  max_deliver: 5, // give up after 5 attempts
  deliver_policy: DeliverPolicy.All, // start from the first message in the stream
});
```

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

With `retention: RetentionPolicy.Workqueue`, a message is **deleted as soon as it's acked**. Each message is processed exactly once by one worker. That's the durable version of a [queue group](./publish-subscribe.md#5-queue-groups-share-the-work):

```js
await jsm.streams.add({
  name: 'EMAILS',
  subjects: ['emails.send'],
  retention: RetentionPolicy.Workqueue,
  storage: StorageType.File,
});
```

Unlike a Core NATS queue group, if a worker crashes mid-email, the message isn't lost: it's redelivered to another worker after `ack_wait`.

## 9. The same from the CLI

```bash
nats stream add ORDERS --subjects 'orders.>' --storage file --retention limits --max-age 7d --replicas 1 --defaults
nats stream ls
nats stream info ORDERS

nats pub orders.created '{"id":"o-1"}'

nats consumer add ORDERS billing --filter orders.created --ack explicit --pull --defaults
nats consumer next ORDERS billing      # fetch one message and ack it
nats consumer info ORDERS billing      # pending and unacked counts

nats stream rm ORDERS -f
```
