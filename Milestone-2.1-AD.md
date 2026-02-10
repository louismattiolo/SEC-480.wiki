# SYS-480 Milestone 2.1 - Active Directory Setup Guide

## Overview

This milestone covers creating a sysprepped Windows Server 2019 baseline and configuring it as a Domain Controller (DC1) with AD DS, DNS, and DHCP services. All AD configuration must be done remotely via PowerShell/SSH from your Xubuntu management box.


## Part 1: Creating the Windows Server 2019 Baseline

### 1.1 Prepare the ISO

Pull the Windows Server 2019 ISO to your ESXi datastore:
- Source: `X:\ISOs\S25\SYS480`

### 1.2 Create the VM in ESXi

| Setting | Value |
|---------|-------|
| CPU | 2 vCPU |
| RAM | 4 GB |
| HDD | 90 GB (**Thin Provision**) |
| Network | VMNet (temporary) |
| Virtualization Security | Disabled |

### 1.3 Install Windows Server 2019

1. Boot from ISO and select **Standard - Desktop Experience**
2. **DO NOT set the admin password** when prompted
3. At the password screen, press `CTRL+SHIFT+F3` to enter **Audit Mode**
4. Close the Sysprep dialogue popup that appears



### 1.4 Initial Configuration (sconfig)

Open PowerShell and run:
```powershell
sconfig
```

Configure the following:
- **Option 5**: Change Windows Updates to **Manual**
- **Option 9**: Set timezone to **Eastern**
- **Option 6**: Install **ALL** updates (requires internet connection)

> ⚠️ **Note**: Updates require multiple reboots. Keep checking for updates until none remain. This can take up to an hour.


### 1.5 Install VMware Tools

1. In ESXi host console: **Cog (top right) → Guest OS → Install VMware Tools**
2. This mounts the installer to the VM
3. Run the installer in the VM and select **Typical** installation
4. Restart when prompted
<img width="424" height="210" alt="image" src="https://github.com/user-attachments/assets/fe18a285-d3a7-4afb-9626-389c763504ed" />

### 1.6 Download and Run the Sysprep Script

Download the sysprep script:
```powershell
# Using Invoke-WebRequest
Invoke-WebRequest -Uri "https://tinyurl.com/480sysprep" -OutFile "C:\sysprep-script.ps1"

# Or using wget alias
wget "https://tinyurl.com/480sysprep" -OutFile "C:\sysprep-script.ps1"
```
**Run each line individually** (don't run as a script):
- Uncomment any commented lines before running
- Skip `Write-Host` lines when running line-by-line
- Power config lines at the end are optional

### 1.7 Run Sysprep

**Reboot first**, then run:
```powershell
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
```

> ⚠️ **Troubleshooting**: If you get "Sysprep tool is already running":
> 1. Close the Sysprep popup window
> 2. Try the command again
> 3. If still failing, reboot, close the popup, and retry

### 1.8 Finalize the Baseline

1. **Shut down** the VM
2. In ESXi VM settings:
   - Remove the CD/ISO
   - Change CDROM to **Host Device** (can remain connected)
   - Verify **no MAC address** is assigned to the network adapter
     - If MAC exists: Remove network adapter → Re-add it
3. Take a snapshot named **"Base"**

---

## Part 2: Domain Controller Configuration (DC1)

### 2.1 Initial Setup (GUI Console)

Start from your **Base** snapshot and configure via the GUI console:

1. Set the **Administrator password**
2. Configure network settings:

| Setting | Value |
|---------|-------|
| Network Segment | 480-WAN |
| IP Address | 10.0.17.4 |
| Subnet Mask | 255.255.255.0 (/24) |
| Default Gateway | 10.0.17.2 (VyOS) |
| DNS Server | 10.0.17.2 (initially) |

### 2.2 Enable SSH for Remote Management

From the GUI console, enable OpenSSH:
```powershell
# Install OpenSSH Server
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

# Start the SSH service
Start-Service sshd

# Set SSH to start automatically
Set-Service -Name sshd -StartupType 'Automatic'

# Confirm firewall rule exists
Get-NetFirewallRule -Name *ssh*
```

## Part 3: Remote Configuration via SSH (from Xubuntu-WAN)

All remaining configuration is done via SSH from your Xubuntu management box.

### 3.1 Connect via SSH

```bash
ssh Administrator@10.0.17.4
```

### 3.2 Rename the Computer

```powershell
# Check current hostname
hostname

# Rename to dc1
Rename-Computer -NewName "dc1" -Restart
```

### 3.3 Install Active Directory Domain Services

Here you can use this script to set up Active Directory I recommend running it line by line 
<summary><h2>Active Directory Script</h2></summary>
<details>

```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

Install-ADDSForest `
    -DomainName "louis.local" `
    -DomainNetBIOSName "louis" `
    -InstallDns:$true `
    -SafeModeAdministratorPassword (ConvertTo-SecureString "YOURPASSWORDHERE" -AsPlainText -Force) `
    -Force:$true

Install-WindowsFeature -Name DNS -IncludeManagementTools

Add-DnsServerPrimaryZone -Name "louis.local" -ReplicationScope "Forest"

Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope "Forest"

Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "louis.local" -IPv4Address "10.0.17.3" -CreatePtr
Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "louis.local" -IPv4Address "10.0.17.2" -CreatePtr
Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "louis.local" -IPv4Address "10.0.17.100" -CreatePtr

Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "dc1.louis.local"

Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0

Enable-NetFirewallRule -DisplayGroup "RDP"

Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name "UserAuthentication" -Value 0

Install-WindowsFeature -Name DHCP -IncludeManagementTools

Add-DhcpServerInDC -DnsName "dc1.louis.local" -IPAddress 10.0.17.4

Set-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\ServerManager\Roles\12' -Name "ConfigurationState" -Value 2


Add-DhcpServerv4Scope `
    -Name "480-WAN Scope" `
    -StartRange 10.0.17.101 `
    -EndRange 10.0.17.150 `
    -SubnetMask 255.255.255.0 `
    -State Active

Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -Router 10.0.17.2
Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -DnsServer 10.0.17.4
Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -DnsDomain "louis.local"
Restart-Service DHCPServer

# Create adm user
New-ADUser `
    -Name "louis-adm" `
    -SamAccountName "louis-adm" `
    -UserPrincipalName "louis-adm@louis.local" `
    -AccountPassword (ConvertTo-SecureString "YOURPASSWORDHERE" -AsPlainText -Force) `
    -Enabled $true `
    -PasswordNeverExpires $true `
    -ChangePasswordAtLogon $false

Add-ADGroupMember -Identity "Domain Admins" -Members "louis-adm"
Add-ADGroupMember -Identity "Enterprise Admins" -Members "louis-adm"
Add-ADGroupMember -Identity "Schema Admins" -Members "louis-adm"
```
</details>
