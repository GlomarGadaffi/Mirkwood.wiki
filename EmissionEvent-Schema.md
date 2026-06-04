# EmissionEvent Schema

All data in Mirkwood normalizes to a single `EmissionEvent` dataclass. This unified schema is the methodology — cross-channel correlation is a spatiotemporal join on `device_fingerprint` and `timestamp` across rows from different `channel_type` values.

---

## Python Dataclass

```python
@dataclass
class EmissionEvent:
    event_id: UUID            # Stable UUID per normalized event
    timestamp: datetime       # Observation timestamp (tool-reported)
    latitude: Optional[float]
    longitude: Optional[float]
    accuracy_m: Optional[float]
    location_source: str      # "GPS", "wardriver_gps", "rtlsdr_gps", etc.

    channel_type: str         # See Channel Types below
    source_tool: str          # See Source Tools below

    primary_id: Optional[str] # Main identifier for this observation
    secondary_ids: List[str]  # Related IDs (talkgroups, service UUIDs, TMSI, etc.)
    device_fingerprint: Optional[str]  # Stable SHA-256 cross-channel identifier

    metadata: Dict[str, Any]  # Protocol-specific fields (JSON-serialized in DB)
    observed_duration: Optional[str]   # ISO 8601 duration string
    session_id: Optional[str] # Call ID, SIP Call-ID, etc.

    tags: List[str]           # Searchable labels
    enrichment: Dict[str, Any]# WiGLE, OUI lookup, AgencyDB results
```

---

## SQLite Column Reference

| Column | Type | Notes |
|--------|------|-------|
| `event_id` | TEXT | UUID string, primary key |
| `timestamp` | TEXT | ISO 8601 UTC: `YYYY-MM-DDTHH:MM:SS.ffffff` |
| `ingest_timestamp` | TEXT | When the pipeline received the event |
| `latitude` | REAL | Decimal degrees, nullable |
| `longitude` | REAL | Decimal degrees, nullable |
| `accuracy_m` | REAL | Accuracy radius in meters, nullable |
| `location_source` | TEXT | Origin of the geolocation data |
| `geohash` | TEXT | Geohash of lat/lon, for spatial indexing |
| `channel_type` | TEXT | See below |
| `source_tool` | TEXT | See below |
| `primary_id` | TEXT | Main identifier — see per-channel notes |
| `secondary_ids` | TEXT | JSON array string |
| `device_fingerprint` | TEXT | SHA-256 hex string, 64 chars |
| `metadata` | TEXT | JSON object string |
| `observed_duration` | TEXT | ISO 8601 duration or NULL |
| `session_id` | TEXT | Session tracking identifier |
| `tags` | TEXT | JSON array string |
| `enrichment` | TEXT | JSON object string |

### Indexes

```sql
CREATE INDEX idx_events_timestamp ON emission_events(timestamp DESC);
CREATE INDEX idx_events_fingerprint ON emission_events(device_fingerprint);
CREATE INDEX idx_events_primary_id ON emission_events(primary_id);
CREATE INDEX idx_events_channel_tool ON emission_events(source_tool, timestamp DESC);
```

---

## Channel Types

| `channel_type` | Description | Source Tool |
|----------------|-------------|-------------|
| `P25_TRUNK` | P25 / EDACS trunked radio control channel | BearSentinel |
| `MESHTASTIC` | LoRa mesh packet (Meshtastic protocol) | MeshNarc |
| `BLE` | Bluetooth Low Energy advertisement | rfparty |
| `WIFI` | 802.11 access point or station | wardriver_rev3 |
| `BT` | Classic Bluetooth device | wardriver_rev3 |
| `SIP` | SIP/VoIP session signaling | pocket-dial |
| `LTE_SNIFFER` | LTE downlink control plane (RNTI/TMSI) | LTESniffer |
| `IMSI_CATCHER_DETECT` | Rogue cell / IMSI-catcher anomaly | Rayhunter |

---

## Source Tools

