# Ben Deyot/SYS-255

## Summary
I completed my first lab on building two VMs: a firewall and a Windows workstation. This was my introduction to the Proxmox virtualization platform and setting up the network segmentation using pfSense. The lab is going to be a useful tool for future networking labs in the course or in future courses of my college career.

### What I Built

* pfSense Firewall (fw01): My personal gateway separating my LAN from the class WAN

* Windows 10 Workstation (wks01): Client machine for testing connectivity

* Network Segmentation: Created my own isolated network segment within the larger class environment

### Key Learning Experiences

The most critical part was properly "cabling" the virtual network adapters. I had to:

* Match MAC addresses between Proxmox configuration and pfSense detection
* Assign WAN to the first adapter and LAN to the second
* Double-check the mapping to avoid connectivity issues

This taught me the importance of proper documentation and verification when working with VMs.

Setting up the network addressing required careful attention to detail:

* WAN Interface: Used my assigned IP (10.0.17.1XX) with gateway 10.0.17.2
* LAN Interface: Standard 10.0.5.2/24 
* Subnet Masking: /24 bit networks throughout

### pfSense Web Configuration

After getting basic connectivity, I configured the firewall through its web interface:

* Disabled RFC1918 blocking (crucial for internal communication)
* Set hostname to fw1-[myname] and domain to [myname].local
* Configured DNS to use Google's 8.8.8.8
* Set up proper certificates (bypassed warnings initially)

### Technical Concepts I Explored
* Default Gateway: I now understand this is the "way out" of a network, where packets go when they don't have a specific route. My firewall serves as the default gateway for my LAN.
* MAC Address Mapping: Learning how virtual network adapters map to physical concepts helped me understand the abstraction layer in virtualization.
* Network Segmentation: Saw firsthand how firewalls create security boundaries between network segments.

## Useful Commands
### pfSense Console Commands

Select option 8 for shell to test connectivity from the firewall.

ping champlain.edu

ping 8.8.8.8

### Windows PowerShell Commands

whoami-Shows the current user

hostname-Displays computer name

### Network diagnostics
ipconfig - Shows IP configuration

ipconfig /all - Detailed network information

ping -n 1 google.com - Single ping test

tracert champlain.edu - Trace route to destination

tracert -h 3 champlain.edu - Limit to 3 hops maximum

### Network troubleshooting
nslookup google.com - DNS lookup test

arp -a - Show ARP table

netstat -rn - Display routing table

### Verify network adapter assignments:
net0 = WAN interface

net1 = LAN interface

### Troubleshooting Notes

* Initial connectivity issues were resolved by verifying MAC address mappings.
* When making an account an administrator make sure it has an s at the end

### Personal Reflection
This hands-on approach to networking really solidified concepts I'd only read or done at an internship before. Actually configuring the firewall and seeing the packet flow through traceroute made me understand everything a little better. I had no real problems during this other than making my account an admin, but that was solved and listed above for further review. I believe I am fully ready to take the next step.

Note: I have more in-depth step-by-step notes in my "<> Code" tab.