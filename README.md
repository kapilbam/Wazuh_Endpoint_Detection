# Wazuh 5.0.0 Home Lab

I set up this home lab in Oracle VirtualBox to get hands-on experience deploying Wazuh 5.0.0 as a SIEM, enrolling both Windows and Linux endpoints, and verifying live log ingestion and MITRE ATT&CK alerting.

## Network & Lab Setup

Everything runs on an isolated VirtualBox Host-Only network (`192.168.56.0/24`) so the endpoints can talk to the Wazuh server directly, while NAT handles internet access for updates and package downloads.

```text
Windows 11 Pro Host (192.168.56.1) — Agent: Windows-Host (ID: 001)
                         |
         VirtualBox Host-Only (192.168.56.0/24)
                         |
        +----------------+----------------+
        |                                 |
Wazuh-Server (VM)                 Kali-Endpoint (VM)
Ubuntu Server 26.04.1 LTS         Kali GNU/Linux 2025.2
NAT: 10.0.2.15                    NAT Network: 10.0.2.15
Host-Only: 192.168.56.104         Host-Only: 192.168.56.20
Wazuh 5.0.0 All-in-One            Agent: Kali-Endpoint (ID: 002)
```

### Server Specs (`Wazuh-Server`)

| Component | Details |
| --- | --- |
| Hypervisor | Oracle VirtualBox |
| OS | Ubuntu Server 26.04.1 LTS (`7.0.0-56-generic x86_64`) |
| RAM / CPU | 8 GB RAM, 4 vCPUs |
| Disk | \~100 GB dynamically allocated VDI (`97.53 GB` root) |
| Interfaces | `enp0s3` (NAT - `10.0.2.15/24`), `enp0s8` (Host-Only - `192.168.56.104/24`) |
| Stack | Wazuh 5.0.0 (Indexer, Engine, Manager, Dashboard) |

### Enrolled Agents

| ID | Name | OS | IP | Version | Status |
| --- | --- | --- | --- | --- | --- |
| `001` | `Windows-Host` | Windows 11 Pro (`10.0.26300.10251`) | `192.168.56.1` | `5.0.0` | Active |
| `002` | `Kali-Endpoint` | Kali GNU/Linux `2025.2` | `192.168.56.20` | `5.0.0` | Active |

---

## Build Steps

### 1. Networking on `Wazuh-Server`

Set up Adapter 1 as NAT for package downloads and Adapter 2 as Host-Only so the Windows host and Kali VM could reach the server at `192.168.56.104`.

![Wazuh Server Network Interfaces](screenshots/01-network-interfaces.png)

### 2. Installing Wazuh 5.0.0

Used the Wazuh 5.0.0 all-in-one installer and bound it to the Host-Only IP:

```bash
curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh
sudo bash ./wazuh-install-5.0.0.sh -a -id -as 192.168.56.104
```

![Wazuh Installation Complete](screenshots/02-wazuh-install-complete.png)

Checked `systemctl` after the install finished to make sure `wazuh-indexer` (with `wazuh-engine`) and `wazuh-dashboard` were both up and listening on port `443`.

![Wazuh Services Active](screenshots/03-wazuh-services-active.png)

### 3. Accessing the Dashboard

Logged into `https://192.168.56.104` from the Windows host browser to confirm the dashboard was reachable.

![Wazuh Dashboard Home](screenshots/04-wazuh-dashboard-home.png)

### 4. Enrolling the Endpoints

Used the **Deploy new agent** wizard in the dashboard to enroll both machines:

* **Windows-Host:** Installed `wazuh-agent-5.0.0.msi` from an elevated PowerShell prompt and started `WazuhSvc`.
* **Kali-Endpoint:** Installed the `DEB amd64` package and enabled `wazuh-agent` with `systemctl`.

![Enrolled Agents](screenshots/05-enrolled-agents.png)

### 5. Testing Alerts & Telemetry

To test log ingestion, I intentionally failed `su - root` logins on `Kali-Endpoint` a few times and watched the events show up in the Threat Hunting dashboard alongside activity from `Windows-Host` (24 Medium, 17 Low, and 13 Informational findings).

![Threat Hunting Dashboard](screenshots/06-threat-hunting-dashboard.png)

Checking the `Kali-Endpoint` agent page directly also shows system inventory, PCI DSS compliance mappings, and MITRE ATT&CK tactics (Privilege Escalation, Defense Impairment, Credential Access).

![Kali Endpoint Telemetry](screenshots/07-kali-agent-telemetry.png)

---

## Issues I Ran Into

* **Wazuh 4.10 failed on Ubuntu 26.04:** My first attempt using the 4.10 quickstart script threw a `404` trying to pull `wazuh-template.json`, and 4.10 doesn't officially support Ubuntu 26.04 LTS. Switching to the Wazuh 5.0.0 installer fixed it.
* **Windows MSI exit code `1603`:** Running the quiet installer (`/q`) in a normal PowerShell window failed immediately with code `1603`. Re-running it as Administrator solved it.
* **Kali couldn't ping `Wazuh-Server`:** Both `eth0` (NAT Network) and `eth1` (Host-Only) ended up with `192.168.56.20/24`. Since `eth0` had a lower route metric (`100` vs `101`), traffic to `192.168.56.104` was going out the wrong interface. Resetting `eth0` back to DHCP with `nmcli` separated the two networks (`10.0.2.15` on `eth0`, `192.168.56.20` on `eth1`) and fixed connectivity.