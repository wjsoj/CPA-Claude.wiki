# Admin Panel

The admin panel is a single-page React app embedded in the binary, backed by a small REST API under a configurable mount prefix, and — the part that actually determines whether the panel is usable — a SQLite index over the request log that turns every aggregate the panel renders into a SQL query.

Related: [[Configuration]] for the `admin_*` / `log_*` keys, [[Billing-and-Usage]] for what the numbers mean, [[Operations]] for backup and retention.

---

## 1. The SPA

Source lives at `internal/admin/web/` — React 18 + Vite + Tailwind, **managed with bun, not npm**. The lockfile is `bun.lock`; `npx` will technically work but nothing in the repo expects it.

```
internal/admin/web/
  src/
    App.tsx                    entry: Login | Dashboard
    StatusApp.tsx              the public /status page
    components/                dashboard, panels, modals, ui primitives
    lib/api.ts                 fetch wrapper + admin-token storage
  vite.config.ts
  dist/                        build output — this is what ships
```

### Build and embed

`internal/admin/admin.go:38` carries the generate directive, and `internal/admin/admin.go:46` the embed:

```go
//go:generate bash -c "cd web && bun install --frozen-lockfile && bun run build"

//go:embed all:web/dist
var webFS embed.FS
```

The Go binary serves `web/dist` through `fs.Sub`. Vite is configured with `base: "./"` (`internal/admin/web/vite.config.ts`) because the panel is mounted under `admin_path`, which the operator chooses — relative asset paths are what let the same bundle work at `/mgmt-console/`, `/ops-panel/`, or anything else.

| Command | What it does |
| --- | --- |
| `make build` | `bun install` + `bun run build`, then `go build -o bin/cpa-claude ./cmd/server` |
| `make web` | SPA only |
| `make web-dev` | Vite dev server on `:5173`, proxying `/mgmt-console/api` → `http://localhost:8317` |
| `make generate` | `go generate ./...`, which runs the same bun build |
| `go build ./...` | Go only — skips the SPA entirely |

`make web-dev` is the hot-reload path: run the Go server normally, run the dev server alongside it, and edit TSX against live backend data. `lib/api.ts` detects `import.meta.env.DEV` and hardcodes the `/mgmt-console` prefix in that mode, since the dev server serves the SPA at `/` while the proxy rule forwards the API prefix.

### The Go-only fallback

`web/dist/` is committed with a `.gitkeep`, so `//go:embed all:web/dist` succeeds on a clean checkout that has never run `make web`. In that state the API works and the panel HTML 404s — deliberate, so backend-only iteration does not require bun on PATH. If `dist/` holds a previous build, `go build ./...` ships that build.

CI removes the ambiguity for releases: `.github/workflows/ci.yml` runs `make web` before `go build ./...`, so the SPA is mandatory in anything tagged.

### Asset caching

`serveAsset` (`internal/admin/admin.go:337`) sets `Cache-Control: public, max-age=31536000, immutable` for everything under `assets/` — those filenames carry a content hash, so a given URL's bytes can never change — and `no-cache` for `index.html`, which has no hash and must stay revalidated or a deploy would be invisible until the browser cache expired. The panel bundle is code-split (`lazy.ts` + dynamic imports), with only React pinned to a named chunk so a routine app change does not invalidate the vendor code.

---

## 2. Auth and routes

There is no session, no cookie, and no user table. The panel authenticates with the single `admin_token` from config.

- The operator pastes the token into the login screen. `login.tsx` stores it in `localStorage` under `cpa.admin.token` and calls one cheap authenticated endpoint to prove it.
- Every subsequent request sends it as `X-Admin-Token` (a `Bearer` `Authorization` header is also accepted).
- `adminAuth()` (`internal/admin/admin.go:392`) compares with `crypto/subtle.ConstantTimeCompare` and returns `401 {"error":"invalid admin token"}` on mismatch.
- If `admin_token` is empty, `Register` logs `admin: disabled` and attaches nothing — the API does not exist.

