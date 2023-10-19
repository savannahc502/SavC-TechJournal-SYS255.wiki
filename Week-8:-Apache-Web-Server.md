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

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/0686f95d-547d-4e2c-ac2c-60e7f381b907)
* Restart the network with the `systemctl restart network`. After this command, when ifconfig is run, the new information will be available.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/8e84b7e8-c88c-4096-a0b7-175b3367250a)
* Run `useradd` savannah
* Run `passwd` savannah and will out the password prompts
* Run `usermod -aG wheel` savannah to add the new savannah to the admin ("wheel") group.
* This is the local admin account now -- test sign in and pinging for connectivity. 
  * [Setting up Users on CentOS](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-3%3A-Linux#setting-up-users-on-centos)

Other Important Steps: 
*  After all of this is completed, follow the steps in the procedure section of [Lab-02](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-2%3A-ADDS-%28Active-Directory-Domain-Services%29#procedure-of-lab-02--server-2019-adds-and-dns) under "DNS and DNS Record Setup" and create the new host for the Foward Lookup Zone (remember to check off PTR as well). This is being done on the ad01-savannah device.
* Secure SSH by disabling remote root login [SSH Login Lab](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-Securing-SSH-Lab)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/f0a42040-dd8c-48d5-a82f-062189dac223)
* Test SSH Login by using PuTTY on the ADDS (I like using workstation because it's faster) and logging in as the privileged user on the web server. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/c9db3fc0-19e1-4dc9-bea4-b12a62ff096c)
* You can also test it using SSH through PowerShell 

# Apache Installation and firewall-cmd configuration