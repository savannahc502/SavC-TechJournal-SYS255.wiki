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


