# LTESniffer Adapter

**File:** `adapters/lte_sniffer.py`  
**Class:** `LTESnifferAdapter`  
**Source tool:** `LTESniffer`  
**Channel type:** `LTE_SNIFFER`

---

## Purpose

LTESniffer passively monitors the LTE downlink control plane using an RTL-SDR dongle. It captures Radio Network Temporary Identifiers (RNTIs) and Temporary Mobile Subscriber Identities (TMSIs) broadcast in the unencrypted Physical Downlink Control Channel (PDCCH) and paging channels — without decoding voice or data content.

This adapter is the cellular equivalent of BearSentinel's trunked radio monitoring: it extracts identity and presence metadata from the control plane without intercepting payload communications.

---

## What LTESniffer Can and Cannot See

**Can see (unencrypted, broadcast):**
- RNTI — allocated per-session by the base station; identifies active connections
- TMSI / Paging TMSI — broadcast during paging events, used to locate devices before encrypted communications begin
- Cell ID — identifies the serving base station
- IMSI fragments — occasionally broadcast during registration procedures

**Cannot see:**
- Voice content (encrypted)
- Data payloads (encrypted)
- Full IMSI (replaced by TMSI after initial registration)

---

## Input Payload

```json
{
  "timestamp": "datetime object or ISO 8601 string",
  "lat": 42.1234,
  "lon": -71.4567,
  "rnti": 4567,
  "cell_id": 100,
  "tmsi": "0x12345678",
  "imsi_fragment": "310260"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `timestamp` | datetime / string | Yes | Observation timestamp |
| `lat` | float | No | Observer latitude |
| `lon` | float | No | Observer longitude |
| `rnti` | int | No | Radio Network Temporary Identifier |
| `cell_id` | int | No | Serving cell identifier |
| `tmsi` | string | No | Temporary Mobile Subscriber Identity (hex) |
| `imsi_fragment` | string | No | MCC+MNC prefix (e.g. `"310260"` = AT&T) |
| `band` | int | No | LTE band number |
| `earfcn` | int | No | E-UTRA Absolute Radio Frequency Channel Number |

---

## Output EmissionEvent

| Field | Value |
|-------|-------|
| `channel_type` | `LTE_SNIFFER` |
| `source_tool` | `LTESniffer` |
| `primary_id` | `str(rnti)` if present, else `str(cell_id)` |
| `secondary_ids` | `[tmsi, imsi_fragment]` (non-null only) |
| `location_source` | `"rtlsdr_gps"` |
| `tags` | `["cellular"]` |
| `metadata` | `{rnti, cell_id, tmsi, imsi_fragment, band, earfcn}` |

---

## Fingerprinting

```python
# Priority: IMSI fragment > TMSI > RNTI/cell ID
if imsi_fragment:
    fingerprint = sha256(f"imsi:{imsi_fragment}".encode()).hexdigest()
elif tmsi:
    fingerprint = sha256(f"tmsi:{tmsi}".encode()).hexdigest()
else:
    fingerprint = sha256(f"LTESniffer:{primary_id}".encode()).hexdigest()
```

RNTI is session-scoped and reassigned frequently — it makes a poor stable identifier. TMSI persists longer but still rotates. IMSI fragments, when available, provide the most stable cross-session identifier and the most meaningful cross-channel correlation anchor (since the same physical SIM appears consistently).

---

## Correlation Value

LTE observations can be joined with P25, BLE, and WiFi observations to build multi-radio presence records. A device with a known IMSI fragment (carrier prefix) appearing in the same spatiotemporal window as a specific P25 unit ID is a strong correlation candidate.

```sql
SELECT
  lte.primary_id AS rnti,
  lte.secondary_ids AS tmsi,
  p25.primary_id AS unit_id,
  lte.latitude, lte.longitude
FROM emission_events lte
JOIN emission_events p25 ON (
  p25.channel_type = 'P25_TRUNK'
  AND ABS(lte.latitude - p25.latitude) < 0.003
  AND ABS(lte.longitude - p25.longitude) < 0.003
  AND ABS(strftime('%s', lte.timestamp) - strftime('%s', p25.timestamp)) < 120
)
WHERE lte.channel_type = 'LTE_SNIFFER';
```

---

## Relationship with Rayhunter

LTESniffer provides passive collection from the LTE control plane. [Rayhunter](Rayhunter-Adapter) provides anomaly detection within that collection — it identifies base stations exhibiting IMSI-catcher behavioral signatures. The two adapters are complementary: LTESniffer maps what is normal; Rayhunter flags what deviates from it.
