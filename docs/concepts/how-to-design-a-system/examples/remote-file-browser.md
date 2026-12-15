# Design a Remote File Browser

## 0. Discovery: what already exists?

🗣️ "I started off by saying, I don't want to rebuild something that exists, and I don't want to build on top of something that's broken. So before I start talking about my design, I'd like to explain what's already there."

There were a few things I needed to figure out:

1. agent's API readiness?
2. auth & permissions
3. communication: agent `<--->` backend
4. communication: service `<--->` service
5. communication: service `<--->` 1 device
6. send command get result?
7. databases?

| Question                                               | Answer                                                                                                                                                                                                                                   | What it means for the design                                                                                                                             |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| What does the agent support?                           | `listDrives()` and `listDir(path)`, with metadata. **No paging. No size limit. No request ID.**                                                                                                                                          |                                                                                                                                                          |
| Auth and permissions?                                  | JWT. A **permissions service** takes the JWT and returns the user's permissions.                                                                                                                                                         | Add a new `device.fs.read` permission. Reuse the service.                                                                                                |
| How does the agent talk to the backend?                | The agent has a persistent **WebSocket** connection, to a backend with many instances (the **Agent Gateway**)                                                                                                                            | We have a live channel to every online device.                                                                                                           |
| How do services talk? Is there a broker?               | Only through REST. No broker.                                                                                                                                                                                                            | We can add a broker where it clearly pays for itself.                                                                                                    |
| How does a service reach one specific device?          | It doesn't, really. Every command is **published to one Redis pub/sub channel that all gateway pods subscribe to**. Each pod loops over all of its connections looking for the device ID. With 1,000 pods, 999 of them loop for nothing. | There's **no registry**: nobody knows where a device is. It's a **broadcast**. This design can't carry this feature. **We replace it**, not build on it. |
| Is there a mechanism for "send command, get a result"? | **No.** Restart and shutdown are fire-and-forget.                                                                                                                                                                                        | Request/response is **new**. Download, upload, delete and rename will need it too.                                                                       |
| Datastores?                                            | Postgres (devices), Redis, and ClickHouse (metrics) in a Multi-tenancy setup.                                                                                                                                                            |                                                                                                                                                          |

From here, from all that's been discovered,  
here is the derived plan for what to build and what to reuse:

**Reuse as-is**:

- Agent's `listDrives()` / `listDir(path)`
- Agent WebSocket + Agent Gateway pods
- JWT, permissions service
- Browser WebSocket (for live status pushes)

**Replace**:

- The broadcast routing (one channel, every pod loops)

**Build new**:

- A **connection registry** in Redis: which pod holds which device
- **NATS** for routing between services and gateway pods
- A **Device Command Service** (generic request/response to any device)
- A thin **File Browser Service**
- Per-device command handling in the gateway

🗣️ "The file browser itself is the easy part. The real work is that **we can't yet reach a specific device and get an answer back**. Today we broadcast a command at every gateway pod and hope one of them has the device, and nobody ever answers. Since download, upload, delete and rename are coming right after this, I'd build that capability **once, as a generic Device Command Service**, and make the file browser its first consumer."

---

## 1. Requirements

### Functional

There are 4 basic requirements that are the foundation:

1. When the page opens, list the device's drives (C:, D:, E:, ...)
2. Open a folder and show its contents: name, file or folder, size, modified date, hidden and system flags
3. A tree in the left sidebar that loads **lazily** as the user expands it
4. Clear states: device offline, no permission, access denied by Windows, timed out

**Out of scope for v1**: upload, download, delete, rename, and all those operations (but coming soon, so **the design must be ready for them**). Windows support only (No Mac or linux). No live updates when a folder changes.

### Non-functional

- **Latency**: a folder opens in **under 2 seconds at p95** for an online device. An offline device is reported almost instantly, not after a timeout.
- **Freshness (Consistency)**: a listing that's a few seconds old is fine. That's called **eventual consistency**.
- **Privacy**: listings are **never stored** beyond a short cache. When a device is offline we just say so, with no last-known snapshot.
- **Strict tenant isolation**: an admin can only ever reach devices of their own company

---

## 2. API

**Public API** (browser → File Browser Service), REST:

