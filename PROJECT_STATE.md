# SBS v2 — Project State

> **Status:** Backend + frontend implemented and compiling; deployment not provisioned yet (TiDB/Koyeb/Cloudflare pending).
> **Blueprint:** [whitepaper.md](whitepaper.md) (spec), this file tracks what exists.
> **API & Architecture Docs:** [api-docomention.md](api-docomention.md) — **MUST be updated whenever any backend API, schema, WebSocket, env var, or architecture change is made.**

## Stack & Entry

- **Backend:** Rust (axum 0.8 ws, tokio, sqlx 0.8 postgres rustls, reqwest rustls, sha2/hex, rand, uuid v4, base64url, chrono, dotenvy) → Koyeb free tier. Entry `backend/src/main.rs — fn main()` loads `.env`, binds `0.0.0.0:PORT`, builds `Ctx`, spawns watcher/reclaimer/flusher/ttl_sweeper, mounts routes. **CORS: `CorsLayer::permissive()`** (any origin, any method, any header — no credentials).
- **Database:** **TiDB Cloud Serverless — Postgres gateway** (`pg.tidbcloud.com:5432`, TLS). Pool: `sqlx::PgPool` / `PgPoolOptions` (max 6, min 1, 240s lifetime). Schema applied at startup from `backend/migrations/001_init.sql`.
- **Frontend (React):** React 18 + Vite in `frontend-react/` → Cloudflare Pages. Entry `frontend-react/src/main.jsx`. Build: `npm run build` → `dist/`. Config: `VITE_API_BASE` env var.
- **Frontend (HTML backup):** Plain HTML/CSS/JS in `frontend/` — kept as backup, untouched.
- `backend/src/db.rs — pub async fn connect(&Config) -> Result<PgPool, String>` — PgPoolOptions then `fn apply_schema` (splits `001_init.sql` on `;`).

## Active Modules (backend)

- `backend/src/config.rs — pub struct Config { database_url, admin_api_key, port, be_ready_after_secs, be_ready_cooldown_secs, poke_cooldown_secs, task_lease_secs, log_flush_ms, log_flush_batch }` — `CORS_ORIGINS` removed (permissive CORS needs no config).
- `backend/src/auth.rs — AuthInfo{full_script_id, script_id, token_hash}; sha256_hex, random_token (32B base64url), rand_suffix (4-char base36), bearer(headers), admin_ok(ctx,&headers,body), admin_key_direct, new_admin_session (24h in-memory), worker_auth (header or body "token", SHA-256 lookup, cache + 60s-throttled last_seen_at), evict_auth, issue_ws_ticket/consume_ws_ticket (30s one-time)`.
- `backend/src/ws.rs — Hub{workers: Mutex<HashMap<full_script_id, WorkerConn{script_id, tx}>>, dash: broadcast::Sender<String>}; broadcast, notify_workers(script_id,msg), presence_json, broadcast_presence, drop_worker; worker_socket (Bearer header or first-frame {"type":"auth"} within 5s; 30s JSON ping, 45s staleness close; handles {"type":"log"}), dashboard_socket (ticket query param → broadcast forwarder)`.
- `backend/src/logger.rs — Logger::new(pool, dash_tx, batch, flush_ms) spawns flusher; Logger::log(script_id, worker, level, msg) splits lines/2048 cap, instant WS broadcast, buffer; flush() multi-VALUES INSERT to terminal; clear_buffer(script_id?); entry_json(...) builds API entry`.
- `backend/src/schema.rs — ColDef{name, sql_type, nullable, indexed}; valid_ident/script_id regex hand-rolled; validate_schema(&Value); build_create_table(script_id, cols) for `sd_<script_id>`; sqlval(Value)->Option<String> bind coercion`.
- `backend/src/watcher.rs — run_ready_watcher, run_lease_reclaimer` (Postgres `($1 * INTERVAL '1 second')` syntax), **`run_ttl_sweeper`** (hourly; `DELETE FROM worklog WHERE created_at < NOW() - INTERVAL '1 day'` + terminal `1 hour` — replaces TiDB native TTL).
- `backend/src/routes/mod.rs — Sql builder (frag/bind → $n placeholders; exec/fetch_all/fetch_one/fetch_optional via apply_binds)`. `B` enum `{S(Option<String>), I(i64), Bool(bool)}`.
- `backend/src/routes/auth.rs — login (admin_api_key→admin_token 24h), register `/api/auth/reg` (suffix retry on PK collision, raw token shown once), list_tokens, delete_token (row delete + cache evict + WS drop), ws_ticket`.
- `backend/src/routes/worklog.rs — list (grouped pending/working/success/failed, 24h filter, per-status limit≤500), create (validates script exists; notifies matching workers + dashboard broadcast), get_task (atomic UPDATE ... WHERE status='pending'), get_next_task (oldest-5 candidates claim loop), complete/fail (worker-ownership check; fail honors retryable & retry_count<3), reset (DELETE all + watcher state clear)`.
- `backend/src/routes/terminal.rs — all (1h window, asc, limit≤1000), new (message or lines[], level allowlist, script_id override), clear (admin; flushes buffer first, optional script_id, broadcasts terminal_clear)`.
- `backend/src/routes/scripts.rs — list/get_one; create (ident+schema validation, INSERT scripts + CREATE TABLE sd_, rollback row on DDL failure); patch (metadata-only SET builder; schema immutable); delete (soft disable default, drop_table=true → DROP TABLE); poke_all (cooldown, active scripts' wake_up_urls, semaphore-8 + 5s-timeout GETs, status summary + terminal log)`.
- `backend/src/routes/data.rs — load_script (schema cache-free read), create_row (`/new`, NOT NULL enforcement, UUID id, returns id/sl/record), find (filters eq/ne/gt/gte/lt/lte/contains/in/between; allowlisted fields incl. system cols; sort asc/desc; limit≤500, offset; count+rows), patch_row/delete_row by data_id with mutation terminal logs`.
- Route map lives in `backend/src/main.rs` under `/api` nest + `/ws/worker` + `/ws/dashboard` (axum 0.8 `{param}` paths; static `/scripts/poke-all` registered before `{script_id}`). CORS: single `CorsLayer::permissive()` layer.

