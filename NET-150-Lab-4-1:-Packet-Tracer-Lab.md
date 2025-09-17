# Introduction
In this lab, I used [[Cisco Packet Tracer]] to simulate a small network consisting of 4 computers and a switch. I looked at the address table of the switch and the ARP tables of the computers. Then after connecting the computers to the switch and assigning IP addresses to them, I made sure they were all connected to the same network.

After connecting each PC to a port on the switch, I opened the switch's CLI to look at the MAC address table. Here's what it showed:

| MAC Address | Port |
| - | - |
| 0001.4278.8e9d | Fa0/10 |
| 00e0.8f1a.45d4 | Fa0/11 |
| 0060.70b7.2649 | Fa0/12 |
| 00d0.5888.5706 | Fa0/13 |

* The command I used on the switch was `show mac-address-table`

I also gave each computer the following IP addresses:

| PC | IP Address |
| - | - |
| PC0 | 10.10.10.100 |
| PC1 | 10.10.10.101 |
| PC2 | 10.10.10.102 |
| PC3 | 10.10.10.103 |

And made sure they could ping each other using the command line.

<img width="518" height="719" alt="image" src="https://github.com/user-attachments/assets/88168e57-f098-4b31-9967-d48ed524af20" />