The mount prefix is `admin_path` (default `/mgmt-console`). Changing it per deployment keeps the panel out of trivial `/admin` scans; it is obscurity, not security, and the token is what actually protects the surface.

Registration order matters: the `/api` group is attached **before** the static catch-all, because gin's radix tree will not accept fixed-path routes underneath a wildcard sibling at the same prefix (`internal/admin/admin.go:261`).

Only the primary endpoint hosts the panel — see [[Architecture-Overview]] for the endpoint/provider split.

### `/api/*` surface

All paths below are relative to `admin_path` and all require the admin token. `{}` in the mutates column means read-only.

| Method | Path | Returns | Mutates |
| --- | --- | --- | --- |
| GET | `/api/summary` | Full panel payload: every credential's health, quota, concurrency, lifetime + 24h + 5h usage, 14-day sparkline, lifetime USD; plus the pricing catalog | — |
| POST | `/api/auths/upload` | Imported credential rows | Writes new credential files into `auth_dir`, adds to the pool |
| PATCH | `/api/auths/:id` | Updated row | Label, group, proxy, base URL, `max_concurrent`, model map, disabled flag, price multiplier |
| POST | `/api/auths/reorder` | ok | API-key selection priority (`order`) |
| DELETE | `/api/auths/:id` | ok | Removes the credential (and its file) |
| POST | `/api/auths/:id/refresh` | Refreshed expiry | Forces an OAuth token refresh |
| POST | `/api/auths/:id/clear-quota` | ok | Clears the quota-exceeded / reset-at state |
| POST | `/api/auths/:id/clear-failure` | ok | Clears a sticky hard failure and the consecutive-failure counter |
| POST | `/api/auths/:id/anthropic-usage` | Anthropic-reported usage snapshot | Caches the probe result on the auth |
| POST | `/api/auths/:id/codex-usage` | ChatGPT `wham/usage` snapshot | Caches the probe result; may mark usage-limit-reached |
| POST | `/api/auths/:id/codex-subscription` | ChatGPT **billing** view — plan, term, renewal, delinquency | Caches on the auth row; never touches credential health |
| POST | `/api/auths/:id/reset-codex-credit` | ok | Resets the tracked Codex credit state |
| POST | `/api/oauth/start` | Authorization URL + PKCE state | Starts a login attempt |
| POST | `/api/oauth/finish` | New credential row | Token exchange; writes a credential file |
| POST | `/api/oauth/session-cookie` | New credential row | Session-cookie login (requires a proxy URL) — see [[Credential-Pool]] |
| POST | `/api/apikeys` | New credential row | Adds an API-key credential |
| GET | `/api/requests` | Paged request log + `Summary` / `ByClient` / `ByModel` / `ByDay` aggregates | — |
| GET | `/api/requests/clients` | Current client-token names offered as filter options (no log scan) | — |
| GET | `/api/requests/hourly` | Up to 168 hourly buckets | — |
| GET | `/api/tokens` | Client tokens with limits, group, workspace | — |
| POST | `/api/tokens` | Created token | Adds a client token |
| PATCH | `/api/tokens/:token` | Updated token | Name, limits, group, enabled |
| DELETE | `/api/tokens/:token` | ok | Removes the token |
| POST | `/api/tokens/:token/reset` | New token value | Rotates the secret **and rewrites the historical client-token mask** across the request log (see §6) |
| POST | `/api/tokens/:token/inherit` | ok | Re-points historical rows of an orphan name at a live token |
| GET | `/api/orphan-tokens` | Names present only in historical logs | — |
| GET | `/api/groups` | Pricing groups | — |
| POST | `/api/groups` | Created group | Adds a pricing group |
| PATCH | `/api/groups/:id` | Updated group | Multiplier, label |
| DELETE | `/api/groups/:id` | ok | Removes the group |
| GET | `/api/orders` | All top-up orders | — |
| POST | `/api/orders/:id/reconcile` | Order state | Re-checks the order with the payment provider, may credit a wallet |
| GET | `/api/wallet/:token` | Wallet balance + ledger for one token | — |
| GET | `/api/workspaces` | Workspaces with member counts and pool balance | — |
| POST | `/api/workspaces` | Created workspace | Creates it, assigns the group admin, optionally seeds pool credit |
| PATCH | `/api/workspaces/:id` | Updated workspace | Caps, label, balance adjustment |
| GET | `/api/workspaces/:id/members` | Members and their per-member caps | — |
| GET | `/api/invoices` | Invoice requests | — |
| POST | `/api/invoices/:id/issue` | Issued invoice | Stores the uploaded PDF, marks issued, emails the requester |
| POST | `/api/invoices/:id/reject` | Rejected invoice | Marks rejected with a reason |
| GET | `/api/invoices/:id/download` | The stored PDF | — |
| GET | `/api/inbox` | Inbound emails (list, filterable) | — |
| GET | `/api/inbox/:id` | One message | Marks it read |
| DELETE | `/api/inbox/:id` | ok | Deletes the message |
| GET | `/api/inbox/:id/attachments/:aid` | One attachment | — |

