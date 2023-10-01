1. In dealing with Group Policy, what are two commands and their use for verifying and
troubleshooting group policies applied by a Domain Controller?

* `gpresult`
  - This command displays the RSOP (Resultant Set of Policy), which are the current group policies and settings applied by the domain controller. 
  - `gpresult /r` The /r allows for the result to be generated as a summary
    - For example, in [Lab 5 ADDS Policies](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-5%3A-ADDS-and-Group-Policy), we used this command to display the confirmation that the group policy to get rid of the recycling bin icon was applied. 

* `gpupdate /force`
  - This command will reapply Group Policy settings forcefully. Sometimes the issue is that the policy hasn't been applied yet, so this way the settings that the Domain Controller has implemented are applied immediately on the targeted computer. 

References: 
* https://learn.microsoft.com/en-us/troubleshoot/windows-server/group-policy/applying-group-policy-troubleshooting-guidance 

2. When are COMPUTER group policy settings applied, and when are USER group policy
settings applied.

 

3. Within a Windows Domain, why is it important that Domain Controllers replicate Active
Directory information?

 

4. What is the purpose of an Organizational Unit?

 

5. You have a group policy setup and want to test it on a particular account or computer before
making changes everywhere? How could you accomplish this?