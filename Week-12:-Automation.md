Some material may be copied from my notes, textbooks, online sources, and Champlain College's materials. Copying from this or any of my wikis is discouraged due to your risk of committing plagiarism and copyright issues.

***

Exploring advanced Desktop virtualization concepts while exploring how systems administration can be conducted at scale using automation tools such as Ansible. There are three new Linux VMs, where one will be used to control the other two through various means.

***

**_Initial Setup and Connectivity Check_**

For each new CentOS Box: 
* Ethernet cord and launch 
  * nmtui 
  * IP Address 
    * `Switch IPv4 Configuration to Manual`
  * 10.0.5.2 Gateway
  * 10.0.5.6 DNS
  * Hostname 
    * 10.0.5.70 (hostname: clone1)
    * 10.0.5.71 (hostname: clone2)
    * 10.0.5.72 (hostname: clone3)
      * all /24
  * systemctl restart network
* Add named privileged user 
  * Run useradd savannah
  * Run passwd savannah and fill out the password prompts 
    - **_same username and password_**
  * Run usermod -aG wheel savannah to add the new savannah to the admin ("wheel") group.
* After all of this is completed, follow the steps in the procedure section of [Lab-02](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-2%3A-ADDS-%28Active-Directory-Domain-Services%29#procedure-of-lab-02--server-2019-adds-and-dns) under "DNS and DNS Record Setup" and create the new host for the Foward Lookup Zone (remember to check off PTR as well). This is being done on the ad01-savannah device.

_**Testing Connectivity Using SSH**_

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/31675816-69a1-4c99-af32-6f0b12b25d53)

***

**_Setting up PSSH_**

On Clone 1: 
```
sudo yum install epel-release`
sudo yum install pssh`
```

Creating an RSA public and private key-pair, with the private key protected by a passphrase using the default key names id_rsa.pub and id_rsa: 
```
ssh-keygen
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/d733f22f-a793-474c-b15f-7c1433ee5abb)
* Check for that creation
```
ls -l .ssh/
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/64bdfae1-5e72-4866-8ada-4a9ddf514742)
* Push the public component of this keypair (id_rsa.pub) to our accounts on clone2 and clone3 (clone 2 shown above). 
```
ssh-copy-id savannah@clone2
```

Log Into Clone 2 via Clone 1 with the passphrase/private key: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/3af63d20-9778-4e7c-ac92-e5666a303996)


When a public key is copied via ssh-copy-id, it shows up on the remote system as `cat .ssh/authorized_keys`

***

**_ssh-agent_**

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/e704ffe1-f932-4919-ae98-15e5ac37ef62)
* _**Only lasts for the current session**_
```
eval `ssh-agent`
ssh-add -t 1h
```

***

**_/etc/sudoers_**

On both clone2 and clone3, adjust /etc/sudoers so that the highlighted line is uncommented:

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/2903e306-7a55-473f-9483-f142724584b5)
* This allows elevation to root without retyping a password if the current user is in the wheel group and is a common configuration.
```
sudo vi /etc/sudoers
```


![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/595a5495-8821-4aad-85ab-8753638ded45)
* With both the passphrase cached and the configuration files edited, the login process is secure and fast 

***

**_PSSH Automating Commands_**

```
vi hosts.txt

content:
clone2
clone3
```
* First, make a hosts.txt file that the hostnames of the machines you want to iterate through on separate lines. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/45d124c7-6f27-4255-8590-f414d1d44f2e)
* In order to run multiple systems at once, you need to use PSSH and call upon the text file of hostnames using the `-h` flag. 
* The full PSSH command syntax is: `pssh -h filename.txt comanndtorun
  - you can also use an `-i` flag to get inline output 

***

**_Ansible_**

Install Ansible: 
```
sudo yum install ansible
```

Check Connectivity: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/d1a59ec8-5fe9-45a4-bb39-6cedd127d843)

```
ansible all -i hosts.txt -m ping 
```

***

_**Ansible and sudo**_

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/c400c002-59c8-464b-abd9-5f79dbb042d5)
* "The /etc/passwd file is readable by everyone and the /etc/shadow file (which contains hashed passwords) is only readable by root.  
* Notice the success on tailing the /etc/passwd file and subsequent failure on /etc/shadow.  
* This is resolved by telling Ansible that the user associated with the ssh public key at the other end of the connection is a sudoer user (-b)."

Resources: 
* https://docs.ansible.com/ansible/2.8/reference_appendices/YAMLSyntax.html

***

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/28ae5541-0fbe-4161-b634-0c7f25f8c504)
* First, I had to edit the default ansible hosts file /etc/ansible/hosts to include my testers group. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/d61de7f7-a325-449a-a330-1461499782ac)
* I then had to create a yml file to be run by ansible. 
* ansible uses a naming convention that names a set of tasks that hold commands and command specifications, as pictured above. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/4617b47e-f1be-4c91-ab00-43f49920abb6)
* The contents of the .yml are shown above using the cat command. I then ran the .yml with the playbook command, and the Play Recap shows that the firewall changes were a success (the firewall list command is below). 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/e3387f7b-0f26-4a8d-af97-3cf3fc8e2474)

To confirm that the changes were made, I ran the specified command from the lab to show that port 49152/tcp was opened on clone2 and clone3. 

Resources: 
* https://docs.ansible.com/ansible/2.8/reference_appendices/YAMLSyntax.html
* Consulted with Jess Hansard, a student at UVM


***

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/342f3ea7-1535-4ba7-a4c5-2014c0a3538f)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/65d2085f-1fd2-46e2-872d-b567f9dc253b)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/63d0a287-610a-413f-89b4-9cc5435e5926)

After adding the provided ansible playbook and my own index.html file to the ~/nginx directory and adjusting/configuring them to the specifications of the lab, I ran the playbook against the hosts.txt file. The Play Recap shows the success of all of the tasks on both clone2 and clone3. I also used the curl command on clone2 and clone3 to display the content on index.html, which showed the successful echo command. 

I had to troubleshoot this part of the lab for a while since I placed the index.html file in the incorrect directory. That is why some of the tasks show “ok” instead of “changed,” since I test ran the playbook multiple times. 

