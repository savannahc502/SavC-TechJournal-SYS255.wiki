Use the wget command to get the raw files of these onto the desired machine

***
Bash Script to Automate Installing Ansible: [ansibleinstall.sh](https://github.com/savannahc502/SavC-TechJournal-SYS255/blob/main/ansibleinstall.sh)
* `chmod +x ansibleinstall.sh`
* Run the script as `./ansibleinstall.sh`

***
LEMP Ansible Playbook Local: [lempinstalllocal.yml](https://github.com/savannahc502/SavC-TechJournal-SYS255/blob/main/lempinstalllocal.yml)
* May have syntax errors, and may not work on remote machines

LEMP Ansible Playbook Final Local: [lemp_local_install_final](https://github.com/savannahc502/SavC-TechJournal-SYS255/blob/main/final_lemp_local_install.yml)
* May not work on remote machines due to manipulation of file systems

Both require the following to be added to `sudo vi /etc/ansible/hosts`: 
```
[targets] 
localhost ansible_connection=local
```
* Run the playbook as `sudo ansible-playbook filename.yml`

*** 
LEMP Ansible Playbook Remote: [lempinstallremote.yml](https://github.com/savannahc502/SavC-TechJournal-SYS255/blob/main/lempinstallremote.yml)
* Requires your desired targets to be added to `sudo vi /etc/ansible/hosts` 
* * Run the playbook as `sudo ansible-playbook lempinstallremote.yml -i (targets file)`

***

Follow the Final Instructions: 
1. Edit the /etc/php-fpm.d/www.conf file to have user and group equal nginx instead of apache. 
2. In the same file, change the listen directive to /var/run/php-fpm/php-fpm.sock.
3. In the same file, chnage the listen.owner and listen.group to nginx and uncomment listen.mode. 
4. Run 'sudo systemctl restart php'
5. In the new /etc/nginx/conf.d/default.conf file, make the edits in the screenshot below. 
7. Test that the system works with the command 'nginx -t'
8. Run 'sudo systemctl restart nginx'
9. Run 'sudo chown -R admin.wheel /usr/share/nginx/html'
10. Run 'sudo mysql_secure_installation' and set a root password. Press enter for default values. 
11. Now you can make php files in /usr/share/nginx/html/. Test this by navigating in a browser to the correct page.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/aa0ea62e-4e51-4af5-8e64-72950fea037a)
