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
