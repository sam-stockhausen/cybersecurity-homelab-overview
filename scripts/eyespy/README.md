# eyespy.py: Network Device Discovery Scanner

A small Python and nmap scanner that inventories devices on my lab VLANs, keeps a JSON baseline, and prints an alert when an IP address appears that wasn't in the baseline. I run it manually from the Ubuntu management VM.

---

## What it does

- Scans two subnets: VLAN 20 (`192.168.20.0/24`) and VLAN 30 (`192.168.30.0/24`)
- Records IP, MAC, hostname, open ports (nmap's top 100), and first/last seen timestamps
- Compares each scan against the saved baseline
- Prints an alert for any IP that is not in the baseline
- Saves the new scan as the baseline

---

## How it works

1. Load the baseline from `/var/lib/eyespy/baseline_devices.json` (or start empty)
2. Run `nmap -F -oX -` against each subnet and parse the XML output
3. Build a dictionary keyed by IP
4. Flag IPs that are not in the baseline as new
5. Print the alert and save the current scan as the baseline

```python
result = subprocess.run(['nmap', '-F', '-oX', '-', network], capture_output=True, text=True)
root = ET.fromstring(result.stdout)
for host in root.findall('host'):
    # extract IP, MAC, hostname, open ports
```

---

## Requirements

- Python 3 (tested on 3.12.3). The script uses only the standard library, so there is nothing to `pip install`.
- The `nmap` binary (tested on 7.94): `sudo apt install nmap`
- Root privileges (`sudo`), because nmap needs them to read MAC addresses and the baseline directory is root-owned

## Usage

```bash
sudo python3 /home/sam/scripts/eyespy.py
```

The first run creates the baseline. Later runs compare against it.

---

## Test and evidence

**Clean run:** the scan reported no new devices against the March baseline.

**Alert test:** I removed the Pi-hole's entry (`192.168.20.50`) from the baseline file and ran the scan again. The script flagged it as new:

```
Scanning 192.168.20.0/24...
Scanning 192.168.30.0/24...

 NEW DEVICES DETECTED!
  IP: 192.168.20.50
  MAC: BC:24:11:2C:71:08
  Hostname: Unknown
  Open Ports: [22, 53, 80, 443]

Baseline saved to /var/lib/eyespy/baseline_devices.json

Scan complete! Found 5 devices
```

The MAC matches the `net0` MAC of the Pi-hole VM in the Proxmox config, which confirms that the scanner identified the right machine.

> Screenshot: alert test output

![Eyespy Scan](,,/Images/eyespy.png)

---

## Limitations (known)

- **Manual only.** There is no cron job or timer, so it only runs when I launch it.
- **Alerts are printed only.** No email, webhook, or log entry is produced.
- **New IPs only.** A known IP that changes MAC (spoofing or a swapped device) does not trigger an alert, and neither does a changed port list.
- **No missing-device detection.** A host that is powered off is silently dropped from the baseline on the next run. In my test, two powered-off hosts disappeared this way, so I kept a backup copy of the baseline.
- **The baseline is overwritten on every run.** A new device alerts once and then counts as "known."
- **Quick scan only.** `-F` checks the top 100 ports.
- **No error handling for nmap.** If nmap fails or returns empty output, the XML parse crashes.
- **Hostnames show "Unknown"** because there is no reverse DNS entry for most hosts.
- **Scope is two VLANs.** The home LAN, jumpbox LAN, MGMT, and DMZ are not scanned.

## Planned improvements

1. Add a cron job or systemd timer
2. Detect MAC changes and missing devices, and stop overwriting the baseline on every run
3. Send alerts to a log file that Promtail and Loki already ingest, so they show up in Grafana
4. Add error handling around the nmap call
5. Add a command-line option to accept a new device into the baseline on purpose

---

## Key concepts demonstrated

- Network discovery and asset inventory
- Parsing nmap XML in Python
- Baseline comparison for change detection
- Testing a detection by removing a known item and checking that it alerts
- Documenting a tool's limits honestly

## Tools & technologies

- Python 3.12 (standard library: `subprocess`, `xml.etree.ElementTree`, `json`)
- nmap 7.94
- Ubuntu 24.04
