# Clearing the Development Database

## When to Use This

There will be times where Flyway scripts are executed out of order in the dev environment.  e.g. scripts are deleted during development, renamed (maybe another PR was merged into main earlier with a conflicting version number), etc.  This is how you clear out the database in DEV:

If you encounter Flyway migration validation errors like:
```
ERROR: Validate failed: Migrations have failed validation
Detected applied migration not resolved locally: 1.2.0.
If you removed this migration intentionally, run repair to mark the migration as deleted.
```

This typically happens when migrations are removed or reordered in the codebase but the database still has records of them.

## Prerequisites

- OpenShift CLI (`oc`) installed and configured
- Access to the `f6bc3f-dev` namespace (or your target environment)
- Kubectl or OpenShift web console access

## Steps

### 1. Verify the Issue

Check the backend pod logs to confirm Flyway validation errors:

```bash
# Find the backend pod
oc get pods -n f6bc3f-dev | grep backend

# Check the migrations init container logs
oc logs -n f6bc3f-dev pod/<backend-pod-name> -c <init-container-name>
```

Look for "Missing" migrations in the output.

### 2. Identify the Database Name

From the logs, note the database name (usually `app-12` or `app-dev`). You can also check the secret:

```bash
oc get secret -n f6bc3f-dev | grep pguser
```

### 3. Connect to the Postgres Pod

Find the Crunchy Postgres pod:

```bash
oc get pods -n f6bc3f-dev | grep crunchy-db
```

### 4. Drop the Database

Connect to the database container and drop the problematic database:

```bash
oc exec -n f6bc3f-dev pod/<postgres-pod-name> -c database -- psql -U postgres -c 'DROP DATABASE "<database-name>" WITH (FORCE);'
```

Example:
```bash
oc exec -n f6bc3f-dev pod/pg-5526b352-crunchy-db-vl8q-0 -c database -- psql -U postgres -c 'DROP DATABASE "app-12" WITH (FORCE);'
```

You should see: `DROP DATABASE`

### 5. Restart the Backend Pod

Delete the crashing backend pod to trigger a new deployment with fresh migrations:

```bash
oc delete pod -n f6bc3f-dev -l app.kubernetes.io/name=<your-app-name>-backend
```

Or delete the specific pod:

```bash
oc delete pod <backend-pod-name> -n f6bc3f-dev
```

### 6. Verify the Fix

Monitor the pod startup:

```bash
oc logs -n f6bc3f-dev pod/<new-backend-pod-name> -c <init-container-name> -f
```

You should see:
- Schema created
- All migrations applied successfully
- No "Missing" migrations

The pod should transition from `Init:` to `Running`.

## Example Full Workflow

```bash
# 1. Login to OpenShift
oc login --token=<token> --server=https://api.silver.devops.gov.bc.ca:6443

# 2. Check the issue
oc logs -n f6bc3f-dev pod/common-notify-12-backend-757b7cd99-pc6cc -c common-notify-12-backend-init | tail -50

# 3. Drop the database
oc exec -n f6bc3f-dev pod/pg-5526b352-crunchy-db-vl8q-0 -c database -- psql -U postgres -c 'DROP DATABASE "app-12" WITH (FORCE);'

# 4. Delete the pod
oc delete pod common-notify-12-backend-757b7cd99-pc6cc -n f6bc3f-dev

# 5. Watch the new pod start
oc get pods -n f6bc3f-dev -w | grep backend
```

## Troubleshooting

### Container name not found
If you get "container `<name>` is not valid", list the available containers:

```bash
oc get pod <pod-name> -n f6bc3f-dev -o jsonpath='{.spec.containers[*].name}'
```

### Database still locked
If you get "database is being accessed by other users", ensure no other connections are active:

```bash
oc exec -n f6bc3f-dev pod/<postgres-pod-name> -c database -- psql -U postgres -c 'SELECT * FROM pg_stat_activity;'
```

### Pod not restarting
If the pod doesn't automatically restart, check the deployment and force a redeployment:

```bash
oc rollout restart deployment/<app-name>-backend -n f6bc3f-dev
```

## Important Notes

- ⚠️ **This will delete all data in the database** - only use in dev environments
- The database will be automatically recreated on the next pod startup
- All Flyway migrations will be re-applied from scratch
- Make sure you don't have data you need before proceeding
