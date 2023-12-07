Use the wget command to get the raw files of these onto the desired machine

***
Bash Script to Automate Installing Ansible: [ansibleinstall.sh](https://github.com/savannahc502/SavC-TechJournal-SYS255/blob/main/ansibleinstall.sh)
* `chmod +x ansibleinstall.sh`
* Run the script as `./ansibleinstall.sh`

***
LEMP Ansible Playbook Local: [lempinstalllocal.yml](https://github.com/savannahc502/SavC-TechJournal-SYS255/blob/main/lempinstalllocal.yml)
* Requires the following to be added to `sudo vi /etc/ansible/hosts`: 
```
[targets] 
localhost ansible_connection=local
```
* Run the playbook as `sudo ansible-playbook lempinstalllocal.yml`

*** 
LEMP Ansible Playbook Remote: [lempinstallremote.yml](https://github.com/savannahc502/SavC-TechJournal-SYS255/blob/main/lempinstallremote.yml)
* Requires your desired targets to be added to `sudo vi /etc/ansible/hosts` 
* * Run the playbook as `sudo ansible-playbook lempinstallremote.yml -i (targets file)`