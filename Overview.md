# Video Upload Service: System Design

This is the backend for the "upload a video" flow of a video-sharing platform, from a file on a phone or laptop to transcoded files ready for playback.

Clients upload **directly to object storage** using resumable multipart uploads. Each upload triggers an **asynchronous, event-driven** processing job, and **managed services** handle storage, queuing, and transcoding. The whole stack runs **separately in Canada and the EU**, so user data stays in its home region.

## Constraints

| Constraint | What it means for the design |
|---|---|
| 5 developers, 6 months | ~25 effective dev-months, so use managed services and keep the code focused on business logic, security, and compliance |
| 20–50k DAU, Canada + EU | Small scale, but data residency matters from day one |
| Mobile + desktop clients | Unreliable networks and long uploads, so uploads must be resumable and the server controls how chunking works |
| Upload spikes (events, viral trends) | A queue absorbs bursts. Video bytes never pass through the API |

## Headline decisions

1. **Direct-to-storage multipart uploads** using pre-authenticated requests (PARs). The API only handles metadata.
2. **One stack per region** (Canada, EU), with users routed by their home region.
3. **Event-driven, asynchronous processing:** object storage event → queue → worker → OCI Media Flow.
4. **Eventual consistency, made safe:** idempotent jobs, status updates that only move forward, heartbeats, and a reconciler.
5. **Managed services instead of building our own:** OCI Object Storage, Queue, Postgres, and Media Flow.

## Key numbers

Designed for the top of the given range. See [tradeoffs.md](architecture/trade_offs_and_assumption.md) for how each was derived.

| Metric | Value |
|---|---|
| Uploads per day | ~4,000 |
| Peak arrival rate (10× average) | ~0.46 uploads/s |
| Concurrent uploads at peak | ~75 |
| Peak ingest, straight to storage | ~740 Mbps |
| New storage (originals + processed) | ~1.6 TB/day |
| Transcoding volume | ~200 hours of video/day |

## How an upload flows through the system

```mermaid
flowchart LR
  C["Client<br/>web / iOS / Android"]
  R{"Router<br/>by user's home region"}

  subgraph Region["Regional stack: identical in Canada and EU"]
    API["Upload API<br/>NestJS"]
    DB[("Postgres<br/>video status")]
    RAW[("Object Storage<br/>originals")]
    FN["OCI Events + Function"]
    Q[["OCI Queue"]]
    DLQ[["Dead-letter queue"]]
    W["Worker"]
    MF["OCI Media Flow<br/>transcoding"]
    OUT[("Object Storage<br/>HLS 360p / 720p / 1080p<br/>thumbnails + manifest")]
    REC["Reconciler<br/>every 5 min"]
    N["Notifications"]
  end

  C -->|"1. POST /upload"| R
  R --> API
  API -->|"2. status CREATED"| DB
  API -->|"3. PAR session + part URLs"| C
  C -.->|"4. upload parts + commit"| RAW
  RAW -->|"5. object created event"| FN
  FN -->|"6. enqueue job"| Q
  C -->|"7. POST /complete"| API
  API -->|"status UPLOADED"| DB
  Q -->|"8. take job"| W
  W -->|"status PROCESSING + heartbeat"| DB
  W -->|"9. submit job"| MF
  MF -->|"10. read original"| RAW
  MF -->|"10. write outputs, manifest last"| OUT
  W -->|"11. status PROCESSED, remove job"| DB
  W -->|"12. notify"| N
  N -.->|"push / status poll"| C
  Q -.->|"after max attempts"| DLQ
  REC -.->|"stuck rows"| DB
  REC -.->|"manifest exists?"| OUT
  REC -.->|"re-queue"| Q
```

| # | Step |
|---|---|
| 1 | The client requests an upload. The router sends the request to the user's home region. |
| 2 | The API creates a video record with status `CREATED`. |
| 3 | The API returns a 24-hour upload session with short-lived part URLs. The server chooses part size and parallelism. |
| 4 | The client uploads parts **directly to object storage** (dashed line), resuming after network drops, then commits the upload. |
| 5–6 | The "object created" event triggers a Function, which adds a processing job to the queue. This works even if the client never calls `/complete`. |
| 7 | The client calls `/complete`. The status changes to `UPLOADED` only if it hasn't already moved further. |
| 8 | A worker takes the job, sets `PROCESSING`, and keeps extending its hold on the job and updating a heartbeat. |
| 9–10 | Media Flow transcodes the original into HLS versions and thumbnails, writing the manifest last. |
| 11 | The worker marks the video `PROCESSED` and removes the job. A job that keeps failing goes to the dead-letter queue. |
| 12 | The client is notified, or sees the new status when it next polls. |
| Reconciler | Finds videos stuck in one status, checks storage for the manifest, then marks them `PROCESSED`, re-queues them, or marks them `FAILED` or `ABANDONED`. |

**Status lifecycle:** `CREATED → UPLOADED → PROCESSING → PROCESSED`, with `FAILED` (invalid file or too many attempts) and `ABANDONED` (upload session expired).

## Documents

| Doc | Contents |
|---|---|
| [Architecture](architecture/system_diagram.md) | Routing, upload, transcoding, and reconciler flows in detail |
| [Tech stack](architecture/tech_stack.md) | Each layer's choice, alternatives considered, and when we'd revisit it |
| [Trade-offs & assumptions](architecture/trade_offs_and_assumptions.md) | Assumptions, capacity estimates, trade-offs, risks, and what's out of scope |

## Out of scope

Playback, CDN, and the video player; video editing and captions; recommendations and search; billing.
