# Billing and Usage

How a downstream caller is authenticated, rate-limited, metered, priced, and — if you turn the commerce layer on — charged.

Two layers live here and they are independent:

| Layer | State | Where |
|---|---|---|
| **Metering** — client tokens, RPM/concurrency gates, usage ledger, pricing catalog | Always on | `tokens.json`, `state.json`, cc-core `pricing` |
| **Commerce** — wallets, pricing-group multipliers, workspaces, orders, invoices, inbox | Opt-in, `saas.enabled: true` | `saas.db` |

With `saas.enabled: false` (the default in `config.example.yaml`) the proxy still authenticates tokens, still enforces both gates, still records usage and still computes an official USD cost per request for the [[Admin-Panel]] — it just never checks a balance and never debits one.

> **Note on the fork split.** `CLAUDE.md` describes this repo as the fork *without* the SaaS layers that the sibling `hypitoken` repo adds. That is out of date: `internal/saas/` is present and wired here — wallets, orders, invoices, workspaces, the Z-Pay gateway and the Resend integration all exist, gated behind `saas.enabled`. What the sibling adds beyond this is the shop/market/Kiro surface, not the wallet.

---

## 1. Client tokens

Every request to `/v1/*` on either endpoint must present a token, as `Authorization: Bearer <token>` or `x-api-key: <token>` (`internal/server/server.go:408`). The middleware **fails closed**: an empty store rejects everything. There is deliberately no "open mode" — an empty store must never turn the proxy into an unbilled open relay (`clienttoken/store.go:248`, cc-core).

Tokens live in `tokens.json` beside `state.json`, owned by cc-core's `clienttoken.Store` and edited exclusively through the admin API (`internal/admin/admin.go:285-291`).

### What a token carries

