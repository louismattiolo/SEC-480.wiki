<html><body>
<!--StartFragment--><html><head></head><body><h1>Milestone 6 - Blue Network and Intro to Ansible</h1>
<h2>Overview</h2>
<p>In this milestone I extended <code>480-utils.psm1</code> with four new functions to build out a segmented "Blue" network environment for end users. I created a new virtual switch and port group (<code>blue20-lan</code>), cloned a new VyOS firewall (<code>blue20-fw</code>), wrote Start/Stop VM utilities, and wired the firewall's second interface into the Blue network using <code>Set-Network</code>. I then installed Ansible on my management VM and validated SSH connectivity to <code>blue20-fw</code> with an Ansible ping.</p>

<h2>6.1 New Functions — Get-IP and New-Network</h2>
<h3>Get-IP</h3>
<p><code>Get-IP</code> lists all VMs and lets the user pick one by index. It then retrieves the hostname, IP address, and MAC address of the first network adapter. This output is used to build Ansible inventory files for post-provisioning.</p>
<p>Key PowerCLI calls:</p>
<ul>
<li><code>Get-NetworkAdapter -VM $picked</code> — retrieves adapter objects, piped to <code>Select-Object -First 1</code> for eth0</li>
<li><code>$picked.guest.ipaddress[0]</code> — reads the IP from VMware Tools guest data, index <code>[0]</code> gets the first address</li>
</ul>
<h3>New-Network</h3>
<p><code>New-Network</code> prompts for a network name and creates a standard virtual switch and a port group with the same name on the ESXi host. Both the switch and port group get the same name, mirroring how <code>480-WAN</code> was set up in earlier milestones.</p>
<p>Key PowerCLI calls:</p>
<ul>
<li><code>New-VirtualSwitch -VMHost $esxi_host -Name $name</code> — creates the standard vSwitch</li>
<li><code>New-VirtualPortGroup -VirtualSwitch $vswitch -Name $name</code> — creates a port group attached to that switch</li>
</ul>
<p>Called from the driver with <code>New-Network -esxi_host $conf.esxi_host</code>, typed <code>blue20-lan</code> at the prompt. Confirmed in vSphere under ESXi host → Networking → Virtual Switches.</p>
<hr>
<h2>6.2 blue20-fw and More Utility Functions</h2>
<h3>Deliverable 2 — blue20-fw Linked Clone</h3>
<p>Used the existing <code>New-LinkedClone</code> function to clone the VyOS base image into a new VM called <code>blue20-fw</code>. The VM was left powered off after creation per lab instructions.</p>
<blockquote>
<p><strong>Note:</strong> <code>Select-VM</code> and <code>Select-Snapshot</code> must have their return values explicitly caught in the driver (<code>$vm = Select-VM</code>, <code>$snap = Select-Snapshot -vm $vm</code>). PowerShell module functions do not reliably write to <code>$global:</code> variables across the module boundary into the calling script scope.</p>
</blockquote>
<h3>Deliverable 3 — StartaVM / StoppaVM</h3>
<p>These functions list all VMs and let the user pick one to power on or off. They are named <code>StartaVM</code> and <code>StoppaVM</code> to avoid naming conflicts with the native PowerCLI <code>Start-VM</code> and <code>Stop-VM</code> commands.</p>
<h3>Deliverable 4 — Set-Network</h3>
<p><code>Set-Network</code> presents three menus in sequence — pick a VM, pick one of its network adapters, pick a network from the available virtual networks — then connects them. This is how I moved <code>blue20-fw</code>'s eth1 from <code>VM Network</code> to <code>blue20-lan</code>.</p>
<p>Key PowerCLI calls:</p>
<ul>
<li><code>Get-NetworkAdapter -VM $picked</code> — lists all adapters on the VM with their current network and MAC</li>
<li><code>Get-VirtualNetwork</code> — lists all available port groups across the environment</li>
<li><code>Set-NetworkAdapter -NetworkAdapter $adapter -NetworkName $net.Name -Confirm:$false</code> — moves the adapter to the chosen network</li>
</ul>
<p><strong>Result:</strong> <code>blue20-fw</code> adapter state after <code>Set-Network</code>:</p>

Adapter | Network
-- | --
Network adapter 1 (eth0) | 480-internal
Network adapter 2 (eth1) | blue20-lan


