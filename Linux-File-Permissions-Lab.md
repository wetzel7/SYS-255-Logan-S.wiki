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

* rm -rf /directory forcefully removes directory

* su username switch user

* passwd username changes user's password

* ls -ld /directory view the permissions for a directory

* ls -l /directory view all files and permissions within a directory

* echo word > something.txt saves the word to the file you're creating

* chgrp group /directory changes the group of the directory Follow the directory by a file to change individual file group.

* chown group /directory change ownership of the file. Follow the directory by a file to change individual file ownership.

* cd ~ switch to home directory

* chmod (ugo)(-+)(rwx) file allows to change the permissions of the file for the owner (u), group (g), and others (o). RWX is read, write, execute

### Steps:

1. Create new users, sudo -i and then useradd bob && useradd alice && useradd charlie

2. Change passwords, passwd bob && passwd alice && passwd charlie

3. check directory to make sure they exist, ls /home 

4. ls -ld /home/(user)

<img width="386" height="54" alt="{E1A97714-A4F1-428C-A4F6-337BF9DBBFA6}" src="https://github.com/user-attachments/assets/881fd422-6305-41cb-b9ed-7ba2de942b6c" />

* First (user) is the owner, the second (user) is the group
* D stands for directory, rwx gives (user) owner full permissions, a second set of three give no permissions to group, and third give no permissions to others, these permissions can be changed
> ![1_TtAxvfdEhFrFMrItvOqCrg](https://github.com/user-attachments/assets/813776a7-4830-4707-932b-54b94c2ae2b0)

5. groupadd to create the marketing and management groups, groupadd marketing && groupadd management
> <img width="529" height="19" alt="{A5DE4C22-0598-4EBA-9908-B57F31BCCAC3}" src="https://github.com/user-attachments/assets/14ab6841-df00-4101-8da5-758ad3323549" />

6. usermod -aG to add users to their groups, usermod -aG marketing bob && usermod -aG marketing charlie && usermod -aG management alice
> <img width="645" height="31" alt="{E46920C6-7570-406D-8CD0-6FA5AEF4F137}" src="https://github.com/user-attachments/assets/c5f804dd-b16e-4c2f-a28f-81275aef5e09" />

7. Use mkdir to create the directories marketing and management, mkdir /marketing && mkdir /management

8. Use ls -l / to check the directories are present
> <img width="467" height="30" alt="{F547A15F-641B-4F8A-9EA1-446BE81B6FFB}" src="https://github.com/user-attachments/assets/5807ab37-e016-4e22-8bcd-7d66fd6016d7" />

9. Create the file /marketing/newproducts.txt, then set the group ownership, chown :marketing /marketing/newproducts.txt, then set permissions, chmod 660 /home/marketing/newproducts.txt

10. Marketing permissions, set bob's permissions to be able to modify chown bob:marketing /marketing/newproducts.txt, then set permissions chmod 640 /marketing/newproducts.txt

11. Management group misc, create bobreview.txt using touch /management/bobreview.txt, set ownership to alice using chown alice:management /management/bobreview.txt, then chmod 640 /management/bobreview.txt to set permissions 

#### Other things

Permission codes, (the three digits, 640, 770, 660, etc) each digit works to identify one group, such as the owner group, the group group, and everyone else as a group, going from left to right
