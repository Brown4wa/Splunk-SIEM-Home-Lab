# DET-001 – Brute Force Followed by Successful Login

| Field | Value |
|---|---|
| **Status** | ✅ Validated in lab |
| **MITRE ATT&CK** | [T1110 – Brute Force](https://attack.mitre.org/techniques/T1110/) |
| **Tactic** | Credential Access |
| **Data source** | Windows Security Log (4625, 4624) |
| **Index** | `endpoint` |
| **Severity** | High |

## Description

Correlates failed and successful logons per account. A burst of failures **followed by a success from the same account** indicates a brute-force attempt that succeeded — a likely compromise, not just noise.

## Search

```spl
index=endpoint (EventCode=4625 OR EventCode=4624) <account-or-source>
| stats count(eval(EventCode=4625)) AS failures,
        count(eval(EventCode=4624)) AS successes,
        earliest(_time) AS first_seen,
        latest(_time) AS last_seen
        by Account_Name
| where failures>=10 AND successes>=1
| eval window_seconds=last_seen-first_seen
```

The `where failures>=10 AND successes>=1` is the detection logic: failures alone are noise; failures *then* a success is the compromise signal.

## Validation

Simulated 12 failed logins + 1 success against a throwaway `labvictim` account. Result: **10 failures, 1 success, ~469-second window.**

![Detection firing](../screenshots/05-det-bruteforce-compromise.png)

## Finding: account lockout

Windows' default lockout policy (10 attempts) locked the account mid-attack, initially suppressing the success event (`error 1909`). Lesson: lockout is an effective brute-force control, which is why attackers pivot to slow password spraying.

## False positives & tuning

- A user mistyping then logging in (few failures, not a burst).
- Service accounts with stale cached credentials (failures, no success).
- Tuning: raise the threshold, exclude known service accounts, add source-IP correlation, and alert separately on spraying (one source → many accounts).

## Response

1. Confirm the success source and Logon Type (RDP/type 10 is worse).
2. Check for follow-on activity (new processes, lateral movement).
3. Reset/lock the account; escalate with a timeline.
