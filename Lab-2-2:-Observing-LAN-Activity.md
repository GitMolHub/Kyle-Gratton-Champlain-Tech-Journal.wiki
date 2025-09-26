# Introduction
The purpose of this lab is to observe how network traffic moves in a LAN. We used [[Wireshark]] to capture the traffic so we can record it.

# Commands
All the commands we used for this lab were just ping and ipconfig.

* ping sends out an ICMP packet to a location and waits for a response, giving you debug info such as delay, TTL, and packet size.
* ipconfig just gives you IP configuration information on Windows systems. You can achieve something similar on most Linux distros using "ip a s"

# MAC Address

* A Media Access Control (MAC) Address is a unique identifier to identify a NIC (Network Interface Card) or a network device on a network.
    * It is 6 bytes in length, is displayed in 12 hexadecimal digits, and has two parts:
        * The first 6 hexadecimal digits are used to indicate the vendor of the NIC
        * The last 6 hexadecimal digits are unique numbers assigned by the vendor.
* MAC addresses provide information that allows data to reach its destination in the LAN.
* You can find the MAC address of a Windows machine's NIC by using the /all flag on the ipconfig command.

# [[Wireshark]] Usage
Wireshark is pretty easy to use, just select an interface you want to record and click on the little blue fin on the top left (or ddouble-click the interface). Once you stop the recording by hitting the little red square on the top left, you can browse through the captured packets to look at their information.

You can then apply display filters by using the filter bar at the top of the window.

<img width="752" height="603" alt="image" src="https://github.com/user-attachments/assets/6def2703-b5f3-4844-957c-e182cbcfa4ed" />

* For example, if you wanted to only see ICMP packets that were captured (like we did in this lab), you can just type "icmp" on the filter bar and press ENTER.