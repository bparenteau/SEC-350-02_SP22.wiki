#  firewalld rich rules on Rocky 8.5
```
# firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" service name="ssh" accept'  
# firewall-cmd --reload
```
_remember, you have to reload the firewall for changes to take effect!_
# installation and creation of the CA
Install the EPEL repository with `dnf install epel-release -y`  

Install Easy-RSA with `dnf install easy-rsa`  

Create a new directory for the Easy-RSA scripts (`mkdir /etc/easy-rsa`) and copy the Easy-RSA scripts over to this new directory (`cp -air /usr/share/easy-rsa/3/* /etc/easy-rsa`).  

Navigate to this new directory and initialize the pki with `./easyrsa init-pki`. Then, create the CA certificate and key with `./easyrsa build-ca` and the Diffie Hellman parameters with `./easyrsa gen-dh`.  

# creation of client keys and csr's for nginx
NOTE: make sure openssl is installed and running prior to this step.  

To generate an RSA private key on NGINX, use `openssl genrsa -out server.key 2048`.  

To generate a csr on NGINX, use `openssl req -new -key server.key -out server.csr`. Enter the correct information when prompted. 

# signing certificates
Once the client CSR has been copied to the CA, you can sign the CSR with `./easyrsa sign-req client [name of/path to CSR]`. The signed certificate can now be transferred back.  

# configuring nginx for tls
To start, edit the nginx.conf file. You can set the TLS version by changing the parameter `ssl_protocols TLSv1.2;` and changing the version number or adding more than one version number to allow support for several. Once that is done, save and close the conf file and reload the NGINX server.