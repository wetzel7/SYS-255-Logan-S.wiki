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

1. Open the Domain GP Management console (gpmc.msc)
2. Locate the OU container you wish to link the GPO to (in our case the SYS-255 Users container)
3. Name the GPO (Sales-Drive)
> Thus far it should look like this
>
> <img width="748" height="533" alt="{E5B4933C-83BA-4606-BA96-EAEA38BE51E8}" src="https://github.com/user-attachments/assets/ee03dcbf-a89a-49ee-9efe-db4c86da45d4" />
4. Configure the settings for the GPO, User config -> preferences -> windows settings -> drive mappings -> new -> mapped drive
> <img width="784" height="522" alt="{477273BA-0169-433B-9447-FD99C1C672CC}" src="https://github.com/user-attachments/assets/0302e4a2-f039-4acf-9896-94a2f7e03361" />
5. Configure the mapping properties, shown below (both the general and common tab/targeting editor)
> <img width="399" height="460" alt="{0851D38C-4BBE-442F-90A9-202EAC393E00}" src="https://github.com/user-attachments/assets/95da3267-de57-4dab-ac8b-3d5aeff72aa9" />
>
> <img width="597" height="414" alt="{0347D410-D7A4-40AA-BBFF-75950F774C9D}" src="https://github.com/user-attachments/assets/059ad579-62dc-465e-9b71-64ecc593579a" />

6. After adding sales users group and the workstation to the targeting tab, gpupdate in command prompt to update the policy and restart the workstation VM
7. Should show up as a network location