The SaaS-flavoured routes (`/api/groups`, `/api/orders`, `/api/wallet`, `/api/workspaces`, `/api/invoices`, `/api/inbox`) return `503 {"error":"saas billing disabled"}` when the wallet DB is not wired, rather than disappearing — the panel renders those tabs as empty instead of breaking.

Static routes: `GET admin_path` → 302 to `admin_path/`, `GET admin_path/` → `index.html`, `GET admin_path/assets/*filepath` → hashed bundle chunks.

### The two Codex probes answer different questions

Both are manual, button-triggered, and neither may touch credential health on
failure — a probe that fails must not take a working credential out of the pool.

| Probe | Upstream | Answers |
| --- | --- | --- |
| `codex-usage` | `wham/usage` | How much quota is left in the current window, minute to minute |
| `codex-subscription` | `/backend-api/subscriptions` + `accounts/check` | What plan was bought, when the term started, whether it renews, and whether the account is **delinquent** |

Only the second can see delinquency, and that is the reason it exists. A
delinquent account keeps serving traffic normally until its grace period ends
and then stops dead — no quota reading and no health signal moves beforehand,
so without this probe the first symptom is an outage. `FetchCodexSubscription`
merges two independent upstream calls and treats **partial success as success**,
since neither endpoint is a superset of the other and either alone is worth
rendering.

Three implementation facts worth keeping straight:

- **The derived answers are computed server-side.** `plan`, `free`, `at_risk`
  and the deadlines are decided in `newCodexSubscriptionView` from cc-core's
  helpers and shipped to the SPA already resolved. Re-deriving them in
  TypeScript is how the panel and the server start disagreeing about whether an
  account is paid: "is it free" has two independent upstream sources (a gratis
  flag *and* a 100%-off promo), and "is it at risk" has to choose between
  grace-period end and term end.
- **The view rides on the auth row** (`codex_subscription`), not only on the
  probe response, so a card renders a known billing risk on page load rather
  than only after someone clicks. But like `CodexUsage` it is **in-memory
  only** — nil after a restart until something probes again. There is no
  scheduled refresh; the button is the only trigger.
- **Billing requests are presented as a browser XHR** (browser UA + `Sec-*`
  headers), unlike `wham/usage` which mirrors the Codex CLI. Leaving
  `User-Agent` unset is not neutral: Go substitutes `Go-http-client/…`, which
  on an OAuth subscription account is the loudest third-party tell there is.

See [[Codex Path|Codex-Path]] for how these credentials are used in the request
path, and [[Operations]] for the delinquency entry in the troubleshooting table.

### The public `/status` page

