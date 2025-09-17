# Introduction
In this assignment, I just made SSH more secure on my Rocky Linux VM. I also explored different ways to look at invalid login attempts on Linux by reading logs.

# Blocking the Root Account from SSH
Thanks to [How-To-Geeks](https://www.howtogeek.com/828538/how-and-why-to-disable-root-login-over-ssh-on-linux/), I was able to find `/etc/ssh/sshd_config`, which is used to edit SSH server properties.

<img width="971" height="728" alt="image" src="https://github.com/user-attachments/assets/47994626-4de7-4d86-97f4-eede441dfcf0" />

From there, you just have to find the "PermitRootLogin" line, uncomment it, and set it to "no". After that, restart ssh using `sudo systemctl restart ssh` to apply the new config.

<img width="908" height="657" alt="image" src="https://github.com/user-attachments/assets/1a828c78-b07b-4d35-a448-82ece6a13513" />

Here's what it'll look like for anyone trying to SSH into your Linux installation with the new SSH config. From what the logs look like, it checks to see if someone is trying to log in as root (with a UID of 0) and refuses any password used.

# What Logs to Look at for Login Attempts.
As seen above, I looked at `/var/log/btmp` and the journalctl for ssh to look for failed login attempts for the root user. The difference according to these is that journalctl in this case looked at all logs related to ssh, while btmp "maintains the record of invalid log-in attempts" [Linux Handbook](https://linuxhandbook.com/utmp-wtmp-btmp/).