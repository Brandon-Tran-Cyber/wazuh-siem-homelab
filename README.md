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
Results are documented in the Wazuh lab build report, SOC Word document, final SOC presentation and archived Suricata terminal screenshots. SSH network detection does not establish failed SSH authentication or confirm forwarding of that specific alert into Wazuh; those outcomes remain outside the verified scope. A redacted Sysmon screenshot is published; other raw event records are withheld. These results describe the previous lab deployment, not a fresh test of the current environment. All testing was scoped to authorized lab systems.

## References
- [Wazuh documentation](https://documentation.wazuh.com/current/)
- [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Suricata documentation](https://docs.suricata.io/)

[Return to portfolio](https://github.com/Brandon-Tran-Cyber/Cybersecurity-homelab)

## Implementation methodology

The collaborative lab used four virtual machines: Ubuntu Server for Wazuh manager/indexer/dashboard, Windows 11 for Sysmon and agent telemetry, Ubuntu Desktop for Suricata and agent telemetry, and Kali for controlled test traffic. Host-only connectivity supported internal communication; NAT connectivity supported package installation. The original Wazuh deployment used the 4.7 installer; this is historical documentation, not a recommendation to install that version today.

| Stage | Implementation and validation |
|---|---|
| Manager | Installed components and checked manager, indexer and dashboard service status |
| Agent enrollment | Corrected manager address and routing; both endpoint agents appeared Active |
| Network telemetry | Configured JSON collection from Suricata eve.json; verified TCP SYN alerts in Wazuh |
| Endpoint telemetry | Configured Microsoft-Windows-Sysmon/Operational collection; reviewed process context |
| Integrity monitoring | Corrected syscheck XML and exercised controlled file operations |

## Troubleshooting and lessons

A wrong default route interrupted external connectivity; correcting routing restored access while retaining internal communication. An invalid manager placeholder prevented Windows agent startup. Suricata interface configuration and malformed syscheck XML required correction before collection worked. Searching for human-readable file event descriptions was more useful than searching only for the internal module name. An installer compatibility bypass was used in the historical lab; supported operating systems should be preferred in a new deployment.

## Evidence and next validation

[Redacted Sysmon process creation screenshot](sysmon-event-1.png) is published. Other raw records remain private. Future tests should verify Linux FIM event-by-event, measure alert delivery latency and correlate a controlled failed authentication event with host audit logs. These tests are proposed, not completed.
