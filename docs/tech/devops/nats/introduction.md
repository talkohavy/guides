# NATS - Introduction

## 1. What is NATS?

**NATS** is an open-source **messaging system**: a small, fast server that services connect to, and use to send messages to each other **without knowing each other's addresses**.

It's in the same family as Kafka and RabbitMQ, but much lighter. The server is a single Go binary of a few MB, starts in milliseconds, and a 3-node cluster is a normal production setup. It's a [CNCF](https://www.cncf.io/projects/nats/) project.

The one idea to remember:

> Services don't send messages to **addresses** (an IP, a pod, a URL). They send them to **subjects**, which are just names like `orders.created`. NATS delivers each message to whoever is subscribed to that name, right now.

```text
                       ┌──────────────┐
 orders-service        │              │ ──► billing-service    (subscribed to "orders.created")
   publishes   ──────► │ NATS server  │
"orders.created"       │              │ ──► email-service      (subscribed to "orders.created")
                       └──────────────┘
```

## 2. The three layers

NATS is one server with three layers of features. You use only what you need.

| Layer                        | What it gives you                                                           | Stores messages?                     |
| ---------------------------- | --------------------------------------------------------------------------- | ------------------------------------ |
| **Core NATS**                | Publish/subscribe, queue groups (load balancing), **request/reply**         | **No**. If nobody listens, it's gone |
| **JetStream**                | Streams that **persist** messages, durable consumers, acks, retries, replay | Yes, on disk, replicated             |
| **Key-Value & Object Store** | A key-value bucket and a file store, built on top of JetStream              | Yes                                  |

JetStream isn't a separate system. It's a feature of the same server, turned on with a flag (`--jetstream`).

## 3. NATS vs. the alternatives

|                              | Request/reply built in?    | Stores messages?     | Best at                                                                          |
| ---------------------------- | -------------------------- | -------------------- | -------------------------------------------------------------------------------- |
| **REST call to an instance** | Yes (it's HTTP)            | No                   | Calling a _service_ through a load balancer, not one specific instance           |
| **Redis pub/sub**            | No, one-way only           | No                   | Simple broadcasts when you already run Redis                                     |
| **Kafka**                    | No (possible, but awkward) | Yes, a durable log   | High-throughput event streams, long retention, replay, a big ecosystem           |
| **RabbitMQ**                 | Partly (reply-to queues)   | Yes, durable queues  | Task queues with flexible routing rules                                          |
| **NATS**                     | **Yes, with timeouts**     | Optional (JetStream) | Fast service-to-service messaging, request/reply, routing to a specific instance |

Two things make NATS stand out:

- **Request/reply is a first-class feature.** Sending a message and waiting for its answer, with a timeout, is one line of code. With Redis pub/sub or Kafka, you build reply channels, correlation IDs and timeouts yourself.
- **Latency.** Core NATS adds about a millisecond, or less, within a data center. Core NATS keeps everything in memory: it never writes a message to disk before delivering it.

## 4. When to use NATS, and when not to

Good fit:

- **Service-to-service calls without service discovery**: services call `users.get`, and any instance of the users service can answer.
- **Reaching one specific instance**: a WebSocket server, a worker holding some state. Each instance subscribes to its own subject.
- **Broadcasting ephemeral events**: cache invalidation, live updates, where a late message is useless anyway.
- **Distributing work** across instances with queue groups, with zero server configuration.
- **Lightweight persistence** (JetStream, Key-Value) when running Kafka would be overkill.

Probably not the right tool:

- **A long-term event log at the center of your data platform**, with connectors to databases and data lakes, and stream processing. That's Kafka's home ground.
- **You need a message stored no matter what, and you use only Core NATS.** Core NATS is at-most-once. Use JetStream for anything that must not be lost.

## 5. A real example: reaching one specific server

A classic problem that NATS solves elegantly. Thousands of devices keep a WebSocket open to a fleet of gateway pods. A WebSocket is a connection to **one specific pod**: device X's socket lives on pod 417 and nowhere else. Another service needs to send device X a command and wait for the answer.

```text
Device Command Service                    NATS                     Gateway pod 417
        │ request("gw.417", cmd, timeout=10s) │                            │
        │ ──────────────────────────────────► │ ─────────────────────────► │
        │   (NATS adds a one-time reply       │                            │ sends cmd to the device,
        │    address, e.g. _INBOX.a8f3)       │                            │ waits for its answer
        │                                     │ ◄───── reply to _INBOX.a8f3│
        │ ◄────────────────────────────────── │                            │
     gets the result, or a timeout error after 10s
```

- When gateway pod 417 starts, it subscribes to `gw.417`, its own private mailbox.
- To reach pod 417, a service sends a **request** to `gw.417`. A registry (for example in Redis) tells it which pod holds device X.
- If pod 417 dies, its subscription disappears with it. No stale IP addresses. A request to `gw.417` now fails **immediately** with "no responders", instead of waiting for the timeout.

In code, it reads like a normal function call:

```js
const reply = await nc.request('gw.417', JSON.stringify(command), { timeout: 10_000 });
```

This is the routing design used in [Design a Remote File Browser](../../../concepts/how-to-design-a-system/examples/remote-file-browser.md).