`RegisterStatus` (`internal/admin/status.go:22`) mounts an unauthenticated page on the primary endpoint from the same embedded bundle (`StatusApp.tsx`).

| Method | Path | Returns |
| --- | --- | --- |
| GET | `/status/` | The status SPA shell |
| GET | `/status/assets/*filepath` | Bundle chunks |
| GET | `/status/api/overview` | Pool-wide 24h requests / cost / errors, redacted |
| GET | `/status/api/monitor` | Per-provider live capacity + persisted uptime-probe history (90-day rollups + 24h timeline) |
| GET | `/status/api/dashboard` | Hourly buckets for the public charts |
| POST | `/status/api/query` | Per-token usage lookup — the caller must present the **full** client token as proof of ownership; up to 20 tokens per call, deduped |
| POST | `/status/api/history` | Paged request history for one token, same ownership rule |

Nothing here exposes emails, full tokens, credential labels of other accounts, or file paths. The status aggregates use a longer cache TTL (`statusCacheTTL = 60s`, `internal/admin/admin.go:133`) than the panel's 15s, deliberately: the page is public and polls on a timer, so a minute of staleness is invisible while every miss costs real work.

---

## 3. Request-log storage

The proxy appends one JSON line per request to `log_dir/requests-YYYY-MM-DD.jsonl`. Every number the panel renders is an aggregate over those lines. At roughly a million records a full-archive pass costs about 20 seconds of pure `json.Unmarshal` — disk is irrelevant, the files are in page cache — and the panel polls on a timer, so those scans compete with live proxy traffic for the box's cores.

`requestlog.OpenStore(dir)` (cc-core `requestlog/store.go:145`) builds `requests.db` **beside** the JSONL in the same directory and registers itself in a package-level table keyed by cleaned directory path. Query helpers take only a directory (`Filter.Dir`) and look the store up themselves, so no handle has to be threaded through ~20 call sites. The invariant that makes that safe: at most one `Store` per directory, opened at startup, closed at shutdown.

`listLogFiles` only matches `requests-*.jsonl`, so the database and its `-wal` / `-shm` siblings are invisible to the scanning path.

### Wiring order in `cmd/server/main.go`

```mermaid
flowchart TD
    A["cfg.DisplayLocation()"] --> B["requestlog.SetBucketLocation(loc)<br/>main.go:75"]
    B --> C["requestlog.OpenStore(logDir)<br/>main.go:147"]
    C --> D["requestlog.OpenWithOptions(logDir, ...)<br/>main.go:156"]
    D --> E["server.New(...) — admin handler gets the Writer"]
```

Two constraints, both load-bearing:

**The index must open after `SetBucketLocation`.** Day labels are materialized into the row at ingest time. `req` carries two of them: `day`, the UTC day matching the source filename, and `bday`, the same instant rendered in the operator's display zone (default `Asia/Shanghai`) — which is what `ByDay` and the hourly charts label with. Keeping both avoids doing timezone math in SQL, where Go's zone rules and DST are not available. `OpenStore` calls `reconcileBucketLocation` (`requestlog/store.go:519`), which compares the zone against the `bucket_loc` row in `meta`; a change drops `req`, `agg_cube` and `ingest` and rebuilds from the untouched JSONL. If the index opened first, it would reconcile against the *default* zone, materialize `bday` in it, and then the zone would be set out from under it — every day label wrong, with no signal to trigger a rebuild. `cmd/server/export_cmd.go:51` repeats the `SetBucketLocation` call for exactly this reason: the export has to agree with the running server about what the zone is.

**The index must open before the writer.** With `log_jsonl_disabled: true` the index is the only place a record can go, and `OpenWithOptions` refuses to start without one (`requestlog/requestlog.go:191`). With the archive on the ordering still matters for a softer reason: `flushDB` looks the store up per batch, so a writer that starts first simply drops its early batches on the floor and waits for the scanner to re-read them from the file — correct, but pointlessly so.

