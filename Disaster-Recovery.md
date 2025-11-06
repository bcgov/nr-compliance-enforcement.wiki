# Preamble

For the time being, we have elected to approach DR with a in-place point-in-time-recovery. This allows us to reduce the amount of infra we manage - and reduce potential future cost, the complexity and maintenance of cluster(s) and split-brain concerns. The simplicity of a in-place PITR however comes with garunteed downtime in the event of a failure as we have no standbys to take over.

Below is a ordered list of information collection scripts, and proceeding steps to take based on the fetched state.

# 1. Collect Information

`You'll need to perform a oc login, you can get this command from the OpenShift console`

## Get State Info

```bash
# Fetch main pod name
PRIMARY_POD=$(oc get pods -l postgres-operator.crunchydata.com/role=master -o name | head -n1)
# Get patroni info
echo ""
echo "Crunchy Config"
oc exec $PRIMARY_POD -it -- patronictl show-config
echo ""
echo "Patroni History"
oc exec $PRIMARY_POD -it -- patronictl history
echo ""
echo "Cluster Db Instances State"
oc exec $PRIMARY_POD -it -- patronictl list


# Now we check the state of pgbackrest
REPO_POD=$(oc get pods -l postgres-operator.crunchydata.com/data=pgbackrest -o name | head -n1)
echo ""
echo "PGbackrest State"
oc exec $REPO_POD -it -- pgbackrest info
echo ""
# echo "PGbackrest Verified (~2m run time)"
# oc exec $REPO_POD -it -- pgbackrest verify --stanza=db

```

# 2. What Next

`Case A` If a `replica` is on a different timeline, or has `100MB`+ of lag, but the leader is healthy, based on the patronictl output, then go to section 3. This state can occur due to OpenShift maintenance, network quirks, etc.

`Case B` If the leader is failing to receive writes due to a full PVC, you've likely entered a corrupt state and need to resort to a PITR, see section 4. Another symptom of this is attempting to restart the leader pod puts it back into the failed state, and none of the replicas take over.

`Case C` A repo host has filled up. This can affect the leader in various ways, likely need to resort to a PITR or potentially manual restore. In this scenario the leader will restart constantly and none of the replicas will take over. 
Divergent timelines is also another symptom. See section 4. 


# 3. Reset Replica

`Note: make sure the leader is healthy before performing a reinit. If the leader is corrupted then your replicas may contain the freshest accessible data and you'll need to rescue it`

This is a fairly harmless state the cluster can enter. First we'll try a restart. Most likely this wont work so we'll need to reinit the `replica` NOT THE LEADER!


Here's how to do a restart:

```shell
patronictl restart f208ae-dev-crunchy-ha f208ae-dev-crunchy-db-g4k8-0
+ Cluster: f208ae-dev-crunchy-ha (7501394544696422500) -------------------------------+---------+-----------+----+-----------+
| Member                       | Host                                                 | Role    | State     | TL | Lag in MB |
+------------------------------+------------------------------------------------------+---------+-----------+----+-----------+
| f208ae-dev-crunchy-db-2xwg-0 | f208ae-dev-crunchy-db-2xwg-0.f208ae-dev-crunchy-pods | Replica | streaming | 16 |         0 |
| f208ae-dev-crunchy-db-ffcs-0 | f208ae-dev-crunchy-db-ffcs-0.f208ae-dev-crunchy-pods | Leader  | running   | 16 |           |
| f208ae-dev-crunchy-db-g4k8-0 | f208ae-dev-crunchy-db-g4k8-0.f208ae-dev-crunchy-pods | Replica | streaming | 16 |         0 |
+------------------------------+------------------------------------------------------+---------+-----------+----+-----------+
When should the restart take place (e.g. 2025-11-04T01:28)  [now]: 
Are you sure you want to restart members f208ae-dev-crunchy-db-g4k8-0? [y/N]: y
Restart if the PostgreSQL version is less than provided (e.g. 9.5.2)  []: 
Success: restart on member f208ae-dev-crunchy-db-g4k8-0

patronictl list
+ Cluster: f208ae-dev-crunchy-ha (7501394544696422500) -------------------------------+---------+-----------+----+-----------+
| Member                       | Host                                                 | Role    | State     | TL | Lag in MB |
+------------------------------+------------------------------------------------------+---------+-----------+----+-----------+
| f208ae-dev-crunchy-db-2xwg-0 | f208ae-dev-crunchy-db-2xwg-0.f208ae-dev-crunchy-pods | Replica | streaming | 16 |         0 |
| f208ae-dev-crunchy-db-ffcs-0 | f208ae-dev-crunchy-db-ffcs-0.f208ae-dev-crunchy-pods | Leader  | running   | 16 |           |
| f208ae-dev-crunchy-db-g4k8-0 | f208ae-dev-crunchy-db-g4k8-0.f208ae-dev-crunchy-pods | Replica | streaming | 16 |         0 |
+------------------------------+------------------------------------------------------+---------+-----------+----+-----------+

```

