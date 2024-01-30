This project uses the NRS Object Store and the Common Object Management Service (COMS) API in order to store files in S3 storage.  For more information see:
* https://github.com/bcgov/common-object-management-service/

## Environment Mapping

The following table indicates the mapping that is in place between this application, the object store and the COMS API

| Application Environment | Object Store Bucket | COMS Environment | COMS Buckets                                         |
| ----------------------- | --------------------| ---------------- | ----------------------------------------------------------|
| Dev and Localhost       | cedsde              | dev              | ba17e1f8-b2e9-47ef-b17c-fe3441003c85 (@barrfalk)          |
|                         |                     |                  | dfa6101f-0c43-42d4-8592-c2da2be521be (@afwilcox)          |
|                         |                     |                  | f45a5a7d-ad56-4965-bf5a-cdb4cd045c89 (@marqueone-ps)      |
|                         |                     |                  | afe61496-2439-4f42-8dea-9f97a9cd104a (@cnesmithsalus)     |
|                         |                     |                  | f940c6ce-ff9e-4cd3-a197-5fa928718a83 (@scarlett-truong)   |
|                         |                     |                  | 8fe1d19f-c00e-41f1-8e9d-29db971a72bc (@dmitri-korin-bcps) |
|                         |                     |                  | b105c416-21cd-44fa-8f5b-175d6ca56e93 (OpenShift PRs)      |
| Test                    | cedsts              | test             | d8fbfec3-b3fd-4d53-aa19-11172857150a (OpenShift Test)     |
| Prod                    | TBD                 | prod             | TBD                                  (OpenShift Prod)     |

## Onboarding A New Bucket

To set up a new bucket for use by the application the following requests to the COMS API are required
* PUT /bucket -- Creates the bucket
* PUT /permission/bucket/{bucketId} -- Adds permissions to bucket (optional)

Once complete either the OpenShift secret or the .ENV file for local usage should be updated with the newly created bucketId

Note that the call to grant permission to the bucket requires an internal COMS UserId.   This can be found by calling the COMS method GET /user and supplying valid search criteria.  However a user will only be found if they have have interacted previously with the COMS API.   One way to force an interaction is to have the user log in to BCBox (https://bcgov.github.io/common-service-showcase/services/bcbox.html) in the target environment.