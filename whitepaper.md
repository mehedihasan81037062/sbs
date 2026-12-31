# SBS v2 — Technical Whitepaper

**Version:** 2.0.0  
**Architecture:** Outbound-Only Hub-and-Spoke (Single Cloud Hub + Distributed Workers)  
**Stack:** Rust (Axum + Tokio + SQLx) · TiDB Cloud Starter (MySQL) · Plain HTML/CSS/JS (Cloudflare Pages)  
**Target Hosting:** Free Tier (Koyeb + TiDB Cloud Starter + Cloudflare Pages)

---

## 1. Executive Summary

SBS v2 is a lightweight, high-performance central control hub for managing distributed automation scripts, shared script databases, task queues (`worklog`), live logs (`terminal`), wake-up triggers, and worker authentication.

Compared to SBS v1 (dual Node.js + Python servers with flat JSON files), SBS v2 delivers:

- **~10–30 MB idle backend RAM** via a single compiled Rust binary (ideal for Koyeb's 512 MB / 0.1 vCPU free tier).
- **Zero open ports required on workers** — every sub-script connects outbound over HTTPS/WSS port `443`.
- **5 GiB free scalable SQL storage** with native row-level TTL cleanup and indexed JSON querying on TiDB Cloud Starter.
- **Zero-build static dashboard** served globally from Cloudflare Pages with zero load on the backend.
- **Unlimited worker scaling** via short unique node IDs (`<script_id>-<4-char>`).

---

## 2. System Architecture

```text
                        ┌────────────────────────────────────┐
                        │   Cloudflare Pages (Static UI)     │
                        │  index · worklog · terminal ·      │
                        │  live · tokens (plain HTML/CSS/JS) │
                        └────────────────┬───────────────────┘
                                         │ HTTPS REST (Admin Session)
                                         │ WSS /ws/dashboard?ticket=...
                                         ▼
              ┌──────────────────────────────────────────────────────┐
              │       Koyeb Free Tier: SBS v2 Hub (Rust/Axum)        │
              │  • 512 MB RAM / 0.1 vCPU / single HTTPS port (443)   │
              │  • In-memory: WS hub, presence map, broadcast bus,   │
              │    pending-task notify, wake cooldown map, log queue │
              │  • Background tasks:                                 │
              │    1. Log batch flusher (every 1.5s or 20 rows)      │
              │    2. be_ready_urls watcher (15s tick, 60s threshold │
              │       per script_id, GET, 300s cooldown)             │
              │    3. Stale worklog lease reclaimer (every 60s)      │
              └──────────────────────────┬───────────────────────────┘
                                         │ TLS MySQL (sqlx pool)
                                         │ max_connections=6, max_lifetime=240s
                                         │ Same region as Koyeb!
                                         ▼
              ┌──────────────────────────────────────────────────────┐
              │        TiDB Cloud Starter (MySQL-Compatible)         │
              │  • scripts  • auth  • worklog (TTL 1d)               │
              │  • terminal (TTL 1h) • sd_<script_id> (per script)   │
              └──────────────────────────────────────────────────────┘
                                         ▲
                                         │ Outbound ONLY (Port 443)
                                         │ WSS /ws/worker + HTTPS REST
                    ┌────────────────────┼────────────────────┐
                    ▼                    ▼                    ▼
           [Worker: abc12-k9x2] [Worker: abc12-m4p7] [Worker: d9f01-r3q8]
             (Home PC / Termux)    (Colab / VPS)       (Remote Cloud)
```

### Region & Free-Tier Alignment

| Layer | Provider | Free Spec | Required Setting |
|---|---|---|---|
| Frontend | Cloudflare Pages | Unlimited static bandwidth | Set `API_BASE` to Koyeb HTTPS URL |
| Backend | Koyeb Free | 512 MB RAM, 0.1 vCPU, 2 GB SSD, 1h sleep | Region: **Frankfurt** or **Washington, D.C.** |
| Database | TiDB Cloud Starter | 5 GiB row + 5 GiB columnar, 50M RUs/mo | **Exact same region** as Koyeb (`eu-central-1` or `us-east-1`) |

> **Why Koyeb + Rust works well:** Koyeb's free instance sleeps after 1 hour with zero traffic or active connections. Rust cold-starts in a fraction of a second and keeps memory consumption far below the 512 MB ceiling.

---

## 3. Authentication, Identity & Permissions

### 3.1 Script Identity vs Node Identity
- **`script_id`** (type): Identifies a script class/app (e.g., `pm3149`, `mail01`). All nodes of the same `script_id` share the same data table (`sd_<script_id>`) and pull tasks with matching `script_id`.
- **`full_script_id`** (node instance): Identifies one running worker registration:
  ```text
  full_script_id = <script_id>-<4-char-base36>
  Example: pm3149-a7k2
  ```
  - **Unlimited slots:** Generated using cryptographically random 4-char lowercase base36 (`[a-z0-9]{4}`, 1.67M combinations per `script_id`), retried automatically on primary-key collision.
  - Restarts never exhaust a `00–99` range.

### 3.2 Two Privilege Tiers

| Tier | Credential | Capabilities |
|---|---|---|
| **Admin** | `ADMIN_API_KEY` (server env var) → exchanged for short-lived dashboard session token (`POST /api/auth/admin/login`) | Full access, **exclusively** allowed to: reset worklog, clear terminal, create/edit/delete scripts, trigger `poke-all`, list/revoke/delete worker tokens, register new worker tokens (`POST /api/auth/reg`) |
| **Worker** | Issued random 32-byte base64url token (stored **SHA-256 hashed** in `auth`) | Access `worklog` read/enqueue/claim/complete/fail, post/read `terminal`, read `scripts` list/schema, **full cross-app CRUD on `/api/data/*`**, connect to `/ws/worker` |

### 3.3 Dual Worker Token Transport
For maximum compatibility with lightweight scripts, **all worker endpoints accept the token via either method** (header takes priority):
1. **Header (recommended):** `Authorization: Bearer <token>`
2. **JSON body fallback (for POST/PATCH/DELETE):** `{ "token": "<token>", ... }`

> For `GET` endpoints (e.g., `GET /api/worklog`, `GET /api/terminal/all`), always use `Authorization: Bearer <token>`.

### 3.4 Token Lifecycle & Revocation
- Admin can open the **Tokens** page in the dashboard to view every issued `full_script_id`, its `script_id`, `created_at`, `last_seen_at`, and click **Revoke / Delete**.
- Revoking a token sets/deletes the row in `auth`, evicts it from the backend's in-memory auth cache, and **immediately closes** any active `/ws/worker` socket belonging to that `full_script_id`.
- Raw `ADMIN_API_KEY` is never hardcoded in frontend assets or persisted permanently in `localStorage`.

### 3.5 WebSocket Authentication
Because browsers cannot attach custom `Authorization` headers to `new WebSocket()`:
- **Dashboard (`/ws/dashboard`):**
  1. Browser calls `POST /api/ws/ticket` using its Admin session.
  2. Server returns a random one-time ticket valid for **30 seconds** (stored in memory, consumed on connect).
  3. Browser opens `wss://<api>/ws/dashboard?ticket=<ticket>`.
- **Worker (`/ws/worker`):**
  - Supports either `Authorization: Bearer <token>` on the HTTP upgrade request (standard for Python/Rust/Node WS clients) **or** sending `{ "type": "auth", "token": "<token>" }` as the very first JSON frame within 5 seconds of connecting.

---

## 4. Database Schema (TiDB Cloud Starter)

### `migrations/001_init.sql`

```sql
-- 1. Script registry
CREATE TABLE IF NOT EXISTS scripts (
    script_id      VARCHAR(32)   PRIMARY KEY,
    script_name    VARCHAR(120)  NOT NULL,
    page_url       VARCHAR(512)  NULL,
    icon_url       VARCHAR(512)  NULL,
    wake_up_urls   JSON          NOT NULL,
    be_ready_urls  JSON          NOT NULL,
    table_schema   JSON          NOT NULL,
    is_active      TINYINT(1)    NOT NULL DEFAULT 1,
    created_at     TIMESTAMP(3)  NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    updated_at     TIMESTAMP(3)  NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3)
);

-- 2. Worker node registrations & hashed tokens
CREATE TABLE IF NOT EXISTS auth (
    full_script_id VARCHAR(40)   PRIMARY KEY,
    script_id      VARCHAR(32)   NOT NULL,
    token_hash     CHAR(64)      NOT NULL UNIQUE,
    label          VARCHAR(80)   NULL,
    last_seen_at   TIMESTAMP(3)  NULL,
    created_at     TIMESTAMP(3)  NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    INDEX idx_auth_script (script_id)
);

-- 3. Worklog task queue & 24h history (TiDB native TTL, 15m cleanup interval)
CREATE TABLE IF NOT EXISTS worklog (
    id           VARCHAR(36)  PRIMARY KEY,
    script_id    VARCHAR(32)  NOT NULL,
    status       ENUM('pending','working','success','failed','cancelled') NOT NULL DEFAULT 'pending',
    worker       VARCHAR(40)  NULL,
    indata       JSON         NULL,
    outdata      JSON         NULL,
    error_msg    TEXT         NULL,
    retry_count  TINYINT UNSIGNED NOT NULL DEFAULT 0,
    claimed_at   TIMESTAMP(3) NULL,
    completed_at TIMESTAMP(3) NULL,
    created_at   TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    INDEX idx_wl_status_script_time (status, script_id, created_at),
    INDEX idx_wl_created_at (created_at)
) TTL = `created_at` + INTERVAL 1 DAY;

-- 4. Terminal live logs (1h history, TiDB native TTL)
CREATE TABLE IF NOT EXISTS terminal (
    id          BIGINT       PRIMARY KEY AUTO_RANDOM,
    script_id   VARCHAR(32)  NOT NULL,
    worker      VARCHAR(40)  NULL,
    level       ENUM('info','warn','error','success') NOT NULL DEFAULT 'info',
    message     VARCHAR(2048) NOT NULL,
    created_at  TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    INDEX idx_term_script_time (script_id, created_at),
    INDEX idx_term_created_at (created_at)
) TTL = `created_at` + INTERVAL 1 HOUR;
```

> **Note on TiDB TTL:** TiDB Cloud Starter supports native row-level `TTL` with a fixed `15m` background job interval. Because rows may persist up to 15 minutes past expiry before deletion, `GET /api/terminal/all` always adds `WHERE created_at >= NOW() - INTERVAL 1 HOUR` and `GET /api/worklog` adds `WHERE created_at >= NOW() - INTERVAL 1 DAY`.

### Dynamic Per-Script Tables: `sd_<script_id>`

When Admin creates a script via `POST /api/scripts`, the server builds a validated `CREATE TABLE`:

```sql
CREATE TABLE IF NOT EXISTS sd_<script_id> (
    id         VARCHAR(36)  PRIMARY KEY,
    sl         BIGINT       AUTO_INCREMENT UNIQUE,
    created_at TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    updated_at TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3),
    -- Validated user columns from table_schema:
    -- e.g. `username` VARCHAR(255) NOT NULL,
    --      `apps` JSON NULL,
    INDEX idx_sd_<script_id>_created (created_at)
    -- Plus optional INDEX idx_sd_<script_id>_<col> (<col>) when indexed=true
);
```

- **TiDB `AUTO_INCREMENT` note:** `sl` is guaranteed unique and monotonically increasing in general, but distributed TiDB allocates ID ranges in batches, so numeric gaps after restarts are normal.
- **Schema is immutable after creation:** Editing a script updates only metadata (`script_name`, `page_url`, `icon_url`, `wake_up_urls`, `be_ready_urls`, `is_active`). There is no schema editor in the Edit modal, preventing table/schema drift.

#### `table_schema` JSON Specification

```json
[
  { "name": "first_name", "type": "string",   "nullable": false, "indexed": false },
  { "name": "last_name",  "type": "string",   "nullable": false, "indexed": false },
  { "name": "username",   "type": "string",   "nullable": false, "indexed": true  },
  { "name": "country",    "type": "string",   "nullable": true,  "indexed": true  },
  { "name": "age",        "type": "int",      "nullable": true,  "indexed": false },
  { "name": "meta",       "type": "json",     "nullable": true,  "indexed": false }
]
```

**Allowlisted Types:**

| JSON `type` | TiDB SQL Type |
|---|---|
| `string` | `VARCHAR(255)` |
| `text` | `TEXT` |
| `int` | `INT` |
| `bigint` | `BIGINT` |
| `float` | `DOUBLE` |
| `bool` | `TINYINT(1)` |
| `datetime` | `DATETIME(3)` |
| `json` | `JSON` |

**Identifier Rules:** Column names and `script_id` must match `^[a-z][a-z0-9_]{0,31}$` and cannot collide with system columns (`id`, `sl`, `created_at`, `updated_at`).

---

## 5. REST API Specification

Base URL: `https://<your-koyeb-domain>`  
All timestamps are ISO-8601 UTC (`2026-12-28T16:17:49.123Z`).

### 5.1 Health & Presence
- **`GET /api/health`** (Public)  
  Returns `{ "ok": true, "ws_workers": 3, "ws_dashboards": 1 }`.
- **`GET /api/live`** (Admin / Worker)  
  Returns live node state without needing any extra DB table:
  ```json
  {
    "online_ws": [
      { "full_script_id": "pm3149-a7k2", "script_id": "pm3149", "connected_at": "..." }
    ],
    "recent_1h_worklog": [
      { "full_script_id": "pm3149-k9x2", "script_id": "pm3149", "last_task_at": "..." }
    ]
  }
  ```

### 5.2 Authentication & Tokens
- **`POST /api/auth/admin/login`** (Public)  
  Body: `{ "admin_api_key": "..." }`  
  Response `200`: `{ "ok": true, "admin_token": "...", "expires_in": 86400 }`
- **`POST /api/auth/reg`** (Admin key in body or Admin session)  
  Body: `{ "admin_api_key": "...", "script_id": "pm3149", "label": "home-pc" }`  
  Response `201`: `{ "ok": true, "script_id": "pm3149", "full_script_id": "pm3149-a7k2", "token": "<raw-token-shown-once>" }`
- **`GET /api/auth/tokens`** (Admin only)  
  Lists all registered worker nodes (never returns raw token or hash).
- **`DELETE /api/auth/tokens/{full_script_id}`** (Admin only)  
  Deletes token, clears auth cache, disconnects active WS socket if online.
- **`POST /api/ws/ticket`** (Admin only)  
  Response `200`: `{ "ticket": "<one-time-30s-ticket>" }`

### 5.3 Worklog (Task Queue)
- **`GET /api/worklog?script_id=&status=&limit=100`** (Admin / Worker)  
  Returns grouped tasks from last 24 hours:
  ```json
  {
    "pending":  [{ "id": "...", "script_id": "pm3149", "status": "pending", "indata": {}, "created_at": "..." }],
    "working":  [{ "id": "...", "script_id": "pm3149", "status": "working", "worker": "pm3149-a7k2", "indata": {}, "claimed_at": "...", "created_at": "..." }],
    "success":  [{ "id": "...", "script_id": "pm3149", "status": "success", "worker": "pm3149-a7k2", "indata": {}, "outdata": {}, "completed_at": "...", "created_at": "..." }],
    "failed":   [{ "id": "...", "script_id": "pm3149", "status": "failed",  "worker": "pm3149-a7k2", "indata": {}, "error_msg": "...", "created_at": "..." }]
  }
  ```
- **`POST /api/worklog`** (Admin / Worker)  
  Creates/enqueues a new task.  
  Body: `{ "script_id": "pm3149", "indata": { ... } }`  
  Response `201`: `{ "ok": true, "task": { ... } }`  
  Side effect: notifies idle WS workers of matching `script_id` and broadcasts update to dashboard WS.
- **`POST /api/get-task`** (Worker / Admin)  
  Body: `{ "task_id": "...", "token": "(optional if Bearer header used)" }`  
  Executes **atomic conditional update**:
  ```sql
  UPDATE worklog
  SET status = 'working', worker = ?, claimed_at = NOW(3)
  WHERE id = ? AND status = 'pending';
  ```
  - If `rows_affected == 1`: returns `200` `{ "access": 1, "task": { ... } }`.
  - If `rows_affected == 0`: returns `200` `{ "access": 0 }` (already claimed, missing, or completed).
- **`POST /api/get-next-task`** (Worker)  
  Body: `{ "script_id": "(optional; defaults to caller's script_id)" }`  
  Atomically claims the oldest `pending` task for that `script_id` in one round trip (uses retry loop up to 3 attempts on contention). Returns `{ "access": 1, "task": {...} }` or `{ "access": 0 }`.
- **`POST /api/task-complete`** (Claiming Worker / Admin)  
  Body: `{ "task_id": "...", "outdata": { ... } }`  
  Updates `status = 'success'`, `outdata`, `completed_at`. Broadcasts update to dashboard WS and logs summary to terminal.
- **`POST /api/task-fail`** (Claiming Worker / Admin)  
  Body: `{ "task_id": "...", "error_msg": "...", "retryable": false }`  
  If `retryable == true` and `retry_count < 3`, resets `status = 'pending'`, `worker = NULL`, `claimed_at = NULL`, `retry_count += 1`. Otherwise sets `status = 'failed'`, `error_msg`, `completed_at`.
- **`DELETE /api/worklog`** (**Admin only**)  
  Deletes all rows from `worklog`, clears pending watcher state, broadcasts reset event to dashboards.

#### Stale Lease Reclaimer
Every 60 seconds, a background task checks for `status = 'working' AND claimed_at < NOW(3) - INTERVAL 10 MINUTE` (configurable via `TASK_LEASE_SECS`). Such tasks are moved back to `pending` (if `retry_count < 3`) or `failed` (`error_msg = 'worker lease expired'`).

### 5.4 Terminal (Live Logs)
- **`GET /api/terminal/all?script_id=&limit=500`** (Admin / Worker)  
  Returns last 1 hour of logs (JSON array ordered oldest → newest):
  ```json
  [
    { "id": 123, "script_id": "pm3149", "worker": "pm3149-a7k2", "level": "info", "message": "Started job", "timestamp": "..." }
  ]
  ```
- **`POST /api/terminal/new`** (Admin / Worker)  
  Accepts single or multi-line input:
  ```json
  { "message": "line 1\nline 2", "level": "info" }
  ```
  or
  ```json
  { "lines": ["line 1", "line 2"], "level": "success" }
  ```
  Optional `script_id` override (defaults to caller's `script_id`).  
  - Splits newlines, caps each line to `2048` chars.
  - **Immediately** broadcasts over WS to dashboards.
  - Appends to **in-memory buffer**, flushed to TiDB in batch every **1.5s** or **20 rows** (whichever comes first).
- **`DELETE /api/terminal/clear?script_id=`** (**Admin only**)  
  Clears all terminal logs, or only logs for the specified `script_id`. Broadcasts clear event to dashboards.

### 5.5 Scripts Registry & Wakeup Triggers
- **`GET /api/scripts`** (Admin / Worker) — Returns all scripts (active first).
- **`GET /api/scripts/{script_id}`** (Admin / Worker) — Returns single script metadata + `table_schema`.
- **`POST /api/scripts`** (**Admin only**)  
  Creates row in `scripts` AND runs validated `CREATE TABLE sd_<script_id>`.  
  Body: `{ "script_name": "...", "script_id": "pm3149", "page_url": "...", "icon_url": null, "wake_up_urls": ["..."], "be_ready_urls": ["..."], "table_schema": [...] }`
- **`PATCH /api/scripts/{script_id}`** (**Admin only**)  
  Updates **metadata only** (`script_name`, `page_url`, `icon_url`, `wake_up_urls`, `be_ready_urls`, `is_active`). `table_schema` is ignored/immutable.
- **`DELETE /api/scripts/{script_id}?drop_table=false`** (**Admin only**)  
  Soft-disables script (`is_active = 0`). Passing `drop_table=true` permanently deletes the row and runs `DROP TABLE IF EXISTS sd_<script_id>`.
- **`POST /api/scripts/poke-all`** (**Admin only**)  
  Rate-limited (15s cooldown). Sends HTTP `GET` (5s timeout, max 8 concurrent) to every `wake_up_urls` entry across all active scripts. Returns per-URL HTTP status summary and logs results to terminal.

### 5.6 Dynamic Script Data CRUD (`/api/data/{script_id}/...`)

Namespaced under `/api/data/` to eliminate route collisions. Any valid worker token can access all script tables.

- **`POST /api/data/{script_id}/new`**  
  Body: `{ ...schema fields... }`  
  Auto-generates `id` (UUID), `sl` (`AUTO_INCREMENT`), `created_at`, `updated_at`. Logs concise creation line to terminal.  
  Response `201`: `{ "ok": true, "id": "...", "sl": 42, "record": { ... } }`
- **`POST /api/data/{script_id}/find`**  
  Body:
  ```json
  {
    "filters": [
      { "field": "country", "op": "eq", "value": "PS" },
      { "field": "sl", "op": "gte", "value": 10 },
      { "field": "username", "op": "contains", "value": "ali" }
    ],
    "sort": { "field": "sl", "dir": "desc" },
    "limit": 50,
    "offset": 0
  }
  ```
  - Allowlisted `op`: `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `contains`, `in`, `between`.
  - Default `limit = 50`, hard cap `limit = 500`.
  - Does **not** write routine terminal log entries (preserves TiDB RUs).
  - Returns `{ "ok": true, "count": 20, "rows": [...] }`.
- **`PATCH /api/data/{script_id}/{data_id}`**  
  Partial update — updates **only** the valid schema columns present in the JSON body. Logs mutation to terminal.  
  Response `200`: `{ "ok": true, "record": { ... } }` (`404` if missing).
- **`DELETE /api/data/{script_id}/{data_id}`**  
  Deletes row by `id`. Logs mutation to terminal.  
  Response `200`: `{ "ok": true, "deleted": "<data_id>" }` (`404` if missing).

---

## 6. `be_ready_urls` Watcher Rules (Per-Script, 60s / 300s Cooldown)

1. Runs in a lightweight Rust background task every **15 seconds** (only when Koyeb is awake; zero extra cost when tasks are empty if tracked via SQL aggregate or in-memory dirty flag).
2. Queries pending tasks **grouped by `script_id`**:
   ```sql
   SELECT script_id, COUNT(*) AS pending_count, MIN(created_at) AS oldest_at
   FROM worklog
   WHERE status = 'pending'
   GROUP BY script_id;
   ```
3. For each `script_id`:
   - If `NOW() - oldest_at < 60s` → do nothing.
   - If `be_ready_urls` is empty → do nothing.
   - If `last_fired_at[script_id]` is within the last **`300s` (5 minutes)** → skip (cooldown active).
   - Otherwise, **regardless of whether 1 or 100 tasks are pending**, fire **one** HTTP `GET` per URL in `be_ready_urls` (5s timeout, bounded concurrency), record `last_fired_at[script_id] = NOW()`, and log status summary to terminal.
4. Once a `script_id` has `0` pending tasks, clear its watcher state until new pending tasks arrive.

> **Koyeb Sleep Note:** When Koyeb is asleep (after 1h idle), the watcher does not run. The moment a new task arrives via HTTP `POST /api/worklog`, Koyeb wakes up automatically and resumes the 60s watcher timer.

---

## 7. WebSocket Protocol

### Worker Socket: `wss://<api>/ws/worker`
- Heartbeat: server sends `Ping` every `30s`; closes dead socket if no `Pong` in `15s`.
- Workers should reconnect with exponential backoff (`1s → 2s → 4s → ... → max 30s`).
- **Server → Worker messages:**
  - `{ "type": "welcome", "full_script_id": "pm3149-a7k2", "script_id": "pm3149" }`
  - `{ "type": "task_available", "task_id": "...", "script_id": "pm3149" }`
  - `{ "type": "ping" }`
- **Worker → Server messages:**
  - `{ "type": "auth", "token": "..." }` (only if not sent in HTTP upgrade header)
  - `{ "type": "log", "message": "...", "level": "info" }` (buffered & broadcast identically to `POST /api/terminal/new`)
  - `{ "type": "pong" }`

### Dashboard Socket: `wss://<api>/ws/dashboard?ticket=<ticket>`
- **Server → Dashboard messages:**
  - `{ "type": "terminal", "entry": { ... } }`
  - `{ "type": "terminal_clear", "script_id": null | "pm3149" }`
  - `{ "type": "worklog_update", "event": "created|claimed|completed|failed|reset", "task": { ... } }`
  - `{ "type": "presence", "online_ws": [...] }`

---

## 8. Frontend Design (Cloudflare Pages — Plain HTML/CSS/JS)

Zero bundler, zero build step — instant deployment and sub-second page loads.

### Navbar (shared across pages)
`Search` · `Dashboard` · `Worklog` *(new tab)* · `Terminal` *(new tab)* · `Live Scripts` · `Tokens` · `+` *(Add Script modal)* · `Poke All`

### Pages
1. **`index.html` (Dashboard)**
   - Search bar filters app cards live.
   - Each card shows `page_url` favicon (`<img src="https://<origin>/favicon.ico" onerror="...">`); if missing or fails to load, falls back cleanly to a colored circle/square with the **first uppercase letter of `script_name`**.
   - Clicking a card opens `page_url` in a new tab.
   - Small `...` menu on each card: `Edit` (metadata only — no schema editing), `Copy Script ID`, `View Schema` (read-only), `Disable / Delete`.
   - **`+` Add Script Modal:** `script_name`, `script_id` (auto-gen button), `page_url`, `icon_url` (optional), `wake_up_urls` (one per line), `be_ready_urls` (one per line), `table_schema` (JSON editor with client-side syntax validation).
   - **`Poke All` Button:** Admin trigger with visual cooldown timer (15s) and toast summary.
2. **`worklog.html` (Worklog)**
   - Separate tab showing `Pending`, `Working`, `Success`, `Failed` with counts, live WS updates, filter by `script_id`, manual `+ New Task` modal, and Admin `Reset Worklog` button.
3. **`terminal.html` (Terminal)**
   - Live WS log viewer with dynamic app tabs built from the **union** of `last 1h worklog script_id`s + `script_id`s currently present in terminal logs (zero extra DB table).
   - Per-tab or global Admin `Clear` button, auto-scroll toggle, level coloring.
4. **`live.html` (Live Scripts)**
   - Shows all `full_script_id` nodes from `GET /api/live` + live WS presence updates:
     - Green dot: **Online (WS Connected)**
     - Amber dot: **Active (<1h in Worklog)**
5. **`tokens.html` (Tokens Management — Admin Only)**
   - Lists all worker tokens (`full_script_id`, `script_id`, `label`, `last_seen_at`, `created_at`).
   - Quick **Generate Token** form (`script_id` + optional `label`) → displays raw token **once** with Copy button.
   - **Revoke / Delete** button per row (immediately invalidates token & drops WS socket).

---

## 9. TiDB & Koyeb Performance Checklist

1. **Same-region deployment:** Koyeb and TiDB Cloud Starter in the exact same region (reduces query RTT from ~150ms to ~2–15ms).
2. **Pool sizing:** `max_connections = 6`, `min_connections = 1`, `acquire_timeout = 10s`, `max_lifetime = 240s` (under TiDB public endpoint's 340s AWS idle drop).
3. **Native TTL:** `worklog` (1 day) and `terminal` (1 hour) auto-purged by TiDB (15m interval).
4. **Buffered terminal writes:** Flush in batches (`1.5s` or `20` rows) to prevent RU spikes during log bursts.
5. **No read-logging spam:** Routine `/api/data/{script_id}/find` queries do not insert terminal rows.
6. **In-memory hot path:** WS presence, dashboard broadcasts, wake cooldowns, and pending-task notifications run entirely in RAM (0 DB queries when idle).
7. **Bounded queries:** Every list/find endpoint enforces `limit` caps (`max 500`) and uses indexed columns (`created_at`, `(status, script_id, created_at)`).
8. **HTTP keep-alive on workers:** Python/Node/Rust workers should reuse sessions (`requests.Session()`, `httpx.Client()`, `reqwest::Client`) to avoid repeated TLS handshakes.
9. **Lightweight DB client:** `sqlx` with `rustls` (no OpenSSL system bloat, small Docker image for fast Koyeb deploys/cold starts).
10. **Clean frontend:** Zero external framework runtime, HTTP caching on Cloudflare Pages, single WS connection per open dashboard tab (closed on `beforeunload`).

---

## 10. Environment Variables

### Backend (Koyeb)
| Variable | Required | Default | Description |
|---|---|---|---|
| `DATABASE_URL` | Yes | — | TiDB Cloud Starter MySQL TLS connection string |
| `ADMIN_API_KEY` | Yes | — | Master admin secret for dashboard login & `/api/auth/reg` |
| `PORT` | No | `8080` | HTTP bind port (`0.0.0.0`) |
| `CORS_ORIGINS` | Yes | — | Comma-separated allowed origins (e.g. `https://sbs.pages.dev`) |
| `BE_READY_AFTER_SECS` | No | `60` | Pending duration before firing `be_ready_urls` |
| `BE_READY_COOLDOWN_SECS` | No | `300` | Per-`script_id` cooldown between `be_ready_urls` hits |
| `POKE_COOLDOWN_SECS` | No | `15` | Global cooldown for `POST /api/scripts/poke-all` |
| `TASK_LEASE_SECS` | No | `600` | Stale `working` task reclaim threshold (10 min) |
| `LOG_FLUSH_MS` | No | `1500` | Terminal batch write flush interval |
| `LOG_FLUSH_BATCH` | No | `20` | Terminal batch write row threshold |

### Frontend (Cloudflare Pages)
- `frontend/js/config.js`: `window.SBS_API_BASE = "https://<your-koyeb-domain>";`

---

## 11. Suggested Implementation Order

1. **Core Backend Setup:** `Cargo.toml`, `Dockerfile`, `config.rs`, `db.rs` (TiDB TLS pool), `migrations/001_init.sql`.
2. **Auth & Tokens:** `auth.rs`, `/api/auth/admin/login`, `/api/auth/reg`, `/api/auth/tokens`, token revoke, `/api/ws/ticket`.
3. **Scripts Registry & Dynamic Data:** `schema.rs`, `/api/scripts/*`, `/api/data/{script_id}/*`.
4. **Worklog & Terminal:** `/api/worklog`, `/api/get-task`, `/api/get-next-task`, `/api/task-complete`, `/api/task-fail`, `logger.rs`, `/api/terminal/*`.
5. **WebSocket Hub & Watcher:** `ws.rs` (`/ws/worker`, `/ws/dashboard`, `/api/live`), `watcher.rs` (60s/300s `be_ready_urls` + stale lease reclaim + `poke-all`).
6. **Frontend (Cloudflare Pages):** `api.js`, `index.html`, `worklog.html`, `terminal.html`, `live.html`, `tokens.html`.
7. **Deploy & Verify:** Provision TiDB + Koyeb (same region) → run migrations → deploy Cloudflare Pages → connect sample Python/Node worker via WSS + Bearer.
