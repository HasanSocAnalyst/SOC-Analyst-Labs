# SIEM-001 — PowerShell Enumeration

**Tools / skills:** Splunk, Sysmon, PowerShell, timeline analysis
**MITRE ATT&CK:** T1059.001, T1057, T1007, T1016, T1082

## Investigation Summary

Correlated PowerShell script-block and Sysmon process creation telemetry in Splunk.

## Key Findings

Event 4104 recorded enumeration commands; Sysmon Event 1 established process context; a reconnaissance timeline was built.

## Evidence

- [Count ParentImage](evidence/Count_ParentImage.png)
- [GetComputer Info](evidence/GetComputer_Info.png)
- [Get service](evidence/Get_service.png)
- [PowerShell processCreation](evidence/PowerShell_processCreation.png)
- [eventID 4104](evidence/eventID_4104.png)
- [eventID count](evidence/eventID_count.png)
- [powerShell operational](evidence/powerShell_operational.png)
- [process exec timeline](evidence/process_exec_timeline.png)

## Disposition

Authorized lab activity — benign.

## Skills Demonstrated

Splunk, Sysmon, PowerShell, timeline analysis.

Training source: Authorized independent SOC lab.

## Analyst Report

[Read the full analyst report](analyst_report.md)
