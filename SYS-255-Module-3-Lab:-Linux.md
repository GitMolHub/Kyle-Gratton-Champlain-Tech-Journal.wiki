# Introduction

In this lab, I configured a Rocky Linux VM to prepare it to make it my DHCP server.

>[!NOTE]
>According to my professor for this course, at this point we need to remember what needs do be done for our network endpoints, which includes changing default passwords, making a new admin account for the machine, and networking configuration. I'll try to remember to make a journal entry on doing this, but no promises.

# Linux commands

During this lab, there were a few new commands that I couldn't remember off the top of my head, so I'll list them here.

* useradd
    * I remembered this one when I first installed Arch on a laptop, but I never remembered the exact syntax. It adds a user to your linux install and lets you configure some options regarding the new user.
    * For this lab, I ran this "useradd" command: 
        * `useradd -g wheel kyle`
            * This automatically adds the new user "kyle" to the group "wheel" giving it the permissions to run commands as root (using sudo). According to [catb.org](http://www.catb.org/jargon/html/W/wheel.html), the term "wheel" came from the slang "big wheel", which describes a powerful person.

* groups
    * This command shows you what groups your user is listed in. You can use `groups [username]` to find out what groups a specific user is in.

* man
    * I was already familiar with this command, since I use it to get more reliable and relevant information on a command, since it's stored offline on your Linux install. It's a more in-depth version of the --help/-h flag on commands, and sometimes the man page will show example usages of the command you're looking into, which is super useful IMO.

# NetworkManager
NetworkManager is the networking configuration utility I used in this VM to manage its IP configuration. You can access it from the CLI by typing `nmtui` and pressing ENTER

<img width="1282" height="873" alt="image" src="https://github.com/user-attachments/assets/694d0221-54b4-46be-adbf-8cff4e3503b7" />

From this screen, you can either edit network connections, activate them, set your system's hostname, or manage wireless radios on your system. To set up my VM's IP address, I selected "edit a connection".

<img width="1282" height="873" alt="image" src="https://github.com/user-attachments/assets/7886b119-0928-4d60-884f-e27fee217126" />

From there, I selected ens18, which is my Ethernet adapter...

<img width="1282" height="873" alt="image" src="https://github.com/user-attachments/assets/60340101-1d3c-40bb-9e4b-38992f13b5da" />

... and used these settings. The gateway address is my firewall VM that's being used as my network's gateway, and my DNS server is the Active Directory server that's also being used for DNS. When you're setting the IP address manually, you have to use CIDR notation to specify the network's subnet mask, which in my case was /24 for a class C network (255.255.255.0). I haven't confirmed this for myself, but I'm pretty sure that from [this askubuntu forum](https://askubuntu.com/a/584059), the search domain (kyle.local) is what's appended when I only use a device's hostname, making it easier to find devices within my domain or network.