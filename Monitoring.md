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
# Alerting Section for Monitoring Wiki

**Add this section after "Common Tasks" or "Architecture & Technical Details" in the existing wiki**

---

## 🔔 Alerting & Notifications

### Overview

Automated alerts monitor application health and notify the team via Microsoft Teams when issues are detected. All alerts are configured in Loki and evaluate log patterns in real-time.

**Alert Delivery**: Grafana → Loki Ruler → Webhook → n8n → Microsoft Teams

**Current Status**: ✅ 14 alerts active across all environments (Dev, Test, Prod)

---

### Alert Categories

#### 🔴 Application Errors

| Alert | Severity | Threshold | For | What It Detects |
|-------|----------|-----------|-----|-----------------|
| **HighErrorRate** | Warning | >10 errors/sec | 5 min | High rate of errors/exceptions in backend or frontend |
| **CriticalErrorRate** | Critical | >50 errors/sec | 2 min | Extremely high error rate - major system failure |
| **DatabaseConnectionErrors** | Critical | >1 error/sec | 3 min | PostgreSQL connection failures or timeouts |
| **RedisConnectionErrors** | Warning | >1 error/sec | 3 min | Redis connection issues affecting cache/sessions |
| **HighAPI500ErrorRate** | Warning | >5 errors/sec | 5 min | High rate of HTTP 500 internal server errors |
| **EmailSendingFailures** | Warning | >2 failures/sec | 5 min | CHES email delivery failures |

**Scope**: Backend & Frontend across all namespaces

**Example Log Patterns Detected**:
- `ERROR`, `EXCEPTION`, `FATAL` keywords
- Database connection timeouts
- Redis disconnects
- HTTP 500 status codes
- SMTP/Email failures

---

#### 🟢 Service Availability

| Alert | Severity | Threshold | For | What It Detects |
|-------|----------|-----------|-----|-----------------|
| **NoLogsReceived** | Critical | 0 logs | 10 min | No logs from backend or frontend - service may be down |

**Scope**: Backend & Frontend

**Action**: Check pod status, verify Grafana Agent is running, review startup logs

---

#### ⚡ Performance

| Alert | Severity | Threshold | For | What It Detects |
|-------|----------|-----------|-----|-----------------|
| **SlowAPIResponses** | Warning | >5 slow requests/sec (>5s) | 10 min | High rate of slow API responses |
| **HighMemoryUsageWarnings** | Warning | >1 warning/sec | 10 min | Application reporting memory warnings |

**Scope**: Backend (performance), Backend & Frontend (memory)

**Action**: Check resource usage, review slow queries, verify external API health

---

#### 🔒 Security

| Alert | Severity | Threshold | For | What It Detects |
|-------|----------|-----------|-----|-----------------|
| **HighAuthenticationFailureRate** | Warning | >10 failures/sec | 5 min | Potential brute force attack or auth issues |
| **VirusDetected** | Critical | >0 detections | 1 min | ClamAV detected virus in uploaded file |

**Scope**: Backend & Frontend (auth), Backend only (virus)

**Action**: Review auth logs for patterns, quarantine infected files immediately

---

#### 🛠️ Infrastructure

| Alert | Severity | Threshold | For | What It Detects |
|-------|----------|-----------|-----|-----------------|
| **LokiIngestionLag** | Warning | >10 lag events/sec | 10 min | Loki struggling to ingest logs - delays expected |
| **LokiErrors** | Warning | >5 errors/sec | 5 min | Loki experiencing errors - log aggregation impacted |

**Scope**: Loki in f6bc3f-tools namespace

**Action**: Check Loki pod resources, verify storage health

---

### Alert Notification Format

Teams messages include:

```
🔴 FIRING ALERTS (1)
---
Alert: HighErrorRate
Severity: warning
Namespace: f6bc3f-prod
Service: backend

Summary: High error rate detected in f6bc3f-prod/backend
Description: Error rate is 15.3 errors/sec in f6bc3f-prod/backend over the last 5 minutes

Status: Firing for 5m 23s
[View in Grafana](https://grafana-f6bc3f-tools.apps.silver.devops.gov.bc.ca/...)
```

**Resolved alerts** also send notifications with ✅ indicator.

---

### Testing Alerts

