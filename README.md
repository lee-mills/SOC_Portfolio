# Security Operations (SOC) Home Lab & Detection Portfolio

Hands-on detection engineering, host log verification, and automated SIEM-to-ITSM incident response workflows built on a local Linux, Wazuh, and ServiceNow environment.

## Lab Architecture & Telemetry Pipeline

```text
[Fedora Linux Workstation] --> [Wazuh Agent] --> [Wazuh Manager & Indexer (Podman)] --> [Custom Webhook] --> [ServiceNow ITSM]
   (sshd / journald logs)       (Telemetry)        (Rule Engine & MITRE Mapping)        (JSON Alert POST)     (Automated Ticket)
```

| Component | Technology / Role | Purpose |
| :--- | :--- | :--- |
| **Endpoint / Target** | Fedora Linux 44 Workstation | Generates native `sshd` and `systemd-journald` security telemetry |
| **SIEM & XDR Stack** | Wazuh v4.14.11 (Podman) | Log ingestion, rule correlation, MITRE ATT&CK mapping, and alerting |
| **SOAR / Integration** | Custom Python Webhook | Triggers on high-severity rules and dispatches structured JSON alerts |
| **Ticketing / ITSM** | ServiceNow Developer Instance | Automated incident creation, analyst triage notes, and ticket closure |

## Portfolio Directory & Labs

| Directory / Lab | Focus Area | MITRE ATT&CK | Status |
| :--- | :--- | :--- | :--- |
| [`01-ssh-brute-force/`](./01-ssh-brute-force/) | SSH Brute-Force Detection, Host Log Verification & Automated ServiceNow Ticketing | `T1110` (Brute Force) | In Progress |
| [`wazuh-setup/`](./wazuh-setup/) | Containerized Wazuh Deployment & Endpoint Agent Onboarding | — | In Progress |
| [`custom-rules/`](./custom-rules/) | Custom Wazuh Detection Rules & Decoders | — | Planned |
| [`incident-reports/`](./incident-reports/) | Full Tier 2 SOC Incident Reports (Timeline, IoCs, Remediation) | — | Planned |

## Operational Security & Sanitization Notice

All hostnames, IP addresses, usernames, credentials, and instance identifiers in this repository are sanitized or scoped strictly to an isolated local lab environment.
