Backups are created using the Ministry-supplied [backup-container](https://github.com/BCDevOps/backup-container).

Rolling Backups have been implemented as follows:

* A week of daily backups
* A month of weekly backups (executed on every Sunday)
* A backup from the previous month

TODO: Backup to objectstore.