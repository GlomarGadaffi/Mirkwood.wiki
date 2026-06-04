# Testing

The test suite is in `tests/test_adapters.py`. It covers all seven adapters, the database layer, and the analyst interface.

---

## Running the Tests

```bash
python tests/test_adapters.py
```

A passing run prints:

```
Starting Mirkwood Adapter verification...
--------------------------------------------------
Testing BearSentinelAdapter... BearSentinelAdapter OK!
Testing MeshNarcAdapter...     MeshNarcAdapter OK!
Testing RfpartyAdapter...      RfpartyAdapter OK!
Testing WardriverAdapter...    WardriverAdapter OK!
Testing PocketDialAdapter...   PocketDialAdapter OK!
Testing LTESnifferAdapter...   LTESnifferAdapter OK!
Testing RayhunterAdapter...    RayhunterAdapter OK!
Testing DatabaseStore integration... DatabaseStore OK!
Testing MirkwoodAnalyst NLP-to-SQL logic (mocked API)... MirkwoodAnalyst OK!
--------------------------------------------------
ALL TESTS PASSED SUCCESSFULLY! Normalization pipeline is 100% correct!
```

The test database (`test_mirkwood.db`) is created and deleted automatically. No persistent state is written.

---

## What Each Test Covers

### `test_bear_sentinel_adapter`
- Correct `channel_type` (`P25_TRUNK`), `source_tool`, coordinates, `primary_id`, `secondary_ids`, `session_id`, tags
- `device_fingerprint` is a 64-character hex string

### `test_meshnarc_adapter`
- Correct `channel_type` (`MESHTASTIC`), `primary_id` (node ID), `secondary_ids` (from/to IDs)
- Both `"mesh"` and `"position"` tags present when coordinates are included
- `metadata["short_name"]` preserved

### `test_rfparty_adapter`
- Correct `channel_type` (`BLE`), `primary_id` (MAC), `secondary_ids` (service UUIDs)
- `"beacon"` tag present, `device_fingerprint` non-null

### `test_wardriver_adapter`
- Processes a mixed list containing one WIFI and one BT record
- WIFI: `channel_type = "WIFI"`, `"wifi"` tag
- BT: `channel_type = "BT"`, `"bluetooth"` tag
- **Critical cross-tool test:** A wardriver WIFI event from `AA:BB:CC:DD:EE:FF` and an rfparty event from `aa:bb:cc:dd:ee:ff` produce the same `device_fingerprint`

### `test_pocket_dial_adapter`
- Correct `channel_type` (`SIP`), `primary_id` (extension), `secondary_ids` (contact URI), `session_id` (call ID)
- Both `"sip"` and the call state (`"RINGING"`) in tags

### `test_lte_sniffer_adapter`
- Correct `channel_type` (`LTE_SNIFFER`), `primary_id` (RNTI as string)
- `secondary_ids` contains TMSI and IMSI fragment, `"cellular"` tag present

### `test_rayhunter_adapter`
- Correct `channel_type` (`IMSI_CATCHER_DETECT`), `primary_id` (cell ID as string)
- Tags include `"cellular"`, `"rogue"`, and `"downgrade"`
- `metadata["anomaly_score"]` is `0.85`

### `test_database_store`
- Creates a fresh test database, inserts one BearSentinel event, reads it back
- Verifies `source_tool`, `channel_type`, `primary_id`, `session_id`, and `latitude` round-trip correctly

### `test_mirkwood_analyst`
- Instantiates `MirkwoodAnalyst` with a mock API key
- Replaces `_call_gemini_rest` with a mock returning predetermined SQL for in-scope questions and `CANNOT_ANSWER` for out-of-scope ones
- Verifies `success: False` and `sql: None` when the sentinel fires

---

## Running with pytest

```bash
pytest tests/test_adapters.py -v
```

Note: pytest will not automatically discover async test functions without `pytest-asyncio`. Using `python tests/test_adapters.py` directly is the supported method.
