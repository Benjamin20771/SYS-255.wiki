## Summary
In this lab, I integrated a Rocky Linux system (dhcp01) into my existing Windows-based enterprise network. This introduced me to heterogeneous network environments where Windows and Linux systems coexist and work together. The lab covered Linux networking, user management, DNS integration, and remote administration via SSH.
What I Built

Rocky Linux Server (dhcp01): Linux system integrated into my 10.0.5.0/24 network
Cross-Platform DNS Integration: Added Linux host records to Windows DNS server (ad01)
SSH Remote Management: Configured secure shell access from Windows systems
Linux User Administration: Created privileged users with sudo access

Key Learning Experiences
Linux Networking Configuration
Configuring networking on Rocky Linux was different from Windows:

nmtui Interface: Text-based network configuration tool that's more user-friendly than command-line editing
Static IP Configuration: Set 10.0.5.3/24 with gateway 10.0.5.2 and DNS 10.0.5.5
Search Domain: Configured [myname].local to enable short hostname resolution
Hostname Setting: Used hostnamectl instead of GUI-based methods

User Management and Privileges
Linux user administration introduced new concepts:

wheel Group: Linux equivalent of Windows Administrators group
sudo vs su: Different privilege escalation methods
User Creation: adduser command vs Windows GUI user management
Group Management: Adding users to groups with usermod -aG

DNS Cross-Platform Integration
Integrating Linux hosts into Windows DNS required:

A Records: Forward lookup for dhcp01.[myname].local → 10.0.5.3
PTR Records: Reverse lookup for 10.0.5.3 → dhcp01.[myname].local
Testing Resolution: Verified both forward and reverse DNS from Windows clients

SSH Remote Management
SSH provided secure remote access capabilities:

Built-in Windows SSH Client: No need for third-party tools like PuTTY
Key-based vs Password Authentication: Used password auth for lab environment
Remote Command Execution: Ability to manage Linux systems from Windows workstations

Major Troubleshooting Challenges
Initial Login Issues
Problem: Couldn't log in as root initially
Solution: Used default champuser account and worked through privilege escalation
Sudo Access Problems
Problem: Created user "ben" wasn't in sudoers file despite being added to wheel group
Troubleshooting Steps:

Checked group membership with groups ben
Verified wheel group had sudo privileges
Used visudo to add user directly to sudoers file
Added line: ben ALL=(ALL) ALL

Root Cause: Wheel group configuration may not have been properly set up on this Rocky Linux image
Network Connectivity
Problem: Initial network configuration didn't persist
Solution: Used nmtui to properly configure network settings and activate connection
Useful Commands Learned
Network Configuration
bash# Text-based network configuration
nmtui

# View network configuration
ip addr show
nmcli connection show

# Set hostname
sudo hostnamectl set-hostname dhcp01-[myname]

# Test connectivity
ping google.com
ping ad01
ping fw01
User Management
bash# Add new user
sudo adduser [username]

# Set user password
sudo passwd [username]

# Add user to wheel group
sudo usermod -aG wheel [username]

# Check user groups
groups [username]
id [username]

# Switch users
su - [username]
Privilege Escalation
bash# Run single command as root
sudo [command]

# Become root interactively
sudo -i

# Check sudo permissions
sudo -l

# Edit sudoers file
sudo visudo

# Check current user
whoami
File System Navigation
bash# Show current directory
pwd

# List files (including hidden)
ls -la

# Change directories
cd ~           # Home directory
cd ..          # Parent directory
cd /home       # Absolute path

# Create directory
mkdir sys255

# View manual pages
man hier       # File system hierarchy
man [command]  # Command manual
Package Management
bash# Install software (Rocky Linux uses dnf)
sudo dnf install tree

# Update system
sudo dnf update

# Search for packages
dnf search [package]
Command History and Security
bash# View command history
history

# View first 10 commands
history | head -10

# Clear current session history
history -c

# View bash history file
cat ~/.bash_history

# Clear bash history file
> ~/.bash_history
SSH and Remote Access
bash# SSH from Windows to Linux
ssh [username]@dhcp01
ssh [username]@10.0.5.3

# Check SSH service status
sudo systemctl status sshd

# Start SSH service if needed
sudo systemctl start sshd
Security Considerations
.bash_history Security Implications
Advantages:

Audit Trail: Provides record of user activities for troubleshooting
Command Recall: Helps users remember complex command sequences
Forensic Analysis: Useful for incident response and investigation

Disadvantages:

Sensitive Data Exposure: May contain passwords, API keys, or configuration details
Privilege Escalation Info: Could reveal system weaknesses to unauthorized users
Compliance Issues: Uncontrolled logging might violate data retention policies

Mitigation Strategies:
bash# Clear history when handling sensitive data
history -c

# Prevent command from being logged (space prefix)
 sensitive-command

# Configure HISTIGNORE to exclude certain patterns
export HISTIGNORE="*password*:*secret*"
Cross-Platform Security

Different Authentication Models: Windows domain auth vs Linux local/LDAP
Network Trust Relationships: Linux systems trusting Windows DNS
SSH Key Management: Consider key-based auth for production environments

DNS Integration Details
Windows DNS Configuration (ad01)
powershell# Add A record
Add-DnsServerResourceRecordA -ZoneName "[myname].local" -Name "dhcp01" -IPv4Address "10.0.5.3"

# Add PTR record
Add-DnsServerResourceRecordPtr -ZoneName "5.0.10.in-addr.arpa" -Name "3" -PtrDomainName "dhcp01.[myname].local"

# Verify records
Get-DnsServerResourceRecord -ZoneName "[myname].local"
Testing DNS Resolution
bash# From Linux systems
nslookup dhcp01.[myname].local
nslookup 10.0.5.3

# From Windows systems
ping dhcp01
nslookup dhcp01
Network Architecture After Lab 03
Internet
   ↕
fw01 (10.0.5.2) ← Gateway/Firewall
   ↕
┌─ ad01 (10.0.5.5) ← Windows DC/DNS
├─ wks01 (domain-joined) ← Windows Client
└─ dhcp01 (10.0.5.3) ← Rocky Linux Server

Personal Reflection
This lab highlighted the reality of modern enterprise environments where multiple operating systems must coexist. The integration challenges between Windows and Linux systems were eye-opening - simple tasks like name resolution require careful coordination between different platforms.
The troubleshooting process with sudo privileges taught me the importance of understanding different privilege models. Windows has domain vs local administrators, while Linux has root, sudo, and group-based permissions. Both achieve similar goals but through different mechanisms.
SSH as a remote management tool is incredibly powerful compared to RDP or local console access. The ability to manage Linux systems remotely from Windows workstations demonstrates how heterogeneous environments can be efficiently administered.
The security implications of command history were particularly interesting - it's a double-edged sword that provides valuable audit capabilities while potentially exposing sensitive information. This reinforces the importance of proper operational security practices in system administration.