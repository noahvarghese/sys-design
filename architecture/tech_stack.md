# Tech stack

## Cloud

- **Choice**: OCI
- **Alternatives**: AWS, GCP, Azure
- **Why**: Canadian and EU regions, OCI has a managed service for each layer in the upload service. Team knows OCI.
- **When it stops working**:
  - Hiring becomes a bottleneck.
  - Need a service or region not offered.

## Language

- **Choice**: TypeScript, NestJS on container instances
- **Alternatives**: Java, Go
- **Why**: I/O bound runtime and does not deal with video bytes. Good OpenAPI integrations. API is stateless, spikes add small metadata requests. Can scale behind a load balancer as needed. Or use OKE with autoscaling if we outgrow them.
- **When it stops working**:
  - CPU heavy work needed.
  - Team expertise shifts.

## Database

- **Choice**: Postgres on OCI Database
- **Alternatives**: Unmanaged databases, managed databases. NoSQL, Oracle, MySQL
- **Why**: Transactional database, supporting conditional status updates. Leaves room to add a jobs table to replace OCI Queue. Having 5 devs and 6 months forces having a managed database service.
- **When it stops working**: Would need to scale out as connection limits are reached, add read replicas.

## Object Storage

- **Choice**: OCI Object Storage
- **Why**: Resumable uploads, low cost long term original storage. PARs, multipart uploads.
- **When it stops working**: As storage grows tune it to move originals from X days to an archive.

## Queue

- **Choice**: OCI Queue
- **Alternatives**: OCI Streaming, jobs table in Postgres
- **Why**: Consumers can extend a message's visibility timeout during long jobs, and messages that fail too many times go to a dead-letter queue automatically. Queue soaks up bursts creating a backlog instead of failing.
- **When it stops working**: If the service needs replayable events, then OCI streaming would be better. If job state is needed, then a move to having a job table in Postgres may be better.

## Upload/Queue trigger

- **Choice**: OCI Events + OCI Functions
- **Alternatives**: OCI Events + OCI Streaming, OCI Events + OCI Notifications
- **Why**: Simple addition to OCI Queue needed, no long lived jobs or persistent event outside the queue needed.

## Transcoding

- **Choice**: OCI Media Flow
- **Alternatives**: ffmpeg
- **Why**: Team shouldn't focus on encoding logic when launch is in 6 months. Operates on files already in object storage. Less operations, less overhead. Absorbs most of the transcoding load. Scales on OCI's side instead of ours.
- **When it stops working**: When transcoding becomes the largest cost. When other codecs or controls are needed that aren't supported.

## Infrastructure and Delivery

- **Choice**: Terraform (OCI provider), GitHub Actions, OpenTelemetry, OCI Logging and Monitoring
- **Why**: Both regions get identical stacks from the same code.