## Active Modules (frontend-react — React 18 + Vite)

- `frontend-react/src/config.js` — `API_BASE` from `VITE_API_BASE` env (fallback `http://127.0.0.1:8080`), `wsUrl(path)` helper.
- `frontend-react/src/api.js` — `apiFetch(path, opts)` with `Authorization: Bearer` from `localStorage sbs_admin_token`, 401 → clears token + dispatches `auth:logout` event; `connectWS(path, onMsg, onStatus)` tickets via `POST /api/ws/ticket`, connects to `/ws/worklog` or `/ws/terminal`, exponential backoff (1s→30s), StrictMode-safe teardown via cancelled flag.
- `frontend-react/src/context/AuthContext.jsx` — `AuthProvider` stores token in `localStorage sbs_admin_token`, exposes `login(key)` / `logout()` / `token` / `isAuthed`; listens for `auth:logout` event.
- `frontend-react/src/components/LoginModal.jsx` — modal shown when `!isAuthed`, calls `POST /api/auth/admin/login`.
- `frontend-react/src/components/Sidebar.jsx` — fixed 56px; single 4-dot brand icon (36×36 `#6366f1`) → `/`; nav: Worklog, Live, Tokens, Scripts (gear icon); divider; Add Script button (prop `onAddScript`), Poke All (15s cooldown badge); footer: terminal button (`#2563eb`, 28×28) → `/terminal`, health dot (polls `GET /api/health` every 30s). All inline SVG.
- `frontend-react/src/components/ChromeTabBar.jsx` — reusable full-width Chrome-style tab bar; left: scrollable tabs with count badge + optional `×`; right: `actions` slot (filter/buttons).
- `frontend-react/src/components/AddScriptModal.jsx` — Visual Column Schema Builder (per-row: name input with regex + reserved-name validation, type select, nullable checkbox, remove ×); `+ Add Column` button; collapsible JSON Preview (`<details>`); auto-sets `indexed: true` for non-json/non-text cols; submits `POST /api/scripts`.
- `frontend-react/src/pages/Dashboard.jsx` — centered search (Esc clears), uppercase APPS heading, `repeat(auto-fill,minmax(150px,1fr))` card grid; `FaviconImg` (`icon_url` → `/favicon.ico` → gradient+letter); `…` menu per card (single global outside-click handler): Copy Script ID, View Schema modal, Go to Script Settings.
- `frontend-react/src/pages/Scripts.jsx` — grid of all scripts (active+disabled), click → Action Popup (Edit / Delete buttons); Edit modal (all fields except schema, `PATCH /api/scripts/{id}`); Delete confirmation modal (warning + `Confirm Delete` → `DELETE /api/scripts/{id}?drop_table=true`).
- `frontend-react/src/pages/Worklog.jsx` — ChromeTabBar (All/Pending/Working/Success/Failed with counts); right side: script filter, New Task modal (`POST /api/task/new`), Reset (`DELETE /api/worklog`); `connectWS` for `worklog_snapshot`/`worklog_update`; centered max-width:1440px tables in `.card`.
- `frontend-react/src/pages/Terminal.jsx` — sidebar + full-width ChromeTabBar (All + dynamic script tabs with × clear); right: auto-scroll toggle, scroll-bottom, Clear; full-viewport dark mono log body (`#0a0d14`); grid log lines `20px 130px 1fr 68px`; level colors; bottom statusbar; 2000-line cap; `connectWS` for `terminal`/`terminal_clear`.
- `frontend-react/src/pages/Live.jsx` — `GET /api/live` every 15s; table with Conn ID, green Running / amber Active <1h badges, full_script_id, script, connected/last-task.
- `frontend-react/src/pages/Tokens.jsx` — `+ Generate Token` button opens modal (script select from `GET /api/scripts`, optional label, `POST /api/auth/reg`); one-time token reveal with Copy + "Shown once" warning; table with Revoke/Delete per row.
- `frontend-react/src/styles/style.css` — copied from `frontend/css/style.css` (v1 tokens + all component classes).
- `frontend-react/src/styles/terminal-page.css` — copied from `frontend/css/terminal-page.css`.
- `frontend-react/src/styles/app.css` — Chrome tabbar, layout (`app-layout`, `main-area`, `page-container`), modal, schema builder extras.
- `frontend-react/public/_redirects` — `/*  /index.html  200` for Cloudflare Pages SPA routing.
- `frontend-react/.env.example` — `VITE_API_BASE=https://<your-koyeb-domain>`.

