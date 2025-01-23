# Crunchy Data Operator
- The OpenShift platform has an operator installed that is managed by the Platform Services team, this operator runs on a `control loop` where it constantly polls all `PostgresCluster` workload `kinds` in the cluster it's installed in. The `PostgresCluster` kind is a Custom Resource Definition (CRD)
- All teams (including us) can create `PostgresCluster` objects in our namespaces and the operator will detect creation/changes and in response will provision new workloads to construct and manage the postgres cluster

# Architecture

![image](https://github.com/user-attachments/assets/fc079ac7-a4b8-4db1-a891-6892231fc2c7)

Each `PostgresCluster` CRD created in a namespace results in the following workloads:

* Two or more statefulsets which have 1 pod each and 4 containers
  * Pod contains:
    * The patroni postgres container itself
    * A container to manage certs
    * pgbackrest (the backup creation and management solution)
    * a configuration container for pgbackrest
  * A volume to store postgres data
  * A volume to store postgres WAL transaction logs
* A statefulset to host repositories for managing backups, see [backup docs]()

Reference: https://access.crunchydata.com/documentation/postgres-operator/latest/architecture/high-availability
