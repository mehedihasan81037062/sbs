# SBS v2 — Backend Architecture & API Documentation

> [!IMPORTANT]
> **MANDATORY MAINTENANCE RULE (আপডেট করার নিয়ম):**  
> যেকোনো ডেভেলপার বা AI Agent যখনই `sbs-v2/backend/`-এ কোনো পরিবর্তন করবে — যেমন নতুন API route, প্যারামিটার/রেসপন্স পরিবর্তন, DB কলাম/ইনডেক্স/মাইগ্রেশন, WebSocket ইভেন্ট, Auth নিয়ম, CORS, Background Task বা Environment Variable — **তখন একই সাথে এই `api-docomention.md` ফাইলটিও অবশ্যই আপডেট করতে হবে** এবং নিচের Changelog-এ নতুন এন্ট্রি যোগ করতে হবে।

---

## 1. Backend Architecture Overview

**Stack:** Rust (`axum 0.8` + `ws`, `tokio`, `sqlx 0.8` Postgres + `rustls`, `tower-http 0.6` permissive CORS, `reqwest 0.12` + `rustls`, `sha2`, `hmac`, `uuid`, `chrono`).  
**Database:** **TiDB Cloud Serverless — Postgres Gateway** (`postgresql://...:5432/<DB>`, TLS via `rustls`).  
**Hosting Target:** Koyeb Free Tier (single binary, `0.0.0.0:PORT`, default `8080`).  
**CORS Policy:** `tower_http::cors::CorsLayer::permissive()` — allows all origins (`*.pages.dev`, preview URLs, custom domains, `localhost:*`), all methods (including `OPTIONS`), and all headers (`Authorization`, `Content-Type`). No cookies (`allow_credentials` is disabled).

```text
   Frontend (React / Cloudflare Pages)        Remote Workers (Python / Node / etc.)
      │  HTTPS REST (Admin Bearer)               │  HTTPS REST (Worker Bearer / body.token)
      │  WSS /ws/worklog?ticket=...              │  WSS /ws/worklog (Bearer / ?token=...)
      │  WSS /ws/terminal?ticket=...             │  (NO inbound ports needed on workers)
      ▼                                          ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     SBS v2 Hub — Rust / Axum (src/main.rs)                   │
│                                                                              │
│  Shared State (Arc<Ctx>):                                                    │
│  ├── pool: PgPool (max=6, min=1, acquire=10s, max_lifetime=240s)             │
│  ├── hub: ws::Hub (simplex broadcast: worklog, terminal, revoked)            │
│  │        + live_worklog: Mutex<HashMap<conn_id, LiveNode>>                  │
│  ├── logger: Logger (RAM-only VecDeque<TerminalEntry>, cap 2000 / 1h)        │
│  ├── worklog_cache: RwLock<WorklogCache> (RAM mirror of latest 1000 tasks)   │
│  ├── task_notify: Arc<Notify> (long-poll wakeup on task enqueue/requeue)     │
│  ├── tickets: in-memory HashMap<ticket, Instant> (30s one-time TTL)          │
│  ├── auth_cache: in-memory HashMap<token_hash, AuthInfo> (60s touch throttle)│
│  ├── poke_cd: global poke-all cooldown timestamp (default 15s)               │
│  ├── ready_map: per-script be_ready cooldown map (default 300s)              │
│  ├── has_pending: AtomicBool (skips idle watcher DB queries)                 │
│  ├── worklog_inserts: AtomicUsize (trims worklog every 50 inserts)           │
│  └── http: shared reqwest::Client (pool_max_idle_per_host=4)                 │
│                                                                              │
│  Background Tokio Tasks:                                                     │
│  ├── run_ready_watcher   (15s tick when pending; 5m safety check when idle)  │
│  ├── run_lease_reclaimer (60s tick; reclaims expired 'working' tasks)        │
│  ├── run_ttl_sweeper     (1h tick; trims worklog to 1000 & terminal to 1h)   │
│  └── Logger flusher      (1500ms interval or 20 buffered rows)               │
└───────────────────────────────────────┬──────────────────────────────────────┘
                                        │ TLS Postgres (native typed binds)
                                        ▼
                      TiDB Cloud Serverless (Postgres Gateway)
              scripts · auth · worklog · terminal · sd_<script_id>
```

### Source File Map (`sbs-v2/backend/`)

