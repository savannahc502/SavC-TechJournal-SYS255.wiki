Screenshots are from Joe Eastman's Google Slide Presentation "DHCP + SSH + Linux Permissions" at Champlain College. 

Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

* What is DHCP: https://www.techtarget.com/searchnetworking/definition/DHCP

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/5bf9db3b-fc38-459d-a222-c7cfb5e48e27)
* DORA

Transport Layer: 
* DHCP cannot use TCP as the transport protocol because TCP requires both end-points to have unique IP addresses. Therefore, it uses UDP. 
* DHCP uses UDP port 67 on the server side and UDP port 68 on the client side.

Keywords: 
* Scope: Range of IPs a DHCP server can lease out (determined by network ID and subnet mask).
* Lease: Temporary assignment of IP for DHCP client, managed by DHCP server. T1 = 50% of lease, T2 = 87.5% of lease.
* BOOTP: Older protocol which DHCP replaces w/ extra features.

Clients and Services: 
* Only the workstations that are clients will become DHCP clients because they do not provide services, unlike our ADDS. 
* Clients of the DHCP will be dynamically assigned IPs, devices providing services should be statically configured. 

DHCP Lab
* Install and configure the DHCP Server on dhcp01
* Reconfigure wks01 to be a DHCP client
* Observe the DHCP messages on the dhcp01
* Use Wireshark to capture DHCP messages

Securing SSH Assignment: 
* Disable Remote SSH access as Root since remote attackers tend to use it 
* Show logs on DHCP01 that root can no longer remote via SSH
* Identify Root's User ID and how it relates to the login

Linux File Permissions Assignment: 
* Three user based file permission groups in Linux: Owner, Group, All Users
* Owner: the singular owner of a file or directory
* Group: the group of users that have been assigned to a file or directory
* All users: all users on the OS

* Three file permission types: Read, Write, Execute (RWX)
* Read: allows to read file contents
* Write: allows to modify the file contents
* Execute: execute file or view contents of directory 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/99476cdb-7ef5-442e-b90b-c4ff4dea50db)
* Permissions are grouped in the order of owner, group, all users. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/09b2b166-48f5-4fe1-b239-dfb71a94099b)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/434b3e05-6557-476c-96cf-c62920f5277e)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/b18ea9b1-b618-43b1-8df0-e9cc506eefe2)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/1963aa49-46bd-4e9e-a837-53ae9eb13377)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/6fd00fa7-3e07-4360-ad7a-24086166e5d7)

* chown = changing ownership of a file
