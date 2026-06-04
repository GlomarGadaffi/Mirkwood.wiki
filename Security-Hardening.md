# Security Hardening

This page documents the security and correctness fixes applied to Mirkwood following a post-publication review by Code Reviewer and Security Engineer agents. All fixes are in commit `f11a6f0`.

---

## Critical Security Fixes

### 1. LLM-Generated SQL: Read-Only Connection Enforcement

**File:** `adapters/analyst.py`  
**Severity:** High

The original `startswith("SELECT")` check was trivially bypassed by writable CTEs:

```sql
WITH x AS (DELETE FROM emission_events) SELECT 1
```

SQLite evaluates the CTE body before the outer `SELECT`, making data destruction possible through any LLM output that starts with `WITH`.

**Fix:** The analyst now opens the database in read-only URI mode:

```python
conn = sqlite3.connect(f"file:{self.db_path}?mode=ro", uri=True)
```

This enforces read-only access at the SQLite engine level, regardless of query content. The string prefix check is retained as a first-pass filter (now also permitting `WITH` for legitimate CTEs).

---

### 2. Gemini API Key in URL Query String

**File:** `adapters/analyst.py`  
**Severity:** High

The original implementation embedded the API key in the request URL:

```python
url = f"https://...?key={self.api_key}"  # BEFORE
```

This caused the key to appear in:
- Server access logs (which log full URLs)
- Proxy logs
- Python exception tracebacks (`HTTPError` includes the URL)
- `mirkwood_pipeline.log` via the exception handler

**Fix:** Key moved to the `X-Goog-Api-Key` request header:

```python
headers = {
    "Content-Type": "application/json",
    "X-Goog-Api-Key": self.api_key,  # AFTER
}
url = "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent"
```

---

### 3. TCP Server: Unbounded Buffer and No Connection Limit

**File:** `adapters/pipeline.py`  
**Severity:** High

The original TCP server accumulated received data in an unbounded string buffer per connection. A client sending large non-newline-terminated data could exhaust process memory.

Additionally, `accept_connections()` spawned tasks with no cap, allowing local file descriptor exhaustion.

**Fix:**

```python
_MAX_CONNECTIONS = 50
_MAX_BUFFER_BYTES = 1 * 1024 * 1024  # 1 MB
semaphore = asyncio.Semaphore(_MAX_CONNECTIONS)

async def handle_client(reader, writer):
    async with semaphore:
        buffer = ""
        while ...:
            buffer += data.decode('utf-8', errors='replace')
            if len(buffer) > _MAX_BUFFER_BYTES:
                logger.warning(f"Buffer limit exceeded from {peer}, closing.")
                break
```

---

### 4. Directory Watcher: Symlink Path Traversal

**File:** `adapters/pipeline.py`  
**Severity:** Medium

The directory watcher used `os.listdir()` without verifying that returned paths were actually inside `incoming_dir`. A symlink inside the watched directory could point to any file on the system, causing arbitrary file reads (and `shutil.move()` of system files into the archive).

**Fix:**

```python
real_incoming = os.path.realpath(self.incoming_dir)
...
real_path = os.path.realpath(file_path)
if not real_path.startswith(real_incoming + os.sep):
    logger.error(f"Path traversal blocked: {file_path}")
    continue
```

---

### 5. Log Injection via Unsanitized TCP Content

**File:** `adapters/pipeline.py`  
**Severity:** Medium

Invalid payloads from TCP clients were logged verbatim:

```python
logger.warning(f"TCP client sent invalid payload format: '{line}'")  # BEFORE
```

A client sending newline-injected content in the payload could forge structured log lines in SIEM systems.

**Fix:** Log only the length:

```python
logger.warning(f"TCP client sent invalid payload format (length={len(line)})")
```

---

### 6. Indirect Prompt Injection via Raw Metadata

**Files:** `adapters/wardriver.py`, `adapters/lte_sniffer.py`  
**Severity:** Medium

Both adapters stored the entire raw input dictionary as `metadata=raw`. This had two consequences:

1. **Datetime serialization crash** — `datetime` objects in raw dicts are not JSON-serializable, causing `json.dumps` to raise `TypeError` at insert time, silently dropping entire batches
2. **Indirect prompt injection** — attacker-controlled content in `metadata` is fed into the analyst's LLM context when users query recent events; injected instructions can manipulate LLM outputs

**Fix:** Explicit field allowlists in both adapters, copying only known, expected fields into `metadata`.

---

## Correctness Fixes

### `cursor.rowcount` After `executemany` Is Unreliable

**File:** `adapters/database.py`

`cursor.rowcount` after `executemany` returns the count for the last statement only, not the batch total. For N rows it always returns 1 (or -1 in some SQLite versions).

**Fix:** Return `len(records)` — the actual number of rows attempted.

### `row_count` Unbound on `executemany` Failure

**File:** `adapters/database.py`

If `executemany` raised an exception, `row_count` was never assigned. The `finally` block then attempted to log it, raising `UnboundLocalError` and swallowing the original exception.

**Fix:** Initialize `row_count = len(records)` before the `try` block.

### `asyncio.Event` at Module Scope

**File:** `adapters/pipeline.py`

`shutdown_event = asyncio.Event()` at module import time creates an event that accumulates `set()` state across multiple `asyncio.run()` calls in test environments. On re-entry, `await shutdown_event.wait()` returns immediately.

**Fix:** Create the event inside `main()` with `global shutdown_event`.

### `os.set_blocking()` on Windows

**File:** `adapters/pipeline.py`

`os.set_blocking()` does not exist on Windows. The `--stdin` flag raised `AttributeError` at runtime.

**Fix:** Guard with `hasattr(os, 'set_blocking')`.

### `parts[0]` IndexError on Safety-Filtered Gemini Response

**File:** `adapters/analyst.py`

Gemini safety filters can return a candidate with an empty `parts` list. The original code indexed `parts[0]` without checking length.

**Fix:**

```python
parts = candidates[0].get("content", {}).get("parts", [])
if not parts:
    raise ValueError("Gemini API returned a candidate with no parts (likely safety-filtered).")
return parts[0].get("text", "").strip()
```

### `datetime.utcnow()` Deprecated in Python 3.12

**File:** `adapters/database.py`

**Fix:** `datetime.now(timezone.utc).isoformat()`

---

## Resource Leak Fixes

| Location | Leak | Fix |
|----------|------|-----|
| `pipeline.py:--stats path` | `_get_connection()` never closed | `try/finally: conn.close()` |
| `pipeline.py:start_socket_server` | Raw `server` socket not closed on exception | `try/finally: server.close()` |
| `pipeline.py:archive path` | 1-second timestamp collision overwrites previous archive | Added `%f` microseconds to format string |
