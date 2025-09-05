## Assignment Synopsis: 

Networking is key to systems administration.  In your previous classes (Network Fundamentals), you should have learned a bit about how DNS works and had the opportunity to use wireshark.  These skills should be part of your systems administration toolkit.  It's hard to debug a networking problem if you don't know what is going on under the hood.

***

### Assignment Procedure:

1. Install Wireshark from wireshark.org

2. Start an elevated command prompt 

3. ipconfig /flushdns

4. Begin a capture in Wireshark
> * Ping a non-existent site (yourname_abc.edu)
> * Ping an existing local host (fw01-yourname)
> * Ping an existing remote site (champlain.edu)

*** 

### Notes from Deliverables:

TCP will be used in DNS if the packet size exceeds what a single UDP packet can carry, which is 512 bytes (taken from IPv4 Standard) 

typing into the add a display filter bar will add a filter

finding a name server in wireshark will be located in the bottom DNS frame under authoritative nameservers

4. For use case 1, what are the authoritative name servers for the .edu top level domain?


5. For use case 1, Provide a screenshot that shows the reply code from your .edu lookup (note this will be part of the flags field)


6. For use case 2, provide a screenshot showing the Answer's section of the DNS response for the fw01-yourname query.


7. For use case 3, what server responds to the dns request for champlain.edu, & is it authoritative?


8. What are the different types of DNS Records?  Provide a brief description of each in your own words. There are dozens of DNS record types, so discuss the more common ones (< 10 of them) but more than (CNAME,A,PTR) discussed in class.

