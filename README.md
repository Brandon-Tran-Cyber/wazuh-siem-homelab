# Wazuh SIEM Homelab

**Author: Brandon Tran**

## Objective
Document centralized endpoint monitoring, authentication event analysis and detection coverage using Wazuh in an authorized virtual lab.

**Status:** Documentation in progress; deployment and test results require verification.

## Proposed architecture

```mermaid
flowchart LR
 U[Ubuntu agent] --> M[Wazuh manager]
 W[Windows agent with Sysmon] --> M
 M --> I[Wazuh indexer]
 I --> D[Wazuh dashboard]
```

## Implementation plan
1. Verify Wazuh server health and version.
2. Enroll Ubuntu and Windows agents using version-matched instructions.
3. Verify connectivity and authentication log collection.
4. Configure Sysmon telemetry and collection.
5. Generate controlled failed logins using a dedicated lab account.
6. Investigate alerts, timestamps, source and affected account.
7. Document detection gaps and remediation.

## Validation

| Test | Expected outcome | Actual result |
|---|---|---|
| Agent enrollment | Agent appears active | Pending verification |
| Linux failed login | Authentication event collected | Pending verification |
| Windows telemetry | Relevant event ingested | Pending verification |
| Alert investigation | Event details support triage | Pending verification |

## Evidence
Only sanitized screenshots and logs from actual lab tests will be published. No production systems or third-party targets are in scope.

## References
- [Wazuh documentation](https://documentation.wazuh.com/current/)
- [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)

[Return to portfolio](https://github.com/Brandon-Tran-Cyber/Cybersecurity-homelab)
