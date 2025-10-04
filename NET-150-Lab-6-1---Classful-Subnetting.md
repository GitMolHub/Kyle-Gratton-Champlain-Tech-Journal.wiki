# Introduction
In this lab, we made a 3 part network in [[Cisco Packet Tracer]], which used RIP to communicate with each other.

# Finished Result

<img width="1242" height="655" alt="image" src="https://github.com/user-attachments/assets/78cb7ca0-3f5c-48c1-8f03-b9eaaf0882c0" />

* Here's what my lab looked like once it was done. You can see that the routers in the network are connected using serial cables, which look like red lightning bolts.

# Reflection
One problem I ran into was when I wasn't able to ping between networks, even though I had the IP addressing done correctly. Turned out that when I was setting up the serial ports, I forgot to set the clock speed on the serial port on one of the routers so that it matched the other serial ports on the routers.

<img width="698" height="707" alt="image" src="https://github.com/user-attachments/assets/7c4be4d3-63fe-454d-8afb-22e02314d6db" />

* By default, it's set to 2000000, but in the demo I watched, they had us change it to 64000.

# RIP
In this lab, we used Routing Information Protocol (RIP) to allow our routers to communicate with each other. RIP is a distance-vector routing protocol that uses the hop count as a routing metric.

<img width="1446" height="973" alt="image" src="https://github.com/user-attachments/assets/12019c9a-2dc5-4aae-aef8-e478daae3c56" />

* Here you can see one of the routers I used, which has RIP set up to advertise in the 192.168.1.0 network. This is what lets my other two routers communicate with it, as they also have the same setup for RIP.

