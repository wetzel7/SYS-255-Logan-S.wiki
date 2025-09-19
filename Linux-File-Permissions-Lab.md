## Lab Synopsis: 

An understanding of basic linux linux user, group and file permissions is necessary to build, deploy and secure linux systems.  This companion video and our friends at google should provide enough information for you to properly secure the /accounting and /management directories on dhcp01. -Lab Source

***
### Goals of the lab:

* Create new users, Alice, Bob, and Charlie

* Create two new groups called Marketing and Management

* Bob and Charlie should be in the Marketing Group 

* Alice should be in the Management Group

* Create directories ~/marketing and ~/management

* Solve file access control issues:
> Only the marketing group should have access to a file you create called /marketing/newproducts.txt
>
> Bob and Charlie should be able to see newproducts.txt, but only Fred should be able to modify the file
>
> Alice is the manager. The new file, ~/management/bobreview.txt should only be modified by only Alice, and should be only accessible by the management group

### Lab Procedure:

#### Linux Commands:

* sudo -i longer sudo power command

* adduser adds a new user

* passwd changes user passwd

* groupadd group adds a new group

* usermod -aG group username adds a user to a group - a is for append, G is for group

* adduser adds a new user

* mkdir /directory adds new directory

* rmdir /directory removes directory

* su username switch user

* passwd username changes user's password

* ls -ld /directory view the permissions for a directory

* ls -l /directory view all files and permissions within a directory

* echo word > something.txt saves the word to the file you're creating

* chgrp group /directory changes the group of the directory Follow the directory by a file to change individual file group.

* chown group /directory change ownership of the file. Follow the directory by a file to change individual file ownership.

* cd ~ switch to home directory

* chmod (ugo)(-+)(rwx) file allows to change the permissions of the file for the owner (u), group (g), and others (o). RWX is read, write, execute


