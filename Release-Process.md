# Creating a release branch

Option 1: Concurrent Releases - when there are multiple release branches active at the same

1) Checkout the currently active release branch in Visual Studio Code

2) Ensure you have synchronized the latest changes

3) Create the release branch using the convention release/{release-name}

![image](https://github.com/user-attachments/assets/09eb2791-7871-4009-9ecc-37cc4b408610)

Note: More than 2 parallel release branches is not recommended.

Option 2: Sequential Releases - when there is no active release branches

1) Checkout the main branch in Visual Studio Code

2) Ensure you have synchronized the latest changes

3) Create the release branch using the convention release/{release-name}

Option 3: Hotfix Releases

1) Checkout the main branch in Visual Studio Code

2) Ensure you have synchronized the latest changes

3) Create the release branch using the convention hotfix/{ticket-number}

# Migration to Test

Precondition: A pull request has been approved and merged into a release branch

1) Click on the actions tab and find the most recent pending merge to release action

![image](https://github.com/user-attachments/assets/0d88eb5a-a997-44a8-8902-92a83b7a2c91)

2) Click on review deployments, select the test environment and then approve and deploy

![image](https://github.com/user-attachments/assets/e3861461-1d89-40b7-a1f0-3aa73e8e1b67)

3) Verify that the deployment completes

# Migration to Prod

1) Check to see if there is a Case Management component to the release, if so follow the instructions here: https://github.com/bcgov/nr-compliance-enforcement-cm/wiki/Release-Process

2) Create a pull request to merge the contents of the release branch into main

3) Approve the pull request via the Files Changed Tab

4) Click on the actions tab and find the merge to main action

5) 

5) select the prod environment and then approve and deploy