While the archive is on, the index is derived state and a failure to open it is logged and ignored — the query paths fall back to scanning JSONL (`cmd/server/main.go:147`). `log_index_disabled: true` skips it entirely.

### Schema

Three migrations, append-only (`requestlog/store.go:303`; never reorder or rewrite an entry, only append). Current `user_version` is 3.

| Table | Purpose |
| --- | --- |
| `req` | One row per JSONL line. `ts` is unix nanoseconds — integer ordering and range predicates, and enough resolution to round-trip a timestamp exactly. Carries the four token counters, `cost_usd` / `billed_usd` / `multiplier`, `status`, `duration_ms`, `error`, `attempt_only`, `user_id`, `audit`, plus `src_file` / `src_off` |
| `agg_cube` | Pre-summed counters keyed on every low-cardinality dimension at once |
| `ingest` | Per-source-file bookkeeping: `size`, `mtime_ns`, `offset`, `rows` — the three ways a file can change under the scanner (append, truncate, in-place rewrite) |
| `meta` | Key/value; currently just `bucket_loc` |

Migration 2 is worth knowing about because it is the shape most easily broken by a later change. The v1 indexes were keyed on the filter column plus `ts` alone, which left two holes on real data:

- The entry page orders by `(ts DESC, id DESC)` for stable paging, and an index on `ts` alone cannot satisfy a two-column sort. SQLite fell back to `SCAN req` + `TEMP B-TREE`, sorting every row to return 50 of them — 3.7s for what should be an index seek.
- `Model` and `Client` are compared `COLLATE NOCASE`, mirroring the scanning path's `strings.EqualFold`. A BINARY-collated index is unusable for a NOCASE comparison, so those filters scanned too.

Every predicate also carries `attempt_only = 0`, so the indexes are partial on it — smaller, and SQLite can still prove they apply.

```sql
CREATE INDEX idx_req_ts     ON req(ts DESC, id DESC)                        WHERE attempt_only = 0;
CREATE INDEX idx_req_model  ON req(model COLLATE NOCASE, ts DESC, id DESC)  WHERE attempt_only = 0;
CREATE INDEX idx_req_client ON req(client COLLATE NOCASE, ts DESC, id DESC) WHERE attempt_only = 0;
-- plus idx_req_auth, idx_req_ct, idx_req_user in the same shape
```

`synchronous=NORMAL` (not `FULL`, as the wallet DB uses) is licensed by the index being derived: a power cut that loses the last commit costs a re-scan of one day's tail, not money. That trade changes under archive-off mode — see §6.

### Backfill and catch-up

`loop()` (`requestlog/store.go:235`) does one full pass over the directory, then flips `ready`. Until `ready`, `indexFor(dir)` returns nil and every query takes the JSONL path it always did — a cold index costs nothing and gains nothing. Backfill is throttled to roughly half a core (`backfillBatch = 5000`, `backfillPause = 15ms`) so the first run over a large archive does not starve the proxy sharing the box. After that, a 5s ticker folds in new records, and queries additionally trigger an on-demand catch-up throttled to at most one tail scan per second.

---

## 4. Where an aggregate comes from

```mermaid
flowchart TD
    Q["Query(f)"] --> R{"index open<br/>and ready?"}
    R -->|no| S["scan JSONL<br/>(the old path)"]
    R -->|yes| P["entry page:<br/>SELECT ... FROM req<br/>ORDER BY ts DESC, id DESC"]
    P --> PO{"f.PageOnly?"}
    PO -->|yes| DONE["return page only"]
    PO -->|no| C{"cubeEligible(f)?<br/>= no time bound at all"}
    C -->|yes| CU["GROUP BY over agg_cube<br/>Summary / ByClient / ByModel / ByDay"]
    C -->|no| RQ["materialized CTE over req,<br/>grouped four ways in one pass"]
```

`agg_cube` (migration 3) carries every low-cardinality dimension in one primary key:

```
PRIMARY KEY (day, bday, model, client, client_token, provider, auth_id, status, user_id)
```

