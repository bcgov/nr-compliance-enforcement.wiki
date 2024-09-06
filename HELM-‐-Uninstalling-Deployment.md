
* Login to openshift via oc.  Ensure you have oc on your path (can be downloaded here https://console.apps.silver.devops.gov.bc.ca/command-line-tools)
* Using the link above, click the "Copy login command" link to get the login token
* In a terminal window, paste the login command
* List the helm projects to find the one you want to uninstall: `helm list --all`
* `helm uninstall {project name}` to uninstall the project
* You'll need to manually delete the pvc in OpenShift