# Integration Map

Mirkwood is the master fusion engine for the GlomarGadaffi RF/VoIP ecosystem. Each upstream repository operates independently as a sensor, edge node, or signaling proxy.

---

## Ecosystem Tree

```
GlomarGadaffi/ Emitters & Capture Nodes
├── BearSentinel (BCD325P2 telemetry) ────────> adapters/bcd325p2.py ──┐
├── MeshNarc (LoRa Meshtastic packet) ────────> adapters/meshnarc.py ──┤
├── rfparty-xyz (BLE Situational) ────────────> adapters/rfparty.py ───┤
├── wardriver_rev3 (WiFi + BT scans) ─────────> adapters/wardriver.py ─┼─> MirkwoodNormalizer -> DatabaseStore -> emission_events
├── pocket-dial (SIP VoIP signaling) ─────────> adapters/pocket_dial.py┤
├── Rayhunter (Cell IMSI-Catcher) ────────────> adapters/rayhunter.py ─┤
├── LTESniffer (LTE Control Plane) ───────────> adapters/lte_sniffer.py┘
│
├── SplunkUniden & p25logger ─────────────────> Feeds BearSentinel
├── BC325P2-Spec ─────────────────────────────> Defines BearSentinel schemas
├── CDRChat ──────────────────────────────────> Feeds pocket-dial / CDR records
├── LoraWalk & AspenSniff ────────────────────> Feeds MeshNarc / Wardriver
└── i-am-the-CA-now- & shroud-speak ──────────> Secures/encrypts VoIP & SIP signaling
```

---

## Repository-to-Adapter Mapping

| Upstream Repo(s) | Channel | Adapter | Key field mapping |
|---|---|---|---|
| BearSentinel, p25logger, BC325P2-Spec | `P25_TRUNK` / `EDACS` | `bcd325p2.py` | `unit_id` → `primary_id`; `talkgroup_id` → `secondary_ids`; `call_id` → `session_id` |
| MeshNarc | `MESHTASTIC` | `meshnarc.py` | `node_id` → `primary_id`; `from_id`/`to_id` → `secondary_ids` |
| rfparty-xyz | `BLE` | `rfparty.py` | `mac` → `primary_id`; `service_uuids` → `secondary_ids` |
| wardriver_rev3, LoraWalk, AspenSniff | `WIFI` / `BT` | `wardriver.py` | `bssid`/`mac` → `primary_id`; WiGLE data → `enrichment` |
| pocket-dial, CDRChat, shroud-speak | `SIP` | `pocket_dial.py` | `extension` → `primary_id`; `call_id` → `session_id` |
| LTESniffer (RTL-SDR community builds) | `LTE_SNIFFER` | `lte_sniffer.py` | `rnti` → `primary_id`; `tmsi`/`imsi_fragment` → `secondary_ids` |
| EFF Rayhunter and community ports | `IMSI_CATCHER_DETECT` | `rayhunter.py` | `cell_id` → `primary_id`; `anomaly_score` → `metadata` |

---

## Cross-Tool Fingerprint Stability

MAC normalization (lowercase, colons removed, SHA-256) is **identical** across `rfparty.py` and `wardriver.py`. This means a wardriver WiFi event and an rfparty BLE event from the same physical hardware address produce identical `device_fingerprint` values, enabling cross-protocol device tracking without any additional join key.

---

## Example Cross-Channel Queries

**Hardware address fusion** — WiFi BSSID (wardriver) correlated with BLE (rfparty):

```sql
SELECT a.primary_id AS wifi_bssid, b.primary_id AS ble_mac,
       a.timestamp AS wifi_ts, b.timestamp AS ble_ts
FROM emission_events a
JOIN emission_events b ON a.device_fingerprint = b.device_fingerprint
WHERE a.channel_type = 'WIFI'
  AND b.channel_type = 'BLE'
LIMIT 100;
```

**P25 unit + Meshtastic node spatiotemporal co-occurrence:**

```sql
SELECT a.timestamp, a.primary_id AS unit_id, b.primary_id AS mesh_node
FROM emission_events a
JOIN emission_events b
  ON ABS(julianday(a.timestamp) - julianday(b.timestamp)) * 86400 < 60
WHERE a.source_tool = 'BearSentinel'
  AND b.source_tool = 'MeshNarc'
  AND a.latitude IS NOT NULL
LIMIT 100;
```

**Rogue cell + LTE RNTI co-occurrence:**

```sql
SELECT r.timestamp, r.primary_id AS suspect_cell, l.primary_id AS rnti
FROM emission_events r
JOIN emission_events l
  ON ABS(julianday(r.timestamp) - julianday(l.timestamp)) * 86400 < 300
WHERE r.source_tool = 'Rayhunter'
  AND l.source_tool = 'LTESniffer'
LIMIT 100;
```
