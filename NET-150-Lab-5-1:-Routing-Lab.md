# Introduction
In this lab, we built another network on [[Cisco Packet Tracer]] and used a sniffer to observe the traffic that went through it.

# Network Diagram
<img width="656" height="341" alt="Adding a Sniffer Lab 5-1" src="https://github.com/user-attachments/assets/ac1e390f-71e8-49d8-924f-996a683a37ff" />

* This is the network I will be using to perform this lab. You can see that I installed the sniffer in between the router and the switch so I can capture the traffic that passes through that segment of the network. You can also see that I needed to use crossover cables to add the sniffer to the network and to connect the two other computers to the router.

# Using the sniffer.
<img width="702" height="712" alt="Sniffer Lab 5-1" src="https://github.com/user-attachments/assets/4fb13f35-4ad3-4132-806e-1a1f637f0c85" />

* This is what the sniffer looks like in [[Cisco Packet Tracer]]. For this lab, I applied a filter to only show ICMP traffic. On the selected packet, you can see the same information that you'd see in simulation mode.

## Using a hub instead of a switch.
<img width="659" height="922" alt="Sniffer with Hub Lab 5-1" src="https://github.com/user-attachments/assets/aa6bd1c6-1684-43a3-b515-7a99031c358d" />

* For some reason, using a hub didn't look any different from using a switch, but that might be because the PC is sending out the same packet as it was before.

# Connecting to a Router on [[Cisco Packet Tracer]]
There are different ways to connect a device on a network to a router on [[Cisco Packet Tracer]]. One thing I noticed was that when I went to connect a device that wasn't a network device, like a PC, I had to use a crossover cable to connect it. I looked this up to figure out why this was, and I found from [this Reddit thread](https://www.reddit.com/r/ccna/comments/ar5siz/why_crossover_cable_is_used_to_connect_router_and/) that it basically boils down to what copper pairs the data communicates on in an RJ-45 cable to and from a router.