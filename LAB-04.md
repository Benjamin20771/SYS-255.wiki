# Ben Deyot/SYS255
## Summary
I explored three advanced DHCP concepts beyond the basic DORA (Discover, Offer, Request, Acknowledge) process that we covered in class. I used Wireshark to capture and analyze different types of DHCP traffic. This helped me understand how DHCP works with the VMs and gave me good command practice.

## What was Done

* DHCP Lease Renewal Analysis: Captured unicast renewal traffic between WKS01 and dhcp01
* DHCP NACK Message Testing: Modified the DHCP scope to trigger negative acknowledgment responses
* Advanced DHCP Options: Added NTP servers and domain search options to the DHCP configuration
* Wireshark Traffic Analysis: Used filters to isolate and examine DHCP packet contents
* Network Troubleshooting: Practiced identifying DHCP issues through log analysis

## Key Learning Experiences
### DHCP Lease Renewal Process
Understanding how clients automatically renew their IP addresses was really interesting:

* T1 Timer: Client tries to renew at 50% of lease time using unicast to the original server
* T2 Timer: If T1 fails, the client broadcasts a renewal request at 87.5% of the lease time
* Unicast vs Broadcast: Renewal traffic is unicast because the client already knows the server IP
* Wireshark Analysis: Could see Option 51 (lease time) and Option 54 (server identifier) in the packets

### DHCP NACK Message Handling
Learning about DHCP rejection messages shows how the protocol handles errors:

* Triggering NACK: Changed the DHCP IP range while a client had an active lease
* Message Type 6: DHCP NACK forces the client to start over with a fresh DISCOVER
* Recovery Process: Client automatically begins a new DORA sequence after getting NACK
* Troubleshooting Value: NACK messages help identify configuration problems and IP conflicts

### Advanced DHCP Options Configuration
Adding extra options beyond basic IP/gateway/DNS expanded what DHCP can provide:

* Option 42: Configured NTP servers for time synchronization
* Option 119: Added domain search list for DNS efficiency
* Parameter Request List: Saw what clients ask for vs. what servers actually provide
* Configuration Changes: Modified /etc/dhcp/dhcpd.conf and restarted service

### Wireshark Packet Analysis Techniques
Developing skills with network traffic analysis improved my troubleshooting abilities:

* Filter Usage: Applied dhcp and udp.port == 67 or udp.port == 68 filters
* Option Field Analysis: Examined DHCP option codes and their values in packet details
* Traffic Flow: Traced complete DHCP conversations from start to finish
* Performance Insights: Understood how lease times affect network traffic

## Major Troubleshooting Challenges
### DHCP Service Configuration Errors
Problem: DHCP service failed to start after modifying lease times

Troubleshooting Steps:

* Used sudo dhcpd -t to check configuration syntax
* Found a misspelled word in the config file
* Fixed spelling error and restarted the service successfully

## Useful Commands Learned
### DHCP Service Management
* sudo systemctl start/stop/restart dhcpd
* sudo systemctl status dhcpd
* sudo dhcpd -t = Test configuration syntax
* sudo journalctl -u dhcpd = View DHCP service logs
### DHCP Configuration
* sudo vi /etc/dhcp/dhcpd.conf = Edit DHCP configuration
* sudo cat /etc/dhcp/dhcpd.conf = View current configuration
* sudo cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak = Backup config
### Log Analysis
* sudo cat /var/log/messages | grep dhcp = View DHCP logs
* sudo tail -f /var/log/messages = Monitor live logs
### Windows DHCP Client Commands
* cmdipconfig /all = View current DHCP configuration
* ipconfig /release = Release current DHCP lease
* ipconfig /renew = Request new DHCP lease
## Wireshark Analysis

* Start capture on the Ethernet adapter
* Apply filter: dhcp or udp.port == 67 or udp.port == 68
* Examine packet details for DHCP options and message types

## File System Navigation

