# Acronyms
- Knowledgebase - KB
- People Depot - PD
- Meta document records - MDR

# Overview
The KB system maintains meta data about documents in MDRs.  There are two ways KB uses PD data.

User and security is set up in PD.  A KB MDR can be associated with users, practice areas, program areas, and tools, all maintained by PD.

# Functionality

## User Sign Up
Users signing themselves up through KB will first sign up through SSO.  Information provided during sign up will populate the PD users table which is then replicated to PD.  During the sign up, the user will be prompted for level of access they require - admin, maintainer, or view.  This will generate a request in PD and will be approved by a PD or KB administrator.

## User Sign In
After a user has signed up and admin, maintain, or view access granted, a user can sign into KB.  Users signing into KB will sign in using SSO.  The user will be able to view, update, create, and delete KB document metadata stored in a KB data table.  The document record can be associated with PD data including users, practice areas, program areas, technologies, and tools.

- kb.admin:
  - User role assignment
    - view all users (PD)
    - view all practice areas, program 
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
  - view all MDRs (KB)
  - view document associations for user, practice areas, program areas, and tools (KB /PD)


# Technical

## GitHub Issues for PD
- New table: user role requests.
  - Table
    - foreign key to user and role. 
    - reason
    - status (pending, approved, rejected)
    - response
  - UI: user screen should show user role requests for the selected user
- Populate user role if role request is approved
- Log of data changes for Practice Area, Program Area, Users, Roles, Permissions, User Roles and Tools.
- Web hook to. notify subscribers of changes
- Prevent hard delete of Practice Area, Program Area, User, and Tools.

## Data Replication
Using Django web hooks, shared PD data will be replicated to the KB database.  Except for KB related role assignments, data will be read only to admins.  KB users will be able to maintain or view data using the Django admin screen.

NOTE: Another option is to create an app that uses the KB API when access to the data is required.  The replication option was selected because Django Admin cannot use APIs to access data.  

## Django Roles and Permissions
KB uses Django based security with users, roless, and permissions.  

## Sign Up Implementation
When signing up for an app, the user will be redirected to the SSO for PD.

## Sign In Implementation
When signing into an app, the user will be redirected to the SSO for PD.  The app will use the token to retrieve privileges for the user and to access replicated PDP data.


## Example: KnowledgeBase Roles and Permissions

- People Depot roles will include: kb.admin, kb.maintainer, kb.viewer.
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




