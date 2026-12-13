# Lab Setup & Environment Architecture

Environment setup for the local SOC home lab running container-based Wazuh telemetry, native host agent collection, and ServiceNow incident integration.

## Environment Components

| Layer | Component | Configuration & Role |
| :--- | :--- | :--- |
| **Host OS** | Fedora Linux 44 (KDE Plasma) | Local workstation host (`15.5 GiB` RAM, `btrfs`, `systemd-journald`) |
| **Wazuh Stack** | Wazuh v4.14.11 (`Podman`) | Manager, Indexer, and Dashboard containers (`https://127.0.0.1`) |
| **Endpoint Agent** | Wazuh Agent (`001`) | Installed natively on Fedora 44 and reporting as active to the manager |
| **ITSM Integration** | ServiceNow PDI & Custom Script | Machine integration user (`itil` role) receiving alerts via `custom-servicenow` |

## Agent Verification

![Wazuh Agent Active](./01-fedora-agent-active.png)

## Sanitization & Scope

All instance URLs, credentials, host identifiers, and network details in this lab are isolated to a local development environment.
