# NATS - Production Checklist

## 1. Deployment

- [ ] **Run a cluster of 3 servers**, spread across availability zones. JetStream uses a majority vote, so use an **odd** number: 3 survives one server down, 5 survives two.
- [ ] **On Kubernetes, use the official Helm chart.** It sets up the StatefulSet, the cluster routes, the persistent volumes for JetStream, and the health probes.
- [ ] **Give JetStream real disks**: persistent volumes, sized for your stream limits plus headroom.
- [ ] **One cluster per region.** For multiple regions, connect the clusters into a supercluster rather than stretching one cluster across regions.

```bash
helm repo add nats https://nats-io.github.io/k8s/helm/charts/
helm install nats nats/nats --namespace messaging --create-namespace -f values.yaml
```

```yaml title="values.yaml"
config:
  cluster:
    enabled: true
    replicas: 3
  jetstream:
    enabled: true
    fileStore:
      pvc:
        size: 20Gi
  monitor:
    enabled: true # the HTTP monitoring endpoints, needed by the exporter

promExporter:
  enabled: true # a Prometheus metrics sidecar
  podMonitor:
    enabled: true # if you run the Prometheus Operator
```

Services connect to `nats://nats.messaging.svc.cluster.local:4222`.

## 2. Security

- [ ] **Require authentication.** NATS supports usernames and passwords, tokens, NKeys (public-key signatures, no shared secret), and JWT-based decentralized auth for large setups.
- [ ] **Enable TLS** for client connections, and for routes between servers if the network isn't trusted.
- [ ] **Give each service only the subjects it needs.** Permissions are allow/deny lists of subjects to publish and subscribe to. A gateway pod may subscribe to `gw.*`, but has no business publishing to `orders.>`.
- [ ] **Use accounts for isolation.** Each account is its own subject namespace: two accounts can both use `orders.created` without ever seeing each other's messages. Useful for separating teams, environments, or tenants.

## 3. Messages and subjects

- [ ] **Keep messages small.** The default max payload is 1 MB. Raising it a lot hurts everyone on the server. For large data, use the **claim-check pattern**: store the data in object storage, and send its key.
- [ ] **Agree on a subject naming scheme** before you have 50 services: `{domain}.{entity}.{event}`, general to specific, IDs as tokens.
- [ ] **Agree on a reply convention** for request/reply errors (an envelope, or a status header), and use it everywhere.
- [ ] **Use Core NATS only where losing a message is acceptable.** Anything that must happen goes through JetStream.

## 4. Clients

- [ ] **Name every connection** (`name: 'orders-service'`). It's the difference between "connection 4831 is a slow consumer" and "orders-service is a slow consumer".
- [ ] **List several servers**, and set `maxReconnectAttempts: -1`. The default gives up after 10 attempts.
- [ ] **Log connection status changes**: disconnect, reconnect, errors.
- [ ] **Drain on shutdown** (`await nc.drain()` on `SIGTERM`), so in-flight messages are finished, not dropped.
- [ ] **Set a timeout on every request**, chosen per operation, and handle "no responders" separately from timeouts.
- [ ] **Keep subscription handlers fast**, or the server disconnects the client as a slow consumer. Move slow work to a JetStream consumer, or spread it with a queue group.

## 5. JetStream

- [ ] **`num_replicas: 3`** for every stream you can't afford to lose.
- [ ] **Always set limits** on streams (`max_age`, `max_bytes`, or `max_msgs`). A stream without limits grows until the disk is full.
- [ ] **Explicit acks**, a sensible `ack_wait`, and a `max_deliver`, so a poison message doesn't loop forever.
- [ ] **Decide what happens after the last retry**: `term()` it, and publish it to a dead letter subject for a human to look at.
- [ ] **Publish with a `msgID`** for anything that's retried, so a retry doesn't create a duplicate.
- [ ] **Create streams and consumers in code or infrastructure-as-code** (a setup script, Terraform, or the NACK Kubernetes operator), never by hand in production.

## 6. Monitoring

- [ ] **Scrape the metrics** with the Prometheus exporter (`promExporter` in the Helm chart), or read the monitoring endpoints directly: `/varz`, `/connz`, `/jsz`, `/healthz`.
- [ ] **Alert on**:
  - **slow consumers**: a client couldn't keep up and was disconnected
  - **number of connections**: a sudden drop means clients can't reach the cluster
  - **JetStream storage**: used versus reserved
  - **consumer backlog**: `num_pending` (not yet delivered) and `num_ack_pending` (delivered, not yet acked) keep growing
  - **a server missing from the cluster**
- [ ] **Use the `nats` CLI for live debugging**: `nats sub '>'` shows every message on the system, which is gold in a staging environment and dangerous in production.
