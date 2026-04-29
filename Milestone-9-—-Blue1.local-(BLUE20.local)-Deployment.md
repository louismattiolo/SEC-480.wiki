# Milestone 9 — Blue1.local (BLUE20.local) Deployment

**Course:** SEC-480
**Milestone:** 9 — Active Directory Domain Services on BLUE-LAN
**Domain:** BLUE20.local
**Domain Controller:** dc-blue20 @ 10.0.5.5

---

## Overview

This milestone deployed a Windows Server 2019 Domain Controller (`dc-blue20`) onto the `blue20-lan` network, then promoted it to host a brand new Active Directory forest called `BLUE20.local`. The work was split into two halves: **9.1** used PowerCLI to clone the server VM and configure its static IP, and **9.2** used Ansible to install the AD DS role, create the forest, configure DNS forwarding, and build the OU structure. None of the steps required interactive clicks inside the Windows GUI — the entire deployment is reproducible from two scripts plus an Ansible playbook.

---

## 9.1 — Server Linked Clone & Static IP

### What I built

- **`Set-WindowsIP`** — a new function in `modules/480-utils/480-utils.psm1` that takes a VM object plus credentials and applies a static IP inside the guest using `Invoke-VMScript` and `netsh`.
- **`milestone9driver.ps1`** — a top-level driver that connects to vCenter, creates a linked clone of `server.2019.gui.base` named `dc-blue20`, drops it on `blue20-lan`, powers it on, waits for VMware Tools, and calls `Set-WindowsIP` to assign `10.0.5.5/24` with gateway `10.0.5.2` and DNS `8.8.8.8`.

### How `Set-WindowsIP` works

The interesting design problem is credential handling. `Invoke-VMScript` requires a plaintext `-GuestPassword` parameter, but I didn't want plaintext anywhere in the driver script or on disk. The solution is the pattern the assignment hinted at:

1. The driver prompts using `Read-Host -AsSecureString`, which returns a `SecureString`.
2. The function takes that `SecureString` directly as a typed parameter.
3. Right before calling `Invoke-VMScript`, the function converts it to plaintext using:

   ```powershell
   $plainPass = [System.Net.NetworkCredential]::new("", $GuestPassword).Password
   ```

   That conversion happens entirely in local memory, on a single line, and the variable goes out of scope when the function returns. The plaintext password never exists in a script file or persists past the call.

The actual configuration is just two `netsh` commands wrapped in a here-string and passed as `-ScriptType Bat`:

```
netsh interface ip set address name="Ethernet0" static 10.0.5.5 255.255.255.0 10.0.5.2
netsh interface ip set dns     name="Ethernet0" static 8.8.8.8
ipconfig /all
```

The trailing `ipconfig /all` puts the resulting config into `$result.ScriptOutput` so I can see what actually happened without RDP'ing in.

### Driver flow

The driver runs through these phases in order: vCenter connect → linked clone from `server.2019.gui.base` snapshot `Base` → adapter set to `blue20-lan` → power on → `Wait-Tools` (300s timeout) → 30s buffer for the login session to stabilize → `Set-WindowsIP`. The skip-if-exists logic on the clone step lets me re-run the driver safely if any individual step fails.

---

## 9.2 — ADDS Deployment over Ansible

### What I built

- **`milestone9/windows.yml`** — an Ansible inventory with a `servers` children group containing `dc-blue20`. WinRM connection settings (basic transport, port 5985, cert validation off) live in the inventory `vars`. The connection password is templated from a `vars_prompt` variable so nothing sensitive is stored in the file.
- **`milestone9/dc-blue20-deploy.yml`** — a playbook that:
  1. Sets the local Administrator password via `ansible.windows.win_user` (using `vars_prompt` with `private: true`)
  2. Sets the hostname with `ansible.windows.win_hostname` and reboots when required
  3. Installs the AD-Domain-Services Windows feature
  4. Creates the new `BLUE20.local` forest with `microsoft.ad.domain` (auto-reboot enabled)
  5. Waits for the DNS service to come online with a retry loop
  6. Adds `8.8.8.8` as a DNS forwarder via `Add-DnsServerForwarder`, with an idempotency check so the task is `changed` only when the forwarder didn't already exist
  7. Creates the OU structure using `microsoft.ad.ou`: a top-level `BLUE20` OU under the domain, then `Accounts`, `Groups`, and `Computers` underneath it, and `Servers` and `Workstations` inside `Computers`

### Why `microsoft.ad.domain` instead of `win_domain`

The original assignment hint suggests `win_domain:`, but that module was removed in `ansible.windows` v3.0.0 and replaced by `microsoft.ad.domain` from the `microsoft.ad` collection. The new module is mostly a drop-in replacement, with one nice upgrade: it has a built-in `reboot: true` option, so you no longer need a separate `win_reboot` task gated on `register: domain_install` + `when: domain_install.reboot_required`. The module handles the reboot itself, including the multi-reboot scenario where the host needed a reboot *before* promotion as well as after.

For the OUs I used `microsoft.ad.ou` rather than calling `New-ADOrganizationalUnit` through `win_shell`. The dedicated module is properly idempotent (re-running the playbook reports `ok` instead of `changed`), and the path syntax is cleaner. `protect_from_deletion: false` was important because the default is `true`, which would block any later cleanup or restructuring.

---

## Troubleshooting Notes

The deploy didn't go cleanly on the first try. A few things I'd never hit before:

### `Set-NetworkAdapter` failed silently inside PowerCLI

