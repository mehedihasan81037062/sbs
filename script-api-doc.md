# SBS v2 — Complete Script & Agent Integration Guide

This document is the complete integration reference for **sub-scripts, remote workers, and AI agents** connecting to the SBS v2 Hub.

It covers:
1. Authentication & Cross-App Access
2. Claiming & Completing Your Own Tasks (`worklog`)
3. Delegating Tasks to Other Scripts & Inter-Script Communication
4. Viewing `worklog` (HTTPS Snapshot & Simplex WebSocket)
5. Storing, Querying, Updating, and Deleting Data (`/api/data/{script_id}/*`)
6. Sending & Reading Live Logs (`terminal`)
7. Full Production-Ready Python Worker Example

> **Base URL:** `http://127.0.0.1:8080` (Local) or `https://<your-koyeb-domain>` (Production)  
> **CORS:** Permissive (`*`) — all origins, methods, and headers allowed.  
> **Connectivity:** Outbound-only over HTTPS/WSS (port `443`). Workers never need to open inbound ports or expose a public domain.

---

## 1. Authentication

Generate a **Worker Token** for a `script_id` from the Dashboard **Tokens** page (`POST /api/auth/reg`). Each registered worker receives a unique `full_script_id` (e.g., `pm3149-a7k2`) and a bearer token.

### How to Send the Token
1. **HTTP Header (Recommended — works on all endpoints including `GET`):**
   ```http
   Authorization: Bearer <worker_token>
   ```
2. **JSON Body Fallback (works on `POST`, `PATCH`, `DELETE`):**
   ```json
   { "token": "<worker_token>", ... }
   ```

### Permissions
* **Own `script_id` Only (Worker Tokens):**
  * Write/update/delete data (`POST /api/data/{script_id}/new`, `PATCH /api/data/{script_id}/{data_id}`, `DELETE /api/data/{script_id}/{data_id}`).
  * Claim and work on tasks (`POST /api/get-task`, `POST /api/get-next-task`, `POST /api/task-complete`, `POST /api/task-fail`).
* **Allowed Across Any `script_id`:**
  * Read & search/filter any script's database (`POST /api/data/{script_id}/find`).
  * Enqueue tasks for any script (`POST /api/task/new`, `POST /api/worklog`) and check task status (`GET|POST /api/task/{task_id}`, `GET /api/worklog`).
  * Push and read terminal logs (`POST /api/terminal/new`, `GET /api/terminal/all`).
  * Read script registry & live status (`GET /api/scripts`, `GET /api/scripts/{script_id}`, `GET /api/live`).
  * Connect to the simplex `/ws/worklog` WebSocket.
* **`demo` Token (`script_id == "demo"`):**
  * Built-in read-only/no-DB guest `script_id` — **cannot** write/update/delete `/api/data/*` or claim/work on tasks (`403 Forbidden`), but can read/search data, enqueue/view tasks, and use terminal logs.
* **Admin-Only (forbidden for worker tokens):** `DELETE /api/worklog`, `DELETE /api/terminal/clear`, `POST/PATCH/DELETE /api/scripts`, `POST /api/scripts/poke-all`, `/api/auth/*`, and `/ws/terminal`.

---

## 2. How a Script Gets & Completes Its Own Work

### Option A: Claim the Next Pending Task (Recommended)
Atomically claims the oldest `pending` task for your `script_id` in a single request.

* **Endpoint:** `POST /api/get-next-task`
* **Body:**
  ```json
  { "script_id": "pm3149" }
  ```
  *(You may send `{}` — if `script_id` is omitted, the server uses the `script_id` tied to your worker token.)*
* **Response when a task is claimed (`200 OK`):**
  ```json
  {
    "access": 1,
    "task": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "script_id": "pm3149",
      "status": "working",
      "worker": "pm3149-a7k2",
      "indata": { "url": "https://example.com" },
      "outdata": null,
      "error_msg": null,
      "retry_count": 0,
      "claimed_at": "2026-12-30T08:00:00.000Z",
      "completed_at": null,
      "created_at": "2026-12-30T07:59:50.000Z"
    }
  }
  ```
* **Response when no pending task is available (`200 OK`):**
  ```json
  { "access": 0 }
  ```

### Option B: Claim a Specific Task by `task_id`
If you discovered a `task_id` from `GET /api/worklog` or `/ws/worklog`:
* **Endpoint:** `POST /api/get-task`
* **Body:** `{ "task_id": "550e8400-e29b-41d4-a716-446655440000" }`
* **Response:** `{ "access": 1, "task": { ... } }` if claimed, or `{ "access": 0 }` if another worker already claimed it.

### Completing or Failing a Claimed Task
Only the worker (`full_script_id`) that claimed the task (or an Admin) can complete or fail it.

