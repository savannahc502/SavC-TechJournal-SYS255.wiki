# Network Setup Week 8: 
Current Machines:
* Domain: savannah.local
  - Domain Admin: savannah.ciak-adm 
* ad02-savannah
  - ad-assessment2-SYS-255-**03**-savannah.ciak
  - 10.0.5.6/24
* wks02-savannah
  - wks-assessment-SYS-255-02-2-savannah.ciak
  - Client of DHCP, dynamic IPv4 addressing 
* fw02-savannah
  - fw-assessment-SYS-255-02-savannah.ciak
  - 10.0.5.2/24
* fs01-savannah
  - fs01-SYS-255-02-savannah.ciak 
  - 10.0.5.8/24
* web01-savannah
  - web01-SYS-255-02-savannah.ciak 
  - 10.0.5.4/24

# DHCP IS DOWN! COME ON BOBBY!

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/e0b2f656-f6a4-43a5-a03f-1e17359641db)
> Here is the Lab "Ticket" 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/f14cc9a3-4318-497d-9ea3-f7b051261e11)
* First, give the workstation a static IP address so that it can function without the DHCP temporarily. Workstation is the only DHCP client right now. 


Resources
* https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/install-configure-dhcp-server-workgroup
* https://www.techtarget.com/searchnetworking/tip/A-guide-to-Windows-DHCP-server-configuration