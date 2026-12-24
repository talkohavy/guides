# NATS - Key-Value Store

## 1. What is it?

The **Key-Value store** (KV) is a bucket of keys and values, built on top of JetStream. Under the hood, each bucket is a stream, and each key is a subject. That gives it a few features a plain cache doesn't have:

- **Watch**: get notified the moment a key changes. No polling.
- **History**: keep the last N values of each key.
- **Optimistic concurrency**: "update this key only if it's still at revision 7".
- **TTL**: entries expire automatically.
- **Replication**: like any stream, a bucket can be stored on 3 servers.

Typical uses: **configuration and feature flags** pushed live to every instance, **service state** shared across instances, **leader election and locks**, and small registries ("which pod is handling X").

It's **not a database**: there are no queries, only lookups by key, and values are limited by the max message size (1 MB by default).

## 2. Create a bucket

```js title="src/kv.js"
import { Kvm } from '@nats-io/kv';
import { nc } from './nats.js';

const kvm = new Kvm(nc);

export const flags = await kvm.create('feature-flags', {
  history: 5, // keep the last 5 values of each key
  // ttl: 60_000,     // expire entries after 60s (milliseconds)
  // replicas: 3,     // in production
});
```

`kvm.create()` is **idempotent**. It opens an existing bucket, and if one doesn't exist first - it creates it. If you only want to open an existing bucket, and definitely not create a new one, use `kvm.open('feature-flags')` instead.

## 3. Put, get, delete

```js
const revision = await flags.put('checkout.new-flow', JSON.stringify({ enabled: true, percent: 20 }));

const entry = await flags.get('checkout.new-flow');
entry?.json(); // { enabled: true, percent: 20 }
entry?.revision; // 1

await flags.delete('checkout.new-flow');
```

`get()` returns `null` if the key was never set.

Keys can contain dots, which lets you group them, and watch a whole group with a wildcard (`checkout.*`).

## 4. Optimistic concurrency

Two instances read a value, change it, and write it back. Without care, one write silently overwrites the other. `update()` fixes that: it only writes if the key is still at the revision you read.

```js
const entry = await flags.get('checkout.new-flow');
const value = entry.json();
value.percent = 50;

try {
  await flags.update('checkout.new-flow', JSON.stringify(value), entry.revision);
} catch (err) {
  // someone else changed it after we read it: re-read and try again
  console.log(err.message); // wrong last sequence: 2
}
```

`create()` is the same idea for new keys: it **fails if the key already exists**. That's a simple **lock**, or a leader election: whoever creates the key first wins.

```js
const locks = await kvm.create('locks', { ttl: 30_000 }); // every lock expires after 30s

try {
  await locks.create('nightly-report', process.env.POD_NAME);
  await runNightlyReport(); // we got the lock
} catch {
  // another instance holds the lock
}
```

The TTL means a crashed holder can't block everyone forever. It also means the lock expires after 30 seconds **even if the holder is still working**, so pick a TTL longer than the job, or keep refreshing the key while the job runs.

## 5. Watch for changes

```js
const watcher = await flags.watch({ key: 'checkout.*' });

for await (const e of watcher) {
  console.log(e.key, e.operation, e.revision, e.string());
}
```

```text
checkout.new-flow PUT 2 {"enabled":true,"percent":50}
checkout.dark-mode PUT 3 {"enabled":false}
checkout.dark-mode DEL 4
```

When the watch starts, it first delivers the **current value of every matching key**, then every change after that. So a single watch both loads the initial state and keeps it up to date.

## 6. Real example: live feature flags

Every instance keeps the flags in memory, updated live. Changing a flag takes effect across the whole fleet in milliseconds, with no restart and no polling:

```js title="src/feature-flags.js"
import { Kvm } from '@nats-io/kv';
import { nc } from './nats.js';

const kvm = new Kvm(nc);
const bucket = await kvm.create('feature-flags');
const flags = new Map();

const watcher = await bucket.watch();

(async () => {
  for await (const e of watcher) {
    if (e.operation === 'PUT') flags.set(e.key, e.json());
    else flags.delete(e.key); // DEL or PURGE
  }
})();

export function isEnabled(flag) {
  return flags.get(flag)?.enabled === true;
}
```

Flip a flag from the CLI, and every instance sees it:

```bash
nats kv put feature-flags checkout.new-flow '{"enabled":true}'
```

## 7. The same from the CLI

```bash
nats kv add feature-flags --history 5
nats kv put feature-flags checkout.new-flow '{"enabled":true}'
nats kv get feature-flags checkout.new-flow
nats kv watch feature-flags          # stream every change to the terminal
nats kv ls feature-flags             # list keys
nats kv rm feature-flags -f          # delete the bucket
```
