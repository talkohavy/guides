# NATS - Running Locally

## 1. A single server with Docker

```bash
docker run -d --name nats -p 4222:4222 -p 8222:8222 nats:2.15 --jetstream --http_port 8222
```

- `--jetstream`: turns on JetStream (persistence). Without it, you get Core NATS only.
- `--http_port 8222`: turns on the **monitoring** HTTP endpoints.

The ports NATS uses:

| Port   | Used for                          |
| ------ | --------------------------------- |
| `4222` | Clients (your services)           |
| `8222` | Monitoring (HTTP, read-only JSON) |
| `6222` | Cluster routes (server-to-server) |

Check that it's up:

```bash
curl -s localhost:8222/varz | head -20
```

The most useful monitoring endpoints:

| Endpoint   | Shows                                                                |
| ---------- | -------------------------------------------------------------------- |
| `/varz`    | Server info: version, limits (`max_payload`), memory, message counts |
| `/connz`   | Connected clients, with their names and pending bytes                |
| `/subsz`   | Subscription statistics                                              |
| `/routez`  | Cluster connections to other servers                                 |
| `/jsz`     | JetStream: streams, consumers, storage used                          |
| `/healthz` | Health check, for Kubernetes probes                                  |

Without Docker, on macOS:

```bash
brew install nats-server
nats-server --jetstream --http_port 8222
```

## 2. The `nats` CLI

The `nats` CLI is the Swiss army knife: publish, subscribe, send requests, and manage streams and key-value buckets.

```bash
brew tap nats-io/nats-tools
brew install nats-io/nats-tools/nats
```

Or, without installing anything, use the official `nats-box` image, which has the CLI inside:

```bash
docker run --rm -it natsio/nats-box:latest
# inside the container, point it at the server on your machine:
nats -s nats://host.docker.internal:4222 pub hello world
```

Save the server address in a **context**, so you don't repeat `-s` on every command:

```bash
nats context add local --server nats://localhost:4222 --description "Local dev" --select
nats context ls
```

## 3. Try it from the terminal

**Publish / subscribe.** In terminal 1:

```bash
nats sub "orders.>"
```

In terminal 2:

```bash
nats pub orders.created '{"id":1}'
nats pub orders.eu.created '{"id":2}'
```

Terminal 1 shows both, because `orders.>` matches any number of tokens after `orders.`:

```text
[#1] Received on "orders.created"
{"id":1}

[#2] Received on "orders.eu.created"
{"id":2}
```

**Request / reply.** In terminal 1, start a responder that answers every request on `time.now`:

```bash
nats reply time.now 'it is noon'
```

In terminal 2:

```bash
nats request time.now ''
```

```text
Sending request on "time.now"
Received with rtt 1.277375ms
it is noon
```

Stop the responder and send the request again: it fails right away with "no responders", not after a timeout.

**Publish many messages** (handy for testing queue groups). `{{.Count}}` is replaced by the message number:

```bash
nats pub jobs "job {{.Count}}" --count 100
```

## 4. A 3-node cluster with Docker Compose

Production runs NATS as a cluster of 3. Running one locally is the best way to see failover and replicated JetStream streams in action.

```yaml title="docker-compose.yml"
services:
  nats-1:
    image: nats:2.15
    command:
      - --name=nats-1
      - --cluster_name=local
      - --cluster=nats://0.0.0.0:6222
      - --routes=nats://nats-1:6222,nats://nats-2:6222,nats://nats-3:6222
      - --jetstream
      - --store_dir=/data
      - --http_port=8222
    ports:
      - '4222:4222'
      - '8222:8222'
    volumes:
      - nats-1-data:/data

  nats-2:
    image: nats:2.15
    command:
      - --name=nats-2
      - --cluster_name=local
      - --cluster=nats://0.0.0.0:6222
      - --routes=nats://nats-1:6222,nats://nats-2:6222,nats://nats-3:6222
      - --jetstream
      - --store_dir=/data
      - --http_port=8222
    ports:
      - '4223:4222'
    volumes:
      - nats-2-data:/data

  nats-3:
    image: nats:2.15
    command:
      - --name=nats-3
      - --cluster_name=local
      - --cluster=nats://0.0.0.0:6222
      - --routes=nats://nats-1:6222,nats://nats-2:6222,nats://nats-3:6222
      - --jetstream
      - --store_dir=/data
      - --http_port=8222
    ports:
      - '4224:4222'
    volumes:
      - nats-3-data:/data

volumes:
  nats-1-data:
  nats-2-data:
  nats-3-data:
```

- `--cluster_name`: all 3 servers must use the same name.
- `--cluster`: where this server listens for other servers.
- `--routes`: the other servers to connect to. Listing itself is harmless, so all 3 can share the same list.
- `--store_dir`: where JetStream keeps its data. It's a volume, so streams survive restarts.

```bash
docker compose up -d
```

Check that JetStream formed a cluster and elected a leader:

```bash
curl -s localhost:8222/jsz | grep -A3 meta_cluster
```

Connect a client with **all 3 addresses**, so it can fail over:

```js
const nc = await connect({ servers: ['localhost:4222', 'localhost:4223', 'localhost:4224'] });
```

Now a stream with `num_replicas: 3` is stored on all 3 servers, with one leader and two followers:

```text
replicas 3   leader nats-2   followers [ 'nats-1', 'nats-3' ]
```

Stop the leader with `docker compose stop nats-2`. The client reconnects to another server, the remaining two elect a new leader, and publishing keeps working:

```text
leader now nats-1   replicas [ 'nats-2: offline', 'nats-3: current' ]
```

A stream with 3 replicas survives **one** server down. With two down, it has no majority, and stops accepting writes until a server comes back.