#### Option 1: Grafana Contact Point Test
1. Login to [Grafana](https://grafana-f6bc3f-tools.apps.silver.devops.gov.bc.ca)
2. Navigate to **Alerting → Contact points**
3. Find **common-notify-email**
4. Click **Test**
5. Check Teams channel for test message

#### Option 2: Trigger Real Alert (Dev Only)

**Generate errors** to trigger HighErrorRate:
```bash
# Get backend pod
oc get pods -n f6bc3f-dev -l app=backend

# Generate 100 error logs
oc exec -n f6bc3f-dev <pod-name> -- sh -c \
  "for i in {1..100}; do echo 'ERROR: Test alert' >&2; sleep 0.1; done"
```

**Simulate service down** to trigger NoLogsReceived:
```bash
# Scale backend to 0 (wait 10 minutes for alert)
oc scale deployment backend -n f6bc3f-dev --replicas=0

# Restore after testing
oc scale deployment backend -n f6bc3f-dev --replicas=2
```

---

### Alert Configuration

**Configuration File**: `monitoring/grafana-stack/loki/alert-rules.yaml`

**Deployment**: Automated via GitHub Actions on push to main

**Alert Groups**:
- `common-notify-errors` - Application errors (1m interval)
- `common-notify-performance` - Performance issues (1m interval)
- `common-notify-security` - Security events (1m interval)
- `loki-operational` - Monitoring infrastructure (1m interval)

**Notification Policy**:
- **Group by**: alertname, namespace
- **Group wait**: 30s (wait for more alerts before sending)
- **Group interval**: 5m (batch updates for same alert)
- **Repeat interval**: 4h (re-send if still firing)

---

### Proposed Future Alerts

**High Priority** (Requires Prometheus metrics):
- **Pod Restart Loop**: >3 restarts in 15 minutes
- **High CPU Usage**: >80% CPU for 10 minutes
- **Disk Space Low**: >80% (warning), >90% (critical)
- **Certificate Expiry**: 30 days (warning), 7 days (critical)

**Medium Priority**:
- **Queue Backlog**: >1000 messages for 15 minutes
- **Deployment Failures**: Rollout stuck or failed
- **Rate Limit Approaching**: >80% of external API limits

**Discussion Topics**:
- Should prod alerts be more sensitive than dev?
- Do we need PagerDuty integration for critical alerts?
- Should some alerts only fire during business hours?
- What's the acceptable false positive rate?

---

### Troubleshooting Alerts

#### Alert Not Firing When Expected

1. **Check alert rules are deployed**:
   ```bash
   oc get configmap loki-alert-rules -n f6bc3f-tools -o yaml
   ```

2. **Verify logs match pattern**:
   - Go to Grafana Explore
   - Run the alert query manually
   - Check if it returns results above threshold

3. **Check Loki Ruler status**:
   ```bash
   oc logs -n f6bc3f-tools -l app=loki | grep -i ruler
   ```

#### Alert Firing Too Often (False Positives)

1. Review threshold in `alert-rules.yaml`
2. Increase `for:` duration to reduce noise
3. Adjust regex patterns to be more specific
4. Consider environment-specific thresholds

#### Teams Notification Not Received

1. **Test webhook directly**:
   ```bash
   curl -X POST https://n8n.developer.gov.bc.ca/webhook/3b412e93-0003-4414-b9f3-bcaf18d9bc64 \
     -H "Content-Type: application/json" \
     -d '{"test": "message"}'
   ```

2. **Check Grafana contact point**:
   - Alerting → Contact points → common-notify-email
   - Verify webhook URL is correct
   - Use "Test" button

3. **Check n8n workflow**: Verify workflow is active and processing webhooks

---

### Viewing Active Alerts

**In Grafana**:
1. Login to [Grafana](https://grafana-f6bc3f-tools.apps.silver.devops.gov.bc.ca)
2. Navigate to **Alerting → Alert rules**
3. View firing alerts in **Alerting → Silences**

**In Teams**:
- All alerts posted to Common Notify alerts channel
- Firing alerts: 🔴
- Resolved alerts: ✅

---

### Alert Response Procedures

#### Critical Alerts (Immediate Response)

**CriticalErrorRate, DatabaseConnectionErrors, VirusDetected, NoLogsReceived**

1. ✅ **Acknowledge**: Respond in Teams that you're investigating
2. 🔍 **Assess**: Check Grafana for scope (which namespace/service)
3. 📊 **Investigate**: Review logs in Grafana Explore
4. 🛠️ **Remediate**: Apply fix (restart pod, rollback, scale up, etc.)
5. ✅ **Verify**: Confirm alert resolves
6. 📝 **Document**: Create incident ticket if needed

#### Warning Alerts (1 Hour Response)

**HighErrorRate, SlowAPIResponses, HighAuthenticationFailureRate, etc.**

1. ✅ **Acknowledge**: Note in Teams
2. 🔍 **Monitor**: Check if it resolves on its own
3. 📊 **Investigate**: If persists >15 minutes
4. 🛠️ **Remediate**: Apply fix if root cause identified
5. 📝 **Document**: Update runbook with findings

---

### Alert Metrics

**Target Performance**:
- Mean Time to Detection (MTTD): <5 minutes
- Mean Time to Resolution (MTTR): <1 hour for critical
- False Positive Rate: <10%
- Alert Coverage: >90% of incidents detected

**Current Status** (as of July 2026):
- ✅ 14 alerts implemented
- ✅ Teams integration active
- ✅ Multi-environment coverage
- ⏳ Baseline collection in progress (Month 1)
- ⏳ Threshold tuning scheduled (Month 2)

---

### Resources

- **Alert Rules File**: [`monitoring/grafana-stack/loki/alert-rules.yaml`](https://github.com/bcgov/common-notify/blob/main/monitoring/grafana-stack/loki/alert-rules.yaml)
- **Grafana Alerting Docs**: https://grafana.com/docs/grafana/latest/alerting/
- **Loki LogQL**: https://grafana.com/docs/loki/latest/logql/
- **n8n Workflow**: Contact DevOps team for access

---

**Last Updated**: July 2026 | **Owner**: DevOps Team | **Review**: Monthly