| `source_tool` | Tool | Channel |
|---------------|------|---------|
| `BearSentinel` | BCD325P2 trunked radio telemetry | P25/EDACS |
| `MeshNarc` | Passive Meshtastic SIGINT | LoRa |
| `rfparty` | BLE situational awareness | BLE |
| `wardriver_rev3` | WiFi + BT wardriving | 802.11 / BT |
| `pocket-dial` | Lightweight SIP PBX | VoIP |
| `LTESniffer` | RTL-SDR LTE downlink | LTE |
| `Rayhunter` | EFF rogue cell detector | Cellular |

---

## `primary_id` by Channel

| Channel | `primary_id` |
|---------|-------------|
| P25_TRUNK | Unit ID (decimal string) |
| MESHTASTIC | Node ID (e.g. `node-55`) |
| BLE | MAC address (e.g. `AA:BB:CC:DD:EE:FF`) |
| WIFI | BSSID (MAC address) |
| BT | MAC address |
| SIP | SIP extension number |
| LTE_SNIFFER | RNTI (decimal string), fallback to Cell ID |
| IMSI_CATCHER_DETECT | Cell ID (decimal string) |

---

## Device Fingerprint

The `device_fingerprint` is a stable SHA-256 hash enabling cross-channel correlation. Fingerprinting strategy varies by channel:

**MAC-based channels (BLE, WIFI, BT):**
```python
mac_clean = primary_id.replace(':', '').replace('-', '').lower()
fingerprint = sha256(mac_clean.encode()).hexdigest()
```
This normalizes case and separators, so `AA:BB:CC:DD:EE:FF` (wardriver) and `aa:bb:cc:dd:ee:ff` (rfparty) produce identical fingerprints — enabling cross-tool correlation on the same physical device.

**LTE (RNTI/TMSI):**
```python
# Prefers IMSI fragment, then TMSI, then RNTI
fingerprint = sha256(f"imsi:{imsi_fragment}".encode()).hexdigest()
```

**P25/EDACS (Unit ID):**
```python
fingerprint = sha256(f"P25:{unit_id}:{system_type}".encode()).hexdigest()
```

**Meshtastic (Node ID):**
```python
fingerprint = sha256(f"MESH:{node_id}".encode()).hexdigest()
```

---

## Working with JSON Fields in SQL

`metadata`, `secondary_ids`, `tags`, and `enrichment` are stored as JSON strings. Use SQLite's JSON functions:

```sql
-- Find all BLE events with a specific service UUID
SELECT * FROM emission_events
WHERE channel_type = 'BLE'
  AND EXISTS (
    SELECT 1 FROM json_each(secondary_ids)
    WHERE value = '180d'
  );

-- Extract talkgroup from P25 metadata
SELECT primary_id, json_extract(metadata, '$.talkgroup_id') AS talkgroup
FROM emission_events
WHERE channel_type = 'P25_TRUNK';

-- Find events tagged 'rogue'
SELECT * FROM emission_events
WHERE tags LIKE '%"rogue"%';

-- Find events with anomaly score above threshold
SELECT * FROM emission_events
WHERE channel_type = 'IMSI_CATCHER_DETECT'
  AND json_extract(metadata, '$.anomaly_score') > 0.7;
```

---

## Cross-Channel Correlation Pattern

The core query pattern — find co-located observations across channels within a time window:

```sql
SELECT
  a.primary_id AS ble_mac,
  b.primary_id AS p25_unit,
  a.latitude, a.longitude,
  ABS(strftime('%s', a.timestamp) - strftime('%s', b.timestamp)) AS time_delta_s
FROM emission_events a
JOIN emission_events b ON (
  a.channel_type = 'BLE'
  AND b.channel_type = 'P25_TRUNK'
  AND ABS(a.latitude - b.latitude) < 0.005
  AND ABS(a.longitude - b.longitude) < 0.005
  AND ABS(strftime('%s', a.timestamp) - strftime('%s', b.timestamp)) < 300
)
ORDER BY time_delta_s;
```

Or via the analyst:
```bash
python -m adapters.analyst_cli "Find BLE beacons co-located with P25 unit grants within 500 meters and 5 minutes"
```
