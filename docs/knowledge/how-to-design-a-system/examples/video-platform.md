# Design a Video Platform

> **Archetype: heavy media & async pipelines.** The core skills: direct-to-storage uploads, background processing with queues and workers, adaptive streaming, and CDNs.

Prompt: _"Design YouTube. Users upload videos, and others watch them."_

---

## 1. Requirements

### Functional

1. Upload a video (can be several GB)
2. The video is processed into multiple qualities (240p up to 1080p / 4K)
3. Watch a video, with smooth playback on any connection
4. Video metadata: title, description, thumbnail, view count

**Out of scope**: recommendations, comments, live streaming, monetization. I'll mention where search fits.

### Non-functional

- **Scale**: 500,000 uploads per day, 1 billion views per day
- **Playback starts fast** (under 2 seconds) and doesn't buffer
- **Uploads are reliable**: a 3 GB upload shouldn't restart from zero because the Wi-Fi dropped
- **Eventual consistency is fine**: a video can become available a few minutes after upload
- **Highly available** and **durable**: an uploaded video is never lost

🗣️ "There are two completely different flows here. **Upload** is a write-heavy **asynchronous pipeline**: it can take minutes and that's fine. **Watching** is a massively read-heavy **delivery problem**: it must be instant, everywhere in the world. I'll design them separately."

---

## 2. Estimates

```text
uploads:    500k per day ≈ 6 per second
raw size:   average 300 MB → 500k × 300 MB = 150 TB per day of raw video
processed:  multiple qualities add roughly another 50-100%
            → ~250 TB per day ≈ 90 PB per year

views:      1B per day ≈ 12,000 per second (peak ~30,000)
egress:     1B views × ~50 MB watched on average = 50 PB per day
            50 PB ÷ 100,000 seconds ≈ 500 GB/s ≈ 4 Tbps
```

🗣️ "Three conclusions. **Uploads are only 6 per second, but each one is huge**, so the bytes must never pass through our API servers. **90 PB per year** can only live in **object storage**. And **4 terabits per second of egress** is impossible from our own data center. **A CDN isn't an optimization here, it's the only way this works.**"

---

## 3. API

```text
POST /v1/videos                       { title, description, sizeBytes, contentType }
     → 201 { videoId, upload: { uploadId, partSize, presignedPartUrls... } }

PUT  <presigned S3 URL for part N>    (client → S3 directly, not through our API)

POST /v1/videos/{videoId}/complete    { parts: [{ partNumber, etag }...] }
     → 202 { status: "PROCESSING" }

GET  /v1/videos/{videoId}             → { title, status, thumbnailUrl, manifestUrl, views }
```

🗣️ "The upload API never receives video bytes. It hands out **presigned URLs**, and the client uploads **directly to object storage**, in parts. Our API only deals with small JSON."

---

## 4. Data model

```text
videos  (Postgres, sharded by video_id later)
  video_id      PK
  owner_id
  title, description
  status        -- UPLOADING / PROCESSING / READY / FAILED
  raw_key       -- s3://raw-videos/{video_id}/source.mp4
  manifest_key  -- s3://processed/{video_id}/master.m3u8
  duration_sec, created_at

video_renditions
  video_id, quality (240p / 480p / 720p / 1080p), codec, bitrate, status

Object storage (S3):
  raw-videos/       original uploads
  processed/        segments + manifests per quality, served through the CDN
```

🗣️ "Metadata is small and relational, so it's in Postgres. The videos themselves are **blobs in object storage**: cheap, practically unlimited, and designed for eleven nines of durability. **The database only stores keys**, never the bytes."

---

## 5. High-level design

```text
UPLOAD FLOW (asynchronous)

 client ──► Upload API ──► Postgres (status: UPLOADING)
   │            │
   │            └── presigned multipart URLs
   ▼
 S3 raw bucket ──► "object created" event ──► queue
                                                │
                                                ▼
                                   ┌────────────────────────┐
                                   │   Processing pipeline   │
                                   │  split into chunks      │
                                   │  transcode in parallel  │ ──► S3 processed bucket
                                   │  generate thumbnails    │
                                   │  build HLS manifests    │
                                   └───────────┬────────────┘
                                               │ VideoReady event
                                               ▼
                                Postgres (status: READY) + notify uploader + index for search


WATCH FLOW (read-heavy)

 player ──► GET /videos/{id} ──► Video API ──► cache ──► Postgres     (metadata + manifest URL)
   │
   └──► CDN edge ── cache miss ──► S3 processed bucket (origin)       (video segments)
```

Tracing an upload:

> "The creator selects a 3 GB file. The app calls `POST /videos`, we create a row with status UPLOADING and return presigned URLs for each part. The app uploads the parts directly to S3, several in parallel, retrying failed parts. Then it calls `complete`. S3 assembles the file and emits an event to the queue. The processing pipeline picks it up, transcodes it into every quality, writes the segments to the processed bucket, and flips the status to READY. The creator gets a notification."

Tracing a view:

> "A viewer opens the video page. The Video API returns metadata from the cache, including the manifest URL. The player downloads the manifest, then the video segments, **from the nearest CDN edge**. For a popular video, the edge already has the segments, and our origin never sees the request."

---

## 6. Deep dives

### - A. Uploading big files

