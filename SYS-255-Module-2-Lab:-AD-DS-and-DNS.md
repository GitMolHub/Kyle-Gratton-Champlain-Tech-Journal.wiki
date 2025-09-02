# Introduction

In this lab, I added an Active Directory VM to my [[Proxmox]] network, created my own AD domain and DNS server, then added my Windows workstation from the previous lab to the domain. I also created two new users under this domain, one standard user and one Domain Admin user.

One thing I immediately noticed (which was also discussed in the lecture we had for today) was that when I set up my AD domain, the local administrator on the AD VM was swapped to the Domain Admin, which gives me control over the AD instead of just the local machine.

<img width="1026" height="841" alt="image" src="https://github.com/user-attachments/assets/8390c6be-745f-4920-a3f2-d0f92a6f0e58" />

* AD VM with Domain Admin User

Another thing I noticed is that by setting up the DNS server on the AD VM, my DNS address on that VM got set to only its loopback address. I figured this is because my AD VM is now acting as the DNS server, so it can resolve its own DNS queries and forward them to the Default Gateway (which is still the firewall from last lab)

<img width="1026" height="841" alt="image" src="https://github.com/user-attachments/assets/0cfb4a1f-3dfb-4b34-a7e7-97de7f354b46" />

* This screenshot shows what I was talking about with the new DNS address.

>[!NOTE]
>[I did find out that trying to access my network adapters from the settings app throws up this error, but navigating to it from Control Panel works just fine. Maybe this has to do with being the Domain Admin instead of the local admin, but it's something worth noting.]
<img width="1026" height="841" alt="image" src="https://github.com/user-attachments/assets/71b7d663-b9e9-40b8-a588-c52b14d3ab49" />

* This is the error I ran into, I already mentioned the workaround above in the note.

Ooh, there was also something I never realized until this lab when I was creating the DNS records. You cannot resolve hostnames by IP until you create a reverse lookup zone for it. I guess I never realized this because when I was first doing this, it was either in one of those badly made CompTIA labs in TestOut or it was those Live Labs that basically held my hand throughout them. Either way its something new I learned. Plus, once you create the reverse lookup zone for the network associated to the records you want to make, you can take the records you already made and toggle the PTR record option to make them.

<img width="402" height="457" alt="image" src="https://github.com/user-attachments/assets/bead7b10-cadd-43b0-bff3-d51e26b83634" />

* This is the option I was talking about. You just uncheck it, apply the changes, re-check the option, then apply again.