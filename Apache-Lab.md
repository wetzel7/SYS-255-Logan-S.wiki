## Lab Synopsis: 

Objectives:

Setup web01

Install httpd

Configure httpd

Join web01 to AD domain

web01

IP: 10.0.5.10

Hostname: web01-yourname

Named sudo user

You know the rest


-Lab Source

### Lab Procedure:

#### Web 02

1. Log in using champuser account, using nmtui to edit the connection and sort everything.
> Set IPv4 configuration to manual, adding an address, gateway, dns server, and search domain
> 
> <img width="604" height="526" alt="{16D9EFB1-AC37-40E0-977A-F6F5962B5F41}" src="https://github.com/user-attachments/assets/a75fc9f9-cb41-45ce-807d-8253af3eb2d1" />
2. Set system hostname to web02-logan using nmtui
3. Restart the network using sudo systemctl restart NetworkManager
4. Check to see saved changes via Ip addr
> <img width="989" height="276" alt="{F8095EAB-7DAD-4D95-A49D-4E241C37F6A1}" src="https://github.com/user-attachments/assets/dc599423-88d2-40cb-a06f-f155b4234dda" />
5. Using sudo useradd -m Logan, then sudo passwd Logan, filling out password prompts, and usermod -aG wheel Logan (to add to sudo user group)

#### AD 02

1. Add web01 to the domain, DNS manager > logan.local > New Host (A or AAAA)
> <img width="555" height="443" alt="{EFDCFF18-F4A9-4B73-9D6D-424BD1A60F2F}" src="https://github.com/user-attachments/assets/7e7db679-60e4-4292-bdf1-39bf30ef5e12" />

#### SSH Security

Redhat based Linux servers often ship with SSH turned on.  This combined with a known "root" user who is able to attempt login remotely presents a security flaw that must be addressed by the systems administrator before the system is accessible over the internet.  The typical solution involves explicitly preventing root from logging in via the sshd_config file. -Lab Source

1. Vi /etc/ssh/sshd_config and correct the PermitRootLogin rule to say no 
> <img width="175" height="99" alt="{20CB7866-A1A5-4C55-923E-94F79369A28C}" src="https://github.com/user-attachments/assets/fb685045-fe79-4c7e-8f6e-bfa94977e9bd" />
2. Systemctl restart sshd

#### Deliverable 1

<img width="669" height="116" alt="{7D541BFD-B70D-4EC4-A443-BE75F69EE2C3}" src="https://github.com/user-attachments/assets/3347ee1b-79e8-467c-932d-ecaa0cd732d3" />


