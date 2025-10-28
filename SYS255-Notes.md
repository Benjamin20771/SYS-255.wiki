# DNS(Domain Name Service)/Active Directory Lecture 
* Active Directory is a database that is full of objects
* Users and computers 
## AD - Core Services 
* AD DS (Active Directory Domain Services)
* DNS
* DHCP
## DNS
* DNS is everywhere (Look at Domain Name Hierarchy)
* DNS is an area of jurisdiction or owned property (cyber.local)
### DNS Record Types
* A - Address Record for resolving a name to an IPv4 address
* CNAME - Canonical Name Record used to alias one name to another
* AAAA - Address Record used to resolve a name to an IPv6 address
* PTR - Pointer Record used to resolve an IPv4 address to a name (The only Reverse Lookup Zone) 
* MX - Mail Exchange used to identify the email servers for a domain
* SRV - Service locator used to locate services such as SIP servers, Conference Servers, or other services
# DHCP (Dynamic Host Configuration Protocol)
## What is it?
* It automatically assigns computers' IP Addresses and configurations 
* The PC will broadcast a request for a configuration of some sort, and DHCP will offer where to look, and the computer will accept
* You gain access to an IP, and then there is a line waiting for that IP. It gets taken away when needed
## Keywords
### Scope
* Range of IPs a DHCP server can lease out
### Lease
* Temp assignment of IP for DHCP client, managed by the DHCP server
* T1 = 50% of lease ; T2 = 87.5% of lease
### BOOTP
* Older protocol that DHCP replaces with extra features
# AD DS
## Active Directory
* Domain --> OU (Orginizational Unit) --> Sub OU --> Folder --> Objects
## Forest Analogy
* A forest is a domain, but there can be more domains in one forest (One forest has two different trees)
* Branches are the OUs
## Group Policies
* GPOs are assigned to OUIs that contain users or computers in them
### GPOs are applied with:
* computer settings before the logon screen
* User settings after the user logs on
## Group Policy Utilities 
* gpedit: edits group policy on a local machine
* gpresult /r: displays applied group policy objects
# Windows Server Core
* Smaller footprint
  * Fewer Resources needed (512MB RAM will work)
  * Less code = less vulnerablility
* No More GUI
* UNC -> Universal Naming Convention 
## Apache 
* A large open source umbrella project of which the HTTP Server (httpd) is just a single but large component (It's free!)
    * Runs on Linux, but can be coerced to run on Windows 
    * Web Default Root Directory: /var/www/html
    * Runs on port 80 (TCP)
## REALMD
* It allows us to leverage the centralized authentication of AD for our Linux systems 
    * You can now have a Single Point of Administration over all accounts for the entire AD Domain 
# Powershell
* Windows Management Shell --> think BASH, but for Windows 
* .ps1 - the file extension for a PS script
* .psm1 - the file extension for a PS module
* PowerShell embraces object-oriented concepts

* PowerShell is not the Command Prompt

## PowerShell Tips
* verb - noun
* Update-Help
* Get-Help | more
* Get-Command (List every cmdlet)
    * - Name <Some keywords for what you want>











