# Milestone 7 - Deploying & Post Provisioning of BlueX Linux Servers
 
## Overview
 
In this milestone, I deployed 5 Linux servers (3 Rocky Linux, 2 Ubuntu) to the BLUE20 LAN network (`10.0.5.0/24`). The milestone covered three main areas: configuring DHCP on fw-blue20 via Ansible and deploying Rocky linked clones (7.2), post-provisioning Rocky 1–3 with static IPs and deployer access (7.3), and post-provisioning Ubuntu 1–2 using a Jinja2 netplan template (7.4).
 
---
 
## Environment Reference
 
| Component | Value |
|-----------|-------|
| fw-blue20 eth0 (WAN) | 10.0.17.200/24 |
| fw-blue20 eth1 (LAN) | 10.0.5.2/24 |
| BLUE LAN Subnet | 10.0.5.0/24 |
| DHCP Pool | 10.0.5.75 – 10.0.5.125 |
| Default Router (LAN) | 10.0.5.2 |
| DNS (LAN) | 10.0.5.5 |
| Rocky-1 Static IP | 10.0.5.10 |
| Rocky-2 Static IP | 10.0.5.11 |
| Rocky-3 Static IP | 10.0.5.12 |
| Ubuntu-1 Static IP | 10.0.5.30 |
| Ubuntu-2 Static IP | 10.0.5.31 |
| Mgmt VM | mgmt-louis @ 10.0.17.100 |
| Ansible Working Dir | `~/SEC-480/milestone7/` |
 
---
 
## 7.2 — DHCP on fw-blue20 and Rocky Linked Clones
 
### Static Route on 480-fw
 
Before deploying DHCP, I added a static route on the upstream 480-fw so that traffic destined for the BLUE LAN (`10.0.5.0/24`) gets forwarded to fw-blue20's WAN interface at `10.0.17.200`:
 
```
set protocols static route 10.0.5.0/24 next-hop 10.0.17.200
```
 
This was done directly via SSH into 480-fw — no Ansible needed for this one-liner.
 
### DHCP Configuration via Ansible
 
Rather than replacing the entire VyOS config file (as we did in Milestone 6), this milestone used the `vyos.vyos.vyos_config` Ansible module to push individual `set` commands into the running VyOS configuration. This is a more surgical approach and is better suited for adding services without touching the rest of the config.
 
**Files created:**
 
**`blue20-fw-inventory.yml`** — YAML-format inventory (upgraded from .txt for scalability):
```yaml
all:
  hosts:
    fw-blue20:
      ansible_host: 10.0.17.200
      ansible_user: vyos
      ansible_network_os: vyos
      ansible_connection: network_cli
  vars:
    subnet: 10.0.5.0/24
    pool_start: 10.0.5.75
    pool_stop: 10.0.5.125
    default_router: 10.0.5.2
    dns_server: 10.0.5.5
    lease_time: 86400
```
 
**`blue20-dhcp.yml`** — Playbook using `vyos.vyos.vyos_config` to push DHCP `set` commands:
- Sets the DHCP shared network name (`BLUE1`)
- Configures the subnet, lease time, default router, DNS, and pool range
- Uses `save: true` to persist the config across reboots
### Rocky Linked Clones
 
Using `480-utils`, I created 3 Rocky linked clones targeting the BLUE network. Each clone booted and picked up a DHCP lease from the pool configured above. Running `Get-IPs` confirmed all three VMs were online with addresses in the `10.0.5.75–125` range.
 
---
 
## 7.3 — Post Provisioning Rocky 1–3
 
### Approach
 
With the Rocky VMs running on DHCP, I wrote an Ansible playbook to fully post-provision all three in one run. The playbook targeted each VM at its current DHCP address and configured it for long-term use.
 
**Tasks performed by the playbook:**
 
