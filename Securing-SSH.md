# Ben Deyot/SYS255

## Summary
I learned how to secure SSH access by disabling root remote login on Rocky Linux. I modified the SSH configuration to prevent root access, tested the security measure, and analyzed the logs to understand how SSH blocks root login attempts. 

## What was Done
* SSH Configuration Security: Modified `/etc/ssh/sshd_config` to disable root remote access
* Service Management: Restarted SSH daemon to apply security changes
* Security Testing: Attempted root login to verify the blocking mechanism works
* Log Analysis: Examined SSH logs in multiple locations to understand the prevention logic
* User ID Investigation: Determined root's UID and how SSH uses it for security decisions

## Key Learning Experiences

### SSH Security Configuration
Learning to secure SSH was straightforward but critical for server protection:

* Configuration File: The main SSH settings are in `/etc/ssh/sshd_config`
* PermitRootLogin Setting: Changing from `yes` to `no` blocks all root remote access
* Service Restart Required: SSH daemon must be restarted for changes to take effect
* Testing is Essential: Always verify security changes work as expected

### Understanding SSH Login Prevention Logic
Analyzing how SSH blocks root access showed the multi-layer security approach:

* Root's UID is 0: Universal identifier for root user across all Linux systems
* Configuration Check: SSH reads `PermitRootLogin no` setting first
* UID Validation: SSH specifically identifies and blocks UID 0 connections
* Preauth Blocking: Connection is rejected before password authentication even starts

### SSH Log Analysis and Monitoring
Learning to analyze SSH logs helped understand security monitoring:

* Multiple Log Locations: SSH events appear in both systemd journal and traditional logs
* Real-time Monitoring: Can watch failed login attempts as they happen
* Security Patterns: Repeated failed root attempts indicate potential attacks
* Audit Trail: All connection attempts are logged for security review

### Linux System Security Best Practices
Important security principles:

* Principle of Least Privilege: Root access should be limited and controlled
* Defense in Depth: Multiple security layers protect against different attack vectors  
* Remote Access Control: Direct root remote access is a major security risk
* Alternative Access Methods: Use regular users with sudo for administrative tasks

## Major Troubleshooting Challenges

### SSH Configuration File Navigation
Problem: Finding the correct setting in the large SSH configuration file

Troubleshooting Steps:
- Used vi search function (`/PermitRootLogin`) to locate the setting quickly
- Learned that some settings might be commented out with `#`
- Verified the change was saved correctly before restarting the service

### SSH Service Restart Issues
Problem: Needed to ensure the SSH service was properly restarted with the new configuration

Troubleshooting Steps:
- Used `sudo systemctl restart sshd` to restart the service
- Checked service status with `sudo systemctl status sshd` 
- Verified no configuration errors with `sudo sshd -t`

### Log Location Confusion
Problem: Understanding where SSH logs are stored and how to access them

Troubleshooting Steps:
- Learned that SSH logs appear in both `/var/log/secure` and systemd journal
- Used `sudo journalctl -u sshd` for service-specific logs
- Applied time filters to find recent events: `--since "10 minutes ago"`

## Useful Commands Learned

### SSH Configuration Management
```bash
sudo vi /etc/ssh/sshd_config        # Edit SSH configuration
sudo sshd -t                        # Test SSH configuration syntax
sudo systemctl restart sshd         # Restart SSH service
sudo systemctl status sshd          # Check SSH service status
```

### SSH Security Testing
```bash
ssh root@dhcp01.ben.local          # Test root login (should fail)
ssh username@dhcp01.ben.local      # Test regular user login
```

### Log Analysis Commands
```bash
sudo journalctl -u sshd             # View SSH service logs
sudo journalctl -u sshd -f          # Follow SSH logs in real-time
sudo journalctl -u sshd --since "1 hour ago"  # Recent SSH logs
sudo cat /var/log/secure            # View authentication logs
sudo lastb                          # View failed login attempts
```

### User Information Commands
```bash
id root                             # Get root's UID (answer: 0)
cat /etc/passwd | grep root         # View root user entry
getent passwd root                  # Alternative way to view user info
```

## File System Navigation
* SSH Configuration: Located at `/etc/ssh/sshd_config`
* Authentication Logs: Found in `/var/log/secure`
* SystemD Journal: Accessed through the `journalctl` command
* Service Management: Controlled through `systemctl`

## View Command History
```bash
history | grep ssh                  # Find SSH-related commands
history | grep sudo                 # Review administrative commands
```

## Security Considerations

### SSH Security Implications
Advantages of Disabling Root SSH:
* Brute Force Protection: Attackers can't target the known root account
* Audit Trail: Individual user logins provide better accountability  
* Privilege Control: Forces users to authenticate individually, then elevate privileges

Additional SSH Security Measures:
* Key-based Authentication: More secure than passwords
* Port Changes: Move SSH away from the default port 22
* User Restrictions: Limit which users can SSH to the server

### Understanding /var/log/secure vs journalctl -u sshd

`/var/log/secure`:
* Traditional syslog format with plain text entries
* Contains all authentication events (not just SSH)
* Includes sudo usage, login attempts, and security events
* Managed by the rsyslog service and rotated by logrotate

`journalctl -u sshd`:
* SystemD structured logging with rich metadata
* SSH service-specific events only
* Binary format with built-in filtering capabilities
* Real-time monitoring with `-f` flag

Key Differences:
* Scope: /var/log/secure covers all auth events; journalctl focuses on SSH only
* Format: Traditional text vs structured binary data
* Filtering: grep/awk vs built-in journalctl filters
* Real-time: tail -f vs journalctl -f

## Root Login Prevention Analysis

### Root's UID and SSH Logic
* Root's User ID: 0 (universal across all Linux systems)

SSH Prevention Logic:
1. Configuration Check: SSH reads `PermitRootLogin no` setting
2. UID Identification: SSH recognizes a connection attempt from UID 0 (root)
3. Preauth Rejection: Connection blocked before password authentication
4. Security Logging: Failed attempt recorded with the prevention reason

Why This Works:
* UID 0 is hardcoded as the root identifier in Linux
* SSH specifically checks for this UID and applies restrictions
* Multiple security layers prevent both configuration and code-level bypasses

## Personal Reflection
This lab was really valuable for understanding SSH security. The most interesting part was seeing how the logs show the exact logic SSH uses to block root access. Understanding that the root is always UID 0 and that SSH specifically watches for this helps me understand how Linux security works at a fundamental level. Testing the failed login and then analyzing the logs reinforced how important it is to verify security changes actually work. The difference between the traditional /var/log/secure and the systemd journal logs was also helpful for understanding modern Linux logging approaches. 