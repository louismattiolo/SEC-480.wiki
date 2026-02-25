# Milestone 5 - 480-Utils PowerShell Module

## Overview
In this milestone I built a PowerShell module called `480-utils.psm1` that allows me to interact with my vCenter environment through PowerCLI. The module handles connecting to vCenter, reading a JSON config file, selecting VMs and snapshots interactively, and creating both linked and full clones.


## Setting up VScode SSH

In this lab we had to develop in VScode I chose to set this up via ssh so that I could use Vscode locally insted of through the MGMT vm.
My management Ubuntu machine (10.0.17.100) lives inside an internal network that is only reachable through my firewall. To connect VSCode directly to it from my local machine, I used SSH's ProxyJump feature to tunnel through the firewall without needing VPN or VSCode Tunnels.


### Step 1 — Enable SSH on the Firewall

Connect to VyOS and enter configuration mode:

```bash
configure
```

Set SSH to listen on the external interface:

```bash
set service ssh listen-address 192.168.3.30
set service ssh port 22
commit
save
```
<img width="994" height="336" alt="image" src="https://github.com/user-attachments/assets/b59e68f5-238e-4ddf-8a3a-4f13dceabed9" />

> **Note:** You must run `configure` first to enter config mode. The prompt changes from `$` to `#`. Running `set` commands in operational mode will return `Invalid command: set [service]`.



### Step 2 — Add the SSH Host in VSCode

1. Open VSCode on your local machine
2. Open the Command Palette (`Ctrl+Shift+P`)
3. Search for **Remote-SSH: Add New SSH Host**

<img width="980" height="155" alt="image" src="https://github.com/user-attachments/assets/30717f30-be1b-405a-a31e-7faf4f352bf3" />
<br>
4. Enter the following command:

```
ssh louis@10.0.17.100 -J vyos@192.168.3.30
```

**What this means:**
- `louis@10.0.17.100` — the destination machine and username
- `-J vyos@192.168.3.30` — the `-J` flag specifies a jump host; SSH connects to the firewall first, then tunnels through to the destination

5. When prompted where to save, select your user SSH config (`~/.ssh/config`)


### Step 3 — Connect

1. Open the Command Palette again
2. Search **Remote-SSH: Connect to Host**
3. Select your mgmt host from the list
4. Enter passwords for both hops when prompted (firewall first, then mgmt)
5. VSCode will install the VSCode Server on the remote machine and connect

You'll know it worked when the bottom-left corner shows `SSH: 10.0.17.100`.

---

### Step 4 — Open Your Home Directory

Once connected, click **File → Open Folder** and navigate to `/home/louis`, then click OK. Your files will appear in the VSCode Explorer panel.


## What Gets Written to ~/.ssh/config

VSCode writes something like this automatically:

```
Host 10.0.17.100
  HostName 10.0.17.100
  User louis
  ProxyJump vyos@192.168.3.30
```
<img width="1344" height="562" alt="image" src="https://github.com/user-attachments/assets/beac26ba-0523-40e4-858b-ce04db9f2d93" />

---

# Building the module

1. [480-utils.psm1](https://github.com/louismattiolo/SEC-480/blob/main/modules/480-utils/480-utils.psm1)  <br>
2. [480.json](https://github.com/louismattiolo/SEC-480/blob/main/480.json)  <br>
3. [480driver.ps1](https://github.com/louismattiolo/SEC-480/blob/main/480driver.ps1)  <br>

## File Structure
```
SEC-480/
├── modules/
│   └── 480-utils/
│       ├── 480-utils.psd1   # module manifest
│       └── 480-utils.psm1   # module functions
├── 480driver.ps1             # runner script
└── 480.json                  # config file
```

---

## 480.json
The config file stores environment defaults so they don't need to be typed every run.

```json
{
    "vcenter_server" : "vcenter.louis.local",
    "vm_folder"      : "BASEVM",
    "esxi_host"      : "192.168.3.220",
    "datastore"      : "datastore2"
}
```

## Functions Built

### 480Banner
Simple welcome message printed when the module loads.

### 480Connect
Connects to vCenter. Checks `$global:DefaultVIServer` first — if already connected it skips re-authentication and prints a green message. vCenter handles any credential errors.

### Get-480Config
Reads a JSON file from a given path using `Get-Content | ConvertFrom-Json`. Uses `Test-Path` to check the file exists before reading. Returns the config object to the caller.

### Select-VM
Lists all VMs in a folder by index using `Get-VM -Location`. Validates user input with a regex `^\d+$` to ensure it is numeric and within range before using it as an array index. Returns the full VM object.

### Select-Snapshot
Same pattern as `Select-VM` but for snapshots on a specific VM using `Get-Snapshot`. Lists all snapshots by index, validates input, returns the snapshot object. This allows the user to pick any snapshot instead of being locked to a hardcoded name.

### New-LinkedClone
Takes a VM object, snapshot object, clone name, ESXi host, and datastore. Any missing parameters are prompted with `Read-Host`. Resolves the host and datastore objects then calls `New-VM` with the `-LinkedClone` and `-ReferenceSnapshot` flags.

### New-FullClone
Same parameters as `New-LinkedClone`. PowerCLI cannot create a full clone directly from a snapshot, so the process is:
1. Create a temporary linked clone from the selected snapshot
2. Clone the temp into a full standalone VM
3. Delete the temp with `Remove-VM -DeletePermanently`

A `try/catch` wraps steps 2 and 3. If either fails the catch block removes the temp clone so it does not get left behind in vCenter as an orphaned VM.

---

## Issues Encountered

### `-Snapshot` is not a valid parameter
When calling `New-VM` for a linked clone I used `-Snapshot $snapshot` which threw:
```
New-VM: A parameter cannot be found that matches parameter name 'Snapshot'.
```
**Fix:** The correct PowerCLI parameter is `-ReferenceSnapshot`. Updated both `New-LinkedClone` and `New-FullClone`.

---

## Key Concepts

**Linked clone** — shares the base disk with its parent VM. Fast to create, uses minimal extra storage. Depends on the parent remaining intact.

**Full clone** — fully independent copy with its own disk. Takes longer to create and uses more storage but has no dependency on the parent.

**Why temp linked clone for full clone?** PowerCLI's `New-VM` cannot clone directly from a snapshot into a full VM. The workaround is to create a linked clone from the snapshot first, then clone that linked clone into a full VM, then delete the temp.

**try/catch rule** — only use try/catch when there is a meaningful fallback. In `New-FullClone` the catch serves a real purpose: cleaning up the orphaned temp clone. In `Select-VM` and `New-LinkedClone` there is no fallback so try/catch was removed and errors surface naturally.