Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

# Summary of Lab-03 | Linux and DHCP

In this lab, I configured a virtual machine already set up with the CentOS Linux-based DHCP device. I completed basic configuration steps to set up the device and make it usable. This lab serves as an introduction to Linux commands. 

# Procedure of Lab-03 | Linux and DHCP

_**Pre-Steps:**_
* Take a snapshot of the DHCP machine if not done already.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/a8a04d47-f08d-4d1b-ad00-c29f00821369)

* Configure/"plug in" the network adapter to the LAN savannah.local

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/90c528e3-ba6e-48c1-ad38-cab0dffeb730)

* Now you can turn on the machine and sign in using the default password. 

Here are the configurations we were given to setup the DHCP: 
* IP Address and Netmask: 10.0.5.3/24
* Gateway: 10.0.5.2
* DNS: 10.0.5.5
* Search Domain: yourname.local
* Hostname: dhcp01-yourname

## nmtui application

**_Definition_**: nmtui is a graphic interface in Linux distributions that allows the user to configure network settings. This is not the only way to do so, however, it is a helpful tool. 

_**Procedure**_: 
* Login using the default credentials on the DHCP terminal
* Check the current configuration with the _ifconfig_ command

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/254a6c73-c67c-4f44-8d2a-cc78387b0ee0)

* Type _nmtui_ to get to the interface. 
* Click on the "Edit a connection" option

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/e5dd8a97-f7bc-40f8-8d64-1aec316a81f7)

* Go to ens192 (you're using the up/down arrows to navigate)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/5d0bd446-af97-455f-b737-51f7e63a4395)

* Change the IP Configuration to manual. 
* Arrow to the right to enter on show option. 
* Add the address with the subnet mask, gateway, DNS server, and domain (as assigned in lab instructions)
* Check that automatically connect is selected

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/603bb834-24c3-4239-aae0-afe82de84391)

* Once exiting the connection editing section, click on "set system hostname" and set it to dhcp01-savannah. 
* Restart the network with the _systemctl restart network_. After this command, when _ifconfig_ is run, the new information will be available. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/cb7a9749-c2e8-4b21-9f5e-7cfd93ec437d)

## Setting up users on CentOS

We want to add a privileged user onto the device. 

* First, type exit and then resign in. 
* Run _useradd savannah_
* Run _passwd savannah_ and will out the password prompts
* Run _usermod -aG wheel savannah_ to add the new savannah to the admin ("wheel") group. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/17e8cac3-9e03-4cac-b7e7-84e5d1cbf856)

* Test the connectivity by logging in as the named user, and ping google.com, ad01, and fw01. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/32dd908f-f31a-42d0-9823-48b171ed39f7)

* `After all of this is completed, follow the steps in the procedure section of [Lab-02](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-2%3A-ADDS-%28Active-Directory-Domain-Services%29#procedure-of-lab-02--server-2019-adds-and-dns) under "DNS and DNS Record Setup" and create the new host for the Foward Lookup Zone (remember to check off PTR as well). This is being done on the ad01-savannah device.`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/44145e33-e54c-4eb9-b4b6-f0ff657bb0c8)

* Check that the connectivity and the reverse lookup works by pinging the dhcp01-savannah server from the workstation PowerShell. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/242afa1f-5134-4d95-9270-ef2b813579d0)

## Remote Access using SSH (Secure Shell)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/99535571-55ec-4e0f-9148-7cce1f819265)
* This screenshot shows using the ssh (Secure Shell) remote access client built into Windows PowerShell. The hostname was originally wks01-savannah. Then, after using _ssh savannah@dhcp01-savannah_ (requesting to login in remotely as the savannah user on the dhcp device), I typed in the user password and was able to gain remote access from my workstation to my dhcp. 
* Make sure to login as the admin when doing this (savannah.ciak-adm@savannah). 
* "When you login via SSH or locally, you land in the logged-in users home directory (~). The pwd
command shows you this." 

# New Linux Commands 

* _pwd_ Shows the current directory 
* _cd_ Changes the directory. When using this command, you navigate up to different directories. 
* _cd /home_ or _cd ~_ Brings you to the home directory
* _cd .._ Brings you to the parent directory relative to where you are in the directory structure. 
* _ls -l_ Lists information about the files and directories in the current directory. 
* _man hier_ Displays the manual for the file hierarchies and directories, and their purposes. 
* _man_ Displays the manual page for a given command (follow man with the name of the command you want to learn more about). 
* _mkdir_ Makes a new directory. 
* _yum install_ will install a packet that you tell the PowerShell to install. 
* _sudo_ Superuser do, elevates permissions of the user as a "one time" thing. 
* _groups_ Shows the groups that the current user is a member of. 
* _sudo -i_ Allows you to act as the root user for a longer amount of time
* _exit_ Logouts of the current user. 
* _whoami_ Displays current user. 


## Exploring Linux History 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/6744efbb-7003-4839-b81e-034310b73911)
* Use the _history | head -n 10_ command to list out the previous 10 commands in the system. 
* _ls -la ~_ Lists the hidden files of the home directory
* _ls.bash_history_ Lists the .bash_history file name. 
* _cat .bash_history_ Lists the context of the .bash_history file. 
* _history -c && history -w_ Clears the current session's history and rewrites it. 
* _rm ~/.bash.history._ Removes the user's entire home bash file. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/19b45356-f5b3-47a3-82ad-bf8b1db38805)

# Additional Linux Commands

Great GitHub Page for Exploring More Commands: https://github.com/trinib/Linux-Bash-Commands
More Linux Commands: https://www.ubuntupit.com/best-linux-commands-to-run-in-the-terminal/ 

* _rmdir_ Removes the given directory
* _df_ Displays disk space information from the files
* _kill_ Will stop a process immediately. 
* _alias_ Used to replace a word with another string (like creating your own shortcuts in Linux) 
* _fortune_ Shows silly fortunes for you, at random. 
* _lsblk_ Shows a tree structure of the available devices on the system. 
* _mount_ Attaches a file system or device to a directory in the Linux file hierarchy. 