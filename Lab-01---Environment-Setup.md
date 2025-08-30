# Introduction
In this lab, we created a [[Proxmox]] network with a [[pfSense]] firewall and a Windows 10 workstation. These were created as [[Proxmox]] VMs and we followed [this network architecture diagram](https://github.com/user-attachments/assets/6fa13664-3410-4b1b-bd24-9ee3b3b751e7) as a guide to set up the proper IP addressing. For the sake of me not wanting to type VM whenever I'm mentioning the devices I used on this entry, I will be referring to them as just the "firewall" and the "workstation" as such, and ignore how they're VMs.

One problem I ran into was while my Windows workstation was able to supposedly connect to my firewall (which I set as my default gateway) through the ping command, trying to connect to it through using its web interface led to me finding out I wasn't connecting to my firewall at all. After doing everything I could with the workstation and the firewall, I went outside the VM windows and found that I didn't route my workstation through my personal LAN, meaning a couple of things:

* Someone else who was setting up their lab forgot to do the same for their own firewalls, and I was connected to those firewalls instead.

and...

* I went through the normal setup whoever's firewall was on the WAN and potentially locked them out of it before I went and reset the web configurator after realizing what I did. (whoops!)

After fixing my issue by rerouting my workstation through my own LAN, I was able to connect to my _own_ firewall - yes I double and triple checked - through my browser, I was able to finish my lab.