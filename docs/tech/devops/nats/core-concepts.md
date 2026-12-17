# NATS - Core Concepts

```text
                               NATS server
                    ┌─────────────────────────────────┐
publisher ────────► │ "orders.created"                │ ──► subscriber A        (plain: gets every message)
                    │                                 │
                    │                                 │ ──┬─► worker 1  ┐
                    │                                 │   ├─► worker 2  ├ queue group "billing":
                    │                                 │   └─► worker 3  ┘ each message to ONE of them
                    │                                 │
requester ────────► │ "users.get"  + reply: _INBOX.x  │ ──► responder ──► reply back to _INBOX.x
                    └─────────────────────────────────┘
```

## 1. Subjects

A **subject** is the name a message is sent to. It's a string of tokens separated by dots:

```text
orders.created
orders.eu.created
devices.acme.laptop-42.commands
gw.pod-417
```

- **Subjects don't need to be created.** There's nothing to configure on the server. A subject "exists" as long as someone publishes or subscribes to it.
- They're **case-sensitive**, and can't contain spaces.
- **Go from general to specific**, like a path: `{domain}.{entity}.{event}`. That's what makes wildcards useful.
- **IDs can be tokens**: `devices.{tenantId}.{deviceId}.commands` lets a subscriber listen to one device, one tenant, or everything.

## 2. Wildcards

Wildcards are used **only when subscribing**. A publish always goes to one exact subject.

| Wildcard | Matches                                 | Example                | Matches                               | Doesn't match                 |
| -------- | --------------------------------------- | ---------------------- | ------------------------------------- | ----------------------------- |
| `*`      | Exactly **one** token                   | `orders.*`             | `orders.created`, `orders.paid`       | `orders.eu.created`, `orders` |
| `>`      | **One or more** tokens, only at the end | `orders.>`             | `orders.created`, `orders.eu.created` | `orders`                      |
| mixed    |                                         | `devices.*.*.commands` | `devices.acme.laptop-42.commands`     | `devices.acme.commands`       |

## 3. Publish / subscribe: fan-out

Every subscriber of a subject gets **its own copy** of each message.

- If 3 services subscribe to `orders.created`, a single publish reaches all 3.
- If **nobody** is subscribed, the message is **dropped**. Nothing is stored. The publisher isn't told.

## 4. Queue groups: load balancing

Subscribers can join a **queue group** by giving the same group name. NATS delivers each message to **only one member** of the group, picked at random.

```text
publish "jobs" × 300   ──►  queue group "workers":   worker a: 96    worker b: 99    worker c: 105
```

- **Scaling is just starting more instances.** There's no server configuration, no partitions to plan.
- Plain subscribers and queue groups can mix on the same subject. Each queue group gets one copy, and each plain subscriber gets one copy.
- If a member disconnects, the others simply get its share.

This is how you run several instances of a service behind a subject: they all subscribe with `queue: 'users-service'`, and requests are spread across them.

## 5. Request / reply

Plain pub/sub only goes one way. A **request** is a publish that waits for an answer:

```text
requester                                 NATS                             responder
    │ request("users.get", data, 2s)        │                                    │
    │ ────────────────────────────────────► │ ─────────────────────────────────► │
    │   NATS client attaches a reply        │                                    │
    │   subject: _INBOX.Kx8a3...            │                                    │
    │                                       │                                    │ handles it
    │                                       │                                    │
    │                                       │ ◄──── publish to _INBOX.Kx8a3... ──│
    │                                       │                                    │
    │                                       │                                    │
    │ ◄──────────────────────────────────── │                                    │
    │ gets the reply, or a                  │                                    │
    │ timeout error after 2 seconds         │                                    │
```

1. The client creates a unique **reply subject** (an "inbox"), like `_INBOX.Kx8a3...`, and attaches it to the message.
2. The responder handles the message and **publishes its answer to that reply subject**.
3. Only the requester listens on that inbox, so the answer goes back to the exact instance that asked.
4. If no answer arrives in time, the request fails with a timeout.

The client keeps a single inbox subscription and routes replies internally, so each request doesn't cost a new subscription.

**Request/reply + queue groups = load-balanced RPC with no load balancer**: start 5 instances of a responder in the same queue group, and requests are spread across them. Add a 6th, and it starts taking requests immediately.

## 6. "No responders"

If nobody is subscribed to the subject of a request, the server **tells the requester immediately**, instead of letting it wait for the full timeout. In the Node.js client, the request rejects with an error whose `isNoResponders()` returns `true`.

This is great for "is it there?" questions: a request to a dead instance's subject fails in about a millisecond, not after 10 seconds.

## 7. Delivery guarantees

**Core NATS is at-most-once.** A message is delivered zero or one times:

- **No storage**. If a subscriber is disconnected, it misses whatever was published meanwhile.
- **No redelivery**. NATS never sends a message a second time. If a subscriber crashes while handling a message, it's gone.
  That's the right trade-off for live updates, and anything where a late message is useless: a stock price or a "user is typing" indicator from 5 seconds ago isn't worth delivering.

**Requests are a different case.** Requests have:

- **Timeout**: Because we don't want the loss to be silent! So to prevent a case of waiting forever, we set a timeout. The caller is waiting for a reply, doesn't get one in the specified amount of time, so it gets a timeout error.
- **Retry**: The retry then happens **in the caller's code**, not in NATS. That's the better place for it, because only the caller knows whether sending the request again is safe. For example, reading a user is safe to repeat. Charging a card isn't, unless the request carries an ID the responder can use to ignore duplicates.

**For anything that must not be lost, where nobody is waiting for a reply, use [JetStream](./jetstream.md)**, which stores messages and redelivers them until they're acknowledged.

**Slow consumers.** The server never waits for a slow subscriber. If a client can't keep up and its pending buffer fills, the server **disconnects it** and logs a "slow consumer" warning. Keep handlers fast, and use queue groups to spread the load.

## 8. Ordering

- Messages from **one publisher** on **one subject** arrive **in order** at each subscriber.
- There's **no ordering across publishers**: two services publishing to the same subject can interleave.
- In a queue group, each member receives its share in order, but the members process in parallel, so overall processing order isn't guaranteed.

## 9. Messages: payload and headers

- The **payload** is just bytes. JSON is the usual choice. Protobuf or MessagePack work too.
- **Headers** are optional key/value metadata, like HTTP headers: `trace-id`, `content-type`, a status code in a reply.
- The **default max payload is 1 MB**. It can be raised, but big messages hurt everyone sharing the server. For large data, use the **claim-check pattern**: put the data in object storage (S3, or NATS's own Object Store), and send only its key in the message.

## 10. Clustering

- A production setup is usually a **cluster of 3 servers**. They connect to each other (on port 6222), and share who's subscribed to what.
- A message published on server A reaches a subscriber connected to server C. Clients don't care which server they're on.
- **Clients fail over automatically.** They learn the addresses of all cluster members from the server they connect to, and reconnect to another one if theirs goes down.
- For multiple regions, clusters connect into a **supercluster** through gateways. For edge locations (a factory, a store, a vehicle), a **leaf node** connects a local server to the main cluster.
