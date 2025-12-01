# Introduction

There are two methods of deploying to test and production: **releases**. A **release** is a planned update containing multiple features and fixes in a sprint.

# Releases

A release is the standard process for promoting features from **dev** to **test**, and then to **production**. To create a release, start by creating a branch (off of `main`) named `/release/{release_name}` (e.g., `/release/orca`, following the animal naming convention).

All feature branches for the release should be branched off of the release branch, such as `/release/orca/ce-123`.

Creating a PR of your feature branch into the release branch will automatically deploy to the **DEV** environment in OpenShift. Once the PR is approved and merged, it triggers a deployment to the **TEST** environment, requiring approval by **Alec**, **Scarlett**, or **Barrett** (see deployment section below).

After the promotion to test, a release candidate is queued up for production. Migrating to production requires an authorized person to approve the promotion via GitHub actions.

# Deployments

To deploy to test (or prod) you'll want to find the latest "merge to main" [action in github](https://github.com/bcgov/nr-compliance-enforcement/actions).  It will have a clock icon next to it (see screenshot below).

![image](https://github.com/bcgov/nr-compliance-enforcement/assets/37384879/c8c9a0be-e95a-45ed-b3ee-35c3328a878d)


Click that action and you'll see a screen that will allow you to review deployments.  

Referring to the screenshot below, you'll want to:
1. Click the "review deployments" button
2. Check the "test" checkbox (prod is displayed in the screenshot, but you'll only see test)
3. Click the "Approve and deploy" button.
4. Then watch it migrate to test! (edited)

![image](https://github.com/bcgov/nr-compliance-enforcement/assets/37384879/71c532b2-57fc-4b56-83b4-9b99d5147f53)


# Pipeline Visualized
[![nr-ce-pipeline](https://github.com/user-attachments/assets/bb4399be-4162-4175-816c-fecaf7ac0931)](https://github.com/user-attachments/assets/bb4399be-4162-4175-816c-fecaf7ac0931)



<img width="2171" height="1371" alt="nr-ce-pipeline drawio" src="https://github.com/user-attachments/assets/bb4399be-4162-4175-816c-fecaf7ac0931" />

