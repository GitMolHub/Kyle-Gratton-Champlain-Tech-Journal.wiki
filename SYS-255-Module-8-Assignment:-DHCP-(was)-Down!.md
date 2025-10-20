# Introduction
In this assignment, we installed a DHCP service on our Server Core VM and allowed remote management via our AD VM.

# Setup
In my AD VM:
* I went to Server Manager > Manage > Add Roles and Features.
* I specified that I wanted to do a role-based and feature-based installation for FS02 (my Server Core VM).
* I checked the "DHCP Server" role, then proceeded to installation.
* I then launched the post-install wizard to complete the initial configuration.
    * This is where I specified that I wanted to authorize the DHCP Server using my ADM credentials.
Now that that's done, I wanted to enable remote management of this DHCP service from my AD VM.
* I went back to Server Manager > Manage > Add Roles and Features.
* I specified that I wanted to do a role-based and feature-based installation for my AD VM.
* I skipped the role selection, and in features, I went to "Remote Administration Tools" > "Role Administration Tools"
* I checked "DHCP Server Tools" and proceeded to installation.

# Configuration
From Server Manager, I had a new option in my Tools menu called "DHCP". From there, I can start working on my new DHCP server.
* Tools > DHCP
* In the DHCP window: Actions > Add server
    * Select the new DHCP Server you authorized.
* I expanded my DHCP server, right-clicked on IPv4, then selected "New Scope" and gave it the following options:

| Option | Value |
| -- | -- |
| Name | Kyle Network |
| Start IP Address | 10.0.5.150 |
| End IP Address | 10.0.5.254 |
| Length | 24 |
| Lease Duration | 1 Hour |
| Router | 10.0.5.2 |
| DNS Server | 10.0.5.6 |
| DNS Domain Name | kyle.local |