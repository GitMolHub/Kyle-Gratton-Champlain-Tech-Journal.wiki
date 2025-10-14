# 4 common LAN Topologies
## Star
![Star Topology](https://upload.wikimedia.org/wikipedia/commons/thumb/8/84/Star_Topology.png/250px-Star_Topology.png)
* Used the most in LANs
* All nodes connect directly to central device.
* Pros:
    * Each node gets their own cable, less risk of the whole network breaking when one node is down.
    * Nodes don't have to share cables to central device.
* Cons:
    * Uses more cabling than other topologies (bus, ring)
    * Network goes down if central device goes down.
## Ring
<img width="250" height="214" alt="image" src="https://github.com/user-attachments/assets/a9e9000a-f91e-4736-9709-999b68bceb7d" />

* May be found in factories and other specialized networks
* Pros:
    * Every system gets a chance to send their packet.
        * No collisions because of this "turn taking" and is very predictable.
* Cons:
    * If one system is offline, the whole ring goes down.
    * Inefficient on "bursty" networks.
## Bus
<img width="1396" height="730" alt="image" src="https://github.com/user-attachments/assets/5ff5689e-50f7-4b6d-9725-0426790c4298" />

* Common in original Ethernet networks that used coaxial cable.
* All devices connected to the same medium (Think Wi-Fi)
* Pros:
    * Simple and used less cable.
* Cons:
    * Whole network goes down is shared medium breaks.
## Mesh
<img width="1025" height="635" alt="image" src="https://github.com/user-attachments/assets/e0b85700-cd74-4050-a72a-ee6e09a9ef8d" />

* Network Devices are interconnected.
* Pros:
    * Highly redundant paths
    * Fault tolerant
        * Network stays up if a link fails.
* Cons:
    * Complicated and expensive cabling.
    * Doesn't scale well.
<img width="293" height="323" alt="{E5E44BCC-64B0-44E6-87AC-47EBCE41F706}" src="https://github.com/user-attachments/assets/bd3e9194-ed10-4d8a-a141-f1f51b0539a7" />

# Physical Address (aka MAC Address)
# Command to view IP configuration in Windows
# OSI Model layers
# Role of a "router"
# Network Hub
# Network Switch
# Broadcast Domain
# Default Gateway
# Purpose and function of ARP
# IPv4 Addresses
# Role of subnet mask
# Simple subnetting
## Selecting the correct subnet mask
## Identifying the Network Address (all 0's in Host ID)
## Identifying the Broadcast Address (all 1's in the Host ID)
## Identifying useable host ranges in a subnet
# Reserved "private" IP addresses
# Using ping to test connectivity
# Parsing a Wireshark Capture to find the MAC Addresses and IP Addresses in a Packet
# Building a simple LAN in Packet Tracer