# File Permissions

In this mini lab assignment we learn to create users, create groups, and assign each of them permissions.

***

## Creating Users

Use this command to add a user: `useradd name`

**not required but will have 99% of the time**

Use this command to set a password: `passwd name`

***

## Creating Groups

To add a group use the command: `groupadd name`

***

## Assigning directories to the group

This part of the assignment uses the chgrp command. 

`chgrp group directory`

***

## Changing Permissions of a file, directory, etc

This command is what changes the read, write, and execute permissions for the file, directory, etc for owners, groups, and public.

`Chmod [rwx octal value or letters] [file, directory, etc]`

This link can help learn what each code is for the different permissions

https://chmod-calculator.com/

***
### Making a user the owner of a file

the chown command is used to make a user the owner of a file.

`chown [user] [file]`

***
### listing out the directories to see permissions

ls -l for long list
ls -ld for long list of directories 


