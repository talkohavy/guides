# NATS - Cheat Sheet

## 1. Glossary

| Term          | One-liner                                                                      |
| ------------- | ------------------------------------------------------------------------------ |
| Subject       | The name a message is sent to, like `orders.created`. Never created in advance |
| `*` wildcard  | Matches exactly one token: `orders.*`                                          |
| `>` wildcard  | Matches one or more tokens, at the end only: `orders.>`                        |
| Queue group   | Subscribers sharing a name; each message goes to one of them                   |
| Request/reply | A publish that waits for an answer, with a timeout                             |
| Inbox         | The one-time reply subject a request attaches, like `_INBOX.Kx8a3...`          |
| No responders | Immediate error when nobody is subscribed to a request's subject               |
| Core NATS     | Pub/sub and request/reply, at-most-once, nothing stored                        |
| JetStream     | The persistence layer: streams, consumers, acks                                |
| Stream        | Stores messages from a set of subjects, with limits and replicas               |
| Consumer      | A cursor over a stream, with its own position, acks and retries                |
| Work queue    | A stream whose messages are deleted once acked                                 |
| KV bucket     | A key-value store built on a stream, with watch, history and TTL               |
| Slow consumer | A client that can't keep up; the server disconnects it                         |
| Drain         | Finish in-flight messages, flush, then close. The right way to shut down       |
| Account       | An isolated subject namespace, for multi-tenancy                               |
| Leaf node     | A local server connected to a remote cluster, for edge locations               |

## 2. CLI

```bash
# connection
nats context add local --server nats://localhost:4222 --select
nats server check connection

# core
nats pub orders.created '{"id":1}'
nats pub jobs "job {{.Count}}" --count 100
nats sub 'orders.>'
nats reply time.now 'it is noon'
nats request time.now ''

# jetstream
nats stream add ORDERS --subjects 'orders.>' --storage file --max-age 7d --replicas 3 --defaults
nats stream ls
nats stream info ORDERS
nats consumer add ORDERS billing --filter orders.created --ack explicit --pull --defaults
nats consumer next ORDERS billing
nats consumer info ORDERS billing
nats stream rm ORDERS -f

# key-value
nats kv add feature-flags --history 5
nats kv put feature-flags checkout.new-flow '{"enabled":true}'
nats kv get feature-flags checkout.new-flow
nats kv watch feature-flags
nats kv ls feature-flags
```

## 3. Node.js snippets

```js
import { connect, errors, headers, nanos } from '@nats-io/transport-node';
import { AckPolicy, jetstream, jetstreamManager } from '@nats-io/jetstream';
import { Kvm } from '@nats-io/kv';

// connect
const nc = await connect({ servers: ['localhost:4222'], name: 'my-service', maxReconnectAttempts: -1 });

// publish / subscribe
nc.publish('orders.created', JSON.stringify(order));
for await (const msg of nc.subscribe('orders.*')) console.log(msg.subject, msg.json());

// queue group
nc.subscribe('emails.send', { queue: 'email-workers', callback: (err, msg) => send(msg.json()) });

// responder / requester
nc.subscribe('users.get', { queue: 'users-service', callback: (err, msg) => msg.respond(JSON.stringify(user)) });
const reply = await nc.request('users.get', JSON.stringify({ userId: 42 }), { timeout: 2000 });

// request errors
err instanceof errors.RequestError && err.isNoResponders(); // nobody subscribed
err instanceof errors.TimeoutError; // nobody answered in time

// jetstream: stream, publish with dedupe, consume
const jsm = await jetstreamManager(nc);
await jsm.streams.add({ name: 'ORDERS', subjects: ['orders.>'], max_age: nanos(7 * 24 * 3600 * 1000) });
await jsm.consumers.add('ORDERS', { durable_name: 'billing', ack_policy: AckPolicy.Explicit });
const js = jetstream(nc);
await js.publish('orders.created', JSON.stringify(order), { msgID: order.id });
const consumer = await js.consumers.get('ORDERS', 'billing');
for await (const m of await consumer.consume()) { await handle(m.json()); m.ack(); }

// key-value
const kv = await new Kvm(nc).create('feature-flags');
await kv.put('checkout.new-flow', JSON.stringify({ enabled: true }));
(await kv.get('checkout.new-flow'))?.json();

// shutdown
await nc.drain();
```

## 4. Further reading

- [NATS documentation](https://docs.nats.io/)
- [NATS by Example](https://natsbyexample.com/): short, runnable examples in many languages
- [nats.js, the JavaScript client](https://github.com/nats-io/nats.js)
- [natscli, the `nats` command-line tool](https://github.com/nats-io/natscli)
- [The official Helm chart](https://github.com/nats-io/k8s/tree/main/helm/charts/nats)