* DHCP Configuration: Located at /etc/dhcp/dhcpd.conf
* System Logs: Found in /var/log/messages
* Service Management: Used systemctl for DHCP service control

## DHCP Security Implications
Advantages:

* Centralized Management: Single point of IP address control
* Audit Trail: DHCP logs provide network access records
* Configuration Consistency: Ensures all clients get proper network settings

Disadvantages:

* Rogue DHCP Servers: Unauthorized servers can redirect traffic
* DHCP Starvation: Attackers can exhaust IP address pools
* Information Disclosure: DHCP traffic reveals network topology

## Network Architecture After DHCP Lab
Internet

  ↕

fw01 (10.0.5.2) ← Gateway/Firewall

  ↕

┌─ ad01 (10.0.5.5) ← Windows DC/DNS

├─ wks01 (DHCP client) ← Windows Client (gets IP from DHCP)

└─ dhcp01 (10.0.5.3) ← Rocky Linux DHCP Server

## Three Advanced DHCP Topics with Wireshark Analysis
### Topic 1: DHCP Lease Renewal Process
How to Generate Traffic:

* Wait for automatic renewal at 50% of lease time OR use ipconfig /renew
* Start Wireshark capture on WKS01 Ethernet adapter
* Apply filter: dhcp or udp.port == 67 or udp.port == 68

What I Observed in Wireshark:

* DHCP Request (Renewal): Unicast from client's current IP to DHCP server (not broadcast like initial discovery)
* DHCP ACK (Renewal Response): Server confirms lease extension with new lease time
* Key Packet Details: Option 53 (Message Type = 3 for Request), Option 51 (Lease Time), Option 54 (Server Identifier)

Learned: Understanding that renewals use unicast communication since the client already knows the server's IP address.

### Topic 2: DHCP NACK (Negative Acknowledgment) Messages
How to Generate Traffic:

* Modified DHCP scope in /etc/dhcp/dhcpd.conf (changed IP range from 10.0.5.101-125 to 10.0.5.150-175)
* Restarted DHCP service: sudo systemctl restart dhcpd
* On WKS01, attempted lease renewal: ipconfig /renew
* Captured traffic showing server rejection

What I Observed in Wireshark:

* DHCP Request: Client tries to renew IP outside the new scope
* DHCP NACK: Server responds with Message Type 6 (NACK) rejecting the request
* DHCP Discover: Client automatically starts a fresh DORA process after rejection
* Complete New DORA: Discover → Offer → Request → ACK sequence with new IP in a valid range

Learned: NACK messages force clients to restart the entire DHCP process, which is useful for troubleshooting configuration conflicts.

### Topic 3: Advanced DHCP Options and Vendor-Specific Information
How to Generate Traffic:

* Added advanced options to DHCP configuration:

* sudo vi /etc/dhcp/dhcpd.conf
* Added: option ntp-servers 10.0.5.2;
* Added: option domain-search "ben.local", "lab.local";
* (reverted after test)
* Restarted the DHCP service
* Released and renewed client lease: ipconfig /release then ipconfig /renew

What I Observed in Wireshark:

* DHCP Offer Packet: Contains multiple options beyond basic IP/gateway/DNS

* Option 1: Subnet Mask
* Option 3: Router (Gateway)
* Option 6: DNS Servers
* Option 15: Domain Name
* Option 42: NTP Servers (newly added)
* Option 119: Domain Search List (newly added)


* Parameter Request List: Option 55 shows what client specifically requested
* Client Identifier: Option 61 contains client's MAC address

Learned: DHCP can provide extensive network configuration beyond basic connectivity, enabling centralized management of services like time synchronization and DNS search domains.

## Personal Reflection
This lab was more challenging than the basic DHCP setup because it required understanding the deeper workings of the protocol. The Wireshark analysis was particularly valuable, as being able to see the actual packets helped me understand what's really happening on the network. The advanced options configuration was straightforward once I understood the syntax. The most useful skill I gained was learning to use Wireshark effectively for network troubleshooting. This is definitely something I'll use in this class. 