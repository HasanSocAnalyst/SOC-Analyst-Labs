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

## Evidence Files

- [01 capture overview](evidence/01-capture-overview.png)
- [02 protocol hierarchy](evidence/02-protocol-hierarchy.png)
- [03 ethernet conversations](evidence/03-ethernet-conversations.png)
- [04 ipv4 conversations](evidence/04-ipv4-conversations.png)
- [05 suspicious ip communications](evidence/05-suspicious-ip-communications.png)
- [06 workstation domain controller activity](evidence/06-workstation-domain-controller-activity.png)
- [07 suspicious dns activity](evidence/07-suspicious-dns-activity.png)
- [08 suspicious http requests](evidence/08-suspicious-http-requests.png)
- [09 suspicious tls connections](evidence/09-suspicious-tls-connections.png)
- [10 suspicious communication timeline](evidence/10-suspicious-communication-timeline.png)
- [11 threat intelligence ip1](evidence/11-threat-intelligence-ip1.png)
- [12 threat intelligence ip2](evidence/12-threat-intelligence-ip2.png)
- [13 threat intelligence domain](evidence/13-threat-intelligence-domain.png)
- [14 domain controller rpc activity](evidence/14-domain-controller-rpc-activity.png)
- [15 smb activity review](evidence/15-smb-activity-review.png)
- [16 security alert correlation](evidence/16-security-alert-correlation.png)
- [17 network resource access](evidence/17-network-resource-access.png)
- [18 directional data volume](evidence/18-directional-data-volume.png)
- [19 beaconing intervals](evidence/19-beaconing-intervals.png)
- [20 koi stealer http posts](evidence/20-koi-stealer-http-posts.png)
