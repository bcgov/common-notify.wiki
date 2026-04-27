# API Status Codes Reference

This document defines the standard HTTP status codes returned by the Notify API and when they are used.

## Success Responses (2xx)

### 200 OK
- **Use Case**: Request succeeded and returned data (typically for GET requests)
- **Response Body**: Always includes data payload
- **Examples**:
  - `GET /api/v1/notifications` - List notifications
  - `GET /api/v1/notify/status/{notifyId}` - Get notification status
  - `GET /api/v1/templates` - List templates
  - `GET /api/v1/notifyevent/types` - List event types
  - `POST /api/v1/notifyevent/preview` - Preview without sending

### 201 Created
- **Use Case**: Request succeeded and created a new resource that is immediately processed/persisted
- **Response Body**: Created resource details
- **Examples**:
  - Direct synchronous API calls that create resources immediately
  - CHES passthrough endpoints that process immediately
  - GC Notify passthrough endpoints
- **Note**: Do NOT use for operations queued for async processing

### 202 Accepted
- **Use Case**: Request accepted and queued for asynchronous processing; no guarantee of immediate completion
- **Response Body**: Includes notification ID, status, channels, and timestamp
- **Examples**:
  - `POST /api/v1/notifysimple` - Multi-channel send
  - `POST /api/v1/notifysimple/email` - Email send
  - `POST /api/v1/notifysimple/sms` - SMS send
  - `POST /api/v1/notifyevent` - Event-type notification
  - `POST /ches/api/v1/promote` - Promote queued messages
- **Client Expectation**: Must poll `/api/v1/notify/status/{notifyId}` or wait for callbacks to determine final outcome

### 204 No Content
- **Use Case**: Request succeeded but there is no content to return
- **Response Body**: Empty (no JSON body)
- **Examples**:
  - `DELETE /api/v1/notify/{notifyId}` - Cancel pending notification
  - `DELETE /api/v1/notify/registerCallback/{callbackId}` - Delete callback
  - `DELETE /ches/api/v1/cancel` - Cancel CHES messages

---

## Client Error Responses (4xx)

### 400 Bad Request
- **Use Case**: Request is malformed or invalid syntax
- **Response Body**: Error details with type and description
- **Examples**:
  - Missing required headers
  - Invalid JSON format in request body
  - Malformed URL parameters
  - Invalid UUID format in path parameters
- **Client Action**: Fix the request format and retry

### 401 Unauthorized
- **Use Case**: Authentication failed or missing
- **Response Body**: Error details explaining auth failure
- **Examples**:
  - Missing `Authorization` header
  - Invalid or expired JWT token
  - Invalid API key (for GC Notify endpoints)
- **Client Action**: Obtain valid credentials and retry

### 403 Forbidden
- **Use Case**: Authenticated but not authorized to access the resource
- **Response Body**: Error details explaining why access is denied
- **Examples**:
  - User does not belong to the tenant
  - User lacks required permissions for the operation
  - Tenant is inactive/suspended
- **Client Action**: Use different credentials or contact administrator

### 404 Not Found
- **Use Case**: Resource does not exist
- **Response Body**: Error details indicating which resource was not found
- **Examples**:
  - `GET /api/v1/notify/status/{notifyId}` where notifyId doesn't exist
  - `GET /api/v1/templates/{templateId}` where template doesn't exist
  - `GET /api/v1/notifyevent/types/{eventTypeId}` where type doesn't exist
- **Client Action**: Verify the resource ID and retry, or handle gracefully

### 422 Unprocessable Entity
- **Use Case**: Request is syntactically valid but fails semantic/business validation
- **Response Body**: Array of validation errors with field names and error messages
- **Examples**:
  - Email validation: Invalid email address format in recipients
  - Business Rules: At least one recipient is required (email, SMS, or msgApp)
  - Business Rules: Tenant is not active
  - Template: Referenced template does not exist
  - Content: Email body is empty
  - Content: SMS body exceeds maximum length
  - Delayed Send: Scheduled time is in the past
  - Type Validation: Required field missing
  - Enum Validation: Invalid value for enum field
- **Response Format**:
  ```json
  {
    "statusCode": 422,
    "message": "Request validation failed",
    "errors": [
      "At least one recipient is required (email, SMS, or msgApp)",
      "email.recipients[0]: Invalid email address format"
    ]
  }
  ```
