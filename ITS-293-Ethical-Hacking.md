# Introduction
For this assignment, I was tasked with finding exploits on my VMs to mess with. These VMs include a Windows Server 2025 VM, a Windows 10 VM, and a Rocky Linux VM. For now, I'll look into ways I can access the local machine with admin privileges.

# Windows
Thinking back to how I've broken into my own Windows PC after getting locked out during a Safe Mode session, I want to replicate that same action on my Windows VMs. The way I remember doing this was by replacing Ease of Access with CMD, which allowed me to add a new local Administrator account without needing any credentials.

## Gathering Information
* I went into my Windows Workstation VM's recovery environment and opened CMD, where I remember doing the exploit. To compare what I have access to here and when I'm signed in as my Local Administrator account

<img width="994" height="518" alt="image" src="https://github.com/user-attachments/assets/a0130a4e-1254-48f9-b7de-b4564580a983" />

* Screenshot of "hostname" output on recovery environment.

<img width="351" height="301" alt="image" src="https://github.com/user-attachments/assets/4acef5f1-d2d6-4d85-a1b8-f4ad1fea14d1" />

* Screenshot of me going into DiskPart on my recovery environment. I found that the recovery environment doesn't show any disks or volumes, which means that the C drive is inaccessible to me. This means I cannot access the System32 folder where the Ease of Access and CMD executables are in order to switch them around, making it impossible to add another local administrator account.

<img width="647" height="487" alt="image" src="https://github.com/user-attachments/assets/c134a840-c3bc-42e9-9303-718b94d507eb" />

* Screenshot of DiskPart on my Windows Server VM. This is HUGE for me, because I have my disk and volumes visible on my server, meaning I can try to add another local administrator account to my Server VM and potentially remove the first local admin account.

## Exploiting on Server VM
> [!NOTE]
> Worth noting that this exploit will only work is you have physical access to the machine, which may include you needing to bring your own keyboard, mouse, and/or monitor.

<img width="434" height="210" alt="image" src="https://github.com/user-attachments/assets/3dc16421-a222-4a34-a986-46415f176d45" />

* Double checking to see if I can actually see the contents of my C: drive by checking out the Users folder. Seeing the Administrator folder tells me that I'm ready to begin my exploit.

<img width="370" height="128" alt="image" src="https://github.com/user-attachments/assets/88eb9607-5f9c-46f9-913c-cf9cc7801a7b" />

* Making a copy of Utilman.exe just in case I lose the original during exploit. I'm doing this in an attempt to hide my tracks after completing the exploit.

<img width="455" height="85" alt="image" src="https://github.com/user-attachments/assets/8ba91280-eb61-462a-a142-f534e61ba7f1" />

* Renaming CMD and Utilman.exe to swap Utilman with CMD. Once I do this, I reboot the Server VM so I can get to the lock screen.

<img width="1280" height="801" alt="image" src="https://github.com/user-attachments/assets/83ae59ff-d143-469a-90a3-7f958ab66abe" />

* After getting to the lock screen, trying to access the accessibility menu opens CMD, which was the beginning of the exploit I wanted to use.

<img width="638" height="184" alt="image" src="https://github.com/user-attachments/assets/f058ed84-b186-4d34-b26b-899cacba5465" />

* Output of "net user", which lists the users that have accessed this machine. Knowing that this command works, I can add my new local admin account.

<img width="958" height="128" alt="image" src="https://github.com/user-attachments/assets/12a47bcd-9059-43da-9b43-a434d8bd767e" />

* This is funny, when I was adding the new user, the only error I got was that my password "badpassord123" doesn't meet the password policy requirements.

<img width="442" height="94" alt="image" src="https://github.com/user-attachments/assets/8233adab-5667-4270-9b38-50517d18d9a8" />

* There we go. Now we just have to elevate the privileges of this new account so it can be an administrator.

<img width="534" height="90" alt="image" src="https://github.com/user-attachments/assets/018e5664-d4e1-4948-8c8e-b309eb149110" />

* And with that, we should have a new local admin account on my Server VM without needing to know the password for any of the accounts that were on this VM.

<img width="269" height="59" alt="image" src="https://github.com/user-attachments/assets/0a06449a-e531-400c-a841-a1bb63a60e70" />

* Output of "whoami" once I logged in. I didn't have to specify that I was logging into a local account on my machine, so I wonder if I made an admin account on my Active Directory.

<img width="749" height="505" alt="image" src="https://github.com/user-attachments/assets/93f469d6-e2ef-4504-b2e3-e22aadf6ddec" />

* Yep, that's what I did. I made a new Domain User called EVILADMIN that can access and manage the AD server. Cool.

<img width="412" height="224" alt="image" src="https://github.com/user-attachments/assets/4f2582b9-cc62-49cb-8b11-92d44f77876f" />

* Made my new account a Domain Admin, to show that I had the privileges to do so.

<img width="783" height="237" alt="image" src="https://github.com/user-attachments/assets/8010f629-2575-45d2-8456-5648ecf3247b" />

* Since I'm signed in, I can mess around with the files I screwed with in the recovery environment. Now I can clean up after myself and just chill in the Server VM with my own user account.

<img width="463" height="379" alt="image" src="https://github.com/user-attachments/assets/a8903c9a-f0ed-45fd-8bbf-1ed70a5e044e" />

* Bonus screenshot of a UAC prompt, confirming that I have admin privileges by not requiring a password.

<img width="479" height="269" alt="image" src="https://github.com/user-attachments/assets/ff61feb6-4cdf-4f85-ad47-8f9fa90fabff" />

