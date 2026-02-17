# Don't Panic! You've done this before. Just look at what daddy [Claude](https://claude.ai/share/652dac34-c0f3-4f67-98d5-013fb03b2ac9) told you, and you'll be fine.

## Pre-Key thingy
Dont forget to do the uhhhhh pre-key stuff :)
* Hostname
* Named user (with root privileges)
* Make sure the uh network stuff was done right (because sleepy Joe is my professor)
* OOH and uh make folders in the home directory for certs and keys.

## Make the Keys
On the Web Server:

`openssl genrsa -out ~/key/websrv.key 2048`

On the CA Server:

`openssl genrsa -out ~/key/cakey.pem 2048`

## Make CA
On CA Server:

`openssl req -new -x509 -key ~/cert/cakey.pem -out ~/cert/cacert.pem -days 365`

## Make Certificate Signing Request (CSR)
On Web Server:

`openssl req -new -key ~/key/websrv.key -out ~/cert/websrv.csr`

## Move CSR from Web Server to CA
On Web Server:

`scp websrv.csr kyle@<CA_IP_ADDRESS>:~/cert/`

## Make a Signed Cert
On CA Server:

`openssl x509 -req -in ~/cert/websrv.csr -CA ~/cert/cacert.pem -CAkey ~/key/cakey.pem -CAcreateserial -out ~/cert/websrv.crt -days 365`

## Move Cert from CA to Web Server
On CA Server:

`scp ~/cert/websrv.crt kyle@<WEB_SERVER_IP_ADDRESS>:~/cert/`

# And that's it! Now move the Cert and Key to where they need to uh, go and make a friendly HTML page and make the server HTTPS :) Everything from here onward will be on the Web Server.

## Moving the Cert and Key

`sudo cp ~/key/websrv.key /etc/pki/tls/private`

`sudo cp ~/cert/websrv.crt /etc/pki/tls/certs`

## Installing mod-ssl

`sudo dnf update`

`sudo dnf install -y mod-ssl`

## Edit config file
Go to /etc/httpd/conf.d/ssl.conf and do the SSL config lines lol. make sure the cert and key lines point to the right places. if apache doesnt see the files, it may be because SELinux sucks. Run the following commands:

`sudo ls -Z /etc/pki/tls/certs/websrv.crt`

`sudo ls -Z /etc/pki/tls/private/websrv.key`

`sudo restorecon -v /etc/pki/tls/certs/websrv.crt`

`sudo restorecon -v /etc/pki/tls/private/websrv.key`

Now restart apache and you're done :).