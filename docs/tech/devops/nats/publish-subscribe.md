# NATS - Publish & Subscribe

## 1. Publish

```js title="src/publisher.js"
import { nc } from './nats.js';

nc.publish('orders.created', JSON.stringify({ orderId: 'o-1', total: 42 }));
```

`publish()` is **fire-and-forget**: it returns immediately, doesn't wait for the server, and doesn't tell you whether anyone received the message. If you need to be sure the server got everything you published (for example, right before exiting a script), call `await nc.flush()`.

## 2. Subscribe with an async iterator

```js title="src/subscriber.js"
import { nc } from './nats.js';

const sub = nc.subscribe('orders.created');

for await (const msg of sub) {
  const order = msg.json();
  console.log(`[${msg.subject}] new order ${order.orderId}`);
}

console.log('subscription closed'); // reached after unsubscribe() or drain()
```

:::warning
The loop handles **one message at a time**. If you `await` something slow inside it (a database call), messages queue up in memory behind it. For slow work, start the handler without awaiting it (see [Request & Reply](./request-reply.md#1-the-responder-a-service)), or use a [JetStream](./jetstream.md) consumer, which has proper flow control.
:::

## 3. Subscribe with a callback

```js
nc.subscribe('orders.created', {
  callback: (err, msg) => {
    if (err) {
      console.error(err);
      return;
    }
    console.log('new order', msg.json());
  },
});
```

The callback runs as soon as each message arrives, without the iterator's queue. It's slightly faster, and handy for short handlers. If the callback throws, the client logs an `UnhandledCallbackError` and the subscription keeps going, so catch your own errors if you want to handle them properly.

## 4. Wildcards

```js
nc.subscribe('orders.*', { callback: (err, msg) => console.log('*  got', msg.subject) });
nc.subscribe('orders.>', { callback: (err, msg) => console.log('>  got', msg.subject) });

nc.publish('orders.created', '...');
nc.publish('orders.eu.created', '...');
```

```text
>  got orders.created
*  got orders.created
>  got orders.eu.created
```

`orders.*` matches exactly one token after `orders.`, so it misses `orders.eu.created`. `orders.>` matches any number of tokens.

## 5. Queue groups: share the work

Give subscribers the same `queue` name, and each message goes to **only one** of them:

```js title="src/worker.js"
import { nc } from './nats.js';

const sub = nc.subscribe('emails.send', { queue: 'email-workers' });

for await (const msg of sub) {
  const { to, template } = msg.json();
  await sendEmail(to, template);
}
```

Run this file 3 times, publish 300 messages, and each worker gets roughly a third:

```text
worker a: 96    worker b: 99    worker c: 105
```

Remember that Core NATS doesn't store messages: if a worker crashes mid-email, that email is lost. For work that must happen, use a [JetStream work queue](./jetstream.md#8-work-queues). The names are similar, but they're different features: see [Queue groups vs. work queues](./jetstream.md#--b-queue-groups-vs-work-queues).

## 6. Headers

Headers carry metadata next to the payload, like HTTP headers:

```js
import { headers } from '@nats-io/transport-node';

const h = headers();
h.set('trace-id', 'abc-123');
h.set('content-type', 'application/json');

nc.publish('orders.created', JSON.stringify(order), { headers: h });

// in the subscriber:
const traceId = msg.headers?.get('trace-id'); // 'abc-123'
```

## 7. Unsubscribing

```js
const sub = nc.subscribe('orders.created');
sub.unsubscribe(); // stop now

const firstTwo = nc.subscribe('orders.created', { max: 2 }); // auto-unsubscribe after 2 messages
```

Before shutting down, prefer `nc.drain()` over unsubscribing manually: it lets in-flight messages finish first.

## 8. Real example: cache invalidation across instances

A service runs 10 instances, each with an in-memory cache of users. When a user is updated, **every** instance must drop its cached copy. That's a broadcast, so it uses a **plain subscription** (no queue group):

```js title="src/user-cache.js"
import { nc } from './nats.js';

const cache = new Map();

nc.subscribe('cache.invalidate.users', {
  callback: (err, msg) => {
    const { userId } = msg.json();
    cache.delete(userId);
  },
});

export async function updateUser(userId, changes) {
  await db.users.update(userId, changes);
  nc.publish('cache.invalidate.users', JSON.stringify({ userId }));
}
```

If an instance misses a message because it was disconnected, its cache could be stale. So give cache entries a TTL as a safety net. The broadcast is the fast path, and the TTL is the backstop.
