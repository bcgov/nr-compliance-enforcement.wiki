# Introduction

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

`DROP DATABASE IF EXISTS 'nr-compliance-enforcement';`

11. Recreate the database

`CREATE DATABASE 'nr-compliance-enforcement';`

12. Quit the session

`\q`

13. Drop the temp_db

`psql -U nr-compliance-enforcement -h localhost -p 5434 -d nr-compliance-enforcement`

`DROP DATABASE IF EXISTS 'temp_db';`

`\q`

14. Restore the database

`psql -U nr-compliance-enforcement -h localhost -p 5434 -f {file name}`

Note, if this process takes a while the backend container may need to be restart.

