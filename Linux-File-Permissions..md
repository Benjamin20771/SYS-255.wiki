# Ben Deyot/SYS255

## Summary
In this lab, I learned Linux file permissions by creating users (Alice, Bob, Charlie) and groups (Marketing, Management) with specific access controls. I practiced setting up directories with proper permissions so that only certain users could read or modify files. 

## What was Done
* User Creation: Created three users (Alice, Bob, Charlie) with individual passwords
* Group Management: Created marketing and management groups and assigned users appropriately
* Directory Setup: Created `/marketing` and `/management` directories with proper ownership
* File Access Control: Set up specific permissions for `newproducts.txt` and `bobreview.txt`
* Permission Testing: Verified that access controls work as intended using `ls -l` commands

## Key Learning Experiences

### Linux User and Group Management
Creating users and managing groups was straightforward, but important for understanding Linux security:

* User Creation: Used `adduser` command, which creates home directories automatically
* Password Management: Used `passwd` command to set secure passwords for each user
* Group Assignment: Used `usermod -aG` to add users to groups without removing them from existing groups
* Verification: Used `groups` command to confirm users were added to the correct groups

### Understanding Linux File Permissions
Learning the rwx permission system was crucial for controlling file access:

* Permission Structure: Three sets of rwx (read, write, execute) for owner, group, and others
* Numeric Values: r=4, w=2, x=1, which can be combined (like 640 = rw-r-----)
* Directory vs File: Directories need execute permission for users to enter them
* Ownership: Files have both user and group ownership that can be set independently

### File Access Control Implementation
Setting up the specific access requirements taught me practical permission management:

* Marketing File Access: Alice owns `newproducts.txt`; the marketing group can read it
* Management File Access: Alice owns `bobreview.txt`; only the management group can access it
* Directory Permissions: Set directories to 750 so groups can access, but others cannot
* File Permissions: Used 640 for files so owners can modify, groups can read only

### Command Line Security Tools
Learning the essential commands for managing Linux security:

* chmod: Changes file permissions using numeric or symbolic notation
* chown: Changes file ownership (user and group)
* chgrp: Changes group ownership only
* ls -l: Views detailed file permissions and ownership information

## Major Troubleshooting Challenges

### Directory Access Issues
Problem: Users couldn't access files even with proper file permissions

Troubleshooting Steps:
- Realized directories need execute (x) permission for users to enter them
- Set directory permissions to 750 (rwxr-x---) to allow group access
- Learned that file permissions don't matter if you can't reach the directory

### Group Membership Confusion
Problem: Initially confused about which users should be in which groups

Troubleshooting Steps:
- Re-read assignment requirements carefully
- Used `groups username` command to verify current group memberships
- Corrected group assignments using the `usermod -aG` command

## Useful Commands Learned

### User and Group Management
```bash
sudo adduser [username]          # Create new user with home directory
sudo passwd [username]           # Set password for user
sudo groupadd [groupname]        # Create new group
sudo usermod -aG [group] [user]  # Add user to group
groups [username]                # Check user's group memberships
```

### File and Directory Operations
```bash
sudo mkdir [directory]           # Create directory
sudo touch [filename]            # Create an empty file
```

### Permission Management
```bash
sudo chmod [permissions] [file]  # Change file permissions
sudo chown [user]:[group] [file] # Change file ownership
sudo chgrp [group] [file]        # Change group ownership only
```

### Viewing Permissions
```bash
ls -l [file/directory]           # List file details and permissions
ls -ld [directory]               # List directory details (not contents)
```

## File System Navigation
* Permission Files: Located throughout the filesystem, managed with chmod/chown
* User Information: Stored in `/etc/passwd` and `/etc/group`
* Directory Structure: Followed standard Linux hierarchy with `/marketing` and `/management` top-level directories

## View Command History
```bash
history | grep chmod             # Find permission-related commands
history | grep chown             # Find ownership-related commands
```

## Security Considerations

### Linux Permission Security Implications
Advantages:
* Granular Control: Can set different permissions for owner, group, and others
* Group-Based Management: Easier to manage permissions for teams
* Audit Trail: File permissions are visible and can be monitored

Disadvantages:
* Complexity: Can be confusing for new users
- **Inheritance Issues: New files don't automatically inherit directory permissions
- **Administrative Overhead: Requires careful planning and maintenance

## Permission Scenarios Implemented

### Scenario 1: Marketing Team File Access
* Requirement: Marketing group access to `newproducts.txt`, only Alice can modify
* Solution: Set file ownership to `alice: marketing` with 640 permissions
* Result: Bob and Charlie can read, but only Alice can write

### Scenario 2: Management Confidential Files
* Requirement: Only Alice and the management group have access to `bobreview.txt`
* Solution: Set ownership to `alice: management` with 640 permissions
* Result: Alice can modify, the management group can read, and others are blocked

### Scenario 3: Directory Security
* Requirement: Protect directories from unauthorized access
* Solution: Set directory permissions to 750 (rwxr-x---)
* Result: Groups can access their directories; others cannot

## Real-World Applications
Understanding these permission concepts applies to:
* Web Server Security: Protecting configuration files and web content
* Database Security: Controlling access to sensitive data files
* System Administration: Managing user access to system resources
* Development Environments: Controlling code repository access

## Personal Reflection
This lab was really helpful for understanding how Linux security works at the file level. I initially struggled with the concept that directories need execute permission for access, but once I understood that, everything kinda just made sense. The most valuable part was learning that you can layer security, which protects both the directory and the files inside it. This gives you much more control than Windows file permissions, which I'm used to. Setting up the specific scenarios helped me understand how this would work where different departments need different levels of access to files. 