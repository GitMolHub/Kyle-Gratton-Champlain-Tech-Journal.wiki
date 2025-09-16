# Introduction
This assignment covered user, group, and permission management using the Linux CLI. To practice this, I used my DHCP server running Rocky Linux.

>[!NOTE]
>The following commands are what I found worked on the VM I used but the utilities provided can vary by distro. In this case, look into your distro's documentation. The man pages I hyperlinked are from the Arch Linux Wiki.

# Users
You can add users to a Linux instance by using the [useradd](https://man.archlinux.org/man/useradd.8) command, and delete users using the [userdel](https://man.archlinux.org/man/userdel.8) command. I hyperlinked the man pages for usage on the commands.

# Groups
Just like users, you can create and delete groups using [groupadd](https://man.archlinux.org/man/groupadd.8) and [groupdel](https://man.archlinux.org/man/groupdel.8), respectively.

To remove a user from a group, one of the commands I found is gpasswd.
* `gpasswd --delete <USER> <GROUP>`


>[!NOTE]
>You can create a new user and immediately add them to an existing group using the -G flag in the useradd command.
>For example, to add a new user named "alex" and make them a sudoer, you can use `useradd -G Wheel alex` to accomplish this.

# Permissions
Linux permissions for files and directories are displayed with 10 characters when you use the -l or -d flag in the ls command, at least that's how I've seen them so far.

They are separated in groups:
* File Type (1 character)
    * This specifies what type of file you're looking at. For example, the letter "d" will specify a directory.
* Owner Permissions (3 characters)
    * Shows the permissions for the owner of the document.
* Group Permissions (3 characters)
    * Shows the permissions for the group it belongs to.
* Other Permissions (3 characters)
    * Shows permissions for the rest of the users (people who do not own the file or belong in the specified group)

There are three permission types:
* **R**ead - Allows user to read file contents.
* **W**rite - Allows user to write or modify contents of file.
* e**X**ecute - Execute file or view contents of directory.

Permissions are written as either letters (r, w, x) or as binary references.
* R=4
* W=2
* X=1

Using chmod, you can edit permissions of a file in two ways.
* `chmod <Permission Group><+/-><permission> <file>` lets you edit one permission group for a file or directory. For example, `chmod o-010 test.txt` changes the permissions of the "Other" permission group (o) to remove the permission to modify test.txt.
* `chmod <+/-><Owner Permission Total><Group Permission Total><Other Permission Total> <File>` lets you change the permissions for all permission groups on a file. For example, `chmod +777 test.txt` Gives all permission groups full access to test.txt.
    * Knowing the binary references of each permission type, adding the values together determines the permissions of a file.