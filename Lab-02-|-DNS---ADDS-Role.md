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


***


<img width="695" height="244" alt="{E5AA6950-0A9A-460E-999C-BA3C112F588C}" src="https://github.com/user-attachments/assets/053bec1c-8343-4ba3-a99a-a55234caa738" />


Reverse DNS before Forward lookup

### Tech Terms:

DSRM: 

Forest:
