# DNS Assignment Setup: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/6dad1c95-e3db-4ae7-b06e-a9f39b5cfc1b)
* First, flush the DNS cache memory using the command `ipconfig /flushdns`. 
* Ping a non-existent website, the firewall, and champlain.edu. 
* Do this while running an ethernet wireshark capture. 

# DNS Assignment Deliverables:

Deliverable 1:  The destination IP addresses for all of the DNS request packets are 10.0.5.5, which is the DNS ad-01.savannah server that I set up in lab two. This makes sense because DNS queries should be directed there now based on the configurations I did on the workstation. The destination ports are always port 53 using the UDP (User Datagram Protocol), as seen in the screenshot below. 