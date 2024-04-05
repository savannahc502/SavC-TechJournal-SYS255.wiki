# Build Documentation: Manual LEMP Stack Installation
This section of the documentation will walk through how to create a LEMP stack on a CentOS 7 Linux Virtual Machine manually. 

***Assumptions***
* LAN is established and is controlled by a domain controller/admin. 
* An AD/DNS Server is properly configured. 
* A Firewall Server is properly configured. 
* You have some familiarity with CLIs. 
* You have some familiarity with configuring devices on your LAN. 
* You have some familiarity with Vim file editing. 
* Anything italicized in this section is something you should run as a command. 
* Some of the documentation may have to change for you build depending on hostnames, domain names, and IP addresses 

***
***Setting up the CentOS Virtual Machine:***
* Take a snapshot of the virtual machine before proceeding with the Lab. 
* Connect the network adapter to your LAN
* Turn on the machine and login using the default password provided by the instructor. 
* Type nmtui to open the Nmtui confgiruation GUI 
  * Click on the "Edit a connection" option
  * Go to ens192 (you're using the up/down arrows to navigate)
  * Change the IP Configuration to manual.
  * Add the address with the subnet mask, gateway, DNS server, and domain
    * IP address (ours is 10.0.5.16/24) 
    * Gateway/Firewall (ours is 10.0.5.2) 
    * DNS Server (ours is 10.0.5.6) 
    * Seach domain (ours are savannah.local or lily.local)
  * Check that automatically connect is selected
  * In the hostname, name it “bobhaters”
* Exit Nmtui and run `sudo systemctl restart network`
* Setup the Admin User: 
  * `useradd admin`
  * `passwd admin`
  * `usermod -aG wheel admin`
* Setup a DNS Record for Foward and Reverse Lookup of the New Machine
  - Follow the steps in the procedure section of [Lab-02](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Lab-02%3A-Server-2019%2C-ADDS-and-DNS) under "DNS and DNS Record Setup" and create the new host for the Foward Lookup Zone (remember to check off PTR as well). This is being done on the AD/DNS device.
* Secure SSH by disabling remote root login [SSH Login Lab](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-Securing-SSH-Lab)

***Time to SSH into the CenetOS using PowerShell and the Named User***
ssh admin@bobhaters

*** 

LEMP Nginx Installation and Updating: 
```
sudo yum update
sudo yum install epel-release
sudo yum install nginx
```


LEMP Firewall Permissions: 
```
sudo firewall-cmd –add-port=80/tcp –permanent
sudo firewall-cmd –add-port=443/tcp –permanent
sudo firewall-cmd --permanent --zone=public --add-service=http
sudo firewall-cmd --permanent --zone=public --add-service=https
sudo firewall-cmd --reload
```

LEMP Nginx Start and Enabling:
```
sudo systemctl start nginx
sudo systemctl enable nginx
   # Spot check in browser by going to http://10.0.5.16/
```

LEMP Install MariaDB MySQL
```
sudo yum install mariadb-server mariadb
sudo systemctl start mariadb
sudo systemctl enable mariadb
sudo mysql_secure_installation
   # Set root password and enter for default values
```

LEMP Install PHP
```
sudo yum install epel-release
sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm
sudo yum-config-manager --enable remi-php74
sudo systemctl start php-fpm
sudo systemctl enable php-fpm
sudo yum install php php-mysqlnd php-fpm
```

LEMP Configuration Files 
```
sudo vi /etc/php-fpm.d/www.conf
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/471339b5-ff81-454d-ba54-c088ca13726f)
* change apache to nginx
* In the same file, change the listen directive to /var/run/php-fpm/php-fpm.sock;

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/0a073beb-3a58-4d56-9159-b1a1a42f7da4)
* In the same file, change the listen.owner and listen.group to nginx, uncomment them, and uncomment listen.mode.

LEMP Configuring Nginx to Process PHP Pages 
```
sudo vi /etc/nginx/conf.d/default.conf
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/c3c8a321-f308-4f89-b22d-29a55a3f7640)

LEMP Testing the Configuration and the LEMP Stack
```
sudo nginx -t
   # Should receive an okay message. If not, check the previous configuration files, 
sudo systemctl restart nginx
sudo chown -R admin.wheel /usr/share/nginx/html
   # Now you can make php files in /usr/share/nginx/html/ directory and navigate to those pages in a web browser. 
```

***
# Build Documentation: Automated LEMP Stack Installation 

Ansible Installation: 
```
yum update
yum install epel-release
sudo yum install ansible
```
* Automated bash script for [ansible installation](https://github.com/savannahc502/SavC-TechJournal-SYS255/blob/main/ansibleinstall.sh)
* Make this file executable by running chmod +x ansibleinstall.sh
  - Save the script as ansibleinstall.sh and run the script as ./ansibleinstall.sh

Ansible Script for LEMP Stack Installation
* [The Final Script GitHub Link](https://github.com/savannahc502/SavC-TechJournal-SYS255/blob/main/final_lemp_local_install.yml)
* [The GitHub Raw Data Link](https://raw.githubusercontent.com/savannahc502/SavC-TechJournal-SYS255/main/final_lemp_local_install.yml) > should be used with the wget command

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/e44e073d-9d5e-465e-9e80-833f6846ee8a)
* This script is meant to be run after editing the Ansible hosts default file using the command `sudo vi /etc/ansible/hosts` and adding the above

Once the playbook is downloaded and the file configured correctly, you can run the playbook with the command sudo ansible-playbook filename.yml. 

NOTE: If you wanted to run this playbook against a remote machine from the machine you are ssh’d into (say running the LEMP stack installation on 100 machines at once), you would need to specify the hostnames accordingly in the ansible hosts file.

