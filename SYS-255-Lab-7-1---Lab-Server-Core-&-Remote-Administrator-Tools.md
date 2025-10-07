# Introduction
In this lab, we added FS02 to my [[Proxmox]] network, added a network share called "Sales", and made a group policy so that users within a group automatically have the share mapped as a network drive.

<img width="1279" height="869" alt="image" src="https://github.com/user-attachments/assets/d53b2fd4-b036-47c7-bae7-6c0a72278cce" />

* This screenshot shows that Alice has the applied "Sales-Users Auto Map Sales Share" GPO, and in File Explorer the Sales Share is visible as the S: drive. It took me about 5 hours to realize that I needed to find it in the "This PC" sidebar instead of the "Network" sidebar.

I looked into these articles to figure out how to set up a group policy to automatically map the network share for users within a group:

https://woshub.com/map-network-drives-shared-folders-gpo/

https://activedirectorypro.com/map-network-drives-with-group-policy/