Most likely you'll need to do a reinit though:

```bash
patronictl reinit f208ae-dev-crunchy-ha f208ae-dev-crunchy-db-g4k8-0
+ Cluster: f208ae-dev-crunchy-ha (7501394544696422500) -------------------------------+---------+-----------+----+-----------+
| Member                       | Host                                                 | Role    | State     | TL | Lag in MB |
+------------------------------+------------------------------------------------------+---------+-----------+----+-----------+
| f208ae-dev-crunchy-db-2xwg-0 | f208ae-dev-crunchy-db-2xwg-0.f208ae-dev-crunchy-pods | Replica | streaming | 16 |         0 |
| f208ae-dev-crunchy-db-ffcs-0 | f208ae-dev-crunchy-db-ffcs-0.f208ae-dev-crunchy-pods | Leader  | running   | 16 |           |
| f208ae-dev-crunchy-db-g4k8-0 | f208ae-dev-crunchy-db-g4k8-0.f208ae-dev-crunchy-pods | Replica | streaming | 16 |         0 |
+------------------------------+------------------------------------------------------+---------+-----------+----+-----------+
Are you sure you want to reinitialize members f208ae-dev-crunchy-db-g4k8-0? [y/N]: y
Success: reinitialize for member f208ae-dev-crunchy-db-g4k8-0

patronictl list
+ Cluster: f208ae-dev-crunchy-ha (7501394544696422500) -------------------------------+---------+-----------+----+-----------+
| Member                       | Host                                                 | Role    | State     | TL | Lag in MB |
+------------------------------+------------------------------------------------------+---------+-----------+----+-----------+
| f208ae-dev-crunchy-db-2xwg-0 | f208ae-dev-crunchy-db-2xwg-0.f208ae-dev-crunchy-pods | Replica | streaming | 16 |         0 |
| f208ae-dev-crunchy-db-ffcs-0 | f208ae-dev-crunchy-db-ffcs-0.f208ae-dev-crunchy-pods | Leader  | running   | 16 |           |
| f208ae-dev-crunchy-db-g4k8-0 | f208ae-dev-crunchy-db-g4k8-0.f208ae-dev-crunchy-pods | Replica | streaming | 16 |         0 |
+------------------------------+------------------------------------------------------+---------+-----------+----+-----------+

```

Ideally, you should see them all on the same TL, and lag should be 0 or very small. Less than 100MB.

# 4. Perform PITR

1. We need to disable automated syncs on the postgres cluster CRD otherwise argocd will delete the annotation before crunchy can respond to it

Update the contents so the `syncPolicy` is gone, eg:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: f208ae-dev-crunchy
spec:
  project: f208ae-nonprod
  source:
    repoURL: https://github.com/bcgov-c/tenant-gitops-f208ae.git
    path: charts/services/crunchy
    targetRevision: main
    helm:
      valueFiles:
        - values-dev.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: f208ae-dev
