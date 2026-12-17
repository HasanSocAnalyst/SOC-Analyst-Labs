# SOC Home Lab Architecture

## Logical Architecture

```mermaid
flowchart TD
    A[Windows 10 Endpoint]
    B[Sysmon]
    C[PowerShell Logging]
    D[Windows Event Logs]
    E[Wazuh Agent]
    F[Splunk Universal Forwarder]
    G[Wazuh Server - Ubuntu]
    H[Splunk Enterprise]
    I[SOC Analyst Workstation]
    J[Wireshark and TShark]
    K[Investigation Reports]

    A --> B
    A --> C
    A --> D
    B --> E
    B --> F
    C --> F
    D --> E
    D --> F
    E --> G
    F --> H
    G --> I
    H --> I
    J --> I
    I --> K

<card gap={2}>
  <title size="md">Architecture preview</title>
  <svg viewBox="0 0 340 285" width="100%">
    <rect x="65" y="8" width="210" height="60" rx="7" fill="#3b82f6" fillOpacity=".1" stroke="#3b82f6"/>
    <text x="170" y="28" textAnchor="middle" fill="currentColor" fontSize="12" fontWeight="bold">Windows 10 Endpoint</text>
    <text x="170" y="44" textAnchor="middle" fill="currentColor" fontSize="10">Sysmon · Event Logs · PowerShell</text>
    <text x="170" y="57" textAnchor="middle" fill="currentColor" fontSize="9">Security telemetry</text>
    {#each [83,257] as x}
      <path d={`M170 68 V80 H${x} V96`} fill="none" stroke="#94a3b8" strokeWidth="1.5"/>
      <path d={`M${x-4} 90 L${x} 97 L${x+4} 90`} fill="#94a3b8"/>
    {/each}
    <rect x="12" y="98" width="142" height="40" rx="6" stroke="#64748b" fill="#64748b" fillOpacity=".07"/>
    <text x="83" y="122" fontSize="11" fill="currentColor" textAnchor="middle">Wazuh Agent</text>
    <rect x="186" y="98" width="142" height="40" rx="6" stroke="#64748b" fill="#64748b" fillOpacity=".07"/>
    <text x="257" y="122" fontSize="11" fill="currentColor" textAnchor="middle">Splunk Forwarder</text>
    {#each [83,257] as x}
      <path d={`M${x} 138 V158`} stroke="#94a3b8" strokeWidth="1.5"/>
      <path d={`M${x-4} 152 L${x} 159 L${x+4} 152`} fill="#94a3b8"/>
    {/each}
    <rect x="12" y="160" width="142" height="42" rx="6" stroke="#14b8a6" fill="#14b8a6" fillOpacity=".1"/>
    <text x="83" y="178" textAnchor="middle" fontSize="12" fontWeight="bold" fill="currentColor">Wazuh Server</text>
    <text x="83" y="191" textAnchor="middle" fontSize="9" fill="currentColor">Alerts and monitoring</text>
    <rect x="186" y="160" width="142" height="42" rx="6" stroke="#f59e0b" fill="#f59e0b" fillOpacity=".1"/>
    <text x="257" y="178" textAnchor="middle" fontSize="12" fontWeight="bold" fill="currentColor">Splunk Enterprise</text>
    <text x="257" y="191" textAnchor="middle" fontSize="9" fill="currentColor">Search and correlation</text>
    <path d="M83 202 V216 H170 V232 M257 202 V216 H170" stroke="#94a3b8" strokeWidth="1.5" fill="none"/>
    <path d="M166 226 L170 233 L174 226" fill="#94a3b8"/>
    <rect x="48" y="234" width="244" height="45" rx="6" stroke="#8b5cf6" fill="#8b5cf6" fillOpacity=".1"/>
    <text x="170" y="252" textAnchor="middle" fontSize="12" fontWeight="bold" fill="currentColor">SOC Analyst Workstation</text>
    <text x="170" y="267" textAnchor="middle" fontSize="10" fill="currentColor">Triage · Investigation · Reporting</text>
  </svg>
  <caption>Simplified logical architecture of your independent SOC lab.</caption>
</card>

## Step 3 — Create SOC Operations

**Estimated time: 2 minutes.**

We'll document the simulated SOC shift you've already started, without claiming that unfinished investigations have been completed.

```bash
cd ~/SOC-Analyst-Labs

mkdir -p SOC-Operations/SOC-SHIFT-001

cat > SOC-Operations/README.md <<'EOF'
# SOC Operations — Alert Triage & Escalation

Simulated security operations shifts focused on developing
practical Tier 1 SOC analyst capabilities.

## Operational Focus

- Alert prioritization
- Security event investigation
- Evidence correlation
- Incident classification
- Escalation decisions
- Analyst documentation

## SOC Shifts

| Shift | Description | Status |
|---|---|---|
| [SOC-SHIFT-001](SOC-SHIFT-001/) | Multi-alert triage and investigation | In progress |

All shifts are independent training simulations.
