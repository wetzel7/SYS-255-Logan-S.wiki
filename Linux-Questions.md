### Assignment Synopsis: Assignment asks us to use the DHCP Linux device we configured to explore Linux commands.

#### Linux Directories (5)
* / - the root directory, top of the tree, everything is under this the absolute top / bottom of the tree (the root)
* /boot - contains boot loader files for the machine to load and function, do not mess this up
* /usr - all the executable files, libraries, and source for most system programs. For this reason, most of them are readonly for a normal user
* /etc - stores most of the core configuration files for the system, primarily used by administrators and services (password file and networking files)
* /home - the home directory contains personal directories for users, including user data and user specific configuration files, also where users put personal files, notes, programs, and etc in the home directory

#### CD Command

CD is used to navigate directories in linux, cd .. quickly bringing you to the home directory
<img width="380" height="226" alt="{B0FD454A-21B7-4674-AC4A-BB8D49EDC42D}" src="https://github.com/user-attachments/assets/14ec20ad-8938-447c-bf0c-6a54859de914" />

#### mkdir

Mkdir is used to create a new directory underneath the current directory you’re located in 
<img width="410" height="112" alt="{E2E72A2E-AFC0-4F4F-9606-6812B4E71CB3}" src="https://github.com/user-attachments/assets/f3dcce59-685f-4d6f-8178-8eb88ecf2fbf" />

#### cp

copy command, used by followed by the file you want to copy followed by the target directory for the copy
<img width="601" height="300" alt="{F77E2FC3-E8EA-4998-8F9A-7E71175A343D}" src="https://github.com/user-attachments/assets/27b99570-0cda-49a2-ac14-acbf84c8106d" />

#### Vim and Nano

Two major CLI text editors for linux

#### passwd file in linux

/etc/passwd contains a list of accounts in linux, the contents are able to be seen with a cat command

#### useradd and passwd

the command to add a user to a machine and to set the password

#### Grep 

used to search for words or files as a pipe used after a command, like a search feature. Grep stands for global regular expression print.

<img width="472" height="49" alt="{E8C14A00-6225-4154-8BBC-F959F5C1F891}" src="https://github.com/user-attachments/assets/4e9f7c6c-6adc-4f8c-89fa-08380991c267" />

#### nmtui

1. Type nmtui to get the interface, clicking edit a connection, ens18, using arrow keys and spacebar to navigate and change the configration to manual (when launching be sure to sudo)
<img width="574" height="229" alt="{8EE7BEDA-8A5E-44BE-81B8-C659EB5DC840}" src="https://github.com/user-attachments/assets/4f40c7bd-a5ae-4166-9af3-7362e571fa34" />

2. Use the assigned in class configurations to manually set the connection, as well as setting the system hostname using the same tool as dhcp01-logan
<img width="569" height="269" alt="{34B4F61F-0E49-4482-AF49-4CCEC5B316C3}" src="https://github.com/user-attachments/assets/2d4ca32d-efb1-4a93-a486-3ddb84e8c6b9" />

3. Once completed, restart the network using sudo systemctl restart NetworkManager, and the new information available should be as listed below
<img width="829" height="231" alt="{8932A453-D73C-4B80-8EF6-2D90FDED7E7B}" src="https://github.com/user-attachments/assets/f887a4e4-aa29-4dde-830c-e46e13275da1" />

#### Shell

A shell is the program that takes commands from keyboard inputs and gives them to the OS to preform. A shell is not the terminal itself but the window that allows you to interact with the shell, the shell itself is a program that can vary in languages, on linux one of them is bash

#### Su, Sudo, and Sudo -i

The sudo command used when you want to run one command as the root user with root user powers, sudo -i gives you more time to execute multiple commands as the root user, and su is a command to switch users while in command line

#### manual command

Man command allows you to say man (parameter) and be able to see the linux manual page related to that command

#### who and whoami

allows you to see who is logged into a given machine at a time
<img width="351" height="81" alt="{E6A34B46-1475-47AB-B3A0-7E2A2EB807CA}" src="https://github.com/user-attachments/assets/8ee05f12-2064-4038-9b68-80f8ac9f7090" />
