# Introduction

Openshift is used to host NATCom in dev, test, and production.  The license plates for these namespaces are **cec7ed-dev**, **cec7ed-test**, and **cec7ed-prod** 

Here's the link to the dev namespace

https://console.apps.silver.devops.gov.bc.ca/k8s/cluster/projects/c1c7ed-dev

The dev namespace contains sandboxed instances of NATCom for each PR in GitHub.  The test environment contains at most two instances (one for test releases, and one for a hotfix).  The prod environment contains at most one instance.

Helm is used for OpenShift deployments.

# Helm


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

# Install Openshift cli & Helm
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

# Connecting to database in openshift

1. Ensure you have oc on your path (can be downloaded here https://console.apps.silver.devops.gov.bc.ca/command-line-tools)
2. Using the link above, click the "Copy login command" link to get the login token
3. In a terminal window, paste the login command
4. Select the project that namespace (e.g. `oc project c1c7ed-test`)
5. Find the database pod by running the command `oc get pods`
6. Port forward to the database pod `oc port-forward {podname} 5433:5432` (note 5433 is arbitrary, this is the port that you're going to connect to locally)
7. Use your database explorer of choice (I like DBeaver) to connect to the database.  You can connect to the database using the host localhost, and the port 5433 (or whatever port you indicated on step 6 above).
8. The password for the database can be found in the [OpenShift Secret](https://console.apps.silver.devops.gov.bc.ca/k8s/ns/c1c7ed-test/core~v1~Secret) nr-compliance-enforcement-database (or in dev nr-compliance-enforcement-{PR #}-database

