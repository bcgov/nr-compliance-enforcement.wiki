# Introduction

There are two methods of deploying to test and production: **releases** and **hotfixes**. A **release** is a planned update containing multiple features and fixes in a sprint. A **hotfix** is employed to fix a bug in production without affecting an ongoing release that may be in test. Both approaches create a new test instance, allowing users to test the hotfix independently of any release in test.

# Hotfix

To create a hotfix, start by branching off the hotfix branch. For example, if there is a Jira issue named `CE-999` that requires a hotfix, create the branch `hotfix/ce-999` in GitHub.

Creating a pull request (PR) for this into the `main` branch will deploy an instance of the hotfix in the **DEV Namespace** in OpenShift. Once ready, you can promote it to test through an approval step in GitHub actions.

Merging the hotfix branch into `main` triggers the request to promote the hotfix to production. This requires an approval step by **Alec**, **Scarlett**, or **Barrett** via GitHub actions.

# Releases

A release is the standard process for promoting features from **dev** to **test**, and then to **production**. To create a release, start by creating a branch (off of `main`) named `/release/{release_name}` (e.g., `/release/orca`, following the animal naming convention).

All feature branches for the release should be branched off of the release branch, such as `/release/orca/ce-123`.

Creating a PR of your feature branch into the release branch will automatically deploy to the **DEV** environment in OpenShift. Once the PR is approved and merged, it triggers a promotion to the **TEST** environment, requiring approval by **Alec**, **Scarlett**, or **Barrett**.

After the promotion to test, a release candidate is queued up for production. Migrating to production requires an authorized person to approve the promotion via GitHub actions.