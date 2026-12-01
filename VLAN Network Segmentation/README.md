# VLAN Network Segmentation

## Overview

A pfSense and Proxmox design that splits the lab into separate network segments: a LAN for the jumpbox, and VLANs for management, servers, clients, and a DMZ, plus a WireGuard interface for remote access. I built the segments first, then audited the live firewall ruleset with `pfctl`. The audit showed that the segmentation exists at Layers 2 and 3, but most inter-VLAN rules were still permissive. This write-up documents the real state and the hardening plan, with the jumpbox as the first segment fully locked down.

---

## Architecture

| Interface | Network | Purpose | Hosts today |
|---|---|---|---|
| WAN | 192.168.0.100/24 (home LAN) | Uplink to home network, WireGuard and jumpbox forwards | n/a |
| LAN | 192.168.1.0/24 | Jumpbox segment | Jumpbox |
| MGMT (VLAN 10) | 192.168.10.0/24 | Reserved for management hosts | none yet |
| SERVERS (VLAN 20) | 192.168.20.0/24 | Internal services | DC01, Pi-hole, Ubuntu-Mgt, Monitoring |
| CLIENTS (VLAN 30) | 192.168.30.0/24 | End-user workstations | Win10-Client |
| DMZ (VLAN 99) | 192.168.99.0/24 | Reserved for exposed services | none yet |
| WIRE_GUARD | 10.10.10.0/24 | Remote access clients | VPN peers |

**Note:** pfSense's WAN sits on my home LAN, and the Proxmox host itself (`192.168.0.200`) is on that same home LAN, outside the pfSense segmentation.

---

## Implementation

**Proxmox**
- VM virtual NICs are attached to a bridge (`vmbr1`) with a VLAN tag per VM (for example, DC01 and Pi-hole use tag 20; the jumpbox is untagged on the pfSense LAN).
- pfSense receives the tagged traffic on one trunk-facing interface.

**pfSense**
- VLAN sub-interfaces on the trunk (`vtnet1.10`, `.20`, `.30`, `.99`), each with its own gateway address.
- Per-interface firewall rules, evaluated top to bottom with first match winning.
- Aliases (for example `LAB_VLANS`) to keep rules readable.

---

## Firewall audit (findings)

I read the live ruleset with `pfctl -sr` and tested reachability from the jumpbox with TCP connection checks and the firewall log.

| Interface | What the rules actually do | Gap |
|---|---|---|
| LAN (jumpbox) | **Hardened.** SSH to the lab VLANs, DNS to pfSense, and HTTP/HTTPS to anything except the home LAN. The home LAN is blocked and logged. | Apt rules still allow 80/443 to lab VLANs. IPv6 not yet reviewed. |
| MGMT | Allow all | By design today, no hosts yet |
| SERVERS | Includes an allow-any TCP rule plus a rule labeled "to internet" whose destination is `any` | Servers can reach every network, including the home LAN |
| CLIENTS | Allow to internet (destination `any`), plus allow to SERVERS | Clients can reach servers, not isolated |
| DMZ | One rule, labeled "internet only", but its destination is the WAN network (my home LAN) | Can reach the home LAN, and no internal rule was seen |
| WIRE_GUARD | `10.10.10.0/24` to any network | Full access for VPN peers |
| WAN | WireGuard UDP 51820; the jumpbox forward (source limited to my laptop); a rule allowing the home LAN to the servers network | Broad source on the servers rule |

**What is proven**
- VLAN interfaces, subnets, and per-interface rules exist and work.
- The jumpbox segment is least-privilege, with before/after tests: DC01 SMB (445) and Proxmox (8006) went from reachable to blocked, while SSH to lab hosts and apt still work. See the Jumpbox write-up.

**What is not true today** (and why I'm saying so)
- The VLANs are not isolated from each other. The SERVERS, CLIENTS, and WireGuard rules are permissive, and there are no deny rules.
- The DMZ is not isolated from internal networks by a tested rule.

---

## Hardening plan

1. **SERVERS:** remove the allow-any rule, then allow only what's needed (DNS to Pi-hole, AD traffic to DC01, the monitoring scrapes, outbound updates). Watch out for Nginx Proxy Manager, which forwards to Proxmox on the home LAN and will need an explicit allow.
2. **CLIENTS:** allow only DNS, domain services, and internet. Block RFC1918 ranges before the internet allow.
3. **DMZ:** change the destination from the WAN network to "not RFC1918", and add explicit blocks to internal VLANs.
4. **WireGuard:** scope peers to the specific hosts and ports they need.
5. **IPv6:** review the allow-all IPv6 rules.
6. **Test every change** with the same before/after reachability checks, and keep a config backup before each step.

---

## Key Concepts Demonstrated

- VLAN design and trunking between Proxmox and pfSense
- Reading a live firewall ruleset (`pfctl`) instead of trusting rule labels
- First-match rule ordering and its pitfalls
- Verifying segmentation with traffic tests and firewall logs
- Documenting gaps honestly with a remediation plan

---

## Challenges

- **Rule labels didn't match behavior.** Several rules were described as "internet only" but used `any` or the WAN network as the destination, which includes private networks.
- **Rule ordering.** A rule meant to block the home LAN was bypassed by an earlier allow rule until I changed the allow's destination to exclude it.
- **Staying connected while changing rules.** I worked through a tunnel and a second session, and disabled rules one at a time instead of deleting them.

---

## Tools & Technologies

- Proxmox VE 9.x (VLAN-tagged virtual NICs)
- pfSense 2.8.1 (VLAN interfaces, aliases, `pfctl`, firewall logs)
- WireGuard
