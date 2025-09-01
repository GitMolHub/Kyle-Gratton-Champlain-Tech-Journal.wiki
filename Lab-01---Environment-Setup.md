# Introduction
In this lab, we created a [[Proxmox]] network with a [[pfSense]] firewall and a Windows 10 workstation. These were created as [[Proxmox]] VMs and we followed [this network architecture diagram](https://github.com/user-attachments/assets/6fa13664-3410-4b1b-bd24-9ee3b3b751e7) as a guide to set up the proper IP addressing. For the sake of me not wanting to type VM whenever I'm mentioning the devices I used on this entry, I will be referring to them as just the "firewall" and the "workstation" as such.

One problem I ran into was while my Windows workstation was able to supposedly connect to my firewall (which I set as my default gateway) through the ping command, trying to connect to it through using its web interface led to me finding out I wasn't connecting to my firewall at all. After doing everything I could with the workstation and the firewall, I went outside the VM windows and found that I didn't route my workstation through my personal LAN, meaning a couple of things:

* Someone else who was setting up their lab forgot to do the same for their own firewalls, and I was connected to those firewalls instead.

and...

* I went through the normal setup whoever's firewall that was on the WAN and potentially locked them out of it before I went and reset the web configuration after realizing what I did. (whoops!)

After fixing my issue by rerouting my workstation through my own LAN, I was able to connect to my _own_ firewall - yes I double and triple checked - through my browser, I was able to finish my lab.

I guess one thing I remembered through this lab is that most (if not, all)devices on the network need to have knowledge as to where the "gateway" on the network is in order for network traffic it generates to be sent out to where it thinks the "WAN" is. For example, the workstation I was using needed the default gateway set when I was statically assigning an IP address for it. The firewall also needed an "Upstream Gateway Address" to route internal network traffic to outside the network.

While I was running different commands to verify my workstation's connection to the internet, I played around with "&&" and the "echo" command to create a one-liner to keep the output clean. After looking at [this stack overflow thread](https://stackoverflow.com/questions/20691060/echo-a-blank-empty-line-to-the-console-from-a-windows-batch-file), I found out that "echo." lets you create a blank line in your command output. So in my lab, you'll see that I use this command to grab information such as my username, hostname, ping results for pinging "google.com", and my full IP configuration from one input.

`echo. && whoami && echo. && hostname && echo. && ping -n 1 google.com && echo. && ipconfig /all`

<img width="530" height="880" alt="Screenshot 2025-08-25 200150" src="https://github.com/user-attachments/assets/4f7e5a76-0136-4330-9c80-64c0efa7b1b5" />

* I did notice afterwards that the output shows me my workstation's hostname 3 different times (from the "whoami" command, the "hostname" command, and the "ipconfig /all" command). I could reduce this by either removing the "hostname" command or opting for just "ipconfig" so it doesn't include extra information like the hostname.

Since this course is supposed to cover scripting, maybe it'll be good to know when you want to run multiple commands without making a Batch script.