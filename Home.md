# Mirkwood

> *"To see is to be bound. Per-channel anonymity is deniable. The joint distribution is not."*

Mirkwood is a synthetic research platform demonstrating how independent wireless channels — observed together — collapse pseudonymity without breaking any single protocol's encryption. It fuses passive emissions from seven distinct RF and VoIP channels into a unified spatiotemporal database and exposes a natural-language query interface against that database.

All data feeding the published pipeline is strictly synthetic, produced by a physically contained lab. The capture hardware, firmware, frequencies, and calibration data are withheld by design.

---

## Wiki Navigation

### Core Concepts
| Page | Description |
|------|-------------|
| [Architecture](Architecture) | Three-layer system design: Capture, Ingestion, Analysis |
| [EmissionEvent Schema](EmissionEvent-Schema) | The unified cross-channel data model |
| [Correlation Methodology](Correlation-Methodology) | The academic basis for joint-distribution pseudonymity collapse |
| [Threat Model](Threat-Model) | What Mirkwood demonstrates and what it explicitly does not |

### Ingestion Layer
| Page | Description |
|------|-------------|
| [Ingestion Pipeline](Ingestion-Pipeline) | The async production daemon: directory watcher, TCP server, stdin |
| [Adapters Overview](Adapters) | All seven per-tool normalizers |
| [BearSentinel Adapter](BearSentinel-Adapter) | P25 / EDACS trunked radio telemetry |
| [MeshNarc Adapter](MeshNarc-Adapter) | Passive Meshtastic LoRa mesh SIGINT |
| [rfparty Adapter](rfparty-Adapter) | BLE situational awareness |
| [wardriver Adapter](wardriver-Adapter) | WiFi + BT wardriving |
| [pocket-dial Adapter](pocket-dial-Adapter) | SIP/VoIP signaling |
| [LTESniffer Adapter](LTESniffer-Adapter) | LTE downlink control plane |
| [Rayhunter Adapter](Rayhunter-Adapter) | Rogue cell / IMSI-catcher detection |

### Analysis Layer
| Page | Description |
|------|-------------|
| [Analyst](Analyst) | Natural language to SQLite via Gemini — architecture and usage |
| [Query Examples](Query-Examples) | Worked cross-channel correlation queries |

### Development
| Page | Description |
|------|-------------|
| [Development Guide](Development) | Setup, test suite, contributing |
| [Security Hardening](Security-Hardening) | Security fixes applied post-review |

### Sister Project
| Page | Description |
|------|-------------|
| [SENTINEL-NODE](SENTINEL-NODE) | The defensive counterpart — policy demonstration of community counter-surveillance |

---

## Quick Start

```bash
pip install -r requirements.txt

# Run the ingestion daemon
python -m adapters.pipeline --db mirkwood.db --port 8900

# Query in natural language
export GEMINI_API_KEY="..."
python -m adapters.analyst_cli "Find all BLE beacons co-located with P25 grants in the same 5-minute window" --db mirkwood.db

# Run tests
python tests/test_adapters.py
```

---

## Repository

[github.com/GlomarGadaffi/Mirkwood](https://github.com/GlomarGadaffi/Mirkwood)
