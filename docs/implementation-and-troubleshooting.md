# Implementation and troubleshooting
Author: Brandon Tran

Source: April 2026 Wazuh Lab Build Report. Historical lab configuration, not a current deployment guide.

## Architecture
| VM | Sanitized host label | Role |
|---|---|---|
| Ubuntu Server | MANAGER | Wazuh manager, indexer, dashboard |
| Windows 11 | WINDOWS-ENDPOINT | Agent, Sysmon, FIM |
| Ubuntu Desktop | UBUNTU-ENDPOINT | Agent, Suricata, FIM |
| Kali Linux | TEST-HOST | Authorized test host |

```mermaid
flowchart TD
 K[Kali test VM] --- N[Lab network isolated lab subnet]
 W[Windows 11 / Sysmon] --- N
 U[Ubuntu Desktop / Suricata] --- N
 N --- M[Wazuh server]
 M --- NAT[Secondary NAT network]
 U --- NAT
```

## Implementation
The Wazuh 4.7 installation helper was used to deploy the central components. The lab required an OS compatibility override; this is not recommended for production. Use a supported OS and current supported release for new deployments.

The Windows and Ubuntu agents were registered with the manager. Windows collected the Sysmon Operational channel, and Ubuntu collected Suricata JSON events from /var/log/suricata/eve.json. Dedicated directories were configured for file integrity monitoring.

## Troubleshooting
| Problem | Diagnosis and resolution |
|---|---|
| Installer unavailable | Installed curl and downloaded the helper correctly |
| Internet connectivity lost | Corrected default routing to the secondary NAT adapter while retaining the lab subnet |
| Windows agent failed to start | Replaced invalid manager placeholder 0.0.0.0 with the actual lab manager address |
| Ubuntu agent disconnected | Restored routing and connectivity to manager ports 1514 and 1515 |
| Suricata startup failure | Corrected interface/configuration issues and verified service status |
| Windows FIM configuration error | Repaired malformed syscheck XML |
| Difficulty finding FIM alerts | Searched by monitored path and human-readable event description |

## Command reference
Historical diagnostic commands:
```bash
ip a
ip route
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard
sudo systemctl status wazuh-agent
sudo systemctl status suricata
sudo tail -n 20 /var/log/suricata/eve.json
sudo tail -n 30 /var/ossec/logs/ossec.log
```

Windows PowerShell:
```powershell
Get-Service WazuhSvc
Restart-Service WazuhSvc
sc.exe query sysmon64
```

## Outcome
Both agents appeared Active. Suricata alerts and Sysmon detections appeared in the dashboard. Windows FIM confirmed creation, modification and deletion alerts. Ubuntu FIM was configured and exercised, but the report does not enumerate each corresponding Linux alert. VirusTotal enrichment was discussed but not implemented as a documented core outcome.

Credentials and personal filesystem identifiers are omitted. No raw screenshots or logs are included in this summary.

Original lab addresses are replaced with role labels for public documentation. Prior Git commits may retain earlier values.
