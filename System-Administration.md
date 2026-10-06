# Access to page

The User Administration page is accessed via the side menu in NatSuite

![image](https://github.com/user-attachments/assets/43c575cb-612f-4d22-a951-293551f490ac)

# Adding a User to NatSuite

1. Press the "Add new user button"

![image](https://github.com/user-attachments/assets/0e478dc1-e61f-4d3d-81de-3d8791a0f7b5)

2. Enter the email address of the user you would like to grant access to and press the "Add" button

![image](https://github.com/user-attachments/assets/fae1dcaf-eded-401d-9cf9-845e5ca3283d)

3. (Optional) If the user can't be found check that the email address is correct.  If the email address is correct, they will need to be added to Keycloak.   Click on the link to go to the Common Hosted Single-Sign On (CSS) management app.  This will launch in a new tab.  Only limited number of users have access to add a user to Keycloak.

![image](https://github.com/user-attachments/assets/be0b0b95-ecad-47d3-9a78-bfb1b01ae896)

# Adding a User to Keycloak

1. Log in to the CSS management application

![image](https://github.com/user-attachments/assets/e738b425-a711-4109-9098-da585877b945)

2. Click on the "Assign Users to Roles" tab

![image](https://github.com/user-attachments/assets/918eee78-62ab-4186-87a8-5a5e27932222)

3. !IMPORTANT! Select the desired environment, you will likely want to change this from the default

![image](https://github.com/user-attachments/assets/8af8b2fd-43c5-4375-a08b-5fb1c903a30b)

4. Change the Search type to be email.   You can search based on either first or last name if desired, but an email search is guaranteed to only return one result.

![image](https://github.com/user-attachments/assets/bc177210-f29a-4895-a0bc-a4e0eebd0d8e)

5. Press the button to search, this will return no results, but it's required before you can add the user to keycloak.  Once the second search button is available press it to launch a modal.

![image](https://github.com/user-attachments/assets/dbcf8521-6235-4616-b0a1-80894ddec571)

6. Change the search criteria to email, press the search button and finally press the download icon to download the user to Keycloak.  You can now close this tab and repeat the search performed in Step 2

![image](https://github.com/user-attachments/assets/8ccc9948-9e4b-43d4-a5a6-25dabbff3dc0)


# Adding a Keycloak administrator

As per security best practices that number of people that can add users change roles in the Keycloak administration interface is minimized.   To add a new administrator or temporary member for troubleshooting you will first need to log into Keycloak as per step 1 in the previous section.

1) Click on My Teams:

<img width="1866" height="459" alt="image" src="https://github.com/user-attachments/assets/0ee885ea-8db0-4093-844a-e923bef89abc" />

2) Click on the team "Natsuite Wolverine - Restricted Access"

<img width="1867" height="411" alt="image" src="https://github.com/user-attachments/assets/36a66391-3452-411d-84b3-d3581f928bf4" />

3) Scroll down and click on "Add New Team Members"

<img width="1886" height="466" alt="image" src="https://github.com/user-attachments/assets/4188c672-3c35-4d59-b04b-ea3dd838c27d" />

4) Follow the instructions on the modal to add new members to the team.   Add them as "Admin" if this is a permanent member of the team who should have ability to add new team members in the future.  Add them as "Member" if this is a developer or other temporary member who has been added for troubleshooting / one time configuration.

Team members can be removed from this same screen as will.

!IMPORTANT! Remember to remove temporary members after they have completed their required tasks.