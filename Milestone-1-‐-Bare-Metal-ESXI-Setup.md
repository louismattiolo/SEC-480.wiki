## Overview
For this lab we were given our own physical server and had to install ESXI 8.x along with deploying some basic services. This guide documents the complete setup of a virtualized network lab environment on ESXi, including:

| Component | Details |
|-----------|---------|
| **Hypervisor** | ESXi 8.0 on SuperMicro server  |
| **Firewall** | VyOS routing between WAN and LAN |
| **Workstation** | Xubuntu desktop on internal network |
| **WAN Network** | 192.168.3.0/24 (CYBER.LOCAL) |
| **LAN Network** | 10.0.17.0/24 (480-internal) |

## Network Diagram

<img width="622" height="508" alt="image" src="https://github.com/user-attachments/assets/c667d6ef-aa4b-439f-bc93-3edd2a201a4f" />


<details>
<summary><h2>Installing ESXI</h2></summary>

1. To start grab the ESXI installer iso from the cyber.local file share
<br>
2. Download RUFUS and create a USB installer stick with the ISO file. Once RUFUS has completed creating the USB be sure to eject it and then plug the USB into your server
<br>
<br>

3. Next head over to your servers ip address. Click Remote Control > Power Control > Set Power Reset to restart system
<img width="681" height="211" alt="image" src="https://github.com/user-attachments/assets/51b18ca4-f4c1-4eca-8bda-d9603ae6838c" />
<br>
<br>
<img width="655" height="374" alt="image" src="https://github.com/user-attachments/assets/7aed0a14-a88f-4ac0-8a62-c7c3de79d072" />
<br>

4. Now go back to the Remote Control tab and select IKVM/HTML5 to open your server remotely, from here the install is like any other press F11 to get into the boot menu and select the USB as your boot device. ESXI will guide you through most the install. 

5. Once completed it will ask you to select your storage device and make a root password. After all that is done press enter to reboot and ESXI should be ready to go. 

</details>

<details>
<summary><h2>Network Adapters</h2></summary>

After the install you are going to need to set up the network adapters. <br>
<br>

1. You should be presented with a page like this 
<img width="1024" height="340" alt="image" src="https://github.com/user-attachments/assets/48f0c198-0dce-4137-946c-ead895ef57c4" />
<br>

2. Go to Configure Network Management > Network Adapters 
<img width="300" height="130" alt="image" src="https://github.com/user-attachments/assets/5e754c7d-5aeb-4a0e-b78e-263e01d3481e" />

3. Select the vmnic that says "connected" ensure that there is an X next to it meaning it has been selected. 

4. Next configure the management network as per the IPs assigned to us in class for the ESXI UI. Change hostname and restart. 

</details>

<details>
<summary><h2>ESXI UI</h2></summary>

Now you should be able to access your ESXI UI from your assigned IP address and login with the username and password created. 

## Create a New Datastore (Second Hard Drive)

1. In **Storage**, click **New datastore**
2. Select **Create new VMFS datastore** → **Next**
3. Select the second disk (e.g., the Micron drive)
4. Name it: `datastore2-<hostname>`
5. Click **Next** → **Next** → **Finish**

### Create an ISOs Directory

1. Select your new datastore (`datastore2-<hostname>`)
2. Click **Datastore browser**
3. Click **Create directory**
4. Name it: `isos`
5. Now upload the vyos iso and ubuntu iso for our VM's

## Create a Virtual Switch

1. Navigate to **Networking** in the left sidebar
2. Go to the **Virtual switches** tab
3. Click **Add standard virtual switch**
4. Name it: `480-WAN` (or your desired name)
5. **Remove the uplink** (click the X next to the physical adapter) — the uplink will be handled by a virtual firewall/router
6. Click **Add**

### Create a Port Group

1. In **Networking**, go to the **Port groups** tab
2. Click **Add port group**
3. Configure:
   - **Name:** `480-WAN`
   - **Virtual switch:** Select `480-WAN`
