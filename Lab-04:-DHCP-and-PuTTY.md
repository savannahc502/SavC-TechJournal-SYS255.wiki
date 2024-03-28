Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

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

`1. DHCP DORA Packets`

DHCP is a service that allows its clients to request dynamically assigned IP addresses so that the Network Admin does not have to statically assign all IP addresses (super important in a large environment). This is done through packet exchanges known as the DORA process. 

We tested this out in the lab -- by using Wireshark to capture the IP renewal process and filtering for the UDP 67, we can see the DORA process clearly: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/064c8bdd-8c3d-4b92-b190-dacb26471fa5)

* Discover Packet: this is the broadcast packet that the workstation is sending out in an attempt to locate the DHCP server it needs to assign its IP address
* Offer Packet: This is the DHCP server sending an IP address offer to the device, which requires acceptance. 
* Request Packet: This is the workstation receiving the offer, and then sending a "yes, please, thank you" back to the DHCP server, claiming the IP. 
* ACK Packet: This is the DHCP server responding to the workstation, stating that it has permission to update with the IP address. The acknowledge packet contains information like the IP address Lease time, DNS, etc. 

This process is very important since both the server and the workstation need to update their records according to the new assignments. It's also important to note that IP Dynamic Addressing is on a "first come first serve" basis -- the DHCP will assign based on the next lowest value available IP. 

References: 
* https://www.pynetlabs.com/what-is-dhcp/
* https://www.geeksforgeeks.org/how-dora-works/

`2. DHCP and DNS Relationship`

Check out my [DNS Overview](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-DNS-Overview) first. 

The DHCP Server is responsible for dynamically assigning IP addresses, and other network parameters, to the devices on a given network. The Domain Name System (DNS) Servers are responsible for translating the domain names like google.com into computer-readable IP addresses. When dynamically assigning IP addresses, the DHCP Server will provide information other than the IP that allows the client to properly connect to the LAN and the internet. This includes the DNS server, which in our LAN is 10.0.5.5. In the screenshot below, you can see the DNS information sent to the workstation in the ACK packet: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/aeecf5eb-db94-48ef-b6dd-ab2dceac100c)

References: 
* https://community.fs.com/blog/dhcp-and-dns-difference.html
* https://its.umich.edu/enterprise/wifi-networks/dns-dhcp
* https://www.univention.com/blog-en/2019/03/brief-introduction-dhcp-dns/
* https://www.cloudns.net/blog/dns-vs-dhcp/

`3. DHCP Options and BOOTP`

DHCP is the modern version of BOOTP, which was a manual way of assigning IP addresses and subnet masks. BOOTP offered parameters for networking, firmware, and software. With DHCP, the client can request options along with the IP address in order to gain more useful information. One of those options is DNS Server information, as I touched upon above in answer 2 (that's how I found this topic). 

Common DHCP options include subnet masks, gateway information, DNS server location, lease time, hostnames, and more -- and all of the DHCP options have number codes to go with them, as specified in the RFC for DHCPv4. 
> The RFC (Request for Comments) is a document that holds specifications for a recommended technology. "RFCs are used by the [Internet Engineering Task Force](https://www.pcmag.com/encyclopedia/term/internet-engineering-task-force) (IETF) and other standards bodies. First used during the creation of the ARPAnet protocols back in the 1970s, the IETF has published more than 3,000 RFCs, all of which can be looked up at [www.ietf.org/rfc.html](http://www.ietf.org/rfc.html). See Internet Engineering Task Force" (https://www.pcmag.com/encyclopedia/term/rfc).

I found the options that the client was requesting from the DHCP Server under the Discover Packet, under the "Option: (55) Parameter Request List": 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/8fc6cf8e-0ac2-4aa5-a2b3-049b24b06ff4)

References: 
* https://efficientip.com/glossary/dhcp-option/
* https://www.iana.org/assignments/bootp-dhcp-parameters/bootp-dhcp-parameters.xhtml (not super helpful for my responses but interesting) 
* https://www.geeksforgeeks.org/dhcp-bootp-statistics-in-wireshark/ 

## Helpful Links
* VI Information and Commands: https://www.computerhope.com/unix/uvi.htm#Making-Simple-Changes 
* Linux Static and Dynamic IP Addressing: https://www.redhat.com/sysadmin/static-dynamic-ip-2 