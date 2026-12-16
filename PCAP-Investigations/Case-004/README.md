# Case-004 — Koi Stealer Malware and C2 Investigation

## Case Overview

| Field | Details |
|---|---|
| Case ID | PCAP-004 |
| Category | Network Forensics / Malware Investigation |
| Tool | Wireshark |
| Analysis | tshark, IDS Alert Correlation, Threat Intelligence |
| Incident Date | September 4, 2024 (UTC) |
| Affected Host | DESKTOP-RNVO9AT |
| Internal IP | 172.17.0.99 |
| Associated Account | afletcher |
| Domain | bepositive.com |
| Primary C2 Indicator | 79.124.78.197 |
| Suspected Malware | Win32/Koi Stealer |
| Severity | High |
| Disposition | True Positive — Malicious C2 Communication |
| Status | Completed — Tier 1 Assessment |

## Investigation Summary

Conducted an independent network forensic investigation
of a real-world-derived malware traffic capture involving
a potentially compromised Windows workstation within
an Active Directory environment.

Identified recurring HTTP POST communications,
investigated internal authentication and network resource
activity, and correlated network evidence with original
IDS signatures identifying Koi Stealer C2 check-ins.

## Key Findings

- Identified the affected workstation and associated
  domain account.
- Observed repeated HTTP POST requests to 79.124.78.197.
- Identified recurring connection intervals consistent
  with automated C2 communication.
- Correlated traffic with 48 Koi Stealer IDS signature
  matches and 50 generic suspicious POST matches.
- Examined DRSUAPI, SAMR, Kerberos and SMB activity.
- Identified IPC$, SAMR and Storage resource activity.
- Distinguished observed network behavior from
  unconfirmed credential theft and lateral movement.
- Recommended immediate Tier 2 escalation.

## Evidence

<!-- EVIDENCE_START -->
<!-- EVIDENCE_END -->

## Analyst Report

[Read the Full Analyst Report](analyst_report.md)

## Disposition

**True Positive — Malicious C2 Communication**

Network behavior and malware-specific IDS signatures
strongly support suspected Koi Stealer infection.
High-severity escalation is recommended.

## Skills Demonstrated

- Network packet analysis
- Malware traffic investigation
- Command-and-control detection
- Beaconing interval analysis
- Active Directory network forensics
- RPC, DRSUAPI and SAMR analysis
- SMB and Kerberos investigation
- IDS alert correlation
- Threat intelligence assessment
- MITRE ATT&CK mapping
- Incident classification and escalation

## Investigation Limitations

Endpoint telemetry was unavailable. Initial infection,
malware execution, credential theft, lateral movement
and successful data exfiltration were not independently
confirmed.

## Training Source

Independent investigation of the September 4, 2024
traffic analysis exercise from
[Malware Traffic Analysis](https://www.malware-traffic-analysis.net/).

Original capture and IDS alerts were provided by the
training source. Investigation findings and reporting
were independently developed as a training exercise.