## Active Modules (frontend)

- `frontend/js/config.js — window.SBS_API_BASE` (placeholder `<your-koyeb-domain>`; set before Pages deploy).
- `frontend/js/api.js` — admin session in `sessionStorage` `sbs_admin_token`, fetch wrapper with Bearer + 401→login modal, toast (`sbs-toast`/`t-success`/`t-error`/`t-warn` classes), `connectDashboard` (POST /api/ws/ticket → wss with exponential reconnect 1s→30s), `requireLogin` wires login modal once, health poll on load updates `#healthDot`, generic `.modal-x` / backdrop close wired via `DOMContentLoaded`.
- `frontend/index.html + js/dashboard.js` — v1-style sidebar + centered search topbar + `apps-grid`; `iconEl` tries `icon_url` → page `/favicon.ico` → gradient+initial badge; card `app-menu` dropdown (Edit/Copy/Schema/Disable-Delete); add modal with auto `script_id` gen; edit metadata-only; poke-all 15s countdown badge on sidebar button.
- `frontend/worklog.html + js/worklog.js` — ptab sub-tabs (All/Pending/Working/Success/Failed) with live counts; `wl-sections` grid (all) or `wlSingle` (filtered); script_id filter select; New Task modal; Reset Worklog; WS `worklog_update` → silent reload.
- `frontend/terminal.html + js/terminal.js` — standalone full-page (no sidebar), v1 terminal layout; titlebar with logo/title/autoscroll/scroll-to-bottom/clear-all; tabbar (All + per-sid tabs with × clear); grid log lines `grid-template-columns: 20px 130px 1fr 68px`; inline SVG level icons; bottom statusbar (WS dot + message count); WS-driven live append with 2000-line DOM cap.
- `frontend/live.html + js/live.js` — sidebar layout; `conn-dot online/active` + `badge-active/badge-pending` pills; 20s poll + WS presence trigger.
- `frontend/tokens.html + js/tokens.js` — sidebar layout; generate form card + token list table; token modal shown once with Copy; Revoke/Delete per row.
- `frontend/css/style.css` — v1 exact tokens, sidebar, app-card grid, ptab sub-tabs, profile-table, modals, toasts (`sbs-toast`), badge, btn, conn-dot, wl-dot system; inline SVG replaces Font Awesome CDN.
- `frontend/css/terminal-page.css` — standalone terminal layout matching v1 `terminal-page.css`; inline SVG icons.

