Notes Copied From https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/SYS-255-Notes-9.5.2023 

[Microsoft Active Directory](https://en.wikipedia.org/wiki/Active_Directory)
* Critical for infrastructure
* Its your admin power stuff

Active Directory
* When you install AD you get a free DNS server
* AD needs DNS to function
* managing the classes within an object

Domain
* the jurisdiction in which resources fall under ----> google or chaplain is a domain
* The back row of the SYS classroom is a domain and all the students sitting in the back row fall under the domain

Object
* a data field that has unique attributes and behavior

DNS- Domain Name system 
* name resolution, putting an IP address to a name
* example: contacts in ur phone, know the name not the number
> https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-DNS-Overview

DNS records
* A record - Name to IP address (95% of all your browsing is A record)
* www record = web server IP (if we had a web server in our environment, www is telling dns to look for the IP addresss)
* mx (mail exchange)
* A, WWW, and Mx all are going FORWARD
* PTR is a pointer record ---> IP to name (its going BACKWARDS)

In the lab you will see 2 zones, with a forward lookup zone and then the PTR in the reverse look up zone