# Introduction
On this page, I'll be showing how I set up a virtual environment for my SYS-255 class as part of my first assignment.

## Deliverables for this lab include:
* A screenshot showing a successful ping from router from my firewall VM to champlain.edu.
* A screenshot showing that I successfully configured my Windows workstation VM using the whoami, hostname, ping, and ipconfig commands.
* A screenshot showing the successful connection to the champlain.edu website using the Windows workstation VM.
* A screenshot showing the path my Windows workstation VM takes to connect to the champlain.edu website using the tracert command.
* A reflection on this lab on what I was unfamiliar with while completing this lab. 

# Deliverable 1: Ping from Router
<img width="721" height="175" alt="Screenshot showing successful ping to champlain.edu from the firewall VM" src="https://github.com/user-attachments/assets/1926b897-37d3-4507-9cb7-8c3e981b3196" />

# Deliverable 2: whoami, hostname, ping, and ipconfig command outputs
<img width="570" height="983" alt="Screenshot showing output for the whoami, hostname, ping, and ipconfig commands." src="https://github.com/user-attachments/assets/f21c8156-c795-48e1-9d38-850ba82141fa" />


# Deliverable 3: Navigation to champlain.edu using Windows workstation
<img width="1051" height="848" alt="Screenshot showing successful navigation to the champlain.edu website using Google Chrome on the Windows workstation." src="https://github.com/user-attachments/assets/d5186065-2d80-41e6-b508-315de6295a70" />

# Deliverable 4: Traceroute to WAN using Windows workstation
<img width="554" height="977" alt="Screenshot showing a successful tracert output, showing how traffic from my Windows workstation VM passes through the firewall VM before leaving to the WAN" src="https://github.com/user-attachments/assets/2f26b9e8-c4a1-4925-817b-f2eddcd01539" />

# Deliverable 5: Reflection
I think that while there a lot of steps I did here that I was familiar with, the process of doing this through a VM has never been easy for me. The main reason for this was because I never had to manually configure where my virtual network devices were connected to. At one point, I was stuck at trying to connect to my firewall VM through the GUI because my Windows workstation VM was connected to the WAN, rather than my own LAN. During the Lecture, where we were shown how to set this up, I was getting lost on the part where we were setting up different default gateways. But after setting up this Lab environment myself and looking at [the network architecture diagram for this week](https://github.com/user-attachments/assets/24a83ad6-a634-41f5-a337-d2099d594dd3), I remembered that every network device is basically a specialized computer, and the WAN port and address I set up on the firewall and the default gateway set on the Windows workstation were basically the same thing. The Windows workstation needed a default gateway address to route traffic to where it thought was the "WAN", and the firewall VM needed an upstream gateway address to route traffic to where it thought the "WAN" was. Lastly, I think that setting up a tech journal is completely new to me, so doing this for the first time felt overwhelming, but I eventually figured out how I was going to make one for the documentation for this assignment using [this tech journal demo](https://drive.google.com/file/d/1AoqIDNyLTzFa0f1Kh1_BiXbc9KQmVEfH/view).
