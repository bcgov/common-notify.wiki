# Database Backup and Recovery Strategy (CCP-4185)

**Technical Spike Documentation**
**Created**: August 4, 2026
**Status**: Draft for Review

## Executive Summary

This document outlines the database backup and disaster recovery strategy for the Common Notify application's production PostgreSQL database. The solution leverages **Crunchy PostgreSQL Operator** with **pgBackRest** for automated backups, point-in-time recovery (PITR), and disaster recovery capabilities.

---

## Table of Contents

1. [Current Backup Solution](#current-backup-solution)
2. [Backup Types and Strategies](#backup-types-and-strategies)
3. [Backup Frequency Recommendations](#backup-frequency-recommendations)
4. [Point-in-Time Recovery (PITR)](#point-in-time-recovery-pitr)
5. [Storage Options](#storage-options)
6. [Recovery Testing Procedures](#recovery-testing-procedures)
7. [Production Recommendations](#production-recommendations)
8. [References](#references)

---

## Current Backup Solution

### Technology Stack

- **Database**: PostgreSQL 18 with PostGIS 3.6
- **Operator**: Crunchy PostgreSQL Operator (v5.x)
- **Backup Tool**: pgBackRest (integrated)
- **Platform**: OpenShift/Kubernetes (BC Gov Silver/Gold clusters)

### Current Configuration

Based on `charts/crunchy/values.yml`:

```yaml
pgBackRest:
  enabled: true
  backupPath: /backups/test/cluster/version
  clusterCounter: 1
  retentionFullType: count

  # PVC-based backups (enabled)
  pvc:
    retention: 1                                    # 1 day retention
    retentionFullType: count
    fullBackupSchedule: 0 8 * * *                   # Daily at 8 AM
    incrementalBackupSchedule: 0 0-7,9-23 * * *     # Hourly (except 8 AM)
    volume:
      accessModes: 'ReadWriteOnce'
      storage: 5Gi
      storageClassName: netapp-file-backup

  # S3-based backups (disabled by default)
  s3:
    enabled: false
    retention: 7                                     # 7 days retention when enabled
```

**Analysis**:
- ✅ Automated daily full backups
- ✅ Hourly incremental backups for granular recovery
- ⚠️ Only 1 day retention on PVC (insufficient for production)
- ⚠️ S3 backups disabled (no off-site backup protection)

---

## Backup Types and Strategies

### 1. Full Backups

**What**: Complete copy of the entire database cluster
**When**: Daily at off-peak hours
**Storage**: Consumes more space but enables faster recovery
**Retention**: Recommended 21-30 days for production

### 2. Incremental Backups

**What**: Only data changed since the *last backup* (any type)
**When**: Every hour during business hours
**Storage**: Minimal space usage
**Retention**: Automatically managed based on full backup retention

### 3. Differential Backups

**What**: Data changed since the *last full backup*
**When**: Optional - alternative to incremental
**Storage**: Medium space usage
**Use Case**: Faster recovery than incremental chains

### pgBackRest Advantage

pgBackRest provides:
- **Parallel backup/restore**: Faster operations using multiple processes
- **Compression**: Reduces storage requirements
- **Encryption**: AES-256-CBC for data at rest
- **Verification**: Built-in backup integrity checks
- **WAL archiving**: Continuous archiving for PITR capability

---

## Backup Frequency Recommendations

### Production Requirements

| Environment | Full Backup | Incremental Backup | Retention (PVC) | Retention (S3) | RPO* | RTO** |
|-------------|-------------|-------------------|----------------|----------------|------|-------|
| **DEV** | Daily (8 AM) | Hourly | 1 day | N/A | 1 hour | 1 hour |
| **TEST** | Daily (8 AM) | Hourly | 7 days | 7 days | 1 hour | 1 hour |
| **PROD** | Daily (2 AM) | Every 15 min | 7 days | 30 days | 15 min | 2 hours |

\* RPO (Recovery Point Objective): Maximum acceptable data loss
\*\* RTO (Recovery Time Objective): Maximum acceptable downtime

### Recommended Schedule for Production

```yaml
pgBackRest:
  pvc:
    # Full backup daily at 2 AM (low traffic period)
    fullBackupSchedule: "0 2 * * *"

    # Incremental backup every 15 minutes during business hours
    # Every hour during off-hours
    incrementalBackupSchedule: "*/15 8-17 * * 1-5,0 0-7,18-23 * * *"

    # Keep 7 days on fast PVC storage
    retention: 7
    retentionFullType: count

  s3:
    enabled: true  # CRITICAL for production

    # Full backup to S3 daily at 3 AM (after PVC backup completes)
    fullBackupSchedule: "0 3 * * *"

    # Differential backup to S3 every 6 hours
    incrementalBackupSchedule: "0 */6 * * *"

    # Keep 30 days in object storage for compliance/disaster recovery
    retention: 30
    retentionFullType: time  # Time-based for compliance
```

### Rationale

**15-minute incremental backups** during business hours:
- Minimizes data loss to maximum 15 minutes
- Acceptable trade-off between storage and RPO
- Hourly backups overnight to reduce storage overhead

**Dual storage strategy**:
- **PVC (7 days)**: Fast local recovery for recent failures
- **S3 (30 days)**: Off-site protection for disaster recovery, compliance, ransomware protection

**Time-based S3 retention**:
- Regulatory compliance (data retention requirements)
- Protection against delayed discovery of data corruption
- Monthly reports and audits often require 30+ day history

---

## Point-in-Time Recovery (PITR)

### Overview

PITR allows you to restore the database to **any specific timestamp** within the retention window, not just to the time of a backup.

### How PITR Works

1. **Full backup** provides base data snapshot
2. **WAL (Write-Ahead Log) archiving** records every database change
3. **pgBackRest replays WAL** from backup time up to target timestamp

### PITR Capabilities

✅ **Recovery to specific timestamp**: `2026-08-04 14:30:00-07`
✅ **Recovery to transaction ID**: Precise point in database history
✅ **Recovery to specific backup**: Named backup as recovery base
✅ **Immediate promotion**: Database ready after recovery

### Prerequisites for PITR

1. ✅ pgBackRest enabled (`pgBackRest.enabled: true`)
2. ✅ Full backup exists *before* target timestamp
3. ✅ WAL archiving active (automatic with Crunchy Operator)
4. ✅ Continuous WAL archives from backup to target time
5. ⚠️ Adequate storage for WAL archives

### In-Place PITR Configuration

Edit the PostgresCluster manifest to trigger in-place PITR:

```yaml
spec:
  dataSource:
    postgresCluster:
      clusterName: common-notify-prod
      repoName: repo1  # or repo2 if using S3
      options:
        - --type=time
        - --target="2026-08-04 14:30:00-07"
        - --target-action=promote
```

Apply the change:
```bash
kubectl apply -f postgres-cluster.yaml -n <namespace>
```

### Clone to New Cluster (Recommended for Testing)

Create a new cluster from a PITR point without affecting production:

```yaml
spec:
  dataSource:
    postgresCluster:
      clusterName: common-notify-prod
      repoName: repo1
      options:
        - --type=time
        - --target="2026-08-04 14:30:00-07"
        - --target-action=promote
```

### PITR Limitations

⚠️ **Cannot recover data after target timestamp** - This is by design
⚠️ **Requires database restart** - Causes downtime (plan accordingly)
⚠️ **WAL retention = PITR window** - Can only recover within WAL retention period
⚠️ **Test before production** - Always verify PITR in lower environments first

---

## Storage Options

### Option 1: Kubernetes PVC (Current - Enabled)

**Pros**:
- ✅ Fast local access for quick recovery
- ✅ Integrated with cluster storage (NetApp)
- ✅ Automatic provisioning via Crunchy Operator
- ✅ Low latency for backup operations

**Cons**:
- ❌ Same infrastructure as database (single point of failure)
- ❌ Limited by cluster storage capacity
- ❌ No protection against cluster-level disasters
- ❌ Higher cost for long-term retention

**Best For**: Hot backups, quick restores (< 7 days)

**Configuration**:
```yaml
pgBackRest:
  pvc:
    volume:
      storage: 5Gi  # Increase to 20Gi for PROD
      storageClassName: netapp-file-backup
      accessModes: 'ReadWriteOnce'
```

### Option 2: S3-Compatible Object Storage (Recommended for PROD)

**Pros**:
- ✅ Off-site storage (disaster recovery)
- ✅ Cost-effective for long retention periods
- ✅ Highly durable (11 9's with S3)
- ✅ Unlimited scalability
- ✅ Ransomware protection (air-gapped)

**Cons**:
- ❌ Slower recovery compared to PVC
- ❌ Requires external credentials management
- ❌ Network egress costs

**Best For**: Long-term retention (30+ days), DR scenarios

**Configuration**:
```yaml
pgBackRest:
  s3:
    enabled: true
    bucket: notify-prod-backups
    endpoint: https://commonservices.objectstore.gov.bc.ca
    region: ca-central-1
    # Credentials from existing secret
    existingSecret: objectstorage-secrets
```

### Option 3: Dual Storage (Recommended Production Strategy)

Combine both approaches for optimal protection:

```yaml
pgBackRest:
  # Fast local recovery (7 days)
  pvc:
    retention: 7
    fullBackupSchedule: "0 2 * * *"
    incrementalBackupSchedule: "*/15 * * * *"

  # Long-term disaster recovery (30 days)
  s3:
    enabled: true
    retention: 30
    retentionFullType: time
    fullBackupSchedule: "0 3 * * *"
    incrementalBackupSchedule: "0 */6 * * *"
```

**Result**: Best of both worlds - fast recent recovery + long-term protection

---

## Recovery Testing Procedures

### Why Test Backups?

> "Backups that aren't tested are just hopes and dreams" — Unknown DBA

**Critical Reasons**:
- Verify backup integrity before a real disaster
- Train team on recovery procedures
- Validate RTO/RPO targets
- Discover issues early (missing WAL, corrupted data)
- Compliance requirements

### Test 1: Full Restore Test (Quarterly)

**Objective**: Verify complete database recovery from backup

**Steps**:

1. **Create test namespace**:
   ```bash
   oc new-project f6bc3f-test-recovery
   ```

2. **Clone from latest backup**:
   ```yaml
   # recovery-test-cluster.yaml
   apiVersion: postgres-operator.crunchydata.com/v1beta1
   kind: PostgresCluster
   metadata:
     name: notify-recovery-test
   spec:
     dataSource:
       postgresCluster:
         clusterName: common-notify-prod
         repoName: repo1  # PVC backup
         # No options = restore to latest backup
   ```

3. **Apply and monitor**:
   ```bash
   oc apply -f recovery-test-cluster.yaml -n f6bc3f-test-recovery
   oc get pods -n f6bc3f-test-recovery -w
   ```

4. **Verify data integrity**:
   ```sql
   -- Connect to recovered database
   SELECT COUNT(*) FROM notification_request;
   SELECT MAX(created_at) FROM notification_request;

   -- Verify latest data matches expected timestamp
   -- Should be within backup schedule window
   ```

5. **Document results**:
   - Recovery time (start to accessible database)
   - Data verification results
   - Any issues encountered

6. **Cleanup**:
   ```bash
   oc delete project f6bc3f-test-recovery
   ```

**Success Criteria**:
- ✅ Cluster starts successfully
- ✅ All data present and queryable
- ✅ Recovery completes within RTO (2 hours)
- ✅ Data loss within RPO (15 minutes)

### Test 2: Point-in-Time Recovery Test (Quarterly)

**Objective**: Verify PITR to specific timestamp

**Steps**:

1. **Identify target timestamp**:
   ```sql
   -- Choose a timestamp from yesterday
   SELECT NOW() - INTERVAL '1 day';
   ```

2. **Create PITR test cluster**:
   ```yaml
   spec:
     dataSource:
       postgresCluster:
         clusterName: common-notify-prod
         repoName: repo1
         options:
           - --type=time
           - --target="2026-08-03 14:00:00-07"
           - --target-action=promote
   ```

3. **Verify recovery point**:
   ```sql
   -- Check latest transaction timestamp
   SELECT MAX(created_at) FROM notification_request;

   -- Should be <= target timestamp
   -- No data after target should exist
   ```

4. **Test WAL replay**:
   - Verify database is consistent
   - Check for any replay errors in logs

**Success Criteria**:
- ✅ Recovery stops at exact target time
- ✅ No data exists after target timestamp
- ✅ Data before target is intact
- ✅ Recovery completes successfully

### Test 3: S3 Backup Recovery Test (Monthly if S3 enabled)

**Objective**: Verify off-site S3 backups are valid

**Steps**:

1. **Clone from S3 repository**:
   ```yaml
   spec:
     dataSource:
       postgresCluster:
         clusterName: common-notify-prod
         repoName: repo2  # S3 backup repo
   ```

2. **Monitor slower recovery time** (expected - network transfer)

3. **Verify data completeness**

**Success Criteria**:
- ✅ S3 credentials work
- ✅ Backup accessible from object storage
- ✅ Data recovery successful
- ✅ Performance acceptable for DR scenario

### Test 4: WAL Archive Verification (Weekly - Automated)

**Objective**: Ensure continuous WAL archiving is working

**Monitoring Check**:
```sql
-- Check WAL archiving status
SELECT archived_count, last_archived_wal, last_archived_time
FROM pg_stat_archiver;

-- Alert if last_archived_time > 1 hour ago
```

**Automated Alert**: Set up Prometheus/Grafana alert if WAL archiving stalls

### Recovery Test Schedule

| Test Type | Frequency | Environment | Duration | Downtime |
|-----------|-----------|-------------|----------|----------|
| Full Restore | Quarterly | DEV/TEST | 2-3 hours | None (separate namespace) |
| PITR | Quarterly | TEST | 2-3 hours | None (separate namespace) |
| S3 Restore | Monthly | TEST | 3-4 hours | None (separate namespace) |
| WAL Verification | Weekly | PROD | 5 minutes | None (monitoring only) |

### Documentation Requirements

After each test, document:
- ✅ Date and time of test
- ✅ Backup source (PVC/S3, timestamp)
- ✅ Recovery time achieved
- ✅ Data verification results
- ✅ Issues encountered and resolutions
- ✅ Lessons learned
- ✅ Team members involved

Store in: `docs/backup-recovery-tests/YYYY-MM-DD-test-results.md`

---

## Production Recommendations

### Immediate Actions (DEV/TEST)

1. ✅ **Current config is adequate for DEV**
   - 1-day retention acceptable
   - Hourly incrementals sufficient

2. 📝 **Enhance TEST environment**:
   ```yaml
   pvc:
     retention: 7  # Increase from 1 to 7 days
   ```

### Required for PROD

1. ⚠️ **Enable S3 backups**:
   ```yaml
   s3:
     enabled: true
     bucket: notify-prod-backups
     endpoint: https://commonservices.objectstore.gov.bc.ca
     retention: 30
     retentionFullType: time
     fullBackupSchedule: "0 3 * * *"
     incrementalBackupSchedule: "0 */6 * * *"
   ```

2. ⚠️ **Increase PVC retention**:
   ```yaml
   pvc:
     retention: 7  # from 1 day to 7 days
   ```

3. ⚠️ **Increase PVC size**:
   ```yaml
   pvc:
     volume:
       storage: 20Gi  # from 5Gi
   ```

4. ⚠️ **Increase WAL storage**:
   ```yaml
   instances:
     dataVolumeClaimSpec:
       walStorage: 5Gi  # from 2Gi
   ```

5. ⚠️ **Enable backup from standby**:
   ```yaml
   pgBackRest:
     global:
       repo1-retention-full: "7"
       backup-standby: "y"  # Reduce load on primary
   ```

### High Availability Configuration (PROD)

```yaml
instances:
  replicas: 2  # or 3 for HA

proxy:
  enabled: true
  pgBouncer:
    replicas: 2
```

### Monitoring and Alerting

Set up Prometheus alerts for:

- ❌ Backup failures
- ❌ WAL archiving stalled (> 1 hour)
- ❌ Backup age > 25 hours
- ❌ PVC storage > 80% full
- ❌ S3 backup failures
- ❌ PITR window < 24 hours

### Disaster Recovery Plan

**Scenario 1: Database Corruption** (use PITR to moment before corruption)

**Scenario 2: Cluster Failure** (restore from PVC backup to new cluster)

**Scenario 3: Ransomware** (restore from S3 backup, air-gapped protection)

**Scenario 4: Namespace Deletion** (restore from S3 to new namespace)

### Compliance Considerations

- **Data Retention**: 30 days meets most regulatory requirements
- **Encryption**: Enable S3 encryption for compliance (PIPEDA, FIPPA)
- **Access Controls**: Restrict backup access with RBAC
- **Audit Logs**: Track who restored what and when

---

## References

### Crunchy Data Documentation

- [Backup Configuration](https://access.crunchydata.com/documentation/postgres-operator/latest/tutorials/backups-disaster-recovery/backups)
- [Disaster Recovery Guide](https://access.crunchydata.com/documentation/postgres-operator/5.2.0/tutorial/disaster-recovery/)
- [pgBackRest Documentation](https://access.crunchydata.com/documentation/pgbackrest/latest/configuration/)

### Blog Posts & Guides

- [Schedule PostgreSQL Backups with Kubernetes](https://www.crunchydata.com/blog/schedule-postgresql-backups-and-retention-with-kubernetes)
- [pgBackRest Point-In-Time Recovery](https://www.crunchydata.com/blog/pgbackrest-point-in-time-recovery-using-crunchy-postgresql-operator)
- [PostgreSQL Snapshots and Backups](https://www.crunchydata.com/blog/postgresql-snapshots-and-backups-with-pgbackrest-in-kubernetes)

### Internal Documentation

- `charts/crunchy/values.yml` - Current backup configuration
- `docs/Monitoring-and-Logging-Strategy.md` - Monitoring setup

---

## Appendix: Example Configurations

### A. Production-Ready values.yml

```yaml
crunchy:
  enabled: true

  instances:
    replicas: 2  # High availability
    dataVolumeClaimSpec:
      storage: 20Gi
      walStorage: 5Gi

  pgBackRest:
    enabled: true
    backupPath: /backups/prod/cluster/version/1
    clusterCounter: 1

    # Fast local recovery
    pvc:
      retention: 7
      retentionFullType: count
      fullBackupSchedule: "0 2 * * *"
      incrementalBackupSchedule: "*/15 8-17 * * 1-5,0 0-7,18-23 * * *"
      volume:
        storage: 20Gi
        storageClassName: netapp-file-backup

    # Long-term disaster recovery
    s3:
      enabled: true
      retention: 30
      retentionFullType: time
      bucket: notify-prod-backups
      endpoint: https://commonservices.objectstore.gov.bc.ca
      region: ca-central-1
      fullBackupSchedule: "0 3 * * *"
      incrementalBackupSchedule: "0 */6 * * *"
      existingSecret: objectstorage-secrets

    global:
      repo1-retention-full: "7"
      repo2-retention-full-type: time
      repo2-retention-full: "30"
      backup-standby: "y"
      log-level-console: info
```

### B. Recovery Cluster Template

```yaml
apiVersion: postgres-operator.crunchydata.com/v1beta1
kind: PostgresCluster
metadata:
  name: notify-recovery-{{ timestamp }}
  namespace: f6bc3f-recovery
spec:
  image: artifacts.developer.gov.bc.ca/bcgov-docker-local/crunchy-postgres-gis:ubi9-18.1-3.6-2547
  postgresVersion: 18

  dataSource:
    postgresCluster:
      clusterName: common-notify-prod
      repoName: repo1  # or repo2 for S3
      options:
        - --type=time
        - --target="{{ target_timestamp }}"
        - --target-action=promote

  instances:
    - name: recovery
      replicas: 1
      dataVolumeClaimSpec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 20Gi
        storageClassName: netapp-block-standard

  backups:
    pgbackrest:
      image: # Uses operator default
      repos:
        - name: repo1
          volume:
            volumeClaimSpec:
              accessModes: ["ReadWriteOnce"]
              resources:
                requests:
                  storage: 10Gi
              storageClassName: netapp-file-backup
```

---

**End of Document**

**Next Steps**:
1. Review with team and stakeholders
2. Implement production recommendations
3. Schedule first recovery test
4. Create runbook for recovery procedures — see [[Database Recovery Runbook]]
5. Set up monitoring and alerting
