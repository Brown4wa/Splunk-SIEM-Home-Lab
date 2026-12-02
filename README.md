# Splunk SIEM Home Lab

A hands-on Security Information and Event Management (SIEM) lab built on **Splunk Enterprise**. I collect real logs from a host I control, simulate attacker activity against it, and write detections that catch each attack — every detection mapped to **MITRE ATT&CK**.

This project supports my path toward **Threat Detection Engineering** and my preparation for the **Splunk Core Certified Power User (SPLK-1002)** exam.

> **Lab constraint:** runs on a single 8 GB Windows host, so Splunk serves as both the SIEM and the monitored endpoint (no separate victim VM). A Universal Forwarder isn't needed on a single box — Splunk reads local logs directly — but the forwarder→indexer pattern is understood and noted for multi-host environments.

---

## Objectives

- Deploy and configure Splunk Enterprise as a standalone SIEM
- Ingest real endpoint telemetry (Windows Security + Sysmon) and practice data
- Simulate a multi-stage attack chain mapped to MITRE ATT&CK
- Write, validate, and tune detection searches in SPL
- Document everything as a reproducible, interview-ready project

---

## Architecture

```mermaid
flowchart LR
    A[Local attack simulation<br/>PowerShell / reg / net use] -- generates events --> H[Windows host<br/>Sysmon + Security logs]
    H -- local monitor input --> S[(Splunk Enterprise<br/>endpoint index)]
    T[Splunk tutorial dataset] --> S
    K[Kali VM - optional] -. planned .-> S
```

| Component | Role | Status |
|---|---|---|
| Splunk Enterprise (Windows host) | SIEM — indexing, search, alerting | ✅ Installed |
| Sysmon (SwiftOnSecurity config) | Deep endpoint telemetry | ✅ Deployed |
| Windows Security log | Logon events (4624/4625) | ✅ Onboarded |
| `endpoint` index | Sysmon + Security telemetry | ✅ Flowing |
| Splunk tutorial dataset (`lab` index) | SPL practice data | ✅ Ingested |
| Kali Linux VM | Network-based attacks | ⬜ Optional / planned |

---

## Lab Phases

| Phase | Description | Status | Docs |
|---|---|---|---|
| 0 | Install Splunk, create indexes | ✅ Complete | [01-splunk-setup.md](docs/01-splunk-setup.md) |
| 0.5 | Ingest tutorial dataset (+ troubleshooting) | ✅ Complete | [02-tutorial-data-ingestion.md](docs/02-tutorial-data-ingestion.md) |
| 1 | Deploy Sysmon, onboard endpoint telemetry | ✅ Complete | [04-sysmon.md](docs/04-sysmon.md) |
| 2 | Simulate attack chain + build detections | ✅ 3 of 4 techniques | [05-attack-chain.md](docs/05-attack-chain.md) |
| 3 | C2 beaconing simulation + detection | ⬜ Planned | — |
| 4 | SOC dashboard summarizing detections | ⬜ Planned | — |
| 5 | Incident report write-up | ⬜ Planned | — |

---

## Detections

| ID | Detection | MITRE ATT&CK | Data Source | Status |
|---|---|---|---|---|
| DET-001 | [Brute force → successful login](detections/DET-001-windows-failed-logons.md) | T1110 – Brute Force | Windows Security (4625/4624) | ✅ Validated |
| DET-003 | [Encoded PowerShell execution](detections/DET-003-encoded-powershell.md) | T1059.001 – PowerShell | Sysmon EID 1 | ✅ Validated |
| DET-004 | [Registry Run Key persistence](detections/DET-004-runkey-persistence.md) | T1547.001 – Run Keys | Sysmon EID 13 | ✅ Validated |
| DET-002 | [SSH brute force by source IP](detections/DET-002-ssh-brute-force.md) | T1110.001 – Password Guessing | Linux auth log | 🔄 Planned |

The full attack chain and simulation commands are documented in [docs/05-attack-chain.md](docs/05-attack-chain.md), with a timeline in [attack-log.md](attack-log.md).

---

## Evidence

Proof of each stage, start to finish. (Full context for each image is in the linked docs.)

**1. SIEM setup — dedicated index created**
![Index settings](screenshots/01-index-settings.png)

**2. Endpoint telemetry deployed — Sysmon installed with a validated config**
![Sysmon install](screenshots/04-sysmon-install.png)

**3. Telemetry flowing and searchable — Sysmon events by type in Splunk**
![Sysmon validation](screenshots/04-validation.png)

**4. DET-003 — Encoded PowerShell execution detected (T1059.001)**
![Encoded PowerShell detection](screenshots/05-det-encoded-powershell.png)

**5. DET-004 — Registry Run Key persistence detected (T1547.001)**
![Run key persistence detection](screenshots/05-det-runkey-persistence.png)

**6. DET-001 — Brute force → successful login detected (T1110)**
![Brute force to compromise detection](screenshots/05-det-bruteforce-compromise.png)

---

## Repository Structure

```
splunk-siem-home-lab/
├── README.md               ← this file
├── PORTFOLIO.md            ← 60-second walkthrough + resume bullets
├── attack-log.md           ← timeline of simulated attacks
├── docs/
│   ├── 01-splunk-setup.md
│   ├── 02-tutorial-data-ingestion.md
│   ├── 04-sysmon.md
│   └── 05-attack-chain.md
├── detections/
│   ├── DET-001-windows-failed-logons.md
│   ├── DET-002-ssh-brute-force.md
│   ├── DET-003-encoded-powershell.md
│   └── DET-004-runkey-persistence.md
└── screenshots/
```

---

## Tools & Technologies

Splunk Enterprise · SPL · Sysmon · Windows Event Logging · `inputs.conf` (detection-as-code) · MITRE ATT&CK · PowerShell

## Skills Demonstrated

- SIEM deployment and index configuration
- Data onboarding and troubleshooting (host/sourcetype validation, modern event-channel inputs)
- Attack simulation across multiple ATT&CK tactics (execution, persistence, credential access)
- Detection engineering in SPL: filtering, `stats` correlation, `eval`/`where` logic
- False-positive analysis and ATT&CK mapping

---

## Lessons Learned

- **Validate data at ingestion, not later.** My first tutorial-data upload looked fine by event count, but every event had the wrong host and mismatched sourcetypes. A quick `stats count by host, sourcetype` caught it before it corrupted any analysis. See [02-tutorial-data-ingestion.md](docs/02-tutorial-data-ingestion.md).
- **Modern logs need config-based inputs.** The Sysmon channel doesn't appear in Splunk's classic event-log picker; onboarding it via `inputs.conf` is both the fix and a "detection-as-code" practice. See [04-sysmon.md](docs/04-sysmon.md).
- **Account lockout is a real brute-force control.** Mid-attack, Windows' default lockout policy locked my test account (`error 1909`), suppressing the success event. It's why attackers pivot to slow password spraying. See [05-attack-chain.md](docs/05-attack-chain.md).
- **Correlation beats single events.** Failed logins alone are noise; failures *followed by* a success is the compromise signal — the difference between an alert and a false alarm.

---

*Last updated: December 2026*
