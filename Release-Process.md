# Creating a release branch

Option 1: Concurrent Releases - when there are multiple release branches active at the same

1) Checkout the currently active release branch in Visual Studio Code

2) Ensure you have synchronized the latest changes

3) Create the release branch using the convention release/{release-name}

![image](https://github.com/user-attachments/assets/09eb2791-7871-4009-9ecc-37cc4b408610)

Note 1: More than 2 parallel release branches is not recommended.

Note 2: After one release branch is merged to main, the release branch should be rebased to main.  This may cause some minor conflicts.

Option 2: Sequential Releases - when there is no active release branches

1) Checkout the main branch in Visual Studio Code

2) Ensure you have synchronized the latest changes

3) Create the release branch using the convention release/{release-name}

# Deployment to Dev

1. Create a PR for your change in this repository.
2. Once approved, this will push changes to the Gitops repo here: https://github.com/[bcgov-c/tenant-gitops-f280ae](https://github.com/bcgov-c/tenant-gitops-f280ae)
3. This in turn invokes one of the Argo projects here: https://[gitops-shared.apps.emerald.devops.gov.bc.ca](https://gitops-shared.apps.emerald.devops.gov.bc.ca/)
4. There are 10 slots available in the development environment that can be deployed to.  These slots are referred to as dev-0, dev-1, ..., dev-9.  In order to determine which slot will be used the pipeline will take the last digit of your PR (e.g. for 123 = dev-3; 100 = dev-0 etc.)

Note that in the diagram below, images are automatically copied over from GHCR to Artifactory.  This needs to be done because Github doesn't have a route to the Emerald Cluster, so we can't push images there directly.  Emerald does have access to Artifactory though.

![case management pipeline](https://github.com/bcgov/nr-compliance-enforcement-cm/assets/37384879/63f17a5c-c501-4145-bf89-414c11132383)

# Migration to Test

Feature branches merged to the release branch are deployed to test automatically.

# Migration to Prod

1) Create a pull request to merge the contents of the release branch into main

2) Approve the pull request via the Files Changed Tab

3) Click on the actions tab and find the "Release to Production Workflow" then click "Run Workflow"

![image](https://github.com/user-attachments/assets/16440d46-f700-4787-a8d7-5e9eb089ff02)

4) You will be prompted to enter the branch name, enter it as directed and press Run workflow

![image](https://github.com/user-attachments/assets/04c44cf7-c1c2-47e4-afc5-ac44364fa2bc)

5) If the next release branch has already been created, rebase the in progress release branch with main from your favorite development tool (I don't believe you can do this from Github).   

# Hotfix Release Process

The hotfix release process is very similar to the regular release process with the following key differences:
* The hotfix branch is always created off the main branch
* The hotfix branch is named with the convention hotfix/{ticket-number}
* The hotfix code will be merged into it's own test environment to allow the regular testing not be interrupted



