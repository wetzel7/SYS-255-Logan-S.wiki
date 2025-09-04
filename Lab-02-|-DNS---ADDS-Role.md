## Lab Synopsis: 

Any sizable environment needs a Domain Name Server (DNS) so that you don't need to manually associate IP addresses with hostnames.  In Windows environments, you will often find that the DNS Server and a directory lookup service called Active Directory are combined on one platform.  We will configure such a system on a Windows Server 2019 virtual machine that provides Domain Name and Active Directory Services for the 10.0.5.0/24 network. -Lab Source

***

### Lab Procedure:

Change default password to Administrator account

Change the name of the workstation to ad01-Logan

Configure the Ethernet adapter options for IPv4 properties using the following settings:

IP: 10.0.5.5

Netmask: 255.255.255.255

Gateway: 10.0.5.2

DNS: 10.0.5.2


<img width="695" height="244" alt="{E5AA6950-0A9A-460E-999C-BA3C112F588C}" src="https://github.com/user-attachments/assets/053bec1c-8343-4ba3-a99a-a55234caa738" />


### Tech Terms:

DSRM: 
