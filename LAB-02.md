# Ben Deyot/SYS-255

## Summary
Implementing Active Directory Domain Services on Windows Server 2019. This lab introduced me to DNS management and domain controller concepts. The server (ad01) now provides both DNS and Active Directory services for my 10.0.5.0/24 network.

## What I Built

Windows Server 2019 (ad01): Domain controller with integrated DNS services

Active Directory Forest: Created ben.local domain

DNS Infrastructure: Forward and reverse lookup zones for internal name resolution

Domain User Accounts: Named administrator and regular user accounts

Domain-Joined Workstation: Successfully joined wks01 to the domain

## Key Learning Experiences

The process of installing ADDS and promoting the server to a domain controller was more detailed than expected:

Role Installation: Added Active Directory Domain Services through Server Manager

Forest Creation: Created a new forest with ben.local domain

DNS Integration: The Server automatically configured itself as the primary DNS server

## DNS Configuration Details

Forward Lookup Zone:

* Created A records for fw01.[myname].local pointing to 10.0.5.2
* Automatic A record creation for ad01.[myname].local pointing to 10.0.5.5

Reverse Lookup Zone:

* Created 5.0.10.in-addr.arpa zone for 10.0.5.0/24 network
* Added PTR records for reverse DNS lookups
* Enabled nslookup functionality for IP-to-hostname resolution

## Domain User Management
Created proper naming conventions for security accountability:

Administrative Account: ben.deyot-adm (member of Domain Admins)

Regular User: ben.deyot (standard domain user)

Security Principle: Eliminated shared "Administrator" account usage

## Domain Join Process
Successfully joined wks01 to the domain, which required:

* Setting wks01's DNS to 10.0.5.5 (ad01's IP)
* Using domain administrator credentials for the join process
* Automatic computer account creation in Active Directory

## Technical Concepts I learned or went more into
Domain Controller: A domain controller handles authentication/authorization

Domain vs Local Accounts: Critical distinction between domain accounts (stored in AD, available everywhere in the domain) and local accounts (stored on individual machines).

## Network Architecture Changes
Before Lab 02:

wks01 → fw01 (10.0.5.2) → Internet

       DNS: fw01

After Lab 02:

wks01 → ad01 (10.0.5.5) → fw01 (10.0.5.2) → Internet

       DNS: ad01       DNS Forwarder: fw01

## Useful Commands

* Verify DNS server status = Get-DnsServer

* Check domain functional level = Get-ADDomain

* View DNS zones = Get-DnsServerZone

* Test DNS resolution = nslookup 10.0.5.2

* Test DNS forwarding = nslookup google.com

* DNS testing from a domain member
nslookup 10.0.5.2 = Reverse lookup

nslookup fw01-ben = Forward lookup by hostname

nslookup ben.local = Domain DNS server lookup

## Toubleshooting
There was really no troubleshooting for me in this lab. Stuff I could have done, though, was:
* Check names after installations to make sure everything was right
* Use any commands up top to see if there is a connection
* Write down any names/passwords to remember things
* Make sure to write down the steps I do as I go so I can backtrack easier


## Personal Reflection
Seeing how DNS and Active Directory work together was nice to experience firsthand. The concept of domain vs local accounts was pretty confusing, but became clearer throughout the lab. Personally, the lab wasn't too hard and I had no problems at all. I just had to double-check what I was doing. The lab also showed the importance of proper planning and documentation. Getting the DNS configuration right was super important for everything else to work properly. I'm all ready for the next lab.