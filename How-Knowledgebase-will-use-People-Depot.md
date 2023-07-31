# Acronyms
- Knowledgebase - KB
- People Depot - PD
- Meta document records - MDR

# Overview
The KB system maintains meta data about documents in MDRs and associations of the MDR with PD and KB specific data.  The KB data includes
- Users (authors)
- Practice Area
- Program Area
TBD if this is PD data:
- Technologies
- Tools

KB also maintains a list of phases that can be assigned to a meta document record (MDR).




# Functionality

## Data Sharing
KB will replicate a local copy of the shared PD data.  KB maintainers will use the Django Admin UI to make changes to non-shared data.  Another option is to create an app that uses the KB API when access to the data is required.  The replication option was selected because Django Admin cannot use APIs to access data.  

The replicated data will be read only from the KB Django Admin UI.  Using web hooks, any shared data changes in PD will replicate to PD.

## User Sign Up
Users signing themselves up through KB will first sign up through SSO.  Information provided during sign up will populate the PD users table which is then replicated to PD.  During the sign up, the user will be prompted for level of access they require - admin, maintainer, or view.  This will generate a request in PD and will be approved by a PD or KB administrator.

## User Sign In
After a user has signed up and admin, maintain, or view access granted, a user can sign into KB.  Users signing into KB will sign in using SSO.  The user will be able to view, update, create, and delete KB document metadata stored in a KB data table.  The document record can be associated with PD data including users, practice areas, program areas, technologies, and tools.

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

## Django Groups and Permissions
PeopleDepot uses Django based security with users, groups, and permissions.  A Django group can be thought of as a role or access level.  Django also has roles, which are very similar to groups, but are not provided by default.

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
Django admin enforces the Django roles and privileges through the UI.  For example, if the user does not have privileges to add, no Add option will be displayed.

## Django Rest API for KB
Any Django Rest API created for KB will need to enforce the role and privilege security in the code for that API.




