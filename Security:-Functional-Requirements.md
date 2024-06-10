## Functional Security Requirements

### System Fields
The following fields are not updateable:

For a list of updateable fields, see:

All users can view and update iany fields about themselves uaing /me

### Unverified User (Flag)
- View User: Only themselves
- Update User: Only themselves
- Create: No
- Delete: No
- Assign Project Role: No
- De-assign Project Role: No

### Verified User (General Member?)

Same as unverified user:
- View User: Only themselves
- Update User: Only themselves
- Create: No
- Delete: No
- Assign Permission: No
- De-assign Permission: No

Additionally
- Request: Additionally, can request to be assigned a role to a project - how??


### Project Member

- View User: All fields for all users on the same project
- Update User: Only themselves
- Create: No
- Delete: No
- Assign Privilege: No
- De-assign Privilege: Only temselves

### Project Practice Area Lead

- View User: All fields for all users on the same project
- Update User: All fields for all users on the same project and practice area for which they are a lead
- Create: No
- Delete: No
- Assign Permission: Can assign any user to the project and practice area for which tye are a lead, even users not on their project??.  See Appendix B for more details on user list.
- De-assign Project: Can de-assign any user that is assigned to the project and practice area for which they are a lead 

### Project Admin (or Project Lead??)
- View User: All fields for all users on the same project
- Update User: All fields for all users on the same project for which they are an admin
- Create: No
- Delete: No
- Assign Permission: Can assign any active user to the project and practice area for which they are a lead, even users not on their project?.
- De-assign Permission: Can de-assign any user that is assigned to the project and practice area for which they are a lead 

### Global Admin
Can do everything, including create, update, delete and de-activate users , and assign or deassign any permission.

### Appendix A - User fields
```
System
======
last_login
uuid
created_at
updated_at

Global Admin Update
===================
is_superuser (global admin)
is_active
is_staff (has pd menu access)
is_verified
username

Other
=====
email
first_name
last_name
gmail
preferred_email
current_job_title
target_job_title
current_skills
target_skills
linkedin_account
github_handle
slack_id
phone
texting_ok
time_zone

### Appendix B - View Users to Assign Permission
Users that can assign user permissions can see first name, last name, user name, and permission assignments for all active users.