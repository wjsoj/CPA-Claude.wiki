# Credential Pool

The pool is the scheduler that sits between a client request and an upstream account. It answers one question per request — *which credential serves this?* — and then spends the rest of its life deciding when a credential that went wrong is allowed back.

Almost none of this code lives in this repository. The pool, the credential type, and the health state machine are all in the external module **`github.com/wjsoj/cc-core`** (`auth/` package). This repo wires them up and decides what to do with the verdicts. Paths below are labelled: `cc-core auth/pool.go:200` vs `internal/server/proxy.go:284`.

See also [[Architecture-Overview]] for how the pool is shared between the two endpoints, [[Anthropic-Forward-Path]] and [[Codex-Path]] for what happens after a credential is picked, and [[Operations]] for the admin-side recovery actions.

---

## 1. The credential model

Everything the pool schedules is an `auth.Auth` (cc-core `auth/types.go:44`). One struct covers both kinds; `Kind` decides which half of the fields matter.

| | `KindOAuth` | `KindAPIKey` |
|---|---|---|
| Secret | `AccessToken` + `RefreshToken`, auto-refreshed | `AccessToken` is the literal key |
| Concurrency | `MaxConcurrent` slots (0 = unlimited) | ignored — unlimited |
| Scheduling | least-recent-usage load balancing | operator-ranked by `Order`, first viable wins |
| Auto-retirement | yes — sticky hard failure | **never** — bounded quarantine only |
| Sidecar traffic | yes (see [[Anthropic-Forward-Path]]) | no |
| `ModelMap` / `BaseURL` / `PriceMultiplier` | ignored | honoured |

Credentials are files. `LoadAuthDir` (cc-core `auth/oauth.go:381`) reads every `*.json` in the auth directory, dispatching on the `type` field: `claude` → Anthropic OAuth, `codex`/`openai`/`chatgpt` → Codex OAuth, `apikey`/`anthropic_api_key` → Anthropic key, `openai_api_key`/`codex_api_key` → OpenAI key. A file that fails to parse is logged and skipped, never fatal — one bad file cannot stop the server booting. The one hard error is a **duplicate Anthropic `account_uuid`** across two files (`ErrDuplicateClaudeAccountUUID`), which is refused at load and again at `Pool.AddOAuth`.

### Shape of an OAuth credential file

Placeholder values only — never commit a real one.

```json
{
  "type": "claude",
  "provider": "anthropic",
  "access_token": "sk-ant-oat01-EXAMPLE",
  "refresh_token": "sk-ant-ort01-EXAMPLE",
  "email": "someone@example.invalid",
  "expired": "2030-01-01T00:00:00Z",
  "account_uuid": "00000000-0000-0000-0000-000000000000",
  "organization_uuid": "00000000-0000-0000-0000-000000000001",
  "organization_type": "claude_max",
  "organization_rate_limit_tier": "default_claude_max_20x",
  "max_concurrent": 5,
  "group": "team-a",
  "proxy_url": "socks5://127.0.0.1:1080",
  "label": "example",
  "disabled": false,
  "host_profile": { "…": "…" }
}
```

An API-key file is smaller: `type`, `api_key` (with `key` / `access_token` tolerated as spellings), plus optional `base_url`, `model_map`, `order`, `price_multiplier`, `group`, `proxy_url`.

### The append-only tolerance rule

`parseFile` (cc-core `auth/oauth.go:71`) never uses a strict struct decode for the optional fields. Every one goes through the `_ = raw["field"].(T)` comma-ok pattern:

```go
accountUUID, _  := raw["account_uuid"].(string)
stripThinking, _ := raw["strip_thinking"].(bool)
if v, ok := raw["max_concurrent"].(float64); ok { maxConcurrent = int(v) }
```

The consequence is the convention: **credential-file fields are append-only.** A file written before a field existed still loads with a sensible zero value; a file written by a newer build still loads on an older one. `saveAuth` also round-trips unknown keys rather than dropping them, so a rollback does not silently erase state a newer build added. Only `access_token`/`refresh_token` (OAuth) and `api_key` (key) are actually required.

### Per-credential proxy

