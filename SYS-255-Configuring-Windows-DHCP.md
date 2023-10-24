# Network Setup Week 8: 
Current Machines:
* Domain: savannah.local
  - Domain Admin: savannah.ciak-adm 
* ad02-savannah
  - ad-assessment2-SYS-255-**03**-savannah.ciak
  - 10.0.5.6/24
* wks02-savannah
  - wks-assessment-SYS-255-02-2-savannah.ciak
  - Client of DHCP, dynamic IPv4 addressing --> DHCP down though! Temp is 10.0.5.100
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

# Configuring Windows DHCP in AD on FS

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/f38d66ac-8ea0-4749-992a-1b3d2459efff)
* On the AD's Server Manager, Install the DHCP Role on FS01

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/1418b0d1-f0be-4794-91f1-630eded407e5)
* This will pop up after, allowing domain admin control 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/612b2191-a663-41af-ab07-accb81cbaa19)
* Add RSAT (remote management) DHCP tools so that you can have a GUI on the AD to configure the FS

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/2cd0331b-ce93-4bea-ba2a-81d7e1a4178c)
* You should now have the ability to configure DHCP setting on the FS server through the AD server

# Configuring DHCP Windows Scope
"After you have installed the DHCP service and started it, you must create `a scope`. The scope is a range of valid IP addresses available for lease to the DHCP client computers on the network. Microsoft recommends that, each DHCP server in your environment has at least one scope that does not overlap with any other DHCP server scope in your environment." 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/f4b45cf4-ae57-433e-9595-3decd18b6948)
* Add a new scope in the DHCP Manager tree for IPv4

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/a7ef5b30-f622-4346-a56f-47f5b7283cac)
* Naming convention -- in a real environemtn this should be named so it can intuitevely be understood

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/28ca3ec1-4d46-49bd-98b6-9efc92d64d1c)
* Set the IP range to 10.0.5.150-175

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/b8343d0b-574a-4f3f-a83f-1fba3d3187f3)
* Set lease duration to 12 hours

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/be7f4f74-dcb3-4028-8f1f-503f19372026)
* Set the default gateway to the firewall

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/438696f0-64c4-452c-8e50-1ee387affca4)
* Add the ad02-savannah as the DNS server -- validation will appear for a few seconds

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/a045cc3c-3431-4511-bc4b-84c51adcf2c8)
* The DHCP Manager should look like this now

# Testing the new DHCP on Workstation

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/2828b9af-befa-416c-aafb-6cdd37d2bda0)
* Change to workstation back to dynamic addressing 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/04cb98a2-fb83-4620-bf4f-076e80e8a606)
* Run `ipconfig /release` and `ipconfig /renew`
* Run `ipconfig /all` to check that the correct IP range and release time is set. 
`* Make sure to restart the workstation so that it grabs the new DHCP IP address`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/d07e5ebb-12a7-4ea4-b2e4-030cebf0bb33)
* Verify by entering DHCP Server tools on the Ad and look at the address leases

Resources
* https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/install-configure-dhcp-server-workgroup
* https://www.techtarget.com/searchnetworking/tip/A-guide-to-Windows-DHCP-server-configuration