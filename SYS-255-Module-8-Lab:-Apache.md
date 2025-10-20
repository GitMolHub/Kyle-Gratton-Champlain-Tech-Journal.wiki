# Introduction
In this lab, we set up a web server and added it to my Active Directory Domain.

# Linux Domain Join
To join a domain with Linux, you have to install realmd, samba, samba-common, oddjob, oddjob-mkhomedir, and sssd.

Then you can join a domain using realm join:
`realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`

# Apache Installation
On Rocky Linux:
* `sudo dnf install -y httpd`
* `sudo systemctl enable --now httpd`
Next, use firewall-cmd to allow HTTP and HTTPS, so devices on your network can access the server
* `sudo firewall-cmd --allow-service=http`
* `sudo firewall-cmd --allow-service=https`
* `sudo firewall-cmd --reload`