# Introduction
In this lab, I took that Linux VM I configured on my last lab and set it up to work as my DHCP server on my [[Proxmox]] network. This tech journal entry is going to go more in depth about different parts of DCHP that I noticed during this lab.

# DHCP and ARP
I noticed during a network capture on Wireshark that since DHCP changes the IP address of a device on the network, it affects ARP entries for other devices.
<img width="839" height="137" alt="image" src="https://github.com/user-attachments/assets/abe1f286-bb2e-414a-ac63-d2ceef54ee5c" />
* Here, you can see the series of ARP packets that take place during the DHCP process. My workstation (with the MAC address ending in b7) does an ARP probe to see if any other devices on the network have that IP address. It then sends out an ARP Announcement after receiving that IP address to let other devices know what MAC address it is associated with. This triggers the ARP process for my DHCP server (MAC address ending with 38) and my AD server (MAC address ending with a4) so they can add the new IP address to their ARP cache.