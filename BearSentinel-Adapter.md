# BearSentinel Adapter

**File:** `adapters/bcd325p2.py`  
**Class:** `BearSentinelAdapter`  
**Source tool:** `BearSentinel`  
**Channel type:** `P25_TRUNK`

---

## Purpose

BearSentinel ingests telemetry from the BCD325P2 scanner radio (or compatible BearSentinel software), which monitors P25 and EDACS trunked radio systems. This adapter normalizes control channel events — talkgroup grants, unit affiliations, and system denials — into EmissionEvents without capturing voice content.

The strategic value is organizational mapping: control channel metadata reveals which talkgroups are active, which units are affiliating to them, and at what rate. This pattern, aggregated over time, maps operational hierarchies and dispatch cadence.

---

## Input Payload

```json
{
  "timestamp": "datetime object or ISO 8601 string",
  "lat": 42.1234,
  "lon": -71.4567,
  "unit_id": 12345,
  "talkgroup_id": 999,
  "grant_type": "grant",
  "call_id": "call-100",
  "system_type": "P25",
  "agency_tag": "TAC-1",
  "raw_line": "P25 Grant Unit 12345 to TG 999"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `timestamp` | datetime / string | Yes | Observation timestamp |
| `lat` | float | No | Latitude |
| `lon` | float | No | Longitude |
| `unit_id` | int | Yes | Radio unit identifier |
| `talkgroup_id` | int | No | Target talkgroup |
| `grant_type` | string | No | `"grant"`, `"denial"`, `"affiliation"` |
| `call_id` | string | No | Call session identifier |
| `system_type` | string | No | `"P25"`, `"EDACS"` |
| `agency_tag` | string | No | Human-readable agency label |
| `raw_line` | string | No | Original scanner log line |

---

## Output EmissionEvent

| Field | Value |
|-------|-------|
| `channel_type` | `P25_TRUNK` |
| `source_tool` | `BearSentinel` |
| `primary_id` | `str(unit_id)` |
| `secondary_ids` | `[str(talkgroup_id)]` if present |
| `session_id` | `call_id` |
| `tags` | `[grant_type]` if present, always includes `"p25"` |
| `metadata` | `{talkgroup_id, grant_type, system_type, agency_tag, raw_line}` |
| `enrichment` | `{}` (AgencyDB lookup — future) |

---

## Fingerprinting

```python
fingerprint = sha256(f"P25:{unit_id}:{system_type}".encode()).hexdigest()
```

The unit ID and system type together form the stable identifier. A radio operating on different P25 systems produces different fingerprints — correct behavior, as it is effectively a different logical identity on each system.

---

## Cross-Channel Correlation Value

P25 unit IDs are the highest-value identifiers for correlating against other channels. A unit that affiliates with a tactical talkgroup at time T and location L can be joined against BLE, WiFi, and Meshtastic observations at the same spatiotemporal coordinates to build a cross-modal presence record.

The control channel event rate (grants per minute) is the primary input for the trunking density term in SENTINEL-NODE's salience score.

---

## Example Query

```bash
python -m adapters.analyst_cli "Show all P25 units that affiliated with talkgroup 999 in the last hour" --db mirkwood.db
```

```sql
SELECT primary_id, timestamp, json_extract(metadata, '$.agency_tag') as agency
FROM emission_events
WHERE channel_type = 'P25_TRUNK'
  AND secondary_ids LIKE '%"999"%'
  AND timestamp > datetime('now', '-1 hour')
ORDER BY timestamp DESC;
```
