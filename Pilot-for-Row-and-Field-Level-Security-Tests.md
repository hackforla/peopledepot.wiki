### Overview

We are planning on including row and field-level security for tables. The required permissions need to be tested before implementation.  Row and field level READ privileges for certain fields and roles will be implemented to prove feasibility.

### Details
name | test case | requirement 
-- | -- | --
globalAdmin | Can view and update all user info for all users, can create new users, and can de-activate users |.Can CRUD anything | 
adminProject | Can view and update all user info for users assigned to the project.  Can not view users not related to a project which they are assigned.  Cannot update users for projects for which they are not a project admin  | Can Read and Update anything related to their assigned project
memberProject | Can read basic user info for users on the same project. Cannot update information.  | Can Read anything related to their project that is visible

### adminProject tests

- website project
  - Wanda  AP is an adminProject for website.
  - Zani is a member Project for website (and teamProject for website)
  - Winona MP is a memberProject for website.
  - Wally MP is a memberProject for website
- people depot project
  - Patrick AP is an AdminProject for people depot
  - Zani is an adminProject for people depot (and memberProject for website)
  - Patti MP is a member project for people depot
  - Perry MP is a member project for people depot
- Garry AG is admin global
- Newbie has no roles


### <a name="view-test-section"/>View Tests
- website project
  - Wanda  AP is an adminProject for website
    - /user api
      - [ ] Wanda can see all info for website team members Zani and Wally
      - [ ] Wanda cannot see user Patrick who is only assigned to people depot
    - /user/<uuid> and /user/username=<username>
      - [ ] should get all info for Winona who is on same team
      - [ ] should not get Patrick who is on a different team
  - Zani is an adminProject for people depot (and MemberProject for website)
    - /user api
      - [ ] Zani can see all info for people depot team member Patrick
      - [ ] Zani can see basic info for website team member Wally
      - [ ] Zani should not see sensitive info for website team member Wally
    - /user/<uuid> and /user/username=<username>
      - [ ] Zani can see all info for people depot team member Patrick
      - [ ] Zani can see basic info for website team member Wally
      - [ ] Zani should not see sensitive info for website team member Wally
  - Winona MP is a memberProject for website
    - /user 
      - [ ] Winona can see basic info for website team members (Wally) 
      - [ ] Winona can't see sensitive info for website team members, including herself (Winona, Wally)
      - [ ] Winona can't see users who are only assigned to people depot (Patti) 
    - /user/<uuid> and /user/username=<username>
      - [ ] Winona can see basic info for website team members (Wally) 
      - [ ] Winona can't see sensitive info for website team members, including herself (Winona, Wally)
      - [ ] Winona can't see users who are only assigned to people depot (Patti) 


- Garry AG is admin global
  - [ ] Gary can see all info for all users
- Newbie has no roles
  - [ ] Newbie can see all data for themselves
  - [ ] Newbie can't see other information

### Tasks
- [ ] Write script to populate test data
- [ ] Write View Tests specified in [Wiki](https://github.com/hackforla/peopledepot/wiki/Pilot-for-Row-and-Field-Level-Security-Tests)
- [ ] Implement