## Active Modules (sbs-mobile — Kotlin / Jetpack Compose)

- `sbs-mobile/` — native Android client mirroring `frontend-react/` (README.md has full layout notes).
  - **Stack:** Kotlin 1.9 + Compose (BOM 2024.06) + Material3 dark theme using the web CSS tokens (`C` object in `ui/Theme.kt`), OkHttp + kotlinx-serialization-json, Coil for favicons, embedded WebView for script pages.
  - `core/Models.kt` — serializable mirrors of `Script`, `WorklogTask`, `TerminalEntry`, `Token`, `LiveData` + JsonObject row helpers.
  - `core/Api.kt` — OkHttp REST client for every hub endpoint (`/api/auth/*`, `/api/scripts*`, `/api/worklog`, `/api/task/new`, `/api/terminal/*`, `/api/live`, `/api/data/{script_id}/*`, `/api/ws/ticket`); 401 invokes `Session.onAuthError` → back to login.
  - `core/SbsSocket.kt` — simplex WS client (ticket auth, 30s pings, 1s→30s exponential reconnect) used for `/ws/worklog` and `/ws/terminal`.
  - `ui/AppRoot.kt` — login gate, fixed 3-tab bottom bar (Dashboard / Worklog / Terminal), Dashboard sub-page routing (grid → in-tab WebView, Script Settings, Tokens, Live, Data Browser), header ⋯ menu (Add Script, Poke All with 15s cooldown, Scripts/Tokens/Live, Logout), snackbar toasts.
  - `ui/Widgets.kt` — header + health dot, bottom tab bar with hand-drawn icons, cards/buttons/inputs, status pills, favicon badge with letter fallback, full-screen sheet + option-picker (all web modals become full pages).
  - `ui/screens/*` — `LoginScreen` (Server URL + ADMIN_API_KEY), `DashboardScreen` (adaptive grid, per-card ⋯ menu, schema sheet), `WebPageScreen` (in-tab WebView, page title → app bar, back-walks history), `WorklogScreen` (status chips, script filter, WS live merge, compact task cards, full-page new-task/detail sheets), `TerminalScreen` (level-colored log list, per-script tabs with clear, auto-scroll), `ScriptsScreen`, `TokensScreen` (one-time reveal), `LiveScreen` (15s poll), `DataBrowserScreen` (filters/sort/pagination, row editor sheets, JSON/CSV export), `AddScriptSheet` (column schema builder with regex/reserved/duplicate validation).
  - `core/ScriptStore.kt` — SQLite cache (`sbs_cache.db`, table `scripts`) of the registry: app start renders instantly from disk with zero network; the hub is queried only when the header's health dot is tapped (also re-checks health) or right after create/edit/delete. Every screen (Dashboard, Script Settings, Tokens picker, Worklog filter, Data Browser schema) consumes this single cached list.
  - `ui/screens/WebPageScreen.kt` — embedded WebView with cache-first loading (`LOAD_CACHE_ELSE_NETWORK`), persistent DOM/IndexedDB/localStorage storage, and durable first/third-party cookies, so rarely-updating script pages stop re-downloading assets and keep their offline state intact.
  - Launcher icon reuses the favicon.svg mark as an adaptive icon; minSdk 26. Dashboard tiles are small uniform cards (icon + name + script_id) with no URL text and no per-card menu; search fields are compact single-line inputs without an "APPS" heading; script create/edit sheets no longer expose page/icon URL fields.
  - Built-in defaults: hub URL + ADMIN_API_KEY are pinned constants (`core/Prefs.kt`) and hidden from the UI — the login page is a single Login button. App launch is guarded by a fingerprint lock (`ui/screens/BioGate.kt`, androidx BiometricPrompt, system dialog) with the fixed PIN pad (`2580`) as fallback when biometrics are absent or the user taps "Use PIN".

## Data & Env Contracts

