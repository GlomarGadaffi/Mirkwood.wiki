# pocket-dial Adapter

**File:** `adapters/pocket_dial.py`  
**Class:** `PocketDialAdapter`  
**Source tool:** `pocket-dial`  
**Channel type:** `SIP`

---

## Purpose

pocket-dial is a lightweight SIP/PBX server designed to run on ESP32 hardware, enabling sovereign local voice communications without cellular infrastructure. This adapter normalizes its SIP signaling events — `REGISTER`, `INVITE`, `RINGING`, `ACTIVE`, `BYE` — into EmissionEvents for correlation with RF observations.

The adapter captures SIP session metadata only. Voice media (RTP) flows peer-to-peer between endpoints and never passes through the ingestion pipeline.

---

## About pocket-dial

pocket-dial runs a SIP registrar and proxy directly on the ESP32 microcontroller. When phones register with pocket-dial:

1. SIP signaling (`REGISTER`, `INVITE`, `ACK`, `BYE`) is processed by the microcontroller
2. Once a call is established, RTP audio flows directly between phones — no server relay
3. No internet connection is required; the system operates on a local PoE network or SoftAP

This makes pocket-dial suitable for communications in environments where cellular infrastructure is unavailable, monitored, or shut down. See [pocket-dial repository](https://github.com/GlomarGadaffi/pocket-dial).

---

## Input Payload

```json
{
  "timestamp": "datetime object or ISO 8601 string",
  "lat": 42.1234,
  "lon": -71.4567,
  "accuracy": 12.0,
  "extension": "1001",
  "contact": "sip:alice@sip.com",
  "call_id": "call-12345",
  "sdp": "v=0\no=alice...",
  "call_state": "RINGING",
  "duration": "PT5M"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `timestamp` | datetime / string | Yes | SIP event timestamp |
| `lat` | float | No | Server/endpoint latitude |
| `lon` | float | No | Server/endpoint longitude |
| `accuracy` | float | No | GPS accuracy |
| `extension` | string | Yes | SIP extension number |
| `contact` | string | No | SIP contact URI |
| `call_id` | string | Yes | SIP Call-ID header value |
| `sdp` | string | No | Session Description Protocol body |
| `call_state` | string | No | `REGISTER`, `RINGING`, `ACTIVE`, `BYE` |
| `duration` | string | No | Call duration (ISO 8601) |

---

## Output EmissionEvent

| Field | Value |
|-------|-------|
| `channel_type` | `SIP` |
| `source_tool` | `pocket-dial` |
| `primary_id` | `extension` |
| `secondary_ids` | `[contact]` if present |
| `session_id` | `call_id` |
| `observed_duration` | `duration` |
| `location_source` | `"sip_server"` |
| `tags` | `["sip", call_state]` if call_state present |
| `metadata` | `{extension, contact, call_id, call_state, sdp_present}` |

---

## Fingerprinting

```python
fingerprint = sha256(f"SIP:{extension}".encode()).hexdigest()
```

SIP extensions are local identifiers scoped to a single pocket-dial instance. The fingerprint is stable within a deployment but will not correlate across different PBX instances.

---

## Session Correlation

SIP sessions provide `session_id` (`call_id`), making it possible to track the lifecycle of a single call across multiple events:

```sql
SELECT event_id, timestamp, primary_id AS extension,
       tags, json_extract(metadata, '$.call_state') AS state
FROM emission_events
WHERE channel_type = 'SIP'
  AND session_id = 'call-12345'
ORDER BY timestamp;
```

---

## Correlation with RF Events

When pocket-dial activates alongside a Mirkwood deployment, active SIP sessions can be joined with concurrent P25, Meshtastic, or BLE observations at the same location to establish a coordinated communications picture:

```sql
SELECT
  s.primary_id AS sip_ext,
  s.session_id,
  json_extract(s.metadata, '$.call_state') AS call_state,
  COUNT(p.event_id) AS p25_events_concurrent
FROM emission_events s
JOIN emission_events p ON (
  p.channel_type = 'P25_TRUNK'
  AND ABS(strftime('%s', s.timestamp) - strftime('%s', p.timestamp)) < 60
)
WHERE s.channel_type = 'SIP'
  AND s.tags LIKE '%"ACTIVE"%'
GROUP BY s.event_id
ORDER BY p25_events_concurrent DESC;
```

---

## SENTINEL-NODE Context

In the SENTINEL-NODE framework, pocket-dial activates during Defending Mode as a local communications fallback. If cellular towers are shut down or being monitored, connected local endpoints can still communicate via SIP over the PoE backbone or local SoftAP, without any external routing.

The pocket-dial Mirkwood adapter logs the activation of these sessions for inclusion in the salience score timeline and policy report.
