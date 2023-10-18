# Network Setup in Week 7: 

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

Remote Access Instructions: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/cdfe8b94-714f-4816-903a-f4b62d4d2e03)
![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/c78c6a3f-ce8a-4e0c-83f7-e17b86cf6aa1)
* Screenshots from @LPouliot

### Create a new share on FS01 using Server Manager

> Note from Lab Instructions: "Note: An extremely common issue you’ll encounter in MS Window environments are the differences between Local Permissions vs. Share Permissions:" 
> > "Local Permissions (also called NTFS Permissions): Permissions that are applied only Locally (and not Remotely) on the OS, and affects both Local (i.e. via keyboard) and Remote (i.e. via network) account access."
> > "Share Permissions: Permissions that are applied only Remotely (and not Locally) to the OS, and affects only Remote (i.e. via network shares) account access."
> > > "If both Shared & Local Permissions are set, then MOST RESTRICTIVE PERMISSION WINS. #LeastPriledgeRules. Decent [summary](https://blog.netwrix.com/2018/05/03/differences-between-share-and-ntfs-permissions/) here."

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/c7dc8930-2cc4-4ff8-9a67-885fa7d10c39)
* Choose the SMB Quick Share Option
* Choose the fs01-savannah server, and leave the select by volumes options alone 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/5c06ff25-869a-4b33-a6c2-0a17d408d6dc)
* Create a share named Sales, & take note of the Local and Remote paths to the share

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/5dee64fa-f034-410e-902f-16fd6b66863f)
* Go to the customize settings > Share tab


![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/92533b62-99a3-4105-b352-90db4452f3d8)
* Remove the share for everyone and add Sales-Users with Full Control Access
* Use the rest of the default settings


![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/f8636487-cf42-4478-9ed1-4c55994c3b6f)
* I had a lot of troubleshooting involved in the organizational unit part of this lab, which eventually I realized was caused by inaccurate usage of the more command. This is why many test files appear above. 
  * I ran the `more` function incorrectly, as if I was running `echo`. This caused me to think that my alice accounts could write but couldn't read, which is why I test ran multiple accounts. Overall tip to self: `make sure to type and read commands correctly!`
* hifromalice3.1 was created while logged in as alice3 (I had to make multiple alices during troubleshooting) on fs01-savannah, which means that alice3 has been given the correct permissions to access this file share via group permissions of Sales-Users. 
  * The `echo` command demonstrates write permissions, and the more command demonstrates read permissions in the Sales directory of the File Server. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/82ba39a6-298b-49f1-9236-09a780ab5cf6)
* In the picture above, the user bob is not a member of the Sales-Users group and therefore cannot access the fs01-savannah’s Sales share file. 

## Group Policy and Mapping Network Drives


![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/2b0a34da-bb29-4b38-a05c-402c88560b94)
* Go to `Group Policy Management` and expand the savannah.local forest
* Right click the users folder under `SYS-255` and create a new GPO named "Sales Drive Access"
  * When apply group-policies, the policy has to be created under the folder that the target user/group is a part of. 
* Right click the new GPO and go to the edit settings

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/2f097ae8-f959-4235-b2f3-07a7ec0f7d37)
* Expand User configuration > Preferences > Windows Settings > Drive Maps > Right Click New > Mapped Drive

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/adc2c3b5-c02a-4d17-a3ba-9dcda6e9e1d2)
* Action: Update
* Map the drive to the correct location (\\fs01-savannah\Sales)
* Check Reconnect
* Label the drive (Sales-User-Drive)
* Drive Letter choice (S)
* Select Show this drive and `apply + OK`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/501717a0-7375-46ca-b6f9-4850626dff9c)
* Select "Run in logged-on user's security context" and "Item-level targeting"
* Go to "targeting" > New Item > Select the appropriate option

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/1044e90a-3d66-43b0-bd1a-5187cf4e4450)
* In our case we want the "Security Group" option so we can add the "Sales-User" group 
* On Command Prompt, run `gpupdate /force` on both the ad and the workstations that this new policy applies to. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/378aa547-c5c1-4ff3-a767-3604cc552a7b)
* The screenshot above shows that alice3 is signed into the workstation, alice3 is a member of the Sales-Users security group,  the Sales Drive Access Group Policy is applied, and the mapped drive is accessible. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/ee192f41-f3f7-47cb-9c17-cb5a73be7074)
* alice3 is now able to access the contents of the Sales share folder via the S: drive. 

Resources:
* https://woshub.com/map-network-drives-shared-folders-gpo/
* https://activedirectorypro.com/map-network-drives-with-group-policy/

## Exploration of Mapping Network Drives

I was confused as to what were were actually doing with a `mapped drive`, and what a `mapped drive` actually was. So, I did a bit of reading. 
* "A mapped drive is just a shortcut to a drive that's `physically located on a different computer`. The shortcut on your computer looks just like one for a local hard drive (like the C drive) with its own letter assigned to it, and opens as if it were, `but all the files in the mapped drive are actually physically stored on another computer`. It's similar to a shortcut you may have on your desktop, like one used to open a picture file in your Pictures folder, but is instead used to access something from a different computer" (https://www.lifewire.com/what-is-a-mapped-drive-2625932). 
  * This is how we created a mapped drive for the share file that we created on the Filer Server
  * We can just create the share file, but this can be difficult to access if you did not memorize the file path. This is why mapping the share file to a "drive" can be very useful. 
  * This implementation is best on a local network
  * If the file server faults, other devices may not have access to important files. This is where redundancy would be useful as well. 

