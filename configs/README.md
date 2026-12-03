# Telemetry configuration examples
Author: Brandon Tran

These XML fragments reconstruct settings described in the April 2026 build report; they are not verbatim exports. Merge into the appropriate existing ossec.conf sections rather than replacing the complete file. Back up configuration and validate before restarting services.

## Ubuntu: Suricata collection
```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

## Windows: Sysmon collection
```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

## Windows: FIM directory
Within the existing syscheck section:
```xml
<directories realtime="yes" report_changes="yes">C:\FIM-Test</directories>
```

## Linux: FIM directory
The report documents a dedicated home-directory test folder. The following is a sanitized illustrative equivalent; the exact original options were not recovered.
```xml
<directories realtime="yes">/home/labuser/FIM-Test</directories>
```

## Verification
Check agent service status, review agent logs and confirm events arrive in the dashboard. No credentials, keys or original full configuration files are published.
