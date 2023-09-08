Module 2: ADDS (Active Directory Domain Services)

# Summary of Lab-02 | Server 2019, ADDS and DNS

"Any sizable environment needs a Domain Name Server (DNS) so that you don't need to
manually associate IP addresses with hostnames. In Windows environments, you will often
find that the DNS Server and a directory lookup service called active directory are combined
on one platform. We will configure such a system on a Windows Server 2019 virtual machine
that provides domain name and active directory services for the 10.0.5.0/24 network" (Champlain Lab Joe Eastman). 

# Procedure of Lab-02 | Server 2019, ADDS and DNS

Deliverables PDF: [Ciak Deliverables Lab 02 Server 2019, ADDS and DNS SYS255-1.pdf](https://github.com/savannahc502/SavC-TechJournal-SYS255/files/12555014/Ciak.Deliverables.Lab.02.Server.2019.ADDS.and.DNS.SYS255-1.pdf)

_**Hardware Setup**_

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/54d6542c-2e84-42a7-8541-7401784c7023)

* First, go into the settings of the ADS and connect the network adapter to the LAN as shown above. 
* Then, turn on the machine and change the administrator password when prompted. 
* Use all other default settings. 


_**Host and Network Configuration**_

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/8157bf92-428a-40fe-a460-63f2ee996ae1) 
![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/025c13a6-ea45-4867-97a1-f8aebd30cb2c)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/c05356b7-cbf6-401e-8da4-bf1adcd99dbf)

`Important Reminders:`
> Make sure to `change the name` of the workstation to ad01-savannah before configuration so it isn't forgotten later!

> Make sure the `firewall is running` during the configuration of other workstations!

Find the server manager to begin configuration changes. You can also use the ethernet adapter options for IPv4 properties via the network icon on the bottom right in the taskbar.
* Control Panel > Network and Internet > `Network and Sharing Center`.
* Ethernet 0 Properties > IPv4 Properties > Internet Protocol Version 4
* Manually enter the IP addresses, as shown above. 
* `ad01-savannah was set to the IP 10.0.5.5`, `gateway and DNS are the fw01 of 10.0.5.2`
* Start the reboot. 

_**Check Networking**_

Use the `ping` and `whoami` commands in PowerShell to check that the hostname and connectivity are all set.

_**Installing the ADDS Role on the Workstation**_

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/ad0a5666-967a-4aa0-9264-52b7011ab08b)

* Open Server Manager, go to the Manage tab in the top right corner, and select "add roles and features."
* Select "Active Directory Domain Services" (ADDS) in the features section (other defaults are fine). 
* The pop-up above will appear. Click Add Features. 
* Continue to the confirmation page and click "restart the destination server automatically if required. 
* The installation and subsequent restart will occur. 

_**Promotion to Domain Controller**_

The server ad01-savannah needs to be set to be the primary domain controller for the savannah.local domain.
> Make sure hostname is set before this step!

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/5a32d989-f0c6-4a34-82c1-d77c5621aba2)

* Click on the promotion hyperlink as shown in the image above. The pop-up below will appear. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/54104fdb-9ce6-4b96-8854-c546ffec2bb6)

* Click on `"Add a new forest"` and name the root domain name as `savannah.local`
* Set the DSRM password and remember it. Continue with other default settings. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/2a5b7367-0a6b-4995-bc8a-90e1403e97a4)

> The error above will appear due to the explanation below: 

"Because we gave our environment a .local top-level domain(TLD), an error is indicated during installation. Valid top-level domains are domains like .com, .gov, .edu, .net. Because this is an internal domain, we will leave it as is. The naming of local domains is the subject of many debates among systems administrators" (Joe Eastman Champlain College Lab). 

* After the reboot, `you will log in as the Domain Administrator (SAVANNAH\Administrator) instead of the Local Administrator`.

_**DNS and DNS Record Setup**_

