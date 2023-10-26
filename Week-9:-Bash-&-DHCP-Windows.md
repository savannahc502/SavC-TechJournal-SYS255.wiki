[SYS 255 Class Notes and Bash Research 10.24.23](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-Class-Notes-and-Bash-Research-10.24.23)

# Pre-Bash Scripting Lab Information
**Introduction**: `Bourne Again Shell (Bash)` engages you either interactively (engages you, the user, for input), or through the use of a script (run and done). We will be practicing scripting in this lab. 

**Powershell Scripting:** 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/8845782c-a5de-4748-bc88-544e9ec68528)
* This is on wks02-savannah, a Windows OS PowerShell. 
* This demonstrates a PowerShell script -- a series of commands to display information. 
  - `Write-Host` allows text to be displayed on the console 
  - `;` is used to separate commands on a single line. This combined with the above command makes a blank line.
  - `Write-Host "Who is logged in atm?"` displays the string text
  - `whoami` command to display username path
  - `Write-Host ;` for a blank line 
  - `echo "Which OS is this on atm"` displays the string text (another method in doing so compared to `Write-Host`) 
  - `hostname` command to display the PC name 
  - `Write-Host ;` for a blank line 

*** 

**Bash Scripting While SSH**
![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/b28d31af-38e8-43ab-9532-3718e880feeb)
* `echo` will print string text to the screen, with `;` creating a new line. Simply using `echo ;` will print an empty line, which is good for formatting. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/1e54a8a9-4925-4e82-a6e8-63ef2c029ade)
* `echo $PATH` 
  - The Path Environment Variable is very important. It tells your Bash interpreter, which directories
to scan for applications that match your command.
  - This means that if the program is in one of these folders, you can run in just by typing the name without having to specify the entire folder path. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/d04dd169-ebde-42d8-b6fa-0fd1d934e383)
* `env` 
* This command will display all of the available `environment variables`
  - https://www.youtube.com/watch?v=QWNLmIfdRng
    - "environment variables are a set of dynamic named values stored within the system that is used by applications. These variables allow you to customize how specific applications and services behave with the system. Each variable contains a name and an associated value. Usually, the name is in UPPER CASE, and the values are, of course, case-sensitive." 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/0516a731-2d0f-4cd6-a8d2-27ed72c6b272)
* Outside of the root user account, in the normal savannah user, the `$PATH` looks different. 
* If you want to modify the path for all users, then you would do so in a file in /etc. If you are just
changing the user's specific environment, then you would do it in configurations located in their
home directory.
  - https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html
    - The hidden files .bash_profile and .bashrc are the user-specific configuration files in the user's
home directory.
    - Unlike Windows, `Linux hidden files are those files that have a leading period (".")`. To see
these files, enter `ls -la`
      - These files are "hidden" because they will not be displayed when the `ls` command is run. 

***

**Bash Shortcuts**

_Tab Completion_
* Using the tab key on the keyboard allows you to quickly complete commands, file names, directories, and other elements. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/d2daec46-6cca-4e83-8bc1-119a24fe6587)
* Here, if you type `cd /usr/share/fire` and then hit tab, it will autofill the rest of the directory path. 
* Use `pwd` to display the path
* Use `cd -` to go back to the previous path. 

_Use Up and Down Arrows for Previous Commands_

_`history` Command to See Previous Commands List_
* BIG Vulnerability
* Note: "Things like MySQL, Python, and some other services store some info in .history files.
It’s best to clear them regularly on a production server or chmod them in a way they are not
readable by all users/groups."

# Testing Out Writing Bash Script

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/844918f6-5e7b-4cc9-9bdc-b9624d7a0116)
* enter `vi info.sh` to create a new file and begin editing in the home directory of savannah user

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/07274450-6f15-40e2-9fd2-3ff6d06db058)
* Envoke bash using the command `bash`
* Specify the file `info.sh` and you'll get the output above. 