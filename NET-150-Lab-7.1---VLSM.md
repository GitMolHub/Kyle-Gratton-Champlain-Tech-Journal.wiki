# Introduction
In this lab, I practiced VLSM and RIP to make a virtual network in [[Cisco Packet Tracer]] with 2 divisions and 5 subnets, 6 if you count the one for the two routers. I learned how to set up RIPv2 on a Cisco router using the CLI and how "increments" work when subnetting.

# Network Design
<img width="831" height="351" alt="image" src="https://github.com/user-attachments/assets/65fb9d44-f061-4cd0-ad0e-f162d9c95189" />

* This is the spreadsheet I made to figure out how I was going to divide the network. I was given an IP space of 172.16.0.0/16 that I had to split between 6 total subnets, using VLSM to size the subnets for the number of devices I needed to minimize wasted IP addresses on my network.
    * These "Increments" are just multiples of what the network address will be. For instance, the /28 network for the North American HR subnet has an increment of 16 on the last octet. This means that the network address's last octet will be a multiple of 16, which is 64 for this subnet.
        >I need to look more into this, or ask my professor about it, because that's all I could gather from the lecture and whatever I could find online.

# [[Cisco Packet Tracer]] Simulation
<img width="984" height="756" alt="image" src="https://github.com/user-attachments/assets/8b662f9e-9484-4842-9edc-a6e3ef12151f" />

* Here is what my network ended up looking like. I used two empty routers to put in just the amount of modules I needed for each division. The "PDU List Window" shows that my devices in the network are able to communicate with each other.

# Reflection
I was NOT able to get this done in one sitting, mostly because I couldn't get network traffic to pass between the routers. I spent a few hours on it one night, and the next morning I looked around online and found out what my problem is. Turns out RIP has different versions, and by default, the routers in [[Cisco Packet Tracer]] use RIPv1. This meant that while I was able to do classful subnetting in [my last lab](https://github.com/GitMolHub/Kyle-Gratton-Champlain-Tech-Journal/wiki/NET-150-Lab-6-1---Classful-Subnetting) because RIPv1 could do that, it can't do classless subnetting, which led to my devices being able to communicate within the same router, but not between routers. To fix this, I found [this resource](https://itexamanswers.net/3-2-1-8-packet-tracer-configuring-ripv2-instructions-answers.html) to switch my routers to RIPv2, which allowed classless subnetting.

I just think it's kind of silly that something so simple made me take a whole night trying to figure this out, just for me to have it fixed within 30 minutes before I had to go in for work. I also noticed that I wasn't able to switch to RIPv2 from the Router GUI window, so I might have to learn to depend on the CLI more to config my network.