# 01 – Splunk Enterprise Setup

**Status:** ✅ Complete
**Date:** December 1, 2026

## Environment

| Item | Value |
|---|---|
| Host OS | Windows |
| Splunk product | Splunk Enterprise (standalone: indexer + search head) |
| Splunk version | `<fill in — Help > About>` |
| Web interface | `http://localhost:8000` |

> Splunk Enterprise starts with a 60-day trial license and can be switched to the Free license afterward (500 MB/day ingest), which is plenty for a home lab.

## Index Design

Custom indexes keep lab data separate from Splunk's default `main` index, which makes searches faster and lets me wipe and reload a data source without touching anything else.

| Index | Purpose | Status |
|---|---|---|
| `lab` | Splunk tutorial dataset (SPL practice) | ✅ Created |
| `wineventlog` | Windows Event Logs (host, later victim VM) | 🔄 Phase 1 |

## Creating the `lab` Index

**Path:** Settings → Indexes → New Index

| Setting | Value | Reason |
|---|---|---|
| Index Name | `lab` | |
| Index Data Type | Events | Log data, not metrics |
| Home Path | *(blank — default)* | Defaults to `$SPLUNK_DB/lab/db` |
| Cold Path | *(blank — default)* | Defaults to `$SPLUNK_DB/lab/colddb` |
| Thawed Path | *(blank — default)* | |
| Data Integrity Check | Disabled | Hashing for tamper-evidence matters in production/compliance; unnecessary overhead in a lab |
| Frozen Archive Path | *(blank)* | Let old data age out normally |
| App | Search & Reporting | |
| Tsidx Retention Policy | Disable reduction | Reduction saves disk but slows searches on older data and is hard to reverse |

## Screenshots

![New Index settings](../screenshots/01-index-settings.png)
