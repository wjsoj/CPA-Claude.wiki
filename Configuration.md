# Configuration

Reference for `config.yaml`, derived from `internal/config/config.go` and
`internal/config/backup.go`. `config.example.yaml` is a commented starting
point; every key is optional and every default below is the value
`applyDefaults` writes when the key is absent (`internal/config/config.go:389`).

Start here: [[Quick-Start]]. Related: [[Credential-Pool]], [[Billing-and-Usage]],
[[Admin-Panel]], [[Operations]].

## Rules that apply everywhere

- **Nothing is hot-reloadable.** `config.Load` runs once at startup
  (`cmd/server/main.go:60`); there is no SIGHUP handler and no reload endpoint.
  Every change here needs a restart. What *is* live-editable — credentials,
  client tokens, pricing groups, wallets — is stored outside this file
  (`auth_dir/`, `tokens.json`, `saas.db`) and managed from the panel.
- **Relative paths resolve against the config file's directory**, not the
  process CWD. This applies to `auth_dir`, `state_file`, `log_dir`,
  `saas.db_path`, `saas.invoice.pdf_dir`, and `monitor.state_file`.
- **`0` often does not mean "unlimited".** Several caps treat `0` as "unset" and
  substitute a default — see the notes on `client_max_concurrent`, `client_rpm`,
  and `log_retention_days`.
- **Client access tokens are not in this file.** They live in `tokens.json`
  beside `state_file`.

### Validation

| Rule | Where | Behaviour |
| --- | --- | --- |
| `log_jsonl_disabled` + `log_index_disabled` together | `internal/config/config.go:379` | `Load` returns an error and the process exits 2 — the writer would have nowhere to put a record. |
| No endpoint enabled | `internal/server/server.go` `Start` | `no endpoints enabled — set endpoints.claude.port or endpoints.codex.port`. |
| No credentials **and** empty `admin_token` | `cmd/server/main.go:120` | Fatal. With `admin_token` set it only warns and waits for panel uploads. |
| `admin_path` shape | `internal/config/config.go:502` | Normalized rather than rejected: a leading `/` is added, trailing `/` stripped, empty falls back to `/mgmt-console`. |
| `display_timezone` unloadable | `cmd/server/main.go:71` | Warns; buckets stay in UTC. |
| `backup.recipient_pubkey` empty while backing up | `cmd/server/backup_cmd.go:158` | The `backup` subcommand errors out. |

## Endpoints

Two independent listeners sharing one pool, token store, usage ledger, request
log, and panel. An endpoint is live when `port > 0 && !disabled`. The **primary**
endpoint (Claude if enabled, else Codex) additionally hosts the admin panel and
the public `/status/` page.

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `endpoints.claude.host` | string | `0.0.0.0` | Bind address for the Anthropic endpoint. |
| `endpoints.claude.port` | int | `8317` | `/v1/messages`, `/v1/messages/count_tokens`, `/status.json`, `/healthz`. |
| `endpoints.claude.disabled` | bool | `false` | Turn the endpoint off without deleting the stanza. |
| `endpoints.codex.host` | string | `0.0.0.0` | Bind address for the OpenAI/Codex endpoint. |
| `endpoints.codex.port` | int | `8318` | `/v1/chat/completions`, `/v1/responses`, `/v1/responses/compact`, `/v1/models`, `/healthz`. |
| `endpoints.codex.disabled` | bool | **`true` when `port` is unset** | Special case (`internal/config/config.go:396`): if `endpoints.codex.port` is absent the default port *and* `disabled: true` are applied together, so upgrading a binary never flips on an empty listener. Set `port` explicitly and `disabled` behaves normally. |

## Core paths and logging

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `log_level` | string | `info` | `trace`\|`debug`\|`info`\|`warn`\|`error`. |
| `auth_dir` | path | `<config-dir>/auths` | Directory of per-credential JSON files (OAuth + API key). Each may carry its own `proxy_url`, `max_concurrent`, `group`, `model_map`. |
| `state_file` | path | `<config-dir>/state.json` | Persistent usage ledger + session state. `tokens.json` is written beside it. |
| `display_timezone` | IANA zone | `Asia/Shanghai` | Zone used to assign usage and request-log rows to day/hour buckets. `Local` follows the host TZ. **Display only** — file names and retention stay UTC. Changing it forces the request-log index to rebuild, because day labels are materialized in this zone; `export-requests` resolves it the same way so the two agree. |

