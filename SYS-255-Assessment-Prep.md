Preparing for Week 6 Lab, where everything will be exploded back to ground zero.
***

# Current Network Diagram

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/b3e7520c-ee16-44e1-94e1-ad94fb56f849)

Firewall:
- fw01-savannah
- Network adapters to LAN and WAN configured using em0 and em1
- pfSense opensource firewall services: acts as gateway, upstream DNS, and firewall
- LAN: 10.0.5.2/24
- WAN: 10.0.17.103/24

Active Directory:
- ad01-savannah
- Network adapter to the LAN
- A workstation configured with Server Manager to provide Active Directory and DNS services. 
- 10.0.5.5/24

DHCP:
- dhcp01-savannah
- Network adapter to the LAN
- Linux CentOS - only a CLI, no browser 
- Remote access via SSH or PuTTY
- Provides dynamic IP addressing to clients 

Workstation:
- wks01-savannah
- Access pfSense via browser for configurations 
- Network adapter to the LAN
- Client of the DHCP (needs static IP before that)

# Overall Doomsday Plans

[Firewall:](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-1%3A-Virutal-Firewall-and-Workstation-Configuration)
* Set the cabling/interfaces in VSphere
* Use the Firewall console to link IP address to em0/em1 cables

Workstation:
* Set the cabling/interfaces
* Login using guest credentials
* IP address, subnet, DNS, default gateway. 
* Hostname
* Add local user account and give it admin privileges 
  - Access pfSense from web browser
    - Set domain name
    - Allow RFC 1918 to allow private addresses from the WAN
    - Hostname
    - DNS 8.8.8.8

[ADDS:](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-2%3A-ADDS-%28Active-Directory-Domain-Services%29)
* Set the cabling/interfaces
* Hostname, IP, subnet, DNS, gateway
* Add local user account and give it admin privileges
  - Server Manager
    - Make AD discoverable, install ADOS
    - Promote to Domain Controller (Check Hostname beforehand!) 
    - Create regular and admin accounts for the Domain
  - DNS
    - Create reverse lookup for FW and WKS, and A records (ensure PTR is set)
  - WKS
    - Change DNS to AD server 
    - Make the workstation a client of the ADDS

[DHCP:](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-4%3A-DHCP) and [Linux](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-3%3A-Linux)
* Set the cabling/interfaces
* Use [nmtui](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-3%3A-Linux#nmtui-application) to set the IP, DNS, and Hostname
* Create a user account and elevate to wheel (admin)
* Reboot
  - ADDS: add the DHCP server with A and PTR records
* Install DHCP with `sudo yum install dhcp`
* Edit the dhcpd.conf file using PuTTY and the vi application
  - IP, Subnets, Routers ; Address Range ; Domain name ; Lease times
* Use the enable command, start the service, and use firewall-cmd --add-service=dhcp --permanent BEFORE restarting to save configurations. 
  - WKS01: change IPv4 settings to be dynamic 

Configure [Group Policies](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-ADDS-and-Group-Policy-Assignment) or [Linux File Permissions ](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-Linux-File-Permissions) if Need Be