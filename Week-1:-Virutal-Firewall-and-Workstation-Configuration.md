Module 1: Course Overview and Lab Prep

# Summary of Lab-01 | Environment Setup
This lab introduced me to using VMware Vsphere (similar to VMware Workstation) and beginning to create a small enterprise network. The goal of this lab is to configure my network's LAN to separate it from the rest of the class and to configure a Windows 10 workstation to communicate with the internet via that firewall. 

The image below, from the lab, shows the basic architecture of what we will be attempting to build virtually in this class. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/b8a79c21-2d2d-419c-aea3-7ce2aaf0a7b4)

***

# Procedure of Lab-01 | Environment Setup

Deliverables PDF: [Ciak Deliverables _ Lab 01 _ Environment Setup _ SYS255.pdf](https://github.com/savannahc502/SavC-TechJournal-SYS255/files/12499057/Ciak.Deliverables._.Lab.01._.Environment.Setup._.SYS255.pdf)

* The link for entering the VSphere Cyber Local is https://vcenter02.cyber.local. You will need Champlain Credentials to login. 
> https://viewportal.champlain.edu/?includeNativeClientLaunch=true
* Click through all the drop-downs and enter the firewall interface. There is an edit icon to the right of the VM's name. 
* Add New Device > New Network Adapter. 
> From there, the first Network adapter can be allocated to the WAN and the second Network adapter to the LAN. It should now appear like the image below. 
> This is the virtual way of cabling the separate networks. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/48af3901-b86f-4991-b5f8-0d2ca8d71b4a)

* The next step is to configure and assign the two interfaces that were just cabled. Turn on the Firewall (under "Actions") and launch the web console. After some loading, it should look like the image below. 
> Follow the prompts for **Option 1**, assigning the WAN Interface name to "em0" and the Lan Interface to "em1." Say no to assigning VLANS. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/988e2c2d-bbb6-463f-8f7e-6c554b442583)

* The next step is to assign IP addresses to the interfaces. Using **Option 2**, proceed with configuring the IPv4 address for WAN. Say no to using DHCP (we are instead manually assigning IPs). For the WAN we used the assigned IP Addresses given to us by the professor, mine being 10.0.17.103/24. The _**upstream gateway**_ is 10.0.17.2, which will also be the IPv4 name server. No need to configure IPv6 right now, and say no to HTTP (we will be using HTTPS). 
* Follow the same steps for the LAN, this time assigning 10.0.5.2/24. There is no upstream gateway. At the end, it should look like the image below:
 
![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/ae25321b-dcd3-4ade-8c5c-39a28ac602b2)

* Now it's time to move onto the Workstation. First, change the settings to have the Network Adapter on the LAN, as depicted below. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/8e297866-7722-4600-8808-3b73ea0df5a2)

* After turning on the workstation and launching the web console, go to the settings and change the PC name. It was changed to wks01-savannnah in this instance. The next step is to add a new local admin user (other than champuser). 
* lusrmgr.msc (Account System Settings) > Users > Add New User (savannah.ciak-loc) > Password Never Expires
> The -loc notation lets me know that this is the local administrator's account.
* In the properties of that new user, make the user a member of "users". Write "administrators" in the box that appears. After saving, log in and out again as the new admin user. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/eae2c174-dd1a-4be7-ae32-b8218abb8f82)
> New commands: _whoami_ and _hostname_

* Next is to manually configure the IPv4 settings on the workstation. 
* Control Panel > Network and Internet > Network and Sharing Center.
* Ethernet 0 Properties > IPv4 Properties > Internet Protocol Version 4
* Manually enter the IP addresses. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/82e72fb5-548b-4460-a016-b4ba3ed2aaad)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/92e7c6d2-b00f-489a-b2c0-bf7560b02d7a)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/a984dc4e-a065-45fb-afe3-a7c693f7e5b9)

* Next we have to adjust the firewall settings from the workstation's browser to edit its settings to allow the workstation to properly connect. 
* Navigate to fw01's LAN IP Address (10.0.5.2) > Login to PfSense (Passwords on Canvas)
* Hostname (fw1-savannah) > Domain (savannah.local) > Primary DNS Sever (8.8.8.8)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/ec03f0ec-54a0-4aef-8304-6797945f6811)

* RFC1918 Networks:  Uncheck "Block private networks from entering via WAN" 

***
# Important Things to Note & Troubleshooting:

* Before configuration, make sure that the network adapters' Mac Addresses match between the workstation/client and the firewall
* Configuring the firewall (in this case, PfSense) is important because it acts as the gateway, in the sense that it provides routing services between my LAN and the class's WAN. 
* Needs a local admin to do proper setup
* Using the link https://www.tp-link.com/us/support/faq/919/, I was able to find how to configure the IPv4 settings on my Windows 10 workstation (since those steps were not provided in the lab). The procedure is noted above. 
* Remember during PfSense Setup to give the hostname and domain actual names!! No defaults
* Why did we set the Primary DNS Server to Google (8.8.8.8)? 

***
# New Tech Terms and Unfamiliar Steps

1. When setting up the network adapters, I was unfamiliar with the terminology “em0” and “em1.” After some Googling, I’ve come to the conclusion that they are “internal interfaces” that need to be told what they are supposed to connect to. In the context of the lab, the WAN was configured through em0 and the LAN with em1. After that, the internal interfaces need to know what IP address they will be operating as in order to properly communicate. 
> https://supportportal.juniper.net/s/article/MX-Internal-interfaces-em0-and-em1-on-MX240-MX480-MX960-explained?language=en_US 
1. Before this lab I had not manually edited a workstation’s IP address. Using the link https://www.tp-link.com/us/support/faq/919/, I was able to find how to configure the IPv4 settings on my Windows 10 workstation (since those steps were not provided in the lab) using the Control Panel. The procedure is noted in my GitHub Procedure.
1. I was unfamiliar with PfSense before this lab. After exploring the https://www.pfsense.org/ website, I discovered that it is an open source firewall/router service. In the lab, this is what the firewall VM uses. On our workstation VM, we were using the web based interface to adjust the settings of our PfSense firewall. I had to redo some of my settings on the interface when I was first becoming adjusted to the platform, but it’s designed to be user friendly. 
