# Lab Synopsis: 

Any sizable environment needs a Domain Name Server (DNS) so that you don't need to manually associate IP addresses with hostnames.  In Windows environments, you will often find that the DNS Server and a directory lookup service called Active Directory are combined on one platform.  We will configure such a system on a Windows Server 2019 virtual machine that provides Domain Name and Active Directory Services for the 10.0.5.0/24 network. -Lab Source

***

## Lab Procedure:

### Starting Configuration: 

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

### Installing ADDS Role onto ad01-Logan Workstation

1. Open Server Manager, clicking on Add roles and features

2. Read through Before You Begin, Leave options on Installation Type default as Role-based or feature-based installation, and selecting the ad01-Logan server from server pool

3.

***


<img width="695" height="244" alt="{E5AA6950-0A9A-460E-999C-BA3C112F588C}" src="https://github.com/user-attachments/assets/053bec1c-8343-4ba3-a99a-a55234caa738" />


Reverse DNS before Forward lookup

### Tech Terms:

DSRM: 
