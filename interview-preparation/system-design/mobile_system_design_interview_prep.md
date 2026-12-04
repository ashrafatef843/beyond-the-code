# Mobile System Design Interview Preparation

A practical preparation guide for Android/mobile system-design interviews, with an emphasis on **offline-first applications**, backend collaboration, and production readiness. The examples use a field-service application like Thermondo's Robin, where craftsmen manage shifts, visit customer locations, complete maintenance tasks, capture documentation, and synchronize their work.

## Reference material

1. **Shashank Thakur — [System Design Interview For Mobile Engineers](https://medium.com/geekculture/system-design-interview-for-mobile-engineers-ce712d6ac2c1)** (October 31, 2021). This is the primary interview framework used here: requirements, assumptions, client/server communication, APIs, data models, app flow, performance, accessibility, localization, and security.
2. **[YouTube video supplied for this preparation](https://www.youtube.com/watch?v=-LWWvZksPp8&list=PLTEPl9qIyDfmBzIL375dS8Tjb_KfiroaF&index=4)**. Keep this as a companion learning resource. The guide does not assume details about the video's contents that are not established here.
3. **Android Developers — [Build an offline-first app](https://developer.android.com/topic/architecture/data-layer/offline-first)**. Official guidance for local data sources, repositories, queued writes, synchronization, and WorkManager.
4. **Android Developers — [WorkManager](https://developer.android.com/develop/background-work/background-tasks/persistent)**, **[Room](https://developer.android.com/training/data-storage/room)**, and **[CameraX](https://developer.android.com/media/camera/camerax/take-photo)** documentation.

---

# 1. A repeatable 45-minute interview structure

Use this sequence as a guide, not a rigid script. Explain your assumptions and ask the interviewer to confirm important ones before committing to a design.

| Stage | Approx. time | Main output |
|---|---:|---|
| 1. Clarify scope and users | 3–5 min | Problem statement and assumptions |
| 2. Functional requirements | 4–5 min | Prioritized user journeys |
| 3. Non-functional requirements and scale | 4–5 min | Quality goals and capacity assumptions |
| 4. Client/server communication | 4–5 min | Protocol and sync approach |
| 5. APIs and pagination | 4–5 min | Endpoints and request/response shapes |
| 6. Models and data schema | 4–5 min | Entities, relationships, indexes, versions |
| 7. High-level design | 5–6 min | Backend and mobile architecture diagrams |
| 8. Deep dive and trade-offs | 8–10 min | One difficult area, failure modes, and operations |

For a 90-minute technical deep dive with a 45-minute system-design section, reserve the remaining time for product engineering, operational excellence, and candidate questions. Do not spend the full design section discussing technologies before you have agreed on the problem.

## First questions to ask

- Who uses the application, and what are their most important tasks?
- Are we designing Android only, or both iOS and Android?
- Are backend services and APIs already available, or are we designing them too?
- Which actions must work offline: read-only access, editing, document capture, or the complete workflow?
- How many users, active users, tasks per user, and attachments per task should we support?
- Is this one country or multiple countries? Which languages, time zones, units, and legal/data-retention requirements matter?
- What is explicitly out of scope?

Write down assumptions when the interviewer cannot provide exact numbers.

---

# 2. Functional requirements

Functional requirements describe **what the product must do**. Start from user journeys, then break them into features.

## Example: field-service / maintenance application

### User and shift

- The signed-in technician can view their profile and assigned shifts.
- The technician can start and end a shift.
- The technician can see the tasks assigned to a shift or day.
- The app can show the task list and essential task details from local storage when offline.

### Task workflow

- View task details: customer, address, scheduled time, description, instructions, and required documents.
- Open navigation to the task location.
- Call the customer when a phone number is available.
- Change task status, for example: `scheduled`, `on_the_way`, `in_progress`, `needs_more_work`, `completed`, or `cancelled`.
- Add a note or reason when changing a status.
- Capture or attach photos, videos, PDFs, and other required evidence.
- Complete a maintenance checklist and record measurements or inspection results.
- Submit the task documentation.
- See whether each change or attachment is pending, syncing, synced, or failed.

### Offline capabilities

Clarify offline behavior explicitly:

- Which task data is downloaded in advance?
- Can users view previously downloaded task details and documents offline?
- Can users change task status, add notes, and capture photos offline?
- Are some actions online-only, such as a payment or a server-validated final completion?
- How does the app communicate pending synchronization to the user?
- What happens when two devices or users update the same task?

### Prioritization

Separate requirements into:

- **Must have:** complete the core field workflow and preserve work offline.
- **Should have:** upload progress, retry visibility, attachment previews, and push updates.
- **Could have:** advanced analytics, live technician tracking, or collaborative editing.

This helps demonstrate product thinking and feature slicing.

---

# 3. User interactions and app flows

Draw the most important user journey before drawing the architecture.

Example workflow:

1. Technician opens the app and sees today's shift.
2. App loads the shift and assigned tasks from Room immediately.
3. App refreshes from the backend when a network is available.
4. Technician opens a task, reads the details, and navigates to the customer.
5. Technician starts the task; the local task state updates immediately.
6. Technician records notes, checklist answers, measurements, and photos.
7. Technician marks the task as completed or needing more work.
8. App stores all changes locally and queues them for synchronization.
9. WorkManager uploads pending changes and attachments when the network is available.
10. App updates the local records when the server acknowledges each operation.

Think about loading, empty, offline, partial-sync, error, and retry states—not only the happy path.

---

# 4. Scale, geography, and assumptions

Do not treat a user count as the only scale input. Ask about usage patterns and data volume.

## Example assumptions to state

- 1,000–10,000 technicians.
- Technicians may complete several tasks per shift.
- Each task can contain multiple photos and documents.
- Network connectivity may be unreliable in basements, plant rooms, or rural areas.
- Several technicians may be active at the same time.
- Backend services support mobile clients with different app versions.

## Questions that affect capacity

- Daily active users and peak concurrent users.
- Tasks per technician per day.
- Average and maximum photos per task.
- Typical and maximum attachment size.
- How long task data must remain available offline.
- Expected synchronization bursts at the start or end of shifts.
- How quickly office/operations staff need to see completed work.

## Global versus local behavior

For a product used across EU countries, consider:

- Store event timestamps in UTC; retain the relevant IANA time-zone ID (for example, `Europe/Berlin`) for local display and scheduling.
- Do not assume every country uses the same date, time, number, or measurement format.
- Localize UI strings and, where needed, server-provided content.
- Consider country-specific workflows, document requirements, and retention policies.
- Make sure sorting and date filters use the intended local business date, not just the device's current time zone.
- Avoid using a phone's local clock as the authoritative ordering mechanism for server-side events.

---

# 5. Non-functional requirements

Non-functional requirements describe **how well the system must work**.

| Area | Example requirement / design question |
|---|---|
| Performance | Task list opens quickly; scrolling remains smooth; images are sized for the screen and device. |
| Scalability | API, database, and storage handle peak task reads and attachment uploads. |
| Availability | Core task viewing and documentation work without a network connection. |
| Reliability | User work survives app process death, device restart, and transient network failures. |
| Data consistency | No silent loss or duplicate task events; conflicts are detected and resolved. |
| Sync performance | Uploads resume/retry safely and do not monopolize bandwidth or battery. |
| Storage | Local photos and cached tasks have clear retention and cleanup rules. |
| Battery | Background work is constrained and batched where appropriate. |
| Accessibility | TalkBack labels, contrast, scalable text, and appropriate touch targets. |
| Maintainability | New task types and workflow steps can be added without fragile coupling. |
| Observability | Client and backend expose sync failures, latency, upload progress, and errors. |

Use measurable targets when possible, but do not invent false precision. For example, agree with the interviewer on a target for list loading or scroll frame rate rather than claiming a universal target.

---

# 6. Out of scope

State exclusions explicitly. Example:

- Authentication and identity-provider implementation (assume the app receives a valid access token).
- Detailed authorization and document-access security design (unless requested by the interviewer).
- Designing the navigation provider or phone-call infrastructure.
- Internal implementation of third-party storage/CDN products.

Even when detailed security is out of scope, mention that production systems still require authorization, encrypted transport, secure token storage, and appropriate access controls. “Out of scope” does not mean “not needed in production.”

---

# 7. Client/server communication

Choose communication based on the interaction pattern. Do not list every protocol and then use all of them.

## Common options

| Option | What it is good for | Trade-off |
|---|---|---|
| REST over HTTP | Standard request/response APIs and CRUD operations | Simple and widely supported; multiple requests may be needed for complex screens |
| GraphQL | Clients need flexible selection of related data | Flexible schema/query model, but adds server and caching complexity |
| gRPC + Protocol Buffers | Typed service contracts, generated clients, efficient binary messages, streaming | Requires tooling and HTTP/2 support; less convenient for direct browser/public API use |
| Regular polling | Client periodically checks for changes | Simple but may waste requests and battery |
| Long polling | Server holds a request until an update or timeout | Useful for infrequent updates, but reconnect and timeout handling are needed |
| WebSocket | Bidirectional, near-real-time communication | Persistent connection lifecycle and mobile background behavior need care |
| Server-Sent Events (SSE) | Server streams updates to the client | One-way server-to-client channel; client sends commands separately |
| FCM / APNs | Push notification or a signal that data may have changed | Push delivery is not guaranteed to be immediate; app should fetch authoritative data |

### TCP and UDP: how they fit

- **TCP** is a reliable, ordered transport protocol. Traditional HTTP/1.1, HTTP/2, and the usual gRPC transport use TCP.
- **UDP** is a datagram transport without TCP's built-in delivery and ordering guarantees. It is used by protocols such as real-time media transports; QUIC and HTTP/3 are built over UDP.
- REST, GraphQL, and gRPC describe API/query or RPC styles; TCP and UDP describe transport. They are not direct alternatives at the same layer.

### A reasonable default for Robin-like workflows

- Use REST/JSON for task, shift, and documentation APIs unless the existing backend platform has a strong reason to use another contract.
- Use FCM/APNs to notify the client that data may have changed; fetch authoritative data through the API.
- Use WorkManager for durable background synchronization on Android.
- Add WebSockets or SSE only if the product needs frequent in-app updates with a clear latency requirement.
- Consider gRPC/Protobuf for service-to-service communication or a well-supported mobile RPC environment, not simply because binary payloads are smaller.

## gRPC and Protocol Buffers

- **gRPC** is an RPC framework: a client calls a method exposed by a remote service.
- **Protocol Buffers (Protobuf)** define typed messages and serialize them into a compact binary representation. `.proto` files can generate client and server types.
- gRPC commonly uses HTTP/2 and supports unary calls plus client, server, and bidirectional streaming.

Example `.proto` message and service:

```protobuf
syntax = "proto3";

message GetTaskRequest {
  string task_id = 1;
}

message Task {
  string id = 1;
  string title = 2;
  string status = 3;
}

service TaskService {
  rpc GetTask(GetTaskRequest) returns (Task);
}
```

Remember: **gRPC = communication/RPC framework; Protobuf = contract and serialization format.**

---

# 8. Pagination and large lists

Large task lists should not be downloaded in one request. Fetch a limited page, render it, and request more as the user approaches the end.

## Offset pagination

```http
GET /tasks?limit=20&offset=40
```

The server skips 40 rows and returns the next 20. It is easy to understand, but inserts/deletes between requests can cause duplicates or skipped items unless ordering is carefully controlled.

## Cursor pagination

```http
GET /tasks?limit=20&after=eyJsYXN0SWQiOiIxMjMifQ
```

The server returns a continuation token (cursor). The client sends that token back to request the next page. The token can encode or reference a stable sort position, such as `(scheduled_at, task_id)`. The client should generally treat it as opaque; it does not need to decode it.

Cursor pagination is often a better fit for feeds or task lists that change while the user is scrolling.

## Example response

```json
{
  "items": [
    { "id": "task-101", "status": "scheduled" },
    { "id": "task-102", "status": "scheduled" }
  ],
  "pagination": {
    "after": "next-page-token",
    "before": null,
    "cursor": "next-page-token",
    "reachedEnd": false,
    "limit": 20
  }
}
```

Suggested meanings:

- `after`: token to fetch items after the current page (often the next/older page).
- `before`: token to fetch items before the current page (often the previous/newer page).
- `cursor`: generic continuation token, if the API uses one token rather than directional tokens.
- `reachedEnd`: whether there are no more items in the requested direction.
- `limit`: page size used by the server.

Avoid returning both `cursor` and `after` if they mean exactly the same thing. Agree on one clear API contract. Many APIs use simpler fields such as `nextCursor`, `previousCursor`, and `hasMore`.

### Android considerations

- Consider Paging 3 for paginated data loading.
- Use Room as the local source of truth if the list must be available offline.
- Add database indexes for common filters and sort orders, such as `shift_id`, `assigned_user_id`, and `scheduled_at`.
- Avoid loading full-size photos in list rows. Use thumbnails with appropriate dimensions and decode off the main thread.
- Keep Compose list item keys stable, and avoid expensive work during composition.

---

# 9. Models and database schema

Start with the entities needed by the product. Keep current state separate from event history and pending synchronization operations.

## Example entities

```text
User
- id
- name
- phone
- email
- avatar_url

Shift
- id
- user_id
- start_time_utc
- end_time_utc
- timezone_id
- status                 // scheduled, active, completed

Task
- id
- shift_id
- assigned_user_id
- title
- description
- address
- latitude
- longitude
- scheduled_at_utc
- timezone_id
- current_status
- server_version
- updated_at_utc

TaskStatusEvent
- id
- task_id
- status
- note
- created_at_client_utc
- accepted_at_server_utc
- created_by
- client_operation_id

Attachment
- local_id
- remote_id              // null before server registration
- task_id
- file_name
- mime_type
- local_path
- object_key
- remote_url
- thumbnail_url
- upload_status           // pending, uploading, uploaded, failed
- file_size_bytes
- checksum
- created_at_utc

OutboxOperation
- operation_id           // client-generated UUID / idempotency key
- aggregate_type         // task, shift, attachment
- aggregate_id
- operation_type
- payload
- sequence_number
- status                  // pending, in_progress, synced, failed
- retry_count
- created_at_utc
- last_error
```

### Modeling decisions to explain

- A user's shift status belongs to a **Shift**, not a permanent User field. A user can have many shifts over time.
- `Task.current_status` is the current state; `TaskStatusEvent` preserves the history of status changes.
- `server_version` or an ETag supports conflict detection when the server and client have different versions.
- `client_operation_id` makes retries idempotent and prevents duplicate events.
- Keep image bytes in files/object storage, not as blobs in the relational task table. Store metadata and paths/URLs in the database.
- Use server timestamps for authoritative ordering and client timestamps for context/audit; do not rely solely on a device clock.

---

# 10. API design

Design APIs around resources and user actions. Agree on naming conventions and response formats.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/users/me` | Get current user profile |
| `GET` | `/shifts?date=YYYY-MM-DD` | Get shifts for a local business date |
| `GET` | `/shifts/{shiftId}` | Get shift details |
| `POST` | `/shifts/{shiftId}/start` | Start a shift |
| `POST` | `/shifts/{shiftId}/end` | End a shift |
| `GET` | `/shifts/{shiftId}/tasks?limit=20&after=...` | Get paginated assigned tasks |
| `GET` | `/tasks/{taskId}` | Get task details |
| `POST` | `/tasks/{taskId}/status-events` | Add a task status event |
| `POST` | `/tasks/{taskId}/attachments/upload-url` | Request a pre-signed upload URL |
| `POST` | `/tasks/{taskId}/attachments/complete` | Confirm an upload and register metadata |

Example status-event request:

```json
{
  "clientOperationId": "f2b2c2d0-...",
  "status": "in_progress",
  "note": "Started maintenance",
  "clientCreatedAt": "2026-12-04T09:30:00Z",
  "baseVersion": 12
}
```

The backend should recognize a repeated `clientOperationId` and return the original result rather than creating a duplicate event. If `baseVersion` is stale, the backend can return a conflict that the client resolves according to the agreed policy.

---

# 11. High-level design (HLD)

Show the main components and their responsibilities. Avoid starting with dozens of microservices.

## Example backend architecture

```text
Android app / iOS app
        |
        v
Load balancer / API gateway
        |
        v
Backend API (modular monolith or services)
   |          |             |
   v          v             v
Shift      Task         Documentation
module     module       / attachment module
   |          |             |
   +----------+-------------+
              |
       Relational database
              |
      Event queue / workers
              |
   Notifications / reporting / integrations

Mobile uploads ----------------> Object storage (S3-compatible / cloud blob storage)
                                      |
                                      v
                                     CDN
```

### Blob/object storage and CDN

- Store original photos, videos, and documents in object/blob storage (for example, Amazon S3 or the cloud provider's equivalent).
- Store metadata and object keys in the application database; do not store large file bytes in the task row.
- Use pre-signed upload URLs so the mobile client can upload directly to object storage without routing large files through the application API.
- Use a CDN to deliver images and static documents efficiently. A CDN is a delivery/cache layer, not the source of truth for attachment metadata.
- Generate thumbnails or resized image variants for task lists and previews.
- Define access controls, URL expiry, retention, and deletion policies even if detailed security is outside the interview scope.

---

# 12. Mobile layered architecture

A common Android design is **Presentation → Domain → Data**. Explain responsibilities and data flow rather than treating layer names as an answer by themselves.

```text
Presentation
  Compose screens
  ViewModels / UI state
       |
       v
Domain
  Use cases
  Business rules / domain models
       |
       v
Data
  Repositories
  Local data source: Room / files / DataStore
  Remote data source: Ktor / Retrofit / gRPC client
       |
       v
Backend APIs and object storage
```

## Presentation: Jetpack Compose and UDF

Use **unidirectional data flow (UDF)**:

1. State flows from ViewModel to the Compose UI.
2. User actions flow from UI to ViewModel as events/actions.
3. ViewModel calls use cases and exposes updated state.
4. UI renders the state; it should not call the network or database directly.

Example:

```kotlin
data class TaskUiState(
    val isLoading: Boolean = false,
    val tasks: List<TaskUiModel> = emptyList(),
    val isOffline: Boolean = false,
    val pendingSyncCount: Int = 0,
    val error: String? = null
)

@Composable
fun TaskListScreen(
    state: TaskUiState,
    onTaskClick: (String) -> Unit,
    onRefresh: () -> Unit
) {
    // Render state and emit user actions.
}
```

For large lists, use `LazyColumn` (or Paging Compose with Paging 3) and stable keys. Keep image decoding, sorting, and expensive transformations away from the main thread.

## Domain

Examples of use cases:

- `GetShiftTasksUseCase`
- `GetTaskDetailsUseCase`
- `StartShiftUseCase`
- `EndShiftUseCase`
- `ChangeTaskStatusUseCase`
- `AddTaskNoteUseCase`
- `AddTaskAttachmentUseCase`
- `SyncPendingChangesUseCase`

## Data

Repositories coordinate local and remote data sources. For an offline-first feature, the UI and domain layers read from the local data source; the repository updates Room from remote results.

## Dependency injection

Use Hilt or Koin to provide repositories, DAOs, API clients, and use cases.

- **Hilt** is built on Dagger and provides compile-time dependency graph validation and Android integrations.
- **Koin** uses a Kotlin DSL and is often simpler to set up, with different trade-offs around verification and runtime resolution.

Pick the framework that fits the codebase. Do not introduce a new DI framework just for a system-design answer.

---

# 13. Offline-first synchronization

This is a key deep-dive area for field-service apps. The central rule is: **Room is the source of truth for what the UI displays.** The app should not wait for the network to show a local change.

## Local write flow

1. User changes a task status, adds a note, or captures a photo.
2. Repository writes the local task/attachment state and an Outbox operation in one Room transaction.
3. UI observes Room through `Flow` and immediately displays the local result, labelled as pending synchronization if needed.
4. Repository schedules unique WorkManager sync work.
5. Worker waits for network constraints, processes pending operations, and retries transient failures.
6. On server acknowledgement, worker marks the operation synced and saves server IDs/versions/URLs in Room.

## Why use an Outbox?

A single `syncStatus = pending/synced` field on a Task is often insufficient. A user may make several changes while offline, and each important action may need to reach the server in order.

Example Outbox:

| Sequence | Operation | State |
|---:|---|---|
| 1 | Change status to `in_progress` | Pending |
| 2 | Add maintenance note | Pending |
| 3 | Register photo A | Pending |
| 4 | Register photo B | Pending |
| 5 | Change status to `completed` | Pending |

Keep the current task snapshot for fast UI display, and preserve operations in the Outbox until the server confirms them.

## WorkManager behavior

- Use a network constraint for work that requires connectivity.
- Use exponential backoff for retryable failures.
- Keep the work request small: pass an attachment or operation ID, not image bytes.
- Make the worker safe to run more than once.
- Use unique work to avoid unnecessary concurrent sync workers, but make sure new pending work cannot be stranded when an existing worker is finishing. The durable Outbox is the source of truth; a worker should drain it until empty and the app should have reliable triggers to schedule another drain if new work arrives.
- Use expedited work selectively for short, user-important work; expedited work has quotas and is not a general guarantee of immediate execution.
- For long-running user-visible uploads, consider foreground execution with an appropriate notification.
- A periodic sync can be a safety net, but WorkManager does not guarantee execution at an exact wall-clock time such as midnight.

## Failure handling

| Failure | Expected behavior |
|---|---|
| Network unavailable | Keep operation pending; retry when constraints are met |
| App process killed | Room keeps pending work; WorkManager can reschedule persistent work |
| Request processed but response lost | Retry with same idempotency key; backend returns the existing result |
| Token expired | Refresh authentication if supported, otherwise surface a re-authentication state |
| Server validation error | Mark as non-retryable or needs-user-action; do not retry forever |
| Conflict / stale version | Fetch current server state and apply a defined conflict policy |
| Photo upload interrupted | Retry or resume upload if storage protocol supports resumable uploads |
| App crashes during upload | Recover from persisted attachment and upload state |

## Ordering and consistency

- Preserve order for operations that depend on each other.
- Use client-generated UUIDs as idempotency keys.
- Use server versions/ETags to detect stale updates.
- Do not assume device timestamps are perfectly synchronized.
- Decide whether `completed` can be accepted before all required attachments are uploaded. If not, represent a local state such as `completed_pending_sync` and let the backend finalize completion after required evidence is received.
- Define conflict behavior when two technicians or devices edit the same task. Options include server-side rejection with a version conflict, field-level merge, or explicit user resolution. Avoid silently overwriting important maintenance documentation.

---

# 14. Offline photo and document upload

For Android, a practical combination is:

- **CameraX:** capture images and save them to a file.
- **Room:** store attachment metadata and upload state.
- **WorkManager:** schedule reliable background uploads.
- **App-specific persistent storage (`filesDir`):** keep photos until safe to delete.
- **Object storage + pre-signed URLs:** transfer large files directly to storage.
- **CDN:** serve uploaded images and documents efficiently.

## Attachment lifecycle

```text
Capture photo
    |
    v
Save file under app-specific persistent storage
    |
    v
Insert Attachment row + Outbox operation in Room
    |
    v
Show local photo immediately (Pending upload)
    |
    v
WorkManager waits for connectivity
    |
    v
Request pre-signed upload URL from backend
    |
    v
Upload file bytes to object storage
    |
    v
Call backend completion endpoint / register metadata
    |
    v
Save remote ID + URL; mark attachment uploaded in Room
```

Do not store image bytes in Room. Store a local file path and metadata. Do not delete the local file merely because the HTTP upload finished; delete it only after the backend has confirmed registration and the product's local-retention policy allows deletion.

For a large number of attachments, limit concurrent uploads and consider resumable/multipart upload support. Compress or resize photos appropriately, but preserve originals when maintenance evidence or legal requirements demand it.

---

# 15. Performance and production readiness

Think about device performance and backend performance together.

## Android performance

- Paginate large lists and use Room indexes for common queries.
- Use Paging 3 for robust loading of large datasets.
- Use thumbnails in lists and appropriately sized images in detail screens.
- Load and decode media off the main thread; use an image-loading library such as Coil where suitable.
- Avoid expensive work in Compose recomposition; use stable keys and immutable UI state.
- Track memory use, startup time, jank, crashes, battery, and local storage growth.

## Backend and API performance

- Filter and paginate on the server rather than downloading all tasks.
- Add database indexes for common filters and sorting.
- Use object storage for large blobs and CDN caching for delivery.
- Apply sensible upload limits and rate limits.
- Batch or coalesce noncritical reads where appropriate.
- Monitor API latency, error rates, database load, queue depth, and attachment-processing delays.

## Operational excellence

Be prepared to discuss:

- How you detect a rise in failed sync operations.
- How support/operations can identify a task stuck in pending synchronization.
- How you safely roll out an API/schema change when old app versions remain in use.
- How you retry failed jobs without creating duplicate records.
- How you handle a partial outage of the API or object storage.
- What logs, metrics, and correlation IDs help trace one task from Android to backend.
- How you test offline mode, process death, airplane mode, low storage, and interrupted uploads.

---

# 16. Product engineering and trade-offs (25-minute discussion)

The interview may go beyond architecture diagrams. Explain how you would deliver and operate the feature.

## Feature slicing

A possible incremental delivery plan:

1. **MVP:** task list/details from API, local Room cache, basic status updates.
2. **Offline writes:** persist local task updates and an Outbox; add WorkManager sync and idempotent APIs.
3. **Documentation:** local photo capture, attachment metadata, pre-signed upload, upload status.
4. **Hardening:** conflict handling, retries, observability, localization, accessibility, and storage cleanup.

## Trade-offs to articulate

- REST versus gRPC: simplicity and ecosystem versus typed RPC and streaming.
- Cursor versus offset pagination: stable continuation versus implementation simplicity.
- Immediate upload versus queued upload: freshness versus offline reliability and battery/network cost.
- Modular monolith versus microservices: operational simplicity versus independent deployment/scaling needs.
- Local optimistic completion versus server-confirmed completion: responsive user experience versus business validation.

Do not present one technology as universally best. Explain why it fits the requirements and what it costs.

---

# 17. Quick interview checklist

Use this checklist during practice. It is not necessary to cover every point in every interview; prioritize what the problem requires.

- [ ] Clarify the user, product scope, and primary journey.
- [ ] List functional requirements and prioritize must-haves.
- [ ] Define non-functional requirements with measurable targets where possible.
- [ ] State scale assumptions and ask about peak usage and media volume.
- [ ] Clarify offline read/write requirements and conflict expectations.
- [ ] Identify out-of-scope areas.
- [ ] Choose communication: REST, GraphQL, gRPC, polling, WebSocket, SSE, push.
- [ ] Explain TCP/UDP at the correct transport layer if relevant.
- [ ] Design APIs, including pagination and idempotency.
- [ ] Define entities, relationships, event history, attachment metadata, and versions.
- [ ] Draw backend HLD, including database, object storage, CDN, and async processing.
- [ ] Draw mobile Presentation/Domain/Data layers.
- [ ] Explain UDF, Compose state, repositories, and dependency injection.
- [ ] Explain Room as the local source of truth.
- [ ] Explain Outbox + WorkManager synchronization, retries, ordering, and conflict handling.
- [ ] Explain photo storage and upload lifecycle.
- [ ] Cover performance, observability, testing, rollout, and maintenance.
- [ ] State trade-offs and what you would build first.

---

# 18. Practice prompt: Robin maintenance workflow

**Design an offline-first maintenance documentation feature for a field-service mobile app.**

A technician receives a shift with assigned maintenance tasks. At a customer's home, the technician must view the task, follow a checklist, record measurements, add notes, take photos, attach documents, and mark the task as completed or requiring more work. Connectivity may be unavailable for hours. When connectivity returns, all changes and attachments must synchronize reliably with the backend.

Assume 1,000–10,000 technicians across multiple EU countries. The mobile app is Android; backend APIs and storage are part of the design. Authentication implementation is out of scope, but assume requests are authenticated.

**Start by clarifying the scope and requirements. Do not start by drawing MVVM or selecting a protocol.**

## Follow-up scenarios to practice

1. The technician loses connectivity halfway through a task.
2. The app is killed after a photo is saved but before it is uploaded.
3. The backend processes a status update, but the response is lost.
4. The worker retries and must not create duplicate status events or attachments.
5. Two technicians update the same task.
6. The task is marked completed while mandatory photos are still uploading.
7. The task list contains thousands of records and must scroll smoothly on older devices.
8. Operations needs to know which tasks are completed and which are waiting for synchronization.
9. The system needs to support local time zones, localized content, and multiple app versions.

A strong answer does not need to solve every problem with a complex system. It should identify the risks, choose a reasonable design, explain trade-offs, and show how the system behaves when parts fail.
