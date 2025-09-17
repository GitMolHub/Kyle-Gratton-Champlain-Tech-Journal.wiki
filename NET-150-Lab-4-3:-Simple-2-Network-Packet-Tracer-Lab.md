# Introduction
I feel like this lab is very similar to [[NET-150 Lab 4-2: Simple Routing Lab]], since we're doing the same thing with simulation mode and looking at a packet as it travels. The real new thing we did here was configure a router.

# Simulation Mode
You can refer to [here](https://github.com/GitMolHub/Kyle-Gratton-Champlain-Tech-Journal/wiki/NET-150-Lab-4-2%3A-Simple-Routing-Lab#simulation-mode) for how to get into simulation mode and apply display filters. In this lab, we used it to look at different parts of an HTTP packet as it made its way from a laptop to a server.

<img width="562" height="617" alt="image" src="https://github.com/user-attachments/assets/5c72c098-7446-43b5-aee8-91f9d2724b82" />

Here, you can see the source and destination MAC and IP addresses on the packet, as well as the protocol for HTTP (port 80). This information may change depending on where along the path you look at the packet.

# Saving a Configuration on a Router.
From what I can remember, you save a configuration on a Cisco router through the CLI using `copy running start` or something like that.

<img width="702" height="712" alt="image" src="https://github.com/user-attachments/assets/e77dbceb-733c-4fdc-abe3-1af2b654d2ba" />

But as I'm reminded by looking at the "Equivalent IOS Commands" text box in the router config menu, you can see that the command is actually `copy running-config startup-config`. That's a pretty neat feature [[Cisco Packet Tracer]] has that I wish I had access to when I was doing router commands in tech classes. That text box shows you the CLI equivalent to what you're doing in the configuration window, which is helpful for seeing what commands you would have to put in to actually make changes on a router if you didn't have a web interface or this configuration window.