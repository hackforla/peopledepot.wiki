[Terminology](#terminology)

[Functionality](#functionality)
- [User Sign Up](#user-sign-up)
- [People Depot Admin Role](#people-depot-admin-role)
- [App User Roles](#app-user-roles)
- [Example: KnowledgeBase Roles](#example-knowledgebase-roles)

[Technical](#technical)
- [Django Roles and Permissions](#django-roles-and-permissions)
- [People Depot Roles and Permissions](#people-depot-roles-and-permissions)
- [App Specific Roles and Permissions](#app-specific-roles-and-permissions)
- [Log In to HackForLA App (H4LA App) via PeopleDepot](#log-in-to-hackforla-app-h4la-app-via-peopledepot)

# Terminology
# Functionality
## User Sign Up
Users sign themselves up for a People Depot account using either a People Depot sign up form or an app specific form which creates an account in People Depot.  The sign up can connect to single sign on or to People Depot.  Note People Depot does not currently include requirements - this is TBD based on meeting with Bonnie.

## User Sign In
Users sign in using either a People Depot sign up form or an app specific form which creates an account in People Depot.  The sign up can connect to single sign on or to People Depot.  Note People Depot does not currently include requirements - this is TBD based on meeting with Bonnie.

## People Depot Admin Role
Users assigned the people depot app admin role will have admin privileges to all apps.

## App User Roles

Users request a specific role to an app.  By default, roles for an app include admin, maintainer, or viewer, but each app can have additional roles.  Viewer role is required if you have sensitive data that should be restricted to app users. 

- `<app_label>`.admin:
  - view all users
  - view user role assignments for all assignments (PD)
  - assign and deassign app specific roles to users (PD)
  - create, update, and delete all data that is maintained by the app (app specific and PD)
- `<app_label>`.maintainer
  - create, update, and delete all data that is maintained by the app (app specific and PD data used by the app)
- viewer 
  - view all data maintained by the app (app specific and PD)

## Example: KnowledgeBase Roles 
- kb.admin:
  - User role assignment
    - view all users (PD)
    - view user role assignments for all assignments (PD)
    - assign and deassign Knowledgebase roles to users (PD)
  - App data
    - view all users
    - create, update, and delete document records (KB)
    - associate and deassociate users, practice areas, program areas, and technologies to documents (KB / PD for LOVs)
    - create, update, and archive practice areas, program areas, and technologies (PD)
- kb.maintainer
  - App data (see admin)
- kb.viewer 
  - view all documents (KB)
  - view document associations for user, practice areas, program areas, and technologies (PD)

# Technical

## Django Roles and Permissions
PeopleDepot uses Django based security with users, roles, and permissions.  Django also includes security groups are redundant for people depot needs, so only roles will be used.  

## Sign Up Implementation
When signing up for an app, the user will be redirected to the People Depot sign in 

## Sign In Implementation
When signing into an app, the user will be redirected to the People Depot sign in.  The app will use the token to retrieve privileges for the user and to access PeopleDepot data.


## Django / People Depot Roles and Permissions
PeopleDepot uses Django users, roles, and permissions.  Django also includes security groups, which are redundant for people depot needs, so only roles will be used.  

For every model created in PeopleDepot, Django automatically seeds separate roles that grant create, update, delete, and view privileges.  The permission names are in the format `<app label].<operation>_<model name>_privilege`.  For instance, default permissions related to practice_area include: pd.add_practice_area, pd.update_practice_area, pd.delete_practice_area, pd.view_practice_area. 

## App Specific Roles and Permissions
- Custom permissions will be created in PeopleDepot for app specific model permission and other app specific permissions.  
- Roles for each app will be be added to PD with naming convention <app label>.<role>.  Example KnowledgeBase roles: kb.admin, kb.maintainer.  KnowledgeBase does not use kb.read as read privileges to kb data is public.

## Example: KnowledgeBase Roles and Permissions

- PeopleDepot roles will include: kb.admin, kb.maintainer, kb.viewer.
- Example privileges: kb.add_article, kb.update_article, kb.delete_article, kb.view_article, and kb.do_something_special
- Example model role privileges:

| App Owner | Model | Privilege | Granted to | Notes |
|-----------|-------|-----------|------------|-------|
| PD |User|view|`<app_label>`.admin, kb.maintainer||
| PD |User Role, User Role Assignment|Create, View, Delete| `<app_label>`.admin|Question: Should app admins be restricted to create/view/delte only roles specific to the app|
| KB |Article / User Assignment|view|public ||
| KB |Article / User Assignment|create, delete|kb.admin, kb.maintainer|Updates are not applicable to this model|
| PD |Practice Area|view| public||
| KB |Article / Practice Area assignment|view| public||
| KB |Article / Practice Area assignment|create, delete| kb.admin, kb.maintainer|Updates are not applicable for this model|

## Django admin security implementation for KB
Django admin enforces the Django roles and privileges through the UI.  If the user does not have privileges to add for instance, no Add option will be displayed.

## Django Rest API for KB
Any Django Rest API created for KB will need to enforce the role and privilege security in the code for that API.