`ProxyURL` is per credential and is validated at parse (`validatedProxyValue`) and again at `AddOAuth`. A credential with no proxy inherits the pool-wide `defaultProxy` passed to `NewPool` (cc-core `auth/pool.go:87`). This matters because upstream identity is IP-bearing: a credential that logged in through a given egress should keep using it. See [[Configuration]] for how the default is set.

### Groups

`Group` gates which client tokens a credential may serve. `NormalizeGroup` (cc-core `auth/types.go:18`) folds `""` and `"public"` together, lowercases the reserved `"new"`, and preserves everything else case-sensitively. Selection is tiered rather than exact-match — see below.

The `"new"` group carries a **scheduled downtime**: `isGroupIdleNow` (cc-core `auth/schedule.go:73`) withholds its credentials for 10 whole-hour windows per local day, chosen deterministically from the date so every instance agrees. A credential inside an idle hour behaves exactly like a transient quota miss.

### `max_concurrent`

The OAuth slot cap. `0` means unlimited. It is a cap on *distinct active sessions*, not on in-flight HTTP requests — see the next two sections, because the difference is the whole design.

---

## 2. `Pool.Acquire`

`Acquire` (cc-core `auth/pool.go:171`) is a thin wrapper over `AcquireWithOptions` (`auth/pool.go:200`) that sets `AllowAPIKeyFallback: true`. The signature:

```go
Acquire(ctx, provider, clientToken, clientGroup, clientModel, sessionID string, excludeIDs ...string) *Auth
```

### Tiers before anything else

Selection runs over an ordered list of *tiers*, each a set of allowed credential-group values:

1. the client's own group, if it is a named group other than `new`
2. the shared tier — `{"new", ""}` (the reserved NEW group and the public pool, same priority)

A client already scoped to `new` or public has only the shared tier. Each tier is tried fully (OAuth first, then API keys) before falling through to the next.

### The algorithm

```mermaid
flowchart TD
    A[AcquireWithOptions] --> B[gc expired sessions]
    B --> C{sticky assignment<br/>for provider|token|sessionID?}
    C -->|yes, healthy, in an allowed group,<br/>not excluded, has spare slot| D{group upgrade<br/>available?}
    C -->|no / unhealthy / excluded| F[clear stickiness]
    D -->|no| E[EnsureFresh, return it]
    D -->|yes — client is group-scoped<br/>but sticky on the shared tier| F
    F --> G[for each tier]
    G --> H[pickOAuthLocked:<br/>allowed group + provider + not excluded<br/>+ usable + has a free slot]
    H -->|candidate| I[EnsureFresh]
    I -->|ok| J[stamp session, return]
    I -->|refresh failed| K[exclude, loop]
    K --> H
    H -->|none| L{AllowAPIKeyFallback?}
    L -->|no| G
    L -->|yes| M[first API key in Order:<br/>provider + tier + not excluded + not disabled<br/>+ not hard-failed + not in quota cooldown<br/>+ not quarantined + group not idle]
    M -->|hit| J
    M -->|miss| G
    G -->|tiers exhausted| N[return nil]
```

**Sticky reuse** is checked first. The key is the slot key `provider|clientToken|sessionID` (`slotKey`, cc-core `auth/pool.go:73`) — providers are never collapsed, so a token hitting both the Claude and Codex endpoints holds two independent stickiness chains. Reuse requires the credential to still exist, still be OAuth, still be in an allowed group, still match the provider, and still pass `oauthUsableLocked`. It also requires it not be on the exclude list — a sticky credential the current request already tried is released rather than handed back.

One subtlety: a group-scoped client that is currently sticky on a *shared-tier* credential is **upgraded** back to its own group as soon as a group credential has capacity (cc-core `auth/pool.go:253`). Without that check, a client that overflowed to public during a busy minute would stay pinned there for the whole active window.

**OAuth selection** is `pickOAuthLocked` (cc-core `auth/pool.go:550`). Every candidate must be in the tier's group set, match the provider, not be excluded, pass `oauthUsableLocked`, and have `active < MaxConcurrent` (or an unlimited cap). Among survivors the winner is the one with the **lowest cost-weighted recent token usage**, from the `usageLoad` callback installed by `SetUsageLoadFunc` — a rolling ~5h window weighted input 1×, cache_create 1.25×, cache_read 0.1×, output 5× (see [[Billing-and-Usage]]). Ties break on credential ID for determinism.

