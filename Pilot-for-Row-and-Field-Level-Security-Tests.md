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
  - Zani is an adminProject for website (and MemberProject for peopledepot)
  - Winona MP is a memberProject for website.
  - Wally MP is a memberProject for website
- people depot project
  - Patrick AP is an AdminProject for people depot
  - Zani is a MemberProject for people depot (and adminProject for website)
  - Patti MP is a member project for people depot
  - Perry MP is a member project for people depot
- Garry AG is admin global
- Newbie has no roles


### <a name="view-test-section"/>View Tests
- website project
  - Wanda  AP is an adminProject for website
    - [ ] Wanda can see all info for website team members (Wanda, Zani, Winona, and Wally)
    - [ ] Wanda cannot see users who are only assigned to people depot (Patrick and Patti)
  - Zani is an adminProject for website (and MemberProject for peopledepot)
    - [ ] Zani can see all info for website team members (Zani, Winona, and Wally)
    - [ ] Zani can see basic info for people depot team members (Patrick and Patti)
  - Winona MP is a memberProject for website 
    - [ ] Winona can see basic info for website team members (Wanda, Zani, Winona, and Wally) 
    - [ ] Winona can't see sensitive info for website team members (Wanda, Zani, Winona, and Wally)
    - [ ] Wanda can't see users who are only assigned to people depot (Patrick and Patti) 

- Garry AG is admin global
  - [ ] Gary can see all info for all users
- Newbie has no roles
  - [ ] Newbie can see all data for themselves
  - [ ] Newbie can't see other information

### Tasks
- [ ] Write script to populate test data
- [ ] Write View Tests specified in [Wiki](https://github.com/hackforla/peopledepot/wiki/Pilot-for-Row-and-Field-Level-Security-Tests)
- [ ] Implement
