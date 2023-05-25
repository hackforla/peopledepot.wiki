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
PeopleDepot uses Django based security.  Django security is based on users, roles, groups, and permissions.  Groups and roles are redundant for people depot needs, so only roles will be used.  For every model created in PeopleDepot, Django automatically seeds separate roles that grant create, update, delete, and view privileges.  The role names are standardized to indicate the permission.  

## App
- Roles for each app will be be seeded or added to PD with naming convention <app label>.<role>.  
- APIs:
  - User API will allow users with admin role to view users
  - User role assignment API will allow users with an admin role for any app to associate and deassociate roles from users
  - Based on app privilege requirements for specific apps, each app specific role will be granted the table privileges required by that app.

## Log In to HackForLA App (H4LA App) via PeopleDepot