> **Correction to older prose:** selection is *not* fewest-active-sessions. Slot count is a **filter** (any credential with a free slot is equally eligible); the **ranking** is weighted usage. The distinction is deliberate — ranking by slot count would penalise a credential that happens to have several cheap sessions on it, while ranking by weighted usage spreads load toward the credential doing less real work, and stops a cache-heavy client from starving a credential out on near-free `cache_read` volume.

**API-key fallback** runs after OAuth in the *same tier*, and only when `AllowAPIKeyFallback` is set. Keys are kept sorted by `Order` (ascending, stable — `sortAPIKeysLocked`), so the first viable key is the highest-priority one. The gate exists because upstream relay keys may be billed at a markup; when a client token has not opted in, the pool `continue`s to the next tier rather than serving from a key.

Two options round it out (`AcquireOptions`, cc-core `auth/pool.go:148`):

| Option | Effect |
|---|---|
| `AllowAPIKeyFallback` | gates the per-tier key fallback and API-key-only models |
| `APIKeyOnly` | skips OAuth entirely — used to replay a request that a *local* OAuth preparation step rejected, from its untouched original body. Still requires `AllowAPIKeyFallback`. |
| `ExcludeIDs` | credential IDs this request already tried |

### What `exclude` does

`exclude` is what makes the failover loop terminate. `forwardWithFailover` (`internal/server/proxy.go:284`) accumulates every credential it has tried into `tried`, passes it as `ExcludeIDs` on the next round, and stops when `Acquire` returns `nil` — i.e. when every healthy credential has been tried. Without it the sticky logic would hand back the same failing credential until the session expired.

`maxAttempts = 12` (`internal/server/proxy.go:285`) is a backstop against a pathologically large all-failing fleet, not a target. The normal exit is the first success, or `Acquire` returning nil.

### `AcquireMulti`

`AcquireMulti` / `AcquireMultiWithOptions` (cc-core `auth/pool.go:380`) walk several client groups in priority order and return *which* group served, so billing can look up the right multiplier. Exclusions propagate across all group attempts. Identical to `Acquire` for a single group.

---

## 3. Sessions

A **session** in pool semantics is not an HTTP request and not a TCP connection. It is a slot, keyed `(provider, clientToken, sessionID)`, that stays alive as long as its `lastSeen` is within `ActiveWindow` (default 5 minutes, `active_window_minutes`). `gcLocked` drops anything older on every `Acquire`.

`activeCountLocked` counts *distinct* sessions pinned to a credential — which is what `MaxConcurrent` limits.

### Where `sessionID` comes from

`clientSlotID` (`internal/server/proxy.go:472`), in order:

| Client | Header | Result |
|---|---|---|
| Claude Code CLI | `X-Claude-Code-Session-Id` | one slot per CLI window |
| Codex CLI | `Session_id` | one slot per CLI session |
| Raw API caller | neither | `""` → one slot per `(provider, token)` |

So one user with N windows open presents as N independent sessions and can be spread across N different credentials — which is exactly what N genuine users of one account would look like upstream.

### Why the caps key differently

This is the part worth getting right:

| Thing | Keyed on | Why |
|---|---|---|
| Pool slot / `max_concurrent` | `provider \| token \| sessionID` | models real upstream concurrency: N windows = N sessions |
| Per-token RPM | `provider \| token` (`internal/server/proxy.go:196`) | a client must not multiply its own rate budget by opening more windows |
| Per-token in-flight concurrency | `provider \| token` (`internal/server/proxy.go:244`) | same |

If the RPM gate also keyed on `sessionID`, a client could mint a fresh session UUID per request and have no rate limit at all. If the slot key did *not* include `sessionID`, a heavy multi-window user would be pinned to a single credential. Both caps are scoped per provider so Claude saturation never blocks a token's Codex traffic.

### Contracts

| Method | Contract |
|---|---|
| `Release(provider, token, sessionID)` | stamps `lastSeen = now`, extending the active window. Called **once per request** on every exit path in `forwardWithFailover`. Arguments must match the paired `Acquire` exactly. |
| `Unstick(provider, token, sessionID)` | clears `authID` so the next `Acquire` picks fresh. Called when an upstream error suggests the credential is bad (`internal/server/proxy.go:891`). Does not delete the session or free the slot. |
| `SessionsHeld(provider, token, sessionID) (held int, already bool)` | how many live slots this token holds, and whether `sessionID` is one of them. |

