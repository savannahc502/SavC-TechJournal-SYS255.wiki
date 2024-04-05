# Build Documentation: Manual LEMP Stack Installation
This section of the documentation will walk through how to create a LEMP stack on a CentOS 7 Linux Virtual Machine manually. 

***Assumptions***
* LAN is established and is controlled by a domain controller/admin. 
* An AD/DNS Server is properly configured. 
* A Firewall Server is properly configured. 
* You have some familiarity with CLIs. 
* You have some familiarity with configuring devices on your LAN. 
* You have some familiarity with Vim file editing. 
* Anything italicized in this section is something you should run as a command. 
* Some of the documentation may have to change for you build depending on hostnames, domain names, and IP addresses 


***Setting up the CentOS Virtual Machine:***
* Take a snapshot of the virtual machine before proceeding with the Lab. 
* Connect the network adapter to your LAN
* Turn on the machine and login using the default password provided by the instructor. 
* Type nmtui to open the Nmtui confgiruation GUI 
  * Click on the "Edit a connection" option
  * Go to ens192 (you're using the up/down arrows to navigate)
  * Change the IP Configuration to manual.
  * Add the address with the subnet mask, gateway, DNS server, and domain
    * IP address (ours is 10.0.5.16/24) 
    * Gateway/Firewall (ours is 10.0.5.2) 
    * DNS Server (ours is 10.0.5.6) 
    * Seach domain (ours are savannah.local or lily.local)
  * Check that automatically connect is selected
  * In the hostname, name it “bobhaters”
* Exit Nmtui and run `sudo systemctl restart network`
* Setup the Admin User: 
  * `useradd admin`
  * `passwd admin`
  * `usermod -aG wheel admin`
* Setup a DNS Record for Foward and Reverse Lookup of the New Machine
  - Follow the steps in the procedure section of [Lab-02](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-2%3A-ADDS-%28Active-Directory-Domain-Services%29#procedure-of-lab-02--server-2019-adds-and-dns) under "DNS and DNS Record Setup" and create the new host for the Foward Lookup Zone (remember to check off PTR as well). This is being done on the AD/DNS device.
* Secure SSH by disabling remote root login [SSH Login Lab](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-Securing-SSH-Lab)


