#  firewalld rich rules on Rocky 8.5
`# firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" service name="ssh" accept'  
# firewall-cmd --reload
`
_remember, you have to reload the firewall for changes to take effect!_
# installation and creation of the CA
_Source: [https://bit.ly/3v2kJro](https://bit.ly/3v2kJro)_
# creation of client keys and csr's for nginx
# adding a trusted certificate to windows
# signing certificates
# configuring nginx for tls
