# rfparty Adapter

**File:** `adapters/rfparty.py`  
**Class:** `RfpartyAdapter`  
**Source tool:** `rfparty`  
**Channel type:** `BLE`

---

## Purpose

rfparty ingests Bluetooth Low Energy (BLE) advertisement data from the rfparty-xyz situational awareness platform. BLE advertisements are passive broadcasts emitted by smartphones, wearables, IoT sensors, and tracking devices; they are received by any scanner within range without any handshake or authentication.

---

## Input Payload

```json
{
  "timestamp": "datetime object or ISO 8601 string",
  "lat": 42.1234,
  "lon": -71.4567,
  "accuracy": 5.0,
  "mac": "AA:BB:CC:DD:EE:FF",
  "oui": "00:11:22",
  "name": "Beacon-X",
  "rssi": -65,
  "service_uuids": ["180d", "180f"]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `timestamp` | datetime / string | Yes | Observation timestamp |
| `lat` | float | No | Observer latitude |
| `lon` | float | No | Observer longitude |
| `accuracy` | float | No | GPS accuracy in meters |
| `mac` | string | Yes | Device MAC address |
| `oui` | string | No | OUI prefix from the MAC |
| `name` | string | No | Device advertised name |
| `rssi` | int | No | Signal strength (dBm) |
| `service_uuids` | list | No | Advertised Bluetooth service UUIDs |

---

## Output EmissionEvent

| Field | Value |
|-------|-------|
| `channel_type` | `BLE` |
| `source_tool` | `rfparty` |
| `primary_id` | `mac` (uppercase with colons) |
| `secondary_ids` | `service_uuids` list |
| `accuracy_m` | `accuracy` |
| `location_source` | `"rfparty_gps"` |
| `tags` | `["ble", "beacon"]` if name present |
| `metadata` | `{oui, name, rssi}` |
| `enrichment` | `{"oui_vendor": oui}` |

---

## Fingerprinting and MAC Randomization

```python
mac_clean = mac.replace(':', '').replace('-', '').lower()
fingerprint = sha256(mac_clean.encode()).hexdigest()
```

The same normalization is applied by the wardriver adapter, enabling cross-tool correlation when the same device is observed by both rfparty (BLE) and wardriver_rev3 (WiFi/BT).

**MAC randomization note:** Modern iOS and Android devices implement BLE MAC address randomization. A randomized MAC changes periodically, preventing stable fingerprinting of individual devices across sessions. However:

- **OUI prefix** often remains stable (manufacturers frequently randomize only the lower 3 bytes)
- **Service UUIDs** are stable per device type and firmware version
- **Advertised name** may be stable if the device reveals it
- **Timing pattern** of advertisements can be distinctive per device model

Mirkwood's `secondary_ids` (service UUIDs) and `metadata.oui` fields preserve the non-MAC fingerprinting surface for cross-session correlation.

---

## Common Service UUIDs

| UUID | Service |
|------|---------|
| `180d` | Heart Rate |
| `180f` | Battery Service |
| `1800` | Generic Access |
| `1801` | Generic Attribute |
| `fe9f` | Google |
| `fd6f` | Apple (Exposure Notification) |
| `fd5a` | Tile tracker |
| `feaa` | Eddystone beacon |

Service UUID combinations are often unique per device type — a Fitbit and a Samsung watch advertise different UUID sets even if their MACs are randomized.

---

## Cross-Channel Correlation

BLE observations join most naturally with WiFi (wardriver) via shared MAC address, enabling the same physical device to be tracked across both channels with an identical fingerprint:

```sql
SELECT ble.primary_id AS ble_mac, wifi.primary_id AS wifi_bssid,
       ble.latitude, ble.longitude, ble.timestamp
FROM emission_events ble
JOIN emission_events wifi ON (
  ble.device_fingerprint = wifi.device_fingerprint
  AND wifi.channel_type IN ('WIFI', 'BT')
)
WHERE ble.channel_type = 'BLE'
LIMIT 100
```
