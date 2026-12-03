# Wazuh SIEM Homelab

**Author: Brandon Tran**

Term 1 — Winter 2026 | Collaborative academic Mini SOC project with Michal.

## Project overview

This repository documents one integrated academic SOC lab, with separate technical notes for endpoint and network telemetry.

## Objective
Implement centralized endpoint monitoring, network intrusion detection and file integrity monitoring in an authorized virtual lab.

## Lab architecture

```mermaid
flowchart LR
 U[Ubuntu Desktop / Suricata] --> M[Wazuh manager]
 W[Windows 11 / Sysmon] --> M
 M --> I[Wazuh indexer]
 I --> D[Wazuh dashboard]
```

## Documented validation results

| Test | Observed result | Status |
|---|---|---|
| Windows 11 enrollment | Agent displayed as Active | Passed |
| Ubuntu enrollment | Agent displayed as Active | Passed |
| Sysmon integration | Microsoft-Windows-Sysmon/Operational telemetry collected, including process command-line and parent-child context | Passed |
| Suricata integration | JSON events recorded in eve.json and TCP SYN scan alerts displayed in Wazuh | Passed |
| Windows file creation | File added to the system alert | Passed |
| Windows file modification | Integrity checksum changed alert | Passed |
| Windows file deletion | File deleted alert | Passed |
| Suricata SSH network detection | Archived terminal screenshot shows SSH Login Attempt Detected (custom SID 1000002) | Passed |
| Suricata suspicious DNS detection | Archived terminal screenshot shows Suspicious DNS Query Detected | Passed |

## Technical documentation
- [Suricata IDS rules and validation](docs/suricata-ids.md)
- [Sysmon endpoint monitoring](docs/sysmon.md)
- [Implementation, architecture and troubleshooting](docs/implementation-and-troubleshooting.md)
- [Telemetry configuration examples](configs/README.md)

Ubuntu FIM was configured and exercised; individual Linux file alert outcomes are not enumerated in the original report.

## Findings
Both endpoint agents reported to the Wazuh manager. Sysmon telemetry provided visibility into command discovery and suspicious shell activity. Suricata events provided network detection visibility. File integrity monitoring detected creation, modification and deletion events.

## Evidence and limitations
Results are documented in the Wazuh lab build report, SOC Word document, final SOC presentation and archived Suricata terminal screenshots. SSH network detection does not establish failed SSH authentication or confirm forwarding of that specific alert into Wazuh; those outcomes remain outside the verified scope. Sanitized screenshots and raw event records have not yet been published here. These results describe the previous lab deployment, not a fresh test of the current environment. All testing was scoped to authorized lab systems.

## References
- [Wazuh documentation](https://documentation.wazuh.com/current/)
- [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Suricata documentation](https://docs.suricata.io/)

[Return to portfolio](https://github.com/Brandon-Tran-Cyber/Cybersecurity-homelab)
