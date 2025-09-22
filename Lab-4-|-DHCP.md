## Lab Synopsis: 


Have you ever had to manually configure an IP address when connecting to a wifi or cellular network?  Of course not! Behind the scenes, DHCP has been taking care of you. This lab will illustrate how DHCP works and why it is a core service in any network with clients. -Lab Source

***

### Lab Procedure:

#### SSH from AD01 -> DHCP01

1. Using PuTTY (download) or Powershell SSH from AD01, access the rocky linux DHCP01 server, 10.0.5.3

2. Install DHCP services using the yum update manager to install DHCP onto the server as an elevated usersudo
> sudo dnf install -y dhcp-server

3. Become a system user for a period of time using sudo -i, and copy the following .conf file to a .bak as a clean backup 
>cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak
>
>vi /etc/dhcp/dhcpd.conf
>
> <img width="471" height="210" alt="{1683E00A-2D13-428E-AF60-8B8BA6BDC8FC}" src="https://github.com/user-attachments/assets/5b7ba6a3-5ef2-471c-af58-a8d5a55b76fc" />

4. Start DHCP, using systemctl start dhcpd 

5. Enable the service to start at boot using systemctl enable dhcpd

#### Configuring Firewall to Allow Incoming DHCP Requests

1. The default configuration on Rocky is to enable the firewall and allow both ICMP and SSH requests in.  The DHCP server will not work until we enable the firewall.  We will be using firewalld and the firewall-cmd utility to make this happen.

2. Using firewall-cmd --add-service=dhcp --permanent && firewall-cmd --reload && firewall-cmd --list-all to look like below
> <img width="631" height="325" alt="{18EC1705-67E8-4A20-8E1E-A7CD535F222F}" src="https://github.com/user-attachments/assets/4851ac0a-9891-44ff-8723-0fe2aeead053" />

3. Leave elevated sudo state via exit command 

#### Windows 10 DHCP Client

1. Reconfigure the networking on WKS01 to use dynamic addressing, navigating to the IPv4 properties panel and selecting obtain IP address and DNS server automatically
> <img width="391" height="448" alt="{098EC211-4F80-4990-8AC9-664995D8D227}" src="https://github.com/user-attachments/assets/26460fa8-d454-4bed-837d-0e4084f4d1f4" />

#### Deliverables

Deliverable 1.  Take a snapshot of the results of ipconfig /all.  Note the DHCP server of 10.0.5.3 should be there, your IP address should be the first IP address in the scope you set earlier.  Your domain name, netmask and gateway should also be set correctly.

<img width="588" height="393" alt="{497FE46B-3551-4478-8C12-1A44F634E4F4}" src="https://github.com/user-attachments/assets/e7bfb4fd-b398-484a-9a6b-c8b6db64fca9" />

Deliverable 2.  Log back into dhcp01 and find the DHCP log associated with wks01's request for DHCP information.  Take a snapshot similar to the one below.  The IP address, the workstation name, the layer 2 address should all match between deliverables 1 and 2.

<img width="1097" height="106" alt="{DB2AF327-B37D-4D91-B626-F7116DCFFBD7}" src="https://github.com/user-attachments/assets/f31d6559-bb04-4fa1-8d58-451f2236379d" />

Deliverable 3.  Provide a screenshot similar to the one below that shows the 4 Key DHCP Messages from wireshark UDP filter

<img width="1014" height="828" alt="{9C609030-F8E3-4A50-9220-CF90045A436A}" src="https://github.com/user-attachments/assets/24fd43d7-717f-445d-a34d-b3c70d58db94" />

Deliverable 4. Figure out how to change the default lease time given to dhcp clients to 1 hour with a max lease time of four hours. Provide a screenshot displaying the new configuration, along with the shot confirming the change.

> to change the lease time for DHCP, use the vi /etc/dhcp.dhcpd.conf and return to the file and change the file to what is pictured below, adding default lease time and max lease time
>
> <img width="440" height="245" alt="{CFD11982-1BDB-4436-9B7D-86A6264F6E3E}" src="https://github.com/user-attachments/assets/56fa3f5b-f533-4b69-85dc-d816e6192d58" />


Deliverable 5. Tech Journal Entry - Explore 3 other items related to DHCP, and dig into their related Wireshark captured packets.


#### Tech Journal Entry

DORA - Discover Offer Request Ack

DHCP is used to get an IP address for a client from the server, using packet exchanges to do so which is referred to as the DORA process and consists of four parts,

* DHCP Discover
* DHCP Offer
* DHCP Request
* DHCP Accept

<img width="185" height="68" alt="{DD5CBA54-A33E-4048-8C93-783895182426}" src="https://github.com/user-attachments/assets/a92aeb1c-541c-44f6-a133-c18368f166e2" />


DHCP BOOTP

Can be understood as config protocols for downloading configuration info from a DHCP/BOOTP server. BOOTP is bootstrap protocol, DHCP is Dynamic host configuration protocol. You can access the statistics of the packets for these protocols in wireshark to view the information about what the protocols are doing

<img width="602" height="496" alt="D2" src="https://github.com/user-attachments/assets/b93f9d9f-e12d-4fd7-b7a9-3f43973b9ce6" />

* ACK: This field show the acknowledged requests sent to server.
* Active Lease Query: These are the requests which are on lease for a limited time period and expires after timeout.
* Bulk Lease Query: It shows all the requests which are on lease, means IP address has been provided for certain time period in bulk.
* Decline : This field contains the number of declined requests.
* Discover : It is sent to discover the nearby configuration device, so to send request for IP address.
* Force Renew: It is used when a temporary IP address is about to express but the session is still active.
* Inform : It gives the information about success, failure, timeout time etc.
* Lease Active: It shows the active requests acknowledged by the server.
* Lease Query Done: It shows those queries which are completed.
* Lease Query Status: It shows the status of queries like done, unknown, unassigned etc.
* Lease Unassigned: All the unassigned queries are reflected in Lease Unassigned.
* Lease Unknown: All the queries which do not reach to the server are put in the unknown category.
* Lease Query: It lists all the queries for interacting with DHCP server.
* NAK: It means Negative Acknowledgement means queries which are not acknowledged.
* Offer: Offer is a response to the Discover query for providing IP addresses.
* Release: Once the session is no more needed, then temporary IP addresses are released.
* Request: It is used for making requests for temporary IP addresses.
* TLS: It is transport layer security which is used in encrypting data sent over internet.

(https://www.geeksforgeeks.org/ethical-hacking/dhcp-bootp-statistics-in-wireshark/)

DHCP Renewal 

When a DHCP lease is over the client needs to renew the lease, to do this there will be 2 sent packets to get the new IP address, DHCP request and DHCP ACK, 

* DHCP Request - When DHCP requests a new IP address the packet will be largely the same as a regular request packet as the client can just renew its current address so it has no need to be assigned a new one
* DHCP ACK - A simple acknowledgement of the DHCP request

https://linuxhint.com/explain-dhcp-using-wireshark/