* A cool hiccup I found while trying to clean up my attack in the System32 folder. I guess I have more privileges in the recovery environment than I do as a local administrator on the machine.

<img width="449" height="123" alt="image" src="https://github.com/user-attachments/assets/8c0a5dc5-ab7a-4ffe-a3b7-6ec6580d4755" />

* Quick cleanup in the recovery environment. I was able to delete the temp folder I made in the root of my C drive while signed in as the EVILADMIN account, so I didn't have to do it here.

<img width="1278" height="798" alt="image" src="https://github.com/user-attachments/assets/c3821199-92ac-4804-aacd-45aafd6fee55" />

* Final screenshot of my exploit. You can see that my accessibility menu is back and my EVILADMIN is still there.

<img width="459" height="225" alt="image" src="https://github.com/user-attachments/assets/9076e03f-a5e3-470b-9846-88c64197202c" />

* Another final screenshot showing that because I made a new domain admin, I can access my Windows 10 Workstation VM using the new admin account.

## Source
https://mytekrescue.com/how-to-reset-the-password-on-almost-any-windows-computer/
* This was the resource I used when I needed to regain access to my own PC when I got locked out. I did need to do a few extra steps and change some of the commands around, which included assigning a letter to my C drive volume and correctly specifying the location of utilman.exe and cmd.exe.

# Linux
This one is going to be my favorite because I actually have no legitimate access to my Rocky Linux VM since another team was still working on getting it set up for me. I'm going to use the [video](https://www.youtube.com/watch?v=IasV2gigZUc) my manager gave us and try to gain access to my Rocky Linux VM.

## Gathering Information
According to the video description, I need access to my GRUB menu. I need to see if I can do that on my VM.

<img width="1279" height="709" alt="image" src="https://github.com/user-attachments/assets/54e5b77e-ff4a-44cc-b3a5-2b24ed1698db" />

* Okay, that was too easy. All I needed to do was interrupt the automatic boot process by pressing the arrow keys so it didn't move on to booting rocky.

## Exploiting My Rocky VM
> [!NOTE]
> Once again, this exploit infers you have physical access to the machine, and can tamper with GRUB entries using a keyboard.

<img width="1280" height="709" alt="image" src="https://github.com/user-attachments/assets/27faa1fc-0067-4499-933f-5840e192ac23" />

* Screenshot of me editing the GRUB entry for my Rocky Linux VM. Making the changes to this entry (which have been highlighted) include changing "ro" to "rw" and adding "init=/bin/bash" to the entry.
    * Using "rw" mounts the root device with read-write permissions on boot.
    * Using "init=/bin/bash" starts up a bash session once the system boots.

<img width="1282" height="714" alt="image" src="https://github.com/user-attachments/assets/5bbba880-39a1-446f-81ca-fdb7a8a72de0" />

* Screenshot of the commands I used once I booted into a new bash session, with the commands highlighted in the red box.
    * "mount -n -o remount,rw /" remounted the root partition so I can continue with the rest of the commands.
    * "ls home" checked the /home directory for any users on the system. This is where I found the "champuser" account.
    * "passwd champuser" is how I changed the password for "champuser" to something I can remember.
    * "sync" syncs cache data to permanent system memory to save the new password we made for "champuser".
    * "reboot -f" reboots the system.

<img width="1281" height="345" alt="image" src="https://github.com/user-attachments/assets/3c6bb694-97d9-4a91-996a-e821a843763f" />

* As shown above, I'm not able to reboot because my Rocky VM wasn't booted with systemd as my init system, making it impossible to reboot. Maybe there's a way to make systemd as my init system while still being able to boot into a bash session.

https://forums.rockylinux.org/t/how-to-recover-root-password/3433/2
* I found this resource that told me that there was an extra step for linux distros that use SELinux, which includes Rocky Linux.

https://www.baeldung.com/linux/emergency-recovery-init-bin-bash#resetting-the-root-password
* Also found this recourse that told me how to reboot my system when the reboot command doesn't work.

With these new resources in mind, here's the steps I did to reset the passwords of both root and champuser:

* Go into GRUB and edit the first entry to boot the root device as read-write and add the init=/bin/bash bit at the end of the linux line (like we did before.
* Use "remount -n -o remont,rw /" to remount the root partition.
* Run "passwd" to reset the password for both root and champuser.
* Run "touch /.autorelabel" so that when I reboot the system, SELinux will relabel all of the files on the Rocky VM with the correct SELinux contexts.
* Run "sync" to sync cache data to permanent system memory to save the new passwords and the .autorelabel files.
* Run "echo b > /proc/sysrq-trigger" to reboot the VM.

<img width="536" height="156" alt="image" src="https://github.com/user-attachments/assets/585bcdf2-5d87-43dc-b578-cf006d183194" />

* Screenshot of me finally getting into my Rocky VM after resetting the password.

<img width="535" height="159" alt="image" src="https://github.com/user-attachments/assets/30494140-2d1d-43d0-b483-a1295e043275" />

* Screenshot of me getting into my champuser user on my Rocky VM after resetting the password.

## Sources
https://www.youtube.com/watch?v=IasV2gigZUc
* Here's the video we were given by my manager.

https://wiki.archlinux.org/title/Kernel_parameters#Parameter_list
* Here's where I was able to research the GRUB parameters I changed in the GRUB menu.

https://phoenixnap.com/kb/linux-sync
* Here's where I learned what the "sync" command does.

https://unix.stackexchange.com/a/509801
* Here's where I learned what the .autorelabel file does.