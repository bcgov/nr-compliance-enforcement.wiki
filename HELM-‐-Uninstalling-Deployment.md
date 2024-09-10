
* Login to openshift via oc.  Ensure you have oc on your path (can be downloaded here https://console.apps.silver.devops.gov.bc.ca/command-line-tools)
* Using the link above, click the "Copy login command" link to get the login token
* In a terminal window, paste the login command
* List the helm projects to find the one you want to uninstall: `helm list --all`
* `helm uninstall {project name}` to uninstall the project
* You'll need to manually delete the pvcs in OpenShift, or using the following OC commands
* Note: you also need to install helm (https://helm.sh/docs/intro/install/)

To get a list of pvc names:
`oc get pvc -n {namespace}`

To delete a pvc by name:
`oc delete pvc {pvc name} -n {namespace}`

Note {namespace} is c1c7ed-dev, c1c7ed-test, or c1c7ed-prod (don't delete the prod pvc).

Note, each PR will typically have two PCS:
* data-nr-compliance-enforcement-{PR}-bitnami-pg-0 (this stores the database)
* nr-compliance-enforcement-{PR}-nats-js (this persists any nats/jetstream messages).

You'll want to delete both when uninstalling your PR manually.

If you want to redeploy, you can rerun your github action: https://github.com/bcgov/nr-compliance-enforcement/actions/workflows/pr-open.yml

# Install Openshift & Helm
For macOS and Windows you can use Homebrew or Chocolatey to install both helm and openshift commands

## macOS
Install homebrew:

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

brew install openshift-cli

brew install helm

## windows
Install Chocolatey: 

`https://chocolatey.org/install`

choco install openshift-cli

choco install kubernetes-helm