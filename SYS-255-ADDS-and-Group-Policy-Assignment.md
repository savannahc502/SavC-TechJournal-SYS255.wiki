1. In dealing with Group Policy, what are two commands and their use for verifying and troubleshooting group policies applied by a Domain Controller?

* `gpresult`
  - This command displays the RSOP (Resultant Set of Policy), which are the current group policies and settings applied by the domain controller. 
  - `gpresult /r` The /r allows for the result to be generated as a summary
    - For example, in [Lab 5 ADDS Policies](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-5%3A-ADDS-and-Group-Policy), we used this command to display the confirmation that the group policy to get rid of the recycling bin icon was applied. 

* `gpupdate /force`
  - This command will reapply Group Policy settings forcefully. Sometimes the issue is that the policy hasn't been applied yet, so this way the settings that the Domain Controller has implemented are applied immediately on the targeted computer. 

References: 
* https://learn.microsoft.com/en-us/troubleshoot/windows-server/group-policy/applying-group-policy-troubleshooting-guidance 

*** 

2. When are COMPUTER group policy settings applied, and when are USER group policy settings applied?

* `Computer Policy settings are applied during the computer startup` before the user logs in
  - An example of this is the computer policy we implemented during [Lab 5 ADDS Policies](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-5%3A-ADDS-and-Group-Policy) that disabled the displaying of previously logged on users. 
  - Similar to how BIOS settings determine hardware booting, computer policy settings determine operating system booting settings -- they are both applied at startup. 

* `User Group Policy settings are applied once the user logs in` since each user has their own settings that are set by default or specified by the domain controller. 
  - When a user logs in, the workstation communicates with the domain controller (ADDS) to access the Group Policy settings associated with the account. 

References: 
* https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/group-policy-application-rules-for-domain-controller

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/3056af30-b4b7-4974-8cc8-7f93c2bf42b2)
* Joe Eastman Lab Directions

***

3. Within a Windows Domain, why is it important that Domain Controllers replicate Active Directory information?

* "Active Directory replication is a feature that allows the Domain Controllers to share and update the directory data across the forest. This ensures that any change made on a domain controller is propagated to all other domain controllers and that the database is maintained up to date. This way, all the controllers store the same set of information and are in sync with each other." 
  - https://www.techcrafters.com/portal/en/kb/articles/what-is-replication-in-active-directory#:~:text=This%20way%2C%20all%20the%20controllers,domain%20controllers%20in%20an%20organization.

* Having such redundancy ensures that all domain controllers are acting upon the same information. Additionally, the redundancy makes sure that the policies are always accessible in the case of destructive disasters or accessibility issues (data recovery). 

 
***

4. What is the purpose of an Organizational Unit?

The Organizational Unit (OU) of a Windows AD allows the domain controller to structure policies in a hierarchical way that is easier to visualize and manage. It is a tool for the administrative organization of computer policies, group user policies, and permissions for all users and devices in the domain. 

 
***

5. You have a group policy setup and want to test it on a particular account or computer before making changes everywhere. How could you accomplish this?

* In order to test out a policy before globally implementing it, you can first create a test Organization Unit in the Active Directory (Server Manager on adds01-savannah). 
* Choose one account or computer to test the group policy on and move it to that folder you created. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/c0342906-f5a0-4c48-b01b-99afc59e3b49)
* Configure the policy settings using the test GPO (Group Policy Object) 
* Open the computer or sign in as the account you're testing, run `gpupdate /force)` and then check the permissions you were trying to restrict to see if they work the way you want to. 

References: 
* https://www.techtarget.com/searchwindowsserver/definition/Group-Policy-Object


