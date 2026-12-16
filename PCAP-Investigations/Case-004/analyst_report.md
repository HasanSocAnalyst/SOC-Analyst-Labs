# Analyst Investigation Report — Case-004

## 1. Case Metadata

- **Case ID:** PCAP-004
- **Investigation Type:** Network Forensics / Malware
- **Primary Tool:** Wireshark
- **Analysis Tool:** tshark
- **Incident Date:** September 4, 2024 (UTC)
- **Analyst:** Hasan Beatty
- **Affected Host:** DESKTOP-RNVO9AT
- **Internal IP:** 172.17.0.99
- **MAC Address:** 18:3d:a2:b6:8d:c4
- **Associated Account:** afletcher
- **Domain:** bepositive.com
- **Domain Controller:** 172.17.0.17
- **Suspected Malware:** Win32/Koi Stealer
- **Severity:** High
- **Confidence:** High for malicious C2 activity
- **Disposition:** True Positive
- **Assessment:** Tier 2 escalation recommended

## 2. Investigation Summary

A network traffic capture containing 5,091 packets
and approximately 59 minutes of network activity
was investigated to identify suspicious communications,
affected assets and potential incident impact.

Repeated HTTP POST requests and recurring connection
intervals were identified between the workstation
and 79.124.78.197.

Original IDS alerts subsequently corroborated the
independent network findings through malware-specific
Koi Stealer C2 detection signatures.

## 3. Key Findings

### 3.1 Affected Endpoint

The workstation was identified as DESKTOP-RNVO9AT,
using internal IP address 172.17.0.99.

Kerberos analysis identified the associated account
afletcher within the bepositive.com domain.

The domain controller was identified as
WIN-CTL9XBQ9Y19 at 172.17.0.17.

### 3.2 Command-and-Control Communication

The workstation established recurring HTTP
communications with 79.124.78.197 over TCP port 80.

Repeated POST requests to /foots.php were observed,
alongside additional requests to /index.php.

Connection intervals repeatedly clustered around
62 to 90 seconds, with some longer intervals.

The timing and application-layer behavior were
consistent with automated C2 communication.

### 3.3 IDS Alert Correlation

The original IDS alerts reported:

| Signature | Count |
|---|---:|
| ETPRO TROJAN Win32/Koi Stealer CnC Checkin (POST) M2 | 48 |
| ET INFO GENERIC SUSPICIOUS POST to Dotted Quad with Fake Browser 1 | 50 |

Both signatures identified communications from
172.17.0.99 to 79.124.78.197 over TCP port 80.

The first reported detection occurred at 17:35 UTC.

Signature counts may overlap and do not represent
98 unique malicious connections.

### 3.4 Directional Traffic Analysis

| External IP | Inbound Bytes | Outbound Bytes |
|---|---:|---:|
| 79.124.78.197 | 24,643 | 39,589 |
| 46.254.34.201 | 701,293 | 18,378 |

Byte totals represent captured frame lengths,
including protocol overhead, rather than verified
application payload or exfiltrated data.

### 3.5 Secondary External Communication

TLS communications were observed with
46.254.34.201 over TCP port 443.

The TLS Client Hello identified the server name
www.bellantonicioccolato.it.

Traffic was predominantly inbound.

No associated IDS alerts were identified in the
provided alert file. Its relationship to the
suspected malware infection remains undetermined.

### 3.6 Active Directory and RPC Activity

The workstation communicated with the domain
controller using Kerberos, DCE/RPC, DRSUAPI and SAMR.

Observed operations included:

- DsBind
- DsCrackNames
- DsUnbind
- EnumDomains
- LookupDomain
- OpenDomain
- LookupNames
- OpenUser
- QueryUserInfo
- QuerySecurity
- GetGroupsForUser

These operations demonstrate directory and account
information requests.

Their association with malicious activity was not
independently established.

No matching DsGetNCChanges operations were identified
in the decoded RPC export.

Successful DCSync and credential theft were not confirmed.

### 3.7 SMB Resource Activity

Observed network resources included:

- IPC$ share
- SAMR named pipe
- Storage share

SMB session setup, tree connections and named-pipe
communications were observed.

Original IDS alerts also identified SMBv1 usage
and potential SMB and Kerberos exploitation patterns.

Successful exploitation, unauthorized remote
execution and lateral movement were not established.

### 3.8 Incident Timeline

All timestamps are September 4, 2024 (UTC).

| Time | Observed Activity |
|---|---|
| 17:32 | DNS and connectivity activity |
| 17:33 | SMB and IPC$ activity |
| 17:34 | Active Directory and RPC communications |
| 17:35:04 | TLS connection to 46.254.34.201 |
| 17:35:07 | HTTP activity with 79.124.78.197 |
| 17:35 | First reported Koi Stealer IDS detection |
| 17:35-18:31 | Recurring HTTP POST communications |

## 4. Analysis

Repeated HTTP POST requests, recurring connection
intervals and malware-specific IDS signatures provide
strong evidence of malicious C2 communication.

The primary suspected malware family is Koi Stealer.

Internal directory enumeration and SMB activity
increase the potential scope of the investigation,
but do not independently establish attacker intent.

### MITRE ATT&CK Mapping

| Technique | Description | Assessment |
|---|---|---|
| T1071.001 | Web Protocols | Strongly supported |
| T1087.002 | Domain Account Discovery | Behavior observed; intent unconfirmed |
| T1069.002 | Domain Groups Discovery | Behavior observed; intent unconfirmed |
| T1135 | Network Share Discovery | Potential |

Credential dumping, DCSync, lateral movement and
exfiltration techniques were not confirmed.

## 5. Disposition

**True Positive — Malicious C2 Communication**

Severity: High (P2 under an assumed four-level model).

Confidence: High for malicious C2 communication.

The combination of recurring HTTP communications
and malware-specific IDS detections supports
immediate escalation to Tier 2 Incident Response.

Endpoint infection is strongly suspected but requires
host-level verification.

## 6. Recommended Tier 2 Actions

1. Isolate the affected workstation if authorized.
2. Block the primary malicious C2 indicator.
3. Preserve endpoint, authentication and network logs.
4. Investigate malware execution and persistence.
5. Assess potential account and browser credential exposure.
6. Hunt for related communications across other endpoints.
7. Review domain controller SMB and RPC activity.
8. Determine whether sensitive information was exfiltrated.

## 7. Evidence and Limitations

Evidence consists of packet analysis, exported network
records, screenshots and original IDS alert correlation.

See the [evidence directory](evidence/) for supporting
investigation artifacts.

The original PCAP and third-party alert package are
retained locally and are not included in this repository.

Endpoint process telemetry, memory artifacts and
filesystem evidence were unavailable.

The initial infection vector, successful credential
theft, lateral movement and data exfiltration remain
unconfirmed.

This report documents an independent training
investigation, not a production incident response.

## 8. Skills Demonstrated

- Network forensic analysis
- Wireshark and tshark
- Malware traffic identification
- C2 beaconing investigation
- Directional traffic analysis
- Kerberos and Active Directory analysis
- RPC, DRSUAPI and SAMR investigation
- SMB resource analysis
- IDS signature correlation
- MITRE ATT&CK mapping
- Incident timeline reconstruction
- Evidence-based Tier 2 escalation
