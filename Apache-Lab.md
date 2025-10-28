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

<img width="748" height="343" alt="{FE730F2E-ADCE-45F4-93EC-DCC42DE41B62}" src="https://github.com/user-attachments/assets/74ca8c5d-978b-448f-9a33-cc8367379afe" />

#### Installing Apache (HTTPD)

1. Add ports 80 and 443 to the firewall using sudo firewall-cmd --permanent --add-port=80/tcp --add-port=443/tcp
2. Reload firewall config and verify the firewall is open using sudo firewall-cmd --reload && sudo firewall-cmd --query-port=80/tcp --query-port=443/tcp (should warrant a "yes")(if an error is encountered check apache error logs using sudo journalctl -u httpd)
3. Enable the HTTP Daemon to start on boot, start the apache service, and check the status using sudo systemsctl enable httpd && sudo systemctl start httpd && sudo systemsctl status httpd | grep -i "active"

#### Deliverable 2

<img width="771" height="420" alt="{30BC0707-1515-4D80-9D38-BF3BB0E2F49A}" src="https://github.com/user-attachments/assets/3501f6a4-7bba-41d1-8be7-d038d7d74857" />

#### Deliverable 3

<img width="749" height="581" alt="{7DF2B533-998D-4C9A-B9FD-285B60190FF9}" src="https://github.com/user-attachments/assets/349ab1ed-edee-41e6-be8f-3751830b3518" />

#### Web Page

1. Remove the default landing page by navigating to /etc/httpd/conf.d/welcome.conf and commenting out all the lines
2. Create a new default landing page by vi /etc/www/html/index.html and creating a html page

#### Deliverable 4

<img width="734" height="297" alt="{3B93BF0E-8411-4CCF-927E-53ECAB619339}" src="https://github.com/user-attachments/assets/4f17409d-2239-48d6-9bdb-ec84fe468b3b" />

#### PHP 

> Static content is useful, but today's web applications are powered by dynamic data and rendered via scripting languages such as [PHP](https://en.wikipedia.org/wiki/PHP).  You will need to restart httpd after installing PHP.

1. Install PHP using dnf install -y php
2. Restart httpd/check status post restart
3. Cd /var/www/html into the directory
4. edit vi /var/www/html/index/php and work with the file

```

# You can either use & modify the script shown below, or develop your own. Provide a screenshot showing both the PHP code and how it is rendered similar to the screenshot below. Make sure you access this site by hostname.

<?php

echo "HELLO SYS255</br>";
for($x=1; $x <= 10; $x++)
{
     echo "X is now: $x</br>";
}
?>

```

#### Linux Domain Join

We are currently administering systems using multiple credential stores.  Each Linux system has their own Local credentials (/etc/passwd and /etc/shadow), while Windows has both Local accounts and centralized AD domain accounts.  We are going to leverage Windows ADDS to consolidate our future Linux accounts.

1. Install Realmd using dnf install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
2. realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local