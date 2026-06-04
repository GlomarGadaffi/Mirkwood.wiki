# Architecture

Mirkwood has three layers. The top layer is withheld. The bottom two are published.

---

## Layer 1: Capture (Withheld)

The capture layer consists of independent sensor nodes inside a physically contained RF lab. It is not reproduced in this repository. The hardware bill of materials, firmware, antenna configurations, operating frequencies, and synthetic scenario generator are withheld by design.

What is withheld is the reproduction path. What is published demonstrates the methodology. See [DISCLAIMER.md](https://github.com/GlomarGadaffi/Mirkwood/blob/main/DISCLAIMER.md) for the full scope statement.

---

## Layer 2: Ingestion

The ingestion layer is a production-grade async Python daemon (`IngestionPipeline`) with three concurrent input paths:

```
┌─────────────────────────────────────────────────┐
│              INGESTION PIPELINE                 │
│                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌───────┐ │
│  │  Directory   │  │  TCP Socket  │  │ STDIN │ │
│  │  Watcher     │  │  :8900       │  │ Pipe  │ │
│  └──────┬───────┘  └──────┬───────┘  └───┬───┘ │
│         │                 │              │      │
│         └─────────────────┴──────────────┘      │
│                           │                     │
│                           ▼                     │
│              ┌────────────────────┐             │
│              │ MirkwoodNormalizer │             │
│              │   (adapter router) │             │
│              └────────┬───────────┘             │
│                       │                         │
│                       ▼                         │
│              ┌────────────────────┐             │
│              │   DatabaseStore    │             │
│              │     (SQLite)       │             │
│              └────────────────────┘             │
└─────────────────────────────────────────────────┘
```

### Input paths

**Directory Watcher** — Polls `data/incoming/` every 2 seconds for JSON files. Each file carries a `source_tool` key and a `payload` key. Successfully ingested files are moved to `data/archive/` with a microsecond-resolution timestamp prefix.

**TCP Socket Server** — Listens on `127.0.0.1:8900` (default). Accepts newline-delimited JSON streams (JSON Lines format). Supports up to 50 concurrent connections with a 1 MB per-connection buffer ceiling.

**STDIN Reader** — Accepts piped JSON line streams from any upstream process. POSIX only (uses `os.set_blocking`); gracefully degrades on Windows with a logged warning.

### Normalization

All input passes through `MirkwoodNormalizer`, which routes payloads to the appropriate per-tool adapter by `source_tool` name. Each adapter produces one or more `EmissionEvent` objects in the unified schema.

### Persistence

`DatabaseStore` writes events to SQLite using parameterized batch inserts. The schema is initialized on startup if not present. Four indexes cover the primary query patterns: timestamp, device fingerprint, primary ID, and tool+timestamp.

---

## Layer 3: Analysis

The analysis layer accepts natural language questions, generates read-only SQLite SELECT queries via a schema-in-prompt LLM call (Gemini 2.5 Flash), executes them against the database, and renders results to the terminal alongside the generated SQL.

```
User Question
     │
     ▼
┌──────────────────────────────┐
│      MirkwoodAnalyst         │
│                              │
│  schema prompt + question    │
│         ──────►              │
│              Gemini API      │
│         ◄──────              │
│       generated SQL          │
│                              │
│  read-only SQLite connection │
│  (file:path?mode=ro uri)     │
│         ──────►              │
│            results           │
│         ◄──────              │
└──────────────────────────────┘
     │
     ▼
Terminal Output (table + SQL)
```

**Design constraints:**
- No RAG, no vector store, no agent framework
- One Gemini call per question
- Read-only SQLite URI enforces no writes at the engine level
- `CANNOT_ANSWER` escape hatch returned when the question is out of schema scope
- Gemini API key is passed in the `X-Goog-Api-Key` header — never in the URL

---

## Design Decisions

### Why SQLite and not PostgreSQL?

The research envelope is a single-node, airgapped lab. SQLite eliminates a network dependency, simplifies deployment, and is sufficient for the record volumes produced by synthetic scenarios. The `DatabaseStore` class is structured to migrate to PostgreSQL with minimal changes if production scale requires it.

### Why no agent framework for the analyst?

The analyst's job is bounded and deterministic: schema is fixed, query language is fixed, result format is fixed. An agent framework adds latency, cost, and failure surface without expanding capability. One call, one result, one escape hatch.

### Why seven adapters instead of a generic parser?

Each RF/VoIP channel has distinct data structures, identifier namespaces, and fingerprinting logic. A generic parser would collapse meaningful differences in how identity is expressed across channels — exactly the thing Mirkwood's methodology depends on. Per-tool adapters preserve semantic fidelity.

---

## File Map

```
adapters/
├── __init__.py             # Package exports
├── base.py                 # GeoPoint, EmissionEvent, NormalizationAdapter
├── mirkwood_normalizer.py  # Adapter router
├── database.py             # DatabaseStore (SQLite)
├── pipeline.py             # IngestionPipeline (async daemon)
├── analyst.py              # MirkwoodAnalyst (NL→SQL)
├── analyst_cli.py          # Terminal interface
├── bcd325p2.py             # BearSentinel (P25/EDACS)
├── meshnarc.py             # MeshNarc (Meshtastic)
├── rfparty.py              # rfparty (BLE)
├── wardriver.py            # wardriver_rev3 (WiFi/BT)
├── pocket_dial.py          # pocket-dial (SIP)
├── lte_sniffer.py          # LTESniffer (LTE)
└── rayhunter.py            # Rayhunter (rogue cell)
```