`SessionsHeld` exists for the Codex WebSocket ingress. Slots are not held for equal durations: an HTTP request holds one for seconds, a WS session for as long as the socket is open — up to an hour. A handful of WS users can therefore sit on most of a provider's capacity while the fleet is perfectly healthy. The `client_max_sessions` gate refuses only slots the token does *not* already hold (that is what `already` is for), so an established session is never torn down mid-conversation. See [[Codex-Path]].

---

## 4. Health state machine

Health lives on the credential itself (cc-core `auth/types.go`), not in the pool. The pool only reads it.

| Method | Touches | Notes |
|---|---|---|
| `MarkSuccess` | `LastSuccess`; zeroes `ConsecutiveFailures`, `Consecutive429s`, `Consecutive401s`, `QuarantineUntil`, `QuarantineStrikes` | the only thing that resets any counter |
| `MarkFailure(reason)` | `LastFailure`, `ConsecutiveFailures++` | OAuth: auto-hard-fails at the threshold. API key: trips the quarantine instead |
| `MarkHardFailure(reason)` | OAuth: sticky `HardFailureAt`. API key: `ConsecutiveFailures++` and quarantine on the **first** strike | for definitive signals (account disabled, `invalid_grant`) |
| `MarkRateLimited(reason) int` | `Consecutive429s++`, returns the count | deliberately does **not** touch `ConsecutiveFailures`/`LastFailure` — normal throttling shouldn't paint the panel red |
| `MarkAuthRejection(reason) int` | `Consecutive401s++`, returns the count | same isolation as above |
| `MarkUsageLimitReached(resetAt)` | `QuotaExceededAt` + `QuotaResetAt` | the ordinary 5h/weekly subscription signal. Explicitly does **not** advance `Consecutive429s` |
| `MarkModelRateLimited(scope, resetAt)` | one entry in `ModelRateLimits` | model-family-scoped; the credential keeps serving every other model |
| `MarkClientCancel(reason)` | `LastClientCancel` only | admin visibility. Health-neutral — the credential did nothing wrong |

### Thresholds (verified in cc-core `auth/types.go`)

| Constant | Value | Meaning |
|---|---|---|
| `healthGrace` | 2 min | a single stale failure stops counting after this |
| `degradedProbeAfter` | 5 min | a degraded credential is re-probed after this |
| `hardFailureThreshold` | **5** | consecutive `MarkFailure`s that auto-hard-fail an OAuth credential |
| `rateLimit429HardFailureThreshold` | **15** | consecutive 429s presumed to be a stealth ban |
| `auth401HardFailureThreshold` | **8** | consecutive definitive 401s with the refresh token still working |
| `apiKeyQuarantineThreshold` | **3** | consecutive failures that pause an API-key channel |

The 401 threshold is deliberately generous: `EnsureFresh` mints a new access token and the upstream invalidates the old one the instant refresh completes, so any request that captured the old bearer and is still on the wire during the rotation window comes back 401. A busy account orphans one or a few requests into 401 after every proactive refresh. Hard-failing on that would pull a paying subscription offline for a race condition.

### Why API keys never auto-hard-fail

API keys are operator-managed BYOK / relay channels. A run of transient 500s on a shared relay must not pin a working key offline waiting for a human — so `MarkFailure` and `MarkHardFailure` both skip the sticky escalation when `Kind == KindAPIKey` (cc-core `auth/types.go:494`, `:694`).

That exemption alone left the opposite failure mode: a comprehensively broken channel (revoked key, dead relay) stayed in rotation forever, and every request paid a full upstream round-trip to rediscover the same failure. The fix is a **circuit breaker** rather than a re-introduction of stickiness — `QuarantineUntil` is a *deadline*, never a flag:

| Strike | Pause |
|---|---|
| 1 | 10s |
| 2 | 30s |
| 3 | 2m |
| 4 | 5m |
| ≥5 | 15m |