4. Click **Add**

</details>

<details>
<summary><h2>VyOS Firewall Setup in ESXi<h2></summary>

## Create a New VM

1. Navigate to **Virtual Machines** in the ESXi web UI
2. Click **Create / Register VM**
3. Select **Create a new virtual machine** → **Next**
4. Configure basic settings:
   - **Name:** `480-fw` (or your preferred name)
   - **Compatibility:** ESXi 7.0 (use lowest common denominator for portability)
   - **Guest OS Family:** Linux
   - **Guest OS Version:** Debian 10 (64-bit)
5. **Select storage:** Choose `datastore2-<hostname>` (avoid storing VMs on the ESXi boot drive)
6. Click **Next**

## Customize VM Hardware

1. **Add a second network adapter:**
   - Click **Add network adapter**
   - (Note: Nothing visibly changes—just click once)

2. **Adjust resources:**
   - **Memory:** Reduce to 1-2 GB (VyOS is lightweight)
   - **Hard disk:** Reduce to 8 GB
   - **Disk Provisioning:** Select **Thin provisioned** (only uses space as needed)

3. **Configure network adapters:**
   - **Network Adapter 1:** `VM Network` (WAN - connects to physical network)
   - **Network Adapter 2:** `480-WAN` (LAN - internal virtual network)

4. **Attach the VyOS ISO:**
   - **CD/DVD Drive 1:** Select **Datastore ISO file**
   - Browse to `datastore2-<hostname>/isos/` and select the VyOS ISO
   - Ensure **Connect at power on** is checked

5. Click **Next** → **Finish**


<details>
<summary><h2>Install VyOS</h2></summary>

### Boot and Login

1. Power on the VM
2. Open the console (right-click → **Open console in new tab**)
3. Wait for VyOS to boot to the login prompt
4. Login with default credentials:
   - **Username:** `vyos`
   - **Password:** `vyos`

### Run the Installer

```bash
install image
```

5. Answer the prompts:
   - Confirm installation: `yes`
   - Select the disk (accept default)
   - Set image name (accept default)
   - Set a **generic password** (e.g., `vyos`) — use production passwords on clones later
   - Confirm and wait for installation to complete

6. Reboot when prompted:

```bash
reboot
```

---

## Base Image Configuration

> **Important:** On first boot, VyOS writes hardware MAC addresses into the config. These must be removed before cloning to avoid duplicate Layer 2 addresses.

### Login and Enter Configuration Mode

```bash
vyos
vyos
configure
```

### Remove Hardware IDs

```bash
show interfaces
delete interfaces ethernet eth0 hw-id
delete interfaces ethernet eth1 hw-id
commit
save
```

### Enable DHCP on eth0 (for initial connectivity)

```bash
set interfaces ethernet eth0 address dhcp
commit
save
```

### Enable SSH

```bash
set service ssh listen-address 0.0.0.0
commit
save
```

### Exit and Power Off

```bash
exit
poweroff
```

</details>

</details>


<details> 
<summary><h2>Vyos Configs</h2></summary>


## Interfaces
```bash
set interfaces ethernet eth0 address 10.0.17.2/24
set interfaces ethernet eth1 address 192.168.3.30/24
```

## Routing
```bash
set protocols static route 0.0.0.0/0 next-hop 192.168.3.250
```

## NAT
```bash
set nat source rule 10 outbound-interface eth1
set nat source rule 10 source address 10.0.17.0/24
set nat source rule 10 translation address masquerade
```

## DNS
```bash
set system name-server 192.168.4.4
set system name-server 192.168.4.5
set service dns forwarding listen-address 10.0.17.2
set service dns forwarding name-server 192.168.4.4
set service dns forwarding name-server 192.168.4.5
set service dns forwarding allow-from 0.0.0.0/0
```

