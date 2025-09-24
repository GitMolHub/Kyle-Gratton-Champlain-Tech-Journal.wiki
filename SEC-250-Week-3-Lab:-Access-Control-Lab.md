# Introduction
In this lab, we will be setting up a webserver (I think?) and manage access controls to prevent unauthorized access to the webpage file.

# Network Access Control
<img width="1263" height="841" alt="image" src="https://github.com/user-attachments/assets/036db844-8138-446b-8083-eec0be4f0b6c" />

So far I can access my own HTML file by connecting to localhost.

<img width="1508" height="953" alt="image" src="https://github.com/user-attachments/assets/259b5967-4722-4647-a8b1-dba90eaaf75d" />

And it looks like I can also access my web server from "another machine", which in my case is my host machine since my VM is connected to my host's own network and can access the internet through NAT.

My next task is to restrict access to my web server using Windows Firewall by blocking HTTP and ICMP traffic from coming in.

<img width="1049" height="742" alt="image" src="https://github.com/user-attachments/assets/22f091fb-7b8c-4c42-8808-ce4f43c122c1" />

First I needed to disable incoming HTTP traffic by disabling the preset firewall rule.

<img width="615" height="144" alt="image" src="https://github.com/user-attachments/assets/f7e33267-1992-4b5e-9925-75aa6d5a3c80" />

Then I added a new rule that I think will block ICMP traffic to the VM. If this works, I should not have access to the VM's web application and I will not be able to ping it from the command line.

<img width="1722" height="926" alt="image" src="https://github.com/user-attachments/assets/7c7891bf-28df-487b-bdaa-f0edbae8a888" />

Looks like the changes to my firewall settings work, now I'm gonna re-enable the HTTP rule so the web server traffic works.

<img width="1124" height="589" alt="image" src="https://github.com/user-attachments/assets/ed7894e7-4fae-4e86-9b49-443d42e6abb0" />

For the next part of this lab, I have to make a folder in my C: drive called "CyberTestMonkey" and set permissions to it for my neighbors.

<img width="366" height="481" alt="image" src="https://github.com/user-attachments/assets/412dcca5-5a4b-4e8e-85fe-724aecfd2f9b" />

Jack B has read and write access to the folder...

<img width="359" height="450" alt="image" src="https://github.com/user-attachments/assets/064d7f59-bd93-4ad2-8a4b-9306fd189c35" />

... and Joseph D only has read access to the folder. I had to explicitly deny write permissions, otherwise Windows _implies_ that he has write permissions.

>[!NOTE]
>At this point, only Jack and I were able to finish this lab on our own time, so I'll just sign in as Joseph to show that he can't change the file.

<img width="1274" height="958" alt="image" src="https://github.com/user-attachments/assets/772b2012-8976-4a7d-9779-d2c7f7216920" />

* This shows that Jack Bemis was able to change the file while signed in with MS-RDP.

<img width="1280" height="1392" alt="image" src="https://github.com/user-attachments/assets/63b84570-b65c-495c-aed8-b61c4ebd4c65" />

* However, when signed in under Joseph's account, you can see that he can't make changes to the file because he doesn't have the permissions to do so.