with ±20% jitter, so a fleet of keys knocked out by one shared fault does not come back at the identical instant and re-open together. Three strikes for ordinary weather; **one** strike for a definitive credential rejection (`MarkHardFailure`), because a 401 needs no corroboration. When the deadline passes the circuit goes half-open: the channel is offered to the very next request. `MarkSuccess` clears the strike count — only real recovery restarts the backoff ladder.

### Sticky hard failures and the daily reset

An OAuth hard failure is permanent until an operator clicks *Clear* in the panel (`ClearFailure`). The one automated escape is `RunDailyAnthropicAPIKeyReset` (cc-core `auth/pool.go:963`): at each local midnight, `ResetUnhealthyAnthropicAPIKeys` clears failure + quota state on every unhealthy **Anthropic API-key** credential that is not admin-disabled, so a transient overnight relay outage does not leave keys parked forever. OAuth credentials and OpenAI keys are deliberately untouched.

### State diagram

```mermaid
stateDiagram-v2
    [*] --> Healthy: loaded / never used
    Healthy --> Degraded: MarkFailure (ConsecutiveFailures >= 2)
    Degraded --> Healthy: MarkSuccess
    Degraded --> Degraded: re-probe after degradedProbeAfter, fails again
    Degraded --> HardFailed: ConsecutiveFailures >= 5 (OAuth only)

    Healthy --> Cooldown: MarkUsageLimitReached / ReportUpstreamError 429·403·401
    Cooldown --> Healthy: QuotaResetAt passes (auto-clears)
    Cooldown --> HardFailed: Consecutive429s >= 15 (suspected stealth ban)

    Healthy --> HardFailed: MarkHardFailure — ban body, invalid_grant
    HardFailed --> Healthy: operator ClearFailure
    HardFailed --> Healthy: daily midnight reset (Anthropic API keys only)

    Healthy --> Quarantined: API key, 3 consecutive failures (or 1 definitive)
    Quarantined --> Healthy: deadline passes + MarkSuccess on the probe
    Quarantined --> Quarantined: probe fails, next backoff step

    Healthy --> Disabled: operator toggle
    Disabled --> Healthy: operator toggle
```

`ModelRateLimits` is intentionally absent from this diagram — a model-scoped limit never changes the credential's account-wide state. It only makes `oauthUsableLocked` skip the credential for models in that family (cc-core `auth/pool.go:525`).

---

## 5. Transient vs credential errors

**This classification is load-bearing.** Get it wrong in the permissive direction and you retry a dead credential; get it wrong in the strict direction and you take a healthy fleet dark.

`IsTransientNetErr` (cc-core `auth/retry.go:76`) returns true for `syscall.ECONNRESET`, `syscall.EPIPE`, `io.EOF`, or any error whose string contains one of `transientErrFragments`:

| Fragment | What it is |
|---|---|
| `connection reset by peer` | CF edge RST, often mid-TLS-handshake under new-connection rate limiting |
| `broken pipe` | write to a closed socket |
| `unexpected EOF` | truncated response |
| `http2: server sent GOAWAY` | peer draining a connection |
| `PROTOCOL_ERROR` | what CF returns when it tears down an h2 stream |
| `REFUSED_STREAM` | explicit "I never started this stream" — replay is unconditionally safe |
| `http2: client conn not usable` | pooled `ClientConn` died between the reservation check and the write |
| `http2: no cached connection` | same, other side of the race |
| `http2: client connection lost` | the conn was handed out, the request written, then the tunnel died |

Matching is plain substring, on purpose: the h2 stack wraps these in several layers (`stream error: stream ID 23; PROTOCOL_ERROR; received from peer`) and a handshake reset surfaces as `utls handshake …: read tcp …: read: connection reset by peer`.

### The rule

A transient wire flap is retried **on the same credential** and must **not** call `MarkFailure`. `retryRoundTripper` (cc-core `auth/retry.go:108`) does the replay with backoffs of 300ms / 700ms / 1.4s / 2.5s and ±25% jitter — worst case ~5s added latency, always bounded by the request context. It is conservative by design:

- only when the error arrives **before** any response — once a `*http.Response` exists it is handed to the caller untouched, never retried mid-stream
- only when the request is replayable — no body, or `GetBody` set so it can be rewound
- context cancellation ends the loop immediately

