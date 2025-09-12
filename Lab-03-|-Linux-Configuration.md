## Lab Synopsis: 

It is very rare that you will find an enterprise that is either fully Windows, Mac or Linux. You will likely find a heterogeneous environment where many different operating systems are leveraged to accomplish the organization's mission.  In this lab, you will configure an operating system called RockyOS.  This particular operating system is open source and has been pre-built for you.  Your job will be to complete the configuration steps to make it useful and manageable in your growing enterprise. -Lab Source

***

### Lab Procedure:

#### Networking DHCP01: 

1. Configure/plug in the network adapter to the LAN logan.local

2. Turn on VM and configure according to these specifications using nmtui, a graphical interface for linux distros that allows users to configure network settings, however check the current configuration using ip addr first
<img width="909" height="235" alt="{CB974022-1E99-4E14-B0F4-FF244DA335A0}" src="https://github.com/user-attachments/assets/e4481e46-5d81-4578-82c1-24003c594df5" />

3. Type nmtui to get the interface, clicking edit a connection, ens18, using arrow keys and spacebar to navigate and change the configration to manual (when launching be sure to sudo)
<img width="574" height="229" alt="{8EE7BEDA-8A5E-44BE-81B8-C659EB5DC840}" src="https://github.com/user-attachments/assets/4f40c7bd-a5ae-4166-9af3-7362e571fa34" />

4. Use the assigned in class configurations to manually set the connection, as well as setting the system hostname using the same tool as dhcp01-logan
<img width="569" height="269" alt="{34B4F61F-0E49-4482-AF49-4CCEC5B316C3}" src="https://github.com/user-attachments/assets/2d4ca32d-efb1-4a93-a486-3ddb84e8c6b9" />

5. Once completed, restart the network using sudo systemctl restart NetworkManager, and the new information available should be as listed below
<img width="829" height="231" alt="{8932A453-D73C-4B80-8EF6-2D90FDED7E7B}" src="https://github.com/user-attachments/assets/f887a4e4-aa29-4dde-830c-e46e13275da1" />

#### Setting up a new user

1. Using sudo useradd -m Logan, then sudo passwd Logan, filling out password prompts, and usermod -aG wheel Logan (to add to sudo user group)

2. Once done, test connectivity by pinging google, your ad, and your fw (deliverable)
<img width="828" height="462" alt="{2883C1E8-34A4-44DD-838C-05475AA8C60E}" src="https://github.com/user-attachments/assets/68f8f39b-bd02-46ac-9e18-ea4d9e039665" />

3. Add a new host record to your AD through the DNS manager using references from lab 2, making sure to check off a pointer record as well

4. test connectivity using powershell as an administrator, ping -n 1 dhcp01-logan

#### Remote access and Navigating 

Linux Commands:

* > pwd Shows the current directory
* > cd Changes the directory. When using this command, you navigate up to different directories.
* > cd /home or _cd ~_ Brings you to the home directory
* > cd .. Brings you to the parent directory relative to where you are in the directory structure.
* > ls -l Lists information about the files and directories in the current directory.
* > man hier Displays the manual for the file hierarchies and directories, and their purposes.
* > man Displays the manual page for a given command (follow man with the name of the command you want to learn more about).
* > mkdir Makes a new directory.
* > yum install will install a packet that you tell the PowerShell to install.
* > sudo Superuser do, elevates permissions of the user as a "one time" thing.
* > groups Shows the groups that the current user is a member of.
* > sudo -i Allows you to act as the root user for a longer amount of time
* > exit Logouts of the current user.
* > whoami Displays current user.

### New Linux Commands:

