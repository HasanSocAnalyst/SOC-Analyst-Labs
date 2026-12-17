# SIEM-005 — PowerShell Network Connection

**Tools / skills:** SPL, network and process correlation
**MITRE ATT&CK:** T1059.001; T1071.001 as behavioral context

## Investigation Summary

Investigated outbound HTTPS activity initiated by PowerShell.

## Key Findings

Sysmon Events 1 and 3 correlated Invoke-WebRequest with a TCP 443 connection to www.microsoft.com.

## Evidence

- [OutboundHTTPStraffic](evidence/OutboundHTTPStraffic.png)
- [PowerShellExec](evidence/PowerShellExec.png)
- [PowerShellNetworkConnect](evidence/PowerShellNetworkConnect.png)
- [SplunkEvent ID1](evidence/SplunkEvent_ID1.png)
- [SplunkEvent ID3](evidence/SplunkEvent_ID3.png)
- [netstat](evidence/netstat.png)

## Disposition

Authorized lab activity — benign.

## Skills Demonstrated

SPL, network and process correlation.

Training source: Authorized independent SOC lab.

## Analyst Report

[Read the full analyst report](analyst_report.md)
