# Milestone 8 - Putting the Sec in DevSecOps
 
## Overview
In this milestone, I automated the deployment of a full Splunk SIEM environment on my BLUE1-LAN using Ansible. This included deploying a Splunk Enterprise server on a new Ubuntu VM and installing a Splunk Universal Forwarder agent on an existing Ubuntu VM to forward system logs. The goal was end-to-end automation — server install, agent install, and events flowing — without manual intervention.
 
## Environment
 
| Component | Value |
|-----------|-------|
| Splunk Server (splunk-server) | 10.0.5.40 |
| Forwarder Agent (ubuntu-1) | 10.0.5.30 |
| FW-Blue20 LAN Gateway | 10.0.5.2 |
| FW-Blue20 WAN / Jump Host | 10.0.17.200 |
| Splunk Web UI | http://10.0.5.40:8000 |
| Splunk Receive Port | 9997 |
| Splunk Version | 9.4.1 |
 
## Phase 1 - Deploy the Splunk Server VM
 
1. **Cloned** a new Ubuntu VM from the `ubuntu-server` base snapshot using `clone.ps1` / 480-utils `New-LinkedClone`
2. **Set network adapter** to `blue20-lan` and powered on
3. **Grabbed DHCP address** — VM came up at `10.0.5.80`
4. **Provisioned static IP** using the existing Milestone 7 ubuntu-provision playbook:
```bash
ansible-playbook -i milestone8/splunk-server-inventory.yml milestone7/ubuntu-provision.yml
```
 
5. **Verified SSH** at the new static IP:
```bash
ssh -o ProxyCommand="ssh -W %h:%p vyos@10.0.17.200" rangeuser@10.0.5.40
```
 
## Phase 2 - Install Splunk Enterprise (Deliverable 1)
 
### Inventory File - `splunk-server-inventory.yml`
Defines the Splunk server host and connection variables. Uses the same SSH jump host pattern through fw-blue20 as all other BLUE-LAN playbooks.
 
### Playbook - `splunk-server-deploy.yml`
Key tasks in the playbook:
 
1. **Download Splunk Enterprise .deb** — uses `get_url` to pull the 9.4.1 .deb package from Splunk's CDN
2. **Install the .deb** — uses `apt` module with `deb:` parameter
3. **First-time start** — runs `splunk start --accept-license --seed-passwd` to accept the license and set the admin password in one shot
4. **Stop Splunk** — required before enabling boot-start (Splunk won't allow boot-start config while running)
5. **Enable boot-start** — configures systemd to start Splunk on boot. Uses `failed_when` to handle the case where the systemd unit file already exists (idempotency)
6. **Start Splunk** — brings Splunk back up after boot-start configuration
7. **Enable receiving on port 9997** — opens the data receiving port for forwarders. Uses `failed_when` to handle the case where the port config already exists
8. **Verify Splunk is running** — status check to confirm splunkd is up
```bash
ansible-playbook -i milestone8/splunk-server-inventory.yml milestone8/splunk-server-deploy.yml
```
 
Result: `ok=10, changed=2, failed=0`
 
After the playbook completed, Splunk Web was accessible at `http://10.0.5.40:8000` with `admin / Password123!`.
 
## Phase 3 - Install Universal Forwarder (Deliverable 2)
 
### Inventory File - `splunk-agent-inventory.yml`
Targets `ubuntu-1` at `10.0.5.30` and defines the Splunk server IP and receive port as variables.
 
### Playbook - `splunk-agent-deploy.yml`
Key tasks in the playbook:
 
1. **Download Universal Forwarder .deb** — pulls the matching 9.4.1 forwarder package
2. **Install the .deb** — same `apt` module pattern as the server
3. **Configure outputs.conf** — writes the forwarding config pointing to `10.0.5.40:9997` using `ansible.builtin.copy` with inline content
4. **Configure inputs.conf** — sets up monitoring for three log sources:
   - `/var/log/syslog` (sourcetype: syslog)
   - `/var/log/auth.log` (sourcetype: linux_secure)
   - `/var/log/kern.log` (sourcetype: syslog)
5. **First-time start** — accepts license and seeds the local forwarder admin password
6. **Enable boot-start** — systemd auto-start on reboot
7. **Verify forwarder status** — confirms splunkd is running on the agent
```bash
ansible-playbook -i milestone8/splunk-agent-inventory.yml milestone8/splunk-agent-deploy.yml
```
 
Result: `ok=9, changed=6, failed=0`
 
## Phase 4 - Verify Events Are Flowing
 
Logged into Splunk Web at `http://10.0.5.40:8000` → **Search & Reporting** → ran:
 
```
index=main | head 20
```
 
Events confirmed flowing from ubuntu-1 with:
- `host = ubuntu-1`
- `source = /var/log/syslog` and `/var/log/auth.log`
- `sourcetype = syslog` and `linux_secure`
Events included systemd service activity, session management, and SSH authentication logs.
 
## Issues Encountered
 
### Issue 1: Boot-start fails — "splunk is currently running"
Splunk requires the service to be stopped before running `enable boot-start`. Added a stop task before the boot-start enable task in the playbook.
 
### Issue 2: Boot-start fails — "systemd unit file already exists"
On re-runs, the boot-start task failed because the systemd unit was already configured. Fixed by adding a `failed_when` condition that allows the task to pass if the error is about the file already existing.
 
### Issue 3: Enable listen fails — "Configuration for port 9997 already exists"
Same idempotency issue. The `failed_when` condition was checking for "already listening" but the actual Splunk error message says "already exists". Fixed the string match.
 
### Issue 4: Search not executed — minimum free disk space
Splunk requires 5000MB free disk space by default. The base VM only had ~4.5GB free. Fixed by adding a `[diskUsage]` stanza to `/opt/splunk/etc/system/local/server.conf` setting `minFreeSpace = 500` and restarting Splunk. Also expanded the virtual disk in vSphere.
 
## Files
 
| File | Purpose |
|------|---------|
| `milestone8/splunk-server-inventory.yml` | Inventory for the Splunk Enterprise server |
| `milestone8/splunk-server-deploy.yml` | Playbook to install and configure Splunk Enterprise |
| `milestone8/splunk-agent-inventory.yml` | Inventory for the Universal Forwarder agent |
| `milestone8/splunk-agent-deploy.yml` | Playbook to install and configure the Universal Forwarder |
 
## Key Takeaways
- Splunk CLI commands are not idempotent by default — playbooks need `failed_when` conditions to handle "already configured" states on re-runs
- Splunk requires a stop/start cycle around `enable boot-start` — it refuses to modify the systemd config while running
- The `outputs.conf` and `inputs.conf` files can be written before the forwarder's first start, so it picks up the forwarding config immediately
- Splunk's default 5GB free disk space requirement can be reduced via `server.conf` for lab environments
- SCP with jump host (`-J` flag) or Ansible's `ProxyCommand` pattern continues to be essential for reaching BLUE-LAN systems through the firewall
 