## Request log

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `log_dir` | path | *empty (disabled)* | Enables the request log. Writes `requests-YYYY-MM-DD.jsonl` plus `requests.db` (the index) here. |
| `log_retention_days` | int | `90` | Days of rotated log retained. **`0` does not mean "keep forever"** — `applyDefaults` rewrites `0` to `90` (`internal/config/config.go:449`), so there is no way to disable GC from this file. With the JSONL archive off, retention is a `DELETE` + `incremental_vacuum` inside the index instead of a file unlink. |
| `log_index_disabled` | bool | `false` | Opt out of the SQLite index. An escape hatch, not a tuning knob: without it every panel aggregate re-scans the JSONL, which on ~1M records costs tens of seconds per query. |
| `log_jsonl_disabled` | bool | `false` | Stop writing `.jsonl` entirely; the index becomes the only copy. Halves disk and turns a token rename into one `UPDATE`. The trade: `requests.db` is **not** in the backup manifest and can no longer be rebuilt from the archive, so request history sits in exactly one unbacked place. Requires the index. `cpa-claude export-requests` is the way back out. |

Neither `log_index_disabled` nor `log_jsonl_disabled` appears in
`config.example.yaml`; both are documented only in the Go source.

## Concurrency, rate limits, and sessions

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `active_window_minutes` | int | `5` | Inactivity window after which a client session releases its pool slot. Stickiness is keyed per `(provider, client_token)`, so one token on both endpoints has independent windows. |
| `client_max_concurrent` | int | `15` | Default cap on in-flight requests per client token. Per-token overrides from the panel win. **`0` is treated as unset and becomes 15** — to get "unlimited" set it per token, not here. |
| `client_rpm` | int | `60` | Default sliding-60s request cap per client token. Same `0` → default (60) caveat. |
| `client_max_sessions` | int | `0` (unlimited) | Max **pool slots** one token may hold at once per provider. Distinct from `client_max_concurrent`: a slot is what a credential's `max_concurrent` rations, and a Codex WebSocket session holds one for the socket's whole life (up to an hour) while an HTTP request holds one for seconds. Only *new* slots are refused, so an established session is never torn down. Leave at 0 unless WS users are starving others. |
| `codex_concurrency_multiplier` | int | `5` | Applied on the Codex endpoint only, to **both** `client_max_concurrent` and `client_rpm` (defaults become 75 and 300). Codex CLI fans out many short bursty calls. Claude is unaffected. `0` → 5. Key name predates the RPM behaviour. |

## Upstream transport

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `use_utls` | bool | `false` (recommended `true`) | Use a uTLS Chrome fingerprint for all upstream calls, including token refresh. Anthropic's edge fingerprint-checks non-browser clients. |
| `default_proxy_url` | URL | *empty* | Applied to any credential that declares no `proxy_url` of its own. `http://`, `https://`, `socks5://`, `socks5h://`. |
| `anthropic_base_url` | URL | `https://api.anthropic.com` | Anthropic upstream. Override for tests or relays. |
| `openai_base_url` | URL | `https://api.openai.com` | Upstream for BYOK Codex **API-key** routing. |
| `chatgpt_backend_base_url` | URL | `https://chatgpt.com/backend-api` | Upstream for Codex **OAuth** routing. Normally unchanged; here for vendor relays. |

## Admin panel

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `admin_token` | string | *empty* | The panel credential. Empty disables the whole admin surface (the public `/status/` page is unaffected). Sent as `X-Admin-Token` or `Authorization: Bearer`. |
| `admin_path` | string | `/mgmt-console` | Mount prefix. Changing it makes trivial `/admin`-style dictionary scans miss the panel. Normalized, never rejected. |

## Ingress client filter

Blocklist-based User-Agent filter applied to the **Claude endpoint only**; the
Codex endpoint is exempt. It stops low-effort SDK/scripting abuse (raw SDKs,
LiteLLM, `python-requests`, `curl`, Postman) — it is not a security boundary.

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `client_guard.enabled` | bool | `false` | Turn the filter on. |
| `client_guard.extra_blocked_user_agents` | []string | `[]` | Extra case-insensitive UA substrings on top of cc-core's defaults. Adding `axios/` or `node-fetch` also catches Electron-based clients. |
| `client_guard.allow_empty_user_agent` | bool | `false` | By default a missing UA is blocked — no interactive client omits it. |

## Codex WebSocket ingress

Opt-in transport matching real `codex-tui`: one long-lived socket carrying many
turns, with protocol-level ping/pong that survives the silent gaps which
truncate HTTP SSE. The HTTP POST path is unaffected either way. See
[[Codex-Path]].

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `codex_ws.enabled` | bool | `false` | Registers `GET /v1/responses` (Upgrade) on the Codex engine. |
| `codex_ws.force_http` | bool | `false` | Accept the client WS upgrade but bridge over the HTTP upstream path. Emergency degrade valve. |
| `codex_ws.beta_version` | string | `v2` | `responses_websockets` beta marker sent upstream: `v2` (2026-02-06) or `v1` (2026-02-04). |
| `codex_ws.read_limit_bytes` | int64 | `16777216` (16 MiB) | Cap on a single inbound WS message. `0` → the default. |

