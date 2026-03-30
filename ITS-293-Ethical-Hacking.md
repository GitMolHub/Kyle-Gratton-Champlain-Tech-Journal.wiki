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

## Source
https://mytekrescue.com/how-to-reset-the-password-on-almost-any-windows-computer/
* This was the resource I used when I needed to regain access to my own PC when I got locked out. I did need to do a few extra steps and change some of the commands around, which included assigning a letter to my C drive volume and correctly specifying the location of utilman.exe and cmd.exe.

