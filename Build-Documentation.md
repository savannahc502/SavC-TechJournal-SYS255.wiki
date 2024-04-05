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

Please see [Code Instructions and Tips](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Code-Instructions-and-Tips) for final steps you have to complete after running the Ansible script. 

***
# Build Documentation: Web Application Scripting

Procedure:
* Enter the WKS, workstation, virtual machine, and start-up PowerShell
* Ssh into admin@bobhaters and use the admin password to enter
* Cd into /usr/share/nginx/html/ to enter the right directory.
* Vi main.php to create a new file in the directory and enter the file 
* Exit the file and open Notepad to start coding. After it is completed, the contents of Notepad will be pasted into the recently created main.php file. 


Start the code to establish the type of the file and to avoid errors
```
<!DOCTYPE html>
```

Include HTML and head underneath to establish the start of the HTML code and include a header for the website
```
<html>
<head>
```

To include a title that will be shown at the tab of the website. close the command the </ > needs to be included to avoid errors.
```
<title> Welcome to BobHater Group </title> 
```

To change the appearance of the website, include the following information. The first section focuses on the appearance of the body, specifically header 2 (h2) text, where it changes the font to Verdana, makes it centered, and changes the color of the text to SlateBlue.
```
<style>
       body {
           background-color: LightGray;
        }
        h2 {
            font-family: Verdana;
            text-align: center;
            color: SlateBlue;
        } 
```

The second half is for the paragraph (p) text, where it changes the font to Courier, makes
it centered, and changes the color of the text to gray. Close the style and head functions as well to avoid errors.
```
p {
            font-family: Courier;
            text-align: center;
            background-color: Gray;
            border: 2px solid black;
        } 
    </style>
</head>
```

***
Now that the style of the text has been established, it is time to write the text. Establish the body first and then header 2, (h2) and include the text below. Make sure to close h2 barackers to avoid errors.
```
<body>
    <h2>
        This is a website dedicated to all of the Bob Haters.
    </h2>
```

Create the paragraph including the text, and remember to close the brackets to avoid errors.
```
   <p>
        Throughout SYS255 history, the Bobs have taken advantage of our generous service. We have helped the Bobs, giving them access to stuff, and making sure they could log in to their accounts. But once we denied them access to Alice's management files, Bob turned against us. He stole our DCHP server and ran away with it.";
    </p>
```

Create another paragraph below. It will separate the large paragraphs above with the new text being implemented, making it easier to read.
```
<p>
        Now, we dedicate this website to the ones who have suffered at the hands of EVIL BOB.
    </p>
```

***

Exit Notepad and enter into Powershell. Use the command `curl https://images.lbc.co.uk/images/250732?crop=16_9&width=660&relax=1&format=webp&signature=JfpH-D0ZovooYaP10gZvSlEWm6Y` This will download the file into the Cent02 7 Linux machine as saved files on the Workstation Virtual Machine will not work due to being virtually connected into CentOS. 

Enter back into Notepad and add the following command. This will display a photo on the website. The style allows the image to be centered and creates a black border.
```
   <p style="text-align: center; border: 2px solid black;">
        <img
src="https://images.lbc.co.uk/images/250732?crop=16_9&width=660&relax=1&format=webp&signature=JfpH-D0ZovooYaP10gZvSlEWm6Y" >
    </p>
```

Create another paragraph and enter the text inside. Remember to close the paragraph to avoid errors.
```
<p>
        In order to keep track of Bob's crimes, we keep the date below. It will stay here and change until Bob is finally punished for his crimes. Then the date will stop at the exact time when Bob went to jail";
    </p>
```

The code below is another paragraph, but PHP code is included. PHP code allows updated and real-time data through year, month, and day and shows the day of the week. For example, 2023/12/8 and Friday. 
```
   <p>
        today's date is <b><?php echo date('Y/m/d'); ?></b> and it's a <b><?php echo date('l'); ?></b> today.
    </p>
```

Add another paragraph with the text below. Do not forget to close the brackets with </p> to avoid errors.
```
   <p>
        If you have a story about a time when you confronted Bob and his awful schemes, please let us know below.
    </p>
```

***
The next lines of code will be using PHP. This section allows users on the website to include their input in the designated sections. The PHP code allows access to a new php file called process_form.php. This code also creates two bars that allow users to type into and then create a submit button at the bottom.
```
   </p>
    <?php
    <form action="process_form.php" method="post">
        <label for="write">Enter a time when Bob has been a pain in your life:</label><br>
        <input type="text" id="write" name="write"><br>
        <label for="name">Please enter your name:</label><br>
        <input type="text" id="name" name="name"><br><br>
        <input type="submit" value="Submit">
    </form>
    ?>
```

End the Notepad file by closing the body and HTML brackets. 
```
</body>
</html>
```

***
* Copy all of the code from Notepad, enter the main.py file,  type i to make the file insert items, and paste the code into the PHP file. Use the ESC button to exit out of insert mode, then type :wq to write and quit the file
* Type vi process_form.php to create a new PHP file. 
* Enter a fresh Notepad to start typing code
* Begin the HTML by addressing the doctype a d by adding HTML and head brackets.
```
<html>
<head>
```

Create a title that displays at the tab of the website. Do not forget to close the brackets to avoid errors.
```
<title>Thank You</title>
```

Include the following code, as it will change the style of the body text. The background is changed to LightGray, the font for header two is changed to Verdana, and the font for the paragraph is changed to Courier. Close the head bracket at the bottom of this section.
```
   <style>
        body {
            background-color: LightGray;
        }
        <link>h2</link> {
            font-family: Verdana;
        }
        <link>p</link> {
            font-family: Courier;
        }
    </style>
</head>
```


Create the body and header 2, along with two paragraphs. The paragraphs will include PHP, as it uses data from the previous main.php file. End the file by closing the body and HTML brackets.
```
<body>
    <h2>Thank You</h2>
    <p>Thank you, <?php echo $_POST['name']; ?>, for sharing your story:</p>
    <p><?php echo $_POST['write']; ?></p>
</body>
</html>
```

* Copy all of the code from Notepad, enter the process_form.py file,  type i to make the file insert items, and paste the code into the PHP file. Use the ESC button to exit out of insert mode, then type :wq to write and quit the file
* Cat both main.py and process_form.py to check the code for any errors. Cat allows the files to be read without calling any functions inside.
* Enter Google Chrome and locate the top bar. Type in, http://10.0.5.16/main.py  to enter the website. 
