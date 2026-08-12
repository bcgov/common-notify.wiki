# Database Recovery Runbook

**Emergency Contact**: DevOps Team
**Last Updated**: August 4, 2026

## Quick Reference

| Scenario | Recovery Time | Action |
|----------|---------------|--------|
| **Accidental DELETE** | 30 min | PITR to before incident |
| **Database Corruption** | 1-2 hours | PITR or full restore |
| **Complete Cluster Loss** | 2-3 hours | Clone from S3 backup |
| **Namespace Deleted** | 2-4 hours | Full DR from S3 |

---

## Scenario 1: Point-in-Time Recovery (Accidental Data Loss)

### When to Use
- Accidental DELETE/UPDATE/DROP
- Data corruption discovered quickly
- Need to recover to specific timestamp

### Prerequisites
- Know the target timestamp (before incident)
- Backup exists before target time
- WAL archives available from backup to target

### Recovery Steps

1. **Identify Target Timestamp**
   ```bash
   # Get incident time from logs/reports
   TARGET_TIME="2026-08-04 14:30:00-07"
   ```

2. **Create Recovery Cluster**
   ```bash
   # Create recovery namespace
   oc new-project f6bc3f-recovery-$(date +%Y%m%d)

   # Edit recovery cluster manifest
   cat > recovery-cluster.yaml <<EOF
   apiVersion: postgres-operator.crunchydata.com/v1beta1
   kind: PostgresCluster
   metadata:
     name: notify-recovery-$(date +%Y%m%d-%H%M)
   spec:
     image: artifacts.developer.gov.bc.ca/bcgov-docker-local/crunchy-postgres-gis:ubi9-18.1-3.6-2547
     postgresVersion: 18
     dataSource:
       postgresCluster:
         clusterName: common-notify-prod  # Source cluster
         repoName: repo1                   # Use repo2 for S3
         options:
           - --type=time
           - --target="${TARGET_TIME}"
           - --target-action=promote
     instances:
       - name: recovery
         replicas: 1
         dataVolumeClaimSpec:
           accessModes: ["ReadWriteOnce"]
           resources:
             requests:
               storage: 20Gi
   EOF

   # Apply recovery cluster
   oc apply -f recovery-cluster.yaml
   ```

3. **Monitor Recovery Progress**
   ```bash
   # Watch pods starting
   oc get pods -w

   # Check recovery logs
   oc logs -f <instance-pod-name> -c database

   # Look for: "database system is ready to accept connections"
   ```

4. **Verify Recovered Data**
   ```bash
   # Get connection details
   oc get secrets notify-recovery-*-pguser-* -o yaml

   # Connect to recovered database
   psql "postgresql://..."

   # Verify timestamp
   SELECT MAX(created_at) FROM notification_request;
   # Should be <= target timestamp

   # Verify data integrity
   SELECT COUNT(*) FROM notification_request;
   SELECT COUNT(*) FROM api_keys;
   ```

5. **Extract Lost Data**
   ```bash
   # Export specific data you need to recover
   pg_dump -t notification_request \
           --data-only \
           --column-inserts \
           -f recovered_data.sql

   # Or copy specific rows
   psql -c "COPY (SELECT * FROM notification_request WHERE ...) TO STDOUT" > data.csv
   ```

6. **Merge Data Back to Production**
   ```bash
   # Connect to PROD database
   psql "postgresql://prod-connection-string"

   # Import recovered data
   \i recovered_data.sql

   # Or INSERT from CSV
   ```

7. **Cleanup**
   ```bash
   # Delete recovery namespace
   oc delete project f6bc3f-recovery-$(date +%Y%m%d)
   ```

**Estimated Time**: 30-60 minutes

---

## Scenario 2: Full Database Restore (Cluster Corruption/Failure)

### When to Use
- Database cluster completely corrupted
- Cluster nodes all failed
- Need to restore entire database

### Recovery Steps

1. **Stop Application Traffic**
   ```bash
   # Scale down backend to prevent writes
   oc scale deployment/common-notify-prod-backend --replicas=0

   # Scale down frontend
   oc scale deployment/common-notify-prod-frontend --replicas=0
   ```

