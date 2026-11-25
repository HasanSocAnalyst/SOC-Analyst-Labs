# Case-010 — Splunk Detection Rule Development and Validation

## Case Overview

| Field | Details |
|---|---|
| Case ID | SIEM-010 |
| Category | Detection Engineering |
| Tool | Splunk Enterprise 10.4.3 |
| Analysis | Windows Process Creation |
| Data Source | Sysmon Event ID 1 |
| Index | windows |
| Endpoint | DESKTOP-H6JV6VE5 |
| MITRE ATT&CK | T1087.001 — Local Account Discovery |
| Disposition | Validated Detection — Authorized Lab Activity |
| Status | Completed — Tier 1 / Beginner Tier 2 assessment |

## Investigation Summary

A Splunk detection was developed to identify Windows local account discovery through net.exe and net1.exe process execution.

Historical telemetry revealed recurring account enumeration initiated by the Wazuh agent. Parent-process and user attribution were analyzed to distinguish automated security software activity from interactive command execution.

The detection was tuned and validated using controlled positive and negative tests. The final search identified authorized account discovery while excluding unrelated net help activity.

## Key Findings

- Verified 42,694 process-creation events.
- Initial detection returned 182 historical matches.
- Identified recurring Wazuh-agent account enumeration.
- Confirmed interactive execution under the SOC_Lab account.
- Identified PowerShell to net.exe to net1.exe process chain.
- Tuned detection returned 118 historical matches.
- Positive test successfully detected net user.
- Negative test successfully excluded net help.
- Documented detection limitations and tuning tradeoffs.

## Evidence

- [Sysmon Telemetry](evidence/01-sysmon-telemetry.png)
- [Initial Detection](evidence/02-initial-detection.png)
- [Positive Validation](evidence/03-positive-validation.png)
- [Historical Tuning](evidence/04-historical-tuning.png)
- [Negative Test Telemetry](evidence/05-negative-test-telemetry.png)
- [Final Detection Validation](evidence/06-final-detection-validation.png)

## Analyst Report

[Read the Full Analyst Report](analyst_report.md)

[View the Validated SPL Detection Rule](detection_rule.spl)

## Disposition

**Validated Detection — Authorized Lab Activity.**

The detection successfully identified the controlled account-discovery command and excluded the unrelated negative test.

No security incident or escalation was required.

## Skills Demonstrated

- Splunk SPL detection development
- Windows Sysmon telemetry analysis
- Process and command-line analysis
- Parent-child process correlation
- User attribution
- Detection tuning
- Positive and negative validation
- MITRE ATT&CK mapping
- Detection limitation assessment

## Investigation Limitations

The detection was validated against controlled home-lab activity rather than production enterprise traffic.

The Wazuh parent-process exclusion may introduce detection blind spots and does not exclude all descendant processes.

Historical search counts were collected using different search conditions and do not establish a measured false-positive reduction.

The detection was validated as an SPL search, not deployed as a scheduled production alert.

## Training Source

Independent Windows and Splunk cybersecurity home lab.

