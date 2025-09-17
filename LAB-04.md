# Ben Deyot/SYS255
## Summary
In this lab, I explored three advanced DHCP concepts beyond the basic DORA (Discover, Offer, Request, Acknowledge) process that we covered in the main lab. I used Wireshark to capture and analyze different types of DHCP traffic including lease renewals, NACK messages, and advanced configuration options. This helped me understand how DHCP works in real-world scenarios and gave me practical troubleshooting skills.

## What was Done

* DHCP Lease Renewal Analysis: Captured unicast renewal traffic between WKS01 and dhcp01
* DHCP NACK Message Testing: Modified DHCP scope to trigger negative acknowledgment responses
* Advanced DHCP Options: Added NTP servers and domain search options to DHCP configuration
* Wireshark Traffic Analysis: Used filters to isolate and examine DHCP packet contents
* Network Troubleshooting: Practiced identifying DHCP issues through log analysis

## Key Learning Experiences
### DHCP Lease Renewal Process
Understanding how clients automatically renew their IP addresses was really interesting:

* T1 Timer: Client tries to renew at 50% of lease time using unicast to the original server
* T2 Timer: If T1 fails, client broadcasts renewal request at 87.5% of lease time
* Unicast vs Broadcast: Renewal traffic is unicast because client already knows the server IP
* Wireshark Analysis: Could see Option 51 (lease time) and Option 54 (server identifier) in the packets

### DHCP NACK Message Handling
Learning about DHCP rejection messages showed me how the protocol handles errors:

* Triggering NACK: Changed the DHCP IP range while a client had an active lease
* Message Type 6: DHCP NACK forces the client to start over with a fresh DISCOVER
* Recovery Process: Client automatically begins new DORA sequence after getting NACK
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

## Personal Reflection
This lab was more challenging than the basic DHCP setup because it required understanding the deeper workings of the protocol. The Wireshark analysis was particularly valuable - being able to see the actual packets helped me understand what's really happening on the network.
I had some trouble initially with generating the NACK messages, but once I figured out how to modify the DHCP scope properly, it made sense. The advanced options configuration was straightforward once I understood the syntax.
The most useful skill I gained was learning to use Wireshark effectively for network troubleshooting. This is definitely something I'll use in real-world scenarios. Understanding DHCP beyond just the basic four-message exchange gives me a much better foundation for network administration.