Both forward paths honour the same verdict. `internal/server/codex_oauth_proxy.go:110` logs `transient net error survived same-cred retries … deferring to outer loop without MarkFailure`; `codex_proxy.go:661` delegates straight to `auth.IsTransientNetErr` specifically so the transport retry and the "fail over without `MarkFailure`" decision stay in lockstep.

> ### Why this exists
>
> A 2026-07 Codex outage. A Cloudflare edge killed pooled HTTP/2 connections, and h2 fails *every in-flight stream on a connection at once* with `http2: client connection lost`. That fragment was not yet classified transient, so a single dead connection produced a burst of `MarkFailure` calls landing in the same second. Bursts of five crossed `hardFailureThreshold` on otherwise-perfect credentials, one after another, and took the whole Codex pool dark — while the accounts themselves were entirely fine. The fragment list and the degraded self-recovery rule below are both scar tissue from that incident.

Note the separate, complementary classification on the HTTP-status side: `classifyUpstreamStatus` (`internal/server/upstream_health.go:67`) splits 4xx rather than treating it as one bucket. A 400/404/413/422 is `faultClient` — the *request* is wrong, every credential would say the same, so it is forwarded verbatim, never retried, and never touches health. Counting a client's malformed body toward a circuit breaker would let one broken caller trip the breaker for everyone sharing the channel. 408 and 429 are the in-range exceptions (`faultUpstream`); 401/402/403 are `faultCredential`.

---

## 6. Degraded self-recovery

`IsHealthy` (cc-core `auth/types.go:746`) for an OAuth credential, after the disabled / hard-failed / quota checks:

```go
if a.LastFailure.IsZero()                 { return true }   // never failed
if a.LastSuccess.After(a.LastFailure)     { return true }   // recovered
if a.ConsecutiveFailures < 2 && time.Since(a.LastFailure) > healthGrace { return true }
if time.Since(a.LastFailure) > degradedProbeAfter { return true }   // re-probe
return false
```

The last clause is the important one. Without it, `ConsecutiveFailures >= 2` is a **terminal state**, via a closed loop:

```mermaid
flowchart LR
    A[2 failures] --> B[IsHealthy false]
    B --> C[oauthUsableLocked skips it]
    C --> D[Acquire never picks it]
    D --> E[no request ever runs]
    E --> F[MarkSuccess never called]
    F --> G[counter never resets]
    G --> B
```

A brief upstream flap that lands two failures on *every* credential of a provider would take the entire pool dark until an operator cleared each one by hand. The 5-minute re-probe breaks the cycle: one request is let through, and it either succeeds (`MarkSuccess` resets the counter, credential fully back) or fails (`LastFailure` moves forward, re-quarantining it for another interval while the counter climbs toward `hardFailureThreshold` — the intended terminal state for a genuinely dead credential).

API keys are excluded from this heuristic entirely (cc-core `auth/types.go:769`) — they are governed by the bounded quarantine instead, which always expires. `HealthSnapshot` re-implements the same ladder without re-taking the lock, so the admin panel and the router never disagree about a credential's state.

---

## 7. `ReportUpstreamError`

`Pool.ReportUpstreamError(a, status, resetAt)` (cc-core `auth/pool.go:993`) is the shared status→health mapping used by both the Anthropic and Codex paths. Changes here ripple everywhere.

| Status | Action | Cooldown |
|---|---|---|
| 429 | `MarkRateLimited` (advances the stealth-ban counter) | `Retry-After` if given, else the escalating ladder below |
| 403 | `MarkQuotaExceeded` | `Retry-After` if given, else 1 min |
| 401 | `MarkQuotaExceeded` | 1 min — `Retry-After` is deliberately **ignored**, it is usually an unrelated rate-limit hint |
| 529 | `MarkFailure` only | none — upstream overloaded, transient |
| other 5xx | `MarkFailure` only | none |

The 429 cooldown grows with consecutive hits and no intervening success (`rateLimit429Cooldown`, cc-core `auth/pool.go:1053`): 30s → 1m → 2m → 5m → 10m cap. Without the ramp a stealth-banned account gets recycled into rotation within seconds of every "ready now" tick, which is what makes it look merely degraded in the panel until the 15-strike hard-failure finally fires.

### Stealth-ban detection

Anthropic sometimes serves bans as endless 429s rather than a clean 401/403. Two independent detectors cover it:

