# Ben Deyot/SYS255 - Windows Server Core & File Server Lab Journal
## Summary
I set up a Windows Server 2019 Core file server (FS01-Ben) and configured it entirely through command-line tools. I used Remote Server Administration Tools (RSAT) from AD02 to remotely manage FS01, created network shares with proper permissions, and implemented Group Policy drive mapping with Item-Level Targeting. This lab required way more independent problem-solving than previous labs.

## What Was Done

* Server Core Configuration: Set up FS01-Ben with a static IP, proper DNS, and domain integration using SConfig
* RSAT Implementation: Installed and configured Remote Server Administration Tools on AD02 for centralized management
* Active Directory Structure: Created organizational units (Computers, Groups, Users) and configured security groups
* File Services Deployment: Remotely installed File Server and File Server Resource Manager roles on FS01
* Share Creation & Permissions: Created the Sales share with NTFS and Share permissions for the Sales-Users group
* Access Testing: Verified Alice (Sales-Users member) has access while Bob (non-member) is denied
* Group Policy Drive Mapping: Created GPO with Item-Level Targeting to automatically map the S: drive for Sales-Users members


## Key Learning Experiences
### Windows Server Core Administration
Understanding command-line server management was a significant shift from GUI-based administration:

* sconfig Tool: Central configuration utility for Server Core handles network, computer name, domain join, and updates
* No GUI Advantage: Smaller attack surface, fewer resources used, faster updates, and more stable
* Industry Standard: Real datacenters use Core or Linux without GUIs for production file servers
* Command-Line Efficiency: Once learned, CLI is often faster than clicking through GUI wizards
* Remote Management Required: Server Core forces you to use proper remote administration practices

## NTFS vs Share Permissions (Critical Concept)
### NTFS Permissions (Local/Security Permissions):

* Applied to files and folders on the NTFS file system
* Affect access both locally (at the keyboard) and remotely (over the network)
* More granular control: Read, Write, Modify, Full Control, etc.
* Configured on the "Security" tab in folder properties

### Share Permissions:

* Only apply when accessing over the network via UNC path (\server\share)
* Do NOT affect local access (someone physically at the server)
* Simpler options: Read, Change, Full Control
* Configured when creating the share or on the "Share" tab

### Most Restrictive Wins:
When both types are set, Windows applies the most restrictive permission. Example:

* Share permissions: Full Control
* NTFS permissions: Read Only
* Result: User gets Read-Only access

## Group Policy Preferences vs Traditional Policies
### Traditional Group Policy (Policies):

* Enforce settings that users cannot change
* Registry settings are locked down
* "Tattooed" settings remain even if GPO is removed
* Used for security and compliance requirements

### Group Policy Preferences:

* Recommended settings that users CAN change
* More flexible and user-friendly
* Settings removed when GPO no longer applies
* Support Item-Level Targeting (apply to specific users/groups/computers)

### Why Preferences for Drive Mapping:

* Old method: Logon scripts (batch files, VBScript), hard to manage
* New method: Group Policy Preferences → Drive Maps, which is centralized, easier
* Item-Level Targeting allows filtering by security group membership
* Users can disconnect drives if needed, but they reconnect at the next login

## Item-Level Targeting Deep Dive
### What It Is:
* A filtering mechanism within Group Policy Preferences that allows you to target specific users, computers, or groups without creating multiple GPOs or using complex WMI filters.
### How It Works:

* Applied at the preference item level (not the entire GPO)
* Uses logical conditions: Security Group membership, OU location, computer name, IP range, etc.
* Supports AND/OR logic for complex scenarios
* Evaluated when the preference item is processed

### Advantages Over Security Filtering:

* Security Filtering: Applies to the entire GPO, all or nothing
* Item-Level Targeting: Can have different settings for different groups in the same GPO
* More granular control without GPO proliferation
* Easier to manage and troubleshoot