"After installation and a lengthy reboot, you will find that your ad01 server's network configuration has changed somewhat. Your DNS server now points to 127.0.0.1 (which is the local loopback adapter for ad01, i.e. it’s pointing back to itself), and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS Server" (Joe Eastman Champlain College Lab). 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/a4dbb251-b8b1-4733-ba8e-d544f71ee118)
![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/33873898-559c-447f-be75-cae99542836c)

Pull Up DNS Manager from the Server Manager Application, as shown above. 
* `Server Manager --> DNS --> DNS Manager --> Expand Reverse Lookup Zones --> Right Click "New Zone"`
> We must do the reverse lookup first because we cannot get a hostname by IP address until we can get an IP address by hostname. 
* Use the defaults and add a Network ID for 10.0.5

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/a198eab7-0add-453f-a5ed-b19a10b119a9)

> This will create a reverse primary lookup for all IP addresses in the 10.0.5.0/24 Network. 

* Next, find and expand the `forward lookup zone --> Right-click savannah.local --> New Host (A or AAAA) --> Add fw01 information --> Create associated pointer (PTR) record --> add host` as seen below.
> Entry for ad01.savannah should already be there

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/abdf3ba2-f8ff-4638-94df-97ed43784ac7)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/97eb54f1-5ef6-4b59-a412-d85dec71f09c)

* The reverse DNS entry for fw01 and ad01 should be in the 5.0.10 reverse lookup zone, refresh if need be. It should appear as below. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/6bcb31f5-2ffb-4938-bca2-0fcc9d262a4b)

**_Create Named Domain Users on ad01_**

Now we need to add a named domain admin account and a named non-privileged domain user account. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/ad14c3a2-7b83-419f-a771-70abc9befc88)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/88931a52-acdc-4ca3-82b2-063085581fb8)
* AD DS --> Right Click AD01 --> Active Directory Users and Computers --> User's Folder --> Right Click New --> User

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/2c02322b-c273-4ec1-bf87-14db348fa2bb)
* Fill out the information above. `Use -adm to make the admin status obvious`. 
* `Uncheck user must change password` when setting up the user password. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/63517740-9512-4d27-b170-e1dc5f05d02b)
* `Right-click on the user name --> Add to a group`
* In the type-in box, write `Domain Admins and click check names`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/078ede13-fdc2-41f2-9b7f-495280cdcd65)

* Do the same process for a non-privileged account, but skip adding to the domain admins group. 
> From now on use the AD logins for enterprise configurations

_**Preparing wks01 to join yourname.local**_

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/1f90a14c-e62c-4b14-af38-45ed7d811ee8)
* Change the preferred DNS server for wk01-savannah to 10.0.5.5 (the ad01-savannah) since the reverse lookup is all set. 
* Control Panel > Network and Internet > `Network and Sharing Center`.
* Ethernet 0 Properties > IPv4 Properties > Internet Protocol Version 4

_**Joining wk01 to the new domain**_

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/5a1deb94-be2a-42ae-98c7-c33af26275fc)
* `Control Panel > System and Security > System > Change Settings > Change (for name or domain) > Click Domain > Write "savannah"`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/a4f66da6-4dc1-4ed8-aa84-83fb4acaba47)
* When prompted for "name and password of an account with permission to join the domain," use the admin account just created on ad01. 
* Restart, all set. Move on to deliverables. 

***
# Important Things to Note & Troubleshooting:
* Make sure to change the name of the workstation to ad01 or something before configuring the ADDS!
* Make sure the firewall is running whenever doing configurations 
* Keep track of passwords and the different local users, local admins, domain users, and domain admin accounts!
* Configure reverse primary lookup before doing the forward lookup configurations.

***
# New Tech Terms and Unfamiliar Steps

* **Foward Lookup vs. Reverse Lookup**: 
* **Active Directory**: 
* **DNS**: 

**References:**
* DNS: https://www.cloudflare.com/learning/dns/what-is-dns/ 
* ADDS: https://www.techtarget.com/searchwindowsserver/definition/Active-Directory
* DNS Lookup: https://www.cbtnuggets.com/blog/technology/networking/forward-vs-reverse-dns-lookup-zones-do-you-need-both