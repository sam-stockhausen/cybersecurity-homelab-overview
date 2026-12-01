# Jumpbox (Bastion) Architecture

## Overview

A dedicated Debian 13 VM acts as the single hardened SSH entry point for administering the lab. It sits on its own pfSense LAN (`192.168.1.0/24`), is reachable from my laptop through one pfSense port forward, and can only reach the lab VLANs over SSH. I audited the original setup, found it running on SSH defaults with a permissive firewall, and hardened both layers. Each change is backed by command output or logs.

---

## Architecture

```
Laptop (192.168.0.x, home LAN)
   │  SSH, key auth, port 2222
   ▼
pfSense WAN 192.168.0.100:2222  ── port forward, source limited to the laptop ──┐
                                                                                │
                                                                                ▼
                                                        Jumpbox 192.168.1.103:22  (pfSense LAN)
                                                                │
                                                                │  SSH (TCP 22 only)
                                                                ▼
                                          VLAN 10 / 20 / 30 / 99 hosts (alias: LAB_VLANS)
```

| Item | Value |
|---|---|
| VM | `jumpbox` (Proxmox VMID 106), Debian 13, OpenSSH 10.0p2 |
| Network | pfSense LAN `192.168.1.0/24` |
| Entry point | pfSense WAN `192.168.0.100:2222`, forwarded to jumpbox `:22` |
| Client access | `ProxyJump` from the laptop (no keys or agent stored on the jumpbox) |

Proxmox itself sits on the home LAN (`192.168.0.200`) and is intentionally unreachable from the jumpbox.

---

## Implementation

### 1. SSH hardening

I audited the effective configuration with `sshd -T` rather than reading the config file, because unset options fall back to defaults. Hardening is a drop-in file at `/etc/ssh/sshd_config.d/99-hardening.conf`, validated with `sshd -t` before reload.

| Setting | Before | After |
|---|---|---|
| PasswordAuthentication | yes | no |
| PermitRootLogin | without-password | no |
| AllowAgentForwarding | yes | no |
| X11Forwarding | yes | no |
| MaxAuthTries | 6 | 3 |
| AllowUsers | (none) | sam |

**Verification**
- Key login works (passphrase-protected ed25519 key).
- A forced password attempt (`ssh -o PubkeyAuthentication=no`) returns `Permission denied (publickey)`.
- `authorized_keys` contains exactly one key.

> Screenshot: `sshd -T` output after hardening

![Hardening](../Images/jumpbox3.png)

> Screenshot: `Permission denied (publickey)` result

![Permission Denied](../Images/jumpbox.png)

### 2. Client access with ProxyJump

I chose `ProxyJump` over agent forwarding. The laptop authenticates each hop directly, so a compromised jumpbox has no key or agent socket to steal.

`~/.ssh/config` on the laptop:

```
Host jumpbox
    HostName 192.168.0.100
    Port 2222
    User sam
    IdentityFile ~/.ssh/lab_ed25519
    IdentitiesOnly yes

Host ubuntumgt
    HostName 192.168.20.20
    User sam
    ProxyJump jumpbox
```

`ssh ubuntumgt` then goes laptop → jumpbox (key) → Ubuntu-Mgt. The destination's login log shows the hop originating from the jumpbox (`192.168.1.103`).

The jumpbox can also carry an SSH tunnel to the pfSense web UI (`ssh -N -L 8443:192.168.1.1:443 jumpbox`), so firewall changes can be made from the laptop.

### 3. pfSense firewall

**Inbound (WAN)**
- Port forward `192.168.0.100:2222` → `192.168.1.103:22`, with the source restricted to my laptop's reserved DHCP address.

**Outbound (LAN rules for the jumpbox, in effect)**