1. **Body-based, immediate.** `isAccountBanBody` (`internal/server/proxy.go:800`) matches `organization has been disabled` / `account has been disabled`, which arrive with 401/403 and occasionally 400 — straight to `MarkHardFailure`.
2. **Counter-based, gradual.** `MarkRateLimited` promotes to sticky hard-failure at 15 consecutive 429s with zero successes.

The Anthropic path picks between four flavours of 429 before falling back to `ReportUpstreamError` (`internal/server/proxy.go:823`), in order of signal reliability:

| Signal | Handling |
|---|---|
| `anthropic-ratelimit-unified-status: rejected` + a reset stamp | `MarkUsageLimitReached(resetAt)`, or `MarkModelRateLimited(scope, resetAt)` when the rejection is model-family-scoped |
| body `Claude AI usage limit reached\|<unix-ts>` | `MarkUsageLimitReached(resetAt)` |
| long-context rejection | *nothing* — request-level, every credential rejects it, no cooldown and no retry |
| anything else | `ReportUpstreamError` → the 15-strike accumulator decides |

Only the first two are real quota signals, and both deliberately avoid advancing `Consecutive429s` — an account that is simply out of its 5h allowance is not a stealth-ban candidate.

The refresh path has its own authoritative terminal signal: an `invalid_grant` on token refresh calls `MarkHardFailure` directly (cc-core `auth/oauth.go:788`), because a revoked refresh token is not ambiguous.

---

## 8. Pool exhaustion

