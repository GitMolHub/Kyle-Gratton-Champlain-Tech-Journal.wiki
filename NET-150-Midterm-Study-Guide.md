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

# Command to view IP configuration in Windows
* ... its "ipconfig", add the /all for more stuff and /? for usage info.

# OSI Model layers
## Application
* Layer 7
* Human and computer interaction
## Presentation
* Layer 6
* Compression, encryption, encoding
## Session
* Layer 5
* Session setup and teardown
## Transport
* Layer 4
* Uses port numbers to tell receiver what the data is for.
## Network
* Layer 3
* Uses IP addresses to tell receiver where it needs to go and who it's from.
## Dada Link
* Layer 2
* Uses MAC addresses to figure out where on the LAN it needs to go (next hop)
## Physical
* Physically sends data along medium.
# Role of a "router"
* It carries data outside of the LAN IDK man it's 9pm I'm tired.
# Network Hub
* Considered insecure because it forwards information to all devices on the network.
# Network Switch
* Like a hub, but it doesn't forward packets to all devices on the network, mostly P2P unless it's a broadcast message.
# Broadcast Domain
* Logical division of a network. A broadcast message will only go out to other devices within the same broadcast domain.
# Default Gateway
* Tells devices where to forward information.
# Purpose and function of ARP
* Helps network devices determine where on Layer 2 an IP address is located.
# IPv4 Addresses
* 4 **OCT**ets with **8** bits per **oct**ets
# Role of subnet mask
* This tells you which parts of an IP address are designated to the network and the host.
# Simple subnetting (using /24 as an example)
## Selecting the correct subnet mask
* /24 lets you have a total of 256 IP addresses in a network
## Identifying the Network Address (all 0's in Host ID)
* In a /24, x.x.x.0 would be the network address.
## Identifying the Broadcast Address (all 1's in the Host ID)
* Because the max # of IP addresses in a /24 network is 256, the broadcast address would be x.x.x.255.
## Identifying useable host ranges in a subnet
* Total hosts - 2 (Network + Broadcast)
    * In a /24 network, 256 - 2 = 254 usable host addresses.
# Reserved "private" IP addresses
* There's a lot to list, refer to [this Wikipedia page](https://en.wikipedia.org/wiki/Reserved_IP_addresses) to see reserved private IP addresses.
# Using ping to test connectivity
* Using the "ping" command, you can test connectivity to an IP address or a hostname using `ping <IP address or hostname>`
* You can also add a limit to how many times a ping can be sent using either -c (on Linux) or -h (on Windows).
# Parsing a Wireshark Capture to find the MAC Addresses and IP Addresses in a Packet
* It's in the details of a captured packet. Layer 2 will have the MAC addresses and Layer 3 will have the IP addresses.
# Building a simple LAN in Packet Tracer
* 1 switch, 2 PCs, and cabling. You can assign IP addresses to them, but they need to be able to ping each other.