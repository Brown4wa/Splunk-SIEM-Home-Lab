# 04 – Endpoint Telemetry with Sysmon (Stage 1)

**Status:** ✅ Core pipeline complete
**Index:** `endpoint`
**Date:** December 1, 2026

## Why

Windows Security logs tell me *who logged on*, but not *what ran*. For real detection I need process creation, network connections, and registry changes — the telemetry attackers actually touch. So I deployed **Sysmon** on the host (which is both my SIEM and my monitored endpoint in this single-box lab) using a community-maintained configuration.

## What I did

### 1. Deployed Sysmon with a tuned config

I downloaded Sysmon from Sysinternals and **SwiftOnSecurity's `sysmonconfig.xml`** — a community config that keeps high-value events and filters noise, so my index isn't flooded with benign activity. I installed it from an administrator PowerShell:

```powershell
cd C:\Users\<user>\Downloads\Sysmon
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

Sysmon validated the config, installed the driver, and started the service. It now writes to the `Microsoft-Windows-Sysmon/Operational` event log.

![Sysmon installed with validated config](../screenshots/04-sysmon-install.png)

### 2. Created a dedicated index

I created an `endpoint` index (Settings → Indexes → New Index) to keep endpoint telemetry separate from the tutorial `lab` data.

### 3. Installed the Splunk Add-on for Sysmon

Installed the official **Splunk Add-on for Sysmon** (Author: Splunk LLC) from Splunkbase. This provides the field extractions and CIM mapping that turn raw Sysmon XML into searchable fields (`Image`, `CommandLine`, `DestinationIp`, etc.).

### 4. Onboarded the Sysmon log as code

Because Splunk Enterprise runs on the same host as the endpoint, it reads the local event log directly — **no Universal Forwarder needed**. (A UF is only required when the endpoint is a separate machine; noted here because it's a common interview point.)

The Sysmon channel is a modern "Applications and Services" log, so it doesn't appear in the classic Local Event Logs picker. I added the input as code in `inputs.conf`:

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = endpoint
renderXml = true
```

`renderXml = true` delivers the events as XML, which is what the Sysmon add-on expects. Then restarted Splunk to load the input.

## Validation

```spl
index=endpoint sourcetype=XmlWinEventLog | stats count by EventCode
```

Result — endpoint telemetry flowing and searchable:

| EventCode | Meaning | Count |
|---|---|---|
| 1 | Process creation | 597 |
| 11 | File create | 11 |
| 22 | DNS query | 8 |

![Sysmon events by EventCode](../screenshots/04-validation.png)

(EventCode 3 / network connect is filtered by the SwiftOnSecurity config under normal activity; it appears during the Stage 2 attack simulations.)

## Takeaways

- A tuned Sysmon config is the difference between useful telemetry and an unmanageable flood.
- On a single-box lab, Splunk Enterprise collects local logs directly; the Universal Forwarder is for remote endpoints.
- Onboarding the input via `inputs.conf` is the "detection-as-code" approach — versionable, repeatable, and exportable to the repo.

## Still to do (Stage 1)

- Load **Boss of the SOC v1 (BOTS)** into a `botsv1` index for enterprise-scale SPL practice.