Because the panel only ever filters on columns that are in that key, **any** such filter is answered by grouping the cube — `Summary`, `ByModel`, `ByClient`, `ByDay`, for any combination of model, client, provider, auth and status. On a 984k-record production archive the cube is 10,382 rows, about 199 on the busiest day: a 95× reduction, and four groupings over it are microseconds.

`errors` is a stored counter rather than a predicate on `status`, because a row can carry an error string with a 2xx status — a stream that died after headers — and those must still count as errors.

### What still scans rows

Two things, and the boundary is drawn conservatively on purpose.

**Sub-day time bounds.** `Filter` compares exact timestamps; the cube's finest time grain is a day. `cubeEligible` (`requestlog/store_query.go:168`) is simply `f.From.IsZero() && f.To.IsZero()` — *any* bound at all disqualifies the query. Trying to detect the cases where a bound happens to land on a day boundary would depend on the caller's zone and would be wrong the moment that assumption broke, so those go to `req`, where the `day` column prunes the range anyway.

**The entry page itself.** A page of raw records is not something a rollup can produce. `idx_req_ts` covers it as an index seek.

When a query does fall to `req`, `aggregatesFromReq` (`requestlog/store_query.go:266`) materializes the filtered slice once and groups it four ways in a single statement rather than issuing one grouped query per dimension. The filter indexes cover the predicate but not the eleven counter columns, so every matching row is a separate table lookup — on production data a filter matching 116k rows cost 0.54s per dimension, i.e. ~3.9s for four passes doing the same work. Materializing once costs 0.57s total. `MATERIALIZED` is written explicitly rather than left to the planner: SQLite may inline a CTE referenced more than once, which would silently restore the four passes the CTE exists to avoid.

### Why this replaced `agg_day`

The first version of the rollup, `agg_day`, pre-summed **one grouping at a time** — `kind` ∈ `total | auth | model | client | day`, with `dim` the key within it. About 120 rows per day, which made unfiltered lifetime aggregates cheap. But it could only ever serve *unfiltered* queries: anything with a predicate fell through to `req`. Measured on the same 984k-row archive, `?model=claude-opus-4-7` (116k matching rows) still cost ~2.9s. Since the panel's pricing view is *made* of filtered queries, the rollup helped exactly the case nobody was waiting on. Migration 3 drops `agg_day` and replaces it with the cube.

### Measured before / after

On the production archive (≈980k records, ≈434MB of JSONL):

| Endpoint | Before | After |
| --- | --- | --- |
| `/api/summary` | 15–18s | tens of ms |
| pricing panel's unfiltered `/api/requests?limit=1` | ~30s | tens of ms |

The 30s number is the more instructive one: the response cache TTL is 15s (`requestsCacheTTL`, `internal/admin/admin.go:126`), so the scan outlived its own cache entry. Every load was a cold miss, forever — a cache that could never be hit.

### The failure mode to watch for

**A query that silently stops using the index and falls back to a full scan.** Nothing errors when this happens. `indexFor` returns nil for a store that is absent, not ready, or was never opened, and `Query`/`AggregateByAuth`/`AggregateHourly` quietly take the JSONL path. Inside the index, `cubeEligible` returning false silently downgrades a cube lookup to a `req` pass; a new `Filter` field that the cube cannot express, a collation mismatch on a new indexed column, or a CTE the planner decides to inline all produce correct numbers, slowly. The symptom is always the same — the panel gets slow again — so treat a multi-second aggregate as a regression to bisect, not as normal load.

---

## 5. Dual write and idempotency

The writer does not wait for the scanner to re-read what it just wrote. `Writer.loop` (`requestlog/requestlog.go:265`) accumulates `pendingRow{rec, file, off}` and flushes them into `req` in one transaction per batch (`dbBatch = 500`, plus a 5s ticker to bound latency on a quiet stream). So there are two producers writing the same rows: the writer, immediately, and the scanner, on its next catch-up.

