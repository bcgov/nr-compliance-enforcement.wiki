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

2. Insert the user into the database

```
WITH inserted AS (
  INSERT INTO public.person
  (person_guid, first_name, middle_name_1, middle_name_2, last_name, create_user_id, create_utc_timestamp, update_user_id, update_utc_timestamp)
  VALUES(gen_random_uuid(), 'Frodo', NULL, NULL, 'Baggins', 'FLYWAY', now(), 'FLYWAY', now())
  ON CONFLICT DO NOTHING
  RETURNING person_guid
)
INSERT INTO public.officer
(officer_guid, user_id, create_user_id, create_utc_timestamp, update_user_id, update_utc_timestamp, person_guid, office_guid)
SELECT gen_random_uuid(), 'FBAGGINS', 'FLYWAY', now(), 'FLYWAY', now(), person_guid, '<insert office guid here>'::uuid
FROM inserted
ON CONFLICT DO NOTHING;
```

3. Grant the user access to the coms bucket (see [COMS Section](https://github.com/bcgov/nr-compliance-enforcement/wiki/COMS-Object-Storage)).  Note that users will need to login to the application after step 2 before this step will work.

Note, if adding this to a repeatable flyway script, you should use a hard-coded guid for the person and officer instead of. gen_random_uuid().  This will prevent adding duplicate people/officers to the database.