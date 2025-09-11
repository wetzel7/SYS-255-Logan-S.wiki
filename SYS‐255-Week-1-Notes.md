Build maintain protect defend

This lab was my second encounter with proxmox, the first of which was at the leahy center. The lab itself is the first step to setting up our small enterprise networks on a per student basis, with the goal at the end of the six weeks of labs to be able to recover from zero when our environments are wiped. The lab goals are to become familiar with our environments, configure our own firewalls to separate student LANs from other class participants, and be able to connect to the internet via a configured windows workstation.

Lab Architecture:
<img width="692" height="532" alt="264481950-b8a79c21-2d2d-419c-aea3-7ce2aaf0a7b4" src="https://github.com/user-attachments/assets/655569dc-d006-40ad-b2c4-f7ba2fc155fe" />
10.0.5.100 lan, studentx to firewall, firewalls minimum have two connections, filtering the network traffic, green and yellow are different networks so the firewall connects them to talk through it. 10.0.17.1xx is a WAN, firewall connects Lan to something else, this time being a wan 10.0.17.1xx

airgapped - separation of an upstream gateway (no connection outside of machine that is airgapped)

https://prox01.cyber.local

Use viewportal to remote into VMs https://viewportal.champlain.edu/portal/webclient/#/launchitems

Assigned Wan IP - 10.0.17.115
lan address 10.0.5.0/24
default gateway 10.0.5.2
LAB 1
(https://docs.google.com/document/d/1F5cKTr2KvREeJTosFjZFiitgOSefjVZeOyO6XptOhPs/edit?tab=t.0)
Under hardware submenu of proxmox configure both network adapters to the specifications below including chaning the bridge and model 

Net0
<img width="655" height="217" alt="{F2FABDFD-693E-4C15-BEFA-07909A2C0864}" src="https://github.com/user-attachments/assets/edc4a124-50de-4eab-9549-b3b973cd29b2" />

Net1
<img width="644" height="210" alt="{04F80BDE-8676-47E6-A297-F053C660C79D}" src="https://github.com/user-attachments/assets/d90e6687-e6ae-4ea1-8514-c54f042d064a" />

going into console vms do not need to be set up now

assign WAN interface to em0 and lan interface to em1, no assigning to VLANS

Next step involves assigning IP addresses to interfaces using option 2, configuring the IPv4 addresses for the WAN.
No DHCP, manually assigned IPs. For WAN use the assigned IP address by jeastman (10.0.17.115). Continue to say yes to assigning the upstream gateway as the default for the WAN, (10.0.17.2) then saying no to IPv6, HTTP, and DHCP server on wan

For configuring LAN assign the IP 10.0.5.2/24, do the same
once all configured you can reach the webconfigurator by opening the following url https://10.0.5.2/ 
<img width="747" height="422" alt="{8A8C8468-6C97-44C7-A032-B2F9E0885658}" src="https://github.com/user-attachments/assets/14df452b-9ad3-4740-a03b-fd967764f5c7" />
above image pfsense options menu

Workstation Portion:
Change the network adapter bridge to be on the lan, personalized (depicted below)
<img width="685" height="241" alt="{C78FA3CE-0202-453E-8FDA-0515FDFF25B3}" src="https://github.com/user-attachments/assets/443bd935-e95f-46e7-87aa-0cf2f7000a9c" />

rename the pc to wks01-logan using file explorer, clicking on this pc, properties, and change settings button to navigate to the right tab to change the name, then restart the OS for the changes to take effect

Adding a local admin (not champuser) -> lusrmgr.msc (brings us to account system settings) -> Users -> Add New User (logan.savage-loc) -> Password Never Expires
using this documentation (https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit?tab=t.0#heading=h.guaw6r7wcr5j)

[Configuring Static IPv4 addresses](https://www.youtube.com/watch?v=NAvW6Y6GO0M) is as simple as either running the ncpa.cpl command or navigating to the networking and internet subsection network connections in control panel, selecting the connection and properties, and then once more in the Ethernet properties clicking on IPv4 properties, all menus pictured below in order
<img width="461" height="173" alt="image" src="https://github.com/user-attachments/assets/0b91a71d-44f8-4b1d-98be-00800094a43d" />

<img width="359" height="463" alt="image" src="https://github.com/user-attachments/assets/7bb1c3a4-443a-46e7-baa4-98cace344bf4" />

<img width="394" height="451" alt="image" src="https://github.com/user-attachments/assets/f2105c76-e368-4a2a-992b-5fa7525a9c88" />

(WHEN CONFIGURING NEXT TIME DO NOT OCCUPY 10.0.5.3, USING THAT FOR THE DHCP SERVER, USE 10.0.5.100 INSTEAD)
Next is the pfsense configuration in 10.0.5.2, the default passwords of which can be located on the SYS-255 homepage

Once in PF sense change the hostname(fw1-yourfirstname), domain name(yourfirstname.local), Primary DNS (8.8.8.8) in the general information tab, uncheck "Block private networks from entering via WAN" in the WAN config interface tab, and change the default password in the Admin WebGUI password section

Tech Terms and New Steps:

Before this lab and configuring the firewall em0/em1 were two terms I was unfamiliar with. The things in question being em0 and em1 are internal interfaces, more specifically in this case internal interfaces that are connected to Ethernet switches. em0 being the WAN adapter and em1 being the LAN as are the defaults on pfSense [Source](https://supportportal.juniper.net/s/article/MX-Internal-interfaces-em0-and-em1-on-MX240-MX480-MX960-explained) 

pfsense - Before this assigned lab I had never used pfSense or heard of it. Coming directly from the [source](https://www.pfsense.org/about-pfsense/), pfSense is an open source cuztomized firewall distro of FreeBSD specifically designed to be used as a firewall and router able to be fully managed from a web interface. In this lab we interacted with pfSense in the firewall console in a command line interface and also the workstation console with the webGUI, running through the WAN and LAN config in the command line and the default setup guide in the webGUI

DHCP - Dynamic Host Configuration Protocol (DHCP) is a protocol used to automatically configure Internet Protocol Addresses to devices connected to a network. As opposed to manually configuring every communication parameter for every device on a network DHCP allows these devices to connect to a network and have necessary information (IP Addresses, Subnet masks, Default Gateways, and DNS Server Addresses) assigned to them by the DHCP server. [GeeksForGeeks](https://www.geeksforgeeks.org/computer-networks/dynamic-host-configuration-protocol-dhcp/)
