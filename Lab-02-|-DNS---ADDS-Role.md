## Lab Synopsis: 

Any sizable environment needs a Domain Name Server (DNS) so that you don't need to manually associate IP addresses with hostnames.  In Windows environments, you will often find that the DNS Server and a directory lookup service called Active Directory are combined on one platform.  We will configure such a system on a Windows Server 2019 virtual machine that provides Domain Name and Active Directory Services for the 10.0.5.0/24 network. -Lab Source

***

### Lab Procedure:

#### Starting Configuration: 

1. Change default password to Administrator account

2. Change the name of the workstation to ad01-Logan

3. Configure the Ethernet adapter options for IPv4 properties using the following settings:

> * IP: 10.0.5.5
> 
> * Netmask: 255.255.255.255
> 
> * Gateway: 10.0.5.2
> 
> * DNS: 10.0.5.2

4. Reboot the workstation for changes to take effect

5. Check with ping and whoami commands in cmd to check that hostname and connectivity are all correct and as should be

#### Installing ADDS Role onto ad01-Logan Workstation

1. Open Server Manager, clicking on Add roles and features

2. Read through Before You Begin, Leave options on Installation Type default as Role-based or feature-based installation, and selecting the ad01-Logan server from server pool

3. Server roles tab - Select the Active Directory Domain Services (ADDS) in the Roles tab, bringing up the Add Roles and Features Wizard, clicking add features

4. Navigate to the Confirmation Page and click "Restart the destination server automatically if required" and Install

#### Promotion to Domain Controller

1. After installation, we need to configure the server to be the primary domain controller for the domain (Logan.local)

2. Navigate to the flag to access the promotion link
> <img width="262" height="245" alt="image" src="https://github.com/user-attachments/assets/fecb7e95-3d36-487b-8221-339c8d0e7c79" />

3. Upon clicking the flag the Active Directory Domain Services Configuration Wizard will pop up
> * Select Add a new forest, labeling the root domain Logan.local
> <img width="594" height="430" alt="image" src="https://github.com/user-attachments/assets/bc0bc7e1-d352-44d0-ba4a-31910061e6c8" />
>
> * Set the DSRM password to a memorable phrase, continuing with other default settings
> * The next tab will present with an error "A delegation for this DNS server cannot be created because the authoratative parent zone cannot be found..." The explanation found in the lab source is "Because we gave our environment a .local top level domain(TLD), an error is indicated during installation.  Valid top level domains are domains like .com, .gov, .edu, .net.  Because this is an internal domain, we will leave it as is.  The naming of local domains is the subject of many debates among systems administrators."
> * Continue to navigate through all of the other tabs leaving them as default until the installation, installing and rebooting the workstation
> * After the reboot, log in as the Domain Administrator, LOGAN\Administrator, as opposed to the local admin

#### DNS and DNS Record

"After installation and a lengthy reboot, you will find that your ad01 server's network configuration has changed somewhat.  Your DNS server now points to 127.0.0.1 (which is the local loopback adapter for ad01, i.e. it’s pointing back to itself), and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS Server." -Lab Source

1. After a loading period, AD DS, DNS, and File and Storage Services tabs should load in server manager

2. Navigate to the DNS tab, AD01-LOGAN, right click, DNS Manager, ad01-Logan.Logan.local, Reverse Lookup Zones, Right click into "New Zone..." Opening a New Zone Wizard
> * Doing reverse first as you cannot get a hostname by IP address until we can get a IP address by hostname

3. Default options until Network ID, which is set to 10.0.5.x, next until finished. This creates a reverse primary lookup for all IP addresses in the LAN network

4. Expand the Forward Lookup Zones, clicking Logan.local and right clicking into New Host (A or AAAA)
><img width="531" height="389" alt="{A095459A-8385-4516-81C4-3031379DDAFB}" src="https://github.com/user-attachments/assets/096ac217-cc4c-4182-b8ab-4d68dfd5c2f6" />

5. Add the fw01 information and check Create associated pointer (PTR) record and Add Host
><img width="336" height="353" alt="{3848B40D-5C89-4F88-B703-A049E4EE5075}" src="https://github.com/user-attachments/assets/47468794-6fc6-41fc-b10a-7b1e871c8656" />

6. Repeat steps for ad01-logan as well, this time a different menu will pop up as you add new pointer
><img width="399" height="453" alt="{6576DAEA-BD34-4D6F-82CA-BB505D529AE6}" src="https://github.com/user-attachments/assets/064c1d88-7f8b-409b-bce6-75610501e0b3" />
>

><img width="551" height="104" alt="{0FC66E17-B54E-4ADE-9DCE-F1763EE1CB92}" src="https://github.com/user-attachments/assets/8d1c6764-0dca-4be2-8d6a-c5dfaab69575" />
>
> Above is a reference of what your DNS manager Reverse Lookup Zone menu should look like

#### Creating Named Domain Users on ad01

1. Navigate to the AD DS menu, Right click onto Active Directory Users and Computers
><img width="512" height="365" alt="{05E35327-BE3F-478F-BBCF-DA2F1CE9D72C}" src="https://github.com/user-attachments/assets/ff32c6dd-3b62-4de2-9f04-e90bb3d6efcb" />

2. Right click Users, New User, opening the New Object - User menu, filling out the menus as shown below
><img width="434" height="372" alt="{A7EE0DB9-0135-48EB-B68E-2EAC1FA700EB}" src="https://github.com/user-attachments/assets/5937d2a4-8e7d-4a3f-9431-3bebfe7d2e68" />
><img width="429" height="367" alt="{360C381C-ED30-408F-A20F-5B9CEA263DC6}" src="https://github.com/user-attachments/assets/32fc3fc6-4abd-4e70-a6c2-0c418319f1cd" />

3. Next step is to add to group, new account right clicked into add to a group, the group being Domain Admins

4. Repeat the same steps except neglecting to add to an admin group, resulting in a local user account

#### Preparing wks01 to join Logan.local

1. Navigate through menus to arrive at the IPv4 properties of the Ethernet connection and reassign the DNS server to 10.0.5.5, an IMPORTANT STEP as "Anytime you have a new system that needs to join the domain, it needs to refer to the domain’s DNS server. This concept may trip you up in follow on assessments if you neglect this"
><img width="449" height="541" alt="{C4806269-93E4-4CB5-BFAA-0D89C613699E}" src="https://github.com/user-attachments/assets/a8492537-29ec-40a5-a914-ddd8807069a0" />

2. From control panel, Control Panel, System and Security, System, Change Settings, Change (for name or domain), Click Domain, Write "Logan" and when prompted for an account use logan.savage-adm
><img width="798" height="593" alt="{6CD4B8CB-FC7F-424B-B024-6CF10D6821E2}" src="https://github.com/user-attachments/assets/40674e57-8607-4af7-af93-0426dbd1423e" />

3. Restart and do Deliverables

***


<img width="695" height="244" alt="{E5AA6950-0A9A-460E-999C-BA3C112F588C}" src="https://github.com/user-attachments/assets/053bec1c-8343-4ba3-a99a-a55234caa738" />


Reverse DNS before Forward lookup

### Tech Terms:

Active Directory: Windows Active Directory is a database and set of services that allows connecting users with the network resources they require to complete their work. Active Directory is used to manage devices, users, domains, and objects in a network, leading organizations to use it for access and identity management utilities.

DSRM: Directory services restore mode is a function on AD DS controllers to take the server offline for emergency maintenance related to the AD. 

Forest: A Forest in relation to an active directory is the top most container/organizer of the configuration, containing the domains, users, computers, and group policies.
