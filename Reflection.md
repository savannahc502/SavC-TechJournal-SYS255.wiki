# Discussion and Conclusion
Savannah wanted to automate the entire installation process of the LEMP stack but had difficulties troubleshooting the ability for Ansible to run interactive commands that required user input (such as mysql_secure_installation). It was also difficult to create an Ansible playbook that would download “Final Instructions” as a text file to a specified directory given permission issues and not knowing the file structures of other systems that may be running the script. To alleviate this issue, Savannah created an installation file that should use the echo command to print out final instructions for a user. Savannah attempted to run this script but due to indentation issues, it was throwing syntax errors. Savannah rewrote a more simple script without the final instructions. 

It took quite a while to figure out how to implement PHP into the HTML code, as most of the examples were only using echo, a command to display text on the website. Lily was able to eventually find references that allowed her to implement real times and dates, along with user input. As a bonus, she was able to create a new PHP file that was linked to the main.php, and with the submit button that she coded, it would send the user to the new “tab” or the new PHP file. It all took a lot of time to implement, but the HTML portion of the files was not that hard to understand due to past knowledge. 

***
# References
* Afreen, Sana. “How to Install and Configure Ansible on Centos.” Simplilearn.Com, Simplilearn, 21 Feb. 2023, [www.simplilearn.com/tutorials/ansible-tutorial/ansible-installation](http://www.simplilearn.com/tutorials/ansible-tutorial/ansible-installation). 
* Anicas, Mitchell, and Erika Heidi. “How to Install Linux, Nginx, Mysql, PHP (LEMP) Stack on Centos 7.” DigitalOcean, DigitalOcean, 21 Apr. 2020, [www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-centos-7](http://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-centos-7).
* “Ansible.Builtin.Yum Module – Manages Packages with the Yum Package Manager.” Ansible.Com, 7 Dec. 2023, docs.ansible.com/ansible/latest/collections/ansible/builtin/yum_module.html. 
* “Ansible Yum Module Tutorial - Complete Beginner’s Guide.” YouTube, 29 Jan. 2019, https://youtu.be/RXtvhicOlWA?feature=shared. Accessed 8 Dec. 2023.
* bhavikbhatia17. “Difference between Lamp Stack and Lemp Stack?” GeeksforGeeks, GeeksforGeeks, 12 Apr. 2022, [www.geeksforgeeks.org/difference-between-lamp-stack-and-lemp-stack/](http://www.geeksforgeeks.org/difference-between-lamp-stack-and-lemp-stack/). 
* Ciak, Savannah. “Week 8: Apache Web Server.” GitHub, https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-8%3A-Apache-Web-Server. Accessed 29 Nov. 2023. 
* G., Edgaras. “How to Install Lemp Stack (Nginx, Mysql, PHP V7) on Centos 7.” Hostinger Tutorials, 5 Sept. 2023, [www.hostinger.com/tutorials/how-to-install-lemp-centos7](http://www.hostinger.com/tutorials/how-to-install-lemp-centos7).

* “How to Delete Multiple Lines in VI Editor.” GeeksforGeeks, GeeksforGeeks, 2 Oct. 2023, [www.geeksforgeeks.org/how-to-delete-multiple-lines-in-vi-editor/](http://www.geeksforgeeks.org/how-to-delete-multiple-lines-in-vi-editor/). 

* “How to Read a User’s Input to the PHP Console.” Educative, [www.educative.io/answers/how-to-read-a-users-input-to-the-php-console](http://www.educative.io/answers/how-to-read-a-users-input-to-the-php-console). Accessed 8 Dec. 2023. 

* “How to Set Background Color in HTML?” Online Tutorials, Courses, and eBooks Library, [www.tutorialspoint.com/How-to-set-background-color-in-HTML](http://www.tutorialspoint.com/How-to-set-background-color-in-HTML). Accessed 8 Dec. 2023.

* “How to Use PHP in HTML ?” GeeksforGeeks, GeeksforGeeks, 16 July 2021, [www.geeksforgeeks.org/how-to-use-php-in-html/](http://www.geeksforgeeks.org/how-to-use-php-in-html/). 
* Laird, Cameron. “How to Create a Lamp Stack Application.” Linode Guides &amp; Tutorials, Akamai, 18 Apr. 2023, [www.linode.com/docs/guides/how-to-create-a-lamp-stack-application/](http://www.linode.com/docs/guides/how-to-create-a-lamp-stack-application/). 
* “Learn to Code.” W3Schools Online Web Tutorials, www.w3schools.com/. Accessed 8 Dec. 2023. Used this website to find many instructions on HTML and PHP scripting. 
* “PHP Examples.” W3 Schools, [www.w3schools.com/php/php_examples.asp](http://www.w3schools.com/php/php_examples.asp). Accessed 29 Nov. 2023.
* Pouliot, Lily. “Home.” GitHub, https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki. Accessed 29 Nov. 2023. 
* Simonin, Brad. “Learning Ansible with Centos 7 Linux.” Medium, Medium, 12 July 2022, brad-simonin.medium.com/learning-ansible-with-centos-7-linux-12461043fd02. 
* Soni, Sajal. “How to Use PHP in HTML: Envato Tuts+.” Code Envato Tuts+, Envato Tuts, 26 Mar. 2022, code.tutsplus.com/how-to-use-php-in-html-code--cms-34378t. 
* Swain, Ranjit, director. Complete LAMP Stack Installation and Setup | Linux Apache MySQL PHP | Deploying Web Application. YouTube, 9 July 2022, https://youtu.be/t6su7K2zMmk?feature=shared. Accessed 29 Nov. 2023. 
* “Ubuntu: Using Curl to Download an Image.” Stack Overflow, stackoverflow.com/questions/32330737/ubuntu-using-curl-to-download-an-image. Accessed 8 Dec. 2023.
* Webhi, WebHi. “Installation of Nginx, Mysql, PHP (Lemp) on Centos 7.” Tutorial & Documentation, 2 Sept. 2022, [www.webhi.com/how-to/installation-of-nginx-mysql-php-lemp-on-centos-7/](http://www.webhi.com/how-to/installation-of-nginx-mysql-php-lemp-on-centos-7/).
* welldata. “What Is the Difference between Lamp & Lemp Stack?” WellData, 2023, [www.welldata.co.uk/knowledge-base/linux-lamp-or-lemp-stack/](http://www.welldata.co.uk/knowledge-base/linux-lamp-or-lemp-stack/).
* Yang, Kong, and Erika Heidi. “How to Install Linux, Apache, Mysql, PHP (LAMP) Stack on Ubuntu 22.04.” DigitalOcean, DigitalOcean, 26 Apr. 2022, [www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-22-04](http://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-22-04).