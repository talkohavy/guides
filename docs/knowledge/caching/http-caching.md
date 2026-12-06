# HTTP Caching

> **The fastest request is the one that never reaches your server. HTTP caching lets browsers and CDNs answer for you, controlled by a few response headers.**

---

## 1. Who caches HTTP responses?

```text
browser ──► CDN edge ──► reverse proxy ──► your server
(private)   (shared)       (shared)
```

- **Private cache**: the browser. Stores responses for **one user**. Personal data is OK here.
- **Shared cache**: a CDN or a proxy. One cached response is served to **many users**. Personal data here is a **data leak**.

**Your server controls all of them with response headers.** The main one is `Cache-Control`.

---

## 2. `Cache-Control` directives

| Directive                     | Meaning                                                                                       |
| ----------------------------- | --------------------------------------------------------------------------------------------- |
| `max-age=600`                 | Fresh for 600 seconds. Until then, use it **without asking the server**.                     |
| `s-maxage=60`                 | Like `max-age`, but only for **shared** caches (CDNs). Overrides `max-age` there.            |
| `public`                      | Any cache may store it, including CDNs.                                                       |
| `private`                     | Only the browser may store it. CDNs must not.                                                 |
| `no-cache`                    | You **may** store it, but must **revalidate** with the server before every use.               |
| `no-store`                    | **Don't store it anywhere.** For sensitive data.                                              |
| `must-revalidate`             | Once stale, never serve it without revalidating (no "stale is better than nothing").          |
| `immutable`                   | It will **never** change during its `max-age`. Don't even revalidate on a page reload.       |
| `stale-while-revalidate=30`   | After expiry, you may serve it stale for 30 more seconds **while refreshing in the background**. |
| `stale-if-error=86400`        | If the server errors, you may serve the stale copy for up to a day.                           |

### The most misunderstood pair

- **`no-cache` does NOT mean "don't cache"**. It means "cache it, but check with me every time". With an `ETag`, that check is a cheap `304 Not Modified`.
- **`no-store` is the one that means "don't cache"**.

🗣️ "For `index.html` I'd use `no-cache`, not `no-store`. The browser keeps a copy but revalidates every time, so a deploy is picked up immediately, and when nothing changed, the server answers with a tiny 304."

---

## 3. Freshness vs validation

HTTP caching has 2 phases:

1. **Fresh** (within `max-age`): the cache answers **alone**. Zero requests to the server.
2. **Stale** (after `max-age`): the cache asks the server "**is my copy still good?**". That's a **conditional request**.

### - A. `ETag` + `If-None-Match`

The server tags each response with a version identifier, usually a hash of the content:

```http
HTTP/1.1 200 OK
Cache-Control: no-cache
ETag: "a1b2c3"

{ ...the full response... }
```

Next time, the browser sends the tag back:

```http
GET /api/products/42
If-None-Match: "a1b2c3"
```

If nothing changed, the server answers **without a body**:

```http
HTTP/1.1 304 Not Modified
ETag: "a1b2c3"
```

The browser reuses its copy. A round trip still happens, but no payload is transferred, and the server can often skip the expensive work.

- **Strong ETag** `"a1b2c3"`: byte-for-byte identical.
- **Weak ETag** `W/"a1b2c3"`: semantically the same (for example, the same data, compressed differently).

### - B. `Last-Modified` + `If-Modified-Since`

The same idea with a timestamp instead of a hash. Simpler, but only second-level precision, and less precise than a content hash.

🗣️ "With **ETags**, a stale response is **revalidated** with a conditional request, and when nothing changed, the server returns **304 Not Modified** with no body. You pay a round trip, but not the payload."

---

## 4. Recipes

| Resource                                       | Header                                                    | Why                                                                     |
| ---------------------------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Hashed static assets** (`app.3f2a9c.js`, `logo.81bd.png`) | `public, max-age=31536000, immutable`        | The URL changes when the content changes, so cache it "forever"        |
| **The HTML entry point** (`index.html`)        | `no-cache`                                                | Must pick up new deploys immediately, which point to new asset hashes  |
| **Public API data** (product list, articles)   | `public, max-age=0, s-maxage=60, stale-while-revalidate=30` | The CDN caches for 60s and refreshes in the background, browsers always ask the CDN |
| **User-specific API data** (my profile, my orders) | `private, no-cache` + `ETag`                         | Only the browser may keep it, and it always revalidates                 |
| **Sensitive data** (bank statements, tokens)   | `no-store`                                                | Never written to any disk or cache                                     |

---

## 5. Cache busting: how to "invalidate" a browser

You **can't** delete something from a million browsers. Once you've said `max-age=31536000`, those browsers will use that file for a year.

So instead of invalidating the content, **change the URL**:

```text
before deploy:   <script src="/assets/app.3f2a9c.js">
after deploy:    <script src="/assets/app.9e71d0.js">     ← new content hash, new URL
```

