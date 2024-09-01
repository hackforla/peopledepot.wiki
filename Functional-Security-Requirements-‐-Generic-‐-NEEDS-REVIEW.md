Note: Specific security related to user, project, practice area, and related tables is detailed else where.

- Create - A superuser can create anything except permission types.  The code uses values from permission types won't understand newly added permission types.  If the code expects specific values for other tables, these should also be restricted.
- Delete - Every table needs an is_active flag that is checked that is used when a record needs to be "deleted".  A global admin can delete anything.    