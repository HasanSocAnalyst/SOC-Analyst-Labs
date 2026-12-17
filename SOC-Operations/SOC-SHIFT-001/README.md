# SOC-SHIFT-001 — Multi-Alert Triage

## Investigation Summary

Simulated SOC shift involving five security alerts
requiring prioritization and investigation.

## Initial Alert Queue

| Priority | Alert ID | Description |
|---|---|---|
| 1 | ALT-002 | Failed authentication followed by success |
| 2 | ALT-001 | Suspicious PowerShell upload activity |
| 3 | ALT-004 | Suspicious outbound HTTPS traffic |
| 4 | ALT-005 | Suspicious scheduled task |
| 5 | ALT-003 | Reported phishing email with no clicks |

## Initial Findings — ALT-002

- Detection source: Splunk
- Source IP: 10.10.20.87
- Source address: Private IPv4 range
- Windows Logon Type: 3 (Network)
- Failed authentication interval: Approximately 13 seconds

## Next Action

Investigate the source endpoint and authentication
context to determine whether the activity represents
legitimate access or potential compromise.

## Disposition

Investigation in progress. Final classification
and escalation decisions remain pending.

## Skills Demonstrated

Alert prioritization, authentication analysis,
initial triage, and investigation planning.

Training source: Independent SOC simulation.
