# SIEM-004 — Registry Run Key Persistence

**Tools / skills:** SPL, registry forensics, persistence detection
**MITRE ATT&CK:** T1547.001, T1059.001

## Investigation Summary

Investigated a Windows Run registry value using Splunk.

## Key Findings

Sysmon Event 13 recorded the WindowsUpdate value pointing to notepad.exe; PowerShell was identified as the modifying process.

## Evidence

- [findRegistry runKey Mod](evidence/findRegistry_runKey_Mod.png)
- [notepadExe](evidence/notepadExe.png)
- [windowsCommand](evidence/windowsCommand.png)

## Disposition

Authorized lab activity — benign.

## Skills Demonstrated

SPL, registry forensics, persistence detection.

Training source: Authorized independent SOC lab.

## Analyst Report

[Read the full analyst report](analyst_report.md)
