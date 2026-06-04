# Adapters

Mirkwood's ingestion layer has seven per-tool adapters. Each adapter implements the `NormalizationAdapter` protocol defined in `adapters/base.py`:

```python
class NormalizationAdapter(Protocol):
    @property
    def channel_type(self) -> str: ...

    @property
    def source_tool(self) -> str: ...

    def normalize(self, raw: Any) -> List[EmissionEvent]: ...

    def generate_fingerprint(self, event: EmissionEvent) -> str: ...
```

The `MirkwoodNormalizer` class routes incoming payloads to the correct adapter by `source_tool` name and applies fingerprinting after normalization.

---

## Adapter Index

| Adapter Class | File | `source_tool` | `channel_type` |
|---------------|------|---------------|----------------|
| `BearSentinelAdapter` | `bcd325p2.py` | `BearSentinel` | `P25_TRUNK` |
| `MeshNarcAdapter` | `meshnarc.py` | `MeshNarc` | `MESHTASTIC` |
| `RfpartyAdapter` | `rfparty.py` | `rfparty` | `BLE` |
| `WardriverAdapter` | `wardriver.py` | `wardriver_rev3` | `WIFI` / `BT` |
| `PocketDialAdapter` | `pocket_dial.py` | `pocket-dial` | `SIP` |
| `LTESnifferAdapter` | `lte_sniffer.py` | `LTESniffer` | `LTE_SNIFFER` |
| `RayhunterAdapter` | `rayhunter.py` | `Rayhunter` | `IMSI_CATCHER_DETECT` |

---

## Input Format

Each adapter's `normalize()` receives the `payload` value from the input JSON wrapper:

```json
{
  "source_tool": "BearSentinel",
  "payload": { ... }
}
```

The payload schema is tool-specific. See each adapter's wiki page for the expected payload structure.

---

## Adding a New Adapter

1. Create `adapters/your_tool.py` implementing the `NormalizationAdapter` protocol
2. Define `channel_type` and `source_tool` class attributes
3. Implement `normalize(raw) -> List[EmissionEvent]` — return one event per observation
4. Implement `generate_fingerprint(event) -> str` — return a stable SHA-256 hex string
5. Register in `adapters/mirkwood_normalizer.py`:

```python
self.adapters = {
    ...
    "YourTool": YourToolAdapter(),
}
```

6. Add a test case to `tests/test_adapters.py` covering at least: field mapping, fingerprint stability, and tag assignment

---

## Per-Adapter Pages

- [BearSentinel](BearSentinel-Adapter) — P25 / EDACS trunked radio
- [MeshNarc](MeshNarc-Adapter) — Passive Meshtastic LoRa
- [rfparty](rfparty-Adapter) — Bluetooth Low Energy
- [wardriver](wardriver-Adapter) — WiFi + Classic Bluetooth
- [pocket-dial](pocket-dial-Adapter) — SIP/VoIP signaling
- [LTESniffer](LTESniffer-Adapter) — LTE downlink control plane
- [Rayhunter](Rayhunter-Adapter) — Rogue cell / IMSI-catcher detection
