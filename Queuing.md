# Notification Queuing System

## Introduction

Notify uses Bull/BullMQ with Redis to implement an asynchronous job queuing system for processing notifications. This architecture enables:

- Durability: Notifications are persisted to the database before queuing, ensuring no request is
  lost
- Scalability: Jobs are processed asynchronously by dedicated workers, preventing request
  blocking
- Resilience: Failed jobs are retried automatically with exponential backoff
- Decoupling: API requests (ingestion) are separated from delivery processing (email/SMS)

Endpoints that need queuing must use the `@Queuable` decorator.

### Queue Architecture

Initial requests are stored in the `notification_request` table, along with the payload, to handle cases where redis has crashed or is restarting.  These items will be enqueued to the ingestion queue if (and when) redis is available.  The happy path is that redis will be up, and requests flow from the `notification_request` table to the ingestion queue rapidly.

The system uses an ingestion queue to rapidly accept notification requests, and then delivery queues to handle the delivery (one queue for eah delivery type: email, sms, etc):

1. Ingestion Queue - Receives incoming notification requests from the API, validates them, and
   distributes to delivery queues
2. Delivery Queue - Processes delivery jobs, sends via adapter (currently CHES), and
   updates notification status

### Notification Lifecycle

1. **API Request** → **Database Record** → **Ingestion Queue** → **Delivery Queues** → **Provider**
   → **Status Update**

---

## Queue Processing Diagram

```mermaid
graph TD
    API["API Request<br/>(POST /api/notify)"]
    Decorator["@Queueable Decorator"]
    DB["Create Notification<br/>Record in Database<br/>(Status: PENDING)"]
    Queue["Queue to Redis<br/>(Ingestion Queue)"]
    Status1["Update Status<br/>(QUEUED)"]

    Ingestion["Ingestion Worker<br/>(processes job)"]
    Validate["Validate Channels<br/>(Email/SMS)"]

    EmailQueue["Add to Email<br/>Delivery Queue"]
    SMSQueue["Add to SMS<br/>Delivery Queue"]

    EmailWorker["Email Delivery Worker"]
    SMSWorker["SMS Delivery Worker"]

    EmailAdapter["Send via CHES<br/>Adapter"]
    SMSAdapter["Send via SMS<br/>Adapter"]

    UpdateSuccess["Update Status<br/>(COMPLETED)"]
    UpdateFail["Update Status<br/>(FAILED)"]

    Retry["Retry Job<br/>exponential backoff<br/>3 attempts"]

    API --> Decorator
    Decorator --> DB
    DB --> Queue
    Queue --> Status1
    Status1 --> Ingestion

    Ingestion --> Validate
    Validate --> EmailQueue
    Validate --> SMSQueue

    EmailQueue --> EmailWorker
    SMSQueue --> SMSWorker

    EmailWorker --> EmailAdapter
    SMSWorker --> SMSAdapter

    EmailAdapter --> UpdateSuccess
    SMSAdapter --> UpdateSuccess

    EmailWorker -->|Error| Retry
    SMSWorker -->|Error| Retry
    Retry -->|3 attempts failed| UpdateFail
```

---

## Debugging Queues

### Connect to Redis CLI

```bash
docker exec -it redis redis-cli
```

You should see the Redis prompt:

```
127.0.0.1:6379>
```

### View Queue Status

**List all Bull queue keys:**

```redis
KEYS bull:*
```

**Check ingestion queue waiting jobs:**

```redis
LLEN bull:ingestion-queue:wait
LRANGE bull:ingestion-queue:wait 0 -1
```

**Check email delivery queue waiting jobs:**

```redis
LLEN bull:email-delivery-queue:wait
LRANGE bull:email-delivery-queue:wait 0 -1
```

**Check active jobs (currently being processed):**

```redis
LLEN bull:ingestion-queue:active
LRANGE bull:ingestion-queue:active 0 -1
```

**Check failed jobs:**

```redis
LLEN bull:ingestion-queue:failed
LRANGE bull:ingestion-queue:failed 0 -1
```

**Check completed jobs:**

```redis
LLEN bull:ingestion-queue:completed
LRANGE bull:ingestion-queue:completed 0 -1
```

### Inspect Job Details

**Get all data for a specific job:**

```redis
HGETALL bull:ingestion-queue:data:{jobId}
```

Replace `{jobId}` with an actual job ID from the queue listings above.

**Get job stats:**

```redis
HGETALL bull:ingestion-queue:stats
```

### Monitor Redis Activity

Watch Redis commands in real-time:

```redis
MONITOR
```

Press `Ctrl+C` to exit.

### Exit Redis CLI

```redis
exit
```

---

## Job Payload Structure

### Ingestion Job

```json
{
  "notifyId": "550e8400-e29b-41d4-a716-446655440000",
  "recordId": "660e8400-e29b-41d4-a716-446655440001",
  "tenantId": "770e8400-e29b-41d4-a716-446655440002",
  "request": {
    "email": {
      "to": ["user@example.com"],
      "subject": "Test Notification",
      "body": "This is a test"
    },
    "sms": {
      "to": ["+1234567890"],
      "body": "SMS notification"
    }
  },
  "requestedAt": "2026-04-20T12:34:56.789Z"
}
```

### Delivery Job

```json
{
  "notifyId": "550e8400-e29b-41d4-a716-446655440000",
  "recordId": "660e8400-e29b-41d4-a716-446655440001",
  "tenantId": "770e8400-e29b-41d4-a716-446655440002",
  "channel": "email",
  "payload": {
    "to": ["user@example.com"],
    "subject": "Test Notification",
    "body": "This is a test"
  },
  "attempt": 0
}
```

---

## Notification Status Flow

| Status       | Description                                        | When Set                    |
| ------------ | -------------------------------------------------- | --------------------------- |
| `PENDING`    | Initial status when record created, awaiting queue | On API request acceptance   |
| `QUEUED`     | Successfully added to Redis queue                  | After Ingestion Queue add   |
| `PROCESSING` | Delivery worker is processing                      | Before attempting delivery  |
| `COMPLETED`  | Successfully delivered                             | After provider confirmation |
| `FAILED`     | Failed after all retries exhausted                 | After 3 failed attempts     |

---

## Retry Logic

- **Max Attempts**: 3
- **Backoff Strategy**: Exponential
- **Initial Delay**: 2000ms (2 seconds)
- **Growth**: Each retry increases delay exponentially

Example retry timeline:

1. Initial attempt: Immediate
2. First retry: ~2 seconds
3. Second retry: ~4 seconds
4. Third retry: ~8 seconds

If all 3 attempts fail, status is updated to `FAILED`.

---

## Troubleshooting

### Issue: Jobs not being processed

1. Check if workers are running: `docker compose logs backend | grep "worker"`
2. Verify Redis is healthy: `docker compose logs redis`
3. Check for errors in backend logs: `docker compose logs backend`

### Issue: "Notification request with id not found"

This indicates the job was queued but the database record cannot be found during processing:

1. Verify record was created: `SELECT * FROM notification_request WHERE id = '{recordId}';`
2. Check tenantId matches: Ensure job's tenantId matches database record's tenantId
3. Check database connectivity: `docker compose logs backend | grep "query:"`

### Issue: Redis connection refused

1. Ensure Redis container is running: `docker ps | grep redis`
2. Verify Redis port (default 6379): `docker ps | grep 6379`
3. Restart Redis: `docker compose restart redis`
