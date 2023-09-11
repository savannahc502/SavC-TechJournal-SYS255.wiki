# DNS Assignment Setup: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/6dad1c95-e3db-4ae7-b06e-a9f39b5cfc1b)
* First, flush the DNS cache memory using the command `ipconfig /flushdns`. 
* Ping a non-existent website, the firewall, and champlain.edu. 
* Do this while running an ethernet wireshark capture. 

# DNS Assignment Deliverables:

> Contains notes from the lab, not the full deliverables. 

Deliverable 1: 
* Destination IP:  10.0.5.5 (adds server) 
* Destination Ports: 53 using the UDP (User Datagram Protocol). 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/aff0d194-189c-4af0-a18f-8f9f6f24d8f4)

Deliverable 2: 
* `DNS traffic always uses port 53 with UDP`
* Sometimes DNS will use TCP (Transmission Control Protocol) to communicate if a packet is too large for a UDP packet.
* Reference: [Is DNS TCP or UDP port 53? - Infoblox](https://www.infoblox.com/dns-security-resource-center/dns-security-faq/is-dns-tcp-or-udp-port-53/)

Deliverable 3: 
* The `filter for DNS traffic in Wireshark is simply dns`

Deliverable 4: 
* The authoritative name server section in Wireshark, if present in the DNS traffic, can be found as a drop-down in the bottom right window under the Domain Name System (response) frame. 

Deliverable 5: 
* The reply code section in Wireshark, can be found as a drop-down in the bottom right window under the Domain Name System (response) frame in the flags section. 
* The code for a website domain that does not exist is "reply code was No such name (3).” 

Deliverable 8: 

There are many DNS record types, here are just a few: 

<html><body>
<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-5eba8110-7fff-3826-a17e-b901dd5b1cf6">

DNS Record Type | Brief Description
-- | --
CNAME | Canonical Name (CNAME) is when the DNS database collects “aliases” of the domains. This means that instead of referring a query to an IP address, it will refer a domain request to another domain/subdomain.
A | Address (A) is maps domain names to IP addresses. This simply means that if the query asks for the IP of a domain, the record will give the corresponding IP if it has it.
PTR | Pointer (PTR) is used in reverse DNS lookup zones (similar to the week two lab setup we did). When an IP address is provided, it will give the corresponding the domain name (almost like the opposite of Address records).
MX | Mail Exchange (MX) directs an email send request to the mail server. The record will tell the email message how to route using the SMTP. The MX records keep all mail server domain names of a given domain organized.
NS | Name Server (NS) records keep track of which DNS server(s) are authoritative for a given domain. They can tell DNS queries where to find the the DNS server that has the information of which IP belongs to which domain.
SOA | Start of Authority (SOA) records administrative information for the domain. This includes the admin’s email address, domain updates, the primary authoritative nameserver, and refresh times. .
TXT | Text (TXT) records, which most domains have many of, are a place for administrators to add notes about the domain.
CERT | Certification (CERT) records store information about the certificates of IP addresses in the DNS.


References: 
* [What is a canonical name (CNAME) and how does it work?](https://www.techtarget.com/searchwindowsserver/definition/canonical-name) 
* [What is a DNS A record? | Cloudflare](https://www.cloudflare.com/learning/dns/dns-records/dns-a-record/) 
* [What is a DNS PTR record? | Cloudflare](https://www.cloudflare.com/learning/dns/dns-records/dns-ptr-record/) 
* [What is a DNS MX record? | Cloudflare](https://www.cloudflare.com/learning/dns/dns-records/dns-mx-record/) 
* [DNS NS record | Cloudflare](https://www.cloudflare.com/learning/dns/dns-records/dns-ns-record/) 
* [What is a DNS SOA record? | Cloudflare](https://www.cloudflare.com/learning/dns/dns-records/dns-soa-record/)
* [What is a DNS TXT record? | Cloudflare](https://www.cloudflare.com/learning/dns/dns-records/dns-txt-record/) 
* [ClouDNS: What is a CERT record?](https://www.cloudns.net/wiki/article/378/)