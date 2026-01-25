### Lab Synopsis:

Allowing remote access to a known user account like Administrator or Root is a terrible idea!  It allows an attacker to conduct an exhaustive attack using dictionaries of passwords against these known user accounts.  

A security best practice is to disable Remote Access as root. -Lab Source

#### Securing SSH from remote access

1. sudo vi /etc/ssh/sshd_config

2. See the line "#permitrootlogin ___" and change it to "permitrootlogin no"

3. Save the change and run the following command to restart the service using sudo systemctl restart sshd, and now the server should be protected from SSH root login

**** 

/var/log/btmp versus journalctl -u sshd

/var/log/btmp: keeps a note of all failed login attempts.

journalctl -u sshd command will display all logged entries related to the sshd.service unit, from the earliest available entry to the most recent.

