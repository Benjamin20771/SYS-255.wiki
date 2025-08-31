# Lab 01 | Environment Setup

## Summary
I completed my first lab on building two VMs that were a firewall and a Windows workstation. This was my introduction to the Proxmox virtualization platform and setting up network segmentation using pfSense. The lab served as the foundation for future networking labs in the course.

### What I Built

pfSense Firewall (fw01): My personal gateway separating my LAN from the class WAN
Windows 10 Workstation (wks01): Client machine for testing connectivity
Network Segmentation: Created my own isolated network segment within the larger class environment

Key Learning Experiences
Network Interface Assignment
The most critical part was properly "cabling" the virtual network adapters. I had to:

Match MAC addresses between Proxmox configuration and pfSense detection
Assign WAN to the first adapter and LAN to the second
Double-check the mapping to avoid connectivity issues

This taught me the importance of proper documentation and verification when working with virtualized infrastructure.
IP Configuration Challenges
Setting up the network addressing required careful attention to detail:

WAN Interface: Used my assigned IP (10.0.17.1XX) with gateway 10.0.17.2
LAN Interface: Standard 10.0.5.2/24 for all students
Subnet Masking: /24 networks throughout

I learned how default gateways work in practice - my firewall became the gateway for my LAN clients.
pfSense Web Configuration
After getting basic connectivity, I configured the firewall through its web interface:

Disabled RFC1918 blocking (crucial for internal communication)
Set hostname to fw1-[myname] and domain to [myname].local
Configured DNS to use Google's 8.8.8.8
Set up proper certificates (bypassed warnings initially)

Technical Concepts I Explored
Default Gateway: I now understand this is the "way out" of a network - where packets go when they don't have a more specific route. My firewall serves as the default gateway for my LAN.
MAC Address Mapping: Learning how virtual network adapters map to physical concepts helped me understand the abstraction layer in virtualization.
Network Segmentation: Saw firsthand how firewalls create security boundaries between network segments.
Troubleshooting Notes

Initial connectivity issues were resolved by verifying MAC address mappings
Windows required manual network configuration since DHCP wasn't enabled
Certificate warnings in web browser were expected for self-signed certs

Deliverables Completed
✅ Successful ping from fw01 to champlain.edu
✅ PowerShell commands on wks01 (whoami, hostname, ping, ipconfig)
✅ Web browsing from wks01 to champlain.edu
✅ Traceroute showing 3-hop path to champlain.edu
✅ Reflection on unfamiliar technical concepts
What's Next
This lab created my personal network foundation. Future labs will likely build upon this setup, adding services, security features, and additional clients. I'm curious to see how we'll expand this basic infrastructure.
Personal Reflection
This hands-on approach to networking really solidified concepts I'd only read about before. Actually configuring the firewall and seeing the packet flow through traceroute made the theory much more concrete. The virtual environment gives me a safe space to experiment without breaking anything critical.