# Rayhunter Adapter

**File:** `adapters/rayhunter.py`  
**Class:** `RayhunterAdapter`  
**Source tool:** `Rayhunter`  
**Channel type:** `IMSI_CATCHER_DETECT`

---

## Purpose

Rayhunter is the Electronic Frontier Foundation's open-source tool for detecting IMSI catchers (cell-site simulators / Stingrays) using consumer cellular hardware. This adapter ingests Rayhunter's anomaly reports and normalizes them into the Mirkwood schema for correlation with other channel observations.

IMSI catchers work by impersonating legitimate cell towers, forcing nearby phones to connect to the rogue device. Rayhunter identifies them by detecting behavioral anomalies in base station activity — unexpected protocol downgrades, suspicious IMSI request patterns, and statistical deviations from baseline cell behavior.

---

## IMSI Catchers: What They Are

An IMSI catcher:
1. Broadcasts a stronger signal than legitimate cell towers in the area
2. Forces nearby devices to connect to it (they cannot distinguish it from a real tower)
3. Extracts device identifiers (IMSI, IMEI) before the device connects to the real network
4. May intercept or block communications, or silently forward them to avoid detection
5. Can selectively target or track specific individuals

They are operated primarily by law enforcement and intelligence agencies. Their use is typically warrantless and frequently undisclosed to targets or courts.

---

## Input Payload

```json
{
  "timestamp": "datetime object or ISO 8601 string",
  "lat": 42.1234,
  "lon": -71.4567,
  "cell_id": 999,
  "suspicious_event": "IMSI_REQUEST",
  "downgrade_detected": true,
  "anomaly_score": 0.85
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `timestamp` | datetime / string | Yes | Detection timestamp |
| `lat` | float | No | Observer latitude |
| `lon` | float | No | Observer longitude |
| `cell_id` | int | Yes | Suspicious cell identifier |
| `suspicious_event` | string | Yes | Event type triggering the alert |
| `downgrade_detected` | bool | No | 4G→3G/2G downgrade observed |
| `anomaly_score` | float | No | 0.0–1.0 confidence score |

### Suspicious Event Types

| `suspicious_event` | Description |
|---------------------|-------------|
| `IMSI_REQUEST` | Cell requested IMSI without encryption |
| `PROTOCOL_DOWNGRADE` | Forced downgrade to 3G/2G (disables encryption) |
| `SILENT_CALL` | Type-0 SMS or silent voice call (tracking technique) |
| `FREQUENCY_ANOMALY` | Broadcasting on unusual frequency for this area |
| `TIMING_ANOMALY` | Timing advance inconsistent with claimed location |

---

## Output EmissionEvent

| Field | Value |
|-------|-------|
| `channel_type` | `IMSI_CATCHER_DETECT` |
| `source_tool` | `Rayhunter` |
| `primary_id` | `str(cell_id)` |
| `secondary_ids` | `[suspicious_event]` |
| `tags` | `["cellular", "rogue"]` + `["downgrade"]` if downgrade detected |
| `metadata` | `{suspicious_event, downgrade_detected, anomaly_score}` |

---

## Fingerprinting

```python
fingerprint = sha256(f"RAYHUNTER:{cell_id}".encode()).hexdigest()
```

The rogue cell ID is the primary stable identifier. Note that IMSI catchers often change their advertised cell IDs between deployments — the fingerprint is therefore stable within a single deployment event rather than across multiple deployments of the same device.

---

## Correlation Strategy

IMSI catcher detections are most valuable when joined with other channel observations at the same time and place. If a Rayhunter alert fires at the same location where Mirkwood observes:

- A surge in P25 talkgroup affiliations (BearSentinel)
- Civilian mesh warnings (MeshNarc)
- Surveillance aircraft overhead (SENTINEL-NODE ADS-B)

…the correlated picture constitutes strong evidence of a coordinated enforcement operation including active device tracking.

```sql
SELECT
  r.timestamp AS rogue_cell_detected,
  r.latitude, r.longitude,
  json_extract(r.metadata, '$.anomaly_score') as confidence,
  COUNT(p.event_id) as p25_events_in_window
FROM emission_events r
LEFT JOIN emission_events p ON (
  p.channel_type = 'P25_TRUNK'
  AND ABS(r.latitude - p.latitude) < 0.005
  AND ABS(r.longitude - p.longitude) < 0.005
  AND ABS(strftime('%s', r.timestamp) - strftime('%s', p.timestamp)) < 900
)
WHERE r.channel_type = 'IMSI_CATCHER_DETECT'
  AND json_extract(r.metadata, '$.anomaly_score') > 0.6
GROUP BY r.event_id
ORDER BY confidence DESC;
```

---

## Legal and Documentary Value

A correlated Rayhunter detection — timestamped, geolocated, and joined with P25 and ADS-B data — constitutes the kind of pattern evidence that can ground:

- FOIA requests for cell-site simulator deployment records
- Civil rights litigation discovery requests
- Investigative journalism reporting on surveillance operations

This is the primary accountability application Mirkwood's methodology supports: after-the-fact pattern establishment through lawful process.
