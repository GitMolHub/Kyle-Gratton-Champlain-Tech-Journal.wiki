# Introduction
In this lab, we used [[Wireshark]] to capture ICMP ping traffic to observe broadcast domains.

# Findings
* I noticed that when I'm pinging an IP address outside my LAN, such as Google's DNS server, the source MAC address from the ping reply matches the one that my default gateway has. I confirmed this by capturing a ping to my default gateway and looking at the reply.

<img width="752" height="582" alt="image" src="https://github.com/user-attachments/assets/ddd051fc-1d06-4964-9c4f-b41a5acd3310" />

* Ping to default gateway.

<img width="752" height="582" alt="image" src="https://github.com/user-attachments/assets/235187a1-869c-4d3b-86aa-b371ea4968b3" />

* Ping to Google DNS

The reason this happens is that Google isn't a part of my LAN. When traffic needs to leave the network, it goes through the default gateway. When the reply comes back. My default gateway looks at the MAC address it needs to go to and sends it to the device, which is what Wireshark sees.