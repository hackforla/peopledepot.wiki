1. Check [this issue](https://github.com/hackforla/peopledepot/issues/25) to find the next table that needs to be created.

   1. Or the [tables spreadsheet](https://docs.google.com/spreadsheets/d/1x_zZ8JLS2hO-zG0jUocOJmX16jh-DF5dccrd_OEGNZ0/edit#gid=1228509670) for rows that don't already have an issue created

   1. Always update the spreadsheet as the single source of truth.

1. Create a new issue using the [Create Table form](https://github.com/hackforla/peopledepot/issues/new?assignees=&labels=feature%3A+table+creation%2Crole%3A+back+end%2Csize%3A+2pt&template=create-table-issue-form.yml&title=Create+Table%3A+%5Bname+of+table%5D)

1. Identify the [table description](https://docs.google.com/spreadsheets/d/1x_zZ8JLS2hO-zG0jUocOJmX16jh-DF5dccrd_OEGNZ0/edit#gid=1228509670)

   ![Identify the description](https://user-images.githubusercontent.com/1160105/184472523-b209e0cc-c8e9-4210-904d-11d7e524c6e3.png)

1. Record the table description

   ![Fill in description](https://user-images.githubusercontent.com/1160105/184472705-1c24fbc9-4425-4729-ae4d-04456bd07b66.png)

1. Identify and copy [data fields](https://docs.google.com/spreadsheets/d/1x_zZ8JLS2hO-zG0jUocOJmX16jh-DF5dccrd_OEGNZ0/edit#gid=1572339087) checkboxes

   ![Copy data fields checkboxes](https://user-images.githubusercontent.com/1160105/184559552-c8252761-9918-4002-9419-2910041a1f78.png)

1. Record data fields

   ![Record data fields](https://user-images.githubusercontent.com/1160105/184472799-0e04514c-35f3-4526-a656-0bbfe4e27db3.png)

1. Identify and copy [associated tables](https://docs.google.com/spreadsheets/d/1x_zZ8JLS2hO-zG0jUocOJmX16jh-DF5dccrd_OEGNZ0/edit#gid=1228509670) checkboxes. Do not worry that it doesn't look right. This is the way it has to be for [this reason](https://stackoverflow.com/questions/59886559/why-does-copying-multi-row-text-from-google-sheets-to-the-instagram-caption-box).

   ![Copy associated tables checkboxes](https://user-images.githubusercontent.com/1160105/184559584-15e1619d-6d80-4adf-94ef-84a1f9cf8cf4.png)

1. Record associated tables

   ![Record associated tables](https://user-images.githubusercontent.com/1160105/184472829-700be668-5917-4beb-81e3-27dc7eceeb56.png)

1. Manually compare data fields with [ERD][ERD] and check off fields in the issue

   1. Note any fields that exists only in the ERD

   ![Examine data fields circled](https://user-images.githubusercontent.com/1160105/184559927-120f0c64-58dc-481b-ade1-34dda3078de4.png)

1. Manually compare associated table with [ERD][ERD] and check off tables in the issue

   1. You will have to **visually trace** all the lines connecting the table to another table. These are the related tables. Sometimes there's no line but there's a FK for the data field, which means it's still a relationship. Please make a note of these since it is missing a line connecting it to the other table.

      1. There are 4 related tables for permission. 3 of the FK (Foreign Keys) reference the same user table.
         ![2022-09-07 12 58 01 lucid app 22d7f662de93](https://user-images.githubusercontent.com/1160105/188991609-308775df-63aa-477d-97bf-90134daf174c.png)


      1. See also how permission_type has 1-to-many relationships with permission and permission_history. Same for the role table. Think of the cross end as a "1", and the chicken feet end as "many".
         ![2022-09-07 14 53 24 lucid app 5eddaf669c49](https://user-images.githubusercontent.com/1160105/188991621-dc8cad27-a570-447f-9607-2fa5d607811b.png)

   1. Note any tables that exist only in the ERD

   ![Examine associated tables circled](https://user-images.githubusercontent.com/1160105/184559938-9ea6a467-884f-4bce-84a4-43ed56774cdc.png)

[ERD]: https://lucid.app/lucidchart/ac2f3e81-00d2-4257-b1fc-266d7f0a4cbe/view?page=0_0#