2. **Delete Corrupted Cluster** (if still exists)
   ```bash
   # WARNING: This deletes the database cluster
   # Ensure backups are available first!
   oc delete postgrescluster common-notify-prod

   # Verify deletion
   oc get postgrescluster
   ```

3. **Create New Cluster from Backup**
   ```bash
   # Use latest backup
   cat > restore-cluster.yaml <<EOF
   apiVersion: postgres-operator.crunchydata.com/v1beta1
   kind: PostgresCluster
   metadata:
     name: common-notify-prod
   spec:
     image: artifacts.developer.gov.bc.ca/bcgov-docker-local/crunchy-postgres-gis:ubi9-18.1-3.6-2547
     postgresVersion: 18

     # Restore from backup
     dataSource:
       postgresCluster:
         clusterName: common-notify-prod
         repoName: repo2  # Use S3 for DR
         # No options = restore to latest available backup

     instances:
       - name: db
         replicas: 2  # Restore with HA
         dataVolumeClaimSpec:
           storage: 20Gi
           storageClassName: netapp-block-standard
           walStorage: 5Gi

     backups:
       pgbackrest:
         # Re-enable backups on new cluster
         repos:
           - name: repo1
             volume:
               volumeClaimSpec:
                 storage: 20Gi
                 storageClassName: netapp-file-backup
           - name: repo2
             s3:
               bucket: notify-prod-backups
               endpoint: https://commonservices.objectstore.gov.bc.ca
               region: ca-central-1
   EOF

   oc apply -f restore-cluster.yaml
   ```

4. **Monitor Restore**
   ```bash
   oc get pods -w

   # Check restore logs
   oc logs -f common-notify-prod-repo-host-0

   # Wait for: "restore command completed successfully"
   ```

5. **Verify Database**
   ```bash
   # Connect to new cluster
   oc get secrets common-notify-prod-pguser-* -o yaml

   psql "postgresql://..."

   # Run verification queries
   SELECT COUNT(*) FROM notification_request;
   SELECT MAX(created_at) FROM notification_request;

   # Check database size
   SELECT pg_size_pretty(pg_database_size('app'));
   ```

6. **Restore Application Traffic**
   ```bash
   # Scale backend back up
   oc scale deployment/common-notify-prod-backend --replicas=5

   # Scale frontend back up
   oc scale deployment/common-notify-prod-frontend --replicas=5

   # Verify pods are running
   oc get pods | grep common-notify-prod
   ```

7. **Resume Backups**
   ```bash
   # Trigger manual backup to verify
   oc annotate postgrescluster common-notify-prod \
     postgres-operator.crunchydata.com/pgbackrest-backup="$(date)"

   # Monitor backup
   oc logs -f common-notify-prod-backup-* -c pgbackrest
   ```

**Estimated Time**: 2-3 hours

---

## Scenario 3: Disaster Recovery (Complete Namespace Loss)

### When to Use
- Entire namespace deleted
- Cluster-level disaster
- Full environment rebuild needed

### Recovery Steps

1. **Recreate Namespace**
   ```bash
   oc new-project f6bc3f-prod
   ```

2. **Restore Secrets** (from backup/vault)
   ```bash
   # Restore database credentials secret
   oc create secret generic objectstorage-secrets \
     --from-literal=AccessKeyID=$S3_ACCESS_KEY \
     --from-literal=AccessSecretKey=$S3_SECRET_KEY

   # Restore other application secrets
   oc apply -f secrets-backup/
   ```

3. **Deploy Crunchy Operator** (if not cluster-wide)
   ```bash
   # Install operator
   oc apply -k https://github.com/CrunchyData/postgres-operator-examples/kustomize/install
   ```

