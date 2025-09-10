# Ben Deyot/SYS255

## Summary
In this lab, I configured the Rocky Linux system (dhcp01) to integrate into my existing network. This reminded me of network environments where Windows and Linux systems coexist and work together. The lab covered Linux networking, user management, new commands, DNS integration, and remote administration using SSH.

## What was Done

* Rocky Linux Server (dhcp01): 10.0.5.0/24 network
* DNS Integration: Added Linux to Windows DNS server (ad01)
* SSH From Workstation: ssh ben@dhcp01-ben
* Linux User Administration: sudo access

## Key Learning Experiences
### Linux Networking Configuration
Configuring networking on Rocky Linux was different from Windows:

* nmtui Interface: Network configuration tool that's better than command-line editing
* Static IP Configuration: Set 10.0.5.3/24 with gateway 10.0.5.2 and DNS 10.0.5.5
* Search Domain: Configured [myname].local to enable short hostname resolution
* Hostname Setting: Used hostnamectl instead of GUI-based methods

### User Management and Privileges

* wheel Group: Linux = Windows Administrators group
* sudo vs su: Different privilege escalation methods
* User Creation: adduser command vs Windows GUI user management
* Group Management: Adding users to groups with usermod -aG

### DNS Cross-Platform Integration

* A Records: Forward lookup for dhcp01.ben.local → 10.0.5.3
* PTR Records: Reverse lookup for 10.0.5.3 → dhcp01.ben.local
* Testing Resolution: Verified both forward and reverse DNS by seeing they were there

### SSH Remote Management

* SSH allows management of a Linux account from Windows

### Major Troubleshooting Challenges

Sudo Access Problems
* Problem: Created user "ben" wasn't in the sudoers file despite being added to the wheel group

Troubleshooting Steps:

* Double checked the group for ben
* Re-did steps to add to the wheel

* Problem: Couldn't edit network configuration on champuser

Troubleshooting Steps:

* Added champuser to root
* Was then allowed to do it.

### Useful Commands Learned
Network Configuration = nmtui

View network configuration = ip addr show

Set hostname = sudo hostnamectl set-hostname dhcp01-[myname], or just do it in the nmtui area

Add new user = sudo adduser [username]

Set user password = sudo passwd [username]

Add user to wheel group = sudo usermod -aG wheel [username]

Check user groups = groups [username]

Switch users = su - [username]

Run a single command as root = sudo [command]

Become root interactively = sudo -i

Check sudo permissions = sudo -l

Edit sudoers file = sudo visudo

Check current user = whoami

### File System Navigation
Show current directory = pwd

List files (including hidden) = ls -la

Change directories

* cd ~ = Home directory
* cd .. = Parent directory
* cd /home = Absolute path

Create directory = mkdir sys255

View manual pages

man hier = File system hierarchy
man [command] = Command manual

Package Management
Install software (Rocky Linux uses dnf) = sudo yum install tree

Update system = sudo dnf update

### View command history

View first 10 commands = history | head -10

Clear current session history = history -c

View bash history file = cat ~/.bash_history

### SSH and Remote Access
SSH from Windows to Linux = ssh [username]@dhcp01, ssh [username]@10.0.5.3

Check SSH service status = sudo systemctl status sshd

Start SSH service if needed = sudo systemctl start sshd

### Security Considerations

.bash_history Security Implications

Advantages:

* Audit Trail: Provides a record of user activities for troubleshooting
* Command Recall: Helps people remember complex command sequences
* Forensic Analysis: Useful for incident response and investigation

Disadvantages:

* Sensitive Data Exposure: May contain passwords, API keys, or configuration details
* Privilege Escalation Info: Could reveal system weaknesses to unauthorized users
* Compliance Issues: Uncontrolled logging might violate data retention policies


### Network Architecture After Lab 03
Internet

   ↕

fw01 (10.0.5.2) ← Gateway/Firewall

   ↕

┌─ ad01 (10.0.5.5) ← Windows DC/DNS

├─ wks01 (domain-joined) ← Windows Client

└─ dhcp01 (10.0.5.3) ← Rocky Linux Server

## Personal Reflection
This lab was pretty straightforward. I ran into a couple of problems, but through simple troubleshooting, I solved them pretty fast. I would say the only problem with this lab in general was just double-checking commands, as I'm not the best typer (Grammarly saves me). 

I've worked with Linux from time to time at an internship, but this was a good reminder on how it works and how easily it can be to screw something up. This wasn't a bad lab, and I should be all good to move forward
