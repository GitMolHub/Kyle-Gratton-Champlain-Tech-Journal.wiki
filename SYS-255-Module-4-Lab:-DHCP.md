# Introduction
In this lab, I took that Linux VM I configured on my last lab and set it up to work as my DHCP server on my [[Proxmox]] network. This tech journal entry is going to go more in depth about different parts of DCHP that I noticed during this lab.

# DHCP and ARP
I noticed during a network capture on Wireshark that since DHCP changes the IP address of a device on the network, it affects ARP entries for other devices.
<img width="839" height="137" alt="image" src="https://github.com/user-attachments/assets/abe1f286-bb2e-414a-ac63-d2ceef54ee5c" />
* Here, you can see the series of ARP packets that take place during the DHCP process. My workstation (with the MAC address ending in b7) does an ARP probe to see if any other devices on the network have that IP address. It then sends out an ARP Announcement after receiving that IP address to let other devices know what MAC address it is associated with. This triggers the ARP process for my DHCP server (MAC address ending with 38) and my AD server (MAC address ending with a4) so they can add the new IP address to their ARP cache.

# DHCP and DNS
Once a device receives a new IP address through DHCP, it lets the DNS server know so it can update its records so other devices on the network can resolve the hostname to the new address.
<img width="1217" height="130" alt="image" src="https://github.com/user-attachments/assets/61114672-b3a4-4850-99f1-804b5369c74d" />
* The two marked packets (in the darker color) show the DNS record update between the workstation (10.0.5.101) and the DNS server (10.0.5.5). The response packet confirms that the change went through with no errors.

# DHCP Release
DHCP release lets devices release their configuration from the DHCP server before the lease expires. This is usually done after changes to the DHCP server were made so devices can recieve the new update.
<img width="962" height="593" alt="image" src="https://github.com/user-attachments/assets/ad251e12-dda9-4acf-a5c7-b2eac6f8705b" />
* This is what the release packet looks like. The packet is sent from the client to the server so it knows about the release, making the IP address available to other devices on the network.