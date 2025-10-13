## Lab Synopsis: 


Setup a Windows Server Core machine to act as a file server.  Use the command line to perform usual local tasks (change the IP, change the server name, etc), And connect to the new server FS01 from AD02 using RSAT and add File Services. -Lab Source

***
### Current Specs:


    Domain: logan.local
        Domain Admin: logan.savage-adm
    ad02-logan
        10.0.5.6/24
    dhcp02-logan
        10.0.5.33/24
    wks02-logan
        Client of DHCP
    fw02-logan
        10.0.5.2/24

### Lab Procedure:

#### Joining the FS to the Domain

1. Set the username and password of the new FS box as well as setting the IP address settings and the server name using command line sconfig
2. After changing the name, reboot the server and join the box to your active directory domain using sconfig
3. Login to the -adm account from your domain after joining the box

#### Use RSAT to Manage FS01 via AD

1. Install RSAT on your AD machine via Server Manager Add Roles and Features Wizard
2. Add FS01 to All Servers, right clicking All Servers to Add Servers and searching for fs in the Name(CN): field
3. Create an OU structure on AD following the below screenshot
> <img width="406" height="317" alt="{E9BE991F-8A1C-43A3-89BD-2975186C5050}" src="https://github.com/user-attachments/assets/7caaa78d-72bf-42b2-9b8d-67e5d5effe9d" />
4. Create a global security group (Sales-Users) in the Groups OU
5. Create two users (Alice and Bob) as standard domain users in the Users OU
6. Add Alice to the Sales-Users Group

#### Use RSAT to add FS01 and create a sales uses share

1. On AD use the Add Roles and Features to add the selected below 
> <img width="432" height="413" alt="{F2420494-AD37-4349-80C4-1CA5F6958706}" src="https://github.com/user-attachments/assets/63599f54-c2f4-45f6-acab-37d085b0fa07" />
2. Run the following net shell command on FS01 to open the firewall for managing the server
> netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes
3. Connect to FS01 on AD using the File Server Resource Manager to test the command ran above. 
4. Using Server Manager launch it and create a new share, choosing the SMB Quick Share option and FS01. Don't touch the share by volume options.
5. Create the share Sales, taking note of the local and remote paths to theshare 
> <img width="549" height="157" alt="{8CF05BD6-6962-4AE3-ADAD-DFEE20AE5982}" src="https://github.com/user-attachments/assets/a32f9ea1-70e4-4eb6-b2ca-63a136264022" />
6. Remove permissions for everyone and add Sales-User group to the permission entries with full control access
7. Check Alice and Bob's access to the share

#### Research and Create a Group Policy to Map the S:\ drive to the

Guides sourced [here](https://woshub.com/map-network-drives-shared-folders-gpo/) and [here](https://activedirectorypro.com/map-network-drives-with-group-policy/)