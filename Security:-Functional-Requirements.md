## Functional Security Requirements

### unverifiedUser

1. Update any user information for themselves
    - name
    - phone
    - texting_ok
    - email

### memberGeneral

1. same as unverifiedUser

### memberProject

1. See the names of the other team members and their
    - name practice area (tells you if they are a designer, researcher, PM, etc.)
    - permission type (tells you their role on the team)
- Converse:
  - Cannot see name, practice area, and permission_type

### practiceLeadProject

1. See a roster for their project team and practice area only
    - name
    - practice_area
    - permission_type
    - contact_info
      - phone
      - texting_ok
      - email
Converse:
    - cannot see contact info for users outside any of their project team / practice areas
    - cannot see any info for users outside of their project
1. Add team members to their project / practice area
Converse:
   - cannot add team members to a different project / practice area they are not assigned
1. Add / promote any team member for the project to their project / practice area
   - cannot add team members to the project / practice area for different project / practice areas
1. Remove a user in their practice area / project area from project / practice area
Converse:
   - Cannot remove a team member from a different project / practice area 

### adminProject

1. Add any user with any practice_area to project
1. Remove any user with any practice_area from project
1. Demote any user with any practice_are on project
1. Promote any user with any practice_are on project
1. See any user on project and all their details: See the following information for all project 1 (website) team members. User 7 (Ralph) should not show up as he is in the project 2 (People Depot).
    - name
    - practice_area
    - permission_type
    - phone
    - texting_ok
    - email

### adminBrigade

1. Look up any user and see their permission history:  Look up user 4 (Alice) and see her organization history
   1. 2023-11-01 onboarded with practice_area 3 (research)
    1. 2023-12-01 joined project 1 (website) as a projectMember with practice_area 3 (research)
    1. 2023-12-30 became practiceLeadProject (research) on project 1 (website)
1. Update a user's email address: Update user 2 (Sarah)'s email address from sarah@something908.com to sarah-hfla@something908.com. This test works for the following fields
    - name
    - phone
    - texting_ok
1. Lookup and update any project data: Update people depot name with a new name, PeopleDepot.

We will not be testing updating the practice_area for a user, since it involves revoking all permission associated with the current practice_area.  Additionally, we have yet to discuss how people can be in multiple practice areas.  This is all out of scope for the current FLS testing