| File | Responsibility |
|---|---|
| `src/main.rs` | Bootstrap, `Ctx` state, background task spawning, router mount (`/api/*`, `/ws/*`), `CorsLayer::permissive()` |
| `src/config.rs` | Loads env vars with defaults (`Config::from_env()`) |
| `src/db.rs` | Bounded `PgPool`, automatic legacy `id` column upgrade (`upgrade_legacy_id`), idempotent `001_init.sql` execution |
| `src/auth.rs` | **Stateless HMAC-SHA256 admin tokens** (no in-memory session map; signed with `ADMIN_API_KEY`; 24h exp; survives restarts), worker token cache (60s `last_seen_at` DB throttle), one-time WS tickets (30s) |
| `src/ws.rs` | **Simplex** WebSocket hub — ONLY `/ws/worklog` and `/ws/terminal`; tracks active worker connections by unique `conn_id` |
| `src/logger.rs` | **RAM-only** `VecDeque<TerminalEntry>`; cap 2000 entries + 1h TTL; instant `/ws/terminal` broadcast; **zero DB reads/writes** |
| `src/worklog_cache.rs` | `WorklogCache` struct — RAM mirror of latest 1000 worklog tasks; `upsert`, `find_by_id`, `find_by_idempotency_key`, `snapshot` |
| `src/schema.rs` | Identifier regex (`^[a-z][a-z0-9_]{0,31}$`), allowlisted SQL types, `typed_bind()` (native Postgres binds), dynamic DDL builder |
| `src/watcher.rs` | `run_ready_watcher`, `run_lease_reclaimer`, `run_ttl_sweeper` |
| `src/routes/mod.rs` | `Sql` typed Postgres query builder (`B` enum + `$n::jsonb`), auth gate helpers, ISO timestamp normalizer, `/api/health`, `/api/live` |
| `src/routes/auth.rs` | `/api/auth/admin/login`, `/api/auth/reg`, `/api/auth/tokens`, `/api/auth/tokens/{full_script_id}`, `/api/ws/ticket` |
| `src/routes/worklog.rs` | `/api/worklog`, `/api/task/new`, `/api/task/{task_id}`, `/api/get-task`, `/api/get-next-task`, `/api/task-complete`, `/api/task-fail`, `trim_worklog()` |
| `src/routes/terminal.rs` | `/api/terminal/all`, `/api/terminal/new`, `/api/terminal/clear` |
| `src/routes/scripts.rs` | `/api/scripts`, `/api/scripts/{script_id}`, `/api/scripts/poke-all` |
| `src/routes/data.rs` | `/api/data/{script_id}/new`, `/api/data/{script_id}/find`, `/api/data/{script_id}/{data_id}` |
| `migrations/001_init.sql` | Core Postgres DDL (`id` PK everywhere, indexes on non-JSON/non-TEXT columns) |

---

## 2. Database Schema (Postgres Dialect)

**Conventions:**
- **Every table uses `id` as its `PRIMARY KEY`.**
- **Every non-`JSONB`, non-unbounded-`TEXT` column is indexed** for fast filtering (unbounded `TEXT` like `error_msg` is excluded to avoid B-tree key size limits).
- All typed values use **native Postgres binds** via `B` enum (`S`, `I`, `I32`, `I64Opt`, `F64`, `Bool`, `BoolOpt`, `Ts`, `Json` with explicit `$n::jsonb`).
- On startup, `db.rs` checks `information_schema` and upgrades legacy `scripts`/`auth` tables missing `id` (drops if empty, or adds `id` + backfills UUIDs + `UNIQUE INDEX` if non-empty).

### 2.1 `scripts`
| Column | Type | Constraints / Index |
|---|---|---|
| `id` | `VARCHAR(36)` | `PRIMARY KEY` (UUID) |
| `script_id` | `VARCHAR(32)` | `NOT NULL UNIQUE` (`^[a-z][a-z0-9_]{0,31}$`) |
| `script_name` | `VARCHAR(120)` | `NOT NULL`, indexed |
| `page_url` | `VARCHAR(512)` | `NULL`, indexed |
| `icon_url` | `VARCHAR(512)` | `NULL`, indexed |
| `wake_up_urls` | `JSONB` | `NOT NULL` (array of strings) |
| `be_ready_urls` | `JSONB` | `NOT NULL` (array of strings) |
| `table_schema` | `JSONB` | `NOT NULL` (immutable after creation) |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE`, indexed |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()`, indexed |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()`, indexed |

### 2.2 `auth`
| Column | Type | Constraints / Index |
|---|---|---|
| `id` | `VARCHAR(36)` | `PRIMARY KEY` (UUID) |
| `full_script_id` | `VARCHAR(40)` | `NOT NULL UNIQUE` (`<script_id>-<4-char-base36>`) |
| `script_id` | `VARCHAR(32)` | `NOT NULL`, indexed |
| `token_hash` | `CHAR(64)` | `NOT NULL UNIQUE` (SHA-256 hex) |
| `label` | `VARCHAR(80)` | `NULL`, indexed |
| `last_seen_at` | `TIMESTAMPTZ` | `NULL`, indexed (updated max once/60s per token) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()`, indexed |

