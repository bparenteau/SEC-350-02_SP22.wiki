# Lab 1.1 Configuration
**_Note: This specific configuration is for this environment and this lab, make sure to change descriptions, interfaces, and addresses to be relevant to where this is being used._**

## Syslog Server (hosted on log01/172.16.50.5)
First, edit the firewall rule to allow tcp and udp on port 514 with “sudo firewall-cmd --permanent --add-port=514/tcp” and “sudo firewall-cmd --permanent --add-port=514/udp”  
Uncomment the following lines in /etc/rsyslog.conf and then reboot the service  
![image](https://user-images.githubusercontent.com/70605672/150391985-0f7d44a0-b8b9-4caa-8744-5a582dce4159.png)
