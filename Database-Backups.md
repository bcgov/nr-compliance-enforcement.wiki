Backups are created using the Ministry-supplied [backup-container](https://github.com/BCDevOps/backup-container).

Rolling Backups have been implemented as follows:

* A week of daily backups
* A month of weekly backups (executed on every Sunday)
* A backup from the previous month

The objectstore backup functionality was added on top of the Ministry's existing backup-container project (https://github.com/bcgov/backup-container).  This project was forked to https://github.com/bcgov/backup-container-compliance-enforcement in order to add the functionality required to backup to objectstore.

The backup requires the following environment variables to be set:

* OBJECTSTORE_URL: e.g. nrs.objectstore.gov.bc.ca:443
* OBJECTSTORE_ACCESS_KEY: Obtained after requesting an objectstore bucket
* OBJECTSTORE_SECRET_KEY: Obtained after requesting an objectstore bucket
* OBJECTSTORE_BUCKET: Obtained after requesting an objectstore bucket
* OBJECTSTORE_BACKUP_DIRECTORY: directory within your objectstore bucket (e.g. "backups")

These variables have been incorporated into the OpenShift deployment pipeline.  The openshift.deploy.yml file references the OpenShift secrets in each of the dev/test/prod namespaces, so each environment has their own set up backups (see https://github.com/bcgov/nr-compliance-enforcement/wiki/NRS-Objectstore).

## Restoration

To be documented once https://apps.nrs.gov.bc.ca/int/jira/browse/COMPENF-364 has been completed