The first run of the driver threw an "environment browser" error from `Set-NetworkAdapter` but printed a green success message right after. The clone ended up on the default `VM Network` instead of `blue20-lan`, even though the script claimed it had switched. I caught this when pinging `10.0.5.5` from VyOS came back "Destination Host Unreachable" — the VM had a 10.0.5.5 IP, but the layer-2 wasn't actually on the same broadcast domain as VyOS's LAN interface.

The fix was to query reality instead of trusting the success message:

```powershell
Get-VM -Name "dc-blue20" | Get-NetworkAdapter | Select-Object Parent, Name, NetworkName
```

That showed `VM Network`, confirming the bug. A manual `Set-NetworkAdapter` call moved it to `blue20-lan`, then a guest reboot got Windows to reinitialize the adapter against the new switch.

**Lesson:** when PowerCLI throws a non-fatal error inside a multi-step block, downstream "success" messages can lie. Verify state, don't trust execution traces.

### `Invoke-VMScript` failed with VIX error 3016

After the network was sorted, the first call to `Set-WindowsIP` from the driver returned `vix error codes = (3016, 0)` even though the function still printed its success line (a bug in my function — it doesn't check `$result.ExitCode` before declaring success; worth fixing). The actual cause turned out to be that VMware Tools wasn't fully ready for guest auth even after `Wait-Tools` returned. This is a known quirk: `Wait-Tools` reports ready as soon as the Tools service is up, but the Windows login subsystem takes a few more seconds to be ready to authenticate VIX calls.

I worked around this by setting the IP manually from the guest console for the first iteration and adding a 30-second sleep after `Wait-Tools` in the driver. A more robust fix would be a retry loop around `Invoke-VMScript`.

### WinRM "credentials rejected" was actually rejecting the auth method

The first Ansible run failed with:

```
fatal: [dc-blue20]: UNREACHABLE! => "msg": "Task failed: basic: the specified credentials were rejected by the server"
```

The error message points at credentials, but the credentials were correct. Running `winrm get winrm/config/service` on `dc-blue20` revealed the actual problem:

```
AllowUnencrypted = false
Auth
    Basic = false
```

The base image had WinRM running, but the listener was configured to reject unencrypted Basic auth — which is exactly what Ansible was trying to use. Both flags had to be flipped:

```powershell
winrm set winrm/config/service '@{AllowUnencrypted="true"}'
winrm set winrm/config/service/auth '@{Basic="true"}'
Restart-Service WinRM
```

After that, Ansible authenticated immediately. **Lesson:** "credentials rejected" from WinRM doesn't necessarily mean wrong password — it can also mean the auth method is disabled on the listener. Always check the listener config when you're sure the password is right.

For a production-quality setup I'd use Kerberos or HTTPS+Basic on port 5986 with a real cert, not unencrypted Basic. For a lab on an isolated network behind a firewall, `AllowUnencrypted=true` is acceptable.

### Inventory password vs. playbook password

The first version of my inventory had `ansible_password: "password_here"` as a placeholder, with a comment saying `vars_prompt` would override it. That was wrong — `vars_prompt` only sets the variable used inside playbook tasks (`{{ admin_password }}`), not the WinRM connection credential (`ansible_password`) used by the inventory.

The fix was to add a second `vars_prompt` variable for the connection password and template it into the inventory:

```yaml
# windows.yml
ansible_password: "{{ connection_password }}"
```

```yaml
# playbook
vars_prompt:
  - name: connection_password
    prompt: "Enter the CURRENT Administrator password (for WinRM connection)"
    private: true
  - name: admin_password
    prompt: "Enter the NEW Administrator password to set"
    private: true
```

This gives a clean separation: the connection password is whatever Administrator currently has, and the admin password is whatever I want to set it to. Often these are the same value, but the distinction is real (e.g., if you wanted to rotate passwords, the playbook would use the current one to authenticate, then set the new one).

---

## Verification

After the playbook completes, SSH'ing in as a domain admin and running the four required commands confirms everything worked:

```powershell
PS C:\Users\Administrator> hostname
dc-blue20

PS C:\Users\Administrator> whoami
blue20\administrator

PS C:\Users\Administrator> Get-ADGroupMember -Identity "Domain Admins"
distinguishedName : CN=Administrator,CN=Users,DC=BLUE20,DC=local
name              : Administrator
objectClass       : user
SamAccountName    : Administrator

PS C:\Users\Administrator> Get-ADOrganizationalUnit -LDAPFilter '(name=*)' -SearchBase 'OU=BLUE20,DC=BLUE20,DC=LOCAL' | Format-Table Name
Name
----
BLUE20
Accounts
Groups
Computers
Servers
Workstations
```

`whoami` returning `blue20\administrator` (as opposed to `dc-blue20\administrator`, which would be a local account) is the most important confirmation — it means the user is authenticated against the domain, which means the forest is up, DNS is resolving, and Kerberos is working.

---

## Key Takeaways

- **Two-step credential pattern** for `Invoke-VMScript`: `Read-Host -AsSecureString` → `[System.Net.NetworkCredential]::new("", $secure).Password` keeps plaintext out of scripts.
- **Trust state queries, not success messages.** When PowerCLI throws a non-fatal error, verify with a `Get-*` call rather than assuming the next line of output.
- **`microsoft.ad.domain`** is the current module for forest creation; the older `ansible.windows.win_domain` was removed in collection v3.0.0. The new module's `reboot: true` removes the need for a manual reboot task.
- **WinRM "credentials rejected"** can mean the auth method is disabled, not wrong credentials. Check the listener config.
- **Inventory and playbook variables are separate scopes** — `ansible_password` is for connection auth and lives in the inventory; `vars_prompt` variables are for task-time use unless you explicitly template them into inventory vars.
