Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/091a81c2-8f1e-44e2-8d1c-962514fd3470)
* Champlain College Material

### How to Disable the SSH Root Login: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/7ee4fa77-8b66-4ea6-ad4a-22d686e96767)
* https://www.ionos.com/help/server-cloud-infrastructure/getting-started/important-security-information-for-your-server/deactivating-the-ssh-root-login/ 

### Editing the SSH Config File

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/749e6a31-041c-46e3-9c8a-6de687c446f1)
* Go to vi /etc/ssh/sshd_config


![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/99d781bf-363f-4ed6-b77c-d7482e5862a1)
* Find PermitRootLogin and change yes to no, and delete the hashtag

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/b66659fe-d5f6-49be-b279-d8282d19324c)
* Make sure to restart so it's been saved. Also do the start command first if not done already. 

### Using Grep to Confirm Failed SSH Root Login: 
![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/e39780cd-6be9-43a6-9b29-d85d18784899)
* Make sure to attempt logging in SSH Root before doing this so that failed attempts actually show up. 

### User ID in Linux Kernel
* https://linuxhandbook.com/uid-linux/

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/3695ef7e-3ba4-4038-81a7-37fd987af7d4)

You can determine the root user’s identification (UID) and group ID (GID) by using the cat command and examining the /etc/passwd file amd doing a grep search for root. This file contains user information. 
 
The UID is the third field and the GID is the fourth field, both 0 in this case. This is because in CentOS, and most Linux distributions, 0 is reserved for the root user. Looking at the failed log attempts, the log-in by root user failed because the uid was less than or equal to 1000. In this case, the UID for root is 0, and therefore could not log in. The logic behind securing root SSH login is by not allowing users with an ID of less than 1000 remote SSH into the system. According to the reference article, “In Ubuntu and Fedora, UID for new users start from 1000” – so, other users should be able to remote in, just not the root user. 

Reference: https://linuxhandbook.com/uid-linux/ 

