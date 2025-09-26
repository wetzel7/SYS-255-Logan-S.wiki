# SYS-255 Lab Procedures & Steps — Logan S

This section is a canonical **step-by-step guide** for each lab completed in SYS-255.  
Use this to repeat labs later, study for assessments, or troubleshoot when things break.

---

## Week 1 Lab: Firewall / Network & Workstation Setup  

**Goal:** Build the base environment: pfSense firewall, LAN/WAN segmentation, and workstation connectivity.

### Steps
- Configure two NICs in Proxmox for firewall VM: WAN (`em0`), LAN (`em1`).
- Leave VLANs untagged. Confirm firewall VM detects both NICs.
- WAN (`em0`): assign static IP (e.g. `10.0.17.115`) with gateway `10.0.17.2`. Disable IPv6/DHCP.
- LAN (`em1`): assign IP `10.0.5.2/24`.
- From workstation, ping `10.0.5.2` and open https://10.0.5.2 to access pfSense GUI.
- In pfSense GUI:
  - Change hostname to `fw1-<yourname>`.
  - Domain to `<yourname>.local`.
  - Set primary DNS (e.g. `8.8.8.8`).
  - On WAN, uncheck **Block private networks**.
  - Change admin password.
- On workstation:
  - Rename to `wks01-<yourname>`.
  - Create new local admin account (not `champuser`).
  - Assign static IPv4 (e.g. `10.0.5.100`), gateway `10.0.5.2`, DNS = firewall or external.
  - Reboot.

**Validation**
- Run `ipconfig /all` on workstation → confirm IP, DNS, gateway.
- Check pfSense **Status → Interfaces** for WAN/LAN.
- If GUI inaccessible, review firewall rules.

---

## Lab 02: DNS & ADDS Role  

**Goal:** Install Active Directory Domain Services, configure DNS, and validate name resolution.

### Steps
- On Windows Server:
  - Install **ADDS** role and include DNS.
  - Promote server to DC, create new domain (e.g. `cyber.local`).
- In DNS Manager:
  - Verify forward lookup zone `cyber.local`.
  - Create reverse lookup zone for subnet.
  - Enable secure dynamic updates.
  - Configure forwarders (e.g. `8.8.8.8`).
- On client:
  - Join domain (`cyber.local`).
  - Run `ping dc1.cyber.local` and `nslookup`.
  - Check Event Viewer for errors.

---

## Lab 03: Linux Configuration  

**Goal:** Configure Linux networking and services; test interoperability with Windows environment.

### Steps
- Identify NIC (`ip addr` → e.g. `ens33`).
- Configure static IP, gateway, and DNS (via `/etc/netplan` or distro config).
- Restart networking services.
- Install required packages (`openssh-server`, `bind-utils`/`dnsutils`).
- Enable services with `systemctl enable sshd && systemctl start sshd`.
- Open firewall (e.g. `ufw allow ssh`).
- From Linux host:
  - Test DNS lookups: `dig dc1.cyber.local` or `nslookup`.
  - Ping Windows hosts by name and IP.
  - Optionally register Linux host in AD DNS.

---

## Lab 04: DHCP  

**Goal:** Configure a DHCP server to automatically issue IPs, gateway, and DNS.

### Steps
- On Windows Server:
  - Install **DHCP Server** role.
  - Authorize server in AD.
- Create scope:
  - Range: e.g. `10.0.5.100–10.0.5.200`.
  - Exclude static IPs (e.g. `.1`, `.2`).
  - Define lease duration.
- Configure options:
  - Gateway = `10.0.5.2`.
  - DNS = domain controller.
  - Add reservations for known MAC addresses.
- On client:
  - Set NIC to DHCP.
  - Run `ipconfig /renew`.
  - Confirm new IP, DNS, and gateway.

---

## Lab 05: ADDS & Group Policy  

**Goal:** Centralize configuration using Group Policy Objects (GPOs).

### Steps
- In ADUC:
  - Create Organizational Units (Users, Computers).
  - Move accounts into OUs.
- In Group Policy Management Console:
  - Create GPOs (e.g. `PasswordPolicy`, `DesktopRestrictions`, `SoftwareInstall`).
  - Link GPOs to appropriate OUs or domain.
  - Configure GPO settings (password rules, login scripts, software deployment).
- Adjust inheritance & filtering:
  - Reorder GPOs.
  - Block or enforce inheritance.
  - Add WMI or security filtering if needed.
- On client:
  - Run `gpupdate /force`.
  - Check applied policies with `gpresult /r` or `rsop.msc`.
  - Verify policy changes (desktop, restrictions, etc.).

---

## Cross-Lab Notes  

- **Week 1** sets up firewall and LAN baseline.  
- **Lab 02** builds on this with DNS + ADDS.  
- **Lab 03** tests Linux integration with AD.  
- **Lab 04** automates client addressing (DHCP).  
- **Lab 05** applies centralized management with Group Policy.  
