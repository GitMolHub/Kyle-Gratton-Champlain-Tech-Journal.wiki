# Introduction
In this lab, we set up a WLAN using [[Cisco Packet Tracer]]. We set up a wireless access point with WPA2 security and manually configured laptops to connect to it.

# Part 1: Configuring the Wireless Router
<img width="883" height="1046" alt="image" src="https://github.com/user-attachments/assets/5863321b-e678-4068-8468-033809a7dadc" />

* This is what the lab report said we needed to configure on the setup tab of the Wireless Router's GUI. We enabled DHCP on the Router to make it easier to connect the laptops to it.

<img width="883" height="1133" alt="image" src="https://github.com/user-attachments/assets/196d6545-9a27-4965-84f5-f5a41fe06905" />

* This is what we're setting up for the Basic Wireless Settings. We turned SSID Broadcast off so that it will be harder for attackers to connect to it.

<img width="882" height="1133" alt="image" src="https://github.com/user-attachments/assets/7b07381f-fc83-462e-9464-c4f77351cf3e" />

* This is the other part of configuring our wireless settings. We set the security mode to WPA2-Personal and set a passphrase to keep unauthorized users off of the WLAN.

# Part 2: Configure a Wireless Client
Because we disabled SSID broadcast, we have to manually enter the SSID of our Wi-Fi so we can connect to it.

<img width="699" height="709" alt="image" src="https://github.com/user-attachments/assets/269f8c29-7720-4f1d-9a37-b57035c60cc6" />

* This is where we have to go on the laptops to configure them to connect to our WLAN. On the laptops, go to the "Desktop" tab and click on "PC Wireless". From there, we go to the "Profiles" tab and click on "New".

<img width="301" height="172" alt="image" src="https://github.com/user-attachments/assets/e0fa7712-345d-4fd2-956d-fd07a3db8917" />

* We named our profile "Wireless Access".

<img width="699" height="709" alt="image" src="https://github.com/user-attachments/assets/20c29796-fac4-49eb-b2fb-f0b32d4cca38" />

* Afterwards, since the SSID of our router isn't shown, we select "Advanced Setup"

<img width="700" height="713" alt="image" src="https://github.com/user-attachments/assets/ea3b5ee0-bb17-4c98-8f36-bc15dd8422f7" />

* We then set our SSID here, leaving our wireless mode to Infrastructure since we're trying to connect to our wireless access point.

<img width="699" height="708" alt="image" src="https://github.com/user-attachments/assets/7ad477c8-610a-4930-8958-ca4a5e5e9679" />

* Next, we left this page alone, keeping it set to DHCP since that's what we have the access point set to do for connected devices.

<img width="697" height="710" alt="image" src="https://github.com/user-attachments/assets/fb276e1e-018d-4d63-b818-77d517462076" />

* This is what we set for the security settings during our setup. Notice that many of the settings we're applying to here match what we did in the Wireless Router setup.

<img width="698" height="709" alt="image" src="https://github.com/user-attachments/assets/fd6e20a2-3cd1-44c0-85ad-19afe3c93cb1" />

* After that, we just had to enter our password and save the network. Clicking on "Connect to Network" connects us to our wireless access point.

<img width="698" height="708" alt="image" src="https://github.com/user-attachments/assets/5b65ddfd-e0f0-4cc5-aeef-f6c17561c2dc" />

* We had to do the same with the other two laptops that we need to connect to the WLAN.

# Part 3: Connect to Wired Router and Web Server.
This part was easier since we already did stuff similar to this in previous labs. All we're doing is configuring IP addresses and wiring stuff up. Only problem I ran into were my laptops not being able to connect to the web server since I used straight-through cables instead of cross-over.