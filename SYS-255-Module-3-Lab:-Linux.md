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