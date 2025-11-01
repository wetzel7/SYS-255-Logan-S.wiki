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
