Assignment Summary: This assignment asks us to use the DHCP CentOS device we configured to explore Linux commands. 

*** 

### 1. _**5 Common Linux Directories and their Purposes:**_

1. / (the root directory): this is the “top of the tree.” All other directories and files in a Linux system fall underneath this directory. 
2. /boot: this is the boot loader directory and contains the files needed to boot up the machine, including the Linux kernel. This is dangerous to mess with. 
3. /dev: this directory contains files related to devices connected physically to your host. These files are virtual and relate to things like the keyboard and mouse. 
4. /etc: these are the configuration files of the system, which can be used by the administrator to manage passwords and networking. 
5. /home: this contains the files that are owned by the current user logged into the system. 

References: 
* https://linuxhandbook.com/linux-directory-structure/ 
* https://www.makeuseof.com/linux-directory-structure-explained/ 

### 2. _**The “cd” command is used to change directories in Linux, and “cd ..” quick changes to the home directory.**_ 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/5df51c56-7ab8-46e2-8aac-8616116e95b0)

### 3. _**The mkdir command is used to create a new directory underneath the directory you're currently enacting from.**_ 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/d68f8c2a-82a2-4496-86dc-d5aeb9ef7b4b)


Use the cp command followed by the file you want to copy followed by the directory you want to copy the files to. Then, in my home directory, I used the tree command to show that these directories were correctly nested in each other. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/08879136-1618-4d9e-8bcf-a24e2ba7ee31)

### 4. **_What are the two major text editors used in Linux? Provide a screenshot of ~/sys255/assignment/hosts in each of these editors (two screenshots)._** 

The two major text editors used in Linux are command-line text editors, like vim or nano, and GUI text editors, like Atom or Sublime. The most common ones used are Vim and Nano, both command-line text editors. 

Use the "vi" command to get VIM open for the specified directory: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/31425241-e57b-4ef5-a4ed-ead72dda2389)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/b66f84e2-00b3-48c7-b3a9-56a8fce88370)
* To escape from the VIM text editor, type in :q

Nano: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/42e5859b-b666-4342-bee0-03fcaaf13ac0)
* Use the `sudo yum install nano` command to install nano, which was already on this CentOS VM. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/b2964956-e84a-4629-a689-5ed20a087068)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/c2277c7b-8808-4c31-9016-338712f08226)

### 5. The /etc/passwd file contains a list of user accounts in Linux. Its contents can be shown using the `cat` command. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/5ad59fa8-8204-4d43-b4f6-d4bf892043fe)

References: 
* https://www.cyberciti.biz/faq/linux-list-users-command/ 

### 6. Which command would you use to create a user account named champlain and set its password: `sudo useradd champlain`. Do so from the home ~ directory. Then use `sudo su` to then be able to use `cd champlain`, and then use the `passwd` command to change the password. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/51771cc1-1cbe-44d8-a57f-a07bb0db6e74)
 
![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/21de75a9-da78-43e6-9cb5-a812ba4ef1fc)

References: 
* https://linuxize.com/post/how-to-create-users-in-linux-using-the-useradd-command/ 
* Hannelore Sanokklis gave me advice about the sudo su command. 

### 7. **_The | grep command is used to find a specific word in a set of files_**. 

To use the command, you can use the cat command followed by the directory/file you’re searching in, followed by the pipe (|) and grep, followed by the word you’re searching for. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/54aad905-55d2-4899-8a45-0da31a84b8a9)

References: 
* https://docs.oracle.com/cd/E19504-01/802-5826/6i9iclf5k/index.html 

### 8. Static IP Addressing on CentOS

"In your own words, please list out the process for setting a static IP address on CentOS Linux (you did this in the lab and it is documented in the video and the wiki links). Provide a link to your tech journal article.

Link to original nmtui documentation: https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-3%3A-Linux#nmtui-application 