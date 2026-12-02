# DET-003 – Encoded PowerShell Execution

| Field | Value |
|---|---|
| **Status** | ✅ Validated in lab |
| **MITRE ATT&CK** | [T1059.001 – Command and Scripting Interpreter: PowerShell](https://attack.mitre.org/techniques/T1059/001/) |
| **Tactic** | Execution |
| **Data source** | Sysmon EventCode 1 (process creation) |
| **Index** | `endpoint` |
| **Severity** | Medium |

## Description

Detects PowerShell launched with an encoded command or an abnormally long command line — a common "living off the land" technique used to obfuscate payloads and evade basic defenses. Keys on the *technique*, not a specific payload.

## Search

```spl
index=endpoint EventCode=1 Image="*powershell.exe"
| eval cmd_len=len(CommandLine)
| where match(CommandLine, "(?i)-enc|-encodedcommand|frombase64string") OR cmd_len>500
| table _time, Computer, User, ParentImage, cmd_len, CommandLine
```

Two independent branches: encoding **keywords** (`-enc`, `-encodedcommand`, `frombase64string`) or a command line over **500 characters**.

## Validation

Ran a benign `whoami` through `-EncodedCommand`. The detection caught it via the keyword branch (command length was only 156, under the length threshold — proving the two branches are independent).

![Encoded PowerShell detection](../screenshots/05-det-encoded-powershell.png)

## False positives & tuning

- Legitimate admin scripts, installers, and automation use encoded commands.
- Tuning: wrap known-good tooling in a `filter_known_admin_tools` macro; consider raising severity when the parent process is suspicious (e.g., Office apps).
