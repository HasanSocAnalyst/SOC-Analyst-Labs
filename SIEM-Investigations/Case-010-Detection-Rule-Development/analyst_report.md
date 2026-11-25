# Analyst Investigation Report — Case-010

## 1. Case Metadata

- **Case ID:** SIEM-010
- **Investigation Type:** Detection Rule Development and Validation
- **Primary Tool:** Splunk Enterprise 10.4.3
- **Analysis Tool:** Search Processing Language (SPL)
- **Data Source:** Windows Sysmon Event ID 1
- **Index:** windows
- **Endpoint:** DESKTOP-H6JV6VE5
- **Test Account:** SOC_Lab
- **MITRE ATT&CK:** T1087.001 — Local Account Discovery
- **Disposition:** Validated Detection — Authorized Lab Activity
- **Assessment:** Positive and negative validation passed

## 2. Investigation Summary

A Splunk detection was developed to identify Windows account-discovery activity associated with net.exe and net1.exe.

Historical process telemetry was reviewed to establish detection coverage and identify recurring legitimate activity.

Initial validation results included automated account enumeration initiated by the Wazuh agent rather than the manually executed test command.

Additional process and user analysis confirmed the controlled account-discovery activity.

The detection was subsequently tuned and validated against positive and negative test commands.

## 3. Key Findings

### 3.1 Telemetry Verification

- Windows telemetry was available in the windows index.
- Initial telemetry search identified 42,694 EventCode 1 records.
- Process image and command-line fields were available.
- Parent-process and user fields supported execution attribution.

### 3.2 Initial Detection

The initial SPL detection returned 182 historical matches involving net.exe and net1.exe account-discovery activity.

Recurring events showed wazuh-agent.exe launching net.exe under the NT AUTHORITY\SYSTEM account.

The associated net1.exe child processes were also recorded.

### 3.3 Positive Validation

On November 23, 2026, an authorized net user command was executed from PowerShell under the SOC_Lab account.

Observed process execution:

- 21:27:22.637 — net.exe
- 21:27:22.660 — net1.exe

Process chain:

PowerShell -> net.exe -> net1.exe

The command-line arguments and user attribution confirmed that the events corresponded to the controlled test.

### 3.4 Detection Tuning

The detection was refined using executable names, command-line arguments, and parent-process filtering.

Direct process activity initiated by wazuh-agent.exe was excluded as a lab-specific tuning measure.

The tuned historical search returned 118 matching events.

Some SYSTEM-owned net1.exe descendant events remained visible because their immediate parent was net.exe rather than wazuh-agent.exe.

### 3.5 Negative Validation

The net help command was executed to determine whether unrelated use of the same executable would trigger the detection.

Observed process execution:

- 21:39:14.790 — net.exe
- 21:39:14.811 — net1.exe

The broad process search returned four events covering both test commands.

The final tuned detection returned only the two net user events.

The negative test was successfully excluded.

## 4. Analysis

Windows account discovery is associated with MITRE ATT&CK technique T1087.001.

The execution of net user may indicate account enumeration, but the command is also used for legitimate administrative and security operations.

Initial results demonstrated the importance of verifying process ownership and parent-process relationships before attributing activity to a specific user.

The detection successfully differentiated the tested account-discovery command from unrelated net help execution.

The Wazuh exclusion was introduced to reduce recurring automated activity within the home-lab environment.

However, excluding processes based on parent executable names alone may create detection blind spots.

The rule identifies behavior requiring contextual analysis rather than independently establishing malicious activity.

## 5. Disposition

**Validated Detection — Authorized Lab Activity.**

Positive Test: Passed.

Negative Test: Passed.

The controlled account-discovery activity was successfully detected, while unrelated command execution was excluded.

No malicious activity was established.

No incident escalation was required.

## 6. Recommended Tier 2 Actions

- Review detection performance against broader endpoint telemetry.
- Validate additional account-discovery command variations.
- Evaluate process ancestry before implementing exclusions.
- Verify approved security-agent paths and execution context.
- Assess potential detection blind spots introduced by exclusions.
- Correlate account discovery with authentication and other endpoint activity.
- Perform peer review before scheduled alert deployment.
- Monitor detection performance and recurring benign activity.

## 7. Evidence and Limitations

Evidence is preserved in the accompanying evidence directory.

The validated SPL search is preserved in detection_rule.spl.

Testing was conducted using authorized Windows commands in an independent home lab.

The initial and tuned historical searches used different search conditions and time boundaries. Their counts do not establish a verified false-positive reduction.

The Wazuh exclusion applies to direct parent-process activity and does not remove all descendant events.

The rule was not tested against every account-discovery method or command variation.

The detection was validated through manual SPL searches. Scheduled alert deployment and production performance were outside the investigation scope.

## 8. Skills Demonstrated

- Splunk detection engineering
- SPL query development
- Windows process telemetry analysis
- Sysmon Event ID 1 investigation
- Parent-child process correlation
- User and command-line attribution
- Detection tuning
- Positive and negative testing
- MITRE ATT&CK mapping
- Evidence-based security reporting