* **Mark Success — `POST /api/task-complete`:**
  ```json
  {
    "task_id": "550e8400-e29b-41d4-a716-446655440000",
    "outdata": { "email": "user@proton.me", "created": true }
  }
  ```
  Response: `{ "ok": true }`

* **Mark Failed — `POST /api/task-fail`:**
  ```json
  {
    "task_id": "550e8400-e29b-41d4-a716-446655440000",
    "error_msg": "Proxy timeout after 30s",
    "retryable": true
  }
  ```
  * If `retryable: true` and `retry_count < 3`, the task returns to `pending` so another worker can retry it.
  * Otherwise, `status` becomes `failed` and `error_msg` is saved.
  * **Lease Timeout:** If a worker crashes while `status = "working"`, the server automatically reclaims the task after `TASK_LEASE_SECS` (default 600s / 10 min).

---

## 3. Delegating Work & Inter-Script Communication (via `worklog`)

Scripts never call each other directly. **Script A** delegates work to **Script B** through `worklog` and reads Script B's output (`outdata`) once completed:

```text
[Script A] ──(1) POST /api/task/new (scriptid: "script_b", json-data: {...})──► [Worklog]
                                                                                   │
[Script B] ◄─(2) POST /api/get-next-task or /ws/worklog ───────────────────────────┘
    │
    └──(3) POST /api/task-complete (outdata: {...})───────────────────────────► [Worklog]
                                                                                   │
[Script A] ◄─(4) GET /api/task/{task_id} reads task.outdata ───────────────────────┘
```

### Step 1: Script A Enqueues a Task for Script B
* **Endpoint:** `POST /api/task/new` *(alias: `POST /api/worklog`)*
* **Body:**
  ```json
  {
    "scriptid": "mail_creator",
    "json-data": { "first_name": "Rahim", "last_name": "Uddin" }
  }
  ```
  *(Accepted field aliases: `script_id` / `scriptid` / `script-id`, and `indata` / `json-data` / `json_data`.)*
* **Response (`201 Created`):**
  ```json
  {
    "ok": true,
    "task_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "task": { "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d", "status": "pending", ... }
  }
  ```

### Step 2: Script A Checks Task Status & Reads Result
* **Endpoint:** `GET /api/task/{task_id}` *(or `POST /api/task/{task_id}` with `{"token": "..."}`)*
* **Response (`200 OK`):**
  ```json
  {
    "ok": true,
    "task_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "status": "success",
    "task": {
      "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
      "script_id": "mail_creator",
      "status": "success",
      "worker": "mail_creator-k9x2",
      "indata": { "first_name": "Rahim", "last_name": "Uddin" },
      "outdata": { "email": "rahim99@proton.me", "password": "..." },
      "error_msg": null
    }
  }
  ```
  * Poll until `status` is `"success"` (read `task.outdata`) or `"failed"` (read `task.error_msg`).

---

## 4. Viewing `worklog` (HTTPS & Simplex WebSocket)

### A. HTTPS Snapshot
* **Endpoint:** `GET /api/worklog?script_id=&limit=100` (`limit` clamped `1..=500` per status; table retains the latest **1000** tasks).
* **Response (`200 OK`):**
  ```json
  {
    "pending": [ ... ],
    "working": [ ... ],
    "success": [ ... ],
    "failed":  [ ... ]
  }
  ```

### B. Real-Time Simplex WebSocket (`/ws/worklog`)
* **URL:** `wss://<your-koyeb-domain>/ws/worklog?token=<worker_token>`
  * Optional query params: `&script_id=pm3149`, `&limit=100`
  * Also accepts `Authorization: Bearer <worker_token>` header.
  * Connecting with a worker token automatically registers the worker as **Running (`#conn_id`)** on the Dashboard **Live Scripts** page.
* **Initial Message (sent immediately on connect):**
  ```json
  {
    "type": "worklog_snapshot",
    "conn_id": 1,
    "pending": [],
    "working": [],
    "success": [],
    "failed": []
  }
  ```
* **Live Update Events:**
  ```json
  {
    "type": "worklog_update",
    "event": "created | claimed | completed | failed | reset",
    "task": { ...task object or null on reset... }
  }
  ```

---

## 5. Script Database API (`/api/data/{script_id}/*`)

Every script created in SBS v2 has its own Postgres table (`sd_<script_id>`).

### Auto-Generated System Columns
| Column | Type | Description |
|---|---|---|
| `id` | `VARCHAR(36)` PK | Auto-generated UUID |
| `sl` | `BIGINT` UNIQUE | Auto-incrementing serial number |
| `created_at` | `TIMESTAMPTZ` | Creation timestamp (ISO-8601 UTC) |
| `updated_at` | `TIMESTAMPTZ` | Last update timestamp (ISO-8601 UTC) |

