# Development Guide

---

## Setup

```bash
# Clone
git clone https://github.com/GlomarGadaffi/Mirkwood
cd Mirkwood

# Install dependencies
pip install -r requirements.txt
```

**Python version:** 3.10+ required. 3.12+ recommended (avoids `datetime.utcnow()` deprecation warnings from older dependency code).

---

## Running the Test Suite

```bash
python tests/test_adapters.py
```

Expected output:

```
Starting Mirkwood Adapter verification...
--------------------------------------------------
BearSentinelAdapter OK!
MeshNarcAdapter OK!
RfpartyAdapter OK!
WardriverAdapter OK!
PocketDialAdapter OK!
LTESnifferAdapter OK!
RayhunterAdapter OK!
DatabaseStore OK!
MirkwoodAnalyst OK!
--------------------------------------------------
ALL TESTS PASSED SUCCESSFULLY! Normalization pipeline is 100% correct!
```

The test suite covers:
- All seven adapter normalization paths
- Field mapping correctness
- Fingerprint stability and cross-channel consistency
- DatabaseStore insertion and retrieval
- MirkwoodAnalyst SQL generation (mocked API) and safety checks

---

## Running the Ingestion Daemon

```bash
# Default: directory watcher + TCP server on :8900
python -m adapters.pipeline --db mirkwood.db

# All three input paths
python -m adapters.pipeline --db mirkwood.db --stdin

# Database stats
python -m adapters.pipeline --stats --db mirkwood.db
```

---

## Running the Analyst

```bash
export GEMINI_API_KEY="AIzaSy..."

python -m adapters.analyst_cli "Find all P25 talkgroup grants from the last hour" --db mirkwood.db
```

See [Query Examples](Query-Examples) for worked queries.

---

## Sending Test Data

### Via TCP (JSON Lines)

```bash
echo '{"source_tool":"BearSentinel","payload":{"timestamp":"2026-06-01T03:00:00Z","lat":42.1234,"lon":-71.4567,"unit_id":12345,"talkgroup_id":999,"grant_type":"grant","call_id":"call-100","system_type":"P25"}}' | nc 127.0.0.1 8900
```

### Via File Drop

```bash
cat > data/incoming/test_event.json << 'EOF'
{
  "source_tool": "MeshNarc",
  "payload": {
    "timestamp": "2026-06-01T03:00:00Z",
    "latitude": 42.1234,
    "longitude": -71.4567,
    "accuracy": 15.0,
    "node_id": "node-55",
    "from_id": "src-1",
    "to_id": "dst-2",
    "hop_count": 1,
    "rssi": -88,
    "snr": 6.2
  }
}
EOF
```

The pipeline picks it up within 2 seconds and moves it to `data/archive/`.

---

## Adding a New Adapter

1. **Create the adapter file** `adapters/your_tool.py`:

```python
from typing import Any, List, Optional
from uuid import uuid4
import hashlib
from adapters.base import NormalizationAdapter, EmissionEvent

class YourToolAdapter(NormalizationAdapter):
    channel_type = "YOUR_CHANNEL"
    source_tool = "YourTool"

    def normalize(self, raw: Any) -> List[EmissionEvent]:
        return [EmissionEvent(
            event_id=uuid4(),
            timestamp=raw['timestamp'],
            latitude=raw.get('lat'),
            longitude=raw.get('lon'),
            accuracy_m=raw.get('accuracy'),
            location_source="your_gps",
            channel_type=self.channel_type,
            source_tool=self.source_tool,
            primary_id=str(raw.get('id')),
            secondary_ids=[],
            device_fingerprint=None,
            metadata={
                "field_a": raw.get("field_a"),
                "field_b": raw.get("field_b"),
                # Explicit allowlist only — never metadata=raw
            },
            observed_duration=None,
            session_id=None,
            tags=["your_tag"],
            enrichment={}
        )]

    def generate_fingerprint(self, event: EmissionEvent) -> Optional[str]:
        if not event.primary_id:
            return None
        return hashlib.sha256(f"YourTool:{event.primary_id}".encode()).hexdigest()
```

2. **Register in `adapters/mirkwood_normalizer.py`:**

```python
from adapters.your_tool import YourToolAdapter

self.adapters = {
    ...
    "YourTool": YourToolAdapter(),
}
```

3. **Add tests in `tests/test_adapters.py`:**

```python
async def test_your_tool_adapter():
    print("Testing YourToolAdapter...")
    normalizer = MirkwoodNormalizer()
    raw_data = {
        "timestamp": to_datetime("2026-06-01T03:00:00Z"),
        "lat": 42.1234,
        "lon": -71.4567,
        "id": "device-001",
        "field_a": "value_a"
    }
    events = await normalizer.process("YourTool", raw_data)
    assert len(events) == 1
    assert events[0].channel_type == "YOUR_CHANNEL"
    assert events[0].primary_id == "device-001"
    assert events[0].device_fingerprint is not None
    print("YourToolAdapter OK!")
```

---

## Metadata Field Policy

**Never** assign `metadata=raw` or `metadata=some_dict` where `some_dict` comes directly from untrusted input. Always use an explicit allowlist:

```python
# WRONG — crashes on datetime objects, enables prompt injection
metadata=raw

# CORRECT — explicit fields, known types, JSON-safe
metadata={
    "field_a": raw.get("field_a"),
    "field_b": raw.get("field_b"),
}
```

This prevents:
- `TypeError` from `json.dumps()` on non-serializable values (datetime, bytes, etc.)
- Indirect prompt injection into the Gemini analyst via stored metadata

---

## Project Layout

```
Mirkwood/
├── adapters/
│   ├── __init__.py
│   ├── base.py                 # Core dataclasses and protocol
│   ├── mirkwood_normalizer.py  # Adapter router
│   ├── database.py             # SQLite store
│   ├── pipeline.py             # Async ingestion daemon
│   ├── analyst.py              # NL→SQL analyst
│   ├── analyst_cli.py          # CLI wrapper
│   ├── bcd325p2.py             # BearSentinel (P25/EDACS)
│   ├── meshnarc.py             # MeshNarc (Meshtastic)
│   ├── rfparty.py              # rfparty (BLE)
│   ├── wardriver.py            # wardriver_rev3 (WiFi/BT)
│   ├── pocket_dial.py          # pocket-dial (SIP)
│   ├── lte_sniffer.py          # LTESniffer (LTE)
│   └── rayhunter.py            # Rayhunter (rogue cell)
├── tests/
│   └── test_adapters.py
├── data/
│   ├── incoming/               # Drop zone for pipeline
│   └── archive/                # Processed files
├── DISCLAIMER.md
├── EmissionEvent_Schema.md
├── INTEGRATION_MAP.md
├── architecture.md
├── requirements.txt
└── README.md
```
