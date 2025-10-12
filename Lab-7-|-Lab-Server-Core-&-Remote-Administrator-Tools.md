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
3

