# Apache Web Server & Linux Domain Join Lab Journal

## Summary
I successfully set up an Apache web server on a Rocky Linux system (web01-Ben) and integrated it with Active Directory for centralized authentication. The lab involved configuring network settings, installing and securing SSH, setting up Apache HTTP Server with PHP support, and joining the Linux system to the ben.local Active Directory domain. I encountered several challenges with PHP configuration and SELinux policies, but systematically troubleshooting each issue helped me understand how Linux web servers and domain integration work in enterprise environments.

## Troubleshooting
### Challenge #1: DNS Resolution for Reverse Lookup
Problem: The nslookup 10.0.5.10 command returned "server can't find" errors because reverse DNS (PTR records) weren't configured on the domain controller.

Solution:

* Created reverse lookup zone 5.0.10.in-addr.arpa on AD02
* Added PTR record mapping 10.0.5.10 to web01-Ben.ben.local
* Verified DNS was pointing to correct server (10.0.5.6, not 10.0.5.2)
* Tested with nslookup from both AD02 and web01

### Challenge #2: PHP Not Executing
Problem: PHP files were being downloaded as text or showing blank pages instead of executing. The curl http://localhost/test.php returned nothing.

Challenges:

* Tried making differnet php files
* Configured /etc/httpd/conf.d/php.conf to use PHP-FPM proxy handler
* Making it under the "cd /var/www/html"
* Restarted both php-fpm and httpd services

### Still trying to figure it out

### Challenge #3: SELinux Blocking PHP-FPM Connection
Problem: After PHP-FPM configuration, received "503 Service Unavailable" errors. Apache error log showed: Permission denied: AH00957: FCGI: attempt to connect to 127.0.0.1:9000 failed

Solution:

* Identified SELinux was in enforcing mode and blocking Apache from making network connections
* Ran: sudo setsebool -P httpd_can_network_connect 1
* This SELinux boolean allows Apache to connect to PHP-FPM on TCP port 9000
* Verified with getsebool httpd_can_network_connect
* Restarted Apache for changes to take effect

### Challenge #4: Socket Ownership Issues
Problem: When using Unix socket instead of TCP, the socket file /run/php-fpm/www.sock was owned by root:root instead of apache:apache, preventing Apache from connecting.

Solution:

* Edited /etc/php-fpm.d/www.conf and uncommented:

  * listen.owner = apache
  * listen.group = apache
  * listen.mode = 0660

* Stopped PHP-FPM, deleted old socket, restarted service

## Things Learned
### Technical Skills

* Linux Networking: Configured static IP addressing using nmcli, understood the importance of proper DNS configuration for both forward and reverse lookups
* SSH Security: Disabled root remote login as a security best practice, created named sudo users for accountability
* Firewall Management: Used firewall-cmd to permanently allow HTTP/HTTPS services, understood the difference between runtime and permanent rules
* Apache Administration: Learned directory structure (/var/www/html/, /etc/httpd/), importance of file permissions (ownership and chmod), and service management with systemctl
* SELinux: Learned how SELinux contexts and booleans control service permissions, used setsebool to allow network connections, understood enforcing vs permissive modes
* Active Directory Integration: Installed realmd, sssd, and related packages for domain joining, understood Kerberos authentication requirements (time sync within 5 minutes), configured SSSD for automatic home directory creation
* Troubleshooting Methodology: Used log files effectively (/var/log/httpd/error_log, journalctl), tested components individually to isolate issues, verified each configuration change before proceeding

### Best Practices

* Always restart services after configuration changes (especially PHP requires Apache restart)
* Test locally with curl before testing remotely in browser
* Check service status with systemctl status to confirm services are running
* Read error logs systematically - they often point directly to the solution
* Document everything - too much troubleshooting
* Use version control concepts - backup configuration files before major changes

### Domain Integration Insights

* Time synchronization is CRITICAL for Kerberos (must be within 5 minutes)
* DNS must resolve both forward (hostname→IP) and reverse (IP→hostname)
* Domain-joined Linux systems appear in AD Users and Computers under "Computers" container
* Domain users get automatic home directories created at first login
* SSSD caches credentials for offline authentication