They are made idempotent by provenance:

```sql
ALTER TABLE req ADD COLUMN src_file TEXT    NOT NULL DEFAULT '';
ALTER TABLE req ADD COLUMN src_off  INTEGER NOT NULL DEFAULT -1;

CREATE UNIQUE INDEX idx_req_src ON req(src_file, src_off) WHERE src_off >= 0;
```

`src_off` is the **byte offset the line was written at**. The writer hands the index the same `(file, offset)` pair the scanner would later derive from reading the file, and the unique index turns whichever offers the line second into a no-op. Rows indexed before migration 3 have no known offset and default to `-1`; the index is partial on `src_off >= 0` so those legacy rows are simply not deduplicated against — safe, because their files are fully consumed and are only ever re-read after a `dropDay`.

**Why that makes a crash safe.** While the archive is on, everything the writer failed to insert — a dropped batch, an aborted transaction, a process killed between the file write and the flush — is still sitting in the JSONL file and gets re-read on the next catch-up. `appendRows` reports its errors rather than swallowing them, but a reported error is recoverable: the fallback path repairs it. That is also what licenses `synchronous=NORMAL`.

**Why the offset must resume from the file's length.** `writeRecord` (`requestlog/requestlog.go:363`) opens the day file `O_APPEND`, which hides the write position, so `curOff` is tracked in the Writer. On open it is seeded from `fi.Size()`:

```go
off := int64(0)
if fi, err := f.Stat(); err == nil {
    off = fi.Size()
}
```

A restart in the middle of a day appends to an existing file. An offset restarting at zero would claim `(requests-2026-08-07.jsonl, 0)` for a record that actually lives thousands of bytes in — colliding with a row the previous run already indexed. The unique index would reject the insert (correct behaviour, wrong record silently missing), or the scanner would later insert the real line at offset 0 and the two would disagree about what that byte position holds. Seeding from the file length keeps the pair meaningful.

A short write is handled by refusing to produce a row at all: the torn line is skipped by the scanner, and the index is never handed a row claiming to live at an offset that holds garbage.

An illustrative row (synthetic):

```json
{"ts":"2026-08-07T09:15:00.123456789+08:00","client":"example-client","client_token":"sk-…abcd",
 "provider":"anthropic","auth_id":"oauth:example","model":"claude-sonnet-4-5",
 "input":1200,"output":340,"cache_read":8000,"cache_create":0,
 "cost_usd":0.0182,"billed_usd":0.0146,"multiplier":0.8,
 "status":200,"duration_ms":4210,"stream":true,"path":"/v1/messages"}
```

---

## 6. Archive-off mode (`log_jsonl_disabled`)

```yaml
log_dir: ./logs
log_jsonl_disabled: true    # off by default
```

This stops writing `requests-*.jsonl` entirely and makes `requests.db` the only copy. `config.Load` refuses the pair `log_jsonl_disabled: true` + `log_index_disabled: true` (`internal/config/config.go:379`), and `OpenWithOptions` refuses to start when the archive is off and no index is open for the directory.

Nothing about the schema or the write path changes shape in this mode. What changes is the *consequence* of a failed write, and four operational facts follow from it.