4. **Create Cluster from S3 Backup**
   ```bash
   cat > dr-cluster.yaml <<EOF
   apiVersion: postgres-operator.crunchydata.com/v1beta1
   kind: PostgresCluster
   metadata:
     name: common-notify-prod
   spec:
     image: artifacts.developer.gov.bc.ca/bcgov-docker-local/crunchy-postgres-gis:ubi9-18.1-3.6-2547
     postgresVersion: 18

     dataSource:
       postgresCluster:
         clusterName: common-notify-prod  # Original cluster name
         repoName: repo2                   # S3 repository
         # Restore to latest S3 backup

     instances:
       - name: db
         replicas: 2
         dataVolumeClaimSpec:
           storage: 20Gi
           walStorage: 5Gi

     backups:
       pgbackrest:
         configuration:
           - secret:
               name: objectstorage-secrets
         global:
           repo2-s3-key-type: web-id
         repos:
           - name: repo2
             s3:
               bucket: notify-prod-backups
               endpoint: https://commonservices.objectstore.gov.bc.ca
               region: ca-central-1
   EOF

   oc apply -f dr-cluster.yaml
   ```

5. **Wait for Recovery**
   ```bash
   # This will take longer (downloading from S3)
   oc get pods -w

   # Monitor restore progress
   oc logs -f common-notify-prod-repo-host-0 | grep -i "restore\|recovery"
   ```

6. **Restore Application**
   ```bash
   # Deploy backend
   helm upgrade --install common-notify-prod charts/app/ \
     -f charts/app/values-prod.yaml \
     --set global.tag=prod

   # Verify deployment
   oc get pods
   oc get routes
   ```

7. **Verify Complete Recovery**
   ```bash
   # Test database connectivity
   curl https://common-notify-prod.apps.gold.devops.gov.bc.ca/health

   # Check API functionality
   curl https://common-notify-prod.apps.gold.devops.gov.bc.ca/api/health
   ```

**Estimated Time**: 3-4 hours

---

## Troubleshooting

### Issue: "Repository not found" error

**Cause**: Backup repository path mismatch or credentials issue

**Solution**:
```bash
# Verify repo name in backup config
oc describe postgrescluster common-notify-prod | grep -A 10 "Repos"

# Check S3 credentials
oc get secret objectstorage-secrets -o yaml

# Test S3 connectivity
oc run -it test-s3 --image=amazon/aws-cli --rm -- \
  s3 ls s3://notify-prod-backups/ \
  --endpoint-url=https://commonservices.objectstore.gov.bc.ca
```

### Issue: PITR target timestamp not available

**Cause**: WAL archives don't cover the requested time

**Solution**:
```bash
# Check WAL archive availability
oc exec -it common-notify-prod-repo-host-0 -- \
  pgbackrest info --stanza=db

# Use latest available backup instead
# Remove --target option to restore to latest
```

### Issue: Recovery hangs or fails

**Cause**: Insufficient resources, network issues, or corrupt backup

**Solution**:
```bash
# Check pod resources
oc describe pod common-notify-prod-repo-host-0

# Check pod events
oc get events --sort-by='.lastTimestamp' | tail -20

# View detailed logs
oc logs common-notify-prod-repo-host-0 --all-containers=true

# Try different backup or repo
# Edit cluster spec to use repo1 instead of repo2
```

### Issue: Slow S3 restore

**Cause**: Large database, network bandwidth

**Solution**:
```bash
# This is expected for large databases from S3
# Monitor progress in logs
oc logs -f common-notify-prod-instance-*-0 -c database | grep -i "recovery\|restore"

# Consider using PVC backup (repo1) for faster recovery
```

---

## Post-Recovery Checklist

- [ ] Verify all tables present and accessible
- [ ] Check row counts match expected values
- [ ] Verify latest timestamp is within expected RPO
- [ ] Test application functionality end-to-end
- [ ] Resume backup schedules
- [ ] Trigger manual backup to verify backup path
- [ ] Document incident and recovery time
- [ ] Update runbook with lessons learned
- [ ] Notify stakeholders of recovery completion

---

## Emergency Contacts

- **On-Call DevOps**: [Teams Channel / PagerDuty]
- **Database Team**: [Contact List]
- **Crunchy Support**: https://access.crunchydata.com/support

---

## Related Documentation

- [[Database Backup and Recovery Strategy]]
- [Crunchy DR Documentation](https://access.crunchydata.com/documentation/postgres-operator/5.2.0/tutorial/disaster-recovery/)
- [[Monitoring]]
