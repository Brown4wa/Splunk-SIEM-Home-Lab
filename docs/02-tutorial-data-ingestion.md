# 02 – Tutorial Data Ingestion & Troubleshooting

**Status:** ✅ Complete
**Date:** December 1, 2026
**Index:** `lab`

## Dataset

Splunk's official Search Tutorial dataset (`tutorialdata.zip`) simulates a small online store:

| Folder / Host | Log | Content |
|---|---|---|
| `www1`, `www2`, `www3` | `access.log` | Web server access logs (Apache combined format with cookies) |
| `www1`, `www2`, `www3` | `secure.log` | Linux authentication logs |
| `mailsv` | `secure.log` | Mail server SSH/auth logs — includes failed login attempts |
| `vendor_sales` | `vendor_sales.log` | Retail sales transactions |

The folder name is meant to become the `host` value — many practice searches depend on it.

---

## Attempt 1 — Upload the ZIP ❌

**Method:** Settings → Add Data → Upload → `tutorialdata.zip`, Host = *Segment in path: 1*

**Validation search:**
```spl
index=lab | stats count by host, sourcetype
```

**Result:** 109,864 events indexed, but the data was wrong:

| Problem | Expected | Actual |
|---|---|---|
| `host` | 5 values (`www1`, `www2`, `www3`, `mailsv`, `vendor_sales`) | 1 value — `127.0.0.1` for every event |
| `sourcetype` | Separate types for web, auth, and sales logs | Mismatched — mail server auth logs labeled `www1/secure` |

**Likely cause:** The host segment setting did not apply to files inside the archive. On Windows the source path came through as `tutorialdata.zip:.\mailsv\secure.log`, so the folder name never ended up in the segment Splunk was reading.

**Why it matters:** The event count looked correct, so the data *seemed* fine. Any search grouping by host (e.g., "which web server had the most errors?") would have returned misleading results.

---

## Attempt 2 — Extract and Monitor the Folder ✅

1. **Cleared the bad data:** Settings → Indexes → deleted `lab`, recreated it with the same settings.
2. **Extracted the archive** with *Extract all*. (Note: browsing a ZIP in File Explorer looks like a normal folder — the giveaway is the *Compressed size* column. Splunk can't monitor a path inside a ZIP.)
3. **Created a one-time file input:**
   - Settings → Add Data → Monitor → Files & Directories
   - Path: `C:\Users\<user>\Downloads\tutorialdata`
   - **Index Once** (not continuous monitoring — the dataset is static)
4. **Set host with a regex on the path** instead of counting path segments:
   ```
   tutorialdata\\([^\\]+)\\
   ```
   The capture group grabs the folder name directly after `tutorialdata\`, so `...\tutorialdata\www1\access.log` → `host=www1`. This avoids guessing how Splunk counts segments in a Windows path (drive letter, backslashes).
5. **Index:** `lab`

### Validation

```spl
index=lab | stats count by host, sourcetype
```

| Check | Result |
|---|---|
| Total events | 109,864 (matches Attempt 1 — no duplicates, no missing data) |
| `host` | 5 values ✅ |
| `source` | 8 values (one per log file) ✅ |
| `sourcetype` | 3 values ✅ |
| host/sourcetype combinations | 8 (one per log file) ✅ |

**Host distribution:**

| host | Events | % |
|---|---|---|
| vendor_sales | 30,020 | 28.9% |
| www1 | 23,595 | 22.7% |
| www3 | 22,369 | 21.5% |
| www2 | 18,038 | 17.4% |
| mailsv | 9,829 | 9.5% |

**Note:** Splunk auto-named the auth log sourcetype `secure-2` (probably because a similar name was created during Attempt 1). It works fine; searches use `sourcetype=secure*` to match it.

---

## Takeaways

- Always run `stats count by host, sourcetype` right after onboarding a new data source.
- Matching event counts ≠ correct data. Check the metadata fields too.
- When the path structure is unpredictable, a regex on the path is more reliable than a segment number.
- Use **Index Once** for static datasets so Splunk doesn't keep a monitor running.

## Screenshots

**Attempt 1 — every event has `host=127.0.0.1`:**

![Attempt 1 bad host](../screenshots/02-attempt1-bad-host.png)

**The ZIP wasn't actually extracted — note the *Compressed size* column:**

![Inside the ZIP](../screenshots/02-zip-compressed-size.png)

**After extracting — a real folder (*Date modified* column):**

![Extracted folder](../screenshots/02-extracted-folder.png)

**Attempt 2 — 5 host values covering 100% of events:**

![Host values fixed](../screenshots/02-attempt2-host-values.png)

**Attempt 2 — 109,864 events, correct hosts and sourcetypes:**

![Event count](../screenshots/02-attempt2-event-count.png)