```

Then modify the `restore` stanza on the the PostgresCluster CRD. 
Note that you can do this next step in the OpenShift UI if you click on the `owner` label for one of the `database` statefulsets in the UI. Because PostgresCluster is a CRd it has no dedicated UI tab from the main UI.

Fetch the name:

```bash
oc get -n f208ae-dev postgrescluster -oname
```

`postgrescluster.postgres-operator.crunchydata.com/f208ae-dev-crunchy`

We can manually edit the live CRD via oc:

```bash
oc edit -n f208ae-dev postgrescluster.postgres-operator.crunchydata.com/f208ae-dev-crunchy
```

Add this under the restore stanza:
```yaml
spec:
  backups:
    pgbackrest:
      restore:
        enabled: true
        repoName: repo1
        options:
        - --type=time
        - --target="2025-11-04 23:00:11-04"
```

Then we annotate the PITR instructions onto the CRD ourselves:

```bash
oc annotate -n postgres-operator postgrescluster f208ae-dev-crunchy --overwrite \
  postgres-operator.crunchydata.com/pgbackrest-restore=id1
```

After the PITR has finished we should manually disable the restore flag:

```yaml
spec:
  backups:
    pgbackrest:
      restore:
        enabled: false
```

# 5. Perform Manual Restore

If a replica is accessible and has fresher data than a backup you can retrieve it by port-forwarding and running:

`pg_dump -h 127.0.0.1 -U postgres -d natsuite -Fp -T public -f prod_emerald_db_backup.sql`

Note that the T flag may need to be adjusted as the database schemas/extensions change over time, sometimes extensions are very static and you don't want to copy them over.

The CRD may need to be recreated if it has entered a bad state. If you have not been able to rescue the leader then we need to fetch a restore and perform this.

1. Get a backup file from the backup PVC

Create a temporary pod to mount the PVC containing our redundant backups. Place this into a yaml file:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: busybox-debug
  labels:
    DataClass: Medium
    app: busybox-debug
spec:
  containers:
  - name: busybox
    image: busybox:latest
    command: ["tail"]
    args: ["-f", "/dev/null"]
    volumeMounts:
    - name: pvc-mount
      mountPath: /mnt/backups
    resources:
      requests:
        memory: "32Mi"
        cpu: "50m"
  volumes:
  - name: pvc-mount
    persistentVolumeClaim:
      claimName: f208ae-test-backup-natsuite-backup-test # or dev, test, prod, etc
  restartPolicy: Never
```

then run: `oc apply -n NAMESPACE_BACKUPS_EXIST_IN -f busybox.yaml`

2. Stream the backup contents to your local machine

```bash
oc exec pod/busybox-debug -it -- /bin/bash # ls and cd to find the backup path in /mnt/backups
oc exec pod/busybox-debug -it -- zcat 'path of backup.sql.gz' > localpathonyourmachine/some_backup.sql
```

Note: the reason we use zcat here is because if you're running this in production to pull a backup for prod, they are large enough that `oc cp` breaks whereas zcat can stream it over

3. Perform the restore. 

`Note that I'm leaving these commands incomplete as they should be run with thoughtfulness and care`

```bash
oc port-forward $POD_NAME 5432:5432 -n $DESTINATION_NAMESPACE
cat $DUMP_DIR/some_backup.sql | psql -h 127.0.0.1 -U postgres -d the_db -x -v ON_ERROR_STOP=1
```


### External Readings

[Drive BC DR Plan](https://github.com/bcgov/wps/blob/main/docs/database/CLUSTER_DB.MD#disaster-recovery-dr)

[Official Docs for In-Place PITR](https://access.crunchydata.com/documentation/postgres-operator/5.8/tutorials/backups-disaster-recovery/disaster-recovery#perform-an-in-place-point-in-time-recovery-pitr)