DNS- Domain Name System

Without DNS internet would collapse 

DNS is used to translate a Domain Name into an IP (Internet Protocol) address
google.com. -> 8.8.8.8

Dns allows for more memorable names to be translated into the IP numbers

www.Google.com is really www.google.com.
end dot represents the root of the Internet's name space
The root - invisible dot at the end of every fully qualified domain name 

when typing in address, computer and browser tries to determine what the IP is first, configured on pc or in memory. browser and OS dont know so the OS asks a resolving name server withing the OS.
One thing resolving name servers should know is where to find the root
Root name server - 
Com name servers (Top level domain name servers) - 
Authoritative name servers - holds the definitive and most current DNS records for a specific domain name (final say) 
domain's registrar - a business that handles the reservation of domain names as well as the assignment of [IP addresses](https://www.cloudflare.com/learning/dns/glossary/what-is-my-ip-address/) for those [domain names](https://www.cloudflare.com/learning/dns/glossary/what-is-a-domain-name/). Domain names are alphanumeric aliases used to access websites (CloudFlare)
If the root name server does not know the address the root name server should provide the address for the COM top level domain server, then if the top level domain name server cannot provide it should go to the authoritative name server 
The registrar is in charge of recording the address of a domain's name

Port 53 on UDP and TCP
The Root --> Hostname --> OS Cache --> Resolving Name Server --> Root Name Server --> Top Level Domain Server --> Domain Registrar --> Authoritative Name Server

