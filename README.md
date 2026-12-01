# Cybersecurity Homelab

A segmented, virtualized environment I use to practice infrastructure, network security and detection work, and to document what worked, what broke, and what I'd change. Where a write-up lists limitations, they are real findings from auditing my own setup.

## Timeline

- **v1 (May 2024):** First build alongside my Penn State internship. Linux fundamentals plus GoPhish phishing, brute-force and Wireshark MITM exercises.
- **v2 (Jan 2026 – present):** Rebuilt on Proxmox with VLAN segmentation, internal PKI, monitoring, host telemetry and a honeypot alerting pipeline.

**Status:** Active. Estimated hours: 150

---

## Architecture

```mermaid
flowchart TB
    Internet((Internet)) --> Router[Home router]
    Router --> Switch[TP-Link switch]

    subgraph HomeLAN["Home LAN 192.168.0.0/24"]
        Laptop[Laptop]
        PVE["Proxmox host<br/>192.168.0.200"]
        WAN["pfSense WAN<br/>192.168.0.100"]
    end

    Switch --- Laptop
    Switch --- PVE
    Switch --- WAN
    Laptop -- "SSH :2222 (source-restricted)" --> WAN

    WAN --- PF["pfSense 2.8.1<br/>firewall + WireGuard (UDP 51820)"]

    PF -- "LAN 192.168.1.0/24" --> JB["Jumpbox<br/>192.168.1.103"]
    PF -- "VLAN 20 SERVERS<br/>192.168.20.0/24" --> SRV["DC01 / Ubuntu-Mgt /<br/>Monitoring / Pi-hole"]
    PF -- "VLAN 30 CLIENTS<br/>192.168.30.0/24" --> CLI[Win10-Client]
    PF -- "VLAN 10 MGMT<br/>192.168.10.0/24" --> MGMT[No hosts yet]
    PF -- "VLAN 99 DMZ<br/>192.168.99.0/24" --> DMZ[No hosts yet]
    PF -- "WireGuard 10.10.10.0/24" --> VPN[Remote VPN clients]

    JB -. "SSH only (rules)" .-> SRV
```

*All VMs run on the Proxmox host. Proxmox's management interface sits on the home LAN, outside the pfSense segments.*

### Hardware
- **Host:** HP EliteDesk 800 G6 SFF (Intel i5-10500, 16 GB RAM, 512 GB NVMe)
- **Switch:** TP-Link 5-port unmanaged
- **Hypervisor:** Proxmox VE 9.x (management interface on the home LAN, outside the pfSense segmentation)
- **Firewall:** pfSense 2.8.1

### Virtual machines

| Name | OS | Role | Network |
|---|---|---|---|
| pfSense | FreeBSD | Firewall, routing, WireGuard VPN | All |
| Jumpbox | Debian 13 | Hardened SSH bastion | LAN 192.168.1.0/24 |
| Ubuntu-Mgt | Ubuntu 24.04 | Nginx Proxy Manager, OpenCanary, Loki/Promtail, scripts | VLAN 20 (Servers) |
| DC01 | Windows Server 2022 (Evaluation) | Domain controller, DNS, Enterprise Root CA | VLAN 20 (Servers) |
| Monitoring | Ubuntu 24.04 | Prometheus, Grafana (run on demand) | VLAN 20 (Servers) |
| Pi-hole | Debian 13 | DNS and filtering | VLAN 20 (Servers) |
| Win10-Client | Windows 10 | Test workstation (run on demand) | VLAN 30 (Clients) |

VLAN 10 (Management) and VLAN 99 (DMZ) are configured but have no hosts yet.

---

## Projects