### 2.3 `worklog` (keeps latest **1000** tasks)
| Column | Type | Constraints / Index |
|---|---|---|
| `id` | `VARCHAR(36)` | `PRIMARY KEY` (UUID = `task_id`) |
| `script_id` | `VARCHAR(32)` | `NOT NULL`, indexed (`script_id`, `(status, script_id, created_at)`) |
| `status` | `TEXT` | `NOT NULL DEFAULT 'pending'` (`pending \| working \| success \| failed`) |
| `worker` | `VARCHAR(40)` | `NULL`, indexed (`full_script_id` that claimed it) |
| `indata` | `JSONB` | `NULL` (input JSON payload) |
| `outdata` | `JSONB` | `NULL` (output JSON payload) |
| `error_msg` | `TEXT` | `NULL` (failure reason; not B-tree indexed) |
| `retry_count` | `SMALLINT` | `NOT NULL DEFAULT 0`, indexed (max 3 auto retries) |
| `claimed_at` | `TIMESTAMPTZ` | `NULL`, indexed (used for lease reclaim) |
| `completed_at` | `TIMESTAMPTZ` | `NULL`, indexed |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()`, indexed |
| `idempotency_key` | `VARCHAR(64)` | `NULL`, `UNIQUE` index (added via `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` on startup) |

> **Hybrid read/write architecture:** All reads (`GET /api/worklog`, `GET|POST /api/task/{task_id}`, watcher) are served from an in-memory `WorklogCache` (RAM, 0 DB RUs). Writes go to Postgres first (atomic claim via `UPDATE WHERE status='pending'`), then sync the RAM cache. On startup, the cache is hydrated from `SELECT ... LIMIT 1000`.

### 2.4 `terminal`

> **Removed from Postgres.** Terminal is now **RAM-only** (see §4.4). There is no `terminal` table in the database.

### 2.5 Dynamic Per-Script Data Tables: `sd_<script_id>`
Created automatically when `POST /api/scripts` runs. Always contains:
- `id VARCHAR(36) PRIMARY KEY`
- `sl BIGINT GENERATED BY DEFAULT AS IDENTITY UNIQUE`
- `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()` (indexed)
- `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()` (indexed)
- Plus validated user columns from `table_schema`; every column except `JSONB` and `TEXT` gets an automatic B-tree index (`idx_sd_<script_id>_<col>`).

**Allowlisted `table_schema` types:**
| JSON `type` | Postgres SQL Type |
|---|---|
| `string` | `VARCHAR(255)` |
| `text` | `TEXT` |
| `int` | `INTEGER` |
| `bigint` | `BIGINT` |
| `float` | `DOUBLE PRECISION` |
| `bool` | `BOOLEAN` |
| `datetime` | `TIMESTAMPTZ(3)` |
| `json` | `JSONB` |

Reserved column names (rejected): `id`, `sl`, `created_at`, `updated_at`.

---

## 3. Authentication & Authorization Rules

| Tier | How to Send | Allowed Scope |
|---|---|---|
| **Public** | None | `GET /api/health` |
| **Admin** | `Authorization: Bearer <admin_token>` (from `/api/auth/admin/login`) OR JSON body `"admin_api_key"` | Everything, **exclusively**: `POST /api/auth/reg`, `GET /api/auth/tokens`, `DELETE /api/auth/tokens/{full_script_id}`, `POST /api/ws/ticket`, `DELETE /api/worklog`, `DELETE /api/terminal/clear`, `POST/PATCH/DELETE /api/scripts`, `POST /api/scripts/poke-all`, `/ws/terminal` |
| **Worker** | `Authorization: Bearer <worker_token>` (preferred) OR JSON body `"token"` (for POST/PATCH/DELETE) | **Own `script_id` only:** `POST /api/data/{script_id}/new`, `PATCH/DELETE /api/data/{script_id}/{data_id}`, `POST /api/get-task`, `POST /api/get-next-task`, `POST /api/task-complete`, `POST /api/task-fail`.<br>**Any `script_id`:** `GET /api/live`, `GET /api/scripts*`, `GET /api/worklog`, `POST /api/worklog`, `POST /api/task/new`, `GET\|POST /api/task/{task_id}`, `GET /api/terminal/all`, `POST /api/terminal/new`, `POST /api/data/{script_id}/find` (read/search), `/ws/worklog`.<br>**`demo` (`script_id == "demo"`):** Read-only/no-DB guest token — cannot write/update/delete `/api/data/*` or claim/work on tasks (`403 Forbidden`). |

- Worker tokens are **unlimited** per `script_id` (`<script_id>-<4-char-base36>`).
- Raw tokens are returned **once** at creation and stored as SHA-256 hex hashes.
- Revoking a token evicts it from `auth_cache` and immediately sends a `4001` close frame to any open `/ws/worklog` socket using that token.
- `admin_sessions` and `tickets` are stored in memory (server restart clears active admin sessions).

---

## 4. REST API Reference

Base URL: `http://127.0.0.1:8080` (local) or `https://<your-koyeb-domain>` (production).  
Error format: `{ "error": "<message>" }`. Timestamps are ISO-8601 UTC strings.

### 4.1 Health & Live Presence

#### `GET /api/health` *(Public)*
```json
{ "ok": true, "ws_worklog": 2, "ws_running": 1, "ws_terminal": 1 }
```

#### `GET /api/live` *(Admin / Worker)*
Returns active `/ws/worklog` worker connections (keyed by unique `conn_id`; admin ticket connections excluded) plus distinct nodes active in `worklog` within the last 1 hour.
```json
{
  "running": [
    {
      "conn_id": 1,
      "full_script_id": "pm3149-a7k2",
      "script_id": "pm3149",
      "connected_at": "2026-12-29T18:00:00.123Z"
    }
  ],
  "recent_1h_worklog": [
    {
      "full_script_id": "pm3149-x9z1",
      "script_id": "pm3149",
      "last_task_at": "2026-12-29T17:45:12.000Z"
    }
  ]
}
```

### 4.2 Auth & Tokens

#### `POST /api/auth/admin/login` *(Public)*
- **Body:** `{ "admin_api_key": "<secret>" }` (or `Authorization: Bearer <secret>`)
- **200:** `{ "ok": true, "admin_token": "<stateless-hmac-token>", "expires_in": 86400 }`
- **Note:** Token is a stateless HMAC-SHA256 signed token (`<base64url(payload)>.<base64url(sig)>`). Valid for 24h, survives Koyeb restarts (no server-side session storage).
- **401:** invalid or unset key

#### `POST /api/auth/reg` *(Admin only)*
- **Body:** `{ "script_id": "pm3149", "label": "home-pc" }` (`label` optional, max 80 chars; `admin_api_key` optional if using Admin Bearer token)
- **201:** `{ "ok": true, "id": "<uuid>", "script_id": "pm3149", "full_script_id": "pm3149-a7k2", "token": "<raw-token-shown-once>" }`

#### `GET /api/auth/tokens` *(Admin only)*
- **200:**
```json
{
  "ok": true,
  "tokens": [
    {
      "id": "<uuid>",
      "full_script_id": "pm3149-a7k2",
      "script_id": "pm3149",
      "label": "home-pc",
      "last_seen_at": "2026-12-29T18:00:00.000Z",
      "created_at": "2026-12-29T17:00:00.000Z"
    }
  ]
}
```

#### `DELETE /api/auth/tokens/{full_script_id}` *(Admin only)*
Deletes token, clears cache, closes any matching open `/ws/worklog` socket.
- **200:** `{ "ok": true, "deleted": "pm3149-a7k2" }` · **404:** not found

#### `POST /api/ws/ticket` *(Admin only)*
Issues a single-use 30-second ticket for browser WebSocket connections (`/ws/worklog?ticket=...` or `/ws/terminal?ticket=...`).
- **200:** `{ "ticket": "<random-ticket>" }`

### 4.3 Worklog & Task Queue

#### `GET /api/worklog?script_id=&limit=100` *(Admin / Worker)*
`limit` clamped to `1..=500` **per status**. Returns latest tasks (table capped at 1000 rows).
```json
{
  "pending": [
    {
      "id": "<task-uuid>",
      "script_id": "pm3149",
      "status": "pending",
      "worker": null,
      "indata": { "url": "https://example.com" },
      "outdata": null,
      "error_msg": null,
      "retry_count": 0,
      "claimed_at": null,
      "completed_at": null,
      "created_at": "2026-12-29T18:00:00.000Z"
    }
  ],
  "working": [],
  "success": [],
  "failed": []
}
```

#### `POST /api/task/new` & `POST /api/worklog` *(Admin / Worker)*
Both share `enqueue_task()` and accept the same flexible aliases:
- **Script ID field:** `script_id` | `scriptid` | `script-id` *(must exist in `scripts`)*
- **Input JSON field:** `indata` | `json-data` | `json_data` *(optional; defaults to `null`)*
- **Idempotency:** Optional `idempotency_key` (string, max 64 chars). If a task with the same key already exists (checked in RAM cache first), returns `200 OK` with that existing task instead of inserting a duplicate.
- **Example:** `{ "token": "(optional)", "scriptid": "pm3149", "json-data": { "x": 1 }, "idempotency_key": "run-2026-01-01" }`
- **201:** `{ "ok": true, "task_id": "<task-uuid>", "task": { ...task object... } }` (or **200** on idempotency hit)
- **Side effects:** sets `has_pending=true`, broadcasts `worklog_update` on `/ws/worklog`, calls `task_notify.notify_waiters()`, runs `trim_worklog()` every 50 inserts.

#### `GET /api/task/{task_id}` & `POST /api/task/{task_id}` *(Admin / Worker)*
Check a task's current status and result by `task_id` (`POST` allows sending `"token"` in body).
- **200:** `{ "ok": true, "task_id": "<task-uuid>", "status": "success", "task": { ...task object... } }`
- **404:** task not found

#### `POST /api/get-task` *(Admin / Worker)*
Atomic conditional claim (`WHERE id = $2 AND status = 'pending'`).
- **Body:** `{ "task_id": "<task-uuid>" }`
- **200 (claimed):** `{ "access": 1, "task": { ...status: "working", worker: "<full_script_id>"... } }`
- **200 (unavailable):** `{ "access": 0 }`

#### `POST /api/get-next-task` *(Worker)*
Atomically claims the oldest `pending` task for `script_id` (checks up to 5 oldest candidates against race contention).
- **Body:** `{ "script_id": "pm3149" }` *(optional for workers; defaults to caller's `script_id`)*
- **Query param:** `?wait=<0-30>` — optional long-poll duration in seconds (default `0`). If no task is immediately available and `wait > 0`, the endpoint awaits `task_notify` for up to `wait` seconds, then retries claiming once before returning `{ "access": 0 }`. Workers should use `?wait=20` to avoid polling loops.
- **200:** `{ "access": 1, "task": { ... } }` or `{ "access": 0 }`

#### `POST /api/task-complete` *(Claiming Worker / Admin)*
Requires `status = 'working'` and ownership match (if caller is a worker).
- **Body:** `{ "task_id": "<task-uuid>", "outdata": { "result": "ok" } }`
- **200:** `{ "ok": true }` · **403:** wrong worker · **400:** not in `working` state

#### `POST /api/task-fail` *(Claiming Worker / Admin)*
Requires `status = 'working'` and ownership match (if caller is a worker).
- **Body:** `{ "task_id": "<task-uuid>", "error_msg": "timeout", "retryable": false }`
- If `retryable == true` and `retry_count < 3`: resets to `pending`, clears `worker`/`claimed_at`, increments `retry_count`, sets `has_pending=true`.
- Otherwise: sets `status = 'failed'`, `error_msg`, `completed_at = NOW()`.
- **200:** `{ "ok": true }`

#### `DELETE /api/worklog` *(Admin only)*
Deletes all rows from `worklog`, clears `ready_map`, sets `has_pending=false`, broadcasts `worklog_update` (`event: "reset", task: null`).
- **200:** `{ "ok": true }`

### 4.4 Terminal (RAM-Only — last 1 hour, max 2000 entries)

> **Architecture change:** Terminal is now **100% in-memory** (`VecDeque<TerminalEntry>` inside `Logger`). There is **no `terminal` table in Postgres** and **zero DB queries** for terminal operations. All entries are lost on server restart (expected — terminal is live-only).

#### `GET /api/terminal/all?script_id=&limit=500` *(Admin / Worker)*
Reads directly from RAM (< 1ms). `limit` clamped to `1..=1000`. Returns oldest → newest within the last 1 hour (entries older than 1h are evicted on read).
```json
{
  "ok": true,
  "entries": [
    {
      "id": 123,
      "script_id": "pm3149",
      "worker": "pm3149-a7k2",
      "level": "info",
      "message": "Started job",
      "timestamp": "2026-12-29T18:00:00.000Z"
    }
  ]
}
```

#### `POST /api/terminal/new` *(Admin / Worker)*
Accepts `{ "message": "line 1\nline 2", "level": "info" }` OR `{ "lines": ["a", "b"], "level": "success" }`.  
Optional `script_id` override (defaults to caller's `script_id`, or `"system"` for admin). Optional `worker` (for admin). Allowed `level`: `info | warn | error | success`.  
Broadcasts immediately to `/ws/terminal`, buffers DB insert (flush every `LOG_FLUSH_MS` / `LOG_FLUSH_BATCH`).
- **200:** `{ "ok": true, "count": 2 }`

#### `DELETE /api/terminal/clear?script_id=` *(Admin only)*
Flushes buffer first, deletes all rows (or only matching `script_id`), clears matching buffered rows, broadcasts `terminal_clear`.
- **200:** `{ "ok": true }`

### 4.5 Scripts Registry & Wakeup

#### `GET /api/scripts` *(Admin / Worker)*
- **200:** `{ "ok": true, "scripts": [ ...script objects... ] }` (active first, ordered by `script_name`).

#### `GET /api/scripts/{script_id}` *(Admin / Worker)*
- **200:** `{ "ok": true, "script": { ...script object... } }` · **404:** not found

#### `POST /api/scripts` *(Admin only)*
Validates `script_id` & `table_schema`, inserts row into `scripts`, executes `CREATE TABLE sd_<script_id>` + indexes (rolls back `scripts` row if DDL fails).
- **Body:**
```json
{
  "script_id": "pm3149",
  "script_name": "Profile Manager",
  "page_url": "https://example.com",
  "icon_url": null,
  "wake_up_urls": ["https://worker.example.com/wake"],
  "be_ready_urls": ["https://worker.example.com/ready"],
  "table_schema": [
    { "name": "username", "type": "string", "nullable": false, "indexed": true },
    { "name": "meta", "type": "json", "nullable": true, "indexed": false }
  ]
}
```
- **201:** `{ "ok": true, "script": { ... } }` · **409:** `script_id` already exists

#### `PATCH /api/scripts/{script_id}` *(Admin only)*
Updates metadata **only** (`script_name`, `page_url`, `icon_url`, `wake_up_urls`, `be_ready_urls`, `is_active`). `table_schema` is immutable.
- **200:** `{ "ok": true, "script": { ... } }` · **404:** not found

#### `DELETE /api/scripts/{script_id}?drop_table=false` *(Admin only)*
- Default (`drop_table=false`): soft-disables (`is_active = FALSE`).
- `drop_table=true` (query param or JSON body): permanently deletes row from `scripts` AND runs `DROP TABLE IF EXISTS sd_<script_id>`.
- **200:** `{ "ok": true, "disabled": "..." }` or `{ "ok": true, "deleted": "...", "dropped": true }`

#### `POST /api/scripts/poke-all` *(Admin only)*
Global cooldown `POKE_COOLDOWN_SECS` (default 15s; returns `409` during cooldown). Sends HTTP `GET` (5s timeout, max 8 concurrent) to all `wake_up_urls` of active scripts.
- **200:** `{ "ok": true, "poked": 3, "success": 3, "errors": 0, "statuses": [200, 200, 204] }`

### 4.6 Dynamic Script Data CRUD (`/api/data/{script_id}/*`)

All authenticated Admins and Workers can access any script's table.

#### `POST /api/data/{script_id}/new` *(Admin / Worker)*
Inserts validated typed row into `sd_<script_id>` (auto-generates `id`, `sl`, `created_at`, `updated_at`; enforces `nullable: false`). Logs to terminal.
- **Body:** `{ "username": "alice", "meta": { "role": "test" } }`
- **201:** `{ "ok": true, "id": "<uuid>", "sl": 1, "record": { ... } }`

#### `POST /api/data/{script_id}/find` *(Admin / Worker)*
Filtered paginated query using native Postgres typed binds (does **not** spam terminal logs).
- **Body:**
```json
{
  "filters": [
    { "field": "username", "op": "contains", "value": "ali" },
    { "field": "sl", "op": "gte", "value": 10 }
  ],
  "sort": { "field": "sl", "dir": "desc" },
  "limit": 50,
  "offset": 0
}
```
- **Allowlisted `op`:** `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `contains` (`CAST(field AS TEXT) ILIKE '%val%'`), `in` (non-empty array), `between` (`[lo, hi]`).
- `limit` default `50`, hard cap `500`.
- **200:** `{ "ok": true, "count": 42, "rows": [ ... ] }`

#### `PATCH /api/data/{script_id}/{data_id}` *(Admin / Worker)*
Partial update of only valid schema fields present in body (typed & null-checked). Logs to terminal.
- **200:** `{ "ok": true, "record": { ... } }` · **404:** not found

#### `DELETE /api/data/{script_id}/{data_id}` *(Admin / Worker)*
Deletes row by `id`. Logs to terminal.
- **200:** `{ "ok": true, "deleted": "<data_id>" }` · **404:** not found

---

## 5. Simplex WebSocket Endpoints (ONLY 2 Routes)

Both WebSockets are **strictly simplex (Server → Client)** — client data frames are ignored; send mutations over HTTPS REST. Both send protocol `Ping` every 30s.

### 5.1 `GET /ws/worklog` *(Workers & Admin Dashboard)*
- **Optional query params:** `script_id=<sid>`, `limit=100` (`1..=500`).
- **Auth (first match):**
  1. `?ticket=<one-time-admin-ticket>` *(browser dashboard; NOT counted in `running`)*
  2. `Authorization: Bearer <admin_token>` *(NOT counted in `running`)*
  3. `Authorization: Bearer <worker_token>` *(tracked in `running` by unique `conn_id`)*
  4. `?token=<worker_token>` *(tracked in `running` by unique `conn_id`)*
- **Message 1 — Snapshot (sent immediately on connect):**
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
  *(Note: `conn_id` is included only for worker token connections. Fields are **top-level**, NOT wrapped in `data`.)*
- **Message 2 — Live Updates:**
```json
{
  "type": "worklog_update",
  "event": "created | claimed | completed | failed | reset",
  "task": { ...task object... }
}
```
  *(When `event == "reset"`, `task` is `null`.)*
- **Revocation:** Deleting a worker token closes matching open sockets with code `4001` (`"token revoked"`).

### 5.2 `GET /ws/terminal` *(Admin Dashboard ONLY)*
- **Auth:** `?ticket=<one-time-admin-ticket>` from `POST /api/ws/ticket`.
- **Log event:**
```json
{
  "type": "terminal",
  "entry": {
    "script_id": "pm3149",
    "worker": "pm3149-a7k2",
    "level": "info",
    "message": "line text",
    "timestamp": "2026-12-29T18:00:00.123Z"
  }
}
```
- **Clear event:**
```json
{ "type": "terminal_clear", "script_id": null }
```
  *(When clearing a single tab, `script_id` is that script's ID.)*

---

## 6. Background Tasks & Retention Policies

| Task | Interval | Behavior |
|---|---|---|
| `run_ready_watcher` | 15s when `has_pending=true` (5m safety check when idle) | Per `script_id`, if oldest `pending` task age `>= BE_READY_AFTER_SECS` (60s), fires one HTTP `GET` per `be_ready_urls` entry (5s timeout) with `BE_READY_COOLDOWN_SECS` (300s) cooldown per `script_id`. |
| `run_lease_reclaimer` | 60s | Finds `working` tasks older than `TASK_LEASE_SECS` (600s); requeues to `pending` if `retry_count < 3`, else marks `failed` (`"worker lease expired"`). |
| `run_ttl_sweeper` | 3600s (1h) | Runs `trim_worklog()` (keeps latest 1000 rows) + deletes `terminal` rows older than 1 hour. |
| `Logger` flusher | `LOG_FLUSH_MS` (1500ms) or `LOG_FLUSH_BATCH` (20 rows) | Multi-row `INSERT` of buffered terminal logs. |

---

## 7. Environment Variables (`sbs-v2/backend/.env`)

| Variable | Required | Default | Description |
|---|---|---|---|
| `DATABASE_URL` | Yes | — | TiDB Cloud Serverless Postgres URL (`?sslmode=require`) |
| `ADMIN_API_KEY` | Yes | — | Master admin secret for login & `/api/auth/reg` |
| `PORT` | No | `8080` | Bind port (`0.0.0.0`) |
| `CORS_ORIGINS` | No | `""` | Ignored while `CorsLayer::permissive()` is active |
| `BE_READY_AFTER_SECS` | No | `60` | Pending threshold before firing `be_ready_urls` |
| `BE_READY_COOLDOWN_SECS` | No | `300` | Per-`script_id` cooldown between `be_ready_urls` hits |
| `POKE_COOLDOWN_SECS` | No | `15` | Global cooldown for `POST /api/scripts/poke-all` |
| `TASK_LEASE_SECS` | No | `600` | Stale `working` task reclaim threshold |
| `LOG_FLUSH_MS` | No | `1500` | Terminal batch flush interval (ms) |
| `LOG_FLUSH_BATCH` | No | `20` | Terminal batch flush row threshold |

---

## 8. Minimal Worker Example (HTTPS Keep-Alive)

```python
import requests

BASE = "https://<your-koyeb-domain>"
TOKEN = "<worker-token>"
S = requests.Session()
S.headers.update({"Authorization": f"Bearer {TOKEN}"})

# 1. Enqueue a task
r = S.post(f"{BASE}/api/task/new", json={"scriptid": "pm3149", "json-data": {"url": "https://example.com"}})
task_id = r.json()["task_id"]

# 2. Claim oldest pending task
claim = S.post(f"{BASE}/api/get-next-task", json={}).json()
if claim["access"] == 1:
    t = claim["task"]
    S.post(f"{BASE}/api/terminal/new", json={"message": f"Working on {t['id']}", "level": "info"})
    # ... do work ...
    S.post(f"{BASE}/api/task-complete", json={"task_id": t["id"], "outdata": {"done": True}})

# 3. Check task status
status = S.get(f"{BASE}/api/task/{task_id}").json()
print(status["status"], status["task"]["outdata"])
```

---

## 9. Changelog

- **2026-12-31** — Added 16-char alphanumeric `short_id()` (no `-`) for `id` columns; enforced per-script worker write/claim isolation (`403 Forbidden` for other scripts' `/api/data/*/new|patch|delete` and `/api/get-task|get-next-task`); added `demo` read-only/no-DB worker token restrictions.

- **2026-12-30** — Architecture upgrade (6 improvements):
  1. **Terminal RAM-only:** Removed `terminal` Postgres table. `Logger` now uses `Arc<RwLock<VecDeque<TerminalEntry>>>` (cap 2000 / 1h). `GET /api/terminal/all`, `POST /api/terminal/new`, `DELETE /api/terminal/clear` all operate on RAM with 0 DB queries. Terminal data is ephemeral (lost on restart).
  2. **Worklog hybrid cache:** Added `src/worklog_cache.rs` (`WorklogCache` with `upsert`, `find_by_id`, `find_by_idempotency_key`, `snapshot`). All reads served from RAM. Writes go to Postgres first then sync RAM. Hydrated from Postgres on startup (latest 1000 tasks).
  3. **Stateless HMAC-SHA256 admin token:** Removed `admin_sessions: HashMap`. `new_admin_session()` now returns a signed token (`<base64url(payload)>.<base64url(hmac_sha256)>`) using `hmac` crate. `admin_ok()` verifies signature + expiry. Sessions survive Koyeb sleep/restarts.
  4. **Long-poll `?wait=`:** Added `task_notify: Arc<Notify>` to `Ctx`. `POST /api/get-next-task?wait=<0-30>` awaits `Notify` for up to N seconds if no task is immediately available, then retries once. `task_notify.notify_waiters()` called on enqueue and requeue.
  5. **Idempotency key:** Added `idempotency_key VARCHAR(64) NULL UNIQUE` to `worklog` (applied via `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` in `db.rs`). `POST /api/task/new` and `POST /api/worklog` accept optional `idempotency_key`; returns existing task on duplicate key.
  6. **Frontend TypeScript + TanStack Query + DataBrowser:** Migrated `frontend-react/` from `.jsx` to `.tsx`/`.ts`. Added `tsconfig.json`, `@tanstack/react-query`, `QueryClientProvider`. Added `/data/:scriptId` route (`DataBrowser.tsx`) with `POST /api/data/{script_id}/find` pagination, filter bar, Add/Edit/Delete row modals, Export JSON/CSV. `tsc --noEmit` and `npm run build` both pass with 0 errors.

- **2026-12-30** — Initial `api-docomention.md` created from live `sbs-v2/backend/` code (Postgres typed binds, `id` PKs + non-JSON indexes, `/api/task/new` & `/api/task/{task_id}`, 1000-task `worklog` cap, simplex `/ws/worklog` + `/ws/terminal`, `conn_id` live tracking, `CorsLayer::permissive()`, mandatory doc-update rule).
