If a deployment is failing, it's probably because the long-running quota has been exceeded.   This is mostly a problem in the development environment which scales based on the number of open PR.

# How to determine if there is a quota problem?

1. Log into the OpenShift console as an _administrator_.
2. Under the _Administration_ section select _ResourceQuotas_.
3. From the list select _compute-long-running-quota_.

![image](https://github.com/bcgov/nr-compliance-enforcement/assets/19497416/eda7fde4-bd14-4f83-bf80-1f8aa1a82d66)

4. If anything is in the Yellow or the Red some attention is needed.

![image](https://github.com/bcgov/nr-compliance-enforcement/assets/19497416/5c7387f0-04cb-4339-9e8a-0a84a2d3f431)

# Strategies for freeing up resources

## Look for unwanted running pods

1. Log into the OpenShift console as an _administrator_.
2. Under the _Workloads_ section select _Pods_.
3. Filter the list by _Status_ to put the running pods to the top of the list.
4. Make sure that all the pods that are running are desirable.   For example, if there are any Pods relating to a closed pull request, this indicates that something didn't get cleaned up properly.  

![image](https://github.com/bcgov/nr-compliance-enforcement/assets/19497416/c1675424-b86a-4b64-b273-899783207c57)

## Temporarily remove pods for a Pull Request (Development only)

So you looked at the Pods, and you can't find any that don't belong.   Unfortunately you are going to have to make a decision about who gets deployed and who doesn't.   Examine the pull requests and determine which ones are the priority to be deployed.   If there is one that is still a work in progress, it might be a good candidate to get removed from the dev environment.

1. Log into the OpenShift console as an _administrator_.
2. Under the _Workloads_ section select _DeploymentConfigs_.
3. Type the number of the Pull Request you want to remove in the search box
4. For each item in the list under the _..._ menu select _DeleteDeploymentConfig_

![image](https://github.com/bcgov/nr-compliance-enforcement/assets/19497416/47e0634c-3a47-427f-8cb1-b9f601904a11)

This will delete all of the application Pods until either a new commit is issued for the Pull Request, or the _deployment actions_ are re-run.

![image](https://github.com/bcgov/nr-compliance-enforcement/assets/19497416/b14d5c85-742c-4968-b305-1fc3df73ed3a)

## Removing the NATS Pods

The NATS container is special as it is deployed through Helm.   

1. Log into the OpenShift console as a _Developer_
2. Select Helm
3. Type the number of the Pull Request you want to remove in the search box
4. From the _..._ menu select _Delete Helm Release_

![image](https://github.com/bcgov/nr-compliance-enforcement/assets/19497416/150ff7ef-cb2e-47b7-bdc4-9ef6eaefdc97)

To redeploy the NATS container, go into the pull Re-run the _Deploy NATS to OpenShift action_ in the same fashion as described above
