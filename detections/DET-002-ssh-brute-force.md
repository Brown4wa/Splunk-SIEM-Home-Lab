# DET-002 – SSH Brute Force by Source IP

| Field | Value |
|---|---|
| **Status** | 🔄 Testing |
| **MITRE ATT&CK** | [T1110.001 – Brute Force: Password Guessing](https://attack.mitre.org/techniques/T1110/001/) |
| **Tactic** | Credential Access |
| **Data source** | Linux auth log (`secure.log`) |
| **Index** | `lab` (tutorial dataset) → later Metasploitable / Linux VMs |
| **Severity** | Medium |

## Description

Identifies source IPs that generate a large number of failed SSH logins. The tutorial `mailsv` host contains failed SSH attempts from external IPs against many usernames (`root`, `apache`, `mongodb`, `appserver`, etc.) — a classic brute-force pattern.

## Search

```spl
index=lab sourcetype=secure* "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count AS failures, dc(user) AS users_tried BY src_ip
| sort - failures
```

**How it works:**
- `"Failed password"` — keyword filter for failed SSH authentications
- `rex` — extracts the attacker IP into a new field `src_ip`, because it isn't extracted by default
- `stats` — counts failures and distinct usernames per IP
- `sort - failures` — noisiest sources first

> `user` may not be extracted by default. If `users_tried` is empty, add:
> `| rex "for (invalid user )?(?<user>\S+) from"` before `stats`.

## Results

*Fill in: top source IPs, failure counts, screenshot.*

## False Positives & Tuning

- Admins mistyping passwords (low counts, one or two usernames)
- Vulnerability scanners on the internal network (exclude known scanner IPs)
- Strong signal: one IP trying **many different usernames** — that's guessing, not a typo

## Next Steps

Re-validate against live data by running `hydra` from the Kali VM against an SSH target in Phase 3.
