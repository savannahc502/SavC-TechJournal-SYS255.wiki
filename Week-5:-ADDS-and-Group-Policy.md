Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

## Summary of Lab-05: ADDS and Group Policy
Explored the creation and management of Organizational Units (OU and group user policies in the Windows Server Manager application on my adds01-savannah VM. First, the OU SYS255 was created with the folders (child OUs) Accounts, Groups, and Computers. Users Alice, Bob, and Charlie were added to the Accounts and wks01-savannah was added to the Computers. A new global security group called custom-desktop was made and added to a new GPO that removed the recycling bin. I also tested out computer policies by removing the last user login feature. 

## Procedure of Lab-04


### Organization Units (OUs)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/bae1707b-2347-483e-a49e-e5449550ff6b)
* Open "Active Directory Users and Computers" in the tools section of the server manager on adds01-savannah
* Click on savannah.local > right click > organizational unit > name it SYS255
  - Click on SYS255 > right click > new > organizational unit (create one for Groups, Accounts, and Computers)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/9b9d2159-6e7e-4e3f-a95f-00b816f62595)
* Should look like this (note the group won't be there yet). 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/b48f544d-4d1f-48ae-829c-f6a55f4b320c)
* In the accounts OU, create the following: alice, bob, and charlie 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/f90d83f8-69e2-4091-bbb2-89df70315181)
* Drag the workstation from the computers folder to the new computers OU under SYS255

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/23fd818e-1e56-4b52-ac6d-0ff4080be6dd)
* In the groups, create a new global security group called "custom-desktop"
* Right click for properties
* Go to members and add alice and bob 


### Group Policies

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/c9ded5ad-8546-472b-b86e-07f9bb25648e)
* Go to tools > group policy management
* Expand the forest. Notice the default domain policy and the SYS255 policy 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/56451e49-d112-4def-9a78-9969573ef987)
* Right click on SYS255 > Create a GPO > sys255-desktop (`note I accidentally named in custom-desktop`)

"SYS255-desktop Group Policy should only apply to those users in this OU who are members of the custom-desktop security group. You set this using the security filters section of the group policy. By default, All Authenticated Users have access to apply and read group policy, we will restrict this through the following steps"(Joe Eastman, Canvas). 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/e492d18f-b23e-41ae-8f95-d3b6ce4dd596)
* Remove "Authenticated Users" 
* Add the custom-desktop group and the Domain Computers group in the Security Filters

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/ec078d34-38ac-4950-9f92-026bbe7367d6)
* Delgation tab > advanced > click on domain computers > click on deny for apply group policy > re-add domain computers to the security filter

### Nuking the Recycle Bin
* Practicing the practical implications of group user policies 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/8f779451-52a1-40b0-afc9-4e13ac5ee9f2)
* custom-desktop GPO > right click > edit 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/3557b922-8286-4e86-944f-c4dcf3bd12a8)
* Expand to desktop


![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/606a32bd-3b2e-406d-a4fc-afca043f3782)
* Enable the "Remove Recycle Bin icon from desktop" and apply 


![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/c84c855c-86a9-4ffc-8bcb-77a56de403e4)
* Log into Alice or Bob to check that this is gone

### Computer Policies 
* Testing this by disabling the last login display

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/f5da7a21-f918-4b31-9314-f1814d99fa05)
* SYS-255 Group Policy > right click > Create a GPO > name DisableLastLogin

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/37d9ed34-cb76-4d07-b879-973a9f13adcc)
* Only have Domain Computers in the Security Filtering 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/a44da6f0-e218-439d-beed-4cc3c7de0b2a)
* Enable the "Interactive logon: Don't display last signed-in"

### Group Policy Force Updating

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/d4b2c031-6573-4815-9e74-c7bbcc1fadf3)
* In cmd or powershell as administrator, run `gpupdate /force`
* Then run `gpresult /scope computer /r` to show the applied computer policy 