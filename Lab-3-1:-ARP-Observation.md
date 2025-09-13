# Introduction
This lab explores the ARP process and shows how one PC on a LAN discovers other devices connected to it. We used [[Wireshark]] to search for ARP packets to explore the ARP process.

# ARP
ARP, or Address Resolution Protocol, is used to discover Layer 2 (MAC) addresses on a network by sending out a broadcast message and receiving a P2P reply.

<p float="left">
  <img src="https://github.com/user-attachments/assets/870d9c35-7464-48ae-acfd-f6aad24a7522" width="500" />
  <img src="https://github.com/user-attachments/assets/47e4367f-7643-4f16-b1a3-68ce0f119df7" width="500" /> 
</p>

This is how I interpreted the ARP process. The left image shows the ARP request from my PC, which is forwarded to all devices on the network since it's a broadcast message. The right image shows the P2P reply from the other PC.

# Commands
For this lab, we only used the arp command to manage our ARP cache on our Windows workstation.
* `arp -a` shows our PC's ARP cache.
* `arp -d` dumps (or clears) the ARP cache.