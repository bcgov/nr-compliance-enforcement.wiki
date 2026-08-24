# Introduction
NatSuite now uses the `Crunchy Data Operator` in OpenShift

## Backups

The `Crunchy Data Operator` uses `pgBackRest` as its backup and restore tool to create and manage backups, which are binary in nature (non-human readable)

`pgBackRest` will create and push both full and incremental binary backups using a `repository` layout, where multiple equal backups are published to many repositories for redundancy, and these repositories can be backed by different storage solutions. For NatSuite we have:

- An `S3` [repo](https://console.apps.emerald.devops.gov.bc.ca/k8s/ns/f208ae-dev/cronjobs/f208ae-dev-crunchy-repo2-full) using the NRS object storage. See [Object Store Connection Details](https://vault.developer.gov.bc.ca/ui/vault/secrets/f208ae-nonprod/kv/dev%2Fnrs-c-dev/details?namespace=platform-services&version=3). The storage path is based on the [repository configuration](https://github.com/bcgov-c/tenant-gitops-f208ae/blob/main/charts/services/crunchy/values-dev.yaml#L48)
- A `netapp-file-backup` type PVC [repo](https://console.apps.emerald.devops.gov.bc.ca/k8s/ns/f208ae-dev/cronjobs/f208ae-dev-crunchy-repo1-full) which has backups managed by the data center. See [Dev Backups PVC](https://console.apps.emerald.devops.gov.bc.ca/k8s/ns/f208ae-dev/persistentvolumeclaims/f208ae-dev-crunchy-repo1) for test namespace backups location

Test Backups S3 Path: `/backups/test/cluster/version`

Production Backups S3 Path: `/backups/prod/cluster/version`

## S3 Conf Secret
Due to challenges with secrets in gitops, the s3 secret is version controlled as empty and set to have its data stanza ignored by argocd so that a dev can manually set the secret contents during 1-time setup. The structure of the data content is:

```yaml
kind: Secret
apiVersion: v1
metadata:
  name: f208ae-dev-crunchy-s3-secret
data:
  s3.conf:
    [global]
    repo2-s3-key=.....
    repo2-s3-key-secret=.....
type: Opaque
```

> NOTE: Do not quote the credential strings, this breaks during the s3.conf ingestion

If this secret is invalid do note that when the cluster restarts instances they will not come up properly and will begin to fill their WALs until resolved.

## Community Container Backups
We additionally have the community deployed container backups which take raw sql dumps and push them to a separate redundant PVC separate of crunchy's PVC. This also pushes the sql files to the secure bucket that has backups, so raw sql backups are available in addition to crunchy's binary backups.

> Note that the cronjob's secret is hollow/untracked content in terms of argocd, just like the above section and so is manually filled during 1-time setup.

- https://vault.developer.gov.bc.ca/ui/vault/secrets/f208ae-nonprod/kv/test%2Fnrs-c-test?namespace=platform-services
- https://console.apps.emerald.devops.gov.bc.ca/k8s/ns/f208ae-test/secrets/f208ae-test-backup-s3-secret

then the secret is pulled in by the backup container and authenticates to the secure bucket.

## Restore Process

To perform a restore, the process is handled by the Operator+Custom Resource Definition control loop in OpenShift, rather than manual/bash scripting with `psql` and logical backups.

Updating the [restore stanza](https://github.com/bcgov-c/tenant-gitops-f208ae/blob/main/charts/services/crunchy/values-dev.yaml#L24) in the crunchydata values file and then synchronizing the manifest changes will trigger a point-in-time restore for the cluster and all of its databases.

Alternatively, you can patch the CRD manually using `oc` eg:

`oc get postgrescluster -oyaml` to view the cluster configuration, and then manually modify the `restore` stanza using `oc edit postgrescluster/<clustername>`

when the CRD change synchronizes, crunchy will begin the [restore process](https://access.crunchydata.com/documentation/postgres-operator/4.6.1/architecture/disaster-recovery/)

Reference: https://access.crunchydata.com/documentation/postgres-operator/4.6.1/architecture/disaster-recovery/

# Legacy Method

> Note: This section is being kept until the bitnami pg instances are fully retired, refer to the crunchy section

Backups are copied over to objectstore by extending the Ministry's existing [backup-container project](https://github.com/bcgov/backup-container) to a [forked project](https://github.com/bcgov/backup-container-compliance-enforcement) (https://github.com/bcgov/backup-container-compliance-enforcement).

Rolling Backups have been implemented as follows:

* A week of daily backups
* A month of weekly backups (executed on every Sunday)
* A backup from the previous month

These backups are automated as a cronjob in OpenShift, and require no manual steps to trigger.

# Configuration

The backup to objectstore requires the following environment variables to be set:

* OBJECTSTORE_URL: e.g. nrs.objectstore.gov.bc.ca:443
* OBJECTSTORE_ACCESS_KEY: Obtained after requesting an objectstore bucket
* OBJECTSTORE_SECRET_KEY: Obtained after requesting an objectstore bucket
* OBJECTSTORE_BUCKET: Obtained after requesting an objectstore bucket
* OBJECTSTORE_BACKUP_DIRECTORY: directory within your objectstore bucket (e.g. "backups")

These variables have been incorporated into the OpenShift deployment pipeline.  The openshift.deploy.yml file references the OpenShift secrets in each of the dev/test/prod namespaces, so each environment has their own set up backups.

Backups are immediately available by accessing the objectstore bucket for this project (see https://github.com/bcgov/nr-compliance-enforcement/wiki/NRS-Objectstore).

The objectstore bucket is organized by daily, weekly, and monthly backups (see below).

![image](https://github.com/bcgov/nr-compliance-enforcement/assets/37384879/d4d814a1-efcc-4d9b-8cb1-2b4b45ec3e9f)


## Restoration

1. Pause the backend container

`oc get dc`

`oc scale dc/<deployment-config-name> --replicas=0`

2. Download and unzip the backup sql file from obectstore (see above)
3. Connect to the cluster by copying [this](https://oauth-openshift.apps.silver.devops.gov.bc.ca/oauth/token/request) and running that command in terminal or command prompt.
4. Find the database pod 

`oc get pods | grep database`) and port forward to it 

`oc port-forward {podname} 5433:5432`

5. Open a second terminal/command prompt, navigate to the directory where the backup file was downloaded to in step 1 above
6. Connect to postgres

`psql -U nr-compliance-enforcement -h localhost -p 5434`

7. Create a temporary database that we'll connect to so that we can drop the nr-compliance-enforcement database 

`CREATE DATABASE temp_db;`

8. Quit the session and connect to the temp_db

`\q`
`psql -U nr-compliance-enforcement -h localhost -p 5434 -d temp_db`

9. Drop all existing connections

`SELECT pg_terminate_backend(pg_stat_activity.pid)
FROM pg_stat_activity
WHERE pg_stat_activity.datname = 'nr-compliance-enforcement';`

10. Drop the database 

`DROP DATABASE IF EXISTS "nr-compliance-enforcement";`

11. Recreate the database

`CREATE DATABASE "nr-compliance-enforcement";`

12. Quit the session

`\q`

13. Drop the temp_db

`psql -U nr-compliance-enforcement -h localhost -p 5434 -d nr-compliance-enforcement`

`DROP DATABASE IF EXISTS 'temp_db';`

`\q`

14. Restore the database

`psql -U nr-compliance-enforcement -h localhost -p 5434 -f {file name}`

15. Recreate the pod

`oc scale dc/<deployment-config-name> --replicas=1`

