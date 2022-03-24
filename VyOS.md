# Lab 1.1 fw01 Configuration
**_Note: This specific configuration is for this environment and this lab, make sure to change descriptions, interfaces, and addresses to be relevant to where this is being used._**

## Setting Hostname
Log in with the given credentials.  
Type configure and hit enter.  
Enter “set system host-name fw1-braeden”.  
Commit and Save.   
Enter exit until you are met with a login prompt.  
Log back in and make sure the hostname has updated.

## Interface Assignment
Once again, enter configure.  
To show the details of each interface, enter “show interfaces”.  
Check to see if any interfaces are addressed with DHCP. If they are, enter the command “delete interfaces ethernet [interface name] address dhcp.  
Set the interface address with “set interfaces ethernet [interface name] address [address]".  
* For example, the DMZ command would be “set interfaces ethernet eth0 address 10.0.17.112/24”  
Enter commit, save, and exit again.
Repeat this for each interface, giving them the relevant address and subnet mask.  
Make sure to add a description for each interface (once again in configure) with “set interfaces ethernet [interface name] description [network they are connected to]”.  
* For example, the DMZ description command would be “set interfaces ethernet eth0 description SEC350-WAN”  

## Gateway and DNS
Enter configure.  
Enter “set protocols static route 0.0.0.0/0 next-hop 10.0.17.2”.  
Enter “set system name-server 10.0.17.2”.  
Commit, save, and exit.  
Make sure to restart the system before trying to ping!  

## NAT Forwarding
Configure  
Set nat source rule 10 description “NAT FROM DMZ to WAN”  
Set nat source rule 10 outbound-interface eth0  
Set nat source rule 10 source address 172.16.50.0/29  
Set nat source rule 10 translation address masquerade  
Commit  
Save  
_Note: This specific configuration is for this environment and this lab, make sure to change descriptions, interfaces, and addresses to be relevant to where this is being used._
## DNS Forwarding 
Configure  
Set service dns forwarding listen-address 172.16.50.2  
Set service dns forwarding allow-from 172.16.50.0/29  
Commit  
Save  
_Note: This specific configuration is for this environment and this lab, make sure to change descriptions, interfaces, and addresses to be relevant to where this is being used._

# Assessment Deliverable 10