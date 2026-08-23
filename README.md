# Endpoint Security & Monitoring — Wazuh Cloud Implementation

## Objective
Protect Internee.pk's devices and servers from malware and unauthorized access by deploying
an Endpoint Detection and Response (EDR) solution, enabling continuous monitoring of file
integrity and system activity, and configuring automated alerts for suspicious behavior.

## Tools & Data Sources
- **Wazuh Cloud** — SIEM/XDR platform (manager, dashboard, alerting engine)
- **Sysmon** (SwiftOnSecurity config) — deep process, registry, and network visibility
- **MalwareBazaar (abuse.ch)** — public threat intelligence feed of known malware hashes

## What Was Built

### 1. EDR Deployment
Wazuh agents deployed and enrolled on two Windows endpoints, reporting live to a
Wazuh Cloud manager.

### 2. File Integrity Monitoring (FIM)
Real-time monitoring enabled on target directories. Verified working — file
modifications are detected and alerted within seconds (Rule 550).

### 3. Sysmon Integration
Sysmon installed on both endpoints and its event log forwarded into Wazuh, giving
visibility into every process creation, including full command-line arguments.

### 4. Custom Detection Rules
| Rule ID | Level | Detects |
|---|---|---|
| 100002 | 12 (High) | PowerShell executed with an encoded (`-enc`) command — a common attacker evasion technique |
| 100003 | 15 (Critical) | A file's MD5 hash matches a known-malware hash from MalwareBazaar |

### 5. Threat Intelligence Integration
Recent malware hashes pulled from MalwareBazaar, converted into a Wazuh CDB list
(`malware_hashes.txt`), and wired into Rule 100003. Detection validated using the
industry-standard EICAR test file — Wazuh correctly matched its hash and raised a
critical alert.

## Repo Contents
- `local_rules.xml` — custom detection rules (100002, 100003)
- `malware_hashes.txt` — MalwareBazaar-derived CDB threat-intel list
- `scripts/` — PowerShell scripts used for CSV→CDB conversion and EICAR validation
- `Endpoint_Security_Monitoring_Report.docx` — full write-up with screenshots and
  troubleshooting notes

## Results
Both custom rules were independently tested and confirmed firing correctly in the
Wazuh dashboard, with real, reproducible evidence captured in the attached report.