| Rule | Purpose |
|---|---|
| Pass TCP 22 → `LAB_VLANS` (192.168.10/20/30/99.0/24) | SSH to lab hosts |
| Pass DNS → pfSense (self) | Name resolution |
| Block → `192.168.0.0/24` (logged) | Keeps the jumpbox away from Proxmox and the home LAN |
| Pass TCP 80/443 → anything except `192.168.0.0/24` | `apt` updates |

The three original allow-all LAN rules are disabled, so everything else falls to pfSense's default deny. The live ruleset was confirmed with `pfctl -sr`.

> Screenshot: final LAN rules list

![Rules](../Images/jumpbox4.png)

> Screenshot: firewall log showing `Jumpbox BLOCK home LAN` hits

![BLOCK](../Images/jumpbox6.png)

### 4. Before / after reachability (tested from the jumpbox)

| Target | Before | After |
|---|---|---|
| DC01 SMB `192.168.20.10:445` | OPEN | blocked |
| DC01 RDP `192.168.20.10:3389` | not tested | blocked |
| Proxmox UI `192.168.0.200:8006` | OPEN | blocked |
| Proxmox SSH `192.168.0.200:22` | not tested | blocked |
| Home router `192.168.0.1:80` / `:443` | OPEN (80) | blocked |
| Ubuntu-Mgt SSH `192.168.20.20:22` | OPEN | OPEN (allowed) |
| pfSense VLAN 10 SSH `192.168.10.1:22` | OPEN | OPEN (allowed) |
| `apt-get update` | works | works |

---

## Key Concepts Demonstrated

- Bastion host design and a single controlled entry point
- Auditing effective configuration (`sshd -T`) instead of assuming defaults
- Key-only SSH with `AllowUsers` and reduced auth attempts
- `ProxyJump` versus agent forwarding trade-off
- Least-privilege egress rules and verifying them with traffic tests and firewall logs
- Firewall rule ordering and live-ruleset inspection with `pfctl`

---

## Challenges

- **ProxyJump ignored the `-i` flag.** The first `ssh -i key -J jumpbox host` attempt failed because the jump hop runs as a separate process that doesn't receive `-i`. Fixed by defining the key per host in `~/.ssh/config`.
- **A block rule that didn't block.** After adding a block for the home LAN, the router's port 80 was still reachable. `pfctl -vvss` showed the connection matched my "apt updates" rule (destination `any`) before the block. I don't know exactly why the GUI order didn't take effect, but changing the apt rules to exclude `192.168.0.0/24` made the result independent of rule order, and the retest showed it blocked while `apt` kept working.
- **Lockout risk.** I made firewall changes through a tunnel on the jumpbox itself, so I kept a second session open and disabled rules one at a time, testing after each, instead of deleting them.

---

## Limitations (known, not yet fixed)

- Only the jumpbox is key-only. Downstream hosts (for example Ubuntu-Mgt) still use password SSH.
- `AllowTcpForwarding` is still on because `ProxyJump` and the web-UI tunnel need it. A `PermitOpen` restriction is the planned follow-up.
- The apt rules allow ports 80/443 to the lab VLANs as well as the internet.
- IPv6: the block and allow rules are IPv4 only, and the "Default allow LAN IPv6 to any" rule has not been reviewed.
- The 2222 source restriction has not been tested from a second device.
- Other segments (SERVERS, CLIENTS, DMZ, WireGuard) still have permissive rules, so this README covers the jumpbox's access, not full VLAN isolation.
- The rule "SSH to lab VLANs" was created as TCP/UDP. UDP 22 is harmless but unnecessary.
- I logged into pfSense as root with a password over SSH from the jumpbox. Key-only SSH and a non-root admin are the planned improvements.
- A single jumpbox is a single point of failure and a high-value target, so it needs regular patching.

---

## Tools & Technologies

- OpenSSH (ed25519 keys, `sshd -T`, drop-in config, ProxyJump)
- pfSense 2.8.1 (port forward, aliases, firewall logging, `pfctl`)
- Debian 13 on Proxmox VE
