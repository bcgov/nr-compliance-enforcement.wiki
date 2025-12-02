# Releases

A release is the standard process for promoting features from **dev** to **test**, and then to **production**. To create a release, start by creating a branch (off of `main`) named `/release/{release_name}` (e.g., `/release/2.12`, following the numbering naming convention).

All feature branches for the release should be branched off of the release branch, such as `/release/2.12/ce-123`.

# Deployments

**Dev**

Creating a PR of your feature branch into the release branch will automatically deploy to the **DEV** environment in OpenShift. 

**Test**

Once the PR is approved and merged, it automatically triggers a deployment to the **TEST** environment.

**Prod**

Deployment to Production is a two step process

1) Create a PR to merge the release branch into main.  

2) Once the PR is reviewed and approved launch the 'Release to Production' GitHub action.   This action takes a single parameter, the name of the release branch (e.g. `release/2.12`)

<img width="1320" height="614" alt="image" src="https://github.com/user-attachments/assets/24f8e029-0e26-4ed6-a174-a72a879f3888" />

# Pipeline Visualized
[![nr-ce-pipeline](https://github.com/user-attachments/assets/ae34cf54-d335-4fef-8c30-c737cf373a75)](https://github.com/user-attachments/assets/ae34cf54-d335-4fef-8c30-c737cf373a75)