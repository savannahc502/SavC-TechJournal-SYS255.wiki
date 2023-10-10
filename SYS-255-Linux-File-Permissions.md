Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/00156fcc-f7a3-4535-9569-f5f6fceb7891)

_**Goals of the Lab:**_
* Create a new user called Fred, and two new groups called Marketing and Management.
* Bob and Fred should be in the Marketing Group.
* Alice should be in the Management Group.
* Create directories /marketing and /management.

Solve the following file access control issues:
* Only the marketing group should have access to a file you create called /marketing/newproducts.txt
* Bob and Fred should be able to see newproducts.txt, but only Fred should be able to modify the file
* Alice is the manager.  The new file, /management/bobreview.txt should only be accessible to Alice and the management group

### Helpful Linux Commands

> Omit the parenthesis for commands below

* `groupadd (groupname)` adds a new group
* `usermod -aG (groupname) (username)` adds a user to a group > a is for append, G is for group
* `adduser` adds a new user
* `mkdir /(directoryname)` adds new directory
* `rmdir /(directoryname)` removes directory
* `su (username)` switch user
* `passwd (username)` changes user's password
* `ls -ld /(directoryname)` view the permissions for a directory
* `ls -l /(directoryname)` view all files and permissions within a directory
* `echo (word) > something.txt` saves the word to the new file you're creating
* `chgrp (group) /(directoryname)` changes the group of the directory Follow the directory by a file to change individual file group. 
* `chown (group) /(directoryname)` change ownership of the file. Follow the directory by a file to change individual file ownership. 
* `cd ~` switch to home directory
* `chmod (ugo)(-+)(rwx) file` allows to change the permissions of the file for the owner (u), group (g), and others (o). RWX is read, write, executre

### Deliverable:

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/854d4960-8e7f-4dcf-be79-a830a7c5afa5)

### File Permission Procedure: 
* SSH or PuTTY SSH into the DHCP
* Login as savannah, use `sudo -i` to create a privileged root user session

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/e5a60e60-d696-489e-9832-ccdc8950812f)
* `useradd` to create bob, alice, and fred

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/1767904c-0d12-4e3a-969e-8a09a1eb260c)
* `passwd` for each new user

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/1ce432eb-1ed6-4743-9197-8fccdbf6e6ae)
* `ls /home` to see the users
* `ls -ld /home` permissions for directory home and alice home

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/98c7bc38-38ff-49ac-bb1f-58c926ca6cd8)
* First alice is the owner, second alice is the group. 
* d stands for directory
* First rwx gives alice owner full permissions. Second set of three give no permissions to group, third give no permissions to others. These type of permissions can be changed for both directories and files. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/f2c7a237-2b82-41c8-bf1d-2b13e4b90e15)
* `groupadd` to create the marketing and management groups

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/69d49879-7154-4af1-8bb9-85f37ebfc3b3)
* `usermod -aG` for adding the users to their groups

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/8b3b6d8d-82e4-44e1-863c-a7875ab3287e)
* `mkdir` to create the directories

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/b1fbfc68-6614-4326-aafd-dfe635e26458)
* `ls -l /` to check that the directories were created

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/30a0e9fb-4bbc-4ea9-afdc-0fa2bac7cc61)
* `chgrp`to make marketing the group of the marketing directory
* You can login as alice using the `su` and `cd ~` commands to check that she cannot access the directory. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/aa06e374-d381-4d03-ab8c-aed89605f64f)
* Using `chmod 0-rwx /marketing` to remove others' permissions. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/fa9d203e-85ef-4c17-97ee-bc875b243ccd)
* Messing with management directory permissions
* Keep messing until it looks like the deliverable. 

* Use the `echo` commands to create the specified files
* Use the same commands to change permissions, owners, and groups of the files until it looks like the deliverable above. 
* `chown` can be used to change the owner so that way fred can have rwx, but bob will just have r access to the specific file in the marketing directory. 

### Helpful Links:
* https://www.pluralsight.com/blog/it-ops/linux-file-permissions#:~:text=Change%20Linux%20file%20permissions%20with,also%20presents%20potential%20security%20risks 