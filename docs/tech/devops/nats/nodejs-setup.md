# NATS - Node.js Setup

## 1. Choosing a client

The official JavaScript client is [nats.js](https://github.com/nats-io/nats.js). Since version 3, it's split into small packages, so you install only what you use:

| Package                   | What it is                                                                               |
| ------------------------- | ---------------------------------------------------------------------------------------- |
| `@nats-io/transport-node` | The core client for Node.js: connect, publish, subscribe, request/reply                  |
| `@nats-io/jetstream`      | JetStream: streams, consumers, acks                                                      |
| `@nats-io/kv`             | The Key-Value store                                                                      |
| `@nats-io/obj`            | The Object store (large files)                                                           |
| `@nats-io/services`       | A small framework for building request/reply services, with built-in discovery and stats |

```bash
npm install @nats-io/transport-node @nats-io/jetstream @nats-io/kv
```

:::info
Many tutorials and Stack Overflow answers use the older all-in-one **`nats`** package (version 2). The concepts are identical, but imports differ, and v2 used `StringCodec()` / `JSONCodec()` to encode payloads. In v3 you pass strings directly, and read with `msg.string()` / `msg.json()`. Use the v3 packages for new code.
:::

## 2. Project layout

```text
src/
  nats.js          # shared connection
  publisher.js     # publish events
  subscriber.js    # subscribe to events
  responder.js     # answer requests (a "service")
  requester.js     # send requests
  jetstream/       # streams and durable consumers
```

## 3. The connection

One connection per process is the norm. It's multiplexed: all publishes, subscriptions and requests share it.

```js title="src/nats.js"
import { connect } from '@nats-io/transport-node';

export const nc = await connect({
  servers: (process.env.NATS_SERVERS ?? 'localhost:4222').split(','),
  name: 'orders-service', // shows up in the server's /connz, makes debugging much easier
  maxReconnectAttempts: -1, // never give up reconnecting
  reconnectTimeWait: 2000, // ms between attempts

  // In production you'll typically add authentication and TLS, for example:
  // user: process.env.NATS_USER,
  // pass: process.env.NATS_PASSWORD,
  // tls: { caFile: '/etc/nats/ca.pem' },
});

console.log(`connected to ${nc.getServer()}`);
```

- **`servers`**: list several cluster members. The client also learns the rest of the cluster from the server it connects to.
- **`maxReconnectAttempts: -1`**: the default is 10 attempts, after which the connection closes for good. For a long-running service, you usually want "keep trying forever".

## 4. Watching the connection status

The client reconnects on its own. Still, you want to **log** it when it happens:

```js title="src/nats.js"
(async () => {
  for await (const status of nc.status()) {
    console.log(`nats status: ${status.type}`);
  }
})();

nc.closed().then((err) => {
  if (err) console.error('nats connection closed with an error', err);
});
```

What it prints when the server restarts:

```text
nats status: disconnect
nats status: reconnecting
nats status: reconnecting
nats status: reconnect
```

While disconnected, the client **buffers your publishes** in memory and sends them after it reconnects. Messages that other clients published during the outage are lost, since Core NATS stores nothing.

## 5. Graceful shutdown: `drain()`

There are two ways to close a connection:

- **`nc.close()`**: closes immediately. Messages being handled, and publishes still in the client's buffer, can be lost.
- **`nc.drain()`**: stops taking new messages, lets the handlers finish the ones already received, flushes pending publishes, and **then** closes. **Use this one.**

In Kubernetes, a pod gets `SIGTERM` before it's killed. That's the moment to drain:

```js title="src/index.js"
import { nc } from './nats.js';

process.on('SIGTERM', async () => {
  await nc.drain();
  process.exit(0);
});
```

## 6. Payloads

A payload is a `string` or a `Uint8Array`. For JSON, stringify when sending, and use `msg.json()` when receiving:

```js
nc.publish('orders.created', JSON.stringify({ orderId: 'o-1', total: 42 }));

// in a subscriber:
const order = msg.json(); // { orderId: 'o-1', total: 42 }
const text = msg.string(); // the raw string
```