Build tools (Vite, Webpack) put a **hash of the file content** in the filename automatically. The HTML (served with `no-cache`) always points to the latest hashes, and the assets themselves can be cached forever.

🗣️ "Static assets get **content-hashed filenames** and are cached for a year as `immutable`. A deploy produces new filenames, so we never need to invalidate a browser cache. Only the small `index.html` is revalidated on every load."

---

## 6. `Vary`: when the same URL has different responses

`/api/products` may return different content depending on request headers: compressed or not, Hebrew or English. The `Vary` header tells caches **which request headers are part of the cache key**:

```http
Vary: Accept-Encoding, Accept-Language
```

Now a cache stores a separate copy per encoding and per language.

⚠️ Be careful:

- `Vary: Cookie` or `Vary: Authorization` on a shared cache creates **a separate copy per user**, so the hit ratio drops to almost zero. If the response is per-user, mark it `private` instead.
- **Forgetting** `Vary` when the response depends on a header means one user gets another user's variant (the wrong language, or worse).

---

## 7. CDN-specific concepts

| Concept                       | What it is                                                                                     |
| ----------------------------- | ---------------------------------------------------------------------------------------------- |
| **Edge / PoP**                | A CDN location near the users. Cached responses are served from there.                         |
| **Origin**                    | Your server (or S3 bucket) behind the CDN.                                                     |
| **Cache key**                 | What the CDN uses to tell responses apart: by default, the URL. Can include headers, cookies, query params. |
| **Purge / invalidation**      | Telling the CDN to drop a URL (or everything with a tag) before its TTL.                      |
| **Surrogate keys / cache tags** | Tag responses (`product-42`), then purge everything with that tag in one call (Fastly, Cloudflare, Akamai). |
| **Origin shield**             | A middle cache layer between the edges and the origin, so 200 edges missing at once become 1 origin request. |
| **Request collapsing**        | The CDN merges concurrent misses for the same URL into one origin request (stampede protection, built in). |
| **`CDN-Cache-Control` / `Surrogate-Control`** | Headers that set the CDN's TTL separately from the browser's.                   |

🗣️ "The CDN caches public responses with `s-maxage` and **collapses concurrent misses**, and an **origin shield** in front of the origin means a viral URL causes one origin request, not one per edge. When data changes, we **purge by tag**, so one product update clears every page that shows it."

### The classic CDN disaster

A response with personal data (`/api/me`) is served with `public` or without any cache header, and the CDN is configured to cache everything. User A's profile is now served to user B.

Rules:

- **Default to `private` or `no-store`** for anything behind authentication.
- Most CDNs **won't cache responses with `Set-Cookie`** by default. Don't override that blindly.
- Only cache `GET` (and `HEAD`). Never `POST`, `PUT`, `DELETE`.

---

## 8. Caching inside the frontend app

Beyond the browser's HTTP cache, the frontend often has its own data cache:

### React Query / SWR

Both are built around **stale-while-revalidate**: show the cached data immediately, refetch in the background, then update the UI.

- **`staleTime`** (React Query): how long data counts as fresh. While fresh, no refetch.
- **`gcTime`** (formerly `cacheTime`): how long unused data stays in memory before being garbage collected.
- **Invalidation after a mutation**: `queryClient.invalidateQueries({ queryKey: ['todos'] })`, which is the same "delete on write" idea as in a backend cache.

🗣️ "On the frontend I'd use React Query: cached data renders instantly, a background refetch keeps it fresh, and after a mutation we **invalidate the related query keys**. It's cache-aside with stale-while-revalidate, in the browser."

### Service Workers

A Service Worker can intercept requests and choose a strategy per route (the names come from Workbox):

| Strategy                   | Behavior                                                     | Good for                          |
| -------------------------- | ------------------------------------------------------------ | --------------------------------- |
| **Cache first**            | Use the cache, go to the network only on a miss              | Hashed static assets, fonts       |
| **Network first**          | Try the network, fall back to the cache when offline         | API data, HTML                    |
| **Stale-while-revalidate** | Answer from the cache, update it from the network in the background | Avatars, non-critical data |
| **Network only / cache only** | Exactly what they say                                     | Payments / pre-cached app shell   |

---

## Minimal mental model (keep this)

> **Private** cache = the browser (one user). **Shared** cache = CDN/proxy (everyone). Personal data never goes to a shared cache.
>
> `max-age` = fresh, use without asking. After that, **revalidate** with `ETag` → `304 Not Modified`.
>
> **`no-cache` = store but always revalidate. `no-store` = never store.**
>
> Hashed assets: `public, max-age=31536000, immutable`. HTML: `no-cache`. User data: `private`. Secrets: `no-store`.
>
> You can't invalidate a browser, so **change the URL** (content hashes).
>
> `Vary` adds request headers to the cache key. CDNs add **purge by tag**, **origin shield**, and **request collapsing**.
>
> Frontend libraries (React Query, SWR) are **stale-while-revalidate** caches with **invalidate on mutation**.
