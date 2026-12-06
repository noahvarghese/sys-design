# Trade-offs & Assumptions

The constraint behind most of these decisions: **5 developers × 6 months = 30 dev-months, about 25 after time off and code freeze.** Most of that time should go to business logic, security, and compliance. It shouldn't go to rebuilding storage, queues, or video encoding.

## Assumptions

### Product & team

| Assumption           | Value                                            | Reasoning                                         |
| -------------------- | ------------------------------------------------ | ------------------------------------------------- |
| Daily active users   | 20,000–50,000; design for 50,000                 | Top of the given range                            |
| Engineering capacity | ~25 effective dev-months                         | 5 devs × 6 months, minus time off and code freeze |
| Clients              | Existing web + mobile UI, not owned by this team | Server must tolerate misbehaving clients          |
| Auth & accounts      | Already exist on the platform                    | Out of scope                                      |
| User home region     | Set at signup (Canada or EU)                     | Drives routing and data residency                 |
| Region split         | Unknown; each region sized for full load         | Don't under-provision either region               |

### Upload volume

| Assumption          | Value                                 | Reasoning                                     |
| ------------------- | ------------------------------------- | --------------------------------------------- |
| Users who upload    | 1–5% of DAU → 500–2,500 uploaders/day | Most users watch rather than upload           |
| Videos per uploader | 1.6/day                               | 80% upload 1, 15% upload 2, 5% upload 10      |
| Uploads per day     | 800–4,000; design for 4,000           | 2,500 × 1.6                                   |
| Peak multiplier     | 10× the daily average                 | ~3× evening peak × ~3–5× event or viral spike |
| Peak arrival rate   | ~0.46 uploads/s (~28/min)             | 4,000 / 86,400 × 10                           |

### Video & network

| Assumption              | Value                          | Reasoning                                                                           |
| ----------------------- | ------------------------------ | ----------------------------------------------------------------------------------- |
| Average video           | ~3 min, 1080p, **~200 MB**     | Typical phone recording (~60–130 MB/min depending on codec)                         |
| Maximum video           | 1 hour, 4K60, **~25 GB** limit | ~50 Mbps 4K60 phone recording; enforced at `POST /upload`; adjustable product limit |
| Mobile upload speed     | ~10 Mbps (1.25 MB/s)           | Conservative LTE/5G _upload_ speed (download speeds are much higher)                |
| Multipart part size     | 8–64 MB, set by the server     | Small parts on mobile limit how much a failed part costs                            |
| Upload session lifetime | 24 h; part URLs ~1 h           | A max-size file on mobile takes ~5.5 h; leaked URLs expire quickly                  |

### Processing & reliability

| Assumption              | Value                                   | Reasoning                                                                   |
| ----------------------- | --------------------------------------- | --------------------------------------------------------------------------- |
| Output versions         | HLS at 360p / 720p / 1080p + thumbnails | Covers most devices and networks                                            |
| Time to `PROCESSED`     | < 30 min p95                            | Upload feedback, not live streaming                                         |
| Max processing attempts | 3                                       | Then the job goes to the dead-letter queue and the video is marked `FAILED` |
| Stale-status threshold  | 15 min; reconciler runs every 5 min     | Worker heartbeats stop long jobs from looking stuck                         |
| Original retention      | Standard tier 30 days, then Archive     | Keeps the option to re-transcode later                                      |

## Capacity estimates

Capacity comes from the average video. The maximum only sets limits.

| Metric                       | Calculation                                 | Result                                              |
| ---------------------------- | ------------------------------------------- | --------------------------------------------------- |
| Upload time (average video)  | 200 MB ÷ 1.25 MB/s                          | ~160 s                                              |
| Concurrent uploads at peak   | 0.46/s × 160 s                              | **~75**                                             |
| Ingest bandwidth at peak     | 0.46/s × 200 MB                             | ~92 MB/s ≈ **740 Mbps**, straight to object storage |
| API load at peak             | ~2–3 metadata calls per upload              | **< 2 req/s**, small                                |
| Original storage             | 4,000 × 200 MB                              | ~800 GB/day                                         |
| Processed storage            | Full set of versions ≈ size of the original | ~800 GB/day                                         |
| Year-1 storage               | ~1.6 TB/day × 365                           | **~580 TB**, which is why originals move to Archive |
| Transcoding volume           | 4,000 × 3 min                               | **~200 hours of video/day**                         |
| Upload time (max video)      | 25 GB ÷ 1.25 MB/s                           | ~5.5 h, which is why sessions last 24 h             |
| Parts per upload (max video) | 25 GB ÷ 64 MB                               | ~400 parts, well under typical multipart limits     |

## Trade-offs

Each entry follows the same pattern: **what we chose**, **why**, **what it costs**, and **when we'd revisit it**.

### 1. Managed services over self-hosted

- **Why**: 25 dev-months doesn't leave room to build and operate storage, queues, a database, and transcoding. Managed services let the team focus on upload logic, security, and compliance.
- **Cost**: a higher per-unit price, less control, and being tied to OCI.
- **Revisit when**: one managed service is a large share of the bill _and_ the team has time to run its replacement.

