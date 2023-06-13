1. Ensure you have oc on your path (can be downloaded here https://console.apps.silver.devops.gov.bc.ca/command-line-tools)
2. Using the link above, click the "Copy login command" link to get the login token
3. In a terminal window, paste the login command
4. Select the project that namespace (e.g. `oc project c1c7ed-test`)
5. Find the database pod by running the command `oc get pods`
6. Port forward to the database pod `oc port-forward {podname} 5433:5432