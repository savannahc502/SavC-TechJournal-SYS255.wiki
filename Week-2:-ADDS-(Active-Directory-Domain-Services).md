Module 2: ADDS (Active Directory Domain Services)

# Summary of Lab-02 | Server 2019, ADDS and DNS

"Any sizable environment needs a Domain Name Server (DNS) so that you don't need to
manually associate IP addresses with hostnames. In Windows environments, you will often
find that the DNS Server and a directory lookup service called active directory are combined
on one platform. We will configure such a system on a Windows Server 2019 virtual machine
that provides domain name and active directory services for the 10.0.5.0/24 network" (Champlain Lab Joe Eastman). 

# Procedure of Lab-02 | Server 2019, ADDS and DNS

Deliverables PDF:

_**Hardware Setup**_

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/54d6542c-2e84-42a7-8541-7401784c7023)

* First, go into the settings of the ADS and connect the network adapter to the LAN as shown above. 
* Then, turn on the machine and change the administrator password when prompted. 
* Use all other default settings. 


_**Host and Network Configuration**_

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/8157bf92-428a-40fe-a460-63f2ee996ae1) 
![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/025c13a6-ea45-4867-97a1-f8aebd30cb2c)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/cc62cf5a-5f8e-484c-afab-6550a4d0e215)

`Important Reminders:`
> Make sure to `change the name` of the workstation to ad01-savannah before configuration so it isn't forgotten later!

> Make sure the `firewall is running` during the configuration of other workstations!

Find the server manager to begin configuration changes. You can also use the ethernet adapter options for IPv4 properties via the network icon on the bottom right in the taskbar.
* Control Panel > Network and Internet > `Network and Sharing Center`.
* Ethernet 0 Properties > IPv4 Properties > Internet Protocol Version 4
* Manually enter the IP addresses, as shown above. 
* `ad01-savannah was set to the IP 10.0.0.5`, `gateway and DNS are the fw01 of 10.0.5.2`
* Start the reboot. 




***
# Important Things to Note & Troubleshooting:

***
# New Tech Terms and Unfamiliar Steps
