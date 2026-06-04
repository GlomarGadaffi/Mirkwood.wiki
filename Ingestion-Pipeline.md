# Ingestion Pipeline

**File:** `adapters/pipeline.py`  
**Class:** `IngestionPipeline`  
**Entry point:** `python -m adapters.pipeline`

---

## Overview

The ingestion pipeline is a production-grade async Python daemon that runs three concurrent input paths simultaneously, normalizing all incoming data through the adapter layer and persisting it to SQLite.

```
python -m adapters.pipeline \
  --db mirkwood.db \
  --incoming data/incoming \
  --archive data/archive \
  --port 8900
```

---

## Input Paths

### 1. Directory Watcher

Polls `data/incoming/` every 2 seconds for JSON files matching `*.json`. Each file must have this structure:

```json
{
  "source_tool": "BearSentinel",
  "payload": { ... }
}
```

**Success path:** file is ingested, moved to `data/archive/YYYYMMDDHHMMSSFFFFFFFILENAME.json`  
**Error path:** file is moved to `data/archive/error_FILENAME.json`

The archive timestamp uses microsecond precision (`%f`) to prevent collision when multiple files of the same name arrive within the same second.

**Security:** Each file path is resolved with `os.path.realpath()` before opening. Files whose resolved path escapes `data/incoming/` (e.g., symlinks pointing elsewhere) are rejected with a logged error.

### 2. TCP Socket Server

Listens on `127.0.0.1:8900` (default) for newline-delimited JSON streams (JSON Lines format):

```
{"source_tool": "MeshNarc", "payload": {...}}\n
{"source_tool": "BearSentinel", "payload": {...}}\n
```

**Limits:**
- Maximum 50 concurrent connections (enforced via `asyncio.Semaphore`)
- 1 MB per-connection buffer ceiling (closes connection on breach)
- Invalid lines are rejected with a log entry showing only the line length (not content, to prevent log injection)

**Testing:**
```bash
echo '{"source_tool":"BearSentinel","payload":{"timestamp":"2026-06-01T03:00:00Z","lat":42.12,"lon":-71.45,"unit_id":12345,"talkgroup_id":999,"grant_type":"grant","call_id":"call-100"}}' | nc 127.0.0.1 8900
```

### 3. STDIN Reader

```bash
cat events.jsonl | python -m adapters.pipeline --stdin
```

Accepts the same JSON Lines format as the TCP server. **POSIX only** — uses `os.set_blocking()` which is unavailable on Windows. On Windows, the `--stdin` flag logs a warning and returns without starting the reader.

---

## CLI Reference

```
python -m adapters.pipeline [OPTIONS]

Options:
  --db PATH        SQLite database path (default: mirkwood.db)
  --incoming PATH  Directory to watch for incoming files (default: data/incoming)
  --archive PATH   Archive directory for processed files (default: data/archive)
  --port INT       TCP port to listen on (default: 8900)
  --stdin          Also read JSON Lines from STDIN
  --stats          Print database statistics and exit
```

### `--stats` Output

```
------------------------------------------------------------
MIRKWOOD DATABASE STATISTICS (/path/to/mirkwood.db)
------------------------------------------------------------
Total Normalized Events: 1,247

Events per Ingested Tool:
 - BearSentinel: 432 events
 - MeshNarc: 189 events
 - rfparty: 315 events
 - wardriver_rev3: 201 events
 - LTESniffer: 84 events
 - Rayhunter: 26 events

Last 5 Ingested Events:
 1. [2026-06-01T14:32:07] BearSentinel (P25_TRUNK) | ID: 12345
 ...
------------------------------------------------------------
```

---

## Graceful Shutdown

The daemon handles `SIGINT` and `SIGTERM`. On signal receipt:

1. Sets the internal `shutdown_event`
2. Directory watcher and STDIN reader exit their polling loops
3. TCP server stops accepting new connections
4. All tasks are cancelled
5. `asyncio.gather()` waits for all tasks to complete
6. Process exits cleanly

`Ctrl+C` triggers a clean shutdown.

---

## Logging

Structured logs write to both `stdout` and `mirkwood_pipeline.log`:

```
2026-06-01 14:32:07,123 [INFO] mirkwood.pipeline: Mirkwood Production Daemon successfully started!
2026-06-01 14:32:08,441 [INFO] mirkwood.pipeline: Detected incoming file: event_001.json
2026-06-01 14:32:08,453 [INFO] mirkwood.pipeline: Ingested 1 event(s) from tool: 'BearSentinel'
2026-06-01 14:32:08,461 [INFO] mirkwood.pipeline: File archived to: data/archive/20260601143208441123_event_001.json
```

---

## Architecture: Shutdown Event Initialization

The `shutdown_event` (`asyncio.Event`) is created inside `main()` to ensure it binds to the running event loop. Module-scope event objects created before `asyncio.run()` can accumulate set state across multiple runs (relevant in test environments).

```python
async def main():
    global shutdown_event
    shutdown_event = asyncio.Event()
    ...
```

---

## Ingestion Flow

```
Input (file / TCP / stdin)
         │
         ▼
    parse JSON
         │
         ▼
  extract source_tool + payload
         │
         ▼
  MirkwoodNormalizer.process()
         │
         ├── BearSentinelAdapter.normalize() → [EmissionEvent]
         ├── MeshNarcAdapter.normalize() → [EmissionEvent]
         └── ... etc
         │
         ▼
  adapter.generate_fingerprint() for each event
         │
         ▼
  DatabaseStore.insert_events([EmissionEvent, ...])
         │
         ▼
  SQLite: emission_events table
```
