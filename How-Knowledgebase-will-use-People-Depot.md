# Acronyms
- Knowledgebase - KB
- People Depot - PD
- Meta document records - MDR

# Overview
The KB system maintains meta data about documents in MDRs.  There are two ways KB uses PD data:
   - User and security is set up in PD.  
   - A MDR can be associated with users, practice areas, program areas, and tools, all maintained by PD.  A MDR can also be associated with a phase and with one or more technologies, both maintained by KB.

# Functionality
When accessing the KB system, users can choose to sign up, sign in, or skip with view only access to PD data.  

## User Sign Up

Users signing themselves up through KB will be directed to SSO.  Information provided during sign up will populate both the KB and PD users table.  During the sign up, the user will be prompted to select either admin or maintainer for requested level of access for PD.  This will generate a request in PD and will be approved by a PD or KB administrator.  Once the request is approved, the user will be assigned the appropriate role which is then replicated to KB.

## User Sign In 

User sign in will sign in through SSO.  Any KB roles associated with the user will be gathered.

## User Skipping Sign In
Users choosing to skip sign in will have view only access to PD.

## Privileges
Anonymous users or users with no KB role will be able to view all data used by PD except user information.  Viewers will be restricted to seeing author info for users assigned as an author to a PDR.

Users with Maintainer role will be able to
- view all data as above, 
- create, update, and archive/delete MDRs and associations to the MDRs.  
- view author info for all users
- create, update, and archive/delete technologies and phases

Admin will be able to do all above as well as maintain requests and roles for users.  

The above is detailed in the below table.

| Category | Privilege | Admin | Maintainer | Viewer |
|-----|-----|----|-----|-----|
| User role assignment | View author related info for all users (PD) | X | X | |
|| View, approve, and disapprove requests for KB role (PD) | X | | |
|| Assign and de-assign KB roles (PD) | X |||
| Update App Data| View author related info for all users (PD) | X | X | |
|| View all practice areas, program areas and tools (PD) | X | X | X |
|| Create, update, and archive MDRs (PD) | X | X | X |
|| Associate and de-associate users, practice areas, program areas, and technologies (KB, PD) | X | X ||
|| Create, update, and archive tools and phases (PD) | X | X | X |
|| View MDRs and associations for the MDRs (KB, PD) | X | X | X |
| View App Data | View MDR and details of associations for the MDRs (KB, PD) |  X | X | X |
|| View author info of users associated with an MDR (PD) | X | X | X |
|| View practice areas, program areas, and technologies (PD) | X | X | X |
|| View phases and tools | X | X | X |

## Change Password
Users can change password in the KB app which will change the password in PD.  Password will not be stored in PD.

# Technical

## Data Replication
When KB is installed, any data in KB will be replicated to PD.  Using Django web hooks, shared PD data will be replicated real time to the KB database.  Replicated data will be read only.  KB users will be able to maintain or view non-PD data using the Django admin screen.

NOTE: Another option is to create an app that uses the KB API when access to the data is required.  The replication option was selected because Django Admin cannot use APIs to access data and it is a very convenient UI.  The data replication option also makes it easier to use the app for a standalone system. 

## Django Roles / Groups and Permissions
KB uses Django Admin to enforce security.  The security is currently based on users, groups, and permissions.  In the future, security will be based on roles instead of groups.  A user will be assigned one or more roles.   A role is associated with permissions.  A user's security is based on all the permissions for all the user's roles.

## Roles vs Groups
Django Roles and Groups work the same.  Both roles and groups are associated with permissions and users, so both are good for controlling privilege.  The concept of "roles" is based on what role do they have in regards to the database.  A group is a more generic concept that applies to the physical world, likes "teachers" or "students".

Groups are enabled out of the box.  PD will be configured to disable groups and enable roles.

## Sign Up Implementation
When signing up for an app, the user will be redirected to the SSO for PD.

## Sign In Implementation
When signing into an app, the user will be redirected to the SSO for PD.  PD will retrieve the roles which are replicated from KB to PD.

## Example: KnowledgeBase Roles and Permissions

- People Depot roles will include: kb.admin and kb.maintainer, kb.viewer.
- Example privileges: kb.add_article, kb.update_article, kb.delete_article, kb.view_article, and kb.do_something_special
- Example model role privileges:

| App Owner | Model | Role | Gransted to | Notes |
|-----------|-------|-----------|------------|-------|
| PD |User|view|`<app_label>`.admin, kb.maintainer||
| PD |User Role, User Role Assignment|Create, View, Delete| `<app_label>`.admin|Question: Should app admins be restricted to create/view/delte only roles specific to the app|
| KB |Article / User Assignment|view|public ||
| KB |Article / User Assignment|create, delete|kb.admin, kb.maintainer|Updates are not applicable to this model|
| PD |Practice Area|view| public||
| KB |Article / Practice Area assignment|view| public||
| KB |Article / Practice Area assignment|create, delete| kb.admin, kb.maintainer|Updates are not applicable for this model|

## Django admin security implementation for KB
Django admin enforces the Django roles and privileges through the UI.  For example, if the user does not have privileges to add, no Add option will be displayed.  A new view will be created

## Django Rest API for KB
Any Django Rest API created for KB will need to enforce the functional security.