Not present in `config.example.yaml`.

## API-key fallback pool

`api_keys` is a list; each entry writes a file under `auth_dir` on first load and
is editable in-place from the panel afterwards. API keys have no concurrency
limit and never auto-hard-fail. Use `api_keys: []` (or omit the stanza) to
disable.

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `api_keys[].key` | string | — | The secret. Blank entries are skipped. |
| `api_keys[].provider` | string | `anthropic` | `anthropic` or `openai`. Omitting it keeps older configs working. |
| `api_keys[].label` | string | `apikey-<n>` | Display name; also forms the credential ID (`apikey:<label>`). |
| `api_keys[].proxy_url` | URL | `default_proxy_url` | Per-key egress proxy. |
| `api_keys[].base_url` | URL | provider default | Override the upstream host — third-party relays. |
| `api_keys[].group` | string | *public* | Scopes the key to a credential group; tokens in other groups won't be routed to it. |
| `api_keys[].model_map` | map | `{}` | Pure **rewrite** table, not a filter. A listed model with a non-empty value has the request body's `model` rewritten before forwarding; anything unlisted (or mapped to `""`) passes through unchanged. |

## Pricing

Optional override of the built-in catalog (`cc-core/pricing`). Keys are
`"<provider>/<model>"`; a bare model key is read as `anthropic/<model>` for
back-compat. Resolution is exact → prefix → `provider_defaults[provider]` →
`default`.

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `pricing.default` | ModelPrice | built-in | Last-resort card for unknown models. |
| `pricing.provider_defaults.<provider>` | ModelPrice | built-in | Per-provider fallback. |
| `pricing.models.<provider>/<model>` | ModelPrice | built-in | Exact override. |

`ModelPrice` fields, all USD per 1M tokens:

| Field | Notes |
| --- | --- |
| `input_per_1m` | |
| `output_per_1m` | |
| `cache_read_per_1m` | Anthropic ≈ 0.10× input. For OpenAI, put `cached_tokens` here at its discounted rate. |
| `cache_create_per_1m` | Anthropic 5-minute write, ≈ 1.25× input. |
| `cache_create_1h_per_1m` | **Zero means "do not distinguish"** — all 1h writes then bill at `cache_create_per_1m`, which is the pre-existing behaviour and what every built-in card ships with. Setting it is a deliberate **price change**, not a bug fix: on a typical traffic mix cache writes are a large share of the cost base, so moving 1.25× → 2.00× raises billed cost materially. |

Built-in coverage: Anthropic `claude-haiku-4-5`, `claude-opus-4-6/4-7/4-8`,
`claude-sonnet-4-6`; OpenAI `gpt-5.2`, `gpt-5.3-codex[-spark]`,
`gpt-5.4[-mini]`, `gpt-5.5`, `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-4o`,
`gpt-4o-mini`. See [[Billing-and-Usage]].

## SaaS billing

Per-token wallet, pricing groups, and Z-Pay top-ups. With `enabled: false`
(the default) the proxy runs in legacy no-billing mode: no balance check, no
wallet debit, tokens keep working with no quota.

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `saas.enabled` | bool | `false` | Gate every request on a positive wallet balance and debit on settle. |
| `saas.db_path` | path | `<config-dir>/saas.db` | SQLite file holding wallets, orders, pricing groups. Created `0600`. |
| `saas.site` | string | `CPA-Claude` | Site name embedded in the payment subject the payer sees. |
| `saas.payment.base_url` | URL | `https://zpayz.cn` (example config) | Z-Pay gateway. |
| `saas.payment.pid` | string | *empty* | Merchant ID. **Empty `pid`/`key` falls back to a MockGateway** — safe for offline development, no real money moves. |
| `saas.payment.key` | string | *empty* | Merchant secret. Never logged. |
| `saas.payment.notify_url` | URL | *empty* | Payment webhook. Must be publicly reachable or top-ups never settle. |
| `saas.payment.return_url` | URL | *empty* | Optional post-payment redirect. |
| `saas.exchange.url` | URL | built-in | Live CNY/USD rate source. Empty uses the bundled jsDelivr-hosted mirror. |
| `saas.exchange.refresh_interval_min` | int | `60` | Rate refresh cadence. |
| `saas.exchange.fallback_cny_per_usd` | float | `7.2` | Used until the first successful refresh. `<= 0` → 7.2. |
| `saas.invoice.pdf_dir` | path | `<config-dir>/invoices` | Where admin-uploaded fapiao PDFs land. Created lazily, mode `0700`. |
| `saas.invoice.title_suggest_url` | URL | built-in (a third-party company-name autocomplete, v2 endpoint) | Override the in-app company-name suggestion upstream. |
| `saas.invoice.resend_api_key` | string | *empty* | Resend transactional email key. Empty → invoice emails are logged, not sent; the rest of the flow still works. |
| `saas.invoice.resend_from` | string | Resend's onboarding sender | Override once you have a verified domain. |
| `saas.invoice.ops_email` | string | a hardcoded fallback address (`internal/config/config.go:473`) | Inbox notified about new invoice requests. **Set this** — the built-in default is the upstream author's. |
| `saas.invoice.resend_webhook_secret` | string | *empty* | `whsec_…` from Resend's webhook page, used to verify inbound-mail signatures. Empty → `POST /api/webhooks/resend-inbound` returns 503. |

