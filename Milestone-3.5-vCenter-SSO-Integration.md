# SYS-480 Milestone 3.5 - vCenter SSO Integration

## Overview

This milestone covers joining vCenter Server to an Active Directory domain and configuring Single Sign-On (SSO) to allow domain users to authenticate to vSphere.

---

## Part 1: Configure NTP Time Synchronization

Time synchronization between vCenter and the Domain Controller is critical for domain join operations. Kerberos authentication will fail if clocks are more than 5 minutes apart.
<details>
<summary><h5>Why NTP Matters for Active Directory</h5></summary>

Active Directory relies on Kerberos for authentication. Kerberos tickets include timestamps to prevent replay attacks, and by default, the maximum allowed time skew is 5 minutes. If vCenter and the Domain Controller clocks drift apart, domain authentication will fail with cryptic errors.

### Understanding NTP Pool Servers

The NTP Pool Project (`pool.ntp.org`) is a cluster of volunteer-operated time servers distributed globally. When you query `pool.ntp.org`, DNS returns a random server from the pool.

**Why use numbered pools (0, 1, 2, 3)?**

| Server | Behavior |
|--------|----------|
| `pool.ntp.org` | Single DNS entry, returns one random server via round-robin |
| `0.pool.ntp.org` | Separate pool zone with its own set of servers |
| `1.pool.ntp.org` | Different pool zone, independent from 0 |
| `2.pool.ntp.org` | Another independent pool zone |
| `3.pool.ntp.org` | Another independent pool zone |

By specifying multiple numbered pools (`0.pool.ntp.org` and `1.pool.ntp.org`), you get:

- **Explicit redundancy** - If all servers in pool 0 are unreachable, the system falls back to pool 1
- **Better failover** - Each pool zone resolves to different physical servers
- **Load distribution** - Requests are spread across multiple pool zones

Using just `pool.ntp.org` relies on DNS round-robin, which works but doesn't guarantee you'll get different servers on retry if one fails.

</details>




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

## Part 3: Reboot vCenter Server

The domain join requires a reboot to take effect.

1. Open a new browser tab
2. Navigate to VAMI: `https://vcenter.louis.local:5480`
   - **Important:** Use `https://` not `http://`
3. Login with `root` credentials
4. Click **Actions** (top right corner)
5. Select **Reboot**
6. Confirm the reboot

<img width="1356" height="706" alt="image" src="https://github.com/user-attachments/assets/a896f547-618c-47d3-90e4-91c969005dff" />


Wait 5-10 minutes for all vCenter services to restart. You can monitor by refreshing the vSphere Client login page until it becomes available.

---

## Part 4: Add Active Directory Identity Source

After vCenter reboots:

1. Log back into vSphere Client as `Administrator@VSPHERE.LOCAL`
2. Navigate to **Menu → Administration → Single Sign-On → Configuration**
3. Verify **Active Directory Domain** shows `louis.local` as joined
4. Click the **Identity Sources** tab
5. Click **ADD**
6. Select **Active Directory (Integrated Windows Authentication)**
7. Enter Domain name: `louis.local`
8. Select **Use machine account**
9. Click **ADD**

<img width="1433" height="719" alt="image" src="https://github.com/user-attachments/assets/97dcbcde-de79-4312-b417-049a4575f646" />

---

## Part 5: Add Domain Admins to vCenter Administrators Group

1. Navigate to **Single Sign-On → Users and Groups**
2. Click the **Groups** tab
3. Click on the **Administrators** group
4. Click **ADD MEMBERS**
5. **Change the domain dropdown** from `vsphere.local` to `louis.local`
6. In the Search box, type `Domain Admins`
7. Select the **Domain Admins** group from results
8. Click **SAVE**

<img width="1136" height="868" alt="image" src="https://github.com/user-attachments/assets/9060a936-2675-43d3-b924-33d543c38b97" />

<img width="849" height="671" alt="image" src="https://github.com/user-attachments/assets/9fdb95e0-c922-4a61-9b08-b80bb1ddd0e2" />



---

## Part 6: Verify Domain Login

1. Log out of vSphere Client (click username in top-right → Log out)
2. Log back in with domain credentials:
   - Username: `louis-adm@louis.local`
   - Password: *AD password*
3. Verify the top-right corner displays `louis-adm@LOUIS.LOCAL`

<img width="1387" height="697" alt="image" src="https://github.com/user-attachments/assets/26a16ebb-6054-4768-bc45-2801d1db1c3f" />

---


## Troubleshooting

### Domain Join Fails

- Verify NTP time sync (clocks within 5 minutes)
- Check DNS resolution: `nslookup louis.local` from vCenter
- Verify domain admin credentials are correct
- Check network connectivity to Domain Controller

### Identity Source Won't Add

- Ensure vCenter is joined to the domain first
- Reboot vCenter after domain join
- Verify the domain join status shows connected

### Can't Login with Domain Account

- Verify Domain Admins was added to Administrators group
- Ensure you selected `louis.local` domain when adding members
- Try full UPN format: `louis-adm@louis.local`

---
The good stuff

- [VMware vCenter SSO Documentation](https://docs.vmware.com/en/VMware-vSphere/index.html)
- [Windows Time Service Commands](https://docs.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
