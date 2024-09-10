
* Login to openshift via oc.  Ensure you have oc on your path (can be downloaded here https://console.apps.silver.devops.gov.bc.ca/command-line-tools)
* Using the link above, click the "Copy login command" link to get the login token
* In a terminal window, paste the login command
* List the helm projects to find the one you want to uninstall: `helm list --all`
* `helm uninstall {project name}` to uninstall the project
* You'll need to manually delete the pvc in OpenShift, or using the following OC commands

To get a list of pvc names:
`oc get pvc -n {namespace}`

To delete a pvc by name:
`oc delete pvc {pvc name} -n {namespace}`

Note {namespace} is c1c7ed-dev, c1c7ed-test, or c1c7ed-prod (don't delete the prod pvc).