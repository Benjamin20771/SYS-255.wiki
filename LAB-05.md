# Ben Deyot/SYS255 - Lab 5 ADDS/Group Policy Summary

## Summary
I configured Active Directory Domain Services (AD DS) with organizational units (OUs) and Group Policy Objects (GPOs) to manage user and computer settings across the domain.  The lab covered OU structure creation, user/group management, Group Policy implementation, and policy testing using built-in Windows tools.

## What was Done
- **OU Structure**: Created SYS255 parent OU with child OUs for Accounts, Computers, and Groups
- **User Management**: Created domain users Alice, Bob, and Charlie in SYS255\Accounts OU
- **Security Groups**: Created a custom-desktop global security group with Alice and Bob as members
- **Computer Management**: Moved WKS01 from default Computers container to SYS255\Computers OU
- **User Group Policy**: Created sys255-desktop GPO to remove Recycle Bin for custom-desktop group members
- **Computer Group Policy**: Created DisableLastLogin GPO to hide the last username on the login screen
- **Policy Testing**: Verified policy application using gpresult commands and visual confirmation

## Key Learning Experiences

### Active Directory Organizational Structure
Organizing AD objects into custom OUs instead of using default containers:
- **Custom OU Benefits**: Better organization, targeted policy application, delegation of administration
- **OU Hierarchy**: Parent/child relationships allow inheritance and granular control
- **Object Movement**: Moving computers between OUs changes which policies apply to them
- **Naming Conventions**: Descriptive names like "custom-desktop" clearly indicate group purpose

### Group Policy Management
Understanding the difference between computer and user policies:
- **Computer Policies**: Apply at machine startup, affect all users of that computer
- **User Policies**: Apply at user logon, follow the user regardless of which computer they use
- **Security Filtering**: Control which users/computers receive specific policies
- **Policy Processing**: Computer policies first, then user policies during logon

### Windows Domain Security
Implementing security best practices through Group Policy:
- **Information Disclosure**: Hiding the last username prevents the enumeration of valid accounts
- **User Experience Control**: Removing desktop icons can prevent accidental file deletion
- **Least Privilege**: Applying policies only to users/computers that need them
- **Centralized Management**: One policy change affects all targeted systems instantly

## Major Troubleshooting Challenges

### Policy Application Timing
**Problem**: Policies didn't take effect immediately after creation

**Troubleshooting Steps**:
- Used `gpupdate /force` to trigger immediate policy refresh
- Checked `gpresult /r` to verify user policy application
- Used `gpresult /scope computer /r` to verify computer policy application
- Logged off and back on to ensure user policies processed

**Solution**: Group Policy has natural refresh intervals (90-120 minutes), but can be forced for testing

## Useful Commands Learned

### Group Policy Management
- **Force policy update**: `gpupdate /force`
- **View user policies**: `gpresult /r`
- **View computer policies**: `gpresult /scope computer /r`
- **Detailed policy info**: `gpresult /scope user /v` or `gpresult /scope computer /v`

### Active Directory PowerShell (if needed)
- **Get AD user info**: `Get-ADUser alice -Properties *`
- **Get group members**: `Get-ADGroupMember "custom-desktop"`
- **Force AD replication**: `repadmin /syncall /AdeP`

## Security Considerations

### Group Policy Security Implications
**Advantages**:
- **Centralized Control**: Manage thousands of computers from a single location
- **Consistency**: Ensure all systems have the same security baseline
- **Compliance**: Enforce regulatory requirements across the organization
- **Rapid Response**: Quickly deploy security changes domain-wide

**Disadvantages**:
- **Single Point of Failure**: If the domain controller fails, policy updates stop
- **Complexity**: Misconfigured policies can break user productivity
- **Privilege Escalation**: Domain admins have complete control over all systems
- **Performance Impact**: Too many policies can slow system startup/logon

### Active Directory Security Best Practices
- **Principle of Least Privilege**: Only grant necessary permissions
- **Regular Auditing**: Monitor who has administrative access
- **Secure Default Settings**: Use Default Domain Policy for baseline security
- **Delegation**: Use OUs to delegate administration without full domain admin rights

## Network Architecture After Lab 5

```
Internet
    ↕
fw01-ben (10.0.17.x WAN / 10.0.5.2 LAN) ← pfSense Firewall
    ↕
Domain: ben. local
    ↕
ad01-ben (10.0.5.5) ← Domain Controller
│   ├─ ADDS Role (Domain Services)
│   ├─ DNS Server Role
│   ├─ Group Policy Management
│   └─ SYS255 OU Structure
    ↕
wks01-ben (DHCP assigned) ← Windows 10/11 Client
│   ├─ Receives Computer Policies (DisableLastLogin)
│   ├─ User-specific Policies (sys255-desktop for Alice/Bob)
│   └─ Located in SYS255\Computers OU
    ↕
dhcp01-ben (10.0.5.3) ← Rocky Linux DHCP Server
    ├─ DHCP Service (Range: 10.0.5.101-125)
    ├─ SSH Access from Windows clients
    └─ Integrated with Windows DNS
```

### Domain Structure Detail:
```
ben. local (Domain)
├─ Default Domain Policy
├─ Domain Controllers OU
│   └─ ad01-ben
├─ SYS255 OU
│   ├─ Accounts OU
│   │   ├─ Alice (member of custom-desktop)
│   │   ├─ Bob (member of custom-desktop)
│   │   └─ Charlie (not in custom-desktop)
│   ├─ Computers OU
│   │   └─ WKS01-ben (receives DisableLastLogin policy)
│   ├─ Groups OU
│   │   └─ custom-desktop (Global Security Group)
│   ├─ sys255-desktop GPO (User Policy)
│   └─ DisableLastLogin GPO (Computer Policy)
└─ Users OU
    ├Benen. deyot-adm (Domain Admin)
    └─ Ben. deyot (Standard User)
```

