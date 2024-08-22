1. Ensure you have oc on your path (can be downloaded here https://console.apps.silver.devops.gov.bc.ca/command-line-tools)
2. Using the link above, click the "Copy login command" link to get the login token
3. In a terminal window, paste the login command
4. Select the project that namespace (e.g. `oc project c1c7ed-test`)
5. Find the database pod by running the command `oc get pods`
6. Port forward to the database pod `oc port-forward {podname} 5433:5432` (note 5433 is arbitrary, this is the port that you're going to connect to locally)
7. Use your database explorer of choice (I like DBeaver) to connect to the database.  You can connect to the database using the host localhost, and the port 5433 (or whatever port you indicated on step 6 above).
8. The password for the database can be found in the [OpenShift Secret](https://console.apps.silver.devops.gov.bc.ca/k8s/ns/c1c7ed-test/core~v1~Secret) nr-compliance-enforcement-database (or in dev nr-compliance-enforcement-{PR #}-database