```text
GET /v1/devices/{deviceId}/fs/drives
    → 200 { drives: [{ name: "C:", label, type, totalBytes, freeBytes }] }

POST /v1/devices/{deviceId}/fs/list
     { path: "C:\\Users", sort: "name", limit: 200, cursor: "..." }
    → 200 { path, entries: [{ name, kind: "file" | "folder", size, modifiedAt, hidden, system }],
            nextCursor, listedAt }

errors:
    404  DEVICE_NOT_FOUND    device doesn't exist, OR belongs to another tenant (same answer, on purpose)
    403  FORBIDDEN           user lacks device.fs.read
    409  DEVICE_OFFLINE      device isn't connected (Conflict)
    504  DEVICE_TIMEOUT      device didn't answer in time, safe to retry
```

**Internal API** (any service → Device Command Service), REST:

```text
POST /internal/v1/devices/{deviceId}/commands
     { name: "fs.listDir", args: { path: "C:\\Users" }, timeoutMs: 10000 }
     → 200 { result } | 409 DEVICE_OFFLINE | 504 DEVICE_TIMEOUT
```

🗣️ "The **tenant comes from the JWT**. If an admin asks for a device that belongs to another tenant, they get **404, not 403**. A 403 would confirm that the device exists."

🗣️ "Listing a folder is a read, but I'd make it a **POST with the path in the body**. 2 reasons: (1) path can be very long, and URLs have a limit. (2) paths can be sensitive, so keeping them **out of the URL keeps them out of access logs**."

🗣️ "I'd use **synchronous REST** with a ~10-second timeout, rather than the browser WebSocket. A folder listing is naturally request/response, and REST gives us (1) retries, (2) timeouts and (3) status codes for free. The browser WebSocket still has a job: pushing **'this device just went offline'** while someone is browsing, and later, upload and download progress."

## 3. High-level design

```text
 Browser (IT admin)
     │ POST /v1/devices/laptop-X/fs/list { path: "C:\\Users" }
     ▼
┌──────────────┐
│ API Gateway  │  routes by tenant to its home region
└──────┬───────┘
       ▼
┌─────────────────────┐
│ File Browser        │ ──► Permissions Service  "does this user have device.fs.read?" (cached)
│ Service             │ ──► Postgres DB          "does laptop-X belong to this tenant?" (cached)
│ (knows about files) │ ──► Redis Cache          "do we have C:\Users from < 5s ago?"
└──────────┬──────────┘
           │ POST /internal/v1/devices/laptop-X/commands { fs.listDir, C:\Users }
           ▼
┌─────────────────────┐
│ Device Command      │ ──► Redis registry       "where is laptop-X?" → pod-417
│ Service             │
│ (knows about        │
│  reaching devices)  │
└──────────┬──────────┘
           │ NATS request on subject "gw.pod-417", waits for the reply
           ▼
┌─────────────────────┐   WebSocket    ┌─────────────────┐
│ Agent Gateway       │ ─────────────► │ Agent on        │
│ pod-417             │ ◄───────────── │ laptop-X        │
└─────────────────────┘   listing      └─────────────────┘
```

**Let's now trace a single request**:

Good scenario:

1. The IT clicks the `C:\Users` folder in the tree.
2. The application/browser calls the **File Browser** service.
3. **File Browser** service then:
   - checks that the user has permission to read (cached)
   - checks that laptop-X belongs to the tenant in the JWT (cached)
   - validates the path
   - checks the listing cache (if hit - return cached)
   - if miss, it asks the **Device Command** service to run the command `fs.listDir`
4. The **Device Command** service looks up laptop-X in the registry.
5. Registry says: it's connected to **pod 417 of the Agent Gateway**.
6. The **Device Command** then sends a **NATS request** to the subject `gw.pod-417`, which only that pod is subscribed to.
7. Pod 417 writes the command down laptop-X's WebSocket to the agent.
8. The agent replies to the pod through the same WebSocket.
9. The pod passes the listing back as the NATS reply.
10. The **File Browser** service stores it as a sorted snapshot in Redis, and returns the answer to the browser.

Bad scenario No. 1:

1. If laptop-X isn't in the registry, or its pod is dead, the admin sees **'device offline' in milliseconds**, not after a 10-second timeout.

**Region**: Each region runs its own copy of all of this: its own gateways, its own NATS cluster, its own Redis. A device always connects to its tenant's region, so a request never leaves its own region.

🗣️ "Two services, two responsibilities. The **File Browser Service knows about files**: permissions, paths, caching, paging. The **Device Command Service knows about reaching devices**: where they are, how to send them something, and how long to wait. It knows nothing about files. When delete, rename and restart move onto it, none of the routing work is repeated. It could start as a module inside the File Browser Service, and be split out when the second feature needs it."

---

## 4. Deep dives

