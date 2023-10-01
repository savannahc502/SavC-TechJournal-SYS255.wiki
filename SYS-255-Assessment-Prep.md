Preparing for Week 6 Lab, where everything will be exploded back to ground zero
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