<p><strong>Why this matters:</strong> <code>blue20-fw</code> is a VyOS router/firewall. eth0 connects it to the existing <code>480-internal</code> network and eth1 connects it to the new <code>blue20-lan</code> network. This lets it route and filter traffic between the two segments — eth1 will be the default gateway for any VMs deployed on <code>blue20-lan</code>.</p>
<hr>
<h2>6.3 Ansible Ping</h2>
<h3> Install Ansible</h3>
<p>On <code>mgmt-louis</code> (Xubuntu at <code>10.0.17.100</code>):</p>
<pre><code class="language-bash">sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible
ansible --version
</code></pre>
<h3> Create Ansible Config File</h3>
<p>This disables strict SSH host key checking so Ansible doesn't hang waiting for fingerprint confirmation on new hosts:</p>
<pre><code class="language-bash">cat &gt; ~/.ansible.cfg &lt;&lt; EOF
[defaults]
host_key_checking = False
EOF
</code></pre>
<blockquote>
<p>Without this, Ansible will fail on first connection to any new host because it can't interactively accept the SSH fingerprint.</p>
</blockquote>
<h3> Power On blue20-fw and Configure DHCP</h3>
<p><code>blue20-fw</code> is a fresh VyOS clone and has no IP configuration by default. Powered it on via <code>StartaVM</code>, then opened the VyOS console in vSphere and configured DHCP on eth0:</p>
<pre><code class="language-bash">configure
set interfaces ethernet eth0 address dhcp
commit
save
exit
</code></pre>
<p>Verified with <code>ip -br a</code> — eth0 received <code>10.0.17.103/24</code> from the DC at <code>10.0.17.4</code>.</p>
<h3> Enable SSH on blue20-fw</h3>
<p>VyOS does not have SSH enabled by default. Configured it from the console:</p>
<pre><code class="language-bash">configure
set service ssh port 22
commit
save
exit
</code></pre>
<h3>Run Get-IP</h3>
<p>Back in PowerShell on <code>mgmt-louis</code>, ran <code>Get-IP</code> and picked <code>blue20-fw</code>:</p>
<pre><code>hostname = blue20-fw
ip       = 10.0.17.103
mac      = 00:50:56:83:c0:a1
</code></pre>
<h3> Create Ansible Inventory File</h3>
<pre><code class="language-bash">nano ~/SEC-480/blue20-fwvars.txt
</code></pre>
<pre><code class="language-ini">[vyos]
10.0.17.103 hostname=blue20-fw mac=00:50:56:83:c0:a1 wan_ip=10.0.17.200 lan_ip=10.0.5.2 network=10.0.5.0/24 nameserver=10.0.17.4 gateway=10.0.17.2

[vyos:vars]
ansible_python_interpreter=/usr/bin/python3
</code></pre>
<blockquote>
<p>The INI format is used intentionally. It scales cleanly — generating 100 hosts is just a loop writing 100 lines. JSON would become unreadable at that scale.</p>
</blockquote>
<blockquote>
<p><code>wan_ip</code>, <code>lan_ip</code>, <code>nameserver</code>, and <code>gateway</code> are variables for a future playbook that will statically configure the firewall. They are not used by the ping.</p>
</blockquote>
<h3>Run Ansible Ping</h3>
<pre><code class="language-bash">ansible vyos -m ping -i ~/SEC-480/blue20-fwvars.txt --user vyos --ask-pass
</code></pre>
<p>Output:</p>
<pre><code>10.0.17.103 | SUCCESS =&gt; {
    "changed": false,
    "ping": "pong"
}
</code></pre>
<hr>
<h2>Issues Encountered</h2>
<h3>Get-Snapshot receives null VM</h3>
<p><strong>Error:</strong></p>
<pre><code>Get-Snapshot: Cannot validate argument on parameter 'VM'. The argument is null or empty.
</code></pre>
<p><strong>Cause:</strong> Setting <code>$global:selected_vm</code> inside a module function does not reliably persist into the calling script's scope across the module boundary.</p>
<p><strong>Fix:</strong> Explicitly catch return values in the driver and pass them through as parameters:</p>
<pre><code class="language-powershell">$vm   = Select-VM -folder $conf.vm_folder
$snap = Select-Snapshot -vm $vm
New-LinkedClone -vm $vm -snapshot $snap ...
</code></pre>
<h3>Ansible ping fails — Connection refused on port 22</h3>
<p><strong>Error:</strong></p>
<pre><code>Failed to connect to the host via ssh: connect to host 10.0.17.103 port 22: Connection refused
</code></pre>
<p><strong>Cause:</strong> VyOS does not enable SSH by default.</p>
<p><strong>Fix:</strong></p>
<pre><code class="language-bash">configure
set service ssh port 22
commit
save
exit
</code></pre>

<h2>Key Concepts</h2>
<p><strong>Virtual Switch vs Port Group</strong> — A vSwitch is the virtual Layer 2 switch on the ESXi host. A port group is a named logical network sitting on top of that switch. VMs connect to port groups, not switches directly. Both are given the same name (<code>blue20-lan</code>) to keep things consistent.</p>
<p><strong>Why name functions StartaVM / StoppaVM?</strong> — PowerShell will conflict if a function in a module shares the same name as a native cmdlet. Naming them differently avoids the collision while keeping the intent obvious.</p>
<p><strong>PowerShell module scope</strong> — Functions in imported modules run in a separate scope. Variables set with <code>$global:</code> inside a module function may not reliably propagate back into the calling script. The reliable pattern is to return values explicitly and catch them in the driver.</p>
<p><strong>Ansible inventory INI format</strong> — Each host is one line in the <code>[group]</code> block. Variables for the whole group go in a <code>[group:vars]</code> block. This scales cleanly — generating 100 hosts is just a loop writing 100 lines.</p>
<p><strong>Why DHCP first, static later?</strong> — Ansible needs to reach the host to configure it. Since VyOS has no static IP yet, DHCP gives it a reachable address. A future playbook will push a full VyOS configuration setting the static IPs (<code>10.0.17.200</code> on eth0, <code>10.0.5.2</code> on eth1) and removing DHCP.</p></body></html><!--EndFragment-->
</body>

