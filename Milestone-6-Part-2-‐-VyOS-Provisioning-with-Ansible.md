<html><body>
<!--StartFragment--><html><head></head><body><h1>Milestone 6 Part 2 - VyOS Provisioning with Ansible</h1>
<h2>Overview</h2>
<p>In this milestone, I used Ansible to deploy a VyOS configuration onto a freshly cloned firewall VM (fw-blue20). The goal was to take a box with a default DHCP configuration and provision it with static IPs, NAT, a default route, and a new password — all through a single Ansible playbook.</p>
<h2>Environment</h2>

Component | Value
-- | --
FW-Blue20 eth0 (WAN) | 10.0.17.200/24
FW-Blue20 eth1 (LAN) | 10.0.5.2/24
Default Gateway | 10.0.17.2
Name Server (DC1) | 10.0.17.4
Hostname | blue20-fw
LAN Network (NAT) | 10.0.5.0/24
DHCP IP (before Ansible) | 10.0.17.103


<h2>Pre-Provisioning Steps</h2>
<ol>
<li><strong>Snapshot</strong>: Powered down fw-blue20 and took a snapshot called "before-ansible" in vSphere in case I needed to revert.</li>
<li><strong>Show Configuration</strong>: SSH'd into fw-blue20 at its DHCP address (10.0.17.103) and ran <code>show configuration</code> to get the base VyOS config. This output served as the foundation for the Jinja2 template.</li>
</ol>
<h2>Files Created</h2>
<h3>Inventory File - <code>blue20-fwvars.txt</code></h3>
<p>This file defines the target host and all the variables used by the playbook and template:</p>
<pre><code class="language-ini">[vyos]
10.0.17.103 hostname=blue20-fw mac=00:50:56:83:c0:a1 wan_ip=10.0.17.200 lan_ip=10.0.5.2 network=10.0.5.0/24 nameserver=10.0.17.4 gateway=10.0.17.2

[vyos:vars]
ansible_python_interpreter=/usr/bin/python3
</code></pre>
<h3>Jinja2 Template - <code>config.boot.j2</code></h3>
<p>I took the raw <code>show configuration</code> output and replaced the hard-coded values with Jinja2 variables. Key templatized sections:</p>
<ul>
<li><code>{{ wan_ip }}</code> and <code>{{ lan_ip }}</code> for interface addresses (with /24 CIDR)</li>
<li><code>{{ hostname }}</code> for system host-name</li>
<li><code>{{ password_hash }}</code> for the encrypted user password (dynamically generated)</li>
<li><code>{{ nameserver }}</code> for the DNS server</li>
<li><code>{{ gateway }}</code> for the default static route next-hop</li>
<li><code>{{ network }}</code> for the NAT source address</li>
</ul>
<p>I also added NAT source rule 10 and a default static route, which were not in the base config.</p>
<h3>Playbook - <code>vyos-provision.yml</code></h3>
<p>The playbook performs three tasks:</p>
<ol>
<li>
<p><strong>Prompt and hash password</strong>: Uses <code>vars_prompt</code> to ask the user for a new VyOS password at runtime. The password is then hashed using SHA-512 via <code>password_hash('sha512')</code> and stored as a fact called <code>password_hash</code>. This avoids storing any passwords or hashes in GitHub.</p>
</li>
<li>
<p><strong>Deploy config.boot</strong>: Uses the Ansible <code>template</code> module to render <code>config.boot.j2</code> with all variables and drop it into <code>/config/config.boot</code> on the VyOS box. This is the saved configuration that VyOS loads on boot.</p>
</li>
<li>
<p><strong>Reboot</strong>: Runs a <code>nohup bash -c "sleep 2 &amp;&amp; reboot"</code> command. The <code>nohup</code> and <code>sleep</code> ensure the SSH session doesn't hang waiting for a response from a box that's rebooting and changing its IP address. <code>async: 0</code> and <code>poll: 0</code> tell Ansible to fire and forget.</p>
</li>
</ol>
<h2>Execution and Results</h2>
<ol>
<li>Ran <code>getIP</code> — returned 10.0.17.103 (DHCP address).</li>
<li>Ran <code>ansible-playbook -i blue20-fwvars.txt vyos-provision.yml -u vyos -k</code>.</li>
<li>Entered the SSH password for the current VyOS box, then entered the new desired password.</li>
<li>Playbook completed: <strong>ok=3, changed=2, failed=0</strong>.</li>
<li>Waited for reboot, pinged 10.0.17.200 until it responded.</li>
<li>Ran <code>getIP</code> again — returned 10.0.17.200.</li>
<li>SSH'd into <code>vyos@10.0.17.200</code> with the new password — success.</li>
<li>Ran <code>show configuration</code> and verified all settings: interfaces, NAT, default route, hostname, name-server, and password hash were all correct.</li>
</ol>
<h2>Troubleshooting</h2>
<ul>
<li><strong>Disk full on mgmt VM</strong>: Encountered "ENOSPC: no space left on device" when trying to save files. Expanded the disk from 20GB to 80GB in vSphere, then ran <code>sudo growpart /dev/sda 2</code> and <code>sudo resize2fs /dev/sda2</code> inside the VM to extend the filesystem.</li>
<li><strong>vSphere disk resize blocked</strong>: Could not resize disk due to lingering snapshot delta files (MGMT-Louis-000005.vmdk). Had to consolidate snapshots via right-click → Snapshots → Consolidate before the resize was allowed.</li>
<li><strong>SSH unreachable after reboot</strong>: Initial ping from mgmt to 10.0.17.200 returned "Destination Host Unreachable." This was a temporary ARP/routing issue that resolved after a brief wait.</li>
</ul>
<h2>Security Considerations</h2>
<ul>
<li>Passwords are never stored in files or committed to GitHub. The playbook prompts for the password at runtime and hashes it dynamically.</li>
<li>No vault files, SSH keys, or sensitive hashes are pushed to the repository.</li>
<li>A sample/placeholder file could be created to show the expected vault format without exposing real credentials.</li>
</ul>
<h2>Reflection</h2>
<p>This lab demonstrated the power of Ansible for network device provisioning. Instead of manually configuring VyOS through the CLI, a single playbook can deploy a complete configuration in seconds. The Jinja2 templating approach makes it easy to reuse the same template across multiple firewalls by simply changing inventory variables. The trickiest part was handling the reboot gracefully since the box changes IP addresses mid-playbook — the <code>nohup</code>/<code>sleep</code>/<code>async</code> pattern solved that cleanly.</p></body></html><!--EndFragment-->
