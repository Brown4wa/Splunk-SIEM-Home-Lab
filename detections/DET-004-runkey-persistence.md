# DET-004 – Registry Run Key Persistence

| Field | Value |
|---|---|
| **Status** | ✅ Validated in lab |
| **MITRE ATT&CK** | [T1547.001 – Boot or Logon Autostart Execution: Registry Run Keys](https://attack.mitre.org/techniques/T1547/001/) |
| **Tactic** | Persistence |
| **Data source** | Sysmon EventCode 13 (registry value set) |
| **Index** | `endpoint` |
| **Severity** | Medium |

## Description

Detects writes to the registry Run key — a classic persistence mechanism that auto-launches a program at every logon. Normal users rarely modify this key by hand, making it a high-value tripwire.

## Search

```spl
index=endpoint EventCode=13 TargetObject="*CurrentVersion*Run*"
| table _time, Computer, User, TargetObject, Details, Image
```

## Validation

Added a Run key pointing at Notepad; the detection caught the `reg.exe` write with `Details` showing the target binary.

![Run key persistence detection](../screenshots/05-det-runkey-persistence.png)

## False positives & tuning

- The detection also caught a benign `RunNotification` entry written by Windows (`sihost.exe`) — a textbook false positive.
- Tuning: tighten the match to the exact `\Run\` subkey and exclude `RunNotification` and known-good installers/updaters.

## Response

1. Inspect what the key launches (`Details`) and the path (temp/AppData = suspicious).
2. Check who created it and for related activity around the same time.
3. Remove the key if malicious; investigate the source.
