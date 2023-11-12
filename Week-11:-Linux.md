Resources:
* [How To Install Linux, Apache, MySQL, PHP (LAMP) stack On CentOS 7 | DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7) 
* [How To Install WordPress on CentOS 7 | DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7)

***

_**Step 1: Setup the Server**_

Follow Along With: [Apache Web Server](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-8%3A-Apache-Web-Server) 
* Ethernet cord and launch 
  * nmtui 
  * 10.0.5.10/24 (anything below 11 that isn’t in use) —> 10.0.5.20/24
    * `Switch IPv4 Configuration to Manual`
  * 10.0.5.2 Gateway
  * 10.0.5.6 DNS
  * Hostname blog01-savannah
  * systemctl restart network
* Add named privileged user 
  * Run useradd savannah
  * Run passwd savannah and will out the password prompts
  * Run usermod -aG wheel savannah to add the new savannah to the admin ("wheel") group.
  * This is the local admin account now -- test sign in and pinging for connectivity.
    * [Setting up Users on CentOS](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-3%3A-Linux#setting-up-users-on-centos)
* After all of this is completed, follow the steps in the procedure section of [Lab-02](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-2%3A-ADDS-%28Active-Directory-Domain-Services%29#procedure-of-lab-02--server-2019-adds-and-dns) under "DNS and DNS Record Setup" and create the new host for the Foward Lookup Zone (remember to check off PTR as well). This is being done on the ad01-savannah device.
  * Secure SSH by disabling remote root login [SSH Login Lab](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-Securing-SSH-Lab)
  * Might need this: [Apache Installation and firewall-cmd configuration](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-8%3A-Apache-Web-Server#apache-installation-and-firewall-cmd-configuration)

```
Note: With DNS Record change, if you get a warning that there might be DNS spoofing, type ssh-keygen -R hostname or IP address → in this case that was ssh-keygen -R blog01-savannah
```

[Linux Domain Join](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-8%3A-Apache-Web-Server#linux-domain-join)
* sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
* realm join --user=savannah.ciak-adm@savannah.local savannah.local
* realm list (checking for correcting domain) 
* You can also check the active directory to see that it has been added
* Should be able to ping hostnames on the LAN via blog01-savannah now 

***

Installing WordPress

Step 0 
* sudo yum update

Step 1 —  Install the Apache Web Server (Did this [Here](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-8%3A-Apache-Web-Server#apache-installation-and-firewall-cmd-configuration))
* ssh loginto web01-savannah as the named privileged user 
* sudo yum install httpd 
  * sudo systemctl start httpd
  * systemctl enable httpd

* firewall-cmd --add-port=80/tcp --permanent
* firewall-cmd --add-port=443/tcp --permanent
* firewall-cmd --reload
* Test that by showing wks browsing to web01 by hostname

Step 2 – Installing MySQL (MariaDB)
* sudo yum install mariadb-server
* sudo systemctl start mariadb
* sudo systemctl enable mariadb

Step 3 – Install PHP
* sudo yum install php php-mysql
* systemctl restart httpd

Step 4 – MySQL and WordPress
* mysql -u root -p
* CREATE DATABASE wordpress;cd
* CREATE USER savannah@localhost IDENTIFIED BY 'TimeToFight2023!';
* GRANT ALL PRIVILEGES ON wordpress.* TO savannah@localhost IDENTIFIED BY 'TimeToFight2023!';
* FLUSH PRIVILEGES;
* Exit

Step 5 – Install WordPress
* sudo yum install php-gd
* sudo service httpd restart
* cd ~ 
  * wget http://wordpress.org/latest.tar.gz
* tar xzvf latest.tar.gz
* sudo rsync -avP ~/wordpress/ /var/www/html/
* mkdir /var/www/html/wp-content/uploads
* sudo chown -R apache:apache /var/www/html/*

Step 6 – Begin WordPress Configuration 
* Mostly done through web interface, but this needs to be done first:
* cd /var/www/html
* cp wp-config-sample.php wp-config.php
* nano wp-config.php
  * The only modifications we need to make to this file are to the parameters that hold our database information. We will need to find the section titled MySQL settings and change the DB_NAME, DB_USER, and DB_PASSWORD variables in order for WordPress to correctly connect and authenticate to the database that we created.
* systemctl restart httpd
* navigate to your server’s domain name or public IP address on workstation

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/a0cd1232-c402-49a1-9343-2b028c15eb0e)
* https://www.ezeelogin.com/kb/article/how-to-upgrade-php-to-7-2-on-centos-282.html 
* Or
* https://phoenixnap.com/kb/install-php-7-on-centos
  * sudo yum install epel-release 
  * sudo yum install   http://rpms.remirepo.net/enterprise/remi-release-7.rpm 
  * sudo yum install yum-utils -y 
  * sudo yum-config-manager --enable remi-php72 
  * sudo yum update 
  * sudo yum install php72 