### 2. Direct-to-storage uploads over proxying through the API

- **Why**: at peak, ~740 Mbps of video goes directly to object storage. The API only handles small metadata calls, so it stays stateless and small.
- **Cost**: pre-authenticated requests (PARs) must be tightly scoped (one object, size limit, short-lived part URLs). Validation happens after the upload, not during it.
- **Revisit when**: we need to inspect or transform bytes during upload (e.g. on-device-to-server encryption schemes). Unlikely.

### 3. Per-region stacks over a single global stack

- **Why**: EU and Canadian data residency (GDPR, PIPEDA) is easier to guarantee when data never leaves its region. Building this in from day one is cheaper than adding it later.
- **Cost**: two copies of the infrastructure to deploy and monitor (identical Terraform reduces this). Users who change regions become a data-migration problem.
- **Revisit when**: we expand to new markets (a new region is a new stack), or region moves become common.

### 4. Eventual consistency for processing status; strong consistency for ownership

- **Why**: a video showing `PROCESSING` for a few extra seconds costs nothing. Blocking uploads during a spike to keep systems in lockstep costs users. Creating records, ownership checks, and deletes stay strongly consistent in Postgres.
- **Cost**: status can lag behind reality, which is why we need retries, heartbeats, and a reconciler.
- **Mitigations**: status updates only move forward (conditional writes); the uploader reads their own status from the primary database; push or polling for completion.

### 5. Asynchronous, event-driven processing over synchronous or scheduled batches

- **Why**: each upload triggers its own job as soon as it lands. Users get results in minutes, not at the next batch window. The queue absorbs spikes as a backlog instead of errors.
- **Cost**: more moving parts (events, queue, workers) than a synchronous call, and harder to trace end to end. Every step carries the upload ID as a correlation ID.
- **Revisit when**: large reprocessing jobs, such as re-encoding the back catalog, would be better run as scheduled batches.

### 6. At-least-once delivery with idempotent jobs over exactly-once

- **Why**: OCI Queue delivers at least once, and exactly-once across a queue, storage, and a database isn't realistic. Instead, jobs write to fixed output paths, write the manifest last, and use conditional status updates, so running a job twice is harmless.
- **Cost**: occasional duplicate work, and every step must be designed to be safe to repeat.

### 7. Managed queue over a Postgres jobs table

- **Why**: visibility timeouts that workers can extend, delivery limits, and a dead-letter queue are built in, so there's nothing to build.
- **Cost**: job state and video status live in separate systems, so they can't update in one transaction (the reconciler covers the gap). The queue can't be queried for job state.
- **Revisit when**: we need job state in the same transaction as video status, or richer job queries. Then a Postgres jobs table (`SELECT … FOR UPDATE SKIP LOCKED`) becomes attractive.

### 8. Managed transcoding (OCI Media Flow) over ffmpeg workers

- **Why**: video encoding isn't our core business, and edge cases in phone formats (HEVC, HDR, rotation, variable frame rate) are expensive to handle ourselves. Media Flow reads from Object Storage, scales on OCI's side, and produces the HLS versions and thumbnails.
- **Cost**: less control over encoding settings, output limited to H.264, VP8, and VP9, and per-minute pricing.
- **Revisit when**: transcoding is one of the largest line items, or we need codecs or controls Media Flow doesn't offer. The queue-and-worker design means switching to ffmpeg only changes what the worker does.

### 9. One processing job per video over a fast low-resolution pass first

- **Why**: one job per video keeps the status model simple (`PROCESSING` → `PROCESSED`). A 30-minute p95 is acceptable at launch.
- **Cost**: users wait for the full set of resolutions before playback.
- **Revisit when**: time to playback becomes a product priority. Then submit a quick 360p job first and the full set second.

### 10. Keep originals (archived) over deleting them after transcoding

- **Why**: we can re-transcode later for a new codec, a quality fix, or an encoding bug, without asking users to re-upload.
- **Cost**: originals make up about half of storage. Moving them to Archive after 30 days keeps most of that cost down.
- **Revisit when**: storage cost outweighs how often we reprocess, or retention rules require deletion.

### 11. Server-controlled upload behavior over client-decided behavior

- **Why**: we don't own the clients, and mobile app versions stay in use for months. The `POST /upload` response sets part size, parallelism, and URL lifetime, so we can tune uploads without waiting on a client release.
- **Cost**: a slightly larger API contract, and the API must be versioned from day one.

## Risks & open questions

- **Media Flow quotas and cost at 200 hours/day**: confirm service limits and pricing before launch.
- **Users who change regions**: policy and migration path not yet defined.
- **Content moderation**: the event-driven design allows adding a moderation step, but its depth (automated vs. human review) is a product decision.
- **Abuse**: per-user upload quotas and rate limits are needed to stop storage-filling attacks.

## Out of scope

- Playback, CDN, and the video player
- Video editing, trimming, and captions
- Recommendations, search, and discovery
- Billing and creator monetization
