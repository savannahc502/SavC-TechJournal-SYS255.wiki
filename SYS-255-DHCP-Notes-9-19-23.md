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