### A. Insert a Row — `POST /api/data/{script_id}/new`
* **Body:** JSON object matching the script's `table_schema` (all `nullable: false` fields are required).
  ```json
  {
    "username": "rahim99",
    "country": "BD",
    "age": 24,
    "active": true,
    "meta": { "source": "auto" }
  }
  ```
* **Response (`201 Created`):**
  ```json
  {
    "ok": true,
    "id": "c7a1f2d0-...",
    "sl": 12,
    "record": {
      "id": "c7a1f2d0-...",
      "sl": 12,
      "created_at": "2026-12-30T08:00:00.000Z",
      "updated_at": "2026-12-30T08:00:00.000Z",
      "username": "rahim99",
      "country": "BD",
      "age": 24,
      "active": true,
      "meta": { "source": "auto" }
    }
  }
  ```

### B. Query / Filter Rows — `POST /api/data/{script_id}/find`
* **Body:**
  ```json
  {
    "filters": [
      { "field": "country",  "op": "eq",       "value": "BD" },
      { "field": "username", "op": "contains", "value": "rahim" },
      { "field": "age",      "op": "gte",      "value": 18 },
      { "field": "sl",       "op": "between",  "value": [1, 500] }
    ],
    "sort": { "field": "sl", "dir": "desc" },
    "limit": 50,
    "offset": 0
  }
  ```
* **Supported `op` operators:**
  * `eq` (`=`), `ne` (`<>`), `gt` (`>`), `gte` (`>=`), `lt` (`<`), `lte` (`<=`)
  * `contains` (case-insensitive `ILIKE '%value%'`)
  * `in` (non-empty array, e.g. `["BD", "US"]`)
  * `between` (2-element array, e.g. `[1, 100]`)
* **Notes:** `filters: []` returns all rows. `limit` defaults to `50` (max `500`). `count` in the response is the total matching rows.
* **Response (`200 OK`):**
  ```json
  { "ok": true, "count": 1, "rows": [ { ...record... } ] }
  ```

### C. Update a Row — `PATCH /api/data/{script_id}/{data_id}`
* Partial update — send only the schema fields you want to change.
  ```json
  { "age": 25, "active": false }
  ```
* **Response (`200 OK`):** `{ "ok": true, "record": { ... } }` (`404` if not found)

### D. Delete a Row — `DELETE /api/data/{script_id}/{data_id}`
* **Response (`200 OK`):** `{ "ok": true, "deleted": "<data_id>" }` (`404` if not found)

---

## 6. Terminal Logging API

* **Send Logs — `POST /api/terminal/new`:**
  * Single or multi-line (`\n`):
    ```json
    { "message": "Login started\nProfile saved", "level": "success" }
    ```
  * Or array of lines:
    ```json
    { "lines": ["Step 1 ok", "Step 2 warning"], "level": "warn" }
    ```
  * Allowed `level` values: `"info"` (default), `"success"`, `"warn"`, `"error"`.
  * Logs are immediately broadcast to the Dashboard Terminal and retained for **1 hour**.
* **Read Logs (last 1h) — `GET /api/terminal/all?script_id=&limit=500`**

---

## 7. Complete Python Worker Example (Copy-Paste Ready)

```python
import time
import requests

BASE = "http://127.0.0.1:8080"   # or https://<your-koyeb-domain>
TOKEN = "<worker_token>"
MY_SCRIPT = "pm3149"

s = requests.Session()
s.headers.update({"Authorization": f"Bearer {TOKEN}"})

def log(msg, level="info"):
    s.post(f"{BASE}/api/terminal/new", json={"message": msg, "level": level})

# 1. Claim and process a task for this script
claim = s.post(f"{BASE}/api/get-next-task", json={"script_id": MY_SCRIPT}).json()
if claim.get("access") == 1:
    task = claim["task"]
    log(f"Claimed task {task['id']}", "info")
    try:
        # Store data in this script's database table
        saved = s.post(f"{BASE}/api/data/{MY_SCRIPT}/new", json={
            "username": task["indata"].get("user", "guest")
        }).json()

        # Mark task complete and return output data
        s.post(f"{BASE}/api/task-complete", json={
            "task_id": task["id"],
            "outdata": {"saved_id": saved["id"]}
        })
        log(f"Completed task {task['id']}", "success")
    except Exception as e:
        s.post(f"{BASE}/api/task-fail", json={
            "task_id": task["id"],
            "error_msg": str(e),
            "retryable": True
        })
        log(f"Failed task {task['id']}: {e}", "error")

# 2. Delegate a task to another script and wait for its result
job = s.post(f"{BASE}/api/task/new", json={
    "scriptid": "other_script",
    "json-data": {"action": "verify", "id": 101}
}).json()
job_id = job["task_id"]

for _ in range(10):
    res = s.get(f"{BASE}/api/task/{job_id}").json()
    if res["status"] in ("success", "failed"):
        print("Other script result:", res["status"], res["task"]["outdata"])
        break
    time.sleep(2)
```
