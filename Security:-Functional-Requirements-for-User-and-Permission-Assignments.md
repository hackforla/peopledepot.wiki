## Functional Security Requirements

### Field Categorization
Fields for user fall into three categories: system, update privileged, and other.  For a list of these fields, see [Appendix A](#userfields).
- System fields are derived either at the time of updating or creating a record and are not directly updateable.
- Update privileged fields are fields that only a global admin can update.
- Other fields are any other field.


### Unverified User (Flag)
- View User: All user fields for themselves
- Update User: Only non-update privileged fields for themselves and fields with a +
- Create: Yes, for themselves only
- Delete: No
- Assign Project Role: No
- De-assign Project Role: No

### Verified User (General Member?)
- Same as unverified user
- Note: Other systems will use this to grant access.  User will use email to request to be assigned to a project, which is part of VRMS.

### Project Member
- View User: All fields for all users on the same project - corrected
- Update User: Only non-update privileged fields for themselves
- Create: No
- Delete: No
- Assign Privilege: No
- De-assign Privilege: Only themselves

### Project Practice Area Lead
- View User: All fields for all users on the same project
- Update User: Non-update privileged fields for all users on the same project and practice area for which they are a lead
- Create: No
- Delete: No
- Assign Permission: Can assign any user to the project and practice area for which tye are a lead, even users not on their project.  See [Appendix B](#viewassignuser) for more details on user list.
- De-assign Project: Can de-assign any user that is assigned to the project and practice area for which they are a lead 

### Project Admin
- View User: All fields for all users on the same project
- Update User: All non-update privileged fields for all users on the same project for which they are an admin
- Create: No
- Delete: No
- Assign Permission: Can assign any active user to the project and practice area for which they are a lead, even users not on their project.  See [Appendix B](#viewassignuser) for more details on user list.
- De-assign Permission: Can de-assign any user that is assigned to the project and practice area for which they are a lead 

### Global Admin
Can do everything, including create, update, delete and de-activate users , and assign or deassign any permission.  Can update all fields except cannot directly update system fields.

<a name="userfields"></a>
### Appendix A - User fields

#### System
- last_login
- uuid
- created_at
- updated_at

#### Global Admin Update
is_superuser (global admin)
is_active
is_staff (has pd menu access)
is_verified
username
cognito_username
current_job_title
target_job_title
intake_skills (previously current_skills)
intake_target_skills (previously target_skills)

#### Fields global admin and user can update for self 
current_skills
target_skills

#### Fields users can specify when created but cannot update:
- intake_skills (previously current_skills)
- intake_target_skills (previously target_skills)

<a name="practiceview"></a>
Practice View (or self or higher)

- gmail
- preferred_email
- phone
- texting_ok

#### Fields that global admin and users can update themselves:
- current_skills
- target_skills
- *phone
- *texting_ok
- *gmail
- *preferred_email
- +non-priviledged fields

Non-privileged fields
- first_name
- last_name
- linkedin_account
- github_handle
- slack_id
- time_zone
- current_skills
- target_skills
```
<a name="viewassignuser"></a>
### Appendix B - View Users to Assign Permission
Users that can assign user permissions can see first name, last name, user name, and permission assignments for all active users.