### Security and detection
| Project | What it shows | Write-up |
|---|---|---|
| **OpenCanary honeypot pipeline** | Fake SSH/HTTP/RDP listeners → Promtail → Loki → Grafana alert that fires on internal probes | [Write-up](https://github.com/sam-stockhausen/cybersecurity-homelab-overview/blob/main/OpenCanary%20Honeypot/README.md) |
| **Sysmon via Group Policy** | SwiftOnSecurity config deployed to a domain client through a SYSVOL startup script; verified with gpresult and Event Viewer | [Write-up](https://github.com/sam-stockhausen/cybersecurity-homelab-overview/blob/main/Sysmon%20Deployment%20via%20GPO/README.md)|
| **Jumpbox (bastion) audit and hardening** | Audited SSH with `sshd -T`, moved to key-only auth with no agent forwarding, and replaced allow-all firewall rules with least-privilege egress, proven with before/after tests and firewall logs | [Write-up](https://github.com/sam-stockhausen/cybersecurity-homelab-overview/blob/main/Jumpbox/README.md) |

### Infrastructure
| Project | What it shows | Write-up |
|---|---|---|
| **VLAN segmentation** | Proxmox VLAN-tagged NICs, pfSense VLAN interfaces, and a live firewall audit with a hardening plan | [Write-up](https://github.com/sam-stockhausen/cybersecurity-homelab-overview/blob/main/VLAN%20Network%20Segmentation/README.md) |
| **Internal PKI (AD CS)** | Enterprise Root CA, SAN certificates, Windows and Linux trust distribution | [Write-up](https://github.com/sam-stockhausen/cybersecurity-homelab-overview/blob/main/Active%20Directory%20Certificate%20Services%20(PKI)/README.md) |
| **Nginx Proxy Manager** | Reverse proxy with a wildcard certificate from the internal CA, DNS routing via Pi-hole | [Write-up](https://github.com/sam-stockhausen/cybersecurity-homelab-overview/blob/main/Nginx%20Proxy%20Manager/README.md) |
| **WireGuard VPN** | Remote access to internal VLANs | [Write-up](https://github.com/sam-stockhausen/cybersecurity-homelab-overview/blob/main/WireGuard%20VPN/README.md) |
| **Pi-hole DNS** | Network-wide DNS filtering and local internal records | [Write-up](https://github.com/sam-stockhausen/cybersecurity-homelab-overview/blob/main/Pi-hole%20Network-Wide%20DNS%20%26%20Ad%20Blocking/README.md) |
| **Monitoring stack** | Prometheus, exporters and Grafana dashboards | [Write-up](https://github.com/sam-stockhausen/cybersecurity-homelab-overview/blob/main/Monitoring%20%26%20Observability%20Stack/README.md) |

### Automation
- **eyespy.py:** Python and nmap scanner (run manually) that baselines devices on VLANs 20 and 30 and alerts on new IP addresses.
- **update-vms.sh:** Bash script that patches Linux VMs over SSH and logs the results.

### v1 exercises (write-ups in progress)
GoPhish phishing campaign, brute-force password attack, Wireshark MITM and plaintext traffic analysis.

---

## Known limitations

These come from auditing my own lab. I'd rather list them than hide them.

- **Segmentation is partial.** The jumpbox segment is least-privilege. The SERVERS, CLIENTS, and WireGuard rules are still permissive, and I'm tightening them (see the VLAN write-up).
- **Proxmox is outside the segmentation.** Its management interface is on the home LAN, not behind pfSense.
- **DC01 runs a Windows Server Evaluation license.** It hit the expiry shutdown on Nov 30, 2026, and I diagnosed it from Event ID 1074 and rearmed it. It needs a rearm about every 180 days.
- **Single host with 16 GB RAM and no swap.** It OOM-killed VMs earlier this year, so Monitoring and Win10-Client run on demand.
- **Downstream hosts still use password SSH.** Only the jumpbox is key-only.
- The honeypot's portscan module is disabled because it needs raw socket access that Docker doesn't give it.
- Some certificate and key handling (for example, moving a PFX over a temporary HTTP server) is acceptable in a lab and would not be in production.

## Next

- Tighten the remaining VLAN firewall rules
- Splunk Free with forwarders on the Sysmon hosts
- Atomic Red Team tests with detections mapped to MITRE ATT&CK
- Wazuh, once RAM allows

---

## Skills practiced

Proxmox, pfSense, VLAN design, firewall auditing, Windows Server AD/DNS/Group Policy, AD CS/PKI, WireGuard, SSH hardening, Docker, Prometheus, Grafana, Loki, Sysmon, OpenCanary, Python, Bash

## Certifications

Security+ • CySA+ • CSAP • TryHackMe SOC Level 1 • Google Cybersecurity Professional • AZ-900 • CCSK

## Connect

[LinkedIn](https://www.linkedin.com/in/sam-stockhausen/)
