### DHCP 

Without: Manual assignment of IP addresses, Workstations dont need static addresses, less auto config more manual, accounting and ip reconciliation (big spreadsheet)

How it works:
1. DHCP Discovery Broadcast to LAN from wks01
2. DHCP offer from dhcp01 offering IP address (unicast)
3. DHCP request, broadcast yes please
4. DHCP ACK, you got it (unicast)

Scope: range of IPs a DHCP server can lease
lease: temp assignment of an IP
BOOTP - older protocol which DHCP replaces with extra features

