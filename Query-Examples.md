# Query Examples

Worked natural language queries against the Mirkwood analyst, with the generated SQL shown. All examples assume a populated `mirkwood.db`.

---

## Cross-Channel Co-Presence

### BLE beacons near P25 grants

```bash
python -m adapters.analyst_cli \
  "Find all BLE beacons observed within 500 meters of a P25 group grant in the same 5-minute window"
```

```sql
SELECT
  ble.primary_id AS ble_mac,
  ble.latitude AS ble_lat,
  ble.longitude AS ble_lon,
  p25.primary_id AS p25_unit,
  json_extract(p25.metadata, '$.talkgroup_id') AS talkgroup,
  ABS(strftime('%s', ble.timestamp) - strftime('%s', p25.timestamp)) AS time_delta_s
FROM emission_events ble
JOIN emission_events p25 ON (
  p25.channel_type = 'P25_TRUNK'
  AND tags LIKE '%"grant"%'
  AND ABS(ble.latitude - p25.latitude) < 0.0045
  AND ABS(ble.longitude - p25.longitude) < 0.0045
  AND ABS(strftime('%s', ble.timestamp) - strftime('%s', p25.timestamp)) < 300
)
WHERE ble.channel_type = 'BLE'
ORDER BY time_delta_s
LIMIT 100
```

---

### Devices appearing across three channels

```bash
python -m adapters.analyst_cli \
  "Find device fingerprints that appear in BLE, WiFi, and P25 channels"
```

```sql
SELECT device_fingerprint, COUNT(DISTINCT channel_type) AS channel_count,
       GROUP_CONCAT(DISTINCT channel_type) AS channels
FROM emission_events
WHERE channel_type IN ('BLE', 'WIFI', 'P25_TRUNK')
  AND device_fingerprint IS NOT NULL
GROUP BY device_fingerprint
HAVING COUNT(DISTINCT channel_type) = 3
ORDER BY channel_count DESC
LIMIT 100
```

---

### Rogue cell detections with concurrent P25 surge

```bash
python -m adapters.analyst_cli \
  "Show rogue cell detections where P25 trunking activity was elevated in the same 15-minute window"
```

```sql
SELECT
  r.timestamp AS rogue_time,
  r.latitude, r.longitude,
  json_extract(r.metadata, '$.anomaly_score') AS confidence,
  json_extract(r.metadata, '$.suspicious_event') AS event_type,
  COUNT(p.event_id) AS p25_grants_in_window
FROM emission_events r
LEFT JOIN emission_events p ON (
  p.channel_type = 'P25_TRUNK'
  AND p.tags LIKE '%"grant"%'
  AND ABS(r.latitude - p.latitude) < 0.01
  AND ABS(r.longitude - p.longitude) < 0.01
  AND strftime('%s', p.timestamp) BETWEEN
      strftime('%s', r.timestamp) - 900 AND strftime('%s', r.timestamp) + 900
)
WHERE r.channel_type = 'IMSI_CATCHER_DETECT'
  AND json_extract(r.metadata, '$.anomaly_score') > 0.5
GROUP BY r.event_id
HAVING p25_grants_in_window > 5
ORDER BY confidence DESC
LIMIT 100
```

---

## Trunked Radio Analysis

### Most active talkgroups

```bash
python -m adapters.analyst_cli "Which talkgroups had the most channel grants today?"
```

```sql
SELECT
  json_extract(metadata, '$.talkgroup_id') AS talkgroup,
  COUNT(*) AS grant_count,
  MIN(timestamp) AS first_seen,
  MAX(timestamp) AS last_seen
FROM emission_events
WHERE channel_type = 'P25_TRUNK'
  AND tags LIKE '%"grant"%'
  AND DATE(timestamp) = DATE('now')
GROUP BY talkgroup
ORDER BY grant_count DESC
LIMIT 20
```

---

### Affiliation burst detection

```bash
python -m adapters.analyst_cli \
  "Find 10-minute windows with more than 20 P25 affiliations — potential deployment staging"
```

```sql
SELECT
  strftime('%Y-%m-%dT%H:%M', timestamp, 'start of minute',
    '-' || (strftime('%M', timestamp) % 10) || ' minutes') AS window_start,
  COUNT(*) AS affiliation_count,
  COUNT(DISTINCT primary_id) AS distinct_units
FROM emission_events
WHERE channel_type = 'P25_TRUNK'
  AND tags LIKE '%"affiliation"%'
GROUP BY window_start
HAVING affiliation_count > 20
ORDER BY window_start DESC
LIMIT 50
```

---

## Mesh Network Analysis

### Active mobile spotters

```bash
python -m adapters.analyst_cli \
  "Find Meshtastic nodes with low hop count that have broadcast position data in the last hour"
```

```sql
SELECT
  primary_id,
  latitude, longitude,
  json_extract(metadata, '$.hop_count') AS hops,
  json_extract(metadata, '$.rssi') AS rssi,
  timestamp
FROM emission_events
WHERE channel_type = 'MESHTASTIC'
  AND json_extract(metadata, '$.hop_count') <= 1
  AND latitude IS NOT NULL
  AND timestamp > datetime('now', '-1 hour')
ORDER BY timestamp DESC
LIMIT 100
```

---

## Device Tracking

### Single device across time

```bash
python -m adapters.analyst_cli \
  "Show the movement history of device fingerprint abc123def456 across all channels"
```

```sql
SELECT
  timestamp, channel_type, source_tool,
  latitude, longitude,
  primary_id, secondary_ids
FROM emission_events
WHERE device_fingerprint LIKE 'abc123def456%'
ORDER BY timestamp ASC
LIMIT 100
```

---

### WiFi devices with WiGLE enrichment

```bash
python -m adapters.analyst_cli "Show WiFi access points that have WiGLE observation counts above 100"
```

```sql
SELECT
  primary_id AS bssid,
  json_extract(metadata, '$.ssid') AS ssid,
  json_extract(enrichment, '$.wigle.total_obs') AS wigle_obs,
  latitude, longitude,
  timestamp
FROM emission_events
WHERE channel_type = 'WIFI'
  AND json_extract(enrichment, '$.wigle.total_obs') > 100
ORDER BY wigle_obs DESC
LIMIT 100
```

---

## LTE and Cellular

### IMSI fragment distribution

```bash
python -m adapters.analyst_cli "What carriers are present in the LTE observations by IMSI fragment?"
```

```sql
SELECT
  SUBSTR(secondary_ids, INSTR(secondary_ids, '"310') + 1, 6) AS mcc_mnc,
  COUNT(*) AS observation_count
FROM emission_events
WHERE channel_type = 'LTE_SNIFFER'
  AND secondary_ids LIKE '%"31%'
GROUP BY mcc_mnc
ORDER BY observation_count DESC
LIMIT 20
```

---

## Out-of-Scope Examples (CANNOT_ANSWER)

The analyst returns `CANNOT_ANSWER` for questions the schema cannot support:

```bash
# "Who owns this device?" → CANNOT_ANSWER (no identity mapping in schema)
# "Is this person a federal agent?" → CANNOT_ANSWER (no inference, no identity)
# "What did they say on the radio?" → CANNOT_ANSWER (no voice content captured)
# "Pull data from the last 30 days of SignalTrace logs" → CANNOT_ANSWER (external DB)
```

These are the correct behavior. The analyst is bounded by the schema and returns an explicit refusal rather than hallucinating an answer.
