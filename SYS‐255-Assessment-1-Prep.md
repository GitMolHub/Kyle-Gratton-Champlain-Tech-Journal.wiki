# Introduction
This page is dedicated to preparation for my first hands-on assessment for SYS-255, where we'll be taking everything we learned over the past 5 weeks and attempt to make our own [[Proxmox]] network in 4 hours (yay...)

If I formatted this right, I should be able to just go down this page and have everything work the first-ish time.

# Network Diagram
![SYS-255 Network Diagram](https://github.com/user-attachments/assets/33a3690c-8ff1-4cfd-9643-f71216a1b77a)

* This is a quick sketch of the [[Proxmox]] network we made, which will be very similar to what we'll be making during the assessment. You can see that the firewall will act as the main gateway between the WAN and my LAN. The DHCP server will use the firewall for the default gateway as well. My AD/DNS server will be the default gateway between the devices in my LAN and my firewall for my workstation. 

>[!NOTE]
>For all of the following devices, you need to add your own privelaged user and set the hostname accordingly, following the `<What the device is>1-<firstname>` scheme.
>
>You're also responsible for making your own passwords and storing them in a safe place.
>
>Also, make sure you wire stuff properly. The firewall should be the only device connected to the WAN.

# Firewall
## Interfaces
For this, just note the MAC addresses of your interfaces in [[Proxmox]] before assigning which one is for the WAN and the LAN.

## Configuration
For the network we configured, the firewall's IP address was 10.0.5.2, so to enter its web interface, just enter its IP address into a browser, using the same credentials you used to sign in to it before.

### System Wizard: General Information
* Hostname: fw1-kyle
* Domain: kyle.local
* Primary DNS: 8.8.8.8
### System Wizard: Configure WAN Interface
* RFC1918 Networks: Uncheck "Block private networks from entering via WAN"
### System / User Manager: Set Root Password
* Don't forget it, write it down somewhere.

# DNS / ADDS Role
## Initial Configuration
| Setting | Value |
| --- | --- |
| IP Address and Netmask | 10.0.5.5/24 |
| Gateway | 10.0.5.2 |
| DNS |  10.0.5.2 |
| Search Domain | kyle.local |
| Hostname | ad0101-kyle |
* Reboot after changing hostname.

## Adding DNS and Active Directory
* Go to "Server Manager > Manage > Add Roles and Features"
* Select "Active Directory Domain Services > Add Features". Pick "Active Directory Domain Services"

## Promotion
There should be a link to promote the server to the Domain Controller. Part of doing that is creating a forest, which I will name kyle.local.

You'll also have to set a DSRM password for recovery purposes.

## DNS Manager
I think you can start by adding the Reverse Lookup Zone for your network so you can add Forward Lookup entries for your firewall, DHCP, and AD.

## Create Named Domain Users
1. Find "AD DS" on the left side of Server Manager.
2. Go to "Active Directory Users and Computers".
3. Add a new user under your domain's "User" folder named "kyle.gratton-adm" and create a password for them.
4. Add the new user to the "Domain Admins" group.
5. Repeat steps 1-4 to add another user named "kyle.gratton". Do not add them to "Domain Admins" group.

# DHCP Server (Rocky Linux)
## nmtui
This is the network manager I used to manually set a network configuration on my network. I used the following settings:

| Setting | Value |
| --- | --- |
| IP Address and Netmask | 10.0.5.3/24 |
| Gateway | 10.0.5.2 |
| DNS |  10.0.5.5 |
| Search Domain | kyle.local |
| Hostname | dhcp01-yourname |

## Installing DHCP Service
`sudo dnf install dhcp-server -y`
## Configuring DHCP Service
All you have to edit is `/etc/dhcp/dhcpd.conf`. Don't forget to make a backup of it first using `cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak`
<img width="1282" height="872" alt="image" src="https://github.com/user-attachments/assets/536da247-d81d-46fc-b5c0-6cb48963cdb0" />

* This is what my config file looked like. Note that the lease time options are in seconds, not minutes.

Once you're done, start the service with `sudo systemctl enable --now dhcpd`

## Firewall
Can't believe I almost forgot about this. You have to allow DHCP traffic in the DHCP sevrer's firewall configuration using `firewall-cmd --add-service=dhcp --permanent` then reloading your firewall using `firewall-cmd --reload`

# Workstation
I think if I did this in the right order, I should be able to just connect my PC to the LAN and add it to the domain. Should test this first.

NVM I guess I can't since I can't access my BlankState snapshot since I did another snapshot. If it doesn't work, I'm sure I'll have plenty of time to troubleshoot.

# ADDS
Oh yeah this is a thing. Just create OUs for users, computers, and groups (Within a new "SYS-255" OU) and put the things in the right OUs, like the workstation into the computers folder.