- **Client Action**: Fix the validation errors and retry

### 429 Too Many Requests
- **Use Case**: Rate limit exceeded
- **Response Body**: Error details with retry guidance
- **Headers**: `Retry-After` indicating seconds to wait
- **Examples**:
  - Too many requests in a short time window
  - Tenant-level rate limit exceeded
- **Client Action**: Wait for the specified duration before retrying

---

## Server Error Responses (5xx)

### 500 Internal Server Error
- **Use Case**: Unexpected server error
- **Response Body**: Error details (limited details in production)
- **Examples**:
  - Database connection failure (temporary)
  - Unhandled exception in business logic
  - Corrupted data in database
- **Client Action**: Retry with exponential backoff; contact support if persists

### 501 Not Implemented
- **Use Case**: Endpoint exists but functionality is not yet implemented
- **Response Body**: Error message indicating feature is coming soon
- **Examples**:
  - `POST /api/v1/notifyevent` - Event-type send (currently placeholder)
  - `POST /api/v1/notifyevent/preview` - Event-type preview (currently placeholder)
- **Client Action**: Use alternative endpoints or wait for implementation

### 503 Service Unavailable
- **Use Case**: Server temporarily unavailable (maintenance, overload, downstream service down)
- **Response Body**: Error details explaining the outage
- **Headers**: `Retry-After` indicating when service will be available
- **Examples**:
  - Database is down
  - Queue service (Redis) is unavailable
  - Email adapter (CHES) is down
  - SMS adapter (Twilio) is unavailable
- **Client Action**: Retry after the specified duration; check system status page

---

## Summary Table

| Status | Name | Use Case | Has Body |
|--------|------|----------|----------|
| **200** | OK | GET succeeded, returned data | Yes (data) |
| **201** | Created | Resource created synchronously | Yes (resource) |
| **202** | Accepted | Request queued for async processing | Yes (metadata) |
| **204** | No Content | Success, nothing to return | No |
| **400** | Bad Request | Malformed request | Yes (error) |
| **401** | Unauthorized | Authentication failed | Yes (error) |
| **403** | Forbidden | Not authorized | Yes (error) |
| **404** | Not Found | Resource doesn't exist | Yes (error) |
| **422** | Unprocessable Entity | Validation/business rule failed | Yes (errors) |
| **429** | Too Many Requests | Rate limit exceeded | Yes (error) |
| **500** | Internal Server Error | Server error | Yes (error) |
| **501** | Not Implemented | Feature not ready | Yes (error) |
| **503** | Service Unavailable | Server unavailable | Yes (error) |

---

## Response Body Patterns

### Success Response (200, 201)
```json
{
  "notifyId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "COMPLETED",
  "channels": ["email"],
  "createdAt": "2026-04-27T15:30:00Z"
}
```

### Accepted Response (202)
```json
{
  "notifyId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "PENDING",
  "channels": ["email", "sms"],
  "createdAt": "2026-04-27T15:30:00Z",
  "message": "Notification queued for processing"
}
```

### Error Response (4xx, 5xx)
```json
{
  "statusCode": 422,
  "message": "Request validation failed",
  "errors": [
    "Field error 1",
    "Field error 2"
  ]
}
```

### CHES Passthrough Error (4xx, 5xx)
```json
{
  "status_code": 400,
  "message": "Bad request",
  "txId": "550e8400-e29b-41d4-a716-446655440000"
}
```

### GC Notify Passthrough Error (4xx, 5xx)
```json
{
  "result": {
    "status_code": 401,
    "errors": [
      {
        "error": "AuthError",
        "message": "Invalid API key"
      }
    ]
  }
}
```

---

## Design Principles

1. **202 for Queue Operations**: Any endpoint using the `@Queueable` decorator returns `202 Accepted`
2. **201 for Synchronous Creates**: Only use `201` when resource is immediately created and processing is complete
3. **422 for Validation**: Semantic validation errors (not syntax errors) use `422`, not `400`
4. **204 for Deletions**: Delete operations return `204 No Content` with no response body
5. **Consistent Error Format**: All errors include `statusCode`, `message`, and `errors` array
6. **Idempotency**: Retrying a request with same parameters should be safe
