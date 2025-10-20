## Lab Synopsis: 


The DHCP server had a catastrophic failure, having been stolen from the server room!

VIP user’s workstation is unable to login to the domain.  Alice, the CIO, is very concerned and she needs it taken care of ASAP TODAY!!

Alice wants the DHCP deployed now on the Windows Member Server, and it needs to work exactly the same way as the old DHCP server. -Lab Source

> Hints on a nearby sticky note: Temporarily assign static IP address. Server role on FS01. Remote Management feature to manage FS01. 

### Lab Procedure:

#### Assigning a Static IP to the workstation

1. Locate the Ethernet adapter and configure it to be able to connect to the internet. 
2.  <img width="396" height="448" alt="{2483CC5D-1977-4DFC-9173-DE05EB76DCBF}" src="https://github.com/user-attachments/assets/3df3c008-6529-4f60-acdb-4890f003a39d" />

#### In AD 

1. Open server manager > manage > add roles and features > select fs01
2. In Server Roles select DHCP server, and in Features select RSAT, RAdT, and DHCP server tools
3. Once installed, click the flag in server manager and "Complete DHCP configuration"
4. Follow the defaults and "Commit"
5. Check DHCP tab and make sure it's connected to FS01-Logan
6. Add another feature, selecting AD this time instead, nothing in Server Roles and in Features add DHCP server tools
7. Install
8. From Tools in the top right corner of server select DHCP from the dropdown
9. This will open a new menu, from there use "Action > Add Server > add FS01-Logan
10. Dropdown the newly added server, to IPv4, dropdown and New Scope
> <img width="521" height="427" alt="{661AB58E-6982-4989-A28A-6366600FE63E}" src="https://github.com/user-attachments/assets/25100d70-159e-4f1c-9f03-2f2050c88dec" />
11. Define the IP address range, the same as our previous DHCP configuration
> <img width="501" height="424" alt="{EFC8CC00-8B31-4636-B0E7-46379E21620A}" src="https://github.com/user-attachments/assets/9cf5fc14-b93a-471b-ada5-da134b2b3986" />
12. Skip Exclusions and Delay, skip Lease Duration, Configure DHCP options now and add the fw as default gateway, leave Domain name and DNS servers as is, leave WINS blank, Activate scope now and hit FINISH, then restart windows

#### In Wks

1. Revert back to Obtain IP and DNS servers automatically
2. Use cmd to renew the lease using ipconfig /renew

#### Deliverables

1. Using ipconfig /all show that the DHCP is now being provided by FS01

<img width="852" height="594" alt="{1C61A6FF-44EE-4119-889E-63006D469CAA}" src="https://github.com/user-attachments/assets/3de869f6-88d2-4d60-9eeb-a9c1f882f1e5" />

2. Provide a screenshot of DHCP leases that include wks-assessment.
<img width="669" height="378" alt="{A64A53D1-96F5-4406-AB39-36413BB22407}" src="https://github.com/user-attachments/assets/2d3024d6-835b-4266-9de8-53fe4bba1f5c" />
