# wardriver Adapter

**File:** `adapters/wardriver.py`  
**Class:** `WardriverAdapter`  
**Source tool:** `wardriver_rev3`  
**Channel types:** `WIFI`, `BT`

---

## Purpose

wardriver_rev3 is a dual-mode wardriving platform that passively scans 802.11 WiFi networks and Classic Bluetooth devices. This adapter normalizes its output, producing one EmissionEvent per WiFi access point or Bluetooth device observation.

---

## Input Payload

wardriver_rev3 outputs a list of records. Each record has a `type` field distinguishing WiFi from Bluetooth:

```json
[
  {
    "timestamp": "datetime object or ISO 8601 string",
    "type": "WIFI",
    "lat": 42.1234,
    "lon": -71.4567,
    "bssid": "AA:BB:CC:DD:EE:FF",
    "ssid": "TestWiFi",
    "rssi": -72,
    "channel": 6,
    "encryption": "WPA2",
    "vendor": "Cisco",
    "wigle_data": {"total_obs": 150}
  },
  {
    "timestamp": "datetime object or ISO 8601 string",
    "type": "BT",
    "lat": 42.1234,
    "lon": -71.4567,
    "mac": "11:22:33:44:55:66",
    "rssi": -88,
    "vendor": "Apple"
  }
]
```

A single-record dict is also accepted (automatically wrapped in a list).

---

## Output EmissionEvent

**WiFi records:**

| Field | Value |
|-------|-------|
| `channel_type` | `WIFI` |
| `source_tool` | `wardriver_rev3` |
| `primary_id` | `bssid` |
| `secondary_ids` | `[]` |
| `location_source` | `"wardriver_gps"` |
| `accuracy_m` | `10.0` (GPS-derived default) |
| `tags` | `["wifi"]` |
| `metadata` | `{type, ssid, bssid, rssi, channel, encryption}` |
| `enrichment` | `{"wigle": wigle_data}` |

**Bluetooth records:**

| Field | Value |
|-------|-------|
| `channel_type` | `BT` |
| `source_tool` | `wardriver_rev3` |
| `primary_id` | `mac` |
| `tags` | `["bluetooth"]` |
| `metadata` | `{type, mac, rssi, vendor}` |

---

## Fingerprinting

```python
mac_clean = primary_id.replace(':', '').replace('-', '').lower()
fingerprint = sha256(mac_clean.encode()).hexdigest()
```

This normalization is identical to the rfparty adapter, enabling cross-tool correlation: a device observed by rfparty as a BLE beacon and by wardriver_rev3 as a WiFi client (using the same hardware MAC) will share a `device_fingerprint`, allowing them to be joined across channels.

---

## Cross-Tool MAC Correlation Example

The test suite validates this directly:

```python
# wardriver records BSSID "AA:BB:CC:DD:EE:FF"
wardriver_event.device_fingerprint  # sha256("aabbccddeeff")

# rfparty records MAC "aa:bb:cc:dd:ee:ff" (lowercase, same device)
rfparty_event.device_fingerprint    # sha256("aabbccddeeff")

assert wardriver_event.device_fingerprint == rfparty_event.device_fingerprint  # True
```

This is the cross-channel correlation mechanism at work: two different tools, two different channels, one physical device.

---

## WiGLE Enrichment

When WiGLE data is present in the raw record, it is stored in the `enrichment` field:

```json
{"wigle": {"total_obs": 150}}
```

WiGLE observation count is a proxy for how long a fixed access point has been in a location — high counts indicate a stable, long-term installation vs. a mobile access point.

```sql
SELECT primary_id AS bssid,
       json_extract(metadata, '$.ssid') AS ssid,
       json_extract(enrichment, '$.wigle.total_obs') AS wigle_count
FROM emission_events
WHERE channel_type = 'WIFI'
  AND json_extract(enrichment, '$.wigle.total_obs') > 500
ORDER BY wigle_count DESC;
```
