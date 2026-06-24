Create an account on GC Notify ([https://notification.canada.ca/](https://notification.canada.ca/)), you will have to request access and this should be granted quickly.

Once logged in you will see the Dashboard.

Navigate to the API integration tab and click Api Keys

Click Create API key

For testing create either a test key or a team + safelist key.

To test the GC Notify passthrough, use the postman routes in the repo, adding your GC Notify api key to the corresponding variable. Alternatively, call the API gateway routes with your API Gateway credentials and include the header X-GC-Notify-Api-Key with your key. 

You'll need to update the .env file:
`GC_NOTIFY_BASE_URL=https://api.notification.canada.ca`

# GC Notify → Notify Routing

GC Notify is shutting down. This doc describes how the Notify service handles
GC Notify-compatible requests during migration, including the two distinct routes,
how the per-tenant feature flags drive execution, and how the internal delivery
pipeline adapts GC Notify's request shape.

## Routes

| Route | Guard | When to use |
|---|---|---|
| `/gcnotify/v2/...` | `GcNotifyServiceGuard` (tenant resolution) | Clients that have been onboarded to Notify (have a CSTAR tenant + registered API key) |
| `/gcnotify-passthrough/v2/...` | `ApiKeyGuard` (format-only) | Clients not yet onboarded — no Notify tenant required |

Both routes expose the same 7 GC Notify v2-compatible endpoints and accept
`Authorization: ApiKey-v1 {key}` exactly as the real GC Notify API does.
Migrating a GC Notify integration is a single `baseUrl` config change:
`https://api.notification.canada.ca` → `https://{hostname}/gcnotify`.

---

## Diagrams

### 1a — Flag disabled: client calls passthrough route

> Client has a Kong key but no Notify tenant yet. Calls `gcnotify-passthrough/v2`.

```mermaid
sequenceDiagram
    participant C as Client
    participant K as Kong
    participant G as ApiKeyGuard
    participant CT as GcNotifyPassthroughController
    participant AC as GcNotifyApiClient
    participant GN as Real GC Notify API

    C->>K: POST /gcnotify-passthrough/v2/notifications/email
    note over C,K: Authorization: ApiKey-v1 {key}
    K->>K: pre-function: extract key → X-API-KEY
    K->>K: key-auth: validate key
    K->>CT: forward (Authorization header preserved)
    CT->>G: canActivate()
    G->>G: validate ApiKey-v1 format only
    note over G: no DB lookup, no tenant resolution
    G-->>CT: attach req.gcNotifyAuthHeader
    CT->>AC: sendEmail(body, gcNotifyAuthHeader)
    AC->>GN: POST /v2/notifications/email
    note over AC,GN: Authorization: ApiKey-v1 {key} forwarded
    GN-->>AC: 201 NotificationResponse
    AC-->>CT: remap uri/links → /gcnotify/v2/...
    CT-->>C: 201 NotificationResponse
```

---

### 1b — Flag disabled: client calls gcnotify route

> Client has a Notify tenant. `GC_NOTIFY_ROUTE_EMAIL` is off — routes to real GC Notify.

```mermaid
sequenceDiagram
    participant C as Client
    participant K as Kong
    participant SG as GcNotifyServiceGuard
    participant CT as GcNotifyController
    participant RS as GcNotifyRoutingService
    participant FF as FeatureFlagService
    participant AC as GcNotifyApiClient
    participant GN as Real GC Notify API
    participant DB as Notify DB

    C->>K: POST /gcnotify/v2/notifications/email
    K->>K: pre-function + key-auth → set x-credential-identifier
    K->>CT: forward
    CT->>SG: canActivate()
    SG->>SG: validate ApiKey-v1 format
    SG->>DB: ApiKeyConsumer → Tenant lookup (x-credential-identifier)
    DB-->>SG: tenant
    SG-->>CT: attach req.tenantId, req.gcNotifyAuthHeader
    CT->>RS: shouldExecuteInternally(GC_NOTIFY_ROUTE_EMAIL, tenantId)
    RS->>FF: isEnabled(code, tenantId)
    FF-->>RS: false
    RS-->>CT: false
    CT->>AC: sendEmail(body, gcNotifyAuthHeader)
    AC->>GN: POST /v2/notifications/email
    GN-->>AC: 201 NotificationResponse
    AC-->>CT: remap uri/links → /gcnotify/v2/...
    CT-->>C: 201 NotificationResponse
```

---

### 2a — Flag enabled: client calls gcnotify route

> Client has a Notify tenant. `GC_NOTIFY_ROUTE_EMAIL` is on — executes internally.

```mermaid
sequenceDiagram
    participant C as Client
    participant K as Kong
    participant SG as GcNotifyServiceGuard
    participant CT as GcNotifyController
    participant RS as GcNotifyRoutingService
    participant FF as FeatureFlagService
    participant IE as GcNotifyInternalExecutionService
    participant TS as TemplatesService
    participant DB as Notify DB
    participant Q as Ingestion Queue

    C->>K: POST /gcnotify/v2/notifications/email
    K->>K: pre-function + key-auth → set x-credential-identifier
    K->>CT: forward
    CT->>SG: canActivate()
    SG->>DB: ApiKeyConsumer → Tenant lookup
    DB-->>SG: tenant
    SG-->>CT: attach req.tenantId
    CT->>RS: shouldExecuteInternally(GC_NOTIFY_ROUTE_EMAIL, tenantId)
    RS->>FF: isEnabled(code, tenantId)
    FF-->>RS: true
    RS-->>CT: true
    CT->>IE: sendEmail(body, tenantId)
    IE->>DB: TemplatesRepository.findById(tenantId, template_id)
    DB-->>IE: Template
    IE->>TS: renderTemplateContent(template, personalisation)
    TS-->>IE: { subject, body }
    IE->>DB: NotificationService.create(PENDING)
    DB-->>IE: { id }
    IE->>DB: NotificationRequestDetailService.createPending(...)
    IE-->>Q: ingestionQueue.add(payload) [via setImmediate — async]
    IE-->>CT: NotificationResponse (pre-rendered subject + body)
    CT-->>C: 201 NotificationResponse

    note over Q: Async — after response is already sent
    Q-->>Q: IngestionWorker fans out to EmailDeliveryWorker
    Q-->>Q: EmailDeliveryWorker sends via CHES (uses pre-rendered content)
    Q-->>DB: update status QUEUED → PROCESSING → COMPLETED
```

---

### 2b — Flag enabled: client calls passthrough route

> Client has a Kong key. `GC_NOTIFY_ROUTE_EMAIL` is on, but client still calls the
> passthrough route. **The flag is ignored** — passthrough always forwards to real GC Notify.

```mermaid
sequenceDiagram
    participant C as Client
    participant K as Kong
    participant G as ApiKeyGuard
    participant CT as GcNotifyPassthroughController
    participant AC as GcNotifyApiClient
    participant GN as Real GC Notify API

    C->>K: POST /gcnotify-passthrough/v2/notifications/email
    K->>K: pre-function + key-auth
    K->>CT: forward
    CT->>G: canActivate()
    G->>G: validate ApiKey-v1 format only
    note over G: no tenant resolution → no flag can be evaluated
    G-->>CT: attach req.gcNotifyAuthHeader
    CT->>AC: sendEmail(body, gcNotifyAuthHeader)
    note over CT,AC: always passthrough — feature flag state is irrelevant here
    AC->>GN: POST /v2/notifications/email
    GN-->>AC: 201
    AC-->>CT: remap uri/links → /gcnotify/v2/...
    CT-->>C: 201 NotificationResponse
```

> **Note:** 2b is the mismatch scenario. If a client has been onboarded (has a Notify
> tenant) and their flag is enabled, they should be pointing their `baseUrl` at
> `/gcnotify` (not `/gcnotify-passthrough`). There is no server-side enforcement
> preventing an onboarded client from using the passthrough — it is an operational
> concern resolved by updating the client's `baseUrl` during onboarding.

---

## Use case 1 — Feature flag ON (internal execution)

> Client has a Notify tenant. `GC_NOTIFY_ROUTE_EMAIL` (or the equivalent per-operation
> flag) is enabled for that tenant.

```
Client
  │  POST /gcnotify/v2/notifications/email
  │  Authorization: ApiKey-v1 {key}
  ▼
Kong gateway
  ├─ pre-function plugin: extracts key from Authorization header → X-API-KEY
  ├─ key-auth plugin: validates X-API-KEY against Kong's key store,
  │  sets x-credential-identifier, strips X-API-KEY
  └─ forwards request to NestJS (Authorization header preserved)
  ▼
GcNotifyController
  ▼
GcNotifyServiceGuard.canActivate()
  ├─ validates Authorization: ApiKey-v1 {key} format
  ├─ reads x-credential-identifier from Kong
  ├─ ApiKeyConsumer → Tenant lookup (DB)
  └─ attaches req.tenantId, req.tenantExternalId, req.gcNotifyAuthHeader
  ▼
GcNotifyRoutingService.shouldExecuteInternally(GC_NOTIFY_ROUTE_EMAIL, tenantId)
  └─ FeatureFlagService.isEnabled() → true (tenant override or global)
  ▼
GcNotifyInternalExecutionService.sendEmail(body, tenantId)
  ├─ 1. Template lookup: TemplatesRepository.findById(tenantId, body.template_id)
  │     → 400 if not found or wrong channel type
  ├─ 2. Render synchronously: TemplatesService.renderTemplateContent(template, personalisation)
  │     → { subject, body, bodyType }
  ├─ 3. Resolve sender: NotifyConfiguration lookup ('gc_notify_default_from_email')
  ├─ 4. Create DB record: NotificationService.create({ tenantId, status: PENDING, payload })
  ├─ 5. Create detail: NotificationRequestDetailService.createPending(...)
  ├─ 6. setImmediate → ingestionQueue.add(payload)   ← async, does not block response
  └─ 7. Return 201 NotificationResponse (GC Notify shape):
        { id, reference, content: { subject, body, from_email },
          uri: /gcnotify/v2/notifications/{id},
          template: { id, version, uri: /gcnotify/v2/template/{id} } }
  ▼
Async delivery pipeline (after response is sent)
  ├─ IngestionWorker: reads request.email → fans out to email delivery queue
  │   payload = { recipients, content: { subject, body } }  ← pre-rendered, no templateId
  └─ EmailDeliveryWorker: uses pre-rendered content directly (no template re-render)
       → sends via email adapter (CHES)
```

**Key pattern — pre-rendered mode:**
The internal execution service renders the template at request time (to return the
rendered content in the 201 response, matching GC Notify's own behaviour). The job
enqueued to the ingestion queue does **not** include a top-level `templateId`, which
selects "pre-rendered mode" in the delivery worker — the worker uses `content.subject`
and `content.body` directly instead of re-rendering the template at delivery time.

---

## Use case 2 — Feature flag OFF (passthrough via tenant route)

> Client has a Notify tenant, but `GC_NOTIFY_ROUTE_EMAIL` is not yet enabled.

```
Client
  │  POST /gcnotify/v2/notifications/email
  ▼
Kong gateway  (same as above)
  ▼
GcNotifyController
  ▼
GcNotifyServiceGuard.canActivate()  (same as above — tenant is resolved)
  ▼
GcNotifyRoutingService.shouldExecuteInternally(GC_NOTIFY_ROUTE_EMAIL, tenantId)
  └─ FeatureFlagService.isEnabled() → false
  ▼
GcNotifyApiClient.sendEmail(body, req.gcNotifyAuthHeader)
  ├─ HTTP POST https://api.notification.canada.ca/v2/notifications/email
  ├─ forwards Authorization: ApiKey-v1 {key} unchanged
  └─ remaps response: rewrites uri/links to /gcnotify/v2/... (our proxy paths)
  ▼
Returns 201 NotificationResponse (GC Notify shape, sourced from real GC Notify)
```

**Note:** The response `uri` and `template.uri` fields are rewritten to point at
our `/gcnotify/v2/...` paths so clients can retrieve notifications/templates via
our proxy rather than hitting GC Notify directly.

---

## Passthrough route (`gcnotify-passthrough/v2`)

For clients that have **not yet been onboarded** to the Notify tenant system (no
CSTAR tenant, no tenant-bound API key). The main `/gcnotify/v2` route requires
a Notify tenant — `GcNotifyServiceGuard` will reject requests without one.

```
Client
  │  POST /gcnotify-passthrough/v2/notifications/email
  ▼
Kong gateway  (pre-function + key-auth — same plugin config as main route)
  ▼
GcNotifyPassthroughController
  ▼
ApiKeyGuard.canActivate()
  ├─ validates Authorization: ApiKey-v1 {key} format only
  ├─ NO x-credential-identifier lookup
  ├─ NO DB lookup
  └─ attaches req.gcNotifyAuthHeader
  ▼
GcNotifyApiClient.sendEmail(body, req.gcNotifyAuthHeader)
  └─ always passthrough — no feature flag check, no internal execution
```

**Lifecycle:**

| Stage | Client's `baseUrl` |
|---|---|
| Pre-onboarding | `.../gcnotify-passthrough` |
| Onboarded, flag OFF | `.../gcnotify` (still passthroughs via `GcNotifyApiClient`) |
| Onboarded, flag ON | `.../gcnotify` (executes internally via `GcNotifyInternalExecutionService`) |

The passthrough route has no feature flag integration because it has no tenant
resolution — there is no "current tenant" to evaluate the flag against. The
route is a migration aid: once all clients have been onboarded and their `baseUrl`
updated to `/gcnotify`, the passthrough Kong routes can be removed.

---

## Request shape mapping (GC Notify → Notify pipeline)

When internal execution is active, `GcNotifyInternalExecutionService` translates
the GC Notify request into the Notify ingestion queue's `NotifySimpleRequest` shape:

### Email

| GC Notify field | Notify pipeline field | Notes |
|---|---|---|
| `email_address` | `request.email.recipients.to[0]` | wrapped in array |
| `template_id` | _(omitted from top-level)_ | we pre-render; omitting selects pre-rendered mode in delivery worker |
| `personalisation` | `request.email.params` | kept for audit; content is pre-rendered |
| rendered subject | `request.email.content.subject` | from `TemplatesService.renderTemplateContent()` |
| rendered body | `request.email.content.body` | same |
| `reference` | `request.reference` | stashed in JSONB payload; round-tripped on GET |
| `scheduled_for` | `request.email.delayedSend` | ISO string pass-through |

### SMS

| GC Notify field | Notify pipeline field | Notes |
|---|---|---|
| `phone_number` | `request.sms.recipients.to[0]` | wrapped in array |
| `template_id` | _(omitted from top-level)_ | same pre-rendered mode rationale |
| `personalisation` | `request.sms.params` | kept for audit |
| rendered body | `request.sms.content.body` | from `TemplatesService.renderTemplateContent()` |
| `reference` | `request.reference` | stashed in JSONB payload |
| `scheduled_for` | `request.sms.delayedSend` | ISO string pass-through |

---

## Feature flags

Six per-operation flags control which GC Notify operations route internally.
All default to `false` (passthrough) globally; tenant overrides are set via the
feature flags admin UI.

| Flag code | Operation |
|---|---|
| `gc_notify_route_email` | `POST /notifications/email` |
| `gc_notify_route_sms` | `POST /notifications/sms` |
| `gc_notify_route_get_notification` | `GET /notifications/{id}` |
| `gc_notify_route_list_notifications` | `GET /notifications` |
| `gc_notify_route_get_template` | `GET /template/{id}` |
| `gc_notify_route_list_templates` | `GET /templates` |

Bulk send (`POST /notifications/bulk`) has no flag — it is always passthrough.
A native mail-merge job runner is being built separately.

Resolution order: tenant override → global → `false` (passthrough).
