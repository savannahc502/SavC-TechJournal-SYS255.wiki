# PowerShell Basics
* PowerShell is a Windows Management Shell > think BASH, but for Windows
* Whereas Bash is a traditional top-to-bottom procedural language, [PowerShell](https://en.wikipedia.org/wiki/PowerShell) embraces [object-oriented](https://en.wikipedia.org/wiki/Object-oriented_programming) concepts
* Bash has Commands … PS has `cmdlets` (pronounced “command-lets”)
  - PowerShell cmdlet Syntax = Verb-Noun
    - Ex. Update-Help
    - Ex. Get-Help | more 
* Get-Command -Name <some keyword to target potential helpful cmdlets>
* Can be used to automate management Windows Systems and interact with users 
* Microsoft PowerShell Documentation: https://docs.microsoft.com/en-us/powershell
  * Champlain also has many textbook resources on the library page

***

# PowerShell aliases and looping 
* Linux bash shortcuts and commands like ls, pwd, cd ~, history will all work on Windows since they are aliases. However, Powershell is still an object-oriented scripting language. To access the path string from the environment object, note the first command in the illustration: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/3eab61d4-67c9-4d3d-822e-615fb307b3a8)

We can change how we call the $env:path using aliases. See the below scripting: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/ccc2bc30-c235-4333-a30d-da2c82a310c6)
* The above code sequence shows assignment of the $env:Path string to the $mypath variable, followed by the conversion of that path to an array using the split operator. Once we have the array, we loop through it using the Foreach method.
  - PowerShell loops start with `foreach` and then an argument for the objects > (foreach ($something in $something))
    - All commands that you want to be applied to the loop then are contained in {} 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/fe499cdc-8007-4eae-a3aa-871ff0753c45)
* Use the `alias` command to search for PowerShell/Bash pairings 

***
# Setting an Alias in PowerShell

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/05b3680b-aee1-484e-8d65-47f74eb265f4)
* `Set-Alias -Name [name] -value [equivalent powershell cmdlet]`
  - Only works for the **_current session_**

Another example of my own creation:

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/c2524f68-2b76-41ee-b3a4-67442628fe36)

*** 
# Scripting in PowerShell

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/9b000414-8ddf-4385-aec7-31bce643eae4)
* `mkdir` to create the scripting directory
* `cd` to enter the directory
* **`notepad` to edit a file in that directory**

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/15e9bb9c-4d60-4a01-98b8-0ffaa2f3dd2d)
* Testing output of the servers.txt file

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/b515d3da-fd5d-4810-926c-93509cd39ae4)
* The `Set-Execution-Context` command shown above allows current users to run local scripts and digitally signed remote scripts. This is analogous to chmod +x on Linux for all the user's Powershell scripts.
* Running servers.ps1 with `.\` calls upon the servers.txt file. 
  - `$Variable=Get-Content .\path\filename.txt` passes content from a file to a variable

***

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/5a83833d-1cef-4a2e-a54e-d482b4398d93)
* I then updated the above script using my own knowledge of Bash and PowerShell to ping each of the addresses one time automatically as the servers.ps1 file was called. 

***
# PowerShell Parameters

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/1471e3c6-0045-475d-8074-c58cda32cb5b)
* I altered the servers.ps1 file to take in parameters.
  - Almost forgot the `Get-Content` to read the file as test!
* When setting a parameter in PowerShell, you use the `param([datatype] $variablename))` syntax
  - This means that when the script is called, the parameter must be called like `.\scriptname.ps1 -parametername parameter value`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/69362f41-4b20-44d3-81cc-865948e2d347)
* `Resolve-DnsName servername -type typeflag | Select-Object Name, IPAddress`

***

# Remote PowerShell

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/0d5e9d65-5eea-4723-a8c7-ce54552b8473)
* Powershell can be invoked remotely using `Enter-PSSession -ComputerName computername`. This will launch an interactive session. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/0d0cb04c-b39c-4fc2-a712-7131e1017ac8)
* `Invoke-Command -ComputerName name -ScriptBlock { command(s) }` allows you to execute a command remotely without using an interactive session. 

***
# Enabling Remote PowerShell

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/f3a4938e-9bb6-4635-959b-63dbf251f530)
* In order to enable remote PowerShell capabilities on wks02-savannah, I first had to run `Enable-PSRemoting -Force` in **_PowerShell Administrator_** on wks02-savannah. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/bfd61867-d42d-4bf9-89ec-662ae5081a65)
* After running that command, I was able to enter a remote interactive session from ad02-savannah to wks02-savannah via the typical `Enter-PSSession` command – the above screenshot shows the success of that.

Resources:
* https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/08-powershell-remoting?view=powershell-7.3

***
# Using PowerShell to Add Domain Users and Groups

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/51eb4f42-08c7-4bea-b42c-e74fcae5e53a)
*  I used PowerShell on ad01-savannah (running as administrator) to create the new user “test1.” I then created the new Global Security group “testers” and assigned test1 to be the sole member. I then ran a fourth command to demonstrate that testers were now a legitimate group and that the member of that group was only test1 (the output of this fourth command is in the orange box).
* `New-ADUser -Name "insertname" -SamAccountName "insertname" -UserPrincipalName "username@domain" -AccountPassword(Read-Host -AsSecureString "placeholder") -Enabled $true -PassThru`
* `New-ADGroup -Name "insertgroupname" -GroupScope Global -GroupCategory Security -PassThru`
* `Add-ADGroupMember -Identity "groupname" -Members "username"`
* `Get-ADGroup -Identity "groupname" ; Get-ADGroupMember -Identity "groupname"`

Resources:
* https://blog.netwrix.com/2018/06/07/how-to-create-new-active-directory-users-with-powershell/