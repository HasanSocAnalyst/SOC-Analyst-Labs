# SIEM-002 — Encoded PowerShell

**Tools / skills:** SPL, Base64 decoding, process correlation
**MITRE ATT&CK:** T1059.001, T1027, T1082

## Investigation Summary

Investigated Base64-encoded PowerShell execution using Splunk.

## Key Findings

The -EncodedCommand argument decoded to Get-ComputerInfo; Sysmon Event 1 and PowerShell Event 4104 were reviewed; no malicious child processes were observed.

## Evidence

- [DetectPowerShellExecution](evidence/DetectPowerShellExecution.png)
- [ExtractExecutionContext](evidence/ExtractExecutionContext.png)
- [IDscriptBlockEvents](evidence/IDscriptBlockEvents.png)
- [VerifyDecodedCommand](evidence/VerifyDecodedCommand.png)
- [decodedResult](evidence/decodedResult.png)
- [telemetryGeneration](evidence/telemetryGeneration.png)
- [verifyPowerShellTelemetry](evidence/verifyPowerShellTelemetry.png)

## Disposition

Authorized lab activity — benign.

## Skills Demonstrated

SPL, Base64 decoding, process correlation.

Training source: Authorized independent SOC lab.

## Analyst Report

[Read the full analyst report](analyst_report.md)
