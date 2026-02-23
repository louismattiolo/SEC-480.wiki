<html><body>
<!--StartFragment--><html><head></head><body><h1>SYS-480 | Milestone 4 - PowerCLI and Linked Clones</h1>

## Overview

This milestone covers installing PowerShell and PowerCLI on the xubuntu-wan management box, organizing the vCenter VM inventory into folders, extracting base VMs from DC1, VyOS, and Xubuntu using PowerCLI snapshot extraction, building an Ubuntu 22.04 Server base VM, and creating linked clones for production use.

## Step 1 — Install Dependencies on xubuntu-wan

### Ansible Dependencies

```bash
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```

Disable host key checking:

```bash
cat >> ~/.ansible.cfg << EOF
[defaults]
host_key_checking = false
EOF
```

### Install PowerShell via Snap

> If you just installed snapd, log out and back in first so it's added to PATH.

```bash
sudo snap install powershell --classic
pwsh
```

Verify install inside pwsh:

```powershell
Write-Host $PSVersionTable
```

### Install PowerCLI Libraries

Run the following inside `pwsh`:

```powershell
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

### Other Useful Tools

```bash
sudo apt install remmina onboard
sudo snap install code --classic
```

> VSCode requires 4GiB RAM or more. `onboard` is useful for sending function keys (e.g. F2) to the vCenter console.

### Test Connectivity to vCenter

```powershell
pwsh
$vserver = "vcenter.yourname.local"
Connect-VIServer($vserver)
Get-VM
```
<img width="426" height="113" alt="image" src="https://github.com/user-attachments/assets/df2f50da-5cdc-4181-8bd7-423b3253a82f" />
<br>
<img width="403" height="229" alt="image" src="https://github.com/user-attachments/assets/a950559b-d736-4eee-897d-a883c0947837" />

You should see all your VMs listed including vCenter itself.

---

## Step 2 — Organize vCenter VM Inventory

Before extracting base VMs, create a clean folder structure in vCenter.

<img width="330" height="275" alt="image" src="https://github.com/user-attachments/assets/3010c6a7-30ff-4f1f-ba36-584599d4a587" />


1. In vCenter, go to the **VMs and Templates** view
2. Create two new **VM and Template** folders:
   - `prod` — for all currently running production VMs
   - `base-vm` — for all powered-off base VMs

3. Drag your production VMs (DC1, VyOS, Xubuntu-WAN) into `prod`
4. Drag your existing base VMs into `base-vm`

> ⚠️ **Important:** Once a VM is in `base-vm` with a "Base" snapshot, **never power it on again.** Linked clones depend on the parent's disk state remaining unchanged.

---

## Step 3 — Extract Base VMs Using PowerCLI (Milestone 4.2)

The extraction process works by creating a temporary linked clone from the original VM's "Base" snapshot, then doing a full clone from that linked clone. This produces a clean, standalone base VM. The temporary linked clone is then deleted.

### Connect and Set Common Variables

```powershell
$vserver = "vcenter.louis.local"
Connect-VIServer($vserver)

$vmhost = Get-VMHost -Name "192.168.3.220"
$ds     = Get-Datastore -Name "datastore2"
```

### Extract Server 2019 Base from DC1

```powershell
$vm       = Get-VM -Name "server.2019.base"
$snapshot = Get-Snapshot -VM $vm -Name "Base"
$linkName = "$($vm.Name).linked"

$linkedVM = New-VM -LinkedClone -Name $linkName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
$newVM    = New-VM -Name "server.2019.v2" -VM $linkedVM -VMHost $vmhost -Datastore $ds
$newVM    | New-Snapshot -Name "Base"
$linkedVM | Remove-VM -Confirm:$false
```

### Extract VyOS Base

```powershell
$vm       = Get-VM -Name "40-firewall"
$snapshot = Get-Snapshot -VM $vm -Name "Base"
$linkName = "$($vm.Name).linked"

$linkedVM = New-VM -LinkedClone -Name $linkName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
$newVM    = New-VM -Name "vyos.base" -VM $linkedVM -VMHost $vmhost -Datastore $ds
$newVM    | New-Snapshot -Name "Base"
$linkedVM | Remove-VM -Confirm:$false
```

### Extract Xubuntu Base

```powershell
$vm       = Get-VM -Name "xubuntu.20.04.base"
$snapshot = Get-Snapshot -VM $vm -Name "Base"
$linkName = "$($vm.Name).linked"

$linkedVM = New-VM -LinkedClone -Name $linkName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
$newVM    = New-VM -Name "xubuntu.base" -VM $linkedVM -VMHost $vmhost -Datastore $ds
$newVM    | New-Snapshot -Name "Base"
$linkedVM | Remove-VM -Confirm:$false
```

After extraction, move all three new base VMs into the `base-vm` folder in vCenter.
<br>
<img width="365" height="161" alt="image" src="https://github.com/user-attachments/assets/ec3d7ccb-dbf0-462a-8363-0271a69704ef" />

---

## My Automation Script — [`clone.ps1`](https://github.com/louismattiolo/SEC-480/blob/main/clone.ps1)

After working through the manual process above for each VM, I wrote a reusable `.ps1` script that handles the full extraction workflow for any VM. The common defaults (vCenter, ESXi host, datastore) are baked in as default parameters, and it prompts interactively for anything not passed at runtime. This means the same script handles all three extractions with a single command each.

```powershell
# example: .\clone.ps1 -SourceVM "server.2019.base" -Snapshot "Base" -NewVMName "server.2019.v2"
# usage: .\clone.ps1 [-SourceVM ] [-Snapshot ] [-NewVMName ] [-vServer ] [-VMHost ] [-Datastore ] [-NewSnapshot ]

