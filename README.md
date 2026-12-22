# Mini SOC Operations & Threat Detection Lab

A home SOC lab built with **Wazuh 4.14.11** (Ubuntu Server) monitoring a **Windows 11** endpoint in VirtualBox. All activity was self-generated test activity.

## Architecture
Windows 11 (`Win11-Lab`, Wazuh agent) -> NAT Network 10.0.2.0/24 -> Ubuntu (`soc-server`: manager, indexer, dashboard)

## What it covers
| Use case | Windows event / source | Wazuh rule |
|---|---|---|
| Failed logons | 4625 | 60122 |
| Successful logons | 4624 | 60118 |
| File integrity monitoring | syscheck | 554, 550 |
| PowerShell test (custom) | 4104 | 100501 |
| Process creation (custom) | 4688 | 100502 |

Custom rules: [rules/local_rules.xml](rules/local_rules.xml)

## Key finding
Five failed logons in 26 seconds were followed by a successful logon 21 seconds later (my own test). Wazuh mapped the failures to T1531; T1110 (Brute Force) fits better.

## Troubleshooting
- A rule placed outside `<group>` stopped the ruleset loading.
- Rule 91816 only matches certain environment variables, so I moved the custom rule to parent 91802.

## Known limitations / next steps
- Rule 100501 matches a test string, not encoded execution in general.
- Rule 100502 fires on every process and is noisy.
- No brute-force correlation alert demonstrated yet.
- Plan: command-line auditing, `-EncodedCommand` detection, correlation rule, Sysmon.

## Screenshots

### Nat network
![Nat network](screenshots/01-nat-network.png)

### Wazuh services
![Wazuh services](screenshots/02-wazuh-services.png)

### Agent active
![Agent active](screenshots/03-agent-active.png)

### Dashboard
![Dashboard](screenshots/04-dashboard.png)

### Failed logons
![Failed logons](screenshots/05-failed-logons.png)

### Successful logons
![Successful logons](screenshots/06-successful-logons.png)

### Fim alerts
![Fim alerts](screenshots/07-fim-alerts.png)

### Scriptblock logging
![Scriptblock logging](screenshots/08-scriptblock-logging.png)

### Encoded test
![Encoded test](screenshots/09-encoded-test.png)

### Rule 100501 alerts
![Rule 100501 alerts](screenshots/10-rule-100501-alerts.png)

### Rule 100502 alerts
![Rule 100502 alerts](screenshots/11-rule-100502-alerts.png)

## Phase 2 – Incident Response: Process Containment

A controlled process containment demonstration was performed on the Windows 11 endpoint using PowerShell.

### Steps Performed

1. Started Notepad as a harmless test process.
2. Identified the running process and recorded its Process ID (PID).
3. Used the `Stop-Process` command to terminate the process.
4. Verified that the process was no longer running using `Get-Process`.

### Result

The Notepad process was successfully terminated, and verification confirmed that it was no longer running.

### Evidence

![Phase 2 - Process Containment](screenshots/phase2-Process-Containment.png)
