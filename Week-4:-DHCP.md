## Summary of Lab-04: DHCP and PuTTY
In this lab, we had to access the CentOS DHCP server through SSH, which could be done through Powershell and/or the PuTTY application. While the lab specifies that the PuTTY application should be downloaded on the AD Server, I found that the AD server ran very slow. Instead, I used the PuTTY application on the workstation (wks01-savannah) to remote into the DHCP server to install the DHCP services. 

Once remote in, we used the [Vim Text Editor](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-Linux-Assignment#4-vim-and-nano). This was done so we could edit the etc/dhcp/dhcpd.conf file and add the network configuration and lease times (self-researched). It's important to remember to restart the machine every time you make edits, and don't forget to run `systemctl enable dhcpd` first. Then you have to allow the server to receive DHCP requests via the command line, using firewall-cmd --add-service=dhcp --permanent. More detailed steps can be found below in Procedure, with screenshots. 

## Procedure of Lab-04: DHCP and PuTTY
* Log into the workstation with the savannah.ciak-adm@savannah login. 
* Use either PuTTY (downloaded from the internet) or Powershell SSH from AD01 to the CentOS server. 
* Disable IE Enhance Security Configuration through Server Manager if you're on the AD01 before downloading PuTTY
* I continued to do this on the workstation -- in the browser, navigate to putty.org and download the 64-bit version. 
* Open PuTTY and connect using the hostname dhcp01-savannah, port 22, SSH, as shown below: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/ec1ae3cc-3c36-4a9d-950c-fbc463d3a532)
* Login in as savannah. You can use the `pwd`, `hostname`, and `whoami` to confirm successful login. 
* Install dhcp services using `sudo yum install dhcp`, as shown below: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/037d0116-28fd-4575-bd00-347631583216)

### Configuring DHCP Services
* Run the `sudo -i` command to enter a privileged root session. 
* Run the `vi /etc/dhcp/dhcpd.conf` command to open the VIM text editor on the DHCP Server configuration file. Type exactly what is below (_**note the screenshot says hermione -- I later fixed it to say savannah**_). 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/7defa74c-a1c6-43a2-8425-950bad378899)
* Type `"i" while in the file to enter editing mode`, use the arrow keys to move around, type escaping to no longer be editing, `type ":wq" or ":q!" (quite and save or quite and don't save)`. 

### Helpful Vi Commands from @Hsanokklis
* https://www.computerhope.com/unix/uvi.htm
* https://www.cyberciti.biz/faq/how-do-i-save-changes-in-vim/

* vi filename or vim vim filename

Goes into the file
* h --> left
* j --> down
* k --> up
* l --> right

Esc: Cancel any command you've started typing
Return: Complete certain commands and execute them
Delete: Interrupts anything that the editor has been doing and brings you back to the default state of the editor
:w - will write the contents to save them
:q - This will quit vi
i - will allow you to start typing in vi

### Starting DHCP Services
* Whenever chasing a configuration file, you need to start or restart the service. 
* Acting as root, use the `systemctl start dhcpd` command. We are starting instead of restarting right now since this is the first time we are launching the service. You can run `systemctl status dhcpd` to check that it worked after: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/02598ee6-5f28-4f91-92f8-0d965d31036b)
* After the first start command, make sure to run `systemctl enable dhcpd` so the service does not fail when rebooted. 
![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/d11d392f-56a5-466e-bb15-2642337cc491)

### Configuring Firewall to Allow Incoming DHCP Requests
* Use the command `firewall-cmd --add-service=dhcp --permanent` and then use the command `firewall-cmd --reload`. This permanently allows the DHCP to receive incoming requests. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/907b3b8d-d750-455b-8a9f-b294b5406f5a)

* Type exit to leave. 

### Procedure of Windows 10 DHCP Client
* Go into the IPv4 Properties settings and change the static IP addressing to "Obtain an IP address automatically" and "Obtain DNS Server address automatically". 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/c4b2e4d6-e708-4381-ad52-22bcd0ff9c5b)
* Check that this has worked by looking for the DHCP Server IP address (10.0.5.3) in the command prompt of the Windows 10 Client with the `ipconfig /all` command. 

### Editing Lease Time for DHCP 
* `ipconfig /release` and `ipconfig /renew` in Windows PowerShell will release and then renew the IP Address that it is dynamically being assigned. 

To edit lease time for the DHCP, use the `vi /etc/dhcp/dhcpd.conf` to go back into the file. There, you will type what is pictured below. 
* default-lease-time
* max-lease-time
* Lease times are done in minutes, you can use hashtags to add comments (similar to Python). 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/d015a295-c73a-4e29-98d5-ef38c4c676ac)

Reference: https://www.redhat.com/sysadmin/static-dynamic-ip-2

## Notes and Troubleshooting
* Most noteworthy issues were navigating the VIM text editor. Use the [Vim Text Editor](https://www.computerhope.com/unix/uvi.htm#Making-Simple-Changes) documentation to aid in this.

## DHCP and Wireshark: Further Research 

Instructions: Explore 3 other items related to DHCP, and dig into their related Wireshark captured packets.

1. DHCP DORA Packets

2. 

3. 

## Helpful Links

* VI Information and Commands: https://www.computerhope.com/unix/uvi.htm#Making-Simple-Changes 
* Linux Static and Dynamic IP Addressing: https://www.redhat.com/sysadmin/static-dynamic-ip-2 