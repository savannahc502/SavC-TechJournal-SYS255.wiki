Assignment Summary: This assignment asks us to use the DHCP CentOS device we configured to explore Linux commands. 

*** 

_**5 Common Linux Directories and their Purposes:**_

1. / (the root directory): this is the “top of the tree.” All other directories and files in a Linux system fall underneath this directory. 
2. /boot: this is the boot loader directory and contains the files needed to boot up the machine, including the Linux kernel. This is dangerous to mess with. 
3. /dev: this directory contains files related to devices connected physically to your host. These files are virtual and relate to things like the keyboard and mouse. 
4. /etc: these are the configuration files of the system, which can be used by the administrator to manage passwords and networking. 
5. /home: this contains the files that are owned by the current user logged into the system. 

References: 
* https://linuxhandbook.com/linux-directory-structure/ 
* https://www.makeuseof.com/linux-directory-structure-explained/ 

2. The “cd” command is used to change directories in Linux, and “cd ..” quick changes to the home directory. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/5df51c56-7ab8-46e2-8aac-8616116e95b0)

3. The mkdir command is used to create a new directory underneath the directory you're currently enacting from. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/d68f8c2a-82a2-4496-86dc-d5aeb9ef7b4b)


Use the cp command followed by the file you want to copy followed by the directory you want to copy the files to. Then, in my home directory, I used the tree command to show that these directories were correctly nested in each other. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/366340e5-0cd8-45a5-b3b1-a954690cdc35)