## Assessment Preparation Plan

### Critical Infrastructure Components

#### 1. pfSense Firewall (fw01-ben)
- **WAN Interface**: 10.0.17.x/24 (assigned from Canvas)
- **LAN Interface**: 10.0.5.2/24
- **Services**: Gateway, DNS forwarding, firewall rules
- **Configuration**: 
  - Hostname: fw01-ben
  - Domain: ben. local
  - Primary DNS: 8.8.8.8
  - Uncheck "Block private networks from entering via WAN"

#### 2. Windows Server (ad01-ben)
- **IP Address**: 10.0.5.5/24
- **Services**: ADDS, DNS Server
- **Domain**: ben.local
- **DNS Records**: 
  - fw01-ben → 10.0.5.2
  - ad01-ben → 10.0.5.5
  - dhcp01-ben → 10.0.5.3
  - wks01-ben → DHCP assigned
- **Users**:
  -Benn. deyot-adm (Domain Admin)
  - Ben. deyot (Standard User)
  - Alice, Bob, Charlie (SYS255\Accounts)

#### 3. Rocky Linux DHCP Server (dhcp01-ben)
- **IP Address**: 10.0.5.3/24
- **Services**: DHCP Server, SSH
- **DHCP Configuration**:
  - Range: 10.0.5.101-10.0.5.125
  - Domain: ben. local
  - DNS: 10.0.5.5
  - Gateway: 10.0.5.2
- **Users**: ben (wheel group), champuser

#### 4. Windows Client (wks01-ben)
- **IP Assignment**: DHCP (10.0.5.101-125 range)
- **Domain Status**: Joined to ben.local
- **Local Admin**: ben-loc
- **OU Location**: SYS255\Computers

### Step-by-Step Recreation Plan (if needed)

#### Phase 1: Infrastructure Setup 
1. **Deploy pfSense VM** 
   - Configure WAN/LAN interfaces
   - Set static IPs and DNS
   - Complete initial wizard

2. **Deploy Windows Server VM** 
   - Set static IP 10.0.5.5/24
   - Install the ADDS role
   - Promote to domain controller (ben.local)

3. **Deploy Rocky Linux VM** 
   - Configure static IP 10.0.5.3/24
   - Install the DHCP server package
   - Configure basic networking

#### Phase 2: Service Configuration 
1. **DNS Configuration** 
   - Create forward/reverse lookup zones
   - Add A and PTR records for all hosts

2. **DHCP Configuration** 
   - Configure dhcpd.conf with proper scope
   - Start and enable the DHCP service
   - Configure firewall rules

3. **Domain Integration** 
   - Join wks01-ben to domain
   - Create domain user accounts
   - Test authentication

#### Phase 3: Active Directory Structure 
1. **OU Creation** 
   - Create SYS255 parent OU
   - Create child OUs: Accounts, Computers, Groups
   - Move wks01-ben to SYS255\Computers

2. **User/Group Management** 
   - Create Alice, Bob, and Charlie in SYS255\Accounts
   - Create a custom desktop security group
   - Add Alice and Bob to the group

3. **Group Policy Implementation** 
   - Create sys255-desktop user GPO
   - Create DisableLastLogin computer GPO
   - Configure security filtering

#### Phase 4: Testing and Verification 
1. **Policy Testing**
   - Login as Alice - verify no Recycle Bin
   - Run gpresult commands
   - Test login screen changes

2. **Network Connectivity**
   - Verify DHCP assignment to wks01-ben
   - Test DNS resolution
   - Confirm SSH access to dhcp01-ben

### Critical Configuration Details to Remember

#### pfSense Settings
- WAN: DHCP from 10.0.17.x network
- LAN: 10.0.5.2/24
- Domain: ben. local
- DNS: 8.8.8.8

#### Windows Server (ad01-ben)
- IP: 10.0.5.5/24, Gateway: 10.0.5.2, DNS: 127.0.0.1
- Domain: ben. local
- DSRM Password: [memorable password]

#### DHCP Server Configuration
```
default-lease-time 600;
max-lease-time 7200;
authoritative;

subnet 10.0.5.0 netmask 255.255.255.0 {
    range 10.0.5.101 10.0.5.125;
    option domain-name "ben.local";
    option domain-name-servers 10.0.5.5;
    option routers 10.0.5.2;
    option broadcast-address 10.0.5.255;
}
```

#### Group Policy Paths
- **Recycle Bin Removal**: User Configuration → Administrative Templates → Desktop → "Remove Recycle Bin icon from desktop"
- **Last Login Disable**: Computer Configuration → Administrative Templates → System → Logon → "Do not display last user name"

### Troubleshooting Checklist
- [ ] All VMs have correct network assignments
- [ ] Static IPs configured correctly
- [ ] DNS resolution working between all hosts
- [ ] DHCP service running and assigning IPs
- [ ] Domain authentication functional
- [ ] Group Policy applying correctly
- [ ] All required users and groups created
- [ ] OU structure matches requirements

### Time Management Strategy
- **Buffer Time**: 15 minutes for troubleshooting
- **Critical Path**: Infrastructure → Services → AD Structure → Testing
- **Parallel Tasks**: While AD replication occurs, configure DHCP
- **Verification**: Test each component before moving to the next phase

## Personal Reflection
This lab experience involves enterprise network administration, integrating multiple platforms and services. 

The Group Policy implementation is nice to know, demonstrating how centralized management scales across organizations. Understanding security filtering and OU structure is crucial for proper enterprise AD management.

For the assessment, I feel confident about the overall architecture but need to focus on the specific configuration details and proper timing of each phase. 