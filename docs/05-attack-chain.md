# 05 – Attack Chain & Detections (Stage 2)

**Status:** ✅ 3 of 4 techniques complete
**Index:** `endpoint`
**Date:** December 1, 2026

## Goal

Generate real attacker telemetry across multiple MITRE ATT&CK tactics so my detections have genuine activity to catch — and so the logs tell one coherent story. Every attack was simulated safely on my own lab host with benign payloads and cleaned up afterward.

## Attack chain summary

| # | Tactic | Technique | Simulated | Detection | Status |
|---|---|---|---|---|---|
| 1 | Execution | T1059.001 – PowerShell | Benign `whoami` run via `-EncodedCommand` | Encoded/long command line | ✅ |
| 2 | Persistence | T1547.001 – Registry Run Key | Run key pointing at Notepad | Writes to `...\CurrentVersion\Run` | ✅ |
| 3 | Credential Access | T1110 – Brute Force | 12 failed logins + 1 success vs. a throwaway account | Failures **then** a success, same account | ✅ |
| 4 | Command & Control | T1071 – Beaconing | — | Statistical timing analysis | ⬜ Planned |

---

## 1. Encoded PowerShell (T1059.001)

**Why:** Attackers base64-encode commands to evade basic defenses — a top "living off the land" technique. I detect the *encoding pattern*, not a specific payload, so it catches variants it's never seen.

**Simulated** (payload is a harmless `whoami`; the encoding is the attacker signal):

```powershell
$cmd = 'whoami; Start-Sleep -Seconds 1'
$enc = [Convert]::ToBase64String([System.Text.Encoding]::Unicode.GetBytes($cmd))
powershell.exe -EncodedCommand $enc
```

**Detection:**

```spl
index=endpoint EventCode=1 Image="*powershell.exe"
| eval cmd_len=len(CommandLine)
| where match(CommandLine, "(?i)-enc|-encodedcommand|frombase64string") OR cmd_len>500
| table _time, Computer, User, ParentImage, cmd_len, CommandLine
```

Two independent branches catch it: the encoding **keywords** or an abnormally **long** command line.

![Encoded PowerShell detection](../screenshots/05-det-encoded-powershell.png)

---

## 2. Registry Run Key Persistence (T1547.001)

**Why:** Attackers plant auto-start entries to survive reboots. Normal users rarely touch the Run key by hand, making it a cheap, high-value tripwire.

**Simulated** (points at Notepad; deleted afterward):

```powershell
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v LabPersistTest /d "C:\Windows\System32\notepad.exe" /f
```

**Detection:**

```spl
index=endpoint EventCode=13 TargetObject="*CurrentVersion*Run*"
| table _time, Computer, User, TargetObject, Details, Image
```

![Run key persistence detection](../screenshots/05-det-runkey-persistence.png)

**Tuning note:** this fired on two rows — my actual `reg.exe` write **and** a benign `RunNotification` entry that Windows (`sihost.exe`) writes on its own. A real deployment would tighten the match to the exact `\Run\` key and exclude `RunNotification` — a concrete example of false-positive tuning.

---

## 3. Brute Force → Compromise (T1110)

**Why:** The flagship detection. It correlates across events — many failures **followed by a success from the same account** — which is what separates a real break-in from password-fumbling noise.

**Simulated** against a throwaway `labvictim` account (12 bad logins, then 1 good):

```powershell
net user labvictim P@ssw0rd123! /add
1..12 | ForEach-Object { net use \\localhost\IPC$ /user:labvictim "WrongPass$_" 2>$null }
net use \\localhost\IPC$ /user:labvictim "P@ssw0rd123!"
```

**Detection:**

```spl
index=endpoint (EventCode=4625 OR EventCode=4624) labvictim
| stats count(eval(EventCode=4625)) AS failures,
        count(eval(EventCode=4624)) AS successes,
        earliest(_time) AS first_seen,
        latest(_time) AS last_seen
| where failures>=10 AND successes>=1
| eval window_seconds=last_seen-first_seen
```

Result: **10 failures, 1 success, ~469-second window** — a detected compromise.

![Brute force to compromise detection](../screenshots/05-det-bruteforce-compromise.png)

### Troubleshooting finding: account lockout

The first run showed 10 failures and **no success**. Root cause: Windows' default **account lockout policy (10 attempts)** locked `labvictim` mid-attack (`System error 1909 — account currently locked out`), so the success never happened. I confirmed it, unlocked the account via ADSI, and re-ran.

This is a real-world lesson worth calling out: **account lockout is an effective brute-force control** — it actively disrupted the attack. It's also why attackers pivot to *slow password spraying* (few guesses across many accounts) to stay under the lockout threshold.

---

## Cleanup

All simulations were reverted: the Run key was deleted, the `labvictim` account removed, and the lockout policy restored to its default (`net accounts /lockoutthreshold:10`).

## Saved detections

Each working search was saved as a scheduled alert with an ATT&CK-mapped title and severity, and set to post to Triggered Alerts:

- `T1059.001 - Encoded PowerShell Execution` (Medium)
- `T1547.001 - Registry Run Key Persistence` (Medium)
- `T1110 - Brute Force Followed by Successful Login` (High)
