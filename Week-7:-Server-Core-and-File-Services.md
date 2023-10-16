# Network Setup in Week 7: 

Current Machines:
* Domain: savannah.local
  - Domain Admin: savannah.ciak-adm 
* ad02-savannah
  - ad-assessment2-SYS-255-**03**-savannah.ciak
  - 10.0.5.6/24
* dhcp02-savannah
  - dhcp-assessment-SYS-255-02-savannah.ciak
  - 10.0.5.4/24
* wks02-savannah
  - wks-assessment-SYS-255-02-2-savannah.ciak
  - Client of DHCP, dynamic IPv4 addressing 
* fw02-savannah
  - fw-assessment-SYS-255-02-savannah.ciak
  - 10.0.5.2/24

New Machine: 
* fs01-savannah
  - fs01-SYS-255-02-savannah.ciak 
  - 10.0.5.8/24
  - Initial Admin Name: Administrator 

***
# Procedure of Week 7 Lab: Server Core and File Services

## Configuring the File Server with CLI and AD's Server Manager

Upon turning on the File Server (just a computer right now) for the first time, this will appear: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/1921f9ed-a1d5-4e23-b5c1-629ae783e28d)
> Choose okay and set the administrator's password. This is the local admin account. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/dd837474-8b84-428f-88ed-e95f74e392db)
* Use the `sconfig` command 
  * This will pull up the Server Configuration window (still in the CLI) 
  * Choose Option 1 to change the Domain to savannah.local\
  * Choose Option 2 to change the Computer Name to fs01-savannah
  * Choose option 8 to change the following Network Settings Accordingly: IP address (static), Subnet Mask, Default Gateways, DNS Server
    - After choosing 8, you will have to select the correct network adapter to edit. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/4ca35353-65bb-4875-9ef8-35f8bb7df901)
![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/7c7d803b-30b3-44c4-910d-47dd5e73db8d)
* After joining the domain, you can login as the domain admin
  * Hit ESC in order to sign in as a different user. 
  * If this does not work, review your configurations. 

***
Now it's time to use the Active Directory's Server Manager. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/f73729ab-ed99-4db9-8f93-6dc4c9408ac0)
* Active Directory > Server Manager > Manage > Add Roles and Features
  * Use defaults and go right to the features section 
  * Add the services above 
    * Similar process for adding the ADDS Roles and Features: [Procedure of Lab-02 | Server 2019, ADDS and DNS](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-2%3A-ADDS-%28Active-Directory-Domain-Services%29#procedure-of-lab-02--server-2019-adds-and-dns )

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/4d49bfe9-9130-4016-8bfd-a483434d65d5) ![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/e54ee24f-a8b3-4b71-9175-0eb0f4c1e3c3)
> Right click on All Servers > Add Servers > type "fs" and click "find now" > select the file server hostname > After completion the all servers category should appear like the second image

## Creating a Share on the File Server with Authorized User/Groups

* Open "Active Directory Users and Computers" in the tools section of the server manager on adds01-savannah
* Click on savannah.local > right click > organizational unit > name it SYS255
  - Click on SYS255 > right click > new > organizational unit (create one for Groups, Accounts, and Computers)
  - Create users: bob, alice (due to issue later, my eventual alice user was named alice3). 
  - Create group: Sales-Users and add alice
  - [Group Policy and OU Notes from Week 5](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-5:-ADDS-and-Group-Policy#organization-units-ous)

### Adding RSAT

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/73f800c5-50e5-4692-b49f-007d346e1e66)
* On the ad02, use the "Add Roles and Features" option to add `RSAT` 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/f0e0db94-5472-4019-a7df-47e34ee6799a)
* Select the options above for the previous direction. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/aa4512ac-6803-47f5-87d6-dafc002f87ab)
* Run the following command in fs01-savannah in order to open the firewall on fs01-savannah to allow remote file server management. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/b9664a01-2e1b-4cda-ace6-a9d8aca0c440) 
![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/4cb2c0b0-981f-4a29-a39a-c72bb5c6fb36)
* If all goes well, you should be able to remote access fs01-savannah's File Server Resource Manager from ad02-savannah. 

### Create a new share on FS01 using Server Manager

## Group Policy and Mapping Network Drives

Resources:
* https://woshub.com/map-network-drives-shared-folders-gpo/
* https://activedirectorypro.com/map-network-drives-with-group-policy/