The `invoice` block is not in `config.example.yaml`.

## Public uptime monitor

Drives the "Service status" widget on `/status/`. One logical record per provider
(Claude, OpenAI) — it does not split OAuth from API key. Two signals:

- **Passive** (always on, free): reads the live pool for free-slot availability
  and healthy-credential count. Drives the badge even with probing off.
- **Active** (every `interval_minutes`): one minimal request (`max_tokens=1`)
  through this server's own local endpoint using `client_token`. Recorded as the
  uptime timeseries (90-day daily rollup + 24h timeline).

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `monitor.enabled` | bool | `false` | Toggles the subsystem. When off, `/status/api/monitor` still answers with passive pool state and no history. |
| `monitor.interval_minutes` | int | `10` | Active-probe cadence. |
| `monitor.client_token` | string | *empty* | A real client token authenticating the self-probe. **Empty disables active probing.** Use a dedicated low/zero-cost token. |
| `monitor.claude_model` | string | `claude-haiku-4-5` | Model the Claude probe requests. Empty disables that provider's active probe. |
| `monitor.openai_model` | string | `gpt-5.3-codex` | Must match a model your Codex credentials actually serve. |
| `monitor.state_file` | path | `<config-dir>/monitor.json` | Probe history. |

## Off-host backup

Consumed by the `backup` / `restore` subcommands and the systemd timer
`install.sh` writes; the running server never touches this section.

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `backup.enabled` | bool | `false` | When false, `cpa-claude backup` logs and exits 0. |
| `backup.retention_days` | int | `7` | Dated objects older than this are pruned after a successful upload. `0` → 7. |
| `backup.recipient_pubkey` | string | *empty* | base64 X25519 **public** key from `cpa-claude backup keygen`. Required; the archive is sealed to it. The private key stays offline — a server or bucket breach cannot read the backups, and losing the key makes them unrecoverable. |
| `backup.s3.endpoint` | host | `s3.bitiful.net` | S3-compatible endpoint, host only. |
| `backup.s3.region` | string | *empty* | e.g. `cn-east-1`. |
| `backup.s3.bucket` | string | — | Target bucket. |
| `backup.s3.prefix` | string | `cpa-claude/` | Namespaces this app inside a shared bucket. Default applied at command time (`cmd/server/backup_cmd.go:19`), not by `applyDefaults`. |
| `backup.s3.access_key_id` | string | — | Supports `@/path/to/file` to keep the value out of the YAML. Use a least-privilege key: `PutObject` + `ListBucket` + `DeleteObject`, **no `GetObject`**. |
| `backup.s3.secret_access_key` | string | — | Same `@/path` syntax. |

Restore-time overrides (`--s3-access-key-id`, `--s3-secret-key`) exist precisely
because the backup key should not be able to read.

## Known doc/code discrepancies

Trust the code; these are places the shipped docs disagree with it.

| Claim | Where | Reality |
| --- | --- | --- |
| `log_retention_days: 0` = keep forever | `config.example.yaml:42`, the Go field comment | `applyDefaults` rewrites `0` to `90`. Retention cannot be disabled from config. |
| `client_max_concurrent: 0` / `client_rpm: 0` = unlimited | `config.example.yaml`, field comments | `0` is rewritten to 15 / 60. Unlimited is only reachable per token. |
| Panel lives at `/admin/` | `README.md` | Default mount is `admin_path`, i.e. `/mgmt-console`. |
| Clients match an `access_tokens` list in `config.yaml` | `README.md`, `install.sh` next-steps text | No such key exists. Tokens live in `tokens.json` and are managed from the panel. |
| Log retention defaults to 30 days | `README.md` | 90. |
| Idle slot release after ~10 minutes | `README.md` | `active_window_minutes` defaults to 5. |
| Retry up to 4 attempts | `README.md` | `maxAttempts = 12` in `internal/server/proxy.go`. |
| Panel is "a single embedded HTML page (Preact + Tailwind via CDN)" and API keys are read-only | `README.md` | It is a React 18 + Vite SPA embedded from `internal/admin/web/dist/`, and API keys are creatable/editable via `POST /api/apikeys` + `PATCH /api/auths/:id`. |
| Go 1.24 | `.github/workflows/ci.yml:16` | `go.mod` declares `go 1.26.2`. |
