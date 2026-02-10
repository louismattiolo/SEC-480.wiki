# SYS-480 Milestone 2.2 - vCenter Deployment Guide

## Overview

This milestone covers deploying VMware vCenter Server Appliance (VCSA) 8.0, creating a datacenter, and adding your ESXi host. The installation is performed from your Xubuntu management box (MGMT1/xubuntu-wan).


## Part 1: Preparatory Steps

### 1.1 Configure DNS on Xubuntu-WAN (MGMT1)

Update your network configuration to use the Domain Controller as DNS:

```bash
# Edit netplan configuration (adjust filename as needed)
sudo nano /etc/netplan/01-netcfg.yaml
```

Example configuration:
```yaml
network:
  version: 2
  ethernets:
    ens160:  # adjust interface name as needed
      addresses:
        - 10.0.17.100/24
      gateway4: 10.0.17.2
      nameservers:
        addresses:
          - 10.0.17.4
        search:
          - yourname.local
```

Apply the changes:
```bash
sudo netplan apply
```

Verify DNS configuration:
```bash
# Check resolv.conf
cat /etc/resolv.conf

# Test DNS resolution
nslookup vcenter.yourname.local
nslookup dc1.yourname.local
```

### 1.2 Add ESXi Host to /etc/hosts

Add an entry for your ESXi host to ensure proper resolution:

```bash
sudo nano /etc/hosts
```

Add the following line (replace with your actual ESXi IP and hostname):
```
10.0.17.X    superX.yourname.local    superX
```

Verify:
```bash
ping superX.yourname.local
nslookup superX.yourname.local
```


### 1.4 Configure NTP on ESXi Host

Time synchronization is **critical** for vCenter deployment.

1. Access ESXi web interface: `https://your-esxi-ip/ui`
2. Navigate to: **Host → Manage → System → Time & Date**
3. Click **Edit NTP Settings**
4. Set NTP Server: `pool.ntp.org`
5. Set NTP Service Startup Policy: **Start and stop with host**
6. Navigate to: **Host → Manage → Services**
7. Find **ntpd** service
8. Ensure it is **Running**
9. If not running, select it and click **Start**

Alternatively, via SSH to ESXi:
```bash
# Enable SSH on ESXi first, then:
ssh root@your-esxi-ip

# Configure NTP
esxcli system ntp set --server=pool.ntp.org

# Enable NTP service
esxcli system ntp set --enabled=true

# Verify NTP status
esxcli system ntp get
```


## Part 2: Download VCSA ISO to Datastore

### 2.1 Locate the VCSA ISO

The vCenter Server Appliance ISO should be available in the cybershare drive.

### 2.2 Upload to ESXi Datastore

**Option A: Via ESXi Web Interface**
1. Log into ESXi web UI: `https://your-esxi-ip/ui`
2. Navigate to **Storage → Datastore browser**
3. Select your datastore
4. Click **Upload** and select the VCSA ISO


---

## Part 3: Mount VCSA ISO on Xubuntu-WAN

### 3.1 Attach ISO to Xubuntu-WAN VM

1. In ESXi web interface, select the **xubuntu-wan** VM
2. Click **Edit settings**
3. Find the **CD/DVD Drive**
4. Select **Datastore ISO file**
5. Browse to the VCSA ISO location
6. Ensure **Connect** checkbox is checked
7. Click **Save**

### 3.2 Mount the ISO in Linux

```bash
# Create mount point if it doesn't exist
sudo mkdir -p /media/vcsa

# Mount the CD-ROM
sudo mount /dev/cdrom /media/vcsa

# Verify mount
ls /media/vcsa
```

You should see the VCSA installer contents, including:
- `vcsa-ui-installer/`
- `vcsa-cli-installer/`
- Various other directories and files

---


## Part 4: Run the vCenter Installer

### 4.1 Navigate to the Installer

```bash
# Navigate to the Linux GUI installer directory
cd /media/vcsa/vcsa-ui-installer/lin64

# List contents to verify
ls -la
```

### 4.2 Launch the Installer

```bash
# Run the installer (requires GUI/desktop environment)
./installer
```

>  **Note**: The installer requires a graphical environment. Run this from the Xubuntu desktop, not over SSH.

If you get permission errors:
```bash
chmod +x ./installer
./installer
```

## Part 5: vCenter Installation - Stage 1

> **Time Estimate**: 10-20 minutes after configuration

### 5.1 Installation Type

1. Select **Install** (new vCenter Server installation)
2. Accept the license agreement
3. Click **Next**

### 5.2 Appliance Deployment Target

| Field | Value |
|-------|-------|
| ESXi host or vCenter | Your ESXi IP (e.g., 10.0.17.X) |
| HTTPS port | 443 |
| User name | root |
| Password | Your ESXi root password |

4. Accept the certificate warning

### 5.3 Appliance VM Settings

| Field | Value |
|-------|-------|
| VM name | vcenter (or vcsa) |
| Root password | Set a strong password |

>  **CRITICAL**: Document this password! It cannot be recovered.

### 5.4 Deployment Size

For a lab environment, select:
- **Deployment size**: Tiny (suitable for up to 10 hosts)
- **Storage size**: Default

### 5.5 Datastore Selection

| Setting | Value |
|---------|-------|
| Datastore | Select your datastore |
| Enable Thin Disk Mode |  **YES - REQUIRED** |

>  **Important**: Always select **Thin Disk Mode** to save storage space.

### 5.6 Network Configuration

| Field | Value |
|-------|-------|
| Network | Your management network (480-WAN) |
| IP version | IPv4 |
| IP assignment | Static |
| FQDN | vcenter.yourname.local |
| IP address | 10.0.17.3 |
| Subnet mask | 255.255.255.0 |
| Gateway | 10.0.17.2 |
| DNS servers | 10.0.17.4 |

### 5.7 Complete Stage 1

1. Review the configuration summary
2. Click **Finish** to begin deployment
3. Wait for Stage 1 to complete (10-20 minutes)

> **This is a good time for a break!**

---

## Part 6: vCenter Installation - Stage 2

> **Time Estimate**: 10-20 minutes after configuration

Stage 2 configures the vCenter services.

### 6.1 Appliance Configuration

Click **Next** to continue to Stage 2 setup.

### 6.2 Time Synchronization

| Setting | Value |
|---------|-------|
| Time sync mode | Synchronize with NTP servers |
| NTP servers | pool.ntp.org |

Or select: **Synchronize with ESXi host**

### 6.3 SSO Configuration

| Field | Value |
|-------|-------|
| SSO domain name | vsphere.local |
| SSO username | administrator |
| SSO password | Set a strong password |

>  **CRITICAL**: Document this password! Default login will be: `administrator@vsphere.local`

You can use the same password as the root password for simplicity, but document both.

### 6.4 CEIP (Customer Experience Improvement Program)

- Optional: You can uncheck this for lab environments

### 6.5 Complete Stage 2

1. Review the configuration
2. Click **Finish** to begin Stage 2 setup
3. Wait for completion (10-20 minutes)

> **Another break opportunity!**
<img width="786" height="638" alt="image" src="https://github.com/user-attachments/assets/2c7babf8-7de4-46f4-aa97-321ac9d7ab0a" />

---

## Part 7: Access vCenter Web Interface

### 7.1 Access the vSphere Client

Once installation completes, access vCenter at:

```
https://vcenter.yourname.local/ui
```
<img width="775" height="602" alt="image" src="https://github.com/user-attachments/assets/0d4f7825-0b0c-40ce-873e-838d80ac1fa3" />


### 7.2 Login Credentials

| Field | Value |
|-------|-------|
| Username | administrator@vsphere.local |
| Password | Your SSO password from Stage 2 |

---

## Part 8: Create Datacenter

<img width="325" height="415" alt="image" src="https://github.com/user-attachments/assets/a1df8217-9c53-43cd-b803-59b0582d9025" />

Connect with your login and your IP

Finalized Install should look like this 

<img width="793" height="514" alt="image" src="https://github.com/user-attachments/assets/a4db0e01-eecc-4399-81b5-7042b4e31a33" />




