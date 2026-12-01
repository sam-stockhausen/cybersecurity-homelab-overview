# Pi-hole DNS Filtering

## Overview

Pi-hole runs on a small Debian 13 VM in the Servers VLAN and provides DNS filtering for the lab. It sinkholes known ad, tracker, and malware domains using a public blocklist, and it serves local DNS records so internal services resolve by name (for example through Nginx Proxy Manager).

---

## Architecture

| Item | Value |
|---|---|
| VM | `pihole` (Proxmox VMID 105), Debian 13 (trixie) |
| Network | VLAN 20 (Servers), `192.168.20.50/24` on `ens18` |
| Resources | 1 vCPU, 512 MB RAM |
| Addressing | Static IP set in `/etc/network/interfaces` |
| Version | Pi-hole core v6.4, web v6.4.1, FTL v6.5 |
| Upstream DNS | Google (`8.8.8.8`, `8.8.4.4`) |
| Service | `pihole-FTL`, listening on port 53 (UDP and TCP, IPv4 and IPv6) |
| Admin account | `samstock` |

```
Lab clients ──DNS query──▶ Pi-hole (192.168.20.50)
                              │  blocked domain: sinkholed
                              │  local record: answered locally
                              ▼  everything else
                        Upstream resolvers
```

---

## Verified state

Checked on Dec 1, 2026:

- `pihole-FTL` is active and listening on port 53 over UDP and TCP, IPv4 and IPv6.
- Blocking is enabled.
- Gravity (the blocklist database) updated successfully from one source, the StevenBlack hosts list, with **80,617 unique blocked domains**.
- No custom allow or deny entries are set (0 exact and 0 regex).

> Screenshot: `pihole status` and the interface listing

![Pihole sttus](/Images/pihole2.png)

> Screenshot: `pihole -g` output showing the gravity count

![Pihole sttus](/Images/pihole.png)

---

## Implementation

**Deployment**
- Minimal Debian VM (1 vCPU, 512 MB RAM), installed with the official Pi-hole installer.
- Placed on VLAN 20 with a static address configured in `/etc/network/interfaces`.
- Upstream resolvers set to Google DNS (`8.8.8.8`, `8.8.4.4`).

**Blocklist**
- StevenBlack unified hosts list (80,617 domains), refreshed with `pihole -g`.

**Local DNS records**
- Five local records resolve internal names to the Nginx Proxy Manager host (`192.168.20.20`): `proxmox`, `grafana`, `pfsense`, `pihole`, and `npm`, all under `homelab.local`.
- NPM then terminates TLS and proxies each name to its backend service (see the Nginx Proxy Manager write-up).

---

## Key Concepts Demonstrated

- DNS sinkholing as a low-cost control against ad, tracker, and malware domains
- Local DNS records for internal service discovery
- Verifying a service from its own output (`pihole status`, `pihole -g`) instead of assuming

---

## Challenges

- **Documentation drift.** My earlier write-up claimed a larger blocklist and an allowlist that the live system doesn't have. I checked the gravity database and corrected the README to the real numbers.
- **Account differences.** The Pi-hole admin account (`samstock`) differs from the `sam` account on my other VMs, and I had to recover access through the Proxmox guest agent after forgetting the password.

---

## Limitations (known)

- **Single point of failure.** There is one Pi-hole and no secondary. If it is down, anything that depends on it for DNS fails.
- **Out of date.** Core v6.4, web v6.4.1, and FTL v6.5 are behind the latest releases (v6.6, v6.6.1, v6.9 when checked). Updating is on my list.
- **No startup order.** The Proxmox config has no start-at-boot or startup-order setting for this VM, so a host reboot won't bring DNS up first.
- **Public upstream resolvers.** Queries that aren't blocked or answered locally go to Google DNS.
- **One blocklist.** Coverage is limited to StevenBlack. A malware-focused list would add value for a SOC-style lab.
- **No allowlist.** If a blocked domain breaks something, there is no exception configured yet.
- **Not every client uses it.** For example, the jumpbox resolves through pfSense (`192.168.1.1`), not Pi-hole.
- **SSH uses a password.** The Pi-hole host has not been moved to key-only authentication.

---

## Tools & Technologies

- Pi-hole (FTL DNS engine, gravity blocklist database)
- Debian 13 on Proxmox VE
- StevenBlack unified hosts list
