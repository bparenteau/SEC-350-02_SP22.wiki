Video Demo: (File Currently Uploading, Link Available in Morning)

# FW01 (VyOS)

## Networks and Interfaces 

eth0:
* Network: WAN
* Address: 10.0.17.118  

eth1:
* Network: LAN
* Address: 172.16.150.2  

eth2:
* Network: DMZ
* Address: 172.16.50.2  

eth3:
* Network: MGMT
* Address: 172.16.200.2

## Authentication Logs

In the Configuration mode, enter `set system syslog host 172.16.200.11 facility authpriv level info`.  

This will send Authentication Logs to log01 (the designated address) which are viewable on Splunk and in the remote-syslog folder on the machine.  

# Log01 (centOS7)

## Splunk Installation and Configuration 

Create a user to use with spunk from root with the following commands:
```groupadd splunk  
useradd -d /opt/splunk -m -g splunk splunk``` 
Make sure to add a password to this new user!  

From root, run the following command to install splunk on the CentOS box:  
`wget https://download.splunk.com/products/splunk/releases/8.1.0/linux/splunk-8.1.0-f57c09e87251-Linux-x86_64.tgz`  

Decompress this file with the tar command:  
`tar -xvzf splunk-8.2.5-77015bc7a462-Linux-x86_64.tgz`  

Move to the splunk/bin directory and run the command `./splunk start` to start splunk. Go through and agree to licensing as needed. Set the administrator username and password to something you will remember. This will be used to log into Splunk through your browser.  

Make sure to update your firewall to allow ports for the splunk browser page (namely ports 8000 and 8080) with firewall-cmd.  

Before being able to navigate to your Splunk page, you will need to install httpd with `yum install httpd`, set it to be enabled upon launch, and use firewall-cmd to allow the http and https services through.  

Navigate to your Splunk page either by going to the address (172.16.200.11) or using the hostname if DNS is set up, and make sure you are accessing it through port 8000.  

Once logged in to the page, go to Settings -> Data inputs -> Files and Directories -> add new and add your needed log directories (remote-syslog is going to be an important one to add here). Splunk should now be able to be used!  

# Web01 (Ubuntu)

## Authentication Logs (repeated on Zeek as well)
On web01, create a configuration file in /etc/rsyslog.d. For now, that file should contain the following:  
```user.notice @172.16.200.11  
authpriv.* @172.16.200.11```  
This second line will allow for Authentication logs to be sent to Log01

## HTTP Logging

The apache2 package will need to be installed on web01 and allowed through the system firewall before this to both allow a webpage to visit and to allow the associated logs to be created.  

Create a configuration file named 02-apache2.conf in Web01's /etc/ryslog.d directory. This file should contain the following:  
```module(load="imfile" PollingInterval="10" statefile.directory="/var/spool/rsyslog")  
input(type="imfile"  
      File="/var/log/apache2/error.log"  
      Tag="http_error"  
      Severity="error"  
      Facility="local6")  
local6.error        @172.16.200.11:514```  

Since this will using port 514, be sure to allow that through your system firewall as well. You can verify this configuration file with the following command `rsyslogd -N1 -f /etc/rsyslog.d/02-apache2.conf`, and then restart rsyslog.  

Additionally, you will need to install logger to configure Apache to send logs to syslog. Once logger is installed, edit apache's configuration file with `nano /etc/apache2/sites-available/000-default.conf` and change the ErrorLog and CustomLog fields to show the following:  
`ErrorLog "| /usr/bin/logger -thttp_error: -plocal6.err"  
CustomLog ${APACHE_LOG_DIR}/access.log combined`  

Edit your rsyslog conf file to include the line `local6.err @172.16.200.11:514`. Finally, restart both rsyslog and apache2 to make sure these changes take hold.

# Zeek (Ubuntu) 

## Sending Zeek logs to Log01

Prerequisites: Make sure Zeek is installed on the machine, there are two interfaces for the zeek machine (one pointing to MGMT and one to the DMZ), and configure the Zeek log output to output to JSON.

Go into Splunk, go to the Settings tab, Data, Indexes, New Index, and create a new index named zeek.  

Create a Splunk user on the Zeek machine with:  
```sudo groupadd splunk  
sudo useradd splunk -g splunk -G zeek
sudo passwd splunk```  

Next, we will install a Splunk Universal Forwarder. For the first part of this step, you will need to login to the official Splunk page and acquire a wget download command to download the forwarder to our machine. Once you use wget, use rpm to install the file, with the file name being the file named in the wget link.  

As root, change the ownership of /opt/splunkforwarder to your newly created splunk user with `chown -R splunk:splunk /opt/splunk`. Change to your splunk user with `su splunk`, change your directory to /opt/splunkforwarder/bin, and start splunk with `./splunk start --accept-license`. Set your administrative password, and then stop the forwarder instance.  

Edit /opt/splunkforwarder/etc/system/local/limits.conf to have 
`[thruput]  
maxKBps = 0`, removing the default limit for the processor.  

Edit /opt/splunkforwarder/etc/system/local/inputs.conf to contain the following:
```[default]  
host = sensor  
[monitor:///opt/zeek/logs/current/conn.log]  
_TCP_ROUTING = *  
index = zeek  
sourcetype = zeek_conn```  
Continue with this pattern, changing the monitor and sourcetype to reflect the type of log you want for each Zeek log you want to forward.  

Edit /opt/splunkforward/etc/system/local/outputs.conf to look like the following:  
```[tcpout]  
defaultGroup = default-autolb-group  
[tcpout:default-autolb-group]  
server = 172.16.200.11:9997  
[tcpout-server://172.16.200.11:9997]```  

Make sure that the port listed above is allowed through any necessary firewalls. Finally, start the forward as the splunk user and make sure it was able to run properly.

# MGMT01 (Windows 2019 Server)

## SYSMON Setup and Logging (Repeated on WKS01)  

To begin, download and unzip Sysmon from Sysinternals from the official Microsoft site. Additionally, create an xml file with the contents of a configuration of your choice. For this environment, I used the SwiftOnSecurity configuration file. Once this has been done, run PowerShell as an admin, navigate to the directory Sysmon folder you just unzipped, and execute the following command to add a configuration file:  
`Sysmon.exe -i sysmonconfig-export.xml -accepteula`  

Next, install and deploy the Splunk Universal Forwarders for Windows, and edit it's input.conf file to contain the following:  

```[WinEventLog://Microsoft-Windows-Sysmon/Operational]  
disabled = false  
renderXml = true  
source = XmlWinEventLog:Microsoft-Windows-Sysmon/Operational```  

Lastly, add the Splunk Add-On for Microsoft Sysmon to your Splunk server to make sure the logs have the proper formatting and codes for Splunk.