When `Acquire` returns nil and no genuine upstream error was withheld, `poolUnavailable` (`internal/server/proxy.go:402`) explains *why*, so a caller learns whether waiting will help. It walks `Pool.Status()`, filters to the requested provider (skipping API keys the token isn't eligible for), and bins each credential:

| Bin | Test |
|---|---|
| `disabled` | `Auth.Disabled` |
| `hardFailed` | `HealthSnapshot().hardFailure` |
| `cooling` | `QuotaResetAt` in the future — tracks the soonest |
| `degraded` | `!healthy` and not the above |
| `saturated` | `MaxConcurrent > 0 && ActiveClients >= MaxConcurrent` |

| Condition | Message | `Retry-After` |
|---|---|---|
| `total == 0` | no credentials of this provider are configured | — |
| `hardFailed + disabled == total` | need an operator to clear them; retrying will not help | **none** |
| `cooling > 0` | all rate-limited / out of quota; earliest resets in *X* | seconds until soonest |
| `degraded > 0` | temporarily degraded after upstream errors, being re-probed | 30 |
| `saturated > 0` | all at their concurrency limit, too many requests in flight | 5 |
| fallthrough | no credential currently available | 15 |

The distinction the header encodes is transient-vs-not: cooldowns and degraded re-probes come back on their own, so backing off is correct; hard-failed and disabled do not, so `Retry-After` is deliberately omitted rather than sending the client into a pointless loop. Saturation is neither — the fleet is healthy and simply busy. When credentials *were* tried and all bounced, the message is prefixed with `tried all N available <provider> credentials …` (`internal/server/proxy.go:327`).

One thing that never reaches this function: if any attempt withheld a real upstream error (a 429 with a genuine `Retry-After`), that response is **replayed verbatim** instead of a synthetic 503, so clients like Claude Code back off correctly (`surfaceDeferred`, `internal/server/proxy.go:297`).

Behaviour here is pinned by `internal/server/pool_unavailable_test.go`.

---

## 9. Adding credentials

### Anthropic OAuth — path 1: PKCE browser flow

The admin panel's *Sign in with Claude* button. `StartLogin` (cc-core `auth/login.go:106`) mints a 32-byte verifier and 32-byte state — both 43-char base64url-no-padding, matching real Claude Code exactly, so the length distribution of those two fields cannot distinguish us from the vendor CLI. `buildAnthropicAuthURL` (`auth/login.go:157`) hand-builds the query string rather than using `url.Values.Encode`, because real CC's axios serializer preserves object insertion order and `Encode` would alphabetize.

The user approves in a browser, is redirected to `http://localhost:54545/callback`, and pastes the code (`ParseCallback` accepts a raw `code#state`, a fragment, or a full URL). `FinishLogin` → `finishAnthropicLogin` (`auth/login.go:283`) POSTs an **ordered struct** (`grant_type, code, redirect_uri, client_id, code_verifier, state`) to `platform.claude.com/v1/oauth/token` under `axios/1.15.2`, bracketed by the same unauthenticated pre-login and authenticated post-login probes the real CLI fires, over the same proxy client so they egress from the credential's eventual IP.

The response yields `account.uuid`, `account.email_address`, and `organization.uuid`, all persisted — `account_uuid` is what anchors `SimIdentity` for the fingerprint layer (see [[Anthropic-Forward-Path]]). `writeAnthropicLoginCredential` refuses to overwrite a file that belongs to a *different* account (`ErrCredentialFileAccountMismatch`).

### Anthropic OAuth — path 2: session cookie

`LoginWithSessionCookie` (cc-core `auth/login_session.go:46`). An operator pastes a `claude.com` `sessionKey` cookie (`sk-ant-sid…`) plus a proxy URL. The server builds the identical authorize URL, GETs it with the cookie and full Chrome-shaped navigation headers under uTLS `HelloChrome_Auto`, does **not** follow redirects, and pulls `code` + `state` out of the 302 `Location`.

It then synthesizes a `LoginSession` and calls **`finishAnthropicLogin` verbatim**. Both paths converge on the same token exchange, produce the same `auth.Auth`, and go through the same `Pool.AddOAuth`. Change the exchange and you change both.

**Why the proxy is mandatory.** The function refuses to run without one (`auth/login_session.go:60`), and forces uTLS on regardless of the caller's preference. Driving `claude.com/cai/oauth/authorize` is a *browser* action carrying a *browser* session cookie. If it egresses from a datacenter IP with a Go TLS fingerprint, the request contradicts itself twice over: the cookie says "someone's Chrome on a home connection", the wire says "a server". Cloudflare's checks on `claude.com` are calibrated for exactly that mismatch, and failing them does not just break the login — it puts a challenge/abuse mark on the underlying account whose cookie was presented. The proxy makes the egress match where the session came from; uTLS makes the JA3/JA4 match the browser it came from. Neither is optional, and the refusal is a hard error rather than a warning.

Non-redirect responses are diagnosed rather than swallowed: `200` means the account has not pre-approved Claude Code in a browser yet (or was served an interactive page), `401`/`403` means the cookie is expired or Cloudflare challenged.

### Codex OAuth

`buildCodexAuthURL` / `finishCodexLogin` (cc-core `auth/codex_login.go`) target `auth.openai.com/oauth/authorize` with a 96-byte verifier, a 24-byte state, the vendor flags (`prompt=login`, `id_token_add_organizations`, `codex_cli_simplified_flow`), and a redirect to `http://localhost:1455/auth/callback`. The exchange body is **form-urlencoded**, not JSON. The response carries an `id_token` whose claims are parsed (`auth/codex_jwt.go`) into `chatgpt_account_id` and `chatgpt_plan_type`, which drive upstream headers and the per-plan `/v1/models` catalog. Codex access tokens live ~30 days, so `MinRefreshLeeway` refreshes 5 days early (cc-core `auth/oauth.go:724`).

> Codex OAuth has not been smoke-tested end-to-end against a live ChatGPT subscription in production. The auth layer works; full request/response parity is pending. See [[Codex-Path]].

### API keys

Drop a JSON file in the auth directory, or add one from the admin panel — `Pool.AddAPIKey` inserts it and re-sorts by `Order`. No login flow, no refresh, no sidecar traffic. `ReorderAPIKeys` assigns priority by ID sequence and persists each changed credential outside the pool lock. See [[Admin-Panel]] for the UI and [[Operations]] for rotation.

### Refresh, in the background

`RunRefresher` (cc-core `auth/pool.go:900`) periodically calls `RefreshExpiring`, which runs `EnsureFresh` on every OAuth credential that is neither disabled nor hard-failed. It kicks once immediately at start so a fresh process does not wait a full interval to notice already-stale tokens. `EnsureFresh` double-checks under a per-credential `refreshMu` so concurrent callers never burn a rotating refresh token twice. `Acquire` also calls `EnsureFresh` with a 5-minute leeway on the credential it just picked, and excludes it if the refresh fails.
