# Attack Log

A record of each simulated attack, for correlating against detections and building the incident timeline.

| Time (local) | Technique | ATT&CK | Host | Account | Notes |
|---|---|---|---|---|---|
| 2026-12-01 19:10 | Encoded PowerShell execution | T1059.001 | LAPTOP-M39QGVLD | wb849 | Benign `whoami` via `-EncodedCommand`; detected |
| 2026-12-01 19:21 | Registry Run Key persistence | T1547.001 | LAPTOP-M39QGVLD | wb849 | Run key → Notepad; detected; key removed |
| 2026-12-01 19:38–19:46 | Brute force → compromise | T1110 | LAPTOP-M39QGVLD | labvictim | 10 failed logins + 1 success; account locked out mid-attack (error 1909), unlocked, re-run; detected; account removed |