- Tables: `scripts`, `auth`, `worklog`, `terminal`, dynamic `sd_<script_id>` — DDL in `backend/migrations/001_init.sql` (Postgres: `JSONB`, `BOOLEAN`, `BIGINT GENERATED BY DEFAULT AS IDENTITY`, `TIMESTAMPTZ`). No native TTL: hourly sweeper handles retention.
- Env: `DATABASE_URL` (postgresql://...), `ADMIN_API_KEY`, `PORT` (8080), optional tuning vars (`BE_READY_AFTER_SECS` etc.). `CORS_ORIGINS` removed — backend uses `CorsLayer::permissive()`.
- React frontend env: `VITE_API_BASE` (set in Cloudflare Pages dashboard); code fallback is now the production hub URL (`https://extensive-chastity-sb35413-eae122f9.cloud.mistral.run`, `frontend-react/src/config.ts`). Cloudflare Pages build: root `sbs-v2/frontend-react`, command `npm run build`, output `dist`.
- API deviations vs whitepaper (intentional, documented): `GET /api/terminal/all` returns `{"ok":true,"entries":[...]}` (not a bare array); `GET /api/scripts` and `/api/auth/tokens` similarly wrap as `{"scripts":[...]}` / `{"tokens":[...]}`; `GET /api/worklog` matches spec shape exactly.
- Env template: `.env.example` at repo root — `DATABASE_URL`, `ADMIN_API_KEY`, `PORT`, `CORS_ORIGINS`, and optional `BE_READY_AFTER_SECS`/`BE_READY_COOLDOWN_SECS`/`POKE_COOLDOWN_SECS`/`TASK_LEASE_SECS`/`LOG_FLUSH_MS`/`LOG_FLUSH_BATCH` (defaults inline); notes that frontend uses `frontend/js/config.js` instead.
- Verified locally: `cargo check` clean and `cargo build --release` succeeds; all `frontend/js/*.js` pass `node --check`. Runtime against a live TiDB/Koyeb is not yet exercised.

## Latest Changes

- [ADDED] `sbs-mobile/` — Kotlin/Compose Android client: login page (Server URL + ADMIN_API_KEY), fixed bottom tabs Dashboard/Worklog/Terminal, Dashboard header/card ⋯ menus routing every remaining page (Scripts, Tokens, Live, Data Browser, Add Script, Poke All), in-tab WebView app pages (no URL bar; page title replaces the header name), compact worklog cards, level-colored terminal, full-screen modal replacements, adaptive app icon from favicon.svg. Build verified locally: `.\gradlew.bat assembleDebug` → `BUILD SUCCESSFUL` (Gradle 8.13 / AGP 8.7.3 / Kotlin 2.1.20 / Compose plugin, `org.gradle.java.home` pinned to JDK 17 since system JAVA_HOME may point at JDK 26); APK at `app/build/outputs/apk/debug/app-debug.apk`.

- [UPDATED] Backend — 5 architecture upgrades:
  - **Terminal RAM-only:** `Logger` uses `Arc<RwLock<VecDeque<TerminalEntry>>>` (cap 2000 / 1h). No `terminal` table, 0 DB queries for terminal ops.
  - **Worklog hybrid cache:** `src/worklog_cache.rs` (`WorklogCache`). All reads from RAM; writes Postgres-first then RAM sync. Startup hydration from latest 1000 rows.
  - **Stateless HMAC-SHA256 admin token:** `hmac` crate. No `admin_sessions` HashMap. Tokens survive restarts.
  - **Long-poll:** `task_notify: Arc<Notify>` in `Ctx`. `POST /api/get-next-task?wait=<0-30>` awaits `Notify`, retries once.
  - **Idempotency key:** `idempotency_key VARCHAR(64) NULL UNIQUE` on `worklog` (ALTER TABLE on startup). Dedup via RAM cache first.
  - `chrono` feature `serde` added to `Cargo.toml`.
  - `cargo check` clean.

- [UPDATED] Frontend — TypeScript migration + TanStack Query + DataBrowser:
  - All `.jsx`/`.js` → `.tsx`/`.ts`. `tsconfig.json` added (`strict: false`).
  - `@tanstack/react-query` + `QueryClientProvider` in `main.tsx` (`staleTime: 10s`, `retry: 1`, `refetchOnWindowFocus: false`).
  - Typed `api.ts` with `Script`, `WorklogTask`, `WorklogData`, `TerminalEntry`, `Token`, `LiveData`, `DataRow`, `FindResult` interfaces.
  - `src/pages/DataBrowser.tsx` — `/data/:scriptId` route with find/filter/sort, pagination, Add/Edit/Delete row modals, Export JSON/CSV. Accessible from Dashboard `…` menu and Scripts action popup.
  - `tsc --noEmit` clean, `npm run build` clean (85 modules). Zero banned patterns.
