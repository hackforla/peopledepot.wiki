### Overview

We are planning on including row and field-level security for tables. The required permissions need to be tested before implementation.  Row and field level READ privileges for certain fields and roles will be implemented to prove feasibility.

# Terminology

For viewing

Category A (admin, project admin) - uuid, username, first name, last name, slack id, email, target_skills
Category B - (admin and any team member) - uuid, username, first name, last name, slack id

For updating
Category C (global admin) - first name, last name, slack id, email, target skills
Category D (project admin) - first name, last name, slack id
Category E (user) - username, first name, last name, slack id, email, target_skills
 
### Details
name | test case | requirement 
-- | -- | --
global admin | Can view and update all user info for all users, can create new users, and can de-activate users |.Can CRUD anything | 
project admin | Can view and update all user info for users assigned to the project.  Can not view users not related to a project which they are assigned.  Cannot update users for projects for which they are not a project admin  | Can Read and Update anything related to their assigned project
 | Can read basic user info for users on the same project. Cannot update information.  | Can Read anything related to their project that is visible

### adminProject tests

- website project
  - Wanda is a project admin for website.
  - Zani is a project member for website (and a project team member for website)
  - Winona is a project member for website.
  - Wally is a project member for website
- people depot project
  - Patrick is a project admin for people depot
  - Zani is a project admin for people depot (and memberProject for website)
  - Patti is a project member for people depot
- Garry is a admin global
- Valerie is a verified user (permission type not used in code, same as no permission assignments)


### <a name="view-test-section"/>View Tests
- website project
  - Wanda  is a project admin for website
    - /user api
      - [ ] Wanda can see category A info for website team members Wally
      - [ ] Wanda cannot see Patrick who is only assigned to people depot
  - Zani is an project admin for people depot (and project member for website)
    - /user api
      - [ ] Zani can see category A info for people depot team member Patrick
      - [ ] Zani can see category B info for website team member Wally
      - [ ] Zani should not see category A info that is not in category B
  - Winona MP is a memberProject for website
    - /user 
      - [ ] Winona can see basic info for website team members (Wally) 
      - [ ] Winona can't see sensitive info for website team members, including herself (Winona, Wally)
      - [ ] Winona can't see users who are only assigned to people depot (Patti)  

- Garry AG is admin global
  - [ ] Gary can see all info for all users

- Newbie has no roles
  - [ ] Valerie can't see ant data

### Tasks
- [ ] Write script to populate test data
- [ ] Write View Tests specified in [Wiki](https://github.com/hackforla/peopledepot/wiki/Pilot-for-Row-and-Field-Level-Security-Tests)
- [ ] Implement
