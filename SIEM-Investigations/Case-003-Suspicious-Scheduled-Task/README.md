# SIEM-003 — Scheduled Task Persistence

**Tools / skills:** SPL, scheduled task analysis, event correlation
**MITRE ATT&CK:** T1053.005, T1059.001

## Investigation Summary

Investigated creation of the UpdaterTask scheduled task.

## Key Findings

The ONLOGON trigger configured PowerShell Get-Date; Windows Event 4698 and Sysmon process creation were reviewed; no encoded PowerShell or external connection was observed.

## Evidence

- [CreationOfTask](evidence/CreationOfTask.png)
- [GeneratedTelemetry](evidence/GeneratedTelemetry.png)
- [PowerShellTask](evidence/PowerShellTask.png)
- [SchTasksCommandExec](evidence/SchTasksCommandExec.png)
- [TaskDetails](evidence/TaskDetails.png)

## Disposition

Authorized lab activity — benign.

## Skills Demonstrated

SPL, scheduled task analysis, event correlation.

Training source: Authorized independent SOC lab.

## Analyst Report

[Read the full analyst report](analyst_report.md)
