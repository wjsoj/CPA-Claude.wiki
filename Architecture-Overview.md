# Architecture Overview

CPA-Claude is one Go process that fans client requests across a pool of upstream Anthropic and OpenAI credentials. It listens on **two independent HTTP endpoints**, each bound to one provider, and shares everything below the HTTP layer — credential pool, usage ledger, pricing, client tokens, request log, rate limiters.

Most of the interesting machinery is *not* in this repository. It lives in the external module `github.com/wjsoj/cc-core` (pinned at **v0.8.65** in `go.mod`). Read [The cc-core boundary](#the-cc-core-boundary) before going looking for a credential pool under `internal/`.

Related pages: [[Quick-Start]] · [[Configuration]] · [[Credential-Pool]] · [[Anthropic-Forward-Path]] · [[Codex-Path]] · [[Admin-Panel]] · [[Billing-and-Usage]] · [[Operations]]

---

## 1. The endpoint × provider matrix

`internal/server/server.go:97` (`New`) builds **N gin engines — one per enabled endpoint**. Each endpoint is an `endpoint{name, provider, http, primary}` (`internal/server/server.go:33`) wrapping its own `http.Server`. An endpoint is live when `port > 0 && !disabled` (`internal/config/config.go:61`).

| Endpoint | Provider constant | Default port | Default state | Builder |
|---|---|---|---|---|
| `claude` | `auth.ProviderAnthropic` | 8317 | enabled | `buildClaudeEngine` (`internal/server/server.go:308`) |
| `codex` | `auth.ProviderOpenAI` | 8318 | **disabled** (`internal/config/config.go:396`) | `buildCodexEngine` (`internal/server/server.go:336`) |

`pickPrimary` (`internal/server/server.go:218`) selects the **primary** endpoint: Claude if enabled, otherwise Codex. Only the primary mounts the admin panel, the public status SPA, and the SaaS billing routes. `Start` (`:252`) launches every endpoint in its own goroutine and blocks until all return.

### Routes per engine

Both engines run the same middleware chain: `gin.Recovery()` → `loggingMiddleware(tag)` → `corsMiddleware()`.

**Claude engine** (`internal/server/server.go:308`)

| Method | Path | Auth | Handler |
|---|---|---|---|
| GET | `/healthz` | none | inline |
| POST | `/v1/messages` | `clientAuth` | `handleMessages` |
| POST | `/v1/messages/count_tokens` | `clientAuth` | `handleCountTokens` |
| GET | `/status.json` | `clientAuth` | `handleStatus` |

**Codex engine** (`internal/server/server.go:336`)

| Method | Path | Auth | Handler |
|---|---|---|---|
| GET | `/healthz` | none | inline |
| POST | `/v1/chat/completions` | `clientAuth` | `handleCodexChatCompletions` |
| POST | `/v1/responses` | `clientAuth` | `handleCodexResponses` |
| POST | `/v1/responses/compact` | `clientAuth` | `handleCodexResponsesCompact` |
| GET | `/v1/models` | `clientAuth` | `handleCodexModels` |
| GET | `/v1/responses` (Upgrade: websocket) | `clientAuth` | `handleCodexResponsesWS` — only when `codex_ws.enabled` |

**Primary endpoint only** — mounted on whichever engine won `pickPrimary`:

| Group | Registered by | Notes |
|---|---|---|
| `/status`, `/status/`, `/status/assets/*`, `/status/api/{overview,monitor,dashboard}`, `POST /status/api/{query,history}` | `adminH.RegisterStatus` (`internal/admin/status.go:22`) | public uptime SPA + its JSON API |
| `{admin_path}/`, `{admin_path}/assets/*`, `{admin_path}/api/*` | `adminH.Register` (`internal/admin/admin.go:245`) | admin SPA + ~40 admin API routes, gated by `adminAuth`; disabled entirely when `admin_token` is unset. See [[Admin-Panel]] |
| `/api/wallet/*`, `/api/team/*`, `/api/webhooks/*` | `s.mountBillingRoutes` (`internal/server/saas_billing.go:55`) | only when SaaS billing is enabled. See [[Billing-and-Usage]] |

> The default admin mount prefix is not `/admin` — it is set by `admin_path` in config and normalized at `internal/config/config.go:502`. Changing it per deployment keeps the panel off trivial scans.

---

## 2. Request lifecycle

Both providers enter the **same** dispatcher: `forward(c, provider, path)` at `internal/server/proxy.go:58`. The handlers are one-liners that pick the provider and the upstream path (`proxy.go:45`, `codex_proxy.go:34-49`). The provider split only reappears inside the failover loop, where `forwardWithFailover` dispatches on the *acquired credential's* provider (`internal/server/proxy.go:346`).

```mermaid
flowchart TD
    A["client request"] --> B["gin.Recovery / loggingMiddleware / corsMiddleware"]
    B --> C["clientAuth — server.go:390<br/>Bearer or x-api-key → clienttoken.Store.Lookup<br/>fails closed"]
    C --> D["handleMessages / handleCodexResponses / ..."]
    D --> E["forward() — proxy.go:58"]

    E --> E1["read body, peek model+stream"]
    E1 --> E2["clientSlotID(c) — X-Claude-Code-Session-Id or Session_id"]
    E2 --> E3["clientguard.Inspect — Anthropic endpoint only, opt-in"]
    E3 --> E4["token provider gate — Token.AllowsProvider"]
    E4 --> E5["SaaS balance pre-check — saasBilling.PrecheckBalance"]
    E5 --> E6["route feasibility — pool.HasAPIKeyFor for /v1/chat/completions"]
    E6 --> E7["RPM gate — rpm.Allow(provider|token)"]
    E7 --> E8["concurrency gate — inflight.Begin(provider|token)"]

    E8 --> F["forwardWithFailover() — proxy.go:284<br/>loop, maxAttempts=12"]
    F --> G["pool.AcquireWithOptions(ctx, provider, token, group, model, slotID, {ExcludeIDs, AllowAPIKeyFallback})"]
    G -->|nil| H["replay withheld error, else poolUnavailable() → 503 + Retry-After"]
    G -->|auth| I{"NormalizeProvider(a.Provider)"}

    I -->|anthropic| J["doForward — proxy.go:546 (OAuth)<br/>doForwardAnthropicAPIKey — proxy.go:1106"]
    I -->|openai| K["doForwardCodex — codex_proxy.go:163<br/>→ doForwardCodexOAuth — codex_oauth_proxy.go:36"]

    J --> J1["sidecar.Notify · mimicry body+headers · thinkingsig sanitize"]
    J1 --> L["upstream HTTP (uTLS Chrome transport, optional per-cred proxy)"]
    K --> L
    L --> M["maybeDecompressResponse → streamSSE / streamSSEOpenAI / JSON"]
    M --> N["usage.Record + pricing + SaaS settle + reqLog.Log"]
    N --> O["pool.Release(provider, token, slotID)"]

    J -->|retry| F
    K -->|retry| F
```

### `/v1/messages` — the Anthropic path

| Step | Function | File |
|---|---|---|
| Route | `handleMessages` | `internal/server/proxy.go:45` |
| Gates | `forward` | `internal/server/proxy.go:58` |
| Failover loop | `forwardWithFailover` | `internal/server/proxy.go:284` |
| OAuth attempt | `doForward` | `internal/server/proxy.go:546` |
| API-key attempt | `doForwardAnthropicAPIKey` | `internal/server/proxy.go:1106` |
| Fingerprint headers | `applyAnthropicHeaders` → `mimicry.ApplyClaudeCodeHeaders` | `internal/server/proxy.go:1451` |
| Response validation | `classifyUpstreamStatus`, `validateAnthropicResponse` | `internal/server/upstream_health.go:67,112` |
| SSE relay + usage | `streamSSE`, `mergeSSEUsage`, `recordSubUsage` | `internal/server/proxy.go:1480,1712,1635` |
| Exhaustion | `poolUnavailable`, `replayDeferred` | `internal/server/proxy.go:402,519` |

Detail lives in [[Anthropic-Forward-Path]].

### `/v1/chat/completions` — the Codex path

Identical up to `forwardWithFailover`, then:

| Step | Function | File |
|---|---|---|
| Route | `handleCodexChatCompletions` | `internal/server/codex_proxy.go:34` |
| Attempt (API key → `api.openai.com`) | `doForwardCodex` | `internal/server/codex_proxy.go:163` |
| Attempt (OAuth → ChatGPT backend) | `doForwardCodexOAuth` | `internal/server/codex_oauth_proxy.go:36` |
| SSE relay + usage | `streamSSEOpenAI`, `extractOpenAIUsageFromJSON` | `internal/server/codex_proxy.go:487,549` |
| Capacity / reset parsing | `isCodexCapacityError`, `parseCodexResetAt`, `reportCodexAPIKeyFault` | `codex_oauth_proxy.go:578,589`, `codex_proxy.go:424` |

`/v1/chat/completions` has a fail-fast guard at `internal/server/proxy.go:181`: Codex **OAuth** credentials only speak `/v1/responses`, so if no API-key credential can serve the model the client gets a specific 400 instead of cycling every credential into a misleading 503.

The WebSocket ingress (`GET /v1/responses` with `Upgrade`) bypasses `forward()` entirely — `handleCodexResponsesWS` (`internal/server/codex_ws.go:77`) does its own gating, acquisition and per-turn billing. See [[Codex-Path]].

---

## 3. The cc-core boundary

**There is no `internal/auth/` directory in this repository.** When code or docs say `auth.Pool`, `auth.Auth`, `usage.Store`, `pricing.Catalog`, `clienttoken.Store`, `requestlog.Writer`, `mimicry.*` or `sidecar.Manager`, the type lives in **cc-core**. `internal/` holds the HTTP layer, config, admin UI, SaaS billing, and the provider-specific request shaping — nothing else.

| Concern | Owner | Local glue |
|---|---|---|
| Credential pool, health, sticky sessions | `cc-core/auth` (`pool.go`, `retry.go`, `hostprofile.go`) | `internal/server/proxy.go`, `codex_proxy.go` |
| Anthropic OAuth login + refresh, session-cookie login | `cc-core/auth` (`login.go`, `login_session.go`, `login_probes.go`) | `internal/admin/admin.go` handlers only |
| Codex JWT / plan catalog / refresh / usage | `cc-core/auth` (`codex_jwt.go`, `codex_models.go`, `codex_refresh.go`, `codex_usage.go`) | `internal/codexquota/refresher.go` |
| Usage ledger + dedup + billing guard | `cc-core/usage` | `internal/server/proxy.go` |
| Pricing catalog | `cc-core/pricing` | `pricing.NewCatalog(cfg.Pricing)` at `server.go:99` |
| Client tokens | `cc-core/clienttoken` | `clientAuth` at `server.go:390` |
| Request log + SQLite index | `cc-core/requestlog` | `cmd/server/main.go:146-167`, `internal/admin` |
| Rate limiting (RPM + concurrency) | `cc-core/ratelimit` | `Server.rpm`, `Server.inflight` |
| Claude Code fingerprint / body mimicry | `cc-core/mimicry` | `applyAnthropicHeaders` at `proxy.go:1451` |
| Sidecar auxiliary traffic | `cc-core/sidecar` | `Server.sidecar`, `ccsidecar.New` at `server.go:107` |
| Thinking-signature handling | `cc-core/thinkingsig` | `Server.switchTracker` |
| Advisor sub-call usage | `cc-core/advisor` | `recordSubUsage` at `proxy.go:1635` |
| SSE relay / decompression primitives | `cc-core/stream` | `streamSSE`, `maybeDecompressResponse` |
| Codex WebSocket upstream transport | `cc-core/codexws` | `internal/server/codex_ws.go` |
| Ingress client filter | `cc-core/clientguard` | `Server.guard`, opt-in |
| Off-host encrypted backup | `cc-core/backup` | `cmd/server/backup_cmd.go`, `internal/config/backup.go` |
| Capture archive (fingerprint ground truth) | `cc-core/crack` | — |
| HTTP endpoints, gating, failover loop | — | `internal/server` |
| Config parsing + defaults | — | `internal/config` |
| Admin panel + status SPA | — | `internal/admin` |
| Wallet / orders / invoices / workspaces | — | `internal/saas` |

### Where a change should land

This repo is one of **two sibling forks** consuming cc-core; the other is `hypitoken` (its Go module is also named `CPA-Claude`, which trips up grep). The rule:

| Change touches… | Land it in |
|---|---|
| Fingerprint, mimicry, sidecar, pool/health, OAuth, pricing, request log, usage ledger | **cc-core**, tag a release, then bump `go.mod` in *both* forks |
| Endpoint routing, gates, provider request shaping, admin UI, SaaS layer | this repo (and port to the sibling if it applies there) |
| Capture archive / CC version target | cc-core `crack/` + the constants in `cc-core/mimicry` and `cc-core/sidecar` |

Bumping the Claude Code version target moves several constants together (`CLICurrentVersion`, the User-Agent, the beta list, and the `cc_version=` baked into the request body). They are all in `cc-core/mimicry/fingerprint.go` — currently pinned at **2.1.220**.

---

## 4. Package map

Verified against the tree, not the docs.

### `cmd/`

| Path | What lives here |
|---|---|
| `cmd/server/main.go` | Entry point, subcommand dispatch, wiring order, background goroutine launch, graceful shutdown |
| `cmd/server/backup_cmd.go` | `backup` / `restore` subcommands (encrypted off-host archive via `cc-core/backup`) |
| `cmd/server/export_cmd.go` | `export-requests --from --to` — dumps the SQLite index back to `.jsonl` |

### `internal/`

| Path | What lives here |
|---|---|
| `internal/server/` | The proxy itself: engine construction, middleware, gates, failover loop, Anthropic + Codex forward paths, Codex WS ingress, upstream health classification, SaaS billing adapter |
| `internal/admin/` | Admin API handlers + the embedded React SPA (`web/`, built to `web/dist/` and `//go:embed`ed), public status routes, invoice + inbox + SaaS admin handlers |
| `internal/admin/web/` | React 18 + Vite + Tailwind source. **bun, not npm** — lockfile is `bun.lock` |
| `internal/config/` | YAML config struct, defaults/normalization (`config.go`), backup config (`backup.go`) |
| `internal/logging/` | logrus setup from `log_level` |
| `internal/monitor/` | Public `/status` uptime widget: passive pool-capacity signal + low-frequency end-to-end self-probe per provider |
| `internal/codexquota/` | Background refresher that mirrors official Codex account quota into scheduler health |
| `internal/saas/db/` | SQLite store: wallet, orders, groups, workspaces, invoices, inbox, migrations |
| `internal/saas/billing/` | Wallet/payment/team/invoice HTTP handlers, exchange-rate refresher, Z-Pay gateway |
| `internal/saas/resend/` | Resend email client + inbound webhook parsing |

### Repo root

| Path | What lives here |
|---|---|
| `crack/scripts/redaction_map.json` | Sole leftover of the old local capture archive; the archive itself now lives in `cc-core/crack/` |
| `config.example.yaml` | Annotated reference config — see [[Configuration]] |
| `install.sh`, `Makefile` | Release install + build targets (`make build` needs `bun` on PATH) |

---

## 5. Shared vs per-provider state

Everything below the HTTP layer is constructed **once** and injected into every engine. The `Server` struct (`internal/server/server.go:40`) holds:

| Field | Type | Shared across engines? |
|---|---|---|
| `pool` | `*auth.Pool` (cc-core) | yes — one fleet, filtered per provider at `Acquire` time |
| `usage` | `*usage.Store` | yes |
| `pricing` | `*pricing.Catalog` | yes |
| `tokens` | `*clienttoken.Store` | yes — one token can be used on both endpoints |
| `reqLog` | `*requestlog.Writer` | yes |
| `inflight` | `ratelimit.Concurrency` | yes (the map), but **keyed per provider** |
| `rpm` | `ratelimit.RPM` | yes (the map), but **keyed per provider** |
| `sidecar` | `*ccsidecar.Manager` | yes — Anthropic-only in practice |
| `switchTracker` | `*thinkingsig.SwitchTracker` | yes |
| `saas`, `saasDB`, `billing`, `invoice`, `inbox` | local | yes; nil when SaaS is disabled |
| `monitor` | `*monitor.Monitor` | yes; one probe target per enabled endpoint |
| `guard` | `*clientguard.Guard` | constructed once, **applied only on the Anthropic path** (`proxy.go:97`) |
| `codexRespAccount` | local store | Codex only |

### Why the split matters

Three separate budgets are keyed on `NormalizeProvider(provider) + "|" + clientToken`:

| Budget | Key | Where |
|---|---|---|
| RPM sliding window | `provider\|token` | `internal/server/proxy.go:196` |
| In-flight concurrency | `provider\|token` | `internal/server/proxy.go:244` |
| Pool stickiness (credential assignment) | `provider\|token` | `auth.Pool.Acquire` (cc-core) |

One client token used on both endpoints therefore gets **two independent budgets**. A user saturating their Claude concurrency cap can still make Codex calls, and vice-versa. Don't collapse this key.

Two deliberate asymmetries on top:

- **Codex multiplier** — `CodexConcurrencyMultiplier` scales both the Codex RPM cap and the Codex concurrency cap (`proxy.go:202,236`), because the Codex CLI fans out many short bursty requests. Claude is unaffected.
- **Session slots vs token budgets** — `Pool.Acquire` also takes a `slotID` (`clientSlotID`, `proxy.go:472`) read from `X-Claude-Code-Session-Id` / `Session_id`, so one user's N CLI windows are N schedulable slots that can land on N credentials. The RPM and concurrency gates deliberately key on the **token alone** (plus provider), so opening more windows does not multiply a client's rate budget. See [[Credential-Pool]].

---

## 6. Concurrency model

### Startup wiring order (`cmd/server/main.go`)

This order is load-bearing:

1. `config.Load` → `logging.Setup`
2. `usage.SetBucketLocation` / `requestlog.SetBucketLocation` (`main.go:74`) — **before** the index opens; day labels are materialized in the display zone, so changing the zone forces an index rebuild
3. `auth.LoadAuthDir` + config API keys → `auth.NewPool` (`main.go:172`)
4. `usage.Open(state_file)`
5. `requestlog.OpenStore` (index) **then** `requestlog.OpenWithOptions` (writer) — the writer may depend on the index, since with the JSONL archive off the index is the only sink (`main.go:137-167`)
6. `clienttoken.Open`
7. `server.New(...)` → `Start()`

### Long-lived goroutines

| Goroutine | Started at | Lifetime / stop |
|---|---|---|
| One `http.ListenAndServe` per endpoint | `server.go:259` | `ep.http.Shutdown(ctx)` in `Server.Shutdown` |
| `pool.RunRefresher` — OAuth token refresh (tick 1m, refresh-ahead 10m) | `main.go:185` | `refresherCancel()` on SIGINT/SIGTERM |
| `codexquota.Run` — mirrors Codex account quota into health (5m) | `main.go:191` | same ctx |
| `pool.RunDailyAnthropicAPIKeyReset` — clears sticky API-key hard failures at 00:00 | `main.go:197` | same ctx |
| `monitor` probe loop — 15s warm-up timer then configured ticker | `internal/monitor/monitor.go:176` | `s.monitorCancel()` in `Shutdown` |
| `codexRespAccountStore.janitor` — TTL eviction of response-id → credential bindings | `internal/server/codex_session.go:43` | `close(s.stop)` |
| `sidecar` GC loop + per-session bootstrap / heartbeat / datadog streams | `cc-core/sidecar` (`gcLoop` at `sidecar.go:250`), spawned by `Notify` | `s.sidecar.Stop()` — first line of `Shutdown` |
| SaaS exchange-rate refresher + order-expiry sweeper | `server.go:135,137` | `context.Background()` — **not cancelled on shutdown**; they die with the process |
| Signal handler / shutdown driver | `main.go:218` | closes `shutdownDone` |

### Per-request / per-session goroutines

| Goroutine | Where |
|---|---|
| Codex WS: upstream→client pump, client→upstream pump, upstream keepalive ping | `internal/server/codex_ws.go:379,438,465` |
| Codex WS: single billing worker draining a buffered channel; a full queue falls back to inline billing so a charge is never dropped | `internal/server/codex_ws.go:312` |
| Invoice email delivery, inbox body fetch, ops notification | `internal/admin/invoices.go:167`, `internal/saas/billing/inbox.go:108`, `invoices.go:449` |

### Shutdown path

```mermaid
sequenceDiagram
    participant Sig as SIGINT/SIGTERM
    participant Main as main.go:218
    participant Srv as Server.Shutdown
    Sig->>Main: signal
    Main->>Main: refresherCancel() — stops pool refresher, codexquota, daily reset
    Main->>Srv: Shutdown(ctx, 10s timeout)
    Srv->>Srv: sidecar.Stop() — cancels every live sidecar session
    Srv->>Srv: monitorCancel() — stops probe loop
    Srv->>Srv: parallel ep.http.Shutdown for every endpoint
    Main->>Main: usage store.Close() — final flush + fsync
    Main->>Main: logIndex.Close() BEFORE reqLog.Close()
    Main->>Main: reqLog.Close()
```

The index closes before the writer because it tails the file the writer owns — shutting it down first means no catch-up races the final flush. `main` blocks on `shutdownDone` so the usage flush is guaranteed to complete before exit.

---

## Where to go next

| Question | Page |
|---|---|
| How does a credential get picked, and when is it marked unhealthy? | [[Credential-Pool]] |
| What exactly gets rewritten on the way to `api.anthropic.com`? | [[Anthropic-Forward-Path]] |
| API-key vs OAuth Codex, and the WebSocket transport | [[Codex-Path]] |
| Panel endpoints, the SQLite index, aggregate performance | [[Admin-Panel]] |
| Token accounting, pricing, wallets, invoices | [[Billing-and-Usage]] |
| Deploy, backup, monitoring, incident playbooks | [[Operations]] |