| Field | JSON | Meaning |
|---|---|---|
| Token | `token` | The bearer string. `Generate()` mints `sk-` + 48 alphanumerics (`clienttoken/store.go:431`, cc-core). |
| Name | `name` | Display label, shown in the panel and the request log. |
| MaxConcurrent | `max_concurrent` | Per-token in-flight cap. `0` = fall back to global `client_max_concurrent`. |
| RPM | `rpm` | Per-token requests-per-minute cap. `0` = fall back to global `client_rpm`. |
| Group | `group` | Credential-group scope handed to `Pool.Acquire`. Empty = the public pool. |
| Groups | `groups` | Priority-ordered group fallthrough list. Superset of `Group`; a lone `Group` is auto-promoted to a one-element list. The CPA-Claude admin panel is single-channel and always passes `nil` here (`internal/admin/admin.go:1832`). |
| Providers | `providers` | Allow-list of canonical providers this token may use. Empty = unrestricted. |
| UpstreamFallback | `upstream_fallback` | Tri-state opt-in for upstream API-key fallback — see [§5](#5-markup-and-groups). `nil` = default **on**. |
| WeeklyUSD | `weekly_usd` | Present in the cc-core struct but **not enforced by this fork**. The panel's `weekly_usd` figure is derived from the usage ledger, not from this cap. |
| CreatedAt | `created_at` | Set on `Add` when zero. |

### Issue and revoke

| Action | Route |
|---|---|
| List | `GET  <admin_path>/api/tokens` |
| Create | `POST <admin_path>/api/tokens` |
| Patch (name / caps / group / providers) | `PATCH <admin_path>/api/tokens/:token` |
| Revoke | `DELETE <admin_path>/api/tokens/:token` |
| Rotate the secret, keep the row | `POST <admin_path>/api/tokens/:token/reset` |

`Reset` swaps the bearer string while preserving name, caps, group and `created_at` — the way to retire a leaked secret without losing its identity or history (`clienttoken/store.go:370`, cc-core). Writes go through a temp-file + `os.Rename`, mode `0600`.

When the commerce layer is on, a rotation must also carry the wallet, ledger, workspace membership and orders across to the new string — `DB.RekeyToken` (`internal/saas/db/wallet.go:226`) does that in one transaction, and `TestRekeyTokenWorkspaceLinkage` (`internal/saas/db/workspace_test.go:273`) asserts the membership and the member's period spend follow the token.

### Provider gate

Before any routing work, `forward()` checks `clientEntry.AllowsProvider(provider)` and returns **403** with an `X-Provider-Restricted` header if the token is scoped to the other endpoint (`internal/server/proxy.go:131`). Comparison runs through `auth.NormalizeProvider`, so `claude`/`anthropic` and `codex`/`openai` are interchangeable in config.

---

## 2. Gates

Both gates are keyed **`<canonical provider> + "|" + <client token>`**. That scoping is the point: a client hammering Claude at its cap must not lose access to Codex. It matches the per-provider stickiness in `Pool.Acquire` (see [[Credential-Pool]]).

The pre-checks run in `forward()` (`internal/server/proxy.go`) in this order, all before a credential is acquired:

1. Client-guard ingress filter (Claude only, opt-in) → **403**
2. Provider allow-list → **403**
3. Balance pre-check (commerce layer only) → **402**
4. RPM → **429**
5. Concurrency → **429**

RPM is checked *before* concurrency so a burst of rejected requests never briefly occupies slots.

| Gate | Source | Default | Rejection |
|---|---|---|---|
| RPM | token `rpm`, else `client_rpm` | 60/min | `429` + `Retry-After: <seconds until the oldest stamp ages out>`; body `{"error":"rate limit exceeded","rpm_limit":N,"retry_after":N}` |
| Concurrency | token `max_concurrent`, else `client_max_concurrent` | 15 | `429` + `Retry-After: 5`; body `{"error":"too many concurrent requests","max_concurrent":N,"in_flight":N}` |

RPM is a sliding 60-second window of timestamps, not a fixed bucket (`ratelimit/rpm.go`, cc-core). Concurrency is an atomic per-key counter whose release closure is `defer`red immediately, so a rejected request still decrements (`ratelimit/concurrency.go`, cc-core).

### The Codex multiplier

`codex_concurrency_multiplier` (default **5**, `internal/config/config.go:387`) multiplies **both** gates on the Codex endpoint only. The Codex CLI fans out many short bursty calls that would otherwise trip caps tuned for Claude. The name predates the RPM half; it now governs both. A configured `0` or negative value is ignored rather than applied, so a misconfiguration can't silently disable the gate.

### Session fair-share (`client_max_sessions`)

A distinct third cap, default `0` = unlimited, applied on the Codex WebSocket upgrade path (`internal/server/codex_ws.go:153`). A pool *slot* is what a credential's `max_concurrent` rations, and slots are held for wildly unequal durations — an HTTP request holds one for seconds, a codex-tui WebSocket for up to an hour. Without this cap a couple of WS users can sit on most of a provider's slot capacity and everyone else sees "no credentials available" from a completely healthy fleet. The gate uses `Pool.SessionsHeld` and refuses only slots the token does **not** already hold, so an established session is never torn down mid-conversation. Rejection is `429` + `Retry-After: 30`.

Every rejection also emits a request-log row with the corresponding status and an `error` string, so gate pressure is visible in the panel rather than silent.

---

## 3. Usage ledger

cc-core's `usage.Store` (`usage/usage.go`) holds the hot-path meter. It is a single struct owning both the in-memory state and a 5-second batching flush goroutine; writes land atomically with fsync in `state.json`. `usage.OpenInMemory()` is the drop-in no-I/O variant for tests.

### The counters

`usage.Counts` is what every upstream response is parsed down to:

| Field | Note |
|---|---|
| `InputTokens` | |
| `OutputTokens` | |
| `CacheCreateTokens` | Full cache-write total |
| `CacheCreate1hTokens` | **Subset** of the above — the 1-hour-TTL portion, from Anthropic's `usage.cache_creation.ephemeral_1h_input_tokens`. Not an independent axis. |
| `CacheReadTokens` | |
| `Requests` | |
| `Errors` | |

`CacheCreate5mTokens()` returns the remainder, floored at zero so a malformed upstream breakdown can't produce a negative charge.

### Two ledgers per request

`doForward` records twice (`internal/server/proxy.go:1004` and `:1034`):

- **`Record(authID, label, ledger)`** — the credential-side ledger. `ledger.Requests` is forced to 1 on a copy, so every request the credential served counts toward its load whether or not upstream reported usage; the billing gate below still reads the honest counter.
- **`RecordClient(token, name, counts, costUSD)`** — the client-side ledger, ISO-week buckets plus a lifetime total. Advisor sub-model counts and cost are folded into this one call, but `Requests` stays at 1: one `/v1/messages` is one request no matter how many sub-models ran.

A `200` that reports no usage at all is logged as a loud warning and billed `$0` — an upstream accounting failure, not a free lunch (`usage.MissingUsage`, `internal/server/proxy.go:1009`).

### Retention and bucketing

| Bucket | Kept | Purpose |
|---|---|---|
| Hourly (per auth) | 24 h | Feeds `Sum5h`, the OAuth load-balancer window |
| Daily (per auth) | 90 days | Dashboard sparkline |
| Weekly (per client) | 26 ISO weeks | Per-token spend history |

Day/hour boundaries use `usage.SetBucketLocation`, driven by `display_timezone` (default `Asia/Shanghai`). Rolling-window sums and retention trims read the same location, so keys and cutoffs always agree. This must be set **before** the request-log index is opened — see [[Operations]].

### Load-balancing weight

```
WeightedTotal = input*100 + cache_create*125 + cache_read*10 + output*500
```

Ratios track Anthropic's pricing so cheap cache reads don't make a cache-heavy credential look overloaded, and output — the scarce resource — dominates. `CacheCreate1hTokens` is deliberately excluded: it is a subset of `CacheCreateTokens`, and adding it would double-count and bias the balancer away from cache-heavy credentials. This value is what [[Credential-Pool]] consumes as "how busy is this credential".

Per-request rows (both token counters and the two USD figures) also go to the request log; that store and its SQLite index are covered in [[Admin-Panel]] and [[Operations]].

---

## 4. Pricing

The catalog is cc-core's `pricing.Catalog` (`pricing/pricing.go`). Cost for one request:

```
cost = (input·P_in + output·P_out + cacheRead·P_cr + cacheCreate·P_cw) / 1e6
```

Cache writes split into a 5m and a 1h rate **only** when the price card carries a non-zero `CacheCreate1hPer1M` *and* upstream reported a 1h breakdown; otherwise the whole cache-write total bills at `CacheCreatePer1M`, exactly as before the field existed. Every shipped card has it zero, so it changes no invoice until an operator opts in.

Every amount passes through `pricing.QuantizeUSD` — rounding to `MonetaryScale = 8` decimal places via `strconv` formatting rather than `math.Round(v*1e8)/1e8`, so the wallet decrement and the ledger row carry the identical number. Before this, a production audit of 576,049 charge rows found workspaces whose balance and their own summed ledger disagreed at the 1e-8 place and drifted further with every request.

### Lookup and fallback

Keys are `provider/model`, lowercased. Resolution is four levels:

1. Exact `provider/model`
2. **Prefix fallback** — trim trailing `-segment`s and retry, so `claude-sonnet-4-6-20260401` finds `claude-sonnet-4-6`
3. `provider_defaults[provider]`
4. Global `default`

Two suffixes are normalised first: a trailing `(value)` (reasoning effort — `gpt-5.3-codex(high)` bills as `gpt-5.3-codex`) and a trailing `[value]` context-mode label via `StripContextModeSuffix`. The second one matters: real Claude Code tags a 1M-context request `claude-opus-5[1m]` in telemetry only. Left in place, that name misses every price card *and* every `claude-…` prefix (the prefix fallback only trims on `-`), so it lands on the Sonnet-shaped provider default and bills 40% short.

**Unknown models never fail** — they land on the provider default. Anthropic's default is the Sonnet card; OpenAI's is deliberately set to flagship gpt-5 pricing so an unrecognised Codex model overcharges rather than undercharges.

### The built-in Anthropic catalog

USD per 1M tokens.

| Model | Input | Output | Cache read | Cache write |
|---|---|---|---|---|
| `claude-haiku-4-5` | 1.00 | 5.00 | 0.10 | 1.25 |
| `claude-sonnet-4-6` | 3.00 | 15.00 | 0.30 | 3.75 |
| **`claude-sonnet-5`** ⚠️ | **2.00** | **10.00** | **0.20** | **2.50** |
| `claude-opus-4-6` / `-4-7` / `-4-8` | 5.00 | 25.00 | 0.50 | 6.25 |
| `claude-opus-5` | 5.00 | 25.00 | 0.50 | 6.25 |
| `claude-fable-5` | 10.00 | 50.00 | 1.00 | 12.50 |
| *provider default (anthropic)* | 3.00 | 15.00 | 0.30 | 3.75 |

> ### ⚠️ Dated entry: `claude-sonnet-5` introductory pricing **expires 2026-08-31**
>
> The card above is the **introductory** rate — two thirds of list. Sonnet-5's list price is $3 / $15, identical to sonnet-4-6.
>
> **From 2026-09-01 Anthropic bills list price.** Leaving the card as-is past that date undercharges every sonnet-5 request by 33%. On expiry, replace the four values with `3.00 / 15.00 / 0.30 / 3.75` (which then makes the card identical to sonnet-4-6) and drop the notice in `pricing/pricing.go:369`. This is the only time-limited entry in the catalog — the rest carry no expiry.

Two other dated hazards worth knowing about, both already resolved but instructive: `claude-opus-5` needed an explicit card because the prefix fallback finds no `claude-opus` key and would otherwise drop to the Sonnet provider default; and the `CacheCreate1hPer1M` doc comment carries calibrated 1h values (haiku 2.00, sonnet-4-6 6.00, sonnet-5 intro 4.00, opus 10.00, fable 20.00) that are **not** enabled by default — switching the catalogue from 1.25× to 2.00× on cache writes raises billed cost by roughly a third on a typical traffic mix. Treat enabling it as a price change to be announced, not a bug fix.

### The built-in OpenAI catalog

| Model | Input | Output | Cache read | Cache write |
|---|---|---|---|---|
| `gpt-5.2`, `gpt-5.3-codex`, `gpt-5.3-codex-spark` | 1.75 | 14.00 | 0.175 | — |
| `gpt-5.4` | 2.50 | 15.00 | 0.25 | — |
| `gpt-5.4-mini` | 0.75 | 4.50 | 0.075 | — |
| `gpt-5.5` | 5.00 | 30.00 | 0.50 | — |
| `gpt-5.6-sol` | 5.00 | 30.00 | 0.50 | 6.25 |
| `gpt-5.6-terra` | 2.50 | 15.00 | 0.25 | 3.125 |
| `gpt-5.6-luna` | 1.00 | 6.00 | 0.10 | 1.25 |
| `gpt-5` | 1.25 | 10.00 | 0.125 | — |
| `gpt-5-mini` | 0.25 | 2.00 | 0.025 | — |
| `gpt-5-nano` | 0.05 | 0.40 | 0.005 | — |
| `gpt-4o` | 2.50 | 10.00 | 1.25 | — |
| `gpt-4o-mini` | 0.15 | 0.60 | 0.075 | — |
| *provider default (openai)* | 1.25 | 10.00 | 0.125 | — |

For OpenAI there are no cache-write semantics on most cards; the `cached_tokens` figure from the response goes into `CacheReadTokens` and bills at the discounted `CacheReadPer1M`. These rates apply to both BYOK API keys (real cost) and ChatGPT-subscription OAuth credentials (notional cost, used for weekly-limit enforcement and load weighting).

### Config override

The `pricing:` block in `config.yaml` is `pricing.Config`, merged **on top of** the built-ins, so an override only needs the models it changes:

```yaml
pricing:
  default:
    input_per_1m: 3.00
    output_per_1m: 15.00
    cache_read_per_1m: 0.30
    cache_create_per_1m: 3.75
  provider_defaults:
    openai:
      input_per_1m: 1.25
      output_per_1m: 10.00
      cache_read_per_1m: 0.125
  models:
    anthropic/claude-opus-4-7:
      input_per_1m: 5.0
      output_per_1m: 25.0
      cache_read_per_1m: 0.50
      cache_create_per_1m: 6.25
```

A bare model key with no `/` is read as `anthropic/<model>`, so pre-multi-provider configs keep working. A `default:` block is only adopted if at least one of its five fields is non-zero — an empty block does not zero out billing.

---

## 5. Markup and groups

Two multipliers can scale the official cost into the amount actually debited. Both only matter when the commerce layer is on.

```
billed = QuantizeUSD(official × multiplier)
```

`internal/saas/billing/cost.go` is the single point every charge passes through — hence the single rounding site.

### Group multiplier

Each wallet belongs to a **pricing group** (`pricing_groups` table) carrying two coefficients, `claude_multiplier` and `codex_multiplier`. Seeded defaults are **claude = 0.05** (1/20) and **codex = 0.02** (1/50) (`internal/saas/db/groups.go:12`, `internal/saas/db/migrations.go:29`). Both are below 1 — users pay a fraction of the upstream rack rate, which is what models the OAuth-subscription discount. A group created with a zero or negative multiplier is backfilled to those defaults so it can never start at 0× and silently zero out billing. Operators tune them from the admin panel (`GET/POST/PATCH/DELETE <admin_path>/api/groups`).

*(`config.example.yaml` quotes codex as 0.0125 / 1-in-80; the seeded schema default is 0.02. The table is the authority — check the panel for what a live deployment actually runs.)*

A `PricingGroup` also has a `credential_group` column, editable from the panel. In this fork the credential group handed to `Pool.Acquire` comes from the **client token's own** `group` field (`internal/server/proxy.go:125`), not from this column.

### Per-key markup — and which one wins

An API-key credential may carry `price_multiplier` in its credential file (`auth.Auth.PriceMultiplier`, cc-core `auth/types.go:137`). It models upstream relay keys bought at close to official cost, which must **not** inherit the cheap subscription discount.

**The per-key markup wins outright.** `SettleCharge` takes an `overrideMult` argument; when it is `> 0` it *replaces* the group multiplier entirely rather than compounding with it, and the ledger note is tagged `(upstream key)` (`internal/server/saas_billing.go:259-282`). `apiKeyPriceOverride` returns it only for `KindAPIKey` credentials — OAuth never overrides, because its cheap subscription rate is exactly what the group discount already models (`internal/server/proxy.go:1615`). Covered by `TestSettleChargeOverride` (`internal/server/saas_billing_test.go:19`).

Both the effective `multiplier` and the resulting `billed_usd` are attached to the request-log row alongside the official `cost_usd`, so the panel can show all three without re-querying the wallet DB.

### Upstream-fallback opt-in

Because upstream API keys are marked up, a user may not want their traffic silently landing on one when the self-run OAuth pool is exhausted. `allowAPIKeyFallback` (`internal/server/proxy.go:1598`) decides:

| Mode | Behaviour |
|---|---|
| Commerce layer off | Always falls back — legacy behaviour, unchanged |
| Commerce layer on, flag unset (`nil`) | Falls back — **default on**, stability first |
| Commerce layer on, flag explicitly `false` | Never falls back; the request gets the pool-unavailable 503 instead |

This is the only token field a user may change about themselves, via `GET`/`PATCH /api/wallet/settings` with body `{"upstream_fallback": bool}` (`internal/server/saas_billing.go:100`). Everything else on a token is operator-only. The tri-state pointer is what makes an explicit opt-out distinguishable from "never configured".

---

## 6. Workspace groups

Shared quota with a group administrator. Members are **client tokens**, not separate user accounts — a token that administers a workspace logs into the team console with the same string it uses to call the API.

Semantics, verified against `internal/saas/db/workspace.go` and `workspace_test.go`:

- **A token belongs to at most one workspace.** `UNIQUE(token)` on `workspace_members`; a second `AddMember` returns `ErrMemberExists` → 409 (`TestAddMemberUniqueConflict`).
- **Roles gate the console, not billing.** `admin` and `member` charge through the identical path (`workspace.go:11`).
- **Pool first, personal fallback.** `ChargeMemberFirst` debits the workspace pool up to `min(pool balance, remaining daily cap, remaining monthly cap)`, then the remainder from the personal wallet. Both debits commit in one transaction. A pool of $2 against a $5 charge splits 2/3 (`TestChargeMemberFirst_PoolDrain`).
- **No membership, or a disabled workspace, degrades to a plain personal charge** — byte-identical to the pre-workspace path (`TestChargeMemberFirst_NoMembership`, `_Disabled`).
- **The personal wallet is allowed to go negative.** The upstream request already happened, so it must be billed.
- **Caps are hard, and race-free.** A `0` cap means unlimited. The transaction opens `BEGIN IMMEDIATE` on a dedicated `*sql.Conn` — modernc.org/sqlite has no per-Tx txlock option — so the cap's read-modify-write is serialized. `TestChargeMemberFirst_ConcurrentCapRace` fires ten concurrent $1 charges against a $5 daily cap and asserts the pool gives up **exactly** $5; a DEFERRED transaction would let several readers see the same "already used" and overshoot. `TestChargeMemberFirst_ConcurrentPoolDrain` proves the pool floors at zero and never goes negative.
- **Cap windows are Beijing-time**, via a `time.FixedZone("CST", 8*3600)` rather than a tzdata lookup — UTC+8 has no DST, so a fixed offset is exact and works on minimal container images (`workspace.go:25`). Day and month boundaries sum `workspace_tx` charge rows at-or-after the boundary.
- **The balance pre-check accounts for the pool.** `PrecheckBalance` returns `personal + MemberPoolAvail(token)`, so a member with a drained personal wallet but a funded group pool is not 402'd (`internal/server/saas_billing.go:243`). `MemberPoolAvail` returns 0 for non-members, disabled workspaces and empty pools.
- **A sole admin cannot be orphaned.** `SoleAdminWorkspace` reports whether removing a token would leave its workspace with no admin; the console refuses (`TestTeamCannotRemoveSoleAdmin`).

The team console at `/api/team/*` is scoped to exactly one workspace and deliberately exposes nothing about upstream credentials, other workspaces, or members' personal wallets: `GET /me`, `GET|POST /members`, `PATCH|DELETE /members/:masked`, `GET /ledger`, `GET /requests`, `POST /topup`. Member routes address tokens by their **masked** form. Operators get the super-admin view at `<admin_path>/api/workspaces`.

---

## 7. The commerce layer (optional)

> Everything below exists **only** when `saas.enabled: true`. Startup is best-effort: if `saas.db` can't be opened the server logs an error and serves requests with billing off rather than refusing to boot — worth watching the startup log if you require strict billing (`internal/server/server.go:118`).

Schema lives in `saas.db` (default `<config-dir>/saas.db`, mode `0600`), migrated on open with a pre-migration file backup.

### Wallet

One row per client token, denominated in USD. `EnsureWallet` creates it lazily on first request. Ledger kinds are `topup`, `charge`, `adjust`, `refund`. `PrecheckBalance` is one `SELECT` on a primary key plus the pool availability query; a non-positive result aborts the request with **402** + `Retry-After: 60` before any upstream work (`internal/server/proxy.go:157`).

User routes, bearer-auth'd against the client-token store: `GET /api/wallet/balance`, `/transactions`, `/orders`, `/orders/:id`, `DELETE /orders/:id`, `POST /topup`, plus the public `GET /api/wallet/rate` and `/api/wallet/groups`.

### Orders and top-ups

`CreateTopup` (`internal/saas/billing/handlers.go:245`) enforces:

| Rule | Value |
|---|---|
| Minimum top-up | $1 |
| Maximum top-up | $1000 |
| Orders per token per hour | 10, sliding window → 429 + `Retry-After` |
| Concurrent pending orders per token | 5 → 429 |
| Order TTL | 24 h |

The 24-hour TTL is deliberate. An earlier 15-minute TTL swept the order row before a delayed gateway notify arrived; the late notify then hit the "order not found" branch and the payment was silently dropped — real money paid, never credited. The QR code going stale after ~10–15 minutes only blocks *new* payments against that code, which doesn't justify discarding an order the buyer may still pay within the day. A 2-minute sweeper marks anything past TTL expired.

USD is converted at a live CNY/USD rate refreshed hourly with a configurable fallback (default 7.2), so the order stores the rate it was priced at. Crediting is idempotent under concurrency: the `UPDATE … WHERE status = 'pending'` returns zero rows affected on the second caller, which becomes `ErrOrderNotPending` (`TestCreditPaidOrderToWorkspaceIdempotent`). A workspace top-up credits the shared pool through the separate `CreditPaidOrderToWorkspace` path, deliberately leaving the battle-tested personal path untouched.

With `payment.pid` or `payment.key` empty the server logs a warning and installs `MockGateway`, which auto-confirms orders after a couple of seconds — offline development where no real money moves.

### The payment gateway and why it is hardened

`internal/saas/billing/zpay.go` speaks the de-facto 易支付 aggregator protocol: form-encoded params, MD5 signature over a key-sorted `k=v&k=v` join plus the merchant key, with `sign`/`sign_type`/empty values excluded. Notify arrives as a GET; `VerifyNotify` re-signs and compares before anything is credited, and the caller still validates amount, trade status and merchant id against the stored order. The merchant key is never logged — `QueryTrade` carries it in the query string and is explicitly annotated not to be logged.

**The retry/timeout hardening (`newZPayHTTPClient`, `postMapiWithRetry`) exists because top-ups intermittently hung.** The gateway's hostname resolves to several CDN IPs, and one of them periodically blackholed TCP — SYN dropped, so the kernel sat through its full ~10s+ retransmit window before giving up. Users saw the top-up dialog freeze for a random subset of attempts.

The fix is two-part:

| Knob | Value | Why |
|---|---|---|
| `Dialer.Timeout` | 4 s | A dead IP fails fast instead of burning the kernel retransmit window |
| `TLSHandshakeTimeout` | 4 s | |
| `ResponseHeaderTimeout` | 8 s | |
| Client `Timeout` | 12 s | Generous enough for one slow-but-live response |
| Per-attempt context | 10 s | Under the client timeout, so a 4 s dial failure trips well inside it |
| Attempts | 3 | Each retry re-dials; Go's resolver usually hands back a healthy IP |

Only transport-level failures are retried. An HTTP 200 carrying a business-level reject is returned to the caller unretried, and a cancelled *caller* context (client gone) stops immediately rather than burning two more attempts. `internal/saas/billing/zpay_retry_test.go` pins all four behaviours — retry-then-succeed, business error not retried, caller-cancel stops, and the timeout values themselves.

The response decoder is loose-typed on purpose: installs flip between integer and string for `code`, so it decodes through `json.RawMessage` and accepts `1` or `"1"`. Payment surfaces come back as any of `payurl` / `payurl2` / `qrcode` / `img`; all three are packed into the stored `qr_code` column as JSON so adding one needed no migration.

### Invoices (fapiao)

Invoices are denominated in **CNY** even though the wallet is USD, because a fapiao always is. `InvoiceableCNY` computes `available = paid − locked − issued`: the sum of CNY across paid orders, minus pending invoice requests, minus already-issued ones. `CreateInvoice` re-checks the availability gate *inside* the transaction, so concurrent requests can't over-invoice.

User routes: `GET /api/wallet/invoice/summary`, `GET|POST|DELETE /api/wallet/invoice/titles[/:id]`, `GET /api/wallet/invoice/title-suggest`, `GET|POST /api/wallet/invoices`, `GET /api/wallet/invoices/:id/download`. Operator side: `GET <admin_path>/api/invoices`, `POST .../:id/issue`, `POST .../:id/reject`, `GET .../:id/download`. Admin-uploaded PDFs land in `invoice.pdf_dir` (default `<config-dir>/invoices/`, created lazily mode `0700`).

The company-name autocomplete proxies an unauthenticated third-party suggest API. It is IP-rate-limited upstream; exceeding it degrades to matching against the token's own saved titles.

### Email and inbox

`internal/saas/resend/` is a thin Resend client. **Every part of it is optional.** With no `resend_api_key` the client is still constructed and `Send` returns `ErrDisabled`, which callers treat as a soft warning — the user can still apply for an invoice, the admin can still upload the PDF; only the automatic email degrades.

Inbound mail is the reply channel: `POST /api/webhooks/resend-inbound` verifies the webhook signature against `resend_webhook_secret` and files the message into an admin inbox (`GET <admin_path>/api/inbox`, `/:id`, `DELETE /:id`, `/:id/attachments/:aid`). With no secret configured the route returns 503 — it must be deliberately configured before inbound mail will land.

### Configuration

```yaml
saas:
  enabled: false
  # db_path: saas.db
  # site: CPA-Claude
  payment:
    base_url: https://example-gateway.invalid
    pid: ""            # empty pid or key → MockGateway (dev only)
    key: ""            # never logged
    notify_url: "https://api.example.com/api/wallet/notify"   # MUST be publicly reachable
    return_url: "https://api.example.com/status/"             # optional
  exchange:
    refresh_interval_min: 60
    fallback_cny_per_usd: 7.2
  invoice:
    # pdf_dir: invoices
    resend_api_key: ""
    resend_from: "Example <billing@example.invalid>"
    ops_email: "ops@example.invalid"
    resend_webhook_secret: ""
```

`saas.db` is included in the backup manifest; see [[Operations]] and [[Configuration]].

---

## 8. Advisor sub-model billing

The `advisor-tool-2026-03-01` beta lets Anthropic run a stronger model as a server-side sub-call inside one `/v1/messages` response. Those tokens are **not** in the top-level usage totals, so they are parsed, priced under the sub-model's own name, settled separately, and emitted as their own request-log row — while the parent request count stays at 1.

The wire shape, the cumulative-iterations trap, and `recordSubUsage` are documented in [[Anthropic-Forward-Path]].

---

## See also

- [[Credential-Pool]] — what consumes `WeightedTotal`, and how group scoping picks a credential
- [[Anthropic-Forward-Path]] — where in `forward()` the gates sit, and advisor sub-usage
- [[Codex-Path]] — the Codex multiplier, WebSocket per-turn billing, and `client_max_sessions`
- [[Admin-Panel]] — where all of this is displayed, and the request-log index behind it
- [[Configuration]] — every knob named above
- [[Operations]] — backups, retention, and the `export-requests` escape hatch
