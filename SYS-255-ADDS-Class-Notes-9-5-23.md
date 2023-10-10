Information on this page is either paraphrased or copied from Champlain College PowerPoints. This is for note taking and academic purposes only.

Notes Copied From https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/SYS-255-Notes-9.5.2023 

***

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

Lab notes:

In the lab you will see 2 zones, with a forward lookup zone and then the PTR in the reverse look up zone
* server manager found in the AD01 - makes configuration easier

Steps for setting up a box
* Cabling
* Configuration
* Network Connectivity
* Add a role in Windows for AD, ADDS, etc

Promote the server to the domain server
* The instant you take a server and make it a domain server you are promoting it
* AD, users, computers, policies
* When we are domain we have a domain!!!
* Domain controller that is hosting AD (it is not local to the account its local to the Domain)

AD01 --> local Admin (default) --> Loc vs. Domain Admin

Wk01 --> Local Admin (default)
        Loc

`There's a difference between the wk01 local admin, the domain-general user, and the domain admin`

YOU HAVE TO ADD TO THE AD (join to the domain)
* need to ask to join the domain (the workstation will ask the domain server) 
* Once you are allowed in you are now joined to the domain
* How do you want me to log in? (L.A, -loc, D.A), if you don't tell it where to go it will go to the default.

Focusing on DNS
* Have to provide it records - A record and a PTR record
* You have to do 3 names because you have 3 devices (3, A records, Wk01, FW, AD01)
* Three A's and Three Pointer records
* Create 2 domain users in your domain (name-reg and name-adm)
* Have to add them to the domain admin group
