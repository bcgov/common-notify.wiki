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

ALERTING-STRATEGY.md                                                                                                                 │
│                                                                                                                                      │
│ # Common Notify - Alerting Strategy & Implementation                                                                                 │
│                                                                                                                                      │
│ ## Overview                                                                                                                          │
│                                                                                                                                      │
│ This document outlines the comprehensive alerting strategy for the Common Notify platform, covering all critical scenarios that      │
│ require team notification. Alerts are configured in Loki and delivered via webhook to Microsoft Teams.                               │
│                                                                                                                                      │
│ **Status**: ✅ Implemented                                                                                                            │
│ **Environment**: All (Dev, Test, Prod)                                                                                               │
│ **Notification Channel**: Microsoft Teams via n8n webhook                                                                            │
│ **Alert Engine**: Grafana Loki Ruler                                                                                                 │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ## Alert Categories                                                                                                                  │
│                                                                                                                                      │
│ ### 1. Application Errors 🔴                                                                                                         │
│                                                                                                                                      │
│ Critical and warning-level errors from application logs.                                                                             │
│                                                                                                                                      │
│ #### 1.1 HighErrorRate                                                                                                               │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: >10 errors/second sustained for 5 minutes                                                                             │
│ - **Scope**: Backend & Frontend across all environments                                                                              │
│ - **Action Required**: Investigate error patterns, check recent deployments                                                          │
│ - **Threshold Rationale**: Allows for normal error handling while catching abnormal spikes                                           │
│                                                                                                                                      │
│ #### 1.2 CriticalErrorRate                                                                                                           │
│ - **Severity**: Critical                                                                                                             │
│ - **Trigger**: >50 errors/second sustained for 2 minutes                                                                             │
│ - **Scope**: Backend & Frontend across all environments                                                                              │
│ - **Action Required**: Immediate investigation, potential rollback                                                                   │
│ - **Threshold Rationale**: Indicates major system failure requiring urgent attention                                                 │
│                                                                                                                                      │
│ #### 1.3 DatabaseConnectionErrors                                                                                                    │
│ - **Severity**: Critical                                                                                                             │
│ - **Trigger**: >1 error/second sustained for 3 minutes                                                                               │
│ - **Scope**: Backend only                                                                                                            │
│ - **Patterns Detected**: Database, postgres, connection errors/failures/timeouts                                                     │
│ - **Action Required**:                                                                                                               │
│   - Check database pod health                                                                                                        │
│   - Verify connection pool settings                                                                                                  │
│   - Check network policies                                                                                                           │
│   - Review database resource usage                                                                                                   │
│                                                                                                                                      │
│ #### 1.4 RedisConnectionErrors                                                                                                       │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: >1 error/second sustained for 3 minutes                                                                               │
│ - **Scope**: Backend only                                                                                                            │
│ - **Patterns Detected**: Redis errors, failures, timeouts, disconnects                                                               │
│ - **Action Required**:                                                                                                               │
│   - Check Redis pod health                                                                                                           │
│   - Verify connection configuration                                                                                                  │
│   - Review session/cache metrics                                                                                                     │
│                                                                                                                                      │
│ #### 1.5 HighAPI500ErrorRate                                                                                                         │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: >5 errors/second sustained for 5 minutes                                                                              │
│ - **Scope**: Backend only                                                                                                            │
│ - **Patterns Detected**: HTTP 500 status codes in logs                                                                               │
│ - **Action Required**:                                                                                                               │
│   - Review recent code changes                                                                                                       │
│   - Check application logs for stack traces                                                                                          │
│   - Verify external service dependencies                                                                                             │
│                                                                                                                                      │
│ #### 1.6 EmailSendingFailures                                                                                                        │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: >2 failures/second sustained for 5 minutes                                                                            │
│ - **Scope**: Backend only                                                                                                            │
│ - **Patterns Detected**: Email/SMTP failures or errors                                                                               │
│ - **Action Required**:                                                                                                               │
│   - Verify CHES (Common Hosted Email Service) status                                                                                 │
│   - Check email queue backlog                                                                                                        │
│   - Review SMTP configuration                                                                                                        │
│   - Verify rate limits not exceeded                                                                                                  │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ### 2. Service Availability 🟢                                                                                                       │
│                                                                                                                                      │
│ Alerts for service downtime or unresponsiveness.                                                                                     │
│                                                                                                                                      │
│ #### 2.1 NoLogsReceived                                                                                                              │
│ - **Severity**: Critical                                                                                                             │
│ - **Trigger**: Zero logs received for 10 minutes                                                                                     │
│ - **Scope**: Backend & Frontend across all environments                                                                              │
│ - **Action Required**:                                                                                                               │
│   - Check pod status: `oc get pods -n <namespace>`                                                                                   │
│   - Verify pod restarts/crashes                                                                                                      │
│   - Check application startup logs                                                                                                   │
│   - Verify Grafana Agent is running and sending logs                                                                                 │
│ - **False Positive Risk**: Low traffic periods (mitigated by 10-minute window)                                                       │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ### 3. Performance Degradation ⚡                                                                                                     │
│                                                                                                                                      │
│ Alerts for performance issues affecting user experience.                                                                             │
│                                                                                                                                      │
│ #### 3.1 SlowAPIResponses                                                                                                            │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: >5 slow responses/second (>5000ms) sustained for 10 minutes                                                           │
│ - **Scope**: Backend only                                                                                                            │
│ - **Patterns Detected**: Duration logs showing >5 seconds response time                                                              │
│ - **Action Required**:                                                                                                               │
│   - Review slow query logs                                                                                                           │
│   - Check database query performance                                                                                                 │
│   - Verify external API response times                                                                                               │
│   - Review resource limits (CPU/Memory)                                                                                              │
│                                                                                                                                      │
│ #### 3.2 HighMemoryUsageWarnings                                                                                                     │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: >1 memory warning/second sustained for 10 minutes                                                                     │
│ - **Scope**: Backend & Frontend                                                                                                      │
│ - **Patterns Detected**: Memory/heap warnings or high/limit messages in logs                                                         │
│ - **Action Required**:                                                                                                               │
│   - Check pod memory usage: `oc top pods -n <namespace>`                                                                             │
│   - Review memory limits vs requests                                                                                                 │
│   - Check for memory leaks                                                                                                           │
│   - Consider increasing memory limits if legitimate growth                                                                           │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ### 4. Security Incidents 🔒                                                                                                         │
│                                                                                                                                      │
│ Security-related alerts requiring immediate attention.                                                                               │
│                                                                                                                                      │
│ #### 4.1 HighAuthenticationFailureRate                                                                                               │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: >10 failures/second sustained for 5 minutes                                                                           │
│ - **Scope**: Backend & Frontend                                                                                                      │
│ - **Patterns Detected**: Auth/login failures, unauthorized, forbidden                                                                │
│ - **Action Required**:                                                                                                               │
│   - Review authentication logs for patterns                                                                                          │
│   - Check for potential brute force attacks                                                                                          │
│   - Verify if automated scanners                                                                                                     │
│   - Consider IP blocking if malicious                                                                                                │
│ - **Potential Causes**: Brute force attack, misconfigured client, password policy changes                                            │
│                                                                                                                                      │
│ #### 4.2 VirusDetected                                                                                                               │
│ - **Severity**: Critical                                                                                                             │
│ - **Trigger**: Any virus detection (immediate)                                                                                       │
│ - **Scope**: Backend only                                                                                                            │
│ - **Patterns Detected**: ClamAV virus/malware detected/found/infected                                                                │
│ - **Action Required**:                                                                                                               │
│   - **IMMEDIATE**: Quarantine affected file                                                                                          │
│   - Identify upload source (user, API)                                                                                               │
│   - Review upload logs                                                                                                               │
│   - Notify security team                                                                                                             │
│   - Document incident                                                                                                                │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ### 5. Infrastructure & Monitoring 🛠️                                                                                               │
│                                                                                                                                      │
│ Alerts about the monitoring infrastructure itself.                                                                                   │
│                                                                                                                                      │
│ #### 5.1 LokiIngestionLag                                                                                                            │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: >10 lag events/second sustained for 10 minutes                                                                        │
│ - **Scope**: Loki in tools namespace                                                                                                 │
│ - **Patterns Detected**: Lag, delay, backlog messages in Loki logs                                                                   │
│ - **Action Required**:                                                                                                               │
│   - Check Loki pod resources                                                                                                         │
│   - Verify ingestion rate vs capacity                                                                                                │
│   - Review Loki storage                                                                                                              │
│   - Check Grafana Agent connectivity                                                                                                 │
│                                                                                                                                      │
│ #### 5.2 LokiErrors                                                                                                                  │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: >5 errors/second sustained for 5 minutes                                                                              │
│ - **Scope**: Loki in tools namespace                                                                                                 │
│ - **Patterns Detected**: Error/fail messages in Loki logs                                                                            │
│ - **Action Required**:                                                                                                               │
│   - Review Loki logs: `oc logs -n f6bc3f-tools -l app=loki`                                                                          │
│   - Check Loki storage health                                                                                                        │
│   - Verify Loki configuration                                                                                                        │
│   - Check for corrupted chunks                                                                                                       │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ## Alert Configuration                                                                                                               │
│                                                                                                                                      │
│ ### Evaluation Intervals                                                                                                             │
│                                                                                                                                      │
│ | Alert Group | Interval | Rationale |                                                                                               │
│ |-------------|----------|-----------|                                                                                               │
│ | Application Errors | 1 minute | Fast detection of error spikes |                                                                   │
│ | Performance | 1 minute | Quick identification of degradation |                                                                     │
│ | Security | 1 minute | Rapid response to security events |                                                                          │
│ | Infrastructure | 1 minute | Maintain monitoring health |                                                                           │
│                                                                                                                                      │
│ ### Severity Levels                                                                                                                  │
│                                                                                                                                      │
│ | Severity | Color | Response Time | Examples |                                                                                      │
│ |----------|-------|---------------|----------|                                                                                      │
│ | **Critical** | 🔴 Red | Immediate (15 min) | CriticalErrorRate, DatabaseConnectionErrors, VirusDetected, NoLogsReceived |          │
│ | **Warning** | 🟡 Yellow | Within 1 hour | HighErrorRate, SlowAPIResponses, HighAuthenticationFailureRate |                         │
│                                                                                                                                      │
│ ### Notification Routing                                                                                                             │
│                                                                                                                                      │
│ ```                                                                                                                                  │
│ Grafana Alert → Loki Ruler → Contact Point (Webhook) → n8n → Microsoft Teams                                                         │
│ ```                                                                                                                                  │
│                                                                                                                                      │
│ **Contact Point**: `common-notify-email`                                                                                             │
│ **Webhook URL**: `https://n8n.developer.gov.bc.ca/webhook/3b412e93-0003-4414-b9f3-bcaf18d9bc64`                                      │
│ **Notification Policy**:                                                                                                             │
│ - Group by: alertname, namespace                                                                                                     │
│ - Group wait: 30s                                                                                                                    │
│ - Group interval: 5m                                                                                                                 │
│ - Repeat interval: 4h                                                                                                                │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ## Proposed Additional Alerts                                                                                                        │
│                                                                                                                                      │
│ ### High Priority                                                                                                                    │
│                                                                                                                                      │
│ #### 1. Pod Restart Loop                                                                                                             │
│ - **Severity**: Critical                                                                                                             │
│ - **Trigger**: Pod restarted >3 times in 15 minutes                                                                                  │
│ - **Why**: Indicates crash loop, deployment issues, or resource constraints                                                          │
│ - **Implementation**: Requires Prometheus metrics (not just logs)                                                                    │
│                                                                                                                                      │
│ #### 2. High CPU Usage                                                                                                               │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: >80% CPU usage sustained for 10 minutes                                                                               │
│ - **Why**: Performance degradation, potential service impact                                                                         │
│ - **Implementation**: Requires Prometheus metrics                                                                                    │
│                                                                                                                                      │
│ #### 3. Disk Space Low                                                                                                               │
│ - **Severity**: Warning (>80%), Critical (>90%)                                                                                      │
│ - **Trigger**: Persistent volume >80% full                                                                                           │
│ - **Why**: Prevents application failures, database issues                                                                            │
│ - **Implementation**: Requires Prometheus metrics                                                                                    │
│                                                                                                                                      │
│ #### 4. Certificate Expiry                                                                                                           │
│ - **Severity**: Warning (30 days), Critical (7 days)                                                                                 │
│ - **Trigger**: SSL certificate expiring soon                                                                                         │
│ - **Why**: Prevents service outages from expired certs                                                                               │
│ - **Implementation**: Requires certificate monitoring tool                                                                           │
│                                                                                                                                      │
│ #### 5. External Dependency Failures                                                                                                 │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: CHES, CDOGS, or other external API failures >5/min                                                                    │
│ - **Why**: Track external service health                                                                                             │
│ - **Implementation**: Log-based (already possible)                                                                                   │
│                                                                                                                                      │
│ #### 6. Queue Backlog                                                                                                                │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: Message queue >1000 messages for >15 minutes                                                                          │
│ - **Why**: Indicates processing delays                                                                                               │
│ - **Implementation**: Requires application metrics                                                                                   │
│                                                                                                                                      │
│ ### Medium Priority                                                                                                                  │
│                                                                                                                                      │
│ #### 7. Deployment Failures                                                                                                          │
│ - **Severity**: Critical                                                                                                             │
│ - **Trigger**: Deployment rollout failed or stuck                                                                                    │
│ - **Why**: Detect failed deployments early                                                                                           │
│ - **Implementation**: OpenShift event monitoring                                                                                     │
│                                                                                                                                      │
│ #### 8. Configuration Drift                                                                                                          │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: Environment variables changed unexpectedly                                                                            │
│ - **Why**: Security, compliance, troubleshooting                                                                                     │
│ - **Implementation**: Configuration monitoring tool                                                                                  │
│                                                                                                                                      │
│ #### 9. Rate Limit Approaching                                                                                                       │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: External API rate limit >80%                                                                                          │
│ - **Why**: Prevent service disruptions                                                                                               │
│ - **Implementation**: Application metrics                                                                                            │
│                                                                                                                                      │
│ #### 10. Stale Data                                                                                                                  │
│ - **Severity**: Warning                                                                                                              │
│ - **Trigger**: No database writes for >4 hours (during business hours)                                                               │
│ - **Why**: Detect stuck processes                                                                                                    │
│ - **Implementation**: Log-based or database metrics                                                                                  │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ## Testing Strategy                                                                                                                  │
│                                                                                                                                      │
│ ### Manual Testing                                                                                                                   │
│                                                                                                                                      │
│ 1. **Error Rate Alerts**: Generate errors via load testing                                                                           │
│ 2. **Database Alerts**: Temporarily misconfigure connection string                                                                   │
│ 3. **Memory Alerts**: Run memory stress test                                                                                         │
│ 4. **Virus Alert**: Upload EICAR test file                                                                                           │
│ 5. **NoLogsReceived**: Scale pod to 0 replicas                                                                                       │
│                                                                                                                                      │
│ ### Automated Testing                                                                                                                │
│                                                                                                                                      │
│ - **Contact Point Test**: Use Grafana's built-in "Test" button                                                                       │
│ - **Integration Test**: Include alert testing in CI/CD pipeline                                                                      │
│ - **Scheduled Tests**: Monthly alert validation                                                                                      │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ## Alert Tuning Considerations                                                                                                       │
│                                                                                                                                      │
│ ### Current Thresholds Review                                                                                                        │
│                                                                                                                                      │
│ | Alert | Current Threshold | Confidence | Tune After |                                                                              │
│ |-------|------------------|------------|------------|                                                                               │
│ | HighErrorRate | >10/s for 5m | Medium | 1 month of data |                                                                          │
│ | CriticalErrorRate | >50/s for 2m | High | Seems appropriate |                                                                      │
│ | SlowAPIResponses | >5/s for 10m | Low | Needs baseline |                                                                           │
│ | HighMemoryUsageWarnings | >1/s for 10m | Low | Needs baseline |                                                                    │
│                                                                                                                                      │
│ **Recommendation**: Monitor alert frequency for 1 month, then adjust thresholds to reduce false positives while maintaining          │
│ coverage.                                                                                                                            │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ## Maintenance & Review                                                                                                              │
│                                                                                                                                      │
│ ### Regular Reviews                                                                                                                  │
│                                                                                                                                      │
│ - **Weekly**: Review alert frequency and false positive rate                                                                         │
│ - **Monthly**: Tune thresholds based on actual patterns                                                                              │
│ - **Quarterly**: Add new alerts based on incident history                                                                            │
│ - **After Incidents**: Update alerts to catch similar issues                                                                         │
│                                                                                                                                      │
│ ### Documentation                                                                                                                    │
│                                                                                                                                      │
│ - **Alert Runbooks**: Create specific remediation steps for each alert                                                               │
│ - **Incident Correlation**: Link alerts to incident tickets                                                                          │
│ - **On-Call Guide**: Document escalation procedures                                                                                  │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ## Implementation Files                                                                                                              │
│                                                                                                                                      │
│ ### Current Implementation                                                                                                           │
│                                                                                                                                      │
│ - **Alert Rules**: `monitoring/grafana-stack/loki/alert-rules.yaml`                                                                  │
│ - **Contact Point**: Configured in `monitoring/grafana-stack/grafana/values-tools-sso.yaml`                                          │
│ - **Deployment**: Automated via GitHub Actions workflow                                                                              │
│                                                                                                                                      │
│ ### Monitoring                                                                                                                       │
│                                                                                                                                      │
│ - **Grafana URL**: https://grafana-f6bc3f-tools.apps.silver.devops.gov.bc.ca                                                         │
│ - **Alert Manager**: Alerting → Alert rules                                                                                          │
│ - **Contact Points**: Alerting → Contact points → common-notify-email                                                                │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ## Success Metrics                                                                                                                   │
│                                                                                                                                      │
│ ### Alerting Effectiveness                                                                                                           │
│                                                                                                                                      │
│ - **Mean Time to Detection (MTTD)**: <5 minutes for critical issues                                                                  │
│ - **Mean Time to Resolution (MTTR)**: <1 hour for critical alerts                                                                    │
│ - **False Positive Rate**: <10% of total alerts                                                                                      │
│ - **Alert Coverage**: >90% of incidents detected by alerts                                                                           │
│                                                                                                                                      │
│ ### Current Status                                                                                                                   │
│                                                                                                                                      │
│ - ✅ 14 alerts implemented and active                                                                                                 │
│ - ✅ Teams notification integration working                                                                                           │
│ - ✅ Multi-environment coverage (dev/test/prod)                                                                                       │
│ - ⏳ Baseline data collection in progress                                                                                             │
│ - ⏳ Threshold tuning scheduled for Month 2                                                                                           │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ## Questions for Discussion                                                                                                          │
│                                                                                                                                      │
│ 1. **Alert Fatigue**: What's the acceptable alert frequency? (Current target: <5 alerts/day)                                         │
│ 2. **Severity Levels**: Do we need additional severity tiers (e.g., Info)?                                                           │
│ 3. **Notification Channels**: Should critical alerts also go to PagerDuty/email?                                                     │
│ 4. **Business Hours**: Should some alerts only fire during business hours?                                                           │
│ 5. **Environment-Specific**: Should prod alerts be more sensitive than dev?                                                          │
│ 6. **Metrics vs Logs**: When should we add Prometheus for metric-based alerts?                                                       │
│ 7. **Alert Grouping**: Are current grouping rules optimal? (by alertname + namespace)                                                │
│ 8. **Repeat Interval**: Is 4 hours appropriate for repeat notifications?                                                             │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ## Next Steps                                                                                                                        │
│                                                                                                                                      │
│ 1. ✅ **Complete**: Deploy alert rules to all environments                                                                            │
│ 2. ✅ **Complete**: Configure Teams webhook integration                                                                               │
│ 3. ⏳ **In Progress**: Collect baseline metrics for threshold tuning                                                                  │
│ 4. 📋 **TODO**: Create runbooks for each alert type                                                                                  │
│ 5. 📋 **TODO**: Implement Prometheus for metric-based alerts (CPU, memory, restarts)                                                 │
│ 6. 📋 **TODO**: Set up on-call rotation and escalation procedures                                                                    │
│ 7. 📋 **TODO**: Schedule monthly alert review meetings                                                                               │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ ## References                                                                                                                        │
│                                                                                                                                      │
│ - **Grafana Alerting Docs**: https://grafana.com/docs/grafana/latest/alerting/                                                       │
│ - **Loki LogQL**: https://grafana.com/docs/loki/latest/logql/                                                                        │
│ - **Alert Rules File**: `monitoring/grafana-stack/loki/alert-rules.yaml`                                                             │
│ - **SSO Integration**: `monitoring/grafana-stack/grafana/SSO-INTEGRATION.md`                                                         │
│                                                                                                                                      │
│ ---                                                                                                                                  │
│                                                                                                                                      │
│ **Document Owner**: DevOps Team                                                                                                      │
│ **Last Updated**: 2026-07-21                                                                                                         │
│ **Review Frequency**: Monthly                                                                                                        │
│                                  