- **Presigned URLs**: the client uploads straight to S3. Our API servers stay small, stateless and cheap, and don't spend their bandwidth relaying bytes.
- **Multipart upload**: the file is split into parts (say 10 MB). Parts upload in parallel (faster), and a failed part is retried alone (resumable). If the app closes, it resumes from the last completed part.
- **Validation**: check size and content type before handing out URLs, and check the actual file (it's really a video, no malware) in the pipeline.
- **Cleanup**: a lifecycle rule deletes incomplete multipart uploads after a day.

🗣️ "Uploads go **direct-to-storage** with **presigned multipart URLs**: parallel, **resumable**, and our servers never touch the bytes."

### - B. The processing pipeline

Transcoding a 1-hour video on one machine can take longer than the video itself. So:

1. **Split** the raw video into chunks (for example, 10 seconds each)
2. **Transcode each chunk into each quality in parallel**, on many workers
3. **Merge** and build the manifests
4. Generate thumbnails in parallel

That's a **DAG** (directed acyclic graph) of tasks: some run in parallel, some wait for others.

```text
           ┌──► chunk 1 → 240p, 480p, 720p, 1080p ──┐
split ─────┼──► chunk 2 → 240p, 480p, 720p, 1080p ──┼──► build manifests ──► mark READY
           └──► chunk N → ...                     ──┘
      └──► thumbnails ──────────────────────────────┘
```

Reliability rules:

- Tasks come from a **queue**, and workers **autoscale on queue depth**. A burst of uploads becomes a longer backlog, not an outage.
- **At-least-once** delivery: if a worker dies mid-task, the message becomes visible again after a timeout and another worker retries it.
- So every task is **idempotent**: "transcode chunk 7 to 720p" writes to a deterministic key (`processed/{videoId}/720p/chunk-7.ts`). Running it twice just overwrites the same file.
- After N failures, a task goes to a **dead letter queue**, and the video is marked FAILED with an alert.
- Workers can run on **spot instances**: cheap machines that can be taken away at any time. Idempotent retries make that safe.

🗣️ "Processing is an **asynchronous DAG of idempotent tasks**, pulled from a queue by **autoscaled workers**. We **parallelize at the chunk level**, so a long video takes minutes instead of hours, and a crashed worker just means a retry."

### - C. Streaming: adaptive bitrate + CDN

**Adaptive bitrate streaming** (HLS or DASH):

- Each quality is cut into small **segments** of 2-6 seconds.
- A **manifest** file lists the available qualities and their segments.
- The **player measures its bandwidth** and picks the quality for the next segment. Train enters a tunnel → it drops to 360p for a few segments instead of buffering, then climbs back.

```text
master.m3u8
  ├── 1080p.m3u8 → seg-001.ts, seg-002.ts, ...
  ├── 720p.m3u8  → seg-001.ts, seg-002.ts, ...
  └── 360p.m3u8  → seg-001.ts, seg-002.ts, ...
```

**CDN**:

- Segments are static, immutable files, which makes them **perfect to cache**: long TTLs, no invalidation ever needed.
- **Popular videos** are served almost entirely from the edge. The **long tail** (old videos with few views) is fetched from the origin on demand.
- For a highly anticipated release, **pre-warm** the CDN by pushing the segments to edge locations ahead of time.
- Start playback fast: the player requests a low quality first segment, then climbs.

🗣️ "Playback uses **adaptive bitrate streaming** over HLS: small segments in multiple qualities, and the player switches quality per segment based on its bandwidth. Segments are **immutable**, so they're **cached at the CDN edge** with long TTLs. Popular content is served from the edge, the long tail from the origin."

### - D. View counts

1 billion views a day is 12,000 increments per second, concentrated on viral videos. Don't `UPDATE videos SET views = views + 1` per view.

🗣️ "The player emits view events to Kafka. A stream processor **aggregates them per video per minute**, and writes the totals in batches. View counts are **eventually consistent**, a few minutes late is fine, and this also lets us filter out fake views before counting them."

---

## 7. Wrap up: bottlenecks & failures

| What fails                       | What happens                                                                                          |
| -------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **A transcoding worker dies**    | The task's message becomes visible again, another worker retries it. Idempotent output keys make it safe. |
| **Upload interrupted**           | Multipart: resume from the last completed part.                                                        |
| **Processing backlog grows**     | Queue absorbs it, autoscaling adds workers. Videos take longer to become READY, nothing is lost.      |
| **A CDN region has problems**    | Traffic shifts to other edges, or a second CDN provider (multi-CDN) for critical regions.             |
| **Origin overloaded by a viral video** | An **origin shield** (a mid-tier cache between the edges and S3) collapses many edge misses into one origin request. |

Next steps: a search index (Elasticsearch) fed by a `VideoReady` event or change data capture, and multi-region metadata for lower latency worldwide.

---

## 8. Variations the interviewer may throw

- **"Dropbox / Google Drive?"** → Same upload pattern (presigned, chunked, resumable), plus **content-based chunking with deduplication**: hash each chunk, and only upload chunks the server doesn't already have. Syncing a 1 GB file with a 1-byte change uploads one chunk.
- **"Instagram photo upload?"** → Same pipeline, simpler tasks: resize into a few sizes, strip metadata, generate a thumbnail, serve through the CDN.
- **"Netflix?"** → Same streaming design, but with a known catalog: **pre-position** content on edge servers during off-peak hours, before anyone asks for it.

---

## Lines to say (keep this)

> "Two separate flows: an **asynchronous upload pipeline**, and a **read-heavy delivery path**."
>
> "Uploads are **direct-to-storage** with **presigned multipart URLs**: parallel and **resumable**, and our servers never touch the bytes."
>
> "Videos are **blobs in object storage**, the database only stores **keys and metadata**."
>
> "Processing is a **DAG of idempotent tasks** from a queue, with **autoscaled workers** and **chunk-level parallelism**. Failures go to a **dead letter queue**."
>
> "Playback is **adaptive bitrate streaming**: segments in multiple qualities, the player picks per segment."
>
> "Segments are **immutable**, so they're **cached at the CDN edge** with long TTLs. At 4 Tbps of egress, **the CDN isn't an optimization, it's the architecture**."
>
> "View counts are **aggregated in a stream** and written in batches, **eventually consistent**."
