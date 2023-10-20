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

## Apache Installation and firewall-cmd configuration
1. While SSH into web01-savannah, as root using `sudo -i`, run `yum install httpd`
2. Add ports 80/tcp & 443/tcp to the firewall permanently
   - [Configuring Firewall to Allow Incoming DHCP Requests](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-4%3A-DHCP#configuring-firewall-to-allow-incoming-dhcp-requests)
   - [Oracle: 15.2 Installing the Apache HTTP Server](https://docs.oracle.com/en/operating-systems/oracle-linux/6/admin/install-apache.html)
   - [RackSpace: Open ports in the Linux firewall to access POP and IMAP mail servers](https://docs.rackspace.com/docs/open-ports-in-the-linux-firewall-to-access-pop-and-imap-mail-servers)
   - [LinuxConfig: How to open http port 80 in Redhat Linux using firewall-cmd](https://linuxconfig.org/how-to-open-http-port-80-on-redhat-7-linux-using-firewall-cmd)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/3a31e6a0-da7a-4615-95ee-6ba68f55db8c)
* `firewall-cmd --add-port=80/tcp --permanent`
* `firewall-cmd --add-port=443/tcp --permanent`
* `firewall-cmd --reload`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/d9892492-9d73-4592-9ccc-2e71cb5e4146)

3. Enable and start the service if you have not already. If it has been enabled and started, go ahead and reset it (all from sudo still)
   - `systemctl enable httpd`
   - `systemctl start httpd`
   - or `systemctl restart httpd`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/993a6a9d-350b-4eb1-8e6b-2618eac9c1af)

4. Check the configurations with `firewall-cmd --list-all`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/4f4ff094-45bc-448d-b0d1-f09d457a6882)
* Test that by showing wks browsing to web01 by hostname

## Modifying the Apache Web Page

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/31bb7055-9bad-42a3-96c9-8b5560f11999)
* Message to the administrators on the webpage 
  - /var/www/html/.
  - /etc/httpd/conf.d/welcome.conf

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/ffb4b1b8-db3c-48cb-8393-109349b3fc9d)
* Before creating an index file, this is what appears when I run `cat` against `/etc/httpd/conf.d/welcome.conf`
* Go ahead and comment it all out

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/68687e37-eb36-4f42-a592-a2734adb4182)
* run `cd /var/www/html`
* run `vi /var/www/html/index.html`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/e246a980-8599-4bca-90a6-69ebacdc0ebf)
* The result is this -- test out by navigating to the server. 

## PHP (Hypertext Preprocessor) Scripting with Apache

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/c7af6e3c-1526-4059-9159-c7d4a08d8adf)
* Run `yum install -y php` while ssh in web01-savannah
* `systemctl restart httpd` to save changes


![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/9d755067-4e6c-48e9-9151-1b338d57827f)
* run `vi /var/www/html/index.php` from `cd /var/www/html` to create the new file. 
* Type the above or something similar in the actual file and test it. 
  - Vi doesn't always love to work on the ad so I'll use the workstation to remote in sometimes, but the screenshot above is for deliverable purposes. 
  - I used https://www.w3schools.com/php/php_examples.asp to mess around with the PHP scripting

## Linux Domain Join

**Lab Notes:** "We are currently administering systems using multiple credential stores.  Each Linux system has their own Local credentials (/etc/passwd and /etc/shadow), while Windows has both Local accounts and centralized AD domain accounts.  We are going to leverage Windows ADDS to consolidate our future Linux accounts." 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/a0c02759-9299-4bd7-9eb1-e467b3655b88)
* Since we are attempting to join a Linux CentOS machine to a Windows Active Directory
* Remember that timezones must be consistent among all your devices, both Windows and Linux
* `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`
  - This installs realmd, the application used for domain joining
  - The -y flag automatically answers yes to every install
  - The other programs are dependencies for realmd

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/802e2fc9-855a-4a52-9ad2-c184e553b4f2)
* Join the domain
* `realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`
  - replace the domain names with your domain, and the admin account you're using 
* `realm list` displays the confirmation of joining the domain. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/5894849a-c8a8-4d7a-a000-4928e94dbece)
* Check that it worked by logging in as the domain admin remotely to web01-savannah 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/4eb022b0-e5e6-4cc5-851e-48c9748c7bb1)
* You can also check the active directory to see that it has been added 
