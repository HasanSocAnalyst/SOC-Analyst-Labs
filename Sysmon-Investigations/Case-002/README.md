# Case 002 - PowerShell ExecutionPolicy Bypass

## Scenario

A PowerShell process was launched using the ExecutionPolicy Bypass flag.

## Objective

Determine:

- What process was executed
- Which Sysmon event was generated
- Whether the activity appears malicious

## Tools Used

- Sysmon
- Event Viewer
- PowerShell

## Findings

- Event ID 1 detected
- PowerShell launched with:
  -ExecutionPolicy Bypass
  -NoProfile

## Classification

Benign Administrative Activity

## Evidence Files

- [powershell Command](screenshots/powershell_Command.png)
- [sysmon event1](screenshots/sysmon_event1.png)

## Analyst Report

[Read the full analyst report](report.md)
