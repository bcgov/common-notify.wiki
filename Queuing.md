Notify Queueing Architecture (Ingestion + Delivery Model)

Overview

This document describes the queueing architecture for the Notify service using Redis + BullMQ.

The design focuses on:

- Decoupling ingestion from delivery
- Supporting multi-channel notifications
- Enabling delayed/scheduled sends
- Keeping workers simple and scalable

⸻

High-Level Flow

```mermaid
graph TD
    A["Client"] -->|Request| B["API Gateway"]
    B --> C["Notify API<br/>(POST /notify/*)"]
    C --> V["Validation<br/>- Schema<br/>- Channels<br/>- Required fields"]
    V -->|Invalid| E1["Error<br/>400/422"]
    E1 --> A
    V -->|Valid| D["notification_request<br/>status: PENDING"]
    D --> E["Ingestion Queue"]
    E --> F["Ingestion Worker<br/>- Validate channels<br/>- Normalize payloads"]
    F --> G["Delivery Queues<br/>one per channel<br/>email, sms, msgApp"]
    G --> J["Delivery Workers<br/>Retry: 3 attempts<br/>Backoff: exponential"]
    J --> M["Notification Providers<br/>CHES, GC Notify, etc."]
    M --> P["Update Status<br/>COMPLETED or FAILED<br/>error_reason"]

    style A fill:#e1f5ff
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style V fill:#ffccbc
    style E1 fill:#ffcccc
    style D fill:#e8f5e9
    style E fill:#fce4ec
    style F fill:#fff9c4
    style G fill:#fce4ec
    style J fill:#ffe0b2
    style M fill:#c8e6c9
    style P fill:#a5d6a7
```

⸻

Queues

1. Ingestion Queue

Name: notification-ingestion

Responsibilities:

- Light validation
- Determine channels (email, sms, etc.)
- Fan-out into channel-specific jobs

⸻

Delivery Queues (Per Channel)

Queues for each channel:

- email-queue
- sms-queue

Responsibilities:

- Send notifications
- Handle retries with exponential backoff
- Handle provider-specific logic
- Update notification status in database
- Capture error messages on failure

⸻

Detailed Processing Flow

Step 1: API Layer

- Receives unified request payload
- Validates schema, channels, and required fields
- If validation fails: Returns 400/422 error immediately (no DB record created)
- If validation passes, create `notification_request` record with status = PENDING, and returns 202
  to client with notifyId and correlationId

⸻

Step 2: Ingestion Queue

await ingestionQueue.add('process', job);

⸻

Step 3: Ingestion Worker

Responsibilities:

- Determine channels present in request
- Normalize into channel-specific payloads

Then enqueue:

await emailQueue.add('send', job); await smsQueue.add('send', job);

⸻

Step 4: Delivery Workers

Each channel worker (email, SMS, etc):

1. Updates DB status to SENDING
2. Sends message to provider with idempotency checks
3. On success: Updates status to COMPLETED
4. On error:
   - If not final attempt: lets BullMQ retry
   - If final attempt (attempt >= 2): Updates status to FAILED with error_reason

⸻

Scheduling / Delayed Sends

Handled entirely by BullMQ.

Example:

```
await emailQueue.add('send-email', payload, {
  delay: sendAt ? sendAt - Date.now() : 0
});
```

BullMQ:

- Stores delayed jobs in Redis
- Promotes jobs when ready

⸻

Redis Persistence (Important)

To prevent data loss:

Enable AOF (Append Only File)

appendonly yes appendfsync everysec

This ensures:

- Jobs survive restarts
- Minimal data loss (~1 second worst case)

⸻

Database Responsibility

The database is the source of truth, not Redis.

Table: `notification_request`

Tracks:

- Tenant
- Status (PENDING → QUEUED → SENDING → COMPLETED/FAILED)
- Payload (for retry resilience if Redis is unavailable)
- Error reason (when status = FAILED)
- Created/updated timestamps
- Audit trail (createdBy, updatedBy)

Key columns:

```sql
- id (uuid, PK)
- tenant_id (uuid, FK)
- status (enum: pending, queued, sending, completed, failed)
- payload (jsonb) -- Full request for potential replays
- error_reason (text, nullable) -- Error message on failure
- created_at, updated_at
- created_by, updated_by
```

Queues are ephemeral execution layers, not storage. Redis can be wiped without data loss - the
database retains all notification history and can reprocess payloads if needed.

⸻

Status Lifecycle

Database-tracked statuses for each notification:

- **PENDING**: Initial state after API creates record
- **QUEUED**: Job added to ingestion queue
- **SENDING**: Delivery worker actively sending to provider
- **COMPLETED**: Successfully delivered
- **FAILED**: Permanently failed after 3 retry attempts

Failed notifications include `error_reason` field with the error message for debugging.

⸻

Implementation: Service-Layer with @Queueable Decorator

Strategy

Use a NestJS decorator @Queueable to handle queueing logic at the controller level. This provides
the following:

- Fire-and-forget pattern (immediate response to client)
- Automatic idempotency (notifyId as job key)
- Correlation ID generation for end-to-end tracing
- Zero custom code in endpoint code

Idempotency Strategy

1. **Job Key:** notifyId used as BullMQ jobId prevents duplicate queue entries
2. **DB Check:** Ingestion worker checks if notification_request.id already exists
3. **Retry Safety:** Failed jobs stored with unique correlationId for tracing

Correlation ID Threading

Pass correlationId through all logs and queue payloads:

```typescript
// API Layer
this.logger.log('Notification queued', {
  correlationId,
  notifyId,
  tenantId,
})

// Ingestion Worker
this.logger.log('Processing ingestion job', {
  correlationId,
  notifyId,
})

// Delivery Worker
this.logger.log('Sending email', {
  correlationId,
  notifyId,
  channel: 'email',
})
```

This enables full end-to-end tracing: `API → Queue → Worker → Provider`

Error Handling & Failure Tracking

When a delivery job fails:

1. **Retry Logic**: BullMQ automatically retries with exponential backoff
   - Max attempts: 3
   - Initial delay: 2000ms (2 seconds)
   - Exponential backoff: delay doubles after each retry
   - Total retry window: ~6 seconds

2. **Final Failure**: After 3 failed attempts, the job is marked as failed and removed from queue

3. **Error Persistence**: When a job fails permanently (attempt >= 2), the notification is updated
   with:
   - Status: `FAILED`
   - `error_reason`: Human-readable error message from the provider

4. **Dead Letter Queue Alternative**: The `notification_request` table with `status='failed'` and
   `error_reason IS NOT NULL` serves as the system's effective DLQ:
   - Query failed notifications:
     `SELECT * FROM notification_request WHERE status='failed' ORDER BY updated_at DESC`
   - Filtered index for performance: `idx_notification_request_status_error`
   - Enables debugging, monitoring, and future manual replay if needed

Client can later poll `/api/v1/notify/{notifyId}` for final status.

⸻

**Replay Strategy**

If a notification failed due to temporary provider outage:

1. Query the `payload` column (contains full original request)
2. Requeue manually: `POST /admin/notifications/{id}/retry`
3. Worker processes with fresh backoff attempt counter

**Performance Tuning**

- Concurrency per queue: Default 2 workers per channel
- Can scale horizontally by adding more worker processes
- Exponential backoff prevents thundering herd on provider failures
- Filtered index on `(status, error_reason)` enables fast failure queries