> **Operator warning.** `requests.db` is **not** in the backup manifest (`cmd/server/backup_cmd.go:196` — the manifest covers `config.yaml`, `auths/`, `tokens.json`, `state.json`, `monitor.json`, `secrets/`, and a VACUUM'd `saas.db`). Turning the archive off therefore puts your entire request history in exactly one place, on one disk, with no off-host copy. Know that before you flip it.

1. **A dropped batch is a lost record.** With the archive on, `flushDB` failing is temporary and self-repairing. With it off there is nothing to re-read from, so the writer counts the batch in `Dropped()` and logs an error. `Writer.Dropped()` becomes a metric worth alerting on.
2. **`cpa-claude export-requests` is the way back.** `--from`/`--to` are inclusive `YYYY-MM-DD` UTC labels, `--out` defaults to stdout, and the output is the identical line format — an exported file can simply be dropped back into a log directory. It opens the index **read-only** via `OpenStoreForRead` (`requestlog/store_write.go:225`), deliberately: the read-write `OpenStore` would start a second ingest loop competing with the running server's. It also refuses a schema version the binary does not know, rather than reading a newer schema through older query code and returning a silently partial answer.
3. **Retention becomes a DELETE.** With the archive on, the scanner drops a day when its file disappears. With it off there is no file whose absence could signal expiry, so `pruneBefore` (`requestlog/store_write.go:99`) is the only thing enforcing `log_retention_days`: `DELETE FROM req/agg_cube WHERE day < cutoff`, then `PRAGMA incremental_vacuum` — which is what actually returns the pages. Without the vacuum a pruned database keeps its size and merely accumulates free pages, which is why the DSN sets `auto_vacuum(INCREMENTAL)`.
4. **The client-mask rewrite becomes a single UPDATE.** Rotating a client token has to re-point historical rows at the new mask. With the archive on, each rotated JSONL file is rewritten via temp file + atomic rename, *and* the index is fixed with one `UPDATE req SET client_token = ?` plus a cube rebuild for the affected days — because otherwise changing one field would cost a re-parse of the entire archive (the scanner treats any size/mtime drift on a rotated file as tampering). `reconcileIngestStats` accepts the new mtimes to suppress that, which is only sound because masks are fixed width and the rewrite preserves byte offsets; when a file's size *did* change, the offsets are meaningless and that day is dropped and re-read instead of trusted. With the archive off there are no files, so the UPDATE is the whole operation.

---

## 7. Two admin-layer performance traps

These are documented as *why the code looks like this*, because both are easy to reintroduce.

### The summary memo must not hold its mutex across the aggregate

`cachedByAuth` (`internal/admin/admin.go:187`) memoizes one `AggregateByAuth` window — `lifetime` and a rolling `24h`, both rendered by `/api/summary`. The correct shape releases the lock before running the aggregate, reacquires it to store the result, and collapses concurrent misses through `singleflight`:

```go
h.lifetimeMu.Lock()
if ent, ok := h.byAuthCache[key]; ok && time.Since(ent.at) < lifetimeCacheTTL { … }
h.lifetimeMu.Unlock()

v, err, _ := h.byAuthSF.Do(key, func() (any, error) {
    // re-check under singleflight, then run the aggregate with no lock held
})
```

It held the mutex across the aggregate call until the panel was profiled. The effect was the opposite of caching: a second caller arriving during the first one's scan waited out the entire scan on the mutex and then ran its own, turning one 17s aggregate into 17s + 18s served serially. The `24h` window had no cache at all and re-scanned on every poll. A stale entry is preferred to an error, so a transient failure keeps rendering the last known totals.

The same shape is used by `cachedQueryShared` (`internal/admin/admin.go:1521`) for `/api/requests`, and it matters most for the anonymous `/status` endpoints: N visitors polling on timers must not mean N simultaneous passes over the archive.

### The SPA must issue exactly one summary per load

`App.tsx` used to fire `/api/summary` purely as a stale-token probe, concurrently with `Dashboard`'s own `refresh()` — which is the same call. Every page load paid for the most expensive endpoint twice. Two changes fixed it, both trivial:

- `App.tsx` does no probe at all. `Dashboard` already handles `ApiError` with `status === 401` by clearing the token and dropping back to `Login`, so the probe was redundant on top of being expensive.
- `login.tsx` verifies the pasted token against a cheap authenticated endpoint (`/api/workspaces`) instead of `/api/summary`. Signing in no longer waits on work the dashboard is about to redo anyway.

The generalisable rule: `/api/summary` aggregates the whole credential pool and the whole request log. Anything that only needs to know *whether the token is valid* should ask something cheap.