# SourceVM, Snapshot, and NewVMName intentionally left blank — must be specified at runtime
param(
    [string]$vServer     = "vcenter.louis.local",
    [string]$SourceVM    = "",
    [string]$Snapshot    = "",
    [string]$VMHost      = "192.168.3.220",
    [string]$Datastore   = "datastore2",
    [string]$NewVMName   = "",
    [string]$NewSnapshot = "Base"
)

# Prompt for required params if not provided at runtime
if (-not $SourceVM)  { $SourceVM  = Read-Host "Source VM name" }
if (-not $Snapshot)  { $Snapshot  = Read-Host "Snapshot name" }
if (-not $NewVMName) { $NewVMName = Read-Host "New VM name" }

# Connect and gather vSphere objects
Connect-VIServer $vServer -Credential (Get-Credential)
$vm       = Get-VM -Name $SourceVM
$snap     = Get-Snapshot -VM $vm -Name $Snapshot
$vmhost   = Get-VMHost -Name $VMHost
$ds       = Get-Datastore -Name $Datastore
$linkName = "$($vm.Name).linked"

# Create linked clone -> full clone -> snapshot -> cleanup
Write-Host "Creating linked clone: $linkName"
$linkedVM = New-VM -LinkedClone -Name $linkName -VM $vm -ReferenceSnapshot $snap -VMHost $vmhost -Datastore $ds

Write-Host "Creating full VM: $NewVMName"
$newVM = New-VM -Name $NewVMName -VM $linkedVM -VMHost $vmhost -Datastore $ds

Write-Host "Snapshotting: $NewSnapshot"
$newVM | New-Snapshot -Name $NewSnapshot

Write-Host "Cleaning up linked clone"
$linkedVM | Remove-VM -Confirm:$false

Write-Host "Done. VM '$NewVMName' is ready."
```

### How to Run It

```powershell
# Server 2019
.\clone.ps1 -SourceVM "server.2019.base" -Snapshot "Base" -NewVMName "server.2019.v2"

# VyOS
.\clone.ps1 -SourceVM "40-firewall" -Snapshot "Base" -NewVMName "vyos.base"

# Xubuntu
.\clone.ps1 -SourceVM "xubuntu.20.04.base" -Snapshot "Base" -NewVMName "xubuntu.base"
```

The script prompts for credentials on connect, handles the linked clone creation and cleanup automatically, and takes a fresh "Base" snapshot on the resulting VM.

---

## Step 4 — Build Ubuntu 22.04 Server Base VM (Milestone 4.3)

### VM Settings

| Setting | Value |
|---|---|
| OS | Ubuntu 22.04.1 LTS Server |
| Disk | 20 GB |
| CPUs | 2 |
| RAM | 2 GiB |

### Installation Steps

1. Download Ubuntu 22.04.1 Server ISO and upload to ESXi datastore
2. Create a new VM in vCenter with the settings above
3. Boot from ISO and run through the installer with the following changes from default:
   - Update to the new installer when prompted
   - Create a sudo user called `rangeuser`
   - Install **OpenSSH Server**
   - Skip server snaps
4. After install, boot into the system and disable IPv6:

```bash
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```

5. Pull and execute the gmcyber base VM setup script:

```bash
curl -O https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh
chmod +x ubuntu-server.sh
./ubuntu-server.sh
```

6. Shut down the VM, remove the CD/ISO from the VM settings
7. Take a snapshot named **"Base"**
8. Move the VM into the `base-vm` folder in vCenter

---

## Step 5 — Create Linked Clones via PowerCLI

With base VMs ready, use PowerCLI to create production linked clones. Unlike the extraction script, **the linked clone is the end state here** — it is a live, deployable VM connected to the base VM's disk.

### Create a Linked Clone (e.g., Ubuntu AWX server)

```powershell
$vserver = "vcenter.yourname.local"
Connect-VIServer($vserver)

$vm = Get-VM -Name "ubuntu.server.base"
$snapshot = Get-Snapshot -VM $vm -Name "Base"
$vmhost = Get-VMHost -Name "esxi1.yourname.local"
$ds = Get-Datastore -Name "BASEVM"

$linkedname = "awx"

# Create the linked clone
$linkedvm = New-VM -LinkedClone -Name $linkedname -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds

# Set network adapter to 480-WAN
$adapter = Get-NetworkAdapter -VM $linkedvm
Set-NetworkAdapter -NetworkAdapter $adapter -NetworkName "480-WAN" -Confirm:$false
```

### Verify the Network Adapter

```powershell
Get-NetworkAdapter -VM $linkedvm
```

Confirm the network name shows `480-WAN`.

### Drag the linked clone into the `prod` folder in vCenter

### Power on and verify DHCP

Start the VM and confirm it picks up a DHCP address from VyOS on the 480-WAN network.

---


## Troubleshooting Notes

| Issue | Fix |
|---|---|
| `Connect-VIServer` fails | Confirm `Set-PowerCLIConfiguration -InvalidCertificateAction Ignore` was run |
| Snapshot not found | Make sure you took a powered-off "Base" snapshot before running the script |
| Network adapter stuck on VM Network | Check for spacing issues in the network name — use `Get-VirtualNetwork` to confirm exact name |
| Linked clone won't boot | Confirm the parent base VM still exists and has not been modified |
| No DHCP address | Confirm VyOS DHCP is configured on the 480-WAN interface and the adapter is on the right network |

---



- [xubuntu-wan Dependencies](https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies)
- [Extracting Snapshots](https://greenmountaincyber.com/docs/topics/vmware/powercli/extracting-snapshots)
- [Ubuntu Server Base VM](https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server)