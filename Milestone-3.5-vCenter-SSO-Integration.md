# SYS-480 Milestone 3.5 - vCenter SSO Integration

## Overview

This milestone covers joining vCenter Server to an Active Directory domain and configuring Single Sign-On (SSO) to allow domain users to authenticate to vSphere.

---

## Part 1: Configure NTP Time Synchronization

Time synchronization between vCenter and the Domain Controller is critical for domain join operations. Kerberos authentication will fail if clocks are more than 5 minutes apart.

### On Windows Server (Domain Controller)

Open PowerShell as Administrator and run:

```powershell
# Check current time source
w32tm /query /source

# Configure manual NTP peers for redundancy
w32tm /config /manualpeerlist:"0.pool.ntp.org 1.pool.ntp.org" /syncfromflags:manual /reliable:yes /update

# Restart the Windows Time service
Restart-Service w32time

# Force immediate synchronization
w32tm /resync /force

# Verify configuration
w32tm /query /status
```

### On vCenter (VAMI)

1. Navigate to `https://vcenter.louis.local:5480`
2. Login with `root` credentials
3. Click **Time** in the left navigation menu
4. Set **Time Synchronization Mode** to **NTP**
5. Enter `pool.ntp.org` as the NTP server
6. Click **Save**
7. Verify the time matches the Domain Controller
<img width="833" height="165" alt="image" src="https://github.com/user-attachments/assets/9ae68625-06c2-4260-bc7e-51eb8f224da7" />

---

## Part 2: Join vCenter to Active Directory Domain

### Access the Domain Join Settings

1. Log into vSphere Client: `https://vcenter.louis.local`
2. Login as `Administrator@VSPHERE.LOCAL`
3. Navigate to **Menu → Administration**
4. Expand **Single Sign-On** in the left panel
5. Click **Configuration**

<img width="715" height="735" alt="image" src="https://github.com/user-attachments/assets/3d9937fc-21e3-4cc0-8922-da058c2875fb" />

6. Click **Active Directory Domain** tab
<img width="1353" height="648" alt="image" src="https://github.com/user-attachments/assets/6c731c9a-5bbf-4b5b-a58f-85c37b38ec1f" />

7. Click **JOIN AD**
<img width="787" height="501" alt="image" src="https://github.com/user-attachments/assets/fcea28e1-43bb-45e2-b9b5-0cb0d1fbbe94" />


### Enter Domain Join Credentials

In the Join Active Directory Domain dialog:

| Field | Value |
|-------|-------|
| Domain | `louis.local` |
| Organization Unit | *(leave blank)* |
| Username | `administrator@louis.local` |
| Password | *AD administrator password* |

Click **JOIN**

---





