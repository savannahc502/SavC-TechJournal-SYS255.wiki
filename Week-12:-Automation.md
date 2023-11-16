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
* `sudo yum install epel-release`
* `sudo yum install pssh`

