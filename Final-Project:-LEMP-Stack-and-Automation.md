Bash Script to Automate Installing Ansible: [ansibleinstall.sh](https://github.com/savannahc502/SavC-TechJournal-SYS255/blob/main/ansibleinstall.sh)
* `chmod +x ansibleinstall.sh`
* Run the script as `./ansibleinstall.sh`

***
LEMP Ansible Playbook: [lempinstall.yml](https://github.com/savannahc502/SavC-TechJournal-SYS255/blob/main/lempinstall.yml)
* Requires the following to be added to `sudo vi /etc/ansible/hosts`: 
```
[targets] 
localhost ansible_connection=local
```
* Run the playbook as `sudo ansible-playbook lempinstall.yml`