🗣️ "I think the four most interesting parts are: **routing a command to the right gateway pod**, **request/response when the agent has no request ID**, **huge folders**, and **security and tenant isolation**. I'd like to start with routing, since everything else depends on it."

### - A. Routing a command to the right pod

**The problem**: a WebSocket is a connection to **one specific pod**. Laptop X's socket lives on pod 417 and nowhere else, so only pod 417 can send it anything. The File Browser request could land on any instance of any service. Something has to answer "where is laptop X right now?", and then get the command there.

**How it works today**:

```text
Actions service ── PUBLISH "commands" { deviceId: laptop-X, action: restart } ──► Redis
                                                                                    │
                     ┌──────────────────┬──────────────────┬───────── ... ─────────┤ every pod gets it
                     ▼                  ▼                  ▼                        ▼
                  pod-1              pod-2              pod-417                 pod-1000
            for each of my 50k   for each of my 50k   for each of my 50k     for each of my 50k
            connections:         connections:         connections:           connections:
              not here             not here             FOUND, send it         not here
```

It's simple, and for a few restarts and shutdowns per second it works fine: 1,000 pods each do a quick loop, and nobody notices. But it **can't carry this feature**:

- **The cost is pods × commands.** At 20,000 listings per second per region, that's 20 million deliveries per second, all pushed out by **a single Redis channel**, which lives on one Redis node. 999 of every 1,000 deliveries are wasted.
- **Scaling makes it worse.** Adding gateway pods to handle more devices means every command is delivered to even more pods.
- **The loop is linear.** Each pod scans up to 50,000 connections per command. That's fixable on its own (a `Map<deviceId, connection>` gives a direct lookup), but the wasted deliveries remain.
- **Nobody answers.** If no pod has the device, the command just disappears. The sender can't tell "offline" from "slow", and there's no path for a result to come back.
- **Silent loss.** Redis pub/sub doesn't store anything. If a pod's subscription drops for a moment, the commands sent during that moment are gone.
- **Duplicates.** If a device briefly has two connections (a new one, plus an old one that isn't detected as dead yet), two pods both find it and both send the command.

🗣️ "Today's routing is a **broadcast**: we shout every command at every pod, and the one that has the device sends it. The cost grows with **pods × commands**, and there's no way to say 'offline' or to send a result back. What's missing is a **registry**: something that knows **where** each device is, so we send **one message to one pod**."

**Options for delivering the command**:

| Option                                                       | Verdict                                                                                                                          |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| **Keep the broadcast** (what runs today)                     | ❌ 20M deliveries/s per region through one Redis channel, and no reply path                                                      |
| Keep the broadcast, but replace each pod's loop with a `Map` | 🟡 A good quick win for CPU, but every pod still receives every command, and there's still no reply                              |
| A registry + REST call to the pod's IP address               | ❌ Pods restart and IPs get reused, and we'd hand-build timeouts and reply matching                                              |
| A registry + Redis pub/sub, one channel per pod              | 🟡 Already in the stack, but one-way only. Reply channels, matching and timeouts would all be hand-built.                        |
| Kafka                                                        | ❌ Built for durable logs read later, not "send to this one pod and answer me within a second"                                   |
| A channel per **device** (Redis or NATS), with no registry   | 🟡 The broker does the routing, but 200M subscriptions across a cluster is a risky amount of state, and Redis still has no reply |
| **A registry + NATS, one subject per pod**                   | ✅ One registry lookup, one message. **Request/reply and timeouts are built into NATS.**                                         |

**The decision**:

1. **Each gateway pod subscribes to its own NATS subject**, `gw.{podId}`, where `podId` is the pod's unique name. When the pod dies, the subscription disappears with it.
2. **Each pod keeps a `Map<deviceId, connection>`** in memory, so finding the socket is a direct lookup instead of a loop.
3. **On connect**, the pod writes `conn:{deviceId} → { podId, connectionId }` to the Redis registry. A newer connection simply overwrites an older one.

Building a registry from scratch means designing for its classic failure modes up front:

- **A crashed pod leaves stale entries**, because its disconnect handlers never run. So **liveness is tracked per pod, not per device**: each pod refreshes `pod:{podId}` with a 15-second TTL. A device entry pointing at a dead pod means "offline", and it's cleaned up lazily. That's ~1,000 heartbeat writes per region instead of millions. Device entries only change on connect and disconnect, which is tens of thousands of writes per second.
- **The reconnect race**: laptop X drops from pod 12 and reconnects to pod 417, which writes `laptop-X → pod-417`. Then pod 12's slow cleanup runs and **deletes the new entry**, and an online device looks offline. So **on disconnect**, a pod deletes the entry **only if it still holds its own `connectionId`**. A small Lua script makes the check and the delete atomic.
- **A stale entry slips through anyway**: if nobody is subscribed to `gw.pod-417`, NATS answers **"no responders"** immediately instead of waiting for the timeout. If pod 417 is alive but no longer holds laptop X, it answers `NOT_CONNECTED`. Both become `409 DEVICE_OFFLINE` within milliseconds.

🗣️ "The registry answers **where**, NATS does the **delivery and the reply**. A `connectionId` with **compare-and-delete** handles the reconnect race, and **pod-level liveness** instead of per-device TTLs keeps the registry from drowning in heartbeat writes."

Plain NATS doesn't store messages: if a command is lost, the caller gets a timeout and the admin clicks again. That's the right trade-off for an interactive listing, since nobody wants a folder listing delivered five minutes late.

**Migrating off the broadcast without breaking restart and shutdown**:

1. Deploy gateways that do **both**: they stay subscribed to the old broadcast channel, so restart and shutdown keep working, and they also write registry entries and subscribe to `gw.{podId}`.
2. **The rolling deploy itself fills the registry.** Every pod restarts, so every device reconnects and gets registered. No backfill script needed. The file browser launches only after the rollout is complete.
3. Move restart and shutdown onto the Device Command Service. As a bonus, they get confirmations and timeouts for the first time.
4. Unsubscribe the gateways from the broadcast channel, and delete the loop.

🗣️ "This is a **strangler-style migration**: the new path runs **side by side** with the broadcast, existing commands move over one at a time, and the broadcast is removed only when nothing uses it."

### - B. Request/response without a request ID

**The problem**: the agent's `listDir` reply doesn't echo back any ID. Suppose two commands are in flight to laptop X, `C:\Users` and `C:\Windows`. When a listing comes back, which request does it answer?

The matching has to happen in **the gateway pod**, because it's the only place that sees both the outgoing command and the incoming reply on that socket.

**Options**:

1. **Match by content** (does the listing look like `C:\Users`?) ❌ The reply doesn't reliably say which folder it lists. Two empty folders look identical.
2. **One command in flight per device** ✅ The next listing from laptop X answers the one command in flight. Anything else waits in a small queue.

**The decision: a per-device command slot in the gateway pod**:

```text
laptop-X slot:   in flight:  fs.listDir C:\Users         (sent 1.2s ago)
                 queued:     fs.listDir C:\Windows
                             fs.listDir C:\Users         ← same as in flight: shares its result
```

- **One command in flight per device.** The queue is small (say 8). When it's full, the request is rejected with "device busy".
- **Coalescing for free**: if an identical command is already in flight or queued, the new request waits for that result instead of being sent again. Two admins opening the same folder cost the device one listing.
- The slot lives in the pod's memory. If the pod dies, the socket dies with it, so nothing that matters is lost.

**The nasty edge case: a late reply.** `C:\Users` times out after 10 seconds, so the admin gets a 504. If the pod moved on and sent `C:\Windows`, and _then_ the slow `C:\Users` listing arrived, **it would be shown as the contents of `C:\Windows`**. That's wrong data, shown silently, which is worse than an error.

- After a timeout, the slot stays **draining**: nothing new is sent until the late reply arrives. That reply isn't wasted: it's put in the cache as `C:\Users`, so a retry is instant.
- If no reply comes within a hard limit (say 60 seconds), the pod **closes the socket**. The agent reconnects with a clean state. That's rare, and much better than mixing up listings.

🗣️ "Without a request ID, we get **correctness from serialization**: one command in flight per device, so the next reply can only belong to it. A timed-out command keeps the slot until its **late reply** shows up, so a reply can never be matched to the wrong request."

The price is that one huge folder blocks the next click on that same device, never on other devices. For read-only browsing that's acceptable. **It is not acceptable for delete and rename**: there, the agent must echo a `commandId` and dedupe on it. That's the first item for the next agent version (see the variations below).

### - C. Huge folders

**The problem**: the agent has no paging. `C:\Windows\System32` comes back as ~20,000 entries in one ~3 MB message, and some temp or cache folders are far bigger. That breaks things in three places:

1. **The WebSocket**: the gateway must accept large frames. We set a hard cap (say 64 MB) so one device can't exhaust a pod's memory, and enable compression if the agent supports it. Listing JSON is very repetitive, so it compresses roughly 10×.
2. **NATS**: its default message size limit is **1 MB**. Rather than raise it a lot, the gateway uses the **claim-check pattern**: a large listing is written to Redis, and only its key travels in the NATS reply.
3. **The browser**: rendering 20,000 rows from a 3 MB JSON response is slow, and most of it will never be looked at.

**The decision: snapshot once, page from the snapshot.**

```text
first request:   device ──3 MB──► File Browser Service
                                   sort (folders first, then by name), compress
                                   store as fs:snap:{snapshotId}, TTL 60s
                 browser ◄── entries 1-200 + cursor { snapshotId, offset: 200 }

next page:       browser ── cursor ──► File Browser Service ──► Redis snapshot ──► entries 201-400
                 (no trip to the device)
```

🗣️ "This is the one place where **offset-based paging is the right choice**. Offset paging normally breaks when items are inserted, but **a snapshot never changes**. If the snapshot expires, the API returns `410 Gone`, and the browser just reopens the folder."

**Caching**: `fs:{tenantId}:{deviceId}:{path}` points to the latest snapshot for **5 seconds**, which matches "a few seconds old is fine". It serves the back button, refreshes, a tree expand followed by a click on the same folder, and two admins looking at the same device. Inside each File Browser pod, **single-flight** makes concurrent identical requests share one call. Across pods, the gateway's coalescing from deep dive B catches the rest.

🗣️ "The cache isn't there to cut overall load: each device's files are private, and few people look at them. It makes **repeat views and paging instant** and **protects the device from duplicate work**."

### - D. Security and tenant isolation

**The problem**: this feature lets someone read the disk of an employee's laptop, **with no notice on the device**. A bug here isn't a glitch, it's a privacy incident.

**Tenant isolation, checked on every request**:

- The tenant comes **only from the JWT**. Before any command is sent, the File Browser Service checks `device.tenant_id == jwt.tenantId` against Postgres (through a Redis cache).
- A device of another tenant returns **404**, exactly like a device that doesn't exist.
- The tenant ID is part of every cache key.
- The Device Command Service is internal-only, and keeps an **allowlist** of which commands each calling service may send. Only the File Browser Service can send `fs.*`.

**Permissions**: a new `device.fs.read` permission. Asking the permissions service 80,000 times per second is wasteful, so the result is cached per user for ~60 seconds.

🗣️ "The trade-off is that a revoked permission keeps working for up to a minute. For read-only browsing I think that's acceptable. For delete, I'd shorten the cache or skip it."

**Path validation**: the agent runs with high privileges, so the path is validated before it ever reaches the device:

- It must start with a drive letter (`C:\...`)
- Normalize it, and reject `..` segments
- **Reject UNC paths** (`\\server\share`). Otherwise an admin could make the agent read **network shares** with the device's credentials.
- Reject device paths (`\\?\`, `\\.\`), and enforce a maximum length

---

## 5. Wrap up: bottlenecks & failures

| What fails                            | What happens                                                                                                                                                                                                                                                               |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A gateway pod dies**                | Its ~50,000 devices reconnect to other pods, with **exponential backoff and jitter** so they don't stampede. In-flight commands get "no responders" or a timeout, so the admin sees "device unreachable, try again". New connections overwrite the stale registry entries. |
| **Gateway rolling deploy**            | The same thing, but planned: each pod closes its sockets **in small batches** over a few minutes, so the registry and the other pods never see a reconnect storm.                                                                                                          |
| **A device goes offline mid-browse**  | The socket closes, the pod fails the in-flight command immediately with `DEVICE_OFFLINE`, and the browser WebSocket pushes the new status to the admin's screen.                                                                                                           |
| **The agent hangs on a huge folder**  | 504 after 10 seconds. The slot drains until the late reply arrives, or the socket is reset after 60 seconds.                                                                                                                                                               |
| **A NATS node dies**                  | Each region runs a 3-node cluster, and clients reconnect automatically. Requests in flight during the blip time out and are retried.                                                                                                                                       |
| **A Redis registry shard fails over** | A few seconds where devices on that shard can't be located: `503`, retryable. Replicas take over, and gateways re-register devices if entries were lost.                                                                                                                   |
| **Permissions service is down**       | Cached permissions keep working until they expire, then requests **fail closed** with 503.                                                                                                                                                                                 |

**Monitoring**: command latency (p50 and p99) per command name, timeout rate, "offline" rate, how often the registry pointed at the wrong pod, how many slots are draining, queue rejections, and listing sizes.

**Bottlenecks at 10×**: routing is no longer one of them. With the registry, a command costs one lookup and one message no matter how many gateway pods there are, which is the opposite of the broadcast. The registry itself scales by adding Redis shards. One-command-per-device serialization is fine for browsing, but becomes painful once downloads and listings compete for the same device. That's the push for **agent v2**: echo a `commandId` (several commands in flight, each matched by ID), and support paging in `listDir`.

**Evolution**: finish the migration by moving restart and shutdown onto the Device Command Service and deleting the broadcast channel. Later, the same service could replace the unmaintained remote view signaling.

---

## 6. Variations the interviewer may throw

- **"Now add delete and rename."** → This is why the agent must echo a **`commandId`** first. The browser sends an **`Idempotency-Key`**, the Device Command Service uses it as the command ID, and the agent **dedupes** on it. A retry after a lost reply must never delete twice. A timeout means **"outcome unknown", not "failed"**, so the UI re-lists the folder to find out what actually happened. Then invalidate the parent folder's cache.
- **"Download a file?"** → **File bytes never go through the WebSocket or NATS.** The command is `fs.upload(path, presignedPutUrl)`: the agent uploads the file **directly to object storage** (S3), then the browser downloads it with a presigned GET URL. Progress updates go over the browser WebSocket. The command layer carries only control messages.
- **"Upload a file to the device?"** → The reverse: the browser uploads to object storage with a presigned URL, then a command tells the agent to download it to the target path.
- **"Mac and Linux too?"** → The same API with a more general path model: `listDrives()` becomes "list roots" (on Unix that's just `/`), and the path separator comes from the device's OS. Path validation is per OS.
- **"Show changes live while the admin is looking at a folder?"** → That needs file watchers in the agent, pushing change events through the gateway to the browser WebSocket, with a subscription per open folder. That's the same "push only to who's looking" idea as presence in the [Chat App](./chat-app.md).
- **"Why not let the browser talk to the device's gateway pod directly over its WebSocket?"** → The browser's connection lands on a random pod. Routing to the device's pod is exactly the problem we solved. Also, permissions, tenant checks and caching belong in one service, not spread across the gateways.

---

## 7. Lines to say (keep this)

> "Before designing, **discovery**: what exists, what's broken, what can I reuse? Here, **reaching a device and getting an answer back** didn't exist, so I'm building it once, as a **generic Device Command Service**."
>
> "Today's routing is a **broadcast**: every pod receives every command and loops over its connections. Its cost grows with **pods × commands**, and nobody can answer back."
>
> "A WebSocket lives on **one specific pod**. A **connection registry** answers _where_, and **NATS request/reply** on a **per-pod subject** does the delivery and the timeout. One lookup, one message."
>
> "**Compare-and-delete on a connection ID** handles the reconnect race, and **pod-level liveness** keeps heartbeats out of the registry."
>
> "We migrate **strangler-style**: the new path runs next to the broadcast, restart and shutdown move over, then the broadcast is deleted. The rolling deploy itself fills the registry."
>
> "No request ID from the agent, so **one command in flight per device**. A timed-out command keeps the slot until its **late reply** arrives, so replies can never be mismatched."
>
> "Huge folders are **snapshotted once** and paged from the snapshot. Offset paging is safe because **a snapshot never changes**. Big replies use the **claim-check pattern** to get around NATS's message size limit."
>
> "Listings are **disposable**: cached for seconds and never stored."
>
> "Tenant from the **JWT**, **404 not 403** for other tenants' devices, and the **path is validated** before it ever reaches the agent."
>
> "For delete and rename, the agent must echo a **command ID** for **idempotency**, and a timeout means **'unknown', not 'failed'**."

---

## 8. Appendix

### Data model

I'd put a cache near the File Browser service, for storing of a directory's listing.

A directory's listing is a short-lived cache entry. **That's a privacy feature**, not just a shortcut.

```text
connection registry (Redis, new)
  conn:{deviceId}   → { podId, connectionId, connectedAt }     written on connect, deleted on disconnect
  pod:{podId}       → "alive"   TTL 15s, refreshed every 5s by each gateway pod

listing cache      (Redis, new)
  fs:{tenantId}:{deviceId}:{path}  → snapshotId                TTL 5s   (freshness)
  fs:snap:{snapshotId}             → compressed, sorted listing TTL 60s  (paging)
```

🗣️ "The tenant ID is **part of every cache key**, so a bug can't serve one tenant's listing to another."
