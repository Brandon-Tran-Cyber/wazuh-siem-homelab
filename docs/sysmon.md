# Sysmon Endpoint Monitoring

Author: Brandon Tran

Part of a collaborative Mini SOC coursework project with Michal, April 2026.

## Implementation
Windows 11 endpoint at WINDOWS-ENDPOINT. Sysmon was installed using the SwiftOnSecurity configuration, and the service was verified running using `sc.exe query sysmon64`. The Wazuh agent collected Microsoft-Windows-Sysmon/Operational events.

## Validation
Controlled process activity included `whoami`, `ipconfig` and `notepad.exe`. Event Viewer was filtered to Event ID 1 (Process Create).

| Evidence | Result |
|---|---|
| Sysmon installation and running service (Word report pp.2–3) | Confirmed |
| Process creation for whoami, ipconfig and Notepad (Word report p.3) | Documented |
| Event ID 1 screenshot with Notepad image and process ID (presentation slide 4) | Confirmed |
| Wazuh collection and suspicious shell/discovery telemetry (build report) | Documented |

Slide 4 shows 24 filtered process creation events and a selected Notepad event dated April 8, 2026. Process names, command lines, user context, timestamps and parent process information are useful for investigating suspicious execution. The screenshot does not independently establish every field for every process. The report also lists a test account creation command, but its matching event is not independently established.

## Limitations
Process creation is telemetry, not proof of malicious activity. Original screenshots and raw event exports remain unpublished. The original configuration file is not reproduced here.

## References
- SOC Word document, pp.2–3.
- SOC Final Project presentation, slide 4.
- Wazuh lab build report, April 2026.
- [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [SwiftOnSecurity configuration](https://github.com/SwiftOnSecurity/sysmon-config)

Original lab addresses are replaced with role labels for public documentation. Prior Git commits may retain earlier values.

## Recommended event correlation
Compare Event ID 1 timestamps, process GUID, image, command line and parent image between Event Viewer and Wazuh. Treat process execution as context rather than a standalone malicious verdict. This is a proposed validation workflow.


## Technical evidence

![Redacted screenshot from the collaborative April 2026 SOC presentation showing Sysmon Event ID 1 (process creation). This demonstrates endpoint telemetry, not malicious execution.](../sysmon-event-1.png)

*Redacted screenshot from the collaborative April 2026 SOC presentation showing Sysmon Event ID 1 (process creation). This demonstrates endpoint telemetry, not malicious execution.*
