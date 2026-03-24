# fedora-user-group-management
## Overview
This project demonstrates basic user management in Linux using Fedora.

## Step 1 - Attempt to create user with group
Command:
'sudo useradd -m -g testgroup -s /bin/bash teacher'
Result:
Error: group'testgroup' does not exists.
! [Step 1](step1.jpg)

## Step 2 - check user before creation
Command:
'id testuser'
Result:
The user did not exist yet.
![Step 2] (step2.jpg)

## Step 3 - Create user
Command:
'sudo useradd testuser'
Result:
User created sucessfully.
![Step 3](step3.jpg)

## Step 4 -Set password and varify user 
Command:
'sudo passwd testuser'
'id testuser'
Result:
Password was set and the user was varified sucessfully.
! [Step 4] (step4.jpg)

## What i learned
-Group must exist before assigningthem to users
-Linux command syntax must be exact
Error messages help with troubleshooting
User accounts can be varified with the 'id' command 

