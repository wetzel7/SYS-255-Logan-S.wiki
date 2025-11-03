## Lab Synopsis: 

Scripting is a valuable part of any sysadmin's toolkit.  You have been exposed to bash during both your dhcp02 and web01 labs, so this module will focus directly on the use of Bourne Again Shell, either interactively (engages you, the user, for input), or through the use of a script (run and done). -Lab Source

***

### Lab Procedure:

#### BASH

You will need fw02, ad02, wks02 and web01. 
 
SSH into your Linux server from wks01 as a named Linux user (as opposed to a domain user), elevate to root, and then determine your bash version and where the actual bash program resides.  Consider downloading PuTTY if you are having formatting issues with ssh in Powershell.

<img width="1114" height="618" alt="image" src="https://github.com/user-attachments/assets/0f9ec6aa-cfcc-4ba3-b155-4dc1a31f7e0c" />


The [Path Environment Variable](https://linuxconfig.org/linux-path-environment-variable) is very important.  It tells your Bash interpreter, which directories to scan for applications that match your command.

<img width="672" height="71" alt="image" src="https://github.com/user-attachments/assets/cb3cccf6-3ba5-4f8c-91c0-7c3106aa3c4b" />

To show all [Environment Variables](https://www.techrepublic.com/article/linux-101-what-are-environment-variables/), enter env.

<img width="1248" height="692" alt="image" src="https://github.com/user-attachments/assets/ceabe5c1-c9e4-4cb4-9d1b-f432db592b12" />

Go back to the normal user with exit, and check out your path.

<img width="811" height="78" alt="image" src="https://github.com/user-attachments/assets/39b79f94-66b5-4575-9974-21cc99750d90" />

What has changed?  And where does this change come from?  Your profile information comes from several files in /etc, as well as your home directory.  

If you want to modify the path for all users, then you would do so in a file in /etc.  If you are just changing the user's specific environment, then you would do it in configurations located in their home directory.

https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html

The hidden files .bash_profile and .bashrc are the user specific configuration files in the user's home directory.


Unlike Windows, Linux hidden files are those files that have a leading period (".").  To see these files, enter ls -la

<img width="547" height="218" alt="image" src="https://github.com/user-attachments/assets/b73666b6-3536-4d81-92c1-04e764089ffe" />