## Firewall Zones
```bash
set firewall zone LAN interface eth0
set firewall zone WAN interface eth1
set firewall zone LAN from WAN firewall name WAN-TO-LAN
set firewall zone WAN from LAN firewall name LAN-TO-WAN
set firewall interface eth0 local name LAN-LOCAL
set firewall interface eth1 local name WAN-LOCAL
set firewall name LAN-TO-WAN default-action accept
set firewall name WAN-TO-LAN default-action accept
set firewall name LAN-LOCAL default-action accept
set firewall name WAN-LOCAL default-action accept
```

</details>


<details>

<summary><h2>Ubuntu Install <h2></summary>

## Create the VM

1. Navigate to **Virtual Machines** → **Create / Register VM**
2. Configure settings:
   - **Name:** `xubuntu-wan`
   - **Compatibility:** ESXi 7.0
   - **Guest OS:** Linux - Ubuntu 64-bit
   - **Datastore:** `datastore2-<hostname>`
3. Customize hardware:
   - **CPU:** 2 cores
   - **RAM:** 3 GB (increase to 4-5 GB later if needed)
   - **Hard Disk:** 30 GB, thin provisioned
   - **Network:** `VM Network` (for initial install/updates)
   - **CD/DVD:** Datastore ISO → select `xubuntu.iso`, connect at power on
4. Power on and open console

---

## Install Xubuntu

1. Boot from ISO and select **Install Xubuntu**
2. Choose **Minimal installation** (no need for LibreOffice, etc.)
3. Create a generic user:
   - **Username:** `champuser`
   - **Password:** `champuser` (generic - change later)
4. Complete installation and reboot

---

## Run Base Image Script

This script prepares the VM for cloning by removing unique identifiers.

1. Log in as `champuser`
2. Open terminal and download the script:
```bash
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh
chmod +x ubuntu-desktop.sh
sudo ./ubuntu-desktop.sh
```

> **What the script does:**
> - Installs `openssh-server`
> - Removes old SSH host keys
> - Clears MAC addresses from udev rules
> - Truncates `/etc/machine-id` (prevents DHCP ID conflicts on clones)
> - Cleans apt cache
> - Disables automatic updates
> - Optionally installs Chrome Remote Desktop


3. After script completes, clean up and shut down:
```bash
rm baseimage.sh
sudo shutdown -h now
```

---

## Prepare Base Snapshot

1. Edit VM settings:
   - **CD/DVD:** Change to **Host device** (removes ISO)
2. Wait for VM to fully power off
3. Right-click VM → **Snapshots** → **Take snapshot**
   - **Name:** `base`
   - **Capture memory:** Unchecked
4. Click **Create**


</details>

<details>
<summary><h2>Ubuntu Configs<h2></summary>

---

## Create Production User

1. Log in as `champuser`
2. Create a new named sudo user:
```bash
sudo adduser yourname
sudo usermod -aG sudo yourname
```
3. Log out and log in as the new user
4. Delete the generic user:
```bash
sudo deluser --remove-home champuser
```

---

## Configure IP

Set up routing through vyos 

1. Open **Terminal** → ``cd /etc/netplan``
2. ``sudo nano 01-network-manager-all.yaml``
3. Configure your netplan 
4. Once done ``sudo netplan apply``
<img width="667" height="466" alt="image" src="https://github.com/user-attachments/assets/b451e858-a930-4552-b24b-3c6dc262d2b6" />



---

## Set Hostname

```bash
sudo hostnamectl set-hostname xubuntu-wan
```

---

## Verify Connectivity

### Check IP Address
```bash
ip a
```
Expected: `10.0.17.100/24` on the ethernet interface

### Check User
```bash
id
```
Expected: Your named user with sudo group

### Check Hostname
```bash
hostname
```
Expected: `xubuntu-wan`

### Test Internet Access
```bash
ping google.com
```

### Browse to a Website
Open Firefox/Chrome and navigate to `https://champlain.edu`

### Trace the Route
```bash
tracepath champlain.edu
```

annnnnndddd done
</details>