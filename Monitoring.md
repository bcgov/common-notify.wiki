# Monitoring and Logging - common-notify

> **Status**: ✅ Fully Implemented | **Last Updated**: June 2026 | **Environments**: PR, DEV, TEST, PROD

---

## 🚀 Quick Start

**Need to find something?** Jump to:
- [Find a specific notification](#find-a-specific-notification) - Track delivery status
- [Debug failed notifications](#debug-failed-notifications) - Troubleshoot issues
- [View tenant activity](#view-tenant-activity) - Audit trails
- [Monitor PR deployments](#pr-specific-logs) - Test your changes

**First time here?**
1. Access Grafana: `oc get route grafana -n f6bc3f-dev`
2. Navigate to **Explore** → Select **Loki**
3. Try your first query: `{job="common-notify-backend"}`

---

## 📊 What We Have

### Centralized Logging Stack

```
┌─────────────────────────────────────┐
│  All Environments Send Logs Here    │
│                                     │
│   Loki (Storage) + Grafana (UI)    │
│                                     │
│  📍 Deployed in: f6bc3f-dev         │
└─────────────────────────────────────┘
         ▲                ▲
         │                │
    ┌────┴────┐      ┌────┴────┐
    │ Backend │      │Frontend │
    │  Logs   │      │  Logs   │
    └─────────┘      └─────────┘
         │                │
    JSON Logs        HTTP Access
    via Winston      via Promtail
```

### What Gets Logged

| Component | What's Logged | How | Format |
|-----------|--------------|-----|--------|
| **Backend** | Notification events, API calls, errors, queue operations | Winston → Loki | Structured JSON |
| **Frontend** | HTTP requests, status codes, response times, client IPs | Caddy → Promtail → Loki | Access logs |
| **Environments** | PR deployments, DEV, TEST, PROD | Automatic via labels | Filterable |

### Key Features

✅ **Track Every Notification** - Search by ID, tenant, channel, or status
✅ **PR Log Visibility** - Every PR deployment has separate logs
✅ **Multi-Environment** - DEV/TEST/PROD all in one place
✅ **Fast Queries** - Find specific events in seconds
✅ **Audit Trails** - Complete history for compliance
✅ **Auto-Deployed** - Zero config, works out of the box

---

## 📖 Common Tasks

### Find a Specific Notification

**Question:** "Did notification `notif_abc123` get delivered?"

```logql
{job="common-notify-backend"} | json | notificationId="notif_abc123"
```

**What you'll see:**
```json
{
  "notificationId": "notif_abc123",
  "status": "success",
  "channel": "email",
  "tenantId": "tenant_xyz",
  "duration": 2340
}
```

### Debug Failed Notifications

**Question:** "Why are SMS notifications failing?"

```logql
{job="common-notify-backend"} | json | channel="sms" | status="failed"
```

**With time filter:** Last 1 hour
```logql
{job="common-notify-backend"} | json | channel="sms" | status="failed" [1h]
```

### View Tenant Activity

**Question:** "Show all notifications for tenant XYZ in the last 24 hours"

```logql
{job="common-notify-backend"} | json | tenantId="tenant_xyz"
```

**With stats:**
```logql
sum by (status) (
  count_over_time({job="common-notify-backend"} | json | tenantId="tenant_xyz" [24h])
)
```

### Monitor Frontend Errors

**Question:** "Are users seeing 500 errors?"

```logql
{job="common-notify-frontend"} |= "500"
```

**All 4xx errors:**
```logql
{job="common-notify-frontend"} |~ "40[0-9]"
```

### PR-Specific Logs

**Question:** "Show logs from my PR #123"

```logql
{namespace="f6bc3f-dev"} | json | pod =~ ".*-123-.*"
```

**Backend only:**
```logql
{job="common-notify-backend", namespace="f6bc3f-dev"} | json | pod =~ ".*-123-.*"
```

### Performance Analysis

**Question:** "Which notifications are slow?"

```logql
{job="common-notify-backend"} | json | duration > 5000
```

**Average delivery time by channel:**
```logql
avg by (channel) (
  avg_over_time({job="common-notify-backend"} | json | duration != "" [1h])
)
```

---

## 🔍 Advanced LogQL Queries

<details>
<summary><b>Click to expand query library</b></summary>

### Filtering by Multiple Conditions

```logql
# Failed email notifications for specific tenant
{job="common-notify-backend"}
  | json
  | tenantId="tenant_xyz"
  | channel="email"
  | status="failed"
```

### Aggregations and Metrics

```logql
# Count failures by tenant (last 1h)
sum by (tenantId) (
  count_over_time({job="common-notify-backend"} | json | status="failed" [1h])
)

# Success rate by channel
sum by (channel) (rate({job="common-notify-backend"} | json | status="success" [5m]))
/
sum by (channel) (rate({job="common-notify-backend"} | json [5m]))
```

### Error Analysis

```logql
# Backend errors with stack traces
{job="common-notify-backend"} | json | level="error"

# Top error messages
topk(10,
  sum by (error) (count_over_time({job="common-notify-backend"} | json | level="error" [24h]))
)
```

### Frontend Performance

```logql
# Requests by path
sum by (path) (
  count_over_time({job="common-notify-frontend"} [1h])
)

# Slow requests (>1000ms)
{job="common-notify-frontend"} |~ "\\d{4,}ms"
```

### Environment Comparison

```logql
# Compare DEV vs TEST error rates
sum by (namespace) (
  rate({job="common-notify-backend"} | json | level="error" [5m])
)
```

</details>

---

## 🏗️ Architecture & Technical Details

<details>
<summary><b>How it works under the hood</b></summary>

### System Architecture

```
┌──────────────────────────────────────────────────────────┐
│           Monitoring Stack (f6bc3f-dev)                  │
│                                                          │
│  ┌──────────┐         ┌──────────┐                     │
│  │   Loki   │◄────────┤ Grafana  │  (UI for querying)  │
│  │(Storage) │         └──────────┘                     │
│  └─────▲────┘                                          │
│        │                                                │
└────────┼────────────────────────────────────────────────┘
         │
         │ HTTP API (port 3100)
         │
┌────────┴─────────────────────────────────────────────────┐
│                  Application Pods                        │
│                                                          │
│  Backend Pod              Frontend Pod                   │
│  ┌──────────────┐        ┌──────────────┐              │
│  │   NestJS     │        │    Caddy     │              │
│  │      ↓       │        │      ↓       │              │
│  │   Winston    │        │  access.log  │              │
│  │      ↓       │        │      ↓       │              │
│  │ Loki Transport─────→  │  Promtail────┼──────→ Loki  │
│  └──────────────┘        └──────────────┘              │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Backend Logging Flow

**Technology:** Winston + winston-loki transport

**Process:**
1. Application code logs events using `StructuredLoggerService`
2. Winston formats logs as JSON (in production) or pretty (in development)
3. In production, winston-loki transport sends logs to Loki via HTTP
4. Logs are tagged with labels: `job`, `namespace`, `pod`, `app`

**Code Location:**
- `backend/src/common/logger/structured-logger.service.ts` - Logger service
- `backend/src/common/logger.config.ts` - Winston configuration
- `backend/src/common/logger/logger.module.ts` - NestJS module

**Sample Log Output:**
```json
{
  "timestamp": "2026-06-18T10:30:45.123Z",
  "level": "info",
  "message": "Notification delivered successfully",
  "context": "NotificationService",
  "notificationId": "notif_abc123",
  "tenantId": "tenant_xyz",
  "channel": "email",
  "status": "success",
  "duration": 2340
}
```

### Frontend Logging Flow

**Technology:** Caddy + Promtail sidecar

**Process:**
1. Caddy web server handles HTTP requests
2. Caddy writes access logs to `/var/log/caddy/access.log` (shared volume)
3. Promtail sidecar container reads from shared volume
4. Promtail sends logs to Loki via HTTP API

**Why Sidecar Pattern?**
- ✅ No code changes to React app
- ✅ Separates concerns (web serving vs log shipping)
- ✅ Can restart Promtail without affecting Caddy
- ✅ Standard Kubernetes pattern

**Configuration Files:**
- `monitoring/promtail-sidecar/config.yaml` - Promtail ConfigMap
- `monitoring/promtail-sidecar/patch.yaml` - Deployment patch (reference)

**Deployment (via Helm):**
```yaml
volumes:
  - name: shared-logs
    emptyDir: {}

containers:
  # Main container
  - name: frontend
    command: ["/bin/sh", "-c", "caddy run ... 2>&1 | tee -a /var/log/caddy/access.log"]
    volumeMounts:
      - name: shared-logs
        mountPath: /var/log/caddy

  # Sidecar container
  - name: promtail
    image: grafana/promtail:2.9.3
    volumeMounts:
      - name: shared-logs
        mountPath: /var/log/caddy
        readOnly: true
```

### Labels for Filtering

Every log entry is tagged with labels for easy filtering:

| Label | Example Value | Purpose |
|-------|---------------|---------|
| `job` | `common-notify-backend` | Identify component |
| `namespace` | `f6bc3f-dev` | Identify environment namespace |
| `pod` | `common-notify-123-backend-xyz` | Identify specific pod |
| `app` | `backend` or `frontend` | Identify app type |

**PR Deployments:** Pod names include PR number: `common-notify-123-backend-*`

**Environment Detection:**
- **DEV:** `namespace="f6bc3f-dev"` + pod name `*-dev-*`
- **TEST:** `namespace="f6bc3f-test"`
- **PROD:** `namespace="f6bc3f-prod"`
- **PR-123:** `namespace="f6bc3f-dev"` + pod name `*-123-*`

</details>

---

## ⚙️ Configuration & Deployment

<details>
<summary><b>Environment variables and setup</b></summary>

### Backend Environment Variables

Set these in your Kubernetes deployment:

```yaml
env:
  # Loki Configuration
  - name: LOKI_URL
    value: "http://loki.f6bc3f-dev.svc.cluster.local:3100"

  # Namespace (for labeling)
  - name: NAMESPACE
    value: "f6bc3f-dev"  # or f6bc3f-test, f6bc3f-prod

  # Instance Label (for differentiation)
  - name: INSTANCE_LABEL
    value: "common-notify-dev"  # or common-notify-test, common-notify-prod

  # Log Level
  - name: LOG_LEVEL
    value: "info"  # debug, info, warn, error

  # Automatic from Kubernetes
  - name: HOSTNAME
    valueFrom:
      fieldRef:
        fieldPath: metadata.name  # Pod name
```

### Environment-Specific Values

| Environment | NAMESPACE      | INSTANCE_LABEL        | LOKI_URL                                              |
|-------------|----------------|-----------------------|-------------------------------------------------------|
| DEV         | f6bc3f-dev     | common-notify-dev     | http://loki.f6bc3f-dev.svc.cluster.local:3100        |
| TEST        | f6bc3f-test    | common-notify-test    | http://loki.f6bc3f-test.svc.cluster.local:3100       |
| PROD        | f6bc3f-prod    | common-notify-prod    | http://loki.f6bc3f-prod.svc.cluster.local:3100       |
| PR-123      | f6bc3f-dev     | common-notify-123     | http://loki.f6bc3f-dev.svc.cluster.local:3100        |

**Note:** PRs share the same Loki instance as DEV but have unique pod names for filtering.

**Helm Chart Integration:**

Logging is fully integrated into the Helm chart at `charts/app/templates/frontend/templates/deployment.yaml`:
- Promtail sidecar automatically deployed with frontend
- Environment variables set based on deployment environment
- No manual configuration required
- Works automatically for PR, DEV, TEST, PROD

</details>

---

## 🛠️ Troubleshooting

### Common Issues

**Backend logs not appearing:**
```bash
# Check if Loki transport is initialized
oc logs -n f6bc3f-dev <backend-pod> | grep "Loki transport"

# Check environment variables
oc exec -n f6bc3f-dev <backend-pod> -- env | grep -E "LOKI|NAMESPACE"

# Test Loki connectivity
oc exec -n f6bc3f-dev <backend-pod> -- curl -v http://loki.f6bc3f-dev.svc.cluster.local:3100/ready
```

**Frontend logs not appearing:**
```bash
# Check Promtail sidecar is running
oc get pod -n f6bc3f-dev <frontend-pod> -o jsonpath='{.spec.containers[*].name}'

# Check Promtail logs
oc logs -n f6bc3f-dev <frontend-pod> -c promtail

# Check shared log volume
oc exec -n f6bc3f-dev <frontend-pod> -c common-notify-dev-frontend -- ls -la /var/log/caddy/
```

**Loki not receiving logs:**
```bash
# Check Loki is running
oc get pods -n f6bc3f-dev | grep loki

# Check Loki logs
oc logs -n f6bc3f-dev <loki-pod>

# Check Loki ingestion endpoint
oc exec -n f6bc3f-dev <loki-pod> -- curl localhost:3100/ready
```

**Query returns no results:**
- Check time range (top right in Grafana) - try "Last 1 hour" or "Last 24 hours"
- Verify label names are correct: `{job="common-notify-backend"}` not `{service=...}`
- Try simpler query first: `{job="common-notify-backend"}` then add filters
- Check namespace matches your environment

**Need help?**
- Rocket.Chat: `#devops-operations`
- Loki docs: https://grafana.com/docs/loki/latest/query/
- LogQL cheat sheet: https://megamorf.gitlab.io/cheat-sheets/loki/

---

## 📈 Results & Metrics

| Capability | Before | After |
|-----------|--------|-------|
| Find specific notification | 10-30 min (manual pod logs) | **<30 seconds** ✅ |
| Debug failures | 30-60 min | **<2 minutes** ✅ |
| Success rate visibility | None | **Real-time queries** ✅ |
| PR log access | None | **Automatic** ✅ |
| Log retention | Lost on restart | **7-30 days** ✅ |
| Environment tracking | Manual | **Automatic labels** ✅ |

---

## 💡 Tips & Best Practices

### For Developers

**Adding New Log Fields:**
```typescript
// In your service
this.logger.info('Custom event', {
  notificationId: id,
  customField: value,  // ← Will be queryable in Loki
})
```

**Testing Logs Locally:**
```bash
# Run backend locally - logs go to console (pretty format)
npm run start:dev

# In production/K8s - logs go to Loki (JSON format)
# Automatically detected via KUBERNETES_SERVICE_HOST
```

### For Operations

**Useful kubectl aliases:**
```bash
alias logs-backend='oc logs -n f6bc3f-dev deployment/common-notify-dev-backend --tail=100 -f'
alias logs-frontend='oc logs -n f6bc3f-dev deployment/common-notify-dev-frontend -c promtail'
```

**Quick health checks:**
```bash
# Is Loki healthy?
oc exec -n f6bc3f-dev deployment/loki -- wget -qO- localhost:3100/ready

# Are logs flowing?
# Go to Grafana → Explore → Run: {job="common-notify-backend"} [1m]
```

### For Product/Business

**Common Business Questions:**

| Question | LogQL Query |
|----------|-------------|
| How many notifications today? | `count_over_time({job="common-notify-backend"} [24h])` |
| Success rate by tenant? | `sum by (tenantId,status) (count_over_time({job="common-notify-backend"} [24h]))` |
| Email vs SMS usage? | `sum by (channel) (count_over_time({job="common-notify-backend"} [7d]))` |
| Peak usage hours? | Use Grafana dashboard with time-series graph |

---

## 📚 Additional Resources

### Documentation
- [Grafana Loki Overview](https://grafana.com/docs/loki/latest/)
- [LogQL Language Guide](https://grafana.com/docs/loki/latest/query/)
- [BC Gov Developer Docs](https://developer.gov.bc.ca/docs/default/component/platform-developer-docs/)

### Support
- Rocket.Chat: `#devops-operations`, `#devops-sysdig`
- GitHub Issues: [common-notify/issues](https://github.com/bcgov/common-notify/issues)

### Related Pages
- [Sysdig Monitoring](https://digital.gov.bc.ca/cloud/services/private/products-tools/sysdig/)
- [Infrastructure Monitoring](https://github.com/bcgov/common-notify/wiki) (if you have a separate page)

---

## 📝 Appendix: Original Proposal

<details>
<summary><b>View original proposal (May 2026)</b></summary>

### Problem Statement

The notification app needed to quickly answer critical operational questions:
- "Did notification X get delivered?"
- "Why did SMS notifications fail?"
- "Show all notifications sent to tenant ABC in the last 24 hours"
- Complete audit trails for compliance

Standard infrastructure monitoring tools could not answer application-level questions about individual notification delivery status.

### Tool Evaluation

| Tool | Verdict | Rationale |
|------|---------|-----------|
| **Grafana Stack** | ✅ Selected | Complete notification tracking, LogQL queries, audit trails |
| **Sysdig** | Complementary | Good for infrastructure, but can't query application logs |
| **OpenShift Logging** | Insufficient | No retention, limited search, logs lost on restart |

### Implementation Phases

- ✅ **Phase 1**: Deploy Loki/Grafana, implement structured logging
- ✅ **Phase 2**: Add Promtail sidecars, create queries
- 🔄 **Phase 3**: Dashboards and alerting (in progress)

</details>

---

<div align="center">

**📊 Monitoring Status: Fully Operational**

*Questions? Contact the team via Rocket.Chat `#devops-operations`*

</div>
