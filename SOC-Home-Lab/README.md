# SOC Home Lab — Security Monitoring & Investigation

## Overview

Independent virtualized SOC environment built to develop
practical skills in security monitoring, threat detection,
alert triage, incident investigation, and reporting.

## Technology Stack

| Technology | Purpose |
|---|---|
| VirtualBox | Virtualized lab infrastructure |
| Windows 10 | Endpoint telemetry and controlled simulations |
| Ubuntu Linux | Security monitoring infrastructure |
| Splunk Enterprise | Log analysis and event correlation |
| Wazuh | Endpoint monitoring and alert detection |
| Sysmon | Windows process and network telemetry |
| PowerShell Logging | Script execution visibility |
| Wireshark / TShark | Network traffic analysis |

## Operational Workflow

1. Generate controlled security events.
2. Collect endpoint telemetry.
3. Review SIEM alerts and relevant logs.
4. Correlate process, authentication, and network activity.
5. Classify findings and recommend response actions.
6. Document supporting evidence and investigation limitations.

## Architecture

[View logical lab architecture](architecture.md)

## Supporting Investigations

- [Splunk SIEM Investigations](../SIEM-Investigations/)
- [Wazuh Investigations](../Wazuh-Investigations/)
- [Network Forensics](../PCAP-Investigations/)
- [Linux Investigations](../Linux-Investigations/)

## Skills Demonstrated

SIEM monitoring, endpoint telemetry, SPL, log correlation,
alert triage, network analysis, and incident documentation.

Environment: Independent cybersecurity training lab.