## Commands Reference
### Network Configuration
* nmcli con show                          # List connections
* nmcli con mod "ens18" ipv4.addresses 10.0.5.10/24
* nmcli con mod "ens18" ipv4.gateway 10.0.5.2
* nmcli con mod "ens18" ipv4.dns "10.0.5.6"
* nmcli con up "ens18"                   # Apply changes
* ip addr show                           # Verify IP
* ip route show                          # Check routing
### Apache & PHP
* dnf install httpd php php-fpm -y       # Install packages
* systemctl start httpd                  # Start Apache
* systemctl enable httpd                 # Enable on boot
* systemctl restart php-fpm              # Restart PHP-FPM
* firewall-cmd --permanent --add-service=http
* firewall-cmd --reload                  # Apply firewall rules
* chown apache:apache /var/www/html/*    # Set ownership
* chmod 644 /var/www/html/*.php          # Set permissions
### Domain Join
* dnf install realmd sssd samba -y       # Install packages
* realm discover ben.local               # Discover domain
* realm join --user=administrator ben.local  # Join domain
* realm list                             # Verify membership
* id user@domain.local                   # Test user lookup
### Troubleshooting
* bashtail -f /var/log/httpd/error_log       # Watch Apache errors
* journalctl -u httpd -f                 # Watch httpd logs
* ss -tulpn | grep :80                   # Check if Apache listening
* getenforce                             # Check SELinux mode
* setsebool -P httpd_can_network_connect 1  # Allow Apache network access

## Deliverable 8: Linux Domain Join Tech Log
### Introduction
Active Directory domain joining for Linux enables centralized authentication in mixed Windows/Linux environments. Users can log into Linux systems with domain credentials, eliminating separate local accounts on each server.

### Time Synchronization:

* Kerberos requires clocks synchronized within 5 minutes
* Configure: sudo timedatectl set-ntp true
* Verify: timedatectl status shows "System clock synchronized: yes"

### DNS Configuration:

* Linux must use Domain Controller as DNS server
* Configure: sudo nmcli con mod "ens18" ipv4.dns "10.0.5.6"
* Test: nslookup ben.local and ping ad02.ben.local

### Required Packages:

* realmd - Domain discovery and joining
* sssd - Authentication daemon
* samba - Windows compatibility
* oddjob-mkhomedir - Auto-creates home directories
* krb5-workstation - Kerberos tools

### Installation Process
* Install packages: sudo dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd krb5-workstation adcli -y
* Configure time:
    * sudo timedatectl set-ntp true
    * sudo timedatectl set-timezone America/New_York
* Configure DNS:
    * sudo nmcli con mod "ens18" ipv4.dns "10.0.5.6"
    * sudo nmcli con up "ens18"
* Discover domain:
    * realm discover ben.local
* Join domain:
    * sudo realm join --user=administrator ben.local
* Start SSSD:
    * sudo systemctl start sssd
    * sudo systemctl enable sssd
* Allow domain logins:
    * sudo realm permit --all
* Verification
* Check membership:
    * realm list
* Test user lookup:
    * id [administrator@ben.local](mailto:administrator@ben.local)
* SSH as domain user:
    * ssh [administrator@ben.local](mailto:administrator@ben.local)@10.0.5.10
* Verify identity:
    * whoami (Shows: [administrator@ben.local](mailto:administrator@ben.local))
    * pwd (Shows: /home/administrator@ben.local)
### Troubleshooting
* Clock skew error:

    * Cause: Time difference greater than 5 minutes
    * Solution: sudo timedatectl set-ntp true

* Domain not found:

    * Cause: DNS wrong
    * Solution: Point to DC with nmcli con mod "ens18" ipv4.dns "10.0.5.6"

* SSSD not starting:

    * Cause: Config error
    * Solution: Check journalctl -u sssd, rejoin domain

* No home directory:

    * Cause: oddjob not running
    * Solution: sudo systemctl start oddjobd

* SSH denied:

    * Cause: Restrictive policy
    * Solution: sudo realm permit --all

### Security Notes

* Keep time synchronized with DC
* Use realm permit with specific users/groups in production
* Configure sudo for domain admins: %domain\ [admins@ben.local](mailto:admins@ben.local) ALL=(ALL) ALL
* Keep SELinux in enforcing mode
* Firewall must allow Kerberos port 88, LDAP port 389, DNS port 53


## Deliverable 9: Apache & Firewall Configuration Tech Log
### Introduction
Apache HTTP Server is the world's most popular web server, powering 30 percent of websites. On Rocky Linux, it's packaged as httpd and integrates with SELinux and firewalld for security.

### Installation
* Install Apache:
    * sudo dnf install httpd -y
* Verify:
    * httpd -v
    * rpm -qa | grep httpd
* Start and enable:
    * sudo systemctl start httpd
    * sudo systemctl enable httpd
* Check status:
    * sudo systemctl status httpd
### Key Locations:

* /var/www/html/ is the document root where web files go
* /etc/httpd/conf/httpd.conf is the main config
* /etc/httpd/conf.d/ contains additional configs
* /var/log/httpd/ contains logs

### Firewall Configuration
Why Needed: Linux firewalls block incoming traffic by default. Must explicitly allow HTTP port 80 and HTTPS port 443.
* Add services:
    * sudo firewall-cmd --permanent --add-service=http
    * sudo firewall-cmd --permanent --add-service=https
* Reload:
    * sudo firewall-cmd --reload
* Verify:
    * sudo firewall-cmd --list-all
### Flags Explained:

* --permanent means it survives reboot
* --add-service=http uses predefined service for port 80
* --reload applies changes without restart

### Web Content
* Remove default welcome:
    * sudo rm /etc/httpd/conf.d/welcome.conf
* Create homepage:
    * sudo vi /var/www/html/index.html
* Set permissions:
    * sudo chown apache:apache /var/www/html/index.html
    * sudo chmod 644 /var/www/html/index.html
* Restart Apache:
    * sudo systemctl restart httpd
### Permission Modes:

* 644 means rw-r--r-- which is owner read/write, others read
* 755 for directories means rwxr-xr-x
* Apache runs as apache user and must read files

### PHP Integration
* What is PHP: Server-side scripting language for dynamic content.
* PHP-FPM: Modern FastCGI Process Manager that replaces old mod_php.
* Install:
    * sudo dnf install php php-fpm -y
* Configure PHP-FPM:
    * sudo vi /etc/php-fpm.d/[www.conf](http://www.conf/)
    * Set: listen = 127.0.0.1:9000
* Configure Apache:
    * sudo vi /etc/httpd/conf.d/php.conf
* Start PHP-FPM:
    * sudo systemctl start php-fpm
    * sudo systemctl enable php-fpm
* CRITICAL: Restart Apache:
    * sudo systemctl restart httpd
* Set permissions:
    * sudo chown apache:apache /var/www/html/test.php
    * sudo chmod 644 /var/www/html/test.php
### Troubleshooting
* Connection refused:

    * Cause: Apache not running
    * Solution: sudo systemctl start httpd

* 403 Forbidden:

    * Cause: Wrong permissions
    * Solution: chown apache:apache, chmod 644

* 404 Not Found:

    * Cause: File missing or wrong path
    * Solution: Check /var/www/html/

* 500 Error:

    * Cause: PHP error
    * Solution: Check /var/log/httpd/error_log

* PHP not working:

    * Cause: Module not loaded
    * Solution: Check httpd -M | grep php, restart Apache

* 503 Service Unavailable:

    * Cause: PHP-FPM connection failed
    * Solution: Check SELinux with setsebool -P httpd_can_network_connect 1

### SELinux Configuration
* Check SELinux mode:
    * getenforce
* Allow Apache network connections:
    * sudo setsebool -P httpd_can_network_connect 1
* Restore file contexts:
    * sudo restorecon -Rv /var/www/html/
### Testing
* Local tests:
    * curl http://localhost/
    * curl http://localhost/test.php
* Check listening:
    * sudo ss -tulpn | grep :80
* View logs:
    * sudo tail -f /var/log/httpd/error_log
    * sudo tail -f /var/log/httpd/access_log
* Check services:
    * sudo systemctl status httpd php-fpm

### Key Takeaways

* Always restart Apache after installing PHP - Most common mistake
* Test locally with curl before remote browser testing
* Check logs first when troubleshooting: /var/log/httpd/error_log
* SELinux often blocks connections - use setsebool httpd_can_network_connect
* File permissions: apache:apache ownership, 644 for files
* Firewall must allow HTTP and HTTPS services

## Final Reflection
This lab was challenging but incredibly rewarding. The most frustrating moment was fighting with PHP-FPM for hours, trying different socket configurations and permission settings, only to discover SELinux was silently blocking the connection the entire time. Once I learned to check getenforce and review /var/log/httpd/error_log for SELinux denials, it still didn't work but I'm getting there.
The domain join process was smoother than expected, but taught me the critical importance of time synchronization. I also appreciated seeing how Linux systems integrate into Windows environments, making centralized authentication possible across mixed operating system infrastructures.
Key takeaway: Systematic troubleshooting is essential. Rather than randomly trying solutions, I learned to:

* Check if services are running
* Review logs for specific errors
* Test each component individually
* Verify configurations match documentation
* Search for error codes when stuck

This methodical approach saved time. The technical skills are valuable, but learning how to troubleshoot is the most important skill I gained from this lab.

## Conclusion
This Apache and Linux Domain Join lab provided hands-on experience with enterprise Linux server administration. I successfully configured a web server from scratch, implemented security best practices, troubleshot complex PHP-FPM and SELinux issues, and integrated a Linux system into Active Directory infrastructure. Documenting everything in tech logs reinforced my learning and created valuable reference material for future projects. 