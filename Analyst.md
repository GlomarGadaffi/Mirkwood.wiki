# Analyst

**File:** `adapters/analyst.py`  
**Class:** `MirkwoodAnalyst`  
**CLI:** `python -m adapters.analyst_cli "your question" --db mirkwood.db`

---

## Overview

The analyst converts natural language questions into SQLite SELECT queries using Gemini 2.5 Flash, executes them against the Mirkwood database in read-only mode, and returns structured results. It requires a `GEMINI_API_KEY` or `GOOGLE_API_KEY` environment variable.

```bash
export GEMINI_API_KEY="AIzaSy..."
python -m adapters.analyst_cli "Find all BLE devices observed within 200m of a P25 grant" --db mirkwood.db
```

---

## Architecture

The analyst is a single-call pipeline with no RAG, no vector store, and no agent framework:

```
User Question
     │
     ▼
schema_prompt + question → Gemini 2.5 Flash
     │
     ▼
Raw LLM output (SQL or "CANNOT_ANSWER")
     │
     ▼
Clean markdown formatting (strip ```sql blocks)
     │
     ├── "CANNOT_ANSWER" → return error result
     ├── Non-SELECT → return security check failure
     └── SELECT query → execute on read-only SQLite
                           │
                           ▼
                        results → terminal table
```

---

## Security Model

### Read-Only Connection

The analyst opens the SQLite database in read-only URI mode:

```python
conn = sqlite3.connect(f"file:{self.db_path}?mode=ro", uri=True)
```

This enforces read-only access at the SQLite engine level. No LLM-generated query can write to, modify, or delete from the database regardless of content — the driver raises `sqlite3.OperationalError` on any write attempt.

### First-Pass Guard

A string prefix check rejects obvious non-SELECT statements before the read-only connection enforces it:

```python
if not sql_stripped.startswith("SELECT") and not sql_stripped.startswith("WITH"):
    # reject
```

`WITH` is permitted to allow Common Table Expressions (CTEs), which are common in complex cross-join queries. The read-only connection prevents any CTE that wraps DML.

### API Key Handling

The Gemini API key is passed as a request header (`X-Goog-Api-Key`), never in the URL query string. This prevents key exposure in:
- Server access logs (URL is logged; headers typically are not)
- Proxy logs
- Python exception tracebacks (which include the URL)

---

## Schema Prompt

The schema prompt fed to Gemini includes the full `emission_events` column list with types, descriptions of JSON-serialized array columns, and examples:

```
TABLE: emission_events
COLUMNS:
  - event_id (TEXT, Primary Key, UUID string)
  - timestamp (TEXT, ISO 8601 UTC)
  - channel_type (TEXT, e.g. 'P25_TRUNK', 'BLE', 'MESHTASTIC', ...)
  - primary_id (TEXT, main identifier)
  - secondary_ids (TEXT, JSON array string)
  - device_fingerprint (TEXT, SHA-256 hex)
  - metadata (TEXT, JSON object string)
  - tags (TEXT, JSON array string)
  ...

DIALECT & QUERY CONSTRAINTS:
1. Standard SQLite SQL only.
2. Return ONLY the naked SQL — no markdown code blocks.
3. For JSON fields, use json_extract() or json_each().
4. Maximum 100 rows unless specified.
5. SELECT only.
6. If unanswerable, return literal: CANNOT_ANSWER
```

---

## The CANNOT_ANSWER Escape Hatch

When the question cannot be answered from the available schema, Gemini returns the literal string `CANNOT_ANSWER`. The analyst surfaces this as:

```json
{
  "question": "...",
  "sql": null,
  "success": false,
  "error": "The question is out of scope or cannot be answered using the emission_events schema.",
  "results": []
}
```

Questions that trigger CANNOT_ANSWER include:
- Questions requiring data not in the schema ("who is the owner of this device?")
- Requests for computations the schema cannot support ("what is the probability this person is a federal agent?")
- Questions referencing other databases or external APIs

---

## Terminal Output Format

The CLI renders results as an ASCII table with truncated columns:

```
----------------------------------------------------------------------
Mirkwood AI Analyst - Query: 'Find all rogue cell detections'
----------------------------------------------------------------------
SQL GENERATED:
  SELECT * FROM emission_events WHERE channel_type = 'IMSI_CATCHER_DETECT' LIMIT 100

QUERY RESULTS:

event_id                              | timestamp                  | channel_type        | primary_id
--------------------------------------+----------------------------+---------------------+-----------
3f2a1b4c-...                          | 2026-06-01T14:22:07.000000 | IMSI_CATCHER_DETECT | 999
...

[ Returned 3 rows ]
```

---

## Python API

```python
from adapters.analyst import MirkwoodAnalyst

analyst = MirkwoodAnalyst(db_path="mirkwood.db", api_key="AIzaSy...")

result = analyst.query("How many BLE devices were observed near trunked radio activity?")

print(result["sql"])        # The generated SQL
print(result["success"])    # True / False
print(result["results"])    # List of row dicts
print(result["error"])      # Error message if success=False
```

---

## Testing Without an API Key

The test suite mocks `_call_gemini_rest` directly:

```python
def mock_call_gemini(system_prompt: str, user_prompt: str) -> str:
    if "coordinates" in user_prompt:
        return "SELECT * FROM emission_events WHERE latitude IS NOT NULL"
    return "CANNOT_ANSWER"

analyst._call_gemini_rest = mock_call_gemini
```

This validates the full pipeline (SQL generation → execution → result formatting) without requiring an active API key.
