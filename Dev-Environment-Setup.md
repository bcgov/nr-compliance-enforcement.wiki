# Getting Started

2. Checkout Code from [GitHub](https://github.com/bcgov/nr-compliance-enforcement/)
3. Open Project in VSCode
4. Add .env files to the backend, backend-cm, frontend, and webeoc folders [(env files)](https://github.com/bcgov/nr-compliance-enforcement/wiki/
Environment-Variables)*
5. Run the command `docker compose up database migration-complaint migration-complaint-outcome migration-investigation migration-inspection migration-shared frontend backend backend-cm nats webeoc`.  This will start the database, flyway migrations, both backends, frontend, nats (for webeoc messaging) and webeoc (for grabbing new complaints from webeoc).  Note that in development you probably just want to docker compose the database, migrations, webeoc, and nats containers.  Then start the backend and frontend for automatic deployments by issuing `npm start` from the backend folder and then the same from the frontend folder.

## Add yourself to single sign-on

1. Navigate to Common Hosted Single Sign-on (CSS): https://bcgov.github.io/sso-requests.  

2.  Ensure the Compliance and Enforcement project is selected if you have access to multiple SSO Integrations

![image](https://github.com/user-attachments/assets/db60c7a1-8c8b-442c-a2ce-6fc4e0f06ee3)

3. Click on the "Assign Users to Roles" tab and ensure the correct environment is selected.  Perform a search for the user.

![image](https://github.com/user-attachments/assets/456955ab-e24e-4fea-bce4-66ede207733f)

4. (Optional) If the user cannot be found, click on the "Search in IDIM Web Service Lookup" button

![image](https://github.com/user-attachments/assets/35186274-8d7c-433f-a022-00b86aeaaa52)

5. (Optional) Search for the desired user and press the download button to add them to Single Sign-On

![image](https://github.com/user-attachments/assets/b19c1b01-8f2b-46aa-bfb6-8ad174b77147)

6. Click on the User and assign them a role from the dropdown.  See [Roles](https://github.com/bcgov/nr-compliance-enforcement/wiki/Roles) for more information about roles

![image](https://github.com/user-attachments/assets/9db545c5-0491-45e7-a1a6-b1aed33395cb)

## Add yourself to the NatSuite Database

The following tables need to have records inserted:
* person
* officer

`INSERT INTO
  complaint.person (
    person_guid,
    first_name,
    middle_name_1,
    middle_name_2,
    last_name,
    create_user_id,
    create_utc_timestamp,
    update_user_id,
    update_utc_timestamp
  )
VALUES
  (
    '6fd73cad-cbc7-49f1-888a-b24dc8abd824'::uuid,
    'Frodo',
    NULL,
    NULL,
    'Baggins',
    'FLYWAY',
    '2023-06-29 22:16:16.754',
    'FLYWAY',
    '2023-06-29 22:16:16.754'
  ) ON CONFLICT
DO NOTHING;`

`INSERT INTO
  complaint.officer (
    officer_guid,
    user_id,
    create_user_id,
    create_utc_timestamp,
    update_user_id,
    update_utc_timestamp,
    person_guid,
    office_guid,
    auth_user_guid
  )
VALUES
  (
    'efcbaae4-505b-4db3-b036-7ec8b8dd8c6d'::uuid,
    'FBAGGINS',
    'FLYWAY',
    '2023-06-29 22:16:16.754',
    'FLYWAY',
    '2023-06-29 22:16:16.754',
    '6fd73cad-cbc7-49f1-888a-b24dc8abd824'::uuid,
    'c3d8519c-73cb-48a1-8058-358883d5ef4f'::uuid,
    'ef0bc810-58a7-4080-ad7a-b5bbdd0d2efe'::uuid
  ) ON CONFLICT
DO NOTHING;`

Important Notes:
* Both the person_guid and the officer_guid should **NOT** be generated via a database function to avoid duplicate data being inserted.   
* The following fields are required:
    * person.person_guid
    * person.first_name
    * person.last_name
    * person.create_user_id
    * person.create_utc_timestamp
    * officer.officer_guid
    * officer.user_id
    * officer.create_user_id
    * officer.create_utc_timestamp
    * officer.person_guid
    * officer.auth_user_guid
* officer.person_guid must match person.person_guid
* officer.office_guid:
    * Is required for COS users and should correspond to the entry in the office table that represents the community they are assigned to.   
    * For CEEB users this value should be null.
    * For production support staff that are not COS or CEEB users the COSHQ office can be used, or the value can be null.
* the value used for officer.auth_user_guid is their IDIR guid and can be found from Single Sign-On page described in the previous section.  After searching (and possibly importing) the user, click the eye icon to bring up their details and find the guid

![image](https://github.com/user-attachments/assets/3852a287-47c6-4aca-834d-9c480f23269f)
![image](https://github.com/user-attachments/assets/20ca54e0-fa09-4eb4-9d54-019428bf4d15)

## Add yourself to COMS

See [COMS Section](https://github.com/bcgov/nr-compliance-enforcement/wiki/COMS-Object-Storage)).  For more information on COMS and buckets.

The following COMS API calls are required to setup a user:

* GET /user -- Find their internal COMS user GUID.  This will not return any data until COMS "knows" about the user.  In other words, the user has to log into NatSuite first for this search to return any data.   The following parameters are recommended.
    * lastName - the last name of the user you wish to search
    * firstName (optional) - the first name of the user you with to search

This will return data that looks like this - the key information you need for this call is the UserId:

`[
    {
        _**"userId": "9be98a83-1057-4559-bb50-cae5ce07ae40",**_
        "identityId": "D1691F96AC544D8A86834318E21151FA",
        "idp": "idir",
        "username": "d1691f96ac544d8a86834318e21151fa@idir",
        "email": "alec.wilcox@gov.bc.ca",
        "firstName": "Alec",
        "fullName": "Wilcox, Alec MOTI:EX",
        "lastName": "Wilcox",
        "active": true,
        "createdBy": "00000000-0000-0000-0000-000000000000",
        "createdAt": "2024-03-14T18:53:46.045Z",
        "updatedBy": null,
        "updatedAt": null
    }]`


* PUT /permission/bucket/{bucketId} -- Adds permissions to bucket.  The following parameters are required in array form.
   * userId - The COMS Unique User GUID from the previous call
   * permcode - READ for read only users or READ, CREATE, UPDATE, DELETE for other users.

Here is a sample input:

`[
    {
    "userId": "87cd57d6-ab60-4ff3-83e9-8b20505fe30d",
    "permCode": "READ"
    },
    {
    "userId": "87cd57d6-ab60-4ff3-83e9-8b20505fe30d",
    "permCode": "CREATE"
    },
    {
    "userId": "87cd57d6-ab60-4ff3-83e9-8b20505fe30d",
    "permCode": "UPDATE"
    },
    {
    "userId": "87cd57d6-ab60-4ff3-83e9-8b20505fe30d",
    "permCode": "DELETE "
    }
]`

# GraphQL Playground

Useful in development environment for backend-cm.  Go to [http://localhost:3003/graphql](http://localhost:3003/graphql), and you can run queries.

e.g.

`query {
  users {
    id
    name
    email
  }
}
`
