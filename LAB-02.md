## Summary
Today, I built upon my Lab 01 foundation by implementing Active Directory Domain Services on Windows Server 2019. This lab introduced me to centralized authentication, DNS management, and domain controller concepts. The server (ad01) now provides both DNS and Active Directory services for my 10.0.5.0/24 network.

## What I Built

Windows Server 2019 (ad01): Domain controller with integrated DNS services
Active Directory Forest: Created [myname].local domain
DNS Infrastructure: Forward and reverse lookup zones for internal name resolution
Domain User Accounts: Named administrator and regular user accounts
Domain-Joined Workstation: Successfully joined wks01 to the domain

Key Learning Experiences
Active Directory Installation and Promotion
The process of installing ADDS and promoting the server to a domain controller was more involved than expected:

Role Installation: Added Active Directory Domain Services through Server Manager
Forest Creation: Created new forest with [myname].local domain
DSRM Password: Set Directory Services Restore Mode password for recovery scenarios
DNS Integration: Server automatically configured itself as primary DNS server

The promotion process changed the server's network configuration, pointing DNS to 127.0.0.1 (localhost).
DNS Configuration Deep Dive
Setting up proper DNS resolution required understanding multiple record types:
Forward Lookup Zone:

Created A records for fw01.[myname].local pointing to 10.0.5.2
Automatic A record creation for ad01.[myname].local pointing to 10.0.5.5

Reverse Lookup Zone:

Created 5.0.10.in-addr.arpa zone for 10.0.5.0/24 network
Added PTR records for reverse DNS lookups
Enabled nslookup functionality for IP-to-hostname resolution

Domain User Management
Created proper naming conventions for security accountability:

Administrative Account: [firstname].[lastname]-adm (member of Domain Admins)
Regular User: [firstname].[lastname] (standard domain user)
Security Principle: Eliminated shared "Administrator" account usage

Domain Join Process
Successfully joined wks01 to the domain, which required:

Setting wks01's DNS to 10.0.5.5 (ad01's IP)
Using domain administrator credentials for join process
Automatic computer account creation in Active Directory

Technical Concepts I Explored
Domain Controller vs Member Server: Learned the difference between a domain controller (handles authentication/authorization) and regular member servers.
DNS Forwarders: Understanding how ad01 forwards non-local DNS queries to fw01 (10.0.5.2), which then forwards to external DNS servers.
Domain vs Local Accounts: Critical distinction between domain accounts (stored in AD, available everywhere in domain) and local accounts (stored on individual machines).
FQDN vs Hostname: Fully Qualified Domain Names (fw01.[myname].local) vs simple hostnames (fw01) and when each works.
Network Architecture Changes
Before Lab 02:
wks01 → fw01 (10.0.5.2) → Internet
       DNS: fw01
After Lab 02:
wks01 → ad01 (10.0.5.5) → fw01 (10.0.5.2) → Internet
       DNS: ad01       DNS Forwarder: fw01
Useful Commands
Windows Server 2019 (ad01) Commands
powershell# Check domain controller status
Get-ADDomainController

# Verify DNS server status
Get-DnsServer

# Check domain functional level
Get-ADDomain

# View DNS zones
Get-DnsServerZone

# Test DNS resolution
nslookup fw01.[myname].local
nslookup 10.0.5.2

# Active Directory Users
Get-ADUser -Filter *
DNS Management Commands
powershell# Add DNS A record
Add-DnsServerResourceRecordA -ZoneName "[myname].local" -Name "fw01" -IPv4Address "10.0.5.2"

# Add PTR record
Add-DnsServerResourceRecordPtr -ZoneName "5.0.10.in-addr.arpa" -Name "2" -PtrDomainName "fw01.[myname].local"

# Test DNS forwarding
nslookup google.com
Domain Join Verification (wks01)
powershell# Verify domain membership
whoami
hostname
Get-ComputerInfo | Select-String "Domain"

# Test domain connectivity
Test-ComputerSecureChannel -Verbose
nltest /dsgetdc:[myname].local

# DNS testing from domain member
nslookup 10.0.5.2                    # Reverse lookup
nslookup fw01-[myname]               # Forward lookup by hostname
nslookup [myname].local              # Domain DNS server lookup
Active Directory Management
powershell# Create new domain user
New-ADUser -Name "[firstname].[lastname]" -SamAccountName "[firstname].[lastname]" -UserPrincipalName "[firstname].[lastname]@[myname].local"

# Add user to Domain Admins
Add-ADGroupMember -Identity "Domain Admins" -Members "[firstname].[lastname]-adm"

# View domain computers
Get-ADComputer -Filter *
Troubleshooting Notes

.local TLD Warning: Expected DNS error due to using .local instead of official TLD - acceptable for internal lab environment
DNS Pointing: Critical that domain members point DNS to domain controller (10.0.5.5), not firewall (10.0.5.2)
Account Types: Must distinguish between local Administrator and Domain Administrator accounts
Computer Accounts: Computers automatically appear in AD after successful domain join - don't add manually

Deliverables Completed
✅ Screenshot of wks01 computer account in Active Directory Users and Computers
✅ Screenshot of two new domain user accounts created
✅ PowerShell commands showing DNS resolution and domain authentication
✅ Proper submission format and documentation
What's Next
This Active Directory foundation enables centralized user management and authentication. Future labs will likely explore Group Policy, additional domain services, or integration with other network services. I'm particularly interested in how Group Policy can centrally manage computer configurations.
Personal Reflection
This lab really demonstrated the power of centralized directory services. Seeing how DNS and Active Directory work together was enlightening - the DNS integration isn't just convenient, it's essential for AD functionality. The concept of domain vs local accounts was initially confusing but became clearer through hands-on configuration. Understanding the authentication flow and name resolution hierarchy gives me a much better foundation for enterprise networking concepts.
The lab also reinforced the importance of proper planning and documentation - getting the DNS configuration right was critical for everything else to work properly.