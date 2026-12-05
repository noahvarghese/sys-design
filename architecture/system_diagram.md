# System architecture

## Routing

EU has stricter laws regarding privacy and data. It is better to design with compliance/security in mind from day one instead of retrofitting.

This would imply keeping the data physically separated and place a dependency on a cloud provider that supports this routing. This would not be a service we want to own otherwise.

```mermaid
flowchart TD
  A[Canadian user] --> C["Router (based on user's home region)"]
  B[European user] --> C
  C --> D[Canadian regional upload API stack]
  C --> E[European regional upload API stack]

```

## Upload

- files should not be stored in the server, instead uploaded directly to object storage.
- Use multipart upload with pre-authenticated requests.
- Keep PAR session valid for 24 hours to allow for large files/flaky networks/retries etc.
- Emit events/jobs to be picked up for transcoding/content moderation.
- Ensure that UPLOADED status cannot overwrite PROCESSING/PROCESSED status in event of race condition.

```mermaid
flowchart LR
  A[Client]
  B[Controller]
  C[Database]
  D[Object storage]
  E[Processing queue]
  A -- 1. POST /upload --> B
  B -- 2. Create record (status CREATED) --> C
  B -- 3. Send PAR URL --> A
  A -- 4. Upload file --> D
  A -- 5. Commit file --> D
  D -- 6. Emit create object event --> E
  A -- 7. POST /complete --> B
  B -- 8. Update record (status UPLOADED) --> C
```

## Transcoding

- Jobs will be made "invisible" when taken with a time to expire, allowing failed or stuck jobs to be retried.
- Job should periodically check in so abandoned jobs can be retried promptly.
- Jobs should be idempotent, check for files already existing, and retry database update if found.
- Jobs will have maximum retries.

```mermaid
flowchart LR
  A[Worker]
  B[Processing queue]
  C[Original assets bucket]
  D[Processed assets bucket]
  E[Database]
  subgraph Object storage
    C
    D
  end
  A -- 1. Get next file to process, that has not exceeded retries (mark job as IN_PROGRESS) --> B
  A -- 2. Read file --> C
  A -- 3. Update record (status PROCESSING, attempt++) --> E
  A -- 4. Periodically update heartbeat in database --> E
  A -- 5. Periodically update job timeout --> B
  A -- 6. If transcoding succeeds (upload processed assets, manifest) --> D
  A -- 7. If transcoding succeeds, update record (status PROCESSED) --> E
  A -- 8. If transcoding succeeds, remove job --> B
  A -- 9. If transcoding fails due to permanent error (eg corrupt/invalid), update record (status FAILED) --> E
  A -- 10. If transcoding fails due to permanent error (eg corrupt/invalid), remove job --> B
```

## Reconciler

- Responsible for reconciling the state of the database with object storage
- Source of truth is object storage for whether file exists. Ownership and status is owned by the database.
- Rely on idempotent identifiers to tell if processing complete, but not synchronized

```mermaid
flowchart TD
  A[Find CREATED/UPLOADED/PROCESSING entries that have not been updated in X minutes] --> B{Does the processed assets manifest exist?}
  B --> |Yes| C["Update record (status PROCESSED)"]
  B --> |No| D{Is entry CREATED and has expired PAR session?}
  D --> |Yes| E["Update record (status ABANDONED)"]
  D --> |No| F{Max retries reached?}
  F --> |Yes| G["Update record (status FAILED)"]
  F --> |No| H["Queue job"]
```
