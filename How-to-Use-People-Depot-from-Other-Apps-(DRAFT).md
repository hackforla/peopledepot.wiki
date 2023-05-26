[Terminology](https://github.com/hackforla/peopledepot/wiki/How-to-Use-People-Depot-from-Other-Apps-(DRAFT)#terminology)

[Functionality](https://github.com/hackforla/peopledepot/wiki/How-to-Use-People-Depot-from-Other-Apps-(DRAFT)#functionality)

- [User Sign Up](https://github.com/hackforla/peopledepot/wiki/How-to-Use-People-Depot-from-Other-Apps-(DRAFT)#user-sign-up)

- [App User Roles](https://github.com/hackforla/peopledepot/wiki/How-to-Use-People-Depot-from-Other-Apps-(DRAFT)#app-user-roles)

- [People Depot Admin Role](https://github.com/hackforla/peopledepot/wiki/How-to-Use-People-Depot-from-Other-Apps-(DRAFT)#people-depot-admin-role)

- [Example: KnowledgeBase Roles](https://github.com/hackforla/peopledepot/wiki/How-to-Use-People-Depot-from-Other-Apps-(DRAFT)#example-knowledgebase-roles)

[Technical](https://github.com/hackforla/peopledepot/wiki/How-to-Use-People-Depot-from-Other-Apps-(DRAFT)#technical)
- [Django Roles and Permissions](https://github.com/hackforla/peopledepot/wiki/How-to-Use-People-Depot-from-Other-Apps-(DRAFT)#django-roles-and-permissions)
- [People Depot Roles and Permissions](https://github.com/hackforla/peopledepot/wiki/How-to-Use-People-Depot-from-Other-Apps-(DRAFT)#people-depot-roles-and-permissions)
- [App Specific Roles and Permissions](https://github.com/hackforla/peopledepot/wiki/How-to-Use-People-Depot-from-Other-Apps-(DRAFT)#app-specific-roles-and-permissions)
- [Log In to HackForLA App (H4LA App) via PeopleDepot](https://github.com/hackforla/peopledepot/wiki/How-to-Use-People-Depot-from-Other-Apps-(DRAFT)#log-in-to-hackforla-app-h4la-app-via-peopledepot)


# Terminology
# Functionality
## User Sign Up
Users sign themselves up for a generic People Depot account using either a custom built form provided by the app or a People Depot sign up form.

## App User Roles

Users request a specific role to an app.  By default, roles for an app include admin, maintainer, or viewer, but each app can have additional roles.  Viewer role is required if you have sensitive data that should be restricted to app users. 

- admin:
  - view all users
  - view user role assignments for all assignments (PD)
  - assign and deassign app specific roles to users (PD)
  - create, update, and delete all data that is maintained by the app (app specific and PD)
- maintainer
  - create, update, and delete all data that is maintained by the app (app specific and PD)
- viewer 
  - view all data maintained by the app (app specific and DP)

## People Depot Admin Role
Users assigned the people depot app admin role will have admin privileges to all apps.

## Example: KnowledgeBase Roles 
- admin:
  - User role assignment
    - view all users (PD)
    - view user role assignments for all assignments (PD)
    - assign and deassign Knowledgebase roles to users (PD)
  - App data
    - view all users
    - create, update, and delete document records (KB)
    - associate and deassociate users, practice areas, program areas, and technologies to documents (KB / PD for LOVs)
    - create, update, and archive practice areas, program areas, and technologies (PD)
- maintainer
  - App data (see admin)
- viewer 
  - view all documents (KB)
  - view document associations for user, practice areas, program areas, and technologies (PD)

# Technical

## Django Roles and Permissions
PeopleDepot uses Django based security with users, roles, and permissions.  Django also includes security groups are redundant for people depot needs, so only roles will be used.  

## People Depot Roles and Permissions
For every model created in PeopleDepot, Django automatically seeds separate roles that grant create, update, delete, and view privileges.  The permission names are in the format `<app label].<operation>_<model name>_privilege`.  For instance, default permissions related to practice_area include: pd.add_practice_area, pd.update_practice_area, pd.delete_practice_area, pd.view_practice_area. 

## App Specific Roles and Permissions
- Custom permissions will be created in PeopleDepot for app specific model permission and other app specific permissions.  Example app specific permissions: kb.add_document, kb.update_document, kb.delete_document, kb.view_document, and kb.do_something_special
- Roles for each app will be be added to PD with naming convention <app label>.<role>.  
- APIs:

| App Owner | Model | Privilege | Granted to | Notes |
|-----------|-------|-----------|------------|-------|
| PD |User|view|`<app_label>`.admin, kb.maintainer||
| PD |User Role, User Role Assignment|Create, View, Delete| `<app_label>`.admin|Question: Should app admins be restricted to create/view/delte only roles specific to the app|
| KB |Article / User Assignment|view|public ||
| KB |Article / User Assignment|create, delete|Updates are not applicable to this model|| PD |Practice Area|view|public||
| KB |Article / Practice Area assignment|view| public||
| KB |Article / Practice Area assignment|create, delete| kb.admin, kb.maintainer|Updates are not applicable for this model|


## Log In to HackForLA App (H4LA App) via PeopleDepot




