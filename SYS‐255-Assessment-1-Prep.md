# Introduction
This page is dedicated to preparation for my first hands-on assessment for SYS-255, where we'll be taking everything we learned over the past 5 weeks and attempt to make our own [[Proxmox]] network in 4 hours (yay...)

# Network Diagram
![SYS-255 Network Diagram](https://github.com/user-attachments/assets/33a3690c-8ff1-4cfd-9643-f71216a1b77a)

* This is a quick sketch of the [[Proxmox]] network we made, which will be very similar to what we'll be making during the assessment. You can see that the firewall will act as the main gateway between the WAN and my LAN. My AD/DNS server will be the default gateway between the devices in my LAN and my firewall for my workstation and my DHCP server.

# Firewall
## Interfaces
For this, just note the MAC addresses of your interfaces in [[Proxmox]] before assigning which one is for the WAN and the LAN.

## Configuration

# Workstation

# DNS / ADDS Role

# DHCP Server (Rocky Linux)

# ADDS