# MeshNarc Adapter

**File:** `adapters/meshnarc.py`  
**Class:** `MeshNarcAdapter`  
**Source tool:** `MeshNarc`  
**Channel type:** `MESHTASTIC`

---

## Purpose

MeshNarc passively captures Meshtastic LoRa mesh packets and extracts node identity, location, and routing metadata. The adapter is designed for passive-only operation: it never transmits, never repeats, and never generates routing acknowledgements. In hardware deployment, the LoRa transceiver is forced into `CLIENT_MUTE` mode at the physical layer.

Meshtastic is a widely deployed civilian mesh network intended for off-grid communication. Its default channel uses a publicly known AES-256 encryption key, making passive decryption by any node on the same channel trivial. MeshNarc exploits this property to collect spatial and identity data without joining the mesh as an active participant.

---

## Input Payload

```json
{
  "timestamp": "datetime object or ISO 8601 string",
  "latitude": 42.1234,
  "longitude": -71.4567,
  "accuracy": 15.0,
  "node_id": "node-55",
  "from_id": "src-1",
  "to_id": "dst-2",
  "long_name": "GridNode-55",
  "short_name": "GN55",
  "hop_count": 2,
  "rssi": -90,
  "snr": 5.5,
  "payload_type": "TEXT",
  "text": "Mesh alert: sensor active"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `timestamp` | datetime / string | Yes | Packet timestamp |
| `latitude` | float | No | Node-reported latitude |
| `longitude` | float | No | Node-reported longitude |
| `accuracy` | float | No | GPS accuracy in meters |
| `node_id` | string | Yes | Originating node identifier |
| `from_id` | string | No | Sender node ID (may differ from node_id after routing) |
| `to_id` | string | No | Destination node ID |
| `long_name` | string | No | Node long name |
| `short_name` | string | No | Node short name |
| `hop_count` | int | No | Number of hops from source |
| `rssi` | int | No | Received signal strength (dBm) |
| `snr` | float | No | Signal-to-noise ratio (dB) |
| `payload_type` | string | No | `"TEXT"`, `"POSITION"`, `"TELEMETRY"`, etc. |
| `text` | string | No | Decrypted text payload (if TEXT type) |

---

## Output EmissionEvent

| Field | Value |
|-------|-------|
| `channel_type` | `MESHTASTIC` |
| `source_tool` | `MeshNarc` |
| `primary_id` | `node_id` |
| `secondary_ids` | `[from_id, to_id]` (non-null only) |
| `accuracy_m` | `accuracy` |
| `location_source` | `"meshtastic_gps"` |
| `tags` | `["mesh"]` + `["position"]` if lat/lon present |
| `metadata` | `{long_name, short_name, hop_count, rssi, snr, payload_type, text}` |

---

## Fingerprinting

```python
fingerprint = sha256(f"MESH:{node_id}".encode()).hexdigest()
```

Node IDs are stable per-device identifiers in Meshtastic. The fingerprint is stable across reboots as long as the device retains its configuration.

---

## CLIENT_MUTE and the LPI Boundary

In hardware deployments, the SX1262 LoRa module is forced into `CLIENT_MUTE` mode. Per Meshtastic documentation:

> A node in CLIENT_MUTE mode receives and processes incoming frames but never repeats, routes, or acknowledges packets.

This means:
- The node appears in no routing tables
- It generates zero RF energy
- It is invisible to radio direction-finding equipment
- It cannot be detected by scanning the mesh for active participants

The passive receive capability is maintained because LoRa is a broadcast medium — any receiver within range receives all transmissions without any handshake or acknowledgement.

---

## Decryption

Meshtastic's default channel uses a static AES-256-CTR key publicly documented in the Meshtastic firmware source. Nodes on the default channel can decrypt all traffic on that channel. MeshNarc uses `nanopb` to decode the Protobuf wrapper and then decrypts the payload locally using the static key.

Custom channel keys are not known without out-of-band sharing. Traffic on custom channels appears as encrypted noise and is logged without decryption.

---

## Hop Count as a Proximity Indicator

`hop_count = 0` means the packet was received directly from the originating node — it is within direct LoRa range (up to ~10 km in ideal conditions, typically 1–5 km urban). `hop_count = 1` means one relay hop. High hop counts indicate the node is far from the observer but well-connected to the mesh.

For proximity-based correlation (is this node nearby?), filter on `hop_count <= 1`.

```sql
SELECT primary_id, latitude, longitude, json_extract(metadata, '$.hop_count') as hops
FROM emission_events
WHERE channel_type = 'MESHTASTIC'
  AND json_extract(metadata, '$.hop_count') <= 1
  AND latitude IS NOT NULL;
```