1. **SSH Key** — Deployed the `deployer` user's public key to `~deployer/.ssh/authorized_keys` for passwordless SSH access going forward.
2. **Sudoers Drop-In** — Created `/etc/sudoers.d/deployer` granting `deployer` passwordless `sudo` elevation to root.
3. **Hostname** — Set each VM's hostname using the `hostname` module (`rocky-1`, `rocky-2`, `rocky-3`).
4. **Static IP via nmcli** — Used `nmcli` commands to convert the NIC (`ens33`) from DHCP to a static address, setting the IP, prefix, and gateway for each host.
**Key inventory variables per host:**
```
rocky-1: dhcp_ip=10.0.5.XX  static_ip=10.0.5.10  hostname=rocky-1
rocky-2: dhcp_ip=10.0.5.XX  static_ip=10.0.5.11  hostname=rocky-2
rocky-3: dhcp_ip=10.0.5.XX  static_ip=10.0.5.12  hostname=rocky-3
```
 
### Result
 
Playbook completed with all tasks green. Verified by SSH-ing into each VM at its new static IP using the deployer key — no password prompt, correct hostname, and static IP confirmed via `ip a`.
 
---
 
## 7.4 — Post Provisioning Ubuntu 1–2
 
### Approach
 
Ubuntu uses `netplan` for network configuration instead of `nmcli`, so the networking task required a different approach. I used a **Jinja2 template** to render a netplan YAML config per host and deploy it via Ansible — the same templating pattern used in Milestone 6 for VyOS.
 
**Tasks performed by the playbook:**
 
1. **SSH Key** — Same as Rocky: deployed deployer's public key.
2. **Sudoers Drop-In** — Same as Rocky: passwordless sudo for deployer.
3. **Hostname** — Set to `ubuntu-1` and `ubuntu-2` respectively.
4. **Netplan Template** — Rendered `netplan.j2` with host-specific IP variables and deployed it to `/etc/netplan/00-installer-config.yaml`, then ran `netplan apply` to activate.
**`netplan.j2` template structure:**
```yaml
network:
  version: 2
  ethernets:
    ens34:
      dhcp4: no
      addresses:
        - {{ static_ip }}/24
      gateway4: {{ gateway }}
      nameservers:
        addresses: [{{ dns }}]
```
 
### Result
 
Playbook completed successfully for both Ubuntu VMs. Verified SSH into `ubuntu-1` at `10.0.5.30` and `ubuntu-2` at `10.0.5.31` using the deployer key — correct hostnames and static IPs confirmed via `ip a`.
 
---
 
## Reflection
 
This milestone built directly on the Ansible foundations from Milestone 6 but extended into two new areas. First, using the `vyos_config` module to push individual commands (rather than replacing config files) is a much safer pattern for incremental infrastructure changes — it avoids accidentally wiping settings that weren't meant to change. Second, the contrast between Rocky (nmcli) and Ubuntu (netplan) was a good reminder that Linux network configuration is not uniform — knowing which tool each distro uses and how to template it with Ansible is a practical skill. The Jinja2 netplan approach on Ubuntu was especially clean because the same template can be reused for any future Ubuntu deployment by just swapping inventory variables.
 
---
 
## GitHub Files
 
| File | Purpose |
|------|---------|
| `milestone7/blue20-fw-inventory.yml` | YAML inventory for fw-blue20 DHCP playbook |
| `milestone7/blue20-dhcp.yml` | Ansible playbook — DHCP config on fw-blue20 |
| `milestone7/rocky-inventory.yml` | Inventory for Rocky 1–3 post provisioning |
| `milestone7/rocky-post-provision.yml` | Ansible playbook — Rocky static IP, SSH key, sudoers, hostname |
| `milestone7/ubuntu-inventory.yml` | Inventory for Ubuntu 1–2 post provisioning |
| `milestone7/ubuntu-post-provision.yml` | Ansible playbook — Ubuntu static IP, SSH key, sudoers, hostname |
| `milestone7/templates/netplan.j2` | Jinja2 netplan template for Ubuntu static IP config |
