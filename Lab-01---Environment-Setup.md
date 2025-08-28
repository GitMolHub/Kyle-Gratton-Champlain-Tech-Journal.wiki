# Introduction
In this lab, we created a [[Proxmox]] network with a [[pfSense]] firewall and a Windows 10 workstation. These were created as [[Proxmox]] VMs and we followed [this network architecture diagram](https://github.com/user-attachments/assets/6fa13664-3410-4b1b-bd24-9ee3b3b751e7).

# Accessing Proxmox and configuring virtual network devices
For me to access Proxmox, I can either use [viewportal](https://viewportal.champlain.edu) for remote connections or I can just connect to Proxmox if I'm on a local network using the URL they provided for me.

Once I'm there, I had to make sure my devices were connected to the right network (firewall connected to WAN, endpoints on LAN).

## Firewall VM configuration

Note that my VM needs two connections so network traffic can pass through it between the LAN and the WAN. Later in setup, I manually set my Windows workstation's IP configuration to have the firewall as the default gateway.

### Configuring Firewall Connections

<img width="929" height="529" alt="image" src="https://github.com/user-attachments/assets/87a8633e-8bdf-4eca-95c8-859d77261026" />

* First connection goes out to the WAN.
<img width="933" height="527" alt="image" src="https://github.com/user-attachments/assets/676e8ab8-b5fe-476b-9a6a-b8b42cbc6d5e" />

* Second connection goes to the LAN.

> [!NOTE]
> While you're connecting your interfaces to the right networks, it's important to note the MAC addresses of them for the upcoming step, where you'll have to assign each interface to either the LAN or WAN.

<img width="722" height="473" alt="image" src="https://github.com/user-attachments/assets/6d0e70d0-90c0-41da-bf1e-00cdc9a2a913" />

* When you first start your firewall, you won't have your interfaces set as either the WAN or LAN connection; You have to set those up yourself.

<img width="722" height="473" alt="image" src="https://github.com/user-attachments/assets/04c562ef-42cf-4293-8285-b6b64a1e0351" />

* Once you set those up in option 1 of the configuration menu, you'll see that each interface is assigned to the right network.

Next, you need to set each interface up with the correct IP address.

>[!NOTE
>