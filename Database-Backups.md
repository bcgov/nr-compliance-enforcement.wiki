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

To be documented once https://apps.nrs.gov.bc.ca/int/jira/browse/COMPENF-364 has been completed

