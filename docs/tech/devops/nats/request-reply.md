# NATS - Request & Reply

Request/reply turns NATS into an RPC system: send a message, wait for the answer, with a timeout. No URLs, no load balancer, no service discovery. See [Core Concepts](./core-concepts.md#5-request--reply) for how it works under the hood.

## 1. The responder (a "service")

A responder is just a subscriber that calls `msg.respond()`. Put all instances of the service in the **same queue group**, so each request is handled by exactly one of them:

```js title="src/responder.js"
import { nc } from './nats.js';

const sub = nc.subscribe('users.get', { queue: 'users-service' });

for await (const msg of sub) {
  // don't await here: handle requests concurrently, not one at a time
  handle(msg).catch((err) => console.error('users.get failed', err));
}

async function handle(msg) {
  const { userId } = msg.json();
  const user = await db.users.findById(userId);
  msg.respond(JSON.stringify(user));
}
```

Start 3 copies of this file, and requests are spread across them. Start a 4th, and it takes requests immediately.

## 2. The requester

```js title="src/requester.js"
import { nc } from './nats.js';

const reply = await nc.request('users.get', JSON.stringify({ userId: 42 }), { timeout: 2000 });
const user = reply.json();
```

`request()` resolves with the **first** reply, and rejects if none arrives within `timeout` milliseconds.

## 3. Handling the two failure modes

A request can fail in two very different ways, and you usually want to tell them apart:

| What happened                            | Error                                        | Arrives after       | Typical HTTP mapping |
| ---------------------------------------- | -------------------------------------------- | ------------------- | -------------------- |
| **Nobody** is subscribed to the subject  | `RequestError`, with `isNoResponders()` true | ~1 ms (immediately) | `503`                |
| Someone is subscribed, but didn't answer | `TimeoutError`                               | the full `timeout`  | `504`                |

```js
import { errors } from '@nats-io/transport-node';

try {
  const reply = await nc.request('users.get', JSON.stringify({ userId: 42 }), { timeout: 2000 });
  return reply.json();
} catch (err) {
  if (err instanceof errors.RequestError && err.isNoResponders()) {
    throw new ServiceUnavailableError('users-service is not running');
  }
  if (err instanceof errors.TimeoutError) {
    throw new GatewayTimeoutError('users-service did not answer in time');
  }
  throw err;
}
```

What the two errors look like:

```text
no responders -> RequestError: no responders: 'nobody.here'
timeout       -> TimeoutError: timeout   (after 302 ms, with timeout: 300)
```

## 4. Returning errors from the responder

NATS has no status codes. A reply is just a message, so agree on a convention. Two common ones:

**An envelope in the payload**:

```js
msg.respond(JSON.stringify({ ok: false, error: { code: 'NOT_FOUND', message: 'no such user' } }));
// success: { ok: true, data: user }
```

**A status header**, keeping the payload clean:

```js
import { headers } from '@nats-io/transport-node';

const h = headers();
h.set('status', '404');
msg.respond(JSON.stringify({ error: 'NOT_FOUND' }), { headers: h });

// requester:
const reply = await nc.request('users.get', JSON.stringify({ userId: 1 }), { timeout: 1000 });
reply.headers?.get('status'); // '404'
```

Whichever you pick, use it everywhere. Mixing conventions is how bugs happen.

## 5. Scatter-gather: asking everyone

Sometimes you want answers from **all** responders, not just the first one: "which instances are alive?", or "who has device X?". `requestMany()` collects replies until `maxWait` runs out:

```js
// every instance answers "ping" with its own ID (plain subscription, no queue group)
nc.subscribe('svc.ping', { callback: (err, msg) => msg.respond(process.env.POD_NAME) });

// collect all answers for 300 ms
const replies = await nc.requestMany('svc.ping', '', { maxWait: 300 });
const alive = [];
for await (const msg of replies) alive.push(msg.string());

console.log(alive); // [ 'pod-3', 'pod-1', 'pod-2' ]
```

## 6. Pattern: sending to one specific instance

Queue groups send a request to **any** instance. Sometimes it must go to **one specific** instance, because only that instance has what's needed: a WebSocket connection, a game session, an in-memory state.

The trick: **each instance subscribes to a subject with its own name in it**.

Example: WebSocket gateway pods, each holding thousands of device connections. Any service can send a command to a device and wait for the device's answer.

```js title="gateway/src/commands.js (runs in every gateway pod)"
import { nc } from './nats.js';

const POD_NAME = process.env.POD_NAME; // e.g. 'agent-gateway-7c9f-x2k'
const connections = new Map(); // deviceId → WebSocket, filled as devices connect

const sub = nc.subscribe(`gw.${POD_NAME}`);

for await (const msg of sub) {
  handleCommand(msg).catch((err) => console.error('command failed', err));
}

async function handleCommand(msg) {
  const { deviceId, command } = msg.json();
  const socket = connections.get(deviceId);

  if (!socket) {
    // the registry was stale: the device isn't on this pod (anymore)
    msg.respond(JSON.stringify({ ok: false, error: 'NOT_CONNECTED' }));
    return;
  }

  const result = await sendToDeviceAndWait(socket, command);
  msg.respond(JSON.stringify({ ok: true, result }));
}
```

The caller first looks up which pod holds the device (in a registry, for example Redis), then sends the request to that pod's subject:

```js title="device-command-service/src/send-command.js"
import { errors } from '@nats-io/transport-node';
import { nc } from './nats.js';
import { redis } from './redis.js';

export async function sendCommand(deviceId, command, timeout = 10_000) {
  const entry = await redis.get(`conn:${deviceId}`);
  if (!entry) return { ok: false, error: 'DEVICE_OFFLINE' };

  const { podId } = JSON.parse(entry);

  try {
    const reply = await nc.request(`gw.${podId}`, JSON.stringify({ deviceId, command }), { timeout });
    return reply.json();
  } catch (err) {
    if (err instanceof errors.RequestError && err.isNoResponders()) {
      return { ok: false, error: 'DEVICE_OFFLINE' }; // the pod is gone
    }
    if (err instanceof errors.TimeoutError) {
      return { ok: false, error: 'DEVICE_TIMEOUT' };
    }
    throw err;
  }
}
```

Why this works so well:

- **One message to one pod.** No broadcast to every pod, no looping over all of them.
- **A dead pod is detected instantly.** Its subscription died with it, so "no responders" comes back in about a millisecond.
- **No IP addresses.** Pods restart and get new IPs, but the subject is a name.

In Kubernetes, give each pod its name through the Downward API:

```yaml title="deployment.yaml (excerpt)"
env:
  - name: POD_NAME
    valueFrom:
      fieldRef:
        fieldPath: metadata.name
```

This is the routing design from [Design a Remote File Browser](../../../concepts/how-to-design-a-system/examples/remote-file-browser.md).

## 7. Choosing timeouts

- Set the timeout **per operation**, based on what the responder does: 1-2 seconds for a lookup, longer for work that touches a slow device.
- **A timeout means "unknown", not "failed".** The responder may have done the work, and only the reply was late. That's harmless for reads. For writes (delete a file, charge a card), make the operation **idempotent**: send an ID with the request, and let the responder ignore a repeat of an ID it already handled.