## My Implementation:
I configured Item-Level Targeting to check if the user is a member of the "Sales-Users" security group. Only users meeting this condition get the S: drive mapped. This means Alice gets the drive (she's in the Sales-Users group), but Bob doesn't (he's not in the group).

## Major Troubleshooting Challenges
### Challenge 1: Firewall Configuration on Server Core
Problem: Initial netsh firewall commands returned "No rules match the specified criteria," and I couldn't connect from AD02 to FS01 using File Server Resource Manager.
### Troubleshooting Steps:

* Tried multiple netsh commands to enable different rule groups
* Used netsh advfirewall show currentprofile to check firewall status
* Verified connectivity with ping fs01-ben from AD02

### Solution:
* Ran multiple firewall commands to enable file sharing, network discovery, and remote management rule groups.  Also, I mispelled management.
### What I Learned:

* Server Core requires explicit firewall configuration
* SMB file sharing uses TCP ports 445 and 139
* Multiple firewall rule groups work together for remote management
* Always test connectivity after firewall changes
* Don't misspell stuff

### Challenge 3: Group Policy Not Applying Initially
Problem: After creating the GPO, the S: drive wasn't appearing for Alice on the first attempt.
### Troubleshooting Steps:

* Verified Alice was in the Sales-Users group using AD Users and Computers
* Checked GPO was linked to the SYS255 OU in the Group Policy Management Console
* Ran gpupdate /force on WSK02 to force policy refresh
* Reviewed Item-Level Targeting configuration in the GPO
* Logged out and logged back in (GPO Preferences need fresh login)
* Ran gpresult /r to verify GPO was in the applied list

### Solution:
* The GPO was configured correctly, but it required a full logout/login cycle to apply. Running gpupdate /force alone wasn't sufficient for drive mapping preferences.
### What I Learned:

* Group Policy Preferences require a logout/login to apply (unlike some policies)
* gpresult /r is essential for verifying the GPO application
* Always test with a fresh login after GPO changes
* User Configuration policies need the user context (login) to apply


## Useful Commands Learned
### Server Core Configuration (sconfig)
* cmdsconfig = Main configuration menu
* Option 2: Computer Name
* Option 8: Network Settings
    * Sub-option 1: Set Static IP
    * Sub-option 2: Set DNS
* Option 1: Domain/Workgroup (join domain)
* Option 13: Restart Server
### Firewall Configuration on FS01
* Enable File Server Resource Manager Management
    * netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes

* Enable File and Printer Sharing
    * netsh advfirewall firewall set rule group="File and Printer Sharing" new enable=yes

* Enable Network Discovery
    * netsh advfirewall firewall set rule group="Network Discovery" new enable=yes

* Enable Remote Service Management
    * netsh advfirewall firewall set rule group="Remote Service Management" new enable=yes

* Enable WMI for Remote Management
    * netsh advfirewall firewall set rule group="Windows Management Instrumentation (WMI)" new enable=yes

* Check Firewall Status
    * netsh advfirewall show currentprofile

* View All Firewall Rules
    * netsh advfirewall firewall show rule name=all

* Show applied Group Policies (text format)
    * gpresult /r


## File System and Configuration Locations
### On Server Core (FS01-Ben):

* Share Location: C:\Shares\Sales (local path on FS01)
* Remote Path: \\FS01-Ben\Sales (UNC path for network access)

## Network Architecture After This Lab
Internet

   ↕

fw01 (10.0.5.2) ← Gateway/Firewall

   ↕

├─ ad02 (10.0.5.5) ← Windows DC/DNS/RSAT Management

├─ fs01-ben (10.0.5.8) ← Windows Server Core File Server

│    └─ \\FS01-Ben\Sales (Network Share)

└─ wsk02 (DHCP assigned) ← Windows 10/11 Client

     └─ S: drive mapped to \\FS01-Ben\Sales (Alice only)

## Network Services:

* AD02: Active Directory, DNS, Group Policy Management, RSAT
* FS01-Ben: File Services, File Server Resource Manager, Sales Share
* WSK02: Domain-joined workstation for testing access and GPO application


# Research Deep Dive: Group Policy Drive Mapping with Item-Level Targeting
## Research Topic 1: Group Policy Preferences Architecture
### How Drive Mapping Works:
* Group Policy Preferences uses a client-side extension (CSE) that runs in the user's context when they log in. The Drive Maps preference creates a connection to the network share and assigns it a drive letter.
Key Components:

* Group Policy Management Console (GPMC): Where you create and configure GPOs
* Group Policy Editor: Where you configure preference items
* Client-Side Extension: Runs on the client computer to apply preferences
* Active Directory: Stores the GPO configuration

Processing Order:

* User logs into WSK02
* Windows queries AD for applicable GPOs
* GPOs are downloaded from SYSVOL
* Client-side extensions process each GPO
* Drive Maps preference CSE checks Item-Level Targeting
* If the user matches the targeting criteria (member of Sales-Users), the drive is mapped
* Registry entry created under HKCU to persist the mapping

### What I Learned:
Group Policy Preferences are more flexible than traditional policies because they don't "tattoo" the registry. If I removed Alice from Sales-Users or unlinked the GPO, the drive mapping would disappear on the next login. 

## Research Topic 2: Item-Level Targeting Logic and Use Cases
### How Item-Level Targeting Works:
* Item-Level Targeting uses a series of logical conditions to determine if a preference item should apply. It's evaluated when the GPO is processed, and if the conditions are not met, that specific preference item is skipped.
### My Configuration:
I configured targeting with one condition: "The user is a member of the security group 'BENJAMIN\Sales-Users'". This means Windows checks Alice's group memberships when processing the GPO. Since Alice is in Sales-Users, the condition evaluates to TRUE, and the drive is mapped. Bob is not in Sales-Users, so the condition evaluates to FALSE, and the drive mapping is skipped for him.

### Logical Operators:
You can combine multiple conditions with AND/OR logic:

* AND: All conditions must be true (user in Sales-Users AND computer name starts with "WSK")
* OR: Any condition can be true (user in Sales-Users OR user in Marketing-Users)
* NOT: Reverse a condition (user is NOT in the Contractors group)

### What I Learned:
Item-Level Targeting is good for reducing GPO sprawl. Instead of creating dozens of GPOs for different scenarios, you can have one well-organized GPO with targeted preference items. This makes management much easier and reduces AD replication traffic.

## Research Topic 3: Security Filtering vs Item-Level Targeting
* Understanding the Differences:
While both can restrict who gets a GPO, they work very differently and serve different purposes.
### Security Filtering (Entire GPO Level):

* Applied to the entire GPO
* Uses the "Security Filtering" section in GPMC
* Default: "Authenticated Users" have Read and Apply Group Policy permissions
* To filter: Remove "Authenticated Users", add specific groups
* All-or-nothing: Either the whole GPO applies, or it doesn't
* Checked before GPO is downloaded and processed

### Item-Level Targeting (Preference Item Level):

* Applied to individual preference items within a GPO
* Configured in the "Common" tab of each preference item
* GPO is downloaded and processed, but specific items are skipped if the targeting doesn't match
* Can have different targeting for different items in the same GPO
* More flexible and granular

### When to Use Each:
Use Security Filtering when:

* The entire GPO should only apply to specific groups
* You're applying security settings (policies, not preferences)
* You want to prevent the GPO from even being read by non-targeted users
    * Example: "Laptop Security Settings" GPO only for Laptop-Users group

Use Item-Level Targeting when:

* You have multiple preference items for different groups in one GPO
* You want more granular control without creating many GPOs
* You're using Group Policy Preferences (Drive Maps, Printers, Shortcuts, etc.)
    * Example: One "Department Resources" GPO with different drive maps for each department

### My Implementation:
I used Item-Level Targeting because I only wanted to filter the drive mapping, not the entire GPO. If I added more preference items later (like shortcuts or printer mappings), I could target those to different groups without creating multiple GPOs. This is easier to manage.
### Performance Consideration:
Security Filtering is slightly more efficient because the GPO isn't processed at all for non-targeted users. Item-Level Targeting downloads and processes the GPO, then skips specific items. However, the performance difference is not crazy in most environments, and the flexibility of Item-Level Targeting often outweighs the minimal performance cost.
### What I Learned:
Understanding when to use each method is important for an efficient Group Policy design. In enterprise environments, you want to balance security, performance, and manageability.

## Most Valuable Skills Gained:

* Command-Line Confidence: I'm now comfortable administering Windows servers without a GUI
* Group Policy Mastery: Understanding Preferences vs Policies and Item-Level Targeting will be useful throughout my career
* Troubleshooting: Using tools like gpresult, ping, and net view to systematically diagnose problems
* Permission Management: Deep understanding of Windows permissions to a critical skill for any Windows administrator

## Conclusion
This lab demonstrated enterprise Windows file server deployment and management practices. I configured a Server Core file server, implemented proper AD organizational structure, created secure network shares with appropriate permissions, and automated drive mapping using Group Policy with Item-Level Targeting.