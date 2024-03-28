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

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/802fb306-7eab-4bef-b005-3fbb2718861a)
* The most common thing to do instead of evoking bash is to change the file permissions to the executable for the current user and leverage the shebang line in the actual script. 
  - Note: in order to execute a file, the file must have the executable flag set. The call to the script must be prepended with `./` in order to execute in the current directory. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/53a043b1-cfc9-4944-a255-1d2897914e29)
* `touch` creates a new file
  * Overall: creates an empty file called "TestScript.sh" using `touch` and lists the details using `ls -la`
* `chmod 744 TestScript.sh`
  - `chmod`: change the permissions 
  - `744 `: permission code. Grants read (4), write (2), and execute (1) permissions to the owner of the file, read (4) permissions to the group, and read (4) permissions to others. The total is 744.

# A Parsing Script
This lab example will usethe /etc/group and /etc/passwd files. First, follow the /etc/group example, and then extend the example to do similar things with the /etc/passwd file.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/4d472c7f-9865-4c2b-9b99-82e8ec57f13c)
* `awk -F '[:]'`
  - `awk` is used as formatting with additional flags, like `-F`
  - `-F [:]` tells `awk` to use a colon to separate fields
* `{}` curly brackets define the program/commands that will be the fields printed in the customized format (the colon from above) 
  - '{ print "group:" $1, " groupid:" $3 " members:" $4 }' will print the labels with the first, third, and fourth fields

# Pipelining with | 
_Cleaning up the Output Using `GREP`:_

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/4148b9fa-61cd-4f4d-aaa3-9afcd9449d38)

***

Documentation on the /etc/passwd file: https://linux.die.net/man/5/passwd

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/52f37053-7716-414b-b5f7-8ae25e90cc9a)
* The goal was to complete a similar search to the example above, but for the /etc/passwd file focusing on the name, uid, gid, directory and shell fields.
* I created the script in a file named parsingpswd
* The `grep -v` command can be used to exclude certain text, like "nologin" 


# Brace Expansion

Installing tree: `yum install tree`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/dc890a0a-e692-484d-952b-965accacaa0e)
* Curly braces { } can be used in common commands to execute multiple commands at the same time.
* `mkdir` is used to make the new directory
  - the `-p` flag is used to create parent directories if they do not exist, like the `bashstuff/` that follows
    - This command would not work without this flag since the bashstuff/ parent directory does not exist before this. 
* `{dira,dirb,dirc}` is the `brace extension`. This specifies that three directories should be created in the `bashstuff/` parent directory.
* `/sub1/sub2` creates a subdirectory within each of the above directories, and another sub directory inside of the first. 

# Loops

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/20196d1f-034d-41c8-82d2-37e96998a343)
* Was given this code in the lab. 
* This loops through the integers 1-10 and returns the values while prefixing each value with "num:". 

Note: If this was a one liner, the script would be typed in using semicolons to separate each line, like so: 
```
for i in $(seq 1 10); do echo num:$i; done
```

***

_**New Goal**_: Convert the script above and ping 193.168.1-10 using echo and ping command on the following line. Challenge: filter out the failed pings. 

Output of pingsweeper.sh: 
![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/b59ac89b-7aec-453d-acfd-0e9018cf056a)

Syntax of pingsweeper.sh: 
![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/39baa9bb-547b-4977-9b47-553732d6230a)
* https://superuser.com/questions/914856/display-all-output-but-highlight-search-matches

***
_**New Goal**_: Create an nslookup script (nslu.sh) that provides just the DNS names for those systems found. Use your Virtual LAN address space this time 10.0.5.x.
* https://stackoverflow.com/questions/32482421/bash-seq-to-produce-two-separate-sequences-of-numbers-in-a-for-loop

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/65ee4f5b-40a0-4793-8186-a9b546ade222)

***

# Basic Input Parameters

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/0cca9d95-60d9-4c30-8693-b3534b22a859)
* Take this example from the lab and notice how $1 and $2 create search parameters that are required inputs to run this script. 

_**New Goal**_: Modify one of the previous scripts to take an input parameter (perhaps a network prefix).

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/417e9e08-e196-40d4-bbc9-07b1938410d1)

# Basic Input Parameters with Variables: nmap 
`sudo yum install nmap`

_**New Goal**_: Install nmap and create a bash script that will ask for user input on nmap parameters (hint: look up command switches for nmap parameters), and then execute those parameters after nmap is installed. Run an nmap quick scan against the 10.0.5.0/24 network.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/df1d0cec-da35-4feb-8b9f-ecb36b07cac8)
* Using the `read` command to take user input
* [GitHub Notes on the Read Command](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-Class-Notes-and-Bash-Research-10.24.23#bash-input)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/63ce1945-d0ee-43f5-a4ca-b6c9ee95050f)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/2e979d35-db4e-47dd-9cb4-2b74cfc7a6dc)

Resources: 
* [SEC110 Nmap Lab](https://github.com/savannahc502/SavC-TechJournal-FirstYear/wiki/SEC-110_Fall22#week-3-introduction-to-nmap)
* https://www.cbtnuggets.com/blog/certifications/security/nmap-flags-what-they-are-when-to-use-them
* https://www.digitalocean.com/community/tutorials/nmap-switches-scan-types