# Summary of Lab-04: DHCP and PuTTY
In this lab, we had to access the CentOS DHCP server through SSH, which could be done through Powershell and/or the PuTTY application. While the lab specifies that the PuTTY application should be downloaded on the AD Server, I found that the AD server ran very slow. Instead, I used the PuTTY application on the workstation (wks01-savannah) to remote into the DHCP server to install the DHCP services. 

Once remote in, we used the [Vim Text Editor](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-Linux-Assignment#4-vim-and-nano). This was done so we could edit the etc/dhcp/dhcpd.conf file and add the network configuration and lease times. It's important to remember to restart the machine every time you make edits, and don't forget to run `systemctl enable dhcpd` first. Then you have to allow the server to receive DHCP requests via the command line, using firewall-cmd --add-service=dhcp --permanent. More detailed steps can be found below in Procedure, with screenshots. 

# Procedure of Lab-04: DHCP and PuTTY

# Procedure of Windows 10 DHCP Client

# Notes and Troubleshooting

# DHCP and Wireshark: Further Research 

# Helpful Links

* VI Information and Commands: https://www.computerhope.com/unix/uvi.htm#Making-Simple-Changes 
* Linux Static and Dynamic IP Addressing: https://www.redhat.com/sysadmin/static-dynamic-ip-2 