# Summary of Apache Lab 08

## Network Setup Week 8: 
Current Machines:
* Domain: savannah.local
  - Domain Admin: savannah.ciak-adm 
* ad02-savannah
  - ad-assessment2-SYS-255-**03**-savannah.ciak
  - 10.0.5.6/24
* dhcp02-savannah
  - dhcp-assessment-SYS-255-02-savannah.ciak
  - 10.0.5.33/24
* wks02-savannah
  - wks-assessment-SYS-255-02-2-savannah.ciak
  - Client of DHCP, dynamic IPv4 addressing 
* fw02-savannah
  - fw-assessment-SYS-255-02-savannah.ciak
  - 10.0.5.2/24
* fs01-savannah
  - fs01-SYS-255-02-savannah.ciak 
  - 10.0.5.8/24

New Machine: 
* web01-savannah
  - web01-SYS-255-02-savannah.ciak 
  - 10.0.5.4/24

# Procedure of Apache Lab 08

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/4678966f-4208-42db-8d16-eb47db749bb2)
* Launch the machine and use the default credentials (on canvas) > `don't forget to change to manual`
* Launch [nmtui](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-3%3A-Linux#nmtui-application) and complete the above configurations
* Also change the hostname to web01-savannah


* Restart the network with the `systemctl restart network`. After this command, when ifconfig is run, the new information will be available.