# Introduction

The goal of this lab is to test network connectivity using command line tools like ping, tracert, and nslookup.

# Commands
<img width="565" height="500" alt="image" src="https://github.com/user-attachments/assets/1df250d0-0f21-4672-bd0e-48f6dc82f0a4" />

* ping sends out an ICMP packet to a server and waits for details about a response from the server.
    * For less output, you can limit the number of pings sent out using the "n" flag

<img width="1015" height="552" alt="Screenshot 2025-09-05 145003" src="https://github.com/user-attachments/assets/a8586443-5b9f-4a16-803e-8d0a0209c81d" />

* tracert does the same thing as ping, but it shows you where the packet travels as it hits different network devices (or hops).

<img width="466" height="704" alt="image" src="https://github.com/user-attachments/assets/7732a016-8d2c-4544-abad-6a7d6f61303a" />

* nslookup sends DNS queries to resolve hostnames and URLs to an IP address (or vice versa if you search using the IP address).
    * Running nslookup on its own starts the utility in interactive mode, where you can input any domain at a time until you exit by either pressing Control + C or "exit" in the prompt.