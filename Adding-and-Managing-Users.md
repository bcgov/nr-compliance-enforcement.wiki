## Introduction to adding new users

The current process for adding users to the system is manual.   Portions of this page will eventually be replaced with application functionality. 

There are 3 steps to adding a user to the NatCom application
1. Add to Single Sign-on
2. Add to NatCom Database
3. Add to COMS

## Adding a user to Single Sign-on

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


## Adding a user to NatCom Database

The following tables need to have records inserted:
* person
* officer

`INSERT INTO
  public.person (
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
  public.officer (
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
* Both the person_guid and the officer_guid should be generated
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


## Adding a user to COMS

3. Grant the user access to the coms bucket (see [COMS Section](https://github.com/bcgov/nr-compliance-enforcement/wiki/COMS-Object-Storage)).  Note that users will need to login to the application after step 2 before this step will work.

Note, if adding this to a repeatable flyway script, you should use a hard-coded guid for the person and officer instead of. gen_random_uuid().  This will prevent adding duplicate people/officers to the database.