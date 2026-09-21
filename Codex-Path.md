# Codex Path

The Codex endpoint is the second of the two independent HTTP engines CPA-Claude
builds (see [[Architecture-Overview]]). It is bound to `auth.ProviderOpenAI`,
listens on its own port (`:8318` by default), and serves OpenAI-shaped routes.
The credential pool, client tokens, pricing catalog, usage ledger, and request
log are shared with the Anthropic engine — only the credential subset and the
body shaping differ. See [[Anthropic-Forward-Path]] for the sibling.

> [!WARNING]
> **The OAuth / ChatGPT-backend branch has not been smoke-tested against a real
> ChatGPT subscription token in production.** The auth-layer paths (token
> exchange, refresh, id_token parsing) work and are covered by tests; full
> request/response parity against `chatgpt.com/backend-api` is pending. The
> WebSocket ingress carries the same caveat and ships disabled by default. If
> you change anything here, exercise **both** the API-key and the OAuth branch —
> they diverge in almost every respect below.

---

## 1. Routes and shapes

The Codex engine is assembled in `internal/server/server.go:336`
(`buildCodexEngine`). Everything under `/v1` sits behind the client-token
middleware; `/healthz` does not.

| Method | Route | Handler | Notes |
| --- | --- | --- | --- |
| `GET` | `/healthz` | inline | `{"status":"ok","endpoint":"codex"}` |
| `POST` | `/v1/chat/completions` | `handleCodexChatCompletions` | OAuth translation and API-key forwarding |
| `POST` | `/v1/responses` | `handleCodexResponses` | both branches |
| `POST` | `/v1/responses/compact` | `handleCodexResponsesCompact` | Codex CLI conversation compaction |
| `GET` | `/v1/models` | `handleCodexModels` | union of plan catalog + upstream probe |
| `GET` | `/v1/responses` | `handleCodexResponsesWS` | **opt-in**, `codex_ws.enabled`; WebSocket upgrade only |

If this endpoint is the "primary" one (Claude disabled), the admin panel,
public `/status`, and the billing routes also mount here.

All four POST handlers are one-liners onto the shared `forward()` loop in
`internal/server/proxy.go` — budget pre-check, RPM gate, concurrency gate,
credential acquisition, failover across credentials. The provider-specific
upstream call is `doForwardCodex` (`internal/server/codex_proxy.go:163`), which
immediately delegates OAuth credentials to `doForwardCodexOAuth`
(`internal/server/codex_oauth_proxy.go:36`).

### Chat Completions and Responses share the OAuth request contract

Since CPA-Claude **v0.19.161** (cc-core **v0.8.137**), OAuth credentials can
serve `/v1/chat/completions` in streaming and non-streaming modes. The shared
`codexoauth.PrepareCodexRequest` translates Chat input to Responses and applies
the Codex normalizer. The transport sends that request to the ChatGPT backend;
`apicompat` maps the output back to Chat Completions, including tool calls and
multi-turn tool results. The original body remains available for API-key
fallback. OAuth-only pools no longer fail the Chat route's former API-key gate.

The backend still streams for ordinary Responses requests. Non-streaming callers
receive an aggregated JSON result; `codexoauth.OutputAccumulator` restores
missing terminal output from `response.output_item.done` events. Native SSE uses
the same accumulator. `response.incomplete` remains a partial result with usage.
`/v1/responses/compact` keeps its separate JSON path.

Malformed local preparation returns 400 without rotating credentials. Failed,
cancelled and truncated translated streams emit error envelopes instead of a
successful `finish_reason=stop`. Retryable failures before output remain eligible
for the existing failover policy; after output starts, the turn is not replayed.
OAuth identity, refresh, credential health policy and billing remain under the
existing contracts. See the [shared alignment specification](https://github.com/wjsoj/cc-core/blob/v0.8.137/docs/codex-oauth-alignment.md)
for normalization details and regression coverage.

### Usage parsing covers both shapes

`extractOpenAIUsageFromJSON` (`codex_proxy.go:549`) accepts either naming
convention off the same struct, so one extractor serves both routes:

| Shape | Input | Output | Cached |
| --- | --- | --- | --- |
| chat/completions | `usage.prompt_tokens` | `usage.completion_tokens` | `usage.prompt_tokens_details.cached_tokens` |
| responses | `usage.input_tokens` | `usage.output_tokens` | `usage.input_tokens_details.cached_tokens` |
| responses (SSE envelope) | `response.usage.input_tokens` | … | … |

`openaiUsage.toCounts` then splits the prompt into `(input − cached)` +
`cached`, because OpenAI bills cached prompt tokens at a discount and the
pricing catalog charges `CacheReadTokens` separately. A payload with all-zero
counters returns an empty `usage.Counts` so partial stream chunks never
over-increment the request counter. See [[Billing-and-Usage]].

---

## 2. The two upstream branches

```mermaid
flowchart TD
    A["POST /v1/chat/completions<br/>/v1/responses{,/compact}"] --> F["forward()<br/>proxy.go"]
    F --> D{"doForwardCodex<br/>a.Kind?"}
    D -->|KindAPIKey| K["api.openai.com<br/>(or BaseURL override)"]
    D -->|KindOAuth| O{"path?"}
    O -->|/v1/chat/completions| R["retry=true<br/>(no MarkFailure)"]
    O -->|/v1/responses{,/compact}| C["chatgpt.com/backend-api<br/>/codex/responses{,/compact}"]
```

### API-key branch — `doForwardCodex` (`codex_proxy.go:163`)

Deliberately minimal. No Codex-CLI mimicry, no uTLS, no body normalization.

| Aspect | Behavior |
| --- | --- |
| Upstream URL | `mimicry.JoinCodexAPIKeyUpstreamURL(baseURL, path)` (cc-core `mimicry/codex_body.go:46`). A bare-origin `BaseURL` keeps the inbound `/v1`; a `BaseURL` that already carries a path (`/v1`, `/codex`, …) is authoritative and the inbound `/v1` is stripped, so a `/v1`-suffixed relay URL no longer doubles into `/v1/v1`. |
| Base URL source | per-credential `BaseURL`, else `config.openai_base_url` (default `https://api.openai.com`) |
| Headers | client's forwardable headers copied through, ingress/hop-by-hop headers stripped, `Authorization: Bearer <key>` swapped in. Nothing else. |
| Body transforms | (a) `usage.EnsureOpenAIStreamUsage` on streaming requests — sets `stream_options.include_usage=true`, but **only on chat/completions bodies** (it keys on the presence of `messages`, cc-core `usage/billing_guard.go:28`); (b) per-credential model rewrite via `a.ResolveUpstreamModel`, with the matching response-side rewrite so `model_map`'d relay vendors keep working. That is all. |
| TLS | plain `auth.ClientFor(proxyURL, false)` — uTLS is off; a BYOK relay has no fingerprint to evade |

**Error mapping** shares `classifyUpstreamStatus` with the Anthropic API-key
path (`internal/server/upstream_health.go`):

| Upstream | Relayed to client? | Health effect |
| --- | --- | --- |
| transport error (client ctx not canceled) | no — `retry=true` | `reportCodexAPIKeyFault(502)` → `MarkFailure` |
| transport error (client ctx canceled) | no — logged 499 | none |
| 429 | no — `retry=true` | `pool.ReportUpstreamError` (Retry-After aware backoff) |
| 401 / 402 / 403 | no — `retry=true` | `MarkHardFailure` — pauses on first strike |
| 5xx | no — `retry=true` | `MarkFailure` — pauses after a few, then exponential backoff and self-probe |
| 400 / 404 / 422 … | yes, verbatim | none (client's own fault) |

The key design point: retryable faults are **never relayed**. Nothing has been
written downstream yet, so the forward loop excludes the credential and tries
the next one transparently. This is what keeps one dead reseller relay from
surfacing 502s to every client while healthy Codex credentials sit idle
(`codex_proxy_test.go` `TestCodexAPIKey5xxRunPausesRelay`,
`TestCodexAPIKeyRejectionPausesImmediately`).

`reportCodexAPIKeyFault` (`codex_proxy.go:424`) carries a long comment about
what it replaced: a 5xx used to be reported as a fixed 45s "quota exceeded"
cooldown, because `MarkFailure` alone could not take an API key out of rotation.
cc-core's API-key circuit breaker removed that constraint, so the classes now
map onto shared machinery and operators stop seeing "quota exceeded" for an
upstream 502.

### OAuth branch — `doForwardCodexOAuth` (`codex_oauth_proxy.go:36`)

| Aspect | Behavior |
| --- | --- |
| Upstream URL | `config.chatgpt_backend_base_url` (default `https://chatgpt.com/backend-api`) + `/codex` + `mimicry.CodexOAuthPath(path)` → `/codex/responses` or `/codex/responses/compact`. A per-credential `BaseURL` overrides the whole base for vendor-relay setups. |
| Headers | `mimicry.ApplyCodexCLIHeaders` (cc-core `mimicry/codex.go`) — pinned `Originator`, `User-Agent` and `Version` for the `codex-tui` identity, `OpenAI-Beta: responses=experimental`, `Authorization: Bearer <access_token>`, `Chatgpt-Account-Id` from the id_token claims, a fresh per-request `Session_id`, `Accept: text/event-stream` (or `application/json` on compact), and `Accept-Encoding: identity`. The client's own `User-Agent` is always overwritten — forwarding e.g. `curl/8.x` gets 403'd at Cloudflare's edge before it reaches OpenAI. |
| Headers deliberately omitted | the TUI-only `x-codex-turn-metadata` / `x-codex-window-id` / `x-codex-beta-features` / `thread-id` set. A proxy has no real workspace or window; fabricating them is a worse fingerprint than omitting them. |
| Body transforms | `mimicry.SanitizeCodexRequestBody` (cc-core `mimicry/codex_body.go:97`): strip the `model-name(effort)` thinking suffix, force `stream:true` and `store:false`, set `include:["reasoning.encrypted_content"]`, promote a bare-string `input` into the canonical message array, drop `service_tier` unless it is `"priority"`, and delete a rejected-field list (`stream_options`, `max_output_tokens`, `temperature`, `top_p`, `truncation`, `user`, `context_management`, …). Two fields are deliberately **left alone**: `previous_response_id` (Codex CLI chains turns on it) and `parallel_tool_calls` (hard-coding `true` broke the gpt-5.6 line's "Responses-Lite" mode, which requires `false`). |
| TLS | `auth.ClientFor(proxyURL, cfg.UseUTLS)` — pooled h2. Connection reuse is load-bearing: chatgpt.com's CF edge rate-limits *new* TCP/TLS connections per IP and RSTs the handshake at quota, which is the classic alternating 200/503 symptom. |
| Response quota capture | `a.CaptureCodexRateLimits(resp.Header)` runs unconditionally — 4xx and 429 responses carry the `x-codex-*` family too, and that is precisely when the snapshot matters most. |

**Error mapping** is materially different from the API-key branch:

| Upstream | Action |
| --- | --- |
| transport error, client ctx canceled | `MarkClientCancel`, log 499, done |
| transient net error surviving cc-core's same-credential backoff | `retry=true`, **no** `MarkFailure`, no request-log row |
| other transport error | `MarkFailure`, `retry=true` |
| 429/401/403 **with a "model is at capacity" body** | `retry=true` only — no account cooldown |
| 429 / 401 / 403 otherwise | `pool.ReportUpstreamError` with a reset time parsed from the body (`resets_at` epoch or `resets_in_seconds`), falling back to `Retry-After` |
| any other ≥400 with a capacity body | `retry=true`, health untouched |
| any other ≥400 | relayed verbatim, logged |

The capacity carve-out is the subtle one and has its own test
(`codex_capacity_test.go` `TestCodexModelCapacityDoesNotFreezeCredential`). "The
selected model is at capacity" is **model-scoped**, not account-scoped: cooling
the credential would take all of its other models offline for a condition that
another account might not even have. Genuine account quota is identified by
usage-limit response bodies and by the proactive probe in §6.

**Response handling** splits three ways:

- **compact path** — single JSON object, read once, usage extracted, passed
  through verbatim (minus `Content-Length` / `Transfer-Encoding` /
  `Content-Encoding`, which no longer describe what we are sending).
- **streaming client** — `streamSSECodexBackend` (`codex_oauth_proxy.go:484`)
  relays frames verbatim through cc-core's shared `stream.Relay`. Three
  behaviors ride along: response headers are committed **lazily**, right before
  the first downstream byte, so a break before any output can still fail over to
  another credential; a `:\n\n` SSE keepalive comment is emitted during 10s
  silent gaps so Caddy/Cloudflare/the client's idle timeout doesn't cut a
  long-thinking stream; and the terminal event
  (`response.completed|failed|incomplete|cancelled|canceled`) is tracked, so a
  truncated upstream is reported instead of being passed off as a clean
  end-of-stream — the root cause of "stream disconnected before completion"
  reports.
- **non-streaming client** — `aggregateCodexResponseStream`, described above.
  Because it buffers everything before writing, a truncated or transient
  upstream is retried cleanly on another credential.

One detail worth preserving: a mid-stream break is classified as *client
cancellation* vs *upstream truncation* using the request context, and only the
latter is logged as an incident. Codex CLI aborts the in-flight request on
Ctrl-C / ESC, which reaches us as the same read error an upstream hang-up would.
Labelling both "truncated" once made roughly 90% of recorded Codex errors
cancellations in disguise, burying the ~0.05% of genuine h2 truncations.

---

## 3. JWT and plan tiers

`cc-core/auth/codex_jwt.go` parses the OAuth `id_token` **without verifying the
signature** — the token was just received over TLS from `auth.openai.com`, so the
issuer already verified it. This mirrors the Codex CLI's own behavior.

Only the claims the proxy routes on are decoded, under OpenAI's custom
namespace:

```jsonc
{
  "email": "someone@example.test",
  "sub": "user-0000",
  "https://api.openai.com/auth": {
    "chatgpt_account_id": "00000000-0000-0000-0000-000000000000",
    "chatgpt_plan_type": "pro",
    "chatgpt_user_id": "user-0000"
  }
}
```

(Values above are placeholders.) `ParseCodexIDToken` is called at login
(`cc-core/auth/codex_login.go`) and again on every refresh
(`cc-core/auth/codex_refresh.go`), so a plan upgrade or account move is picked up
without a re-login. The parsed values land on the credential as `AccountID` /
`PlanType` and are read back through `a.CodexIdentity()`.

`chatgpt_account_id` becomes the `Chatgpt-Account-Id` request header on both the
HTTP and WebSocket upstream paths. `chatgpt_plan_type` drives model visibility.

`auth.NormalizeCodexPlan` collapses OpenAI's labels into four buckets:

| Raw claim | Canonical |
| --- | --- |
| `free` | `free` |
| `plus` | `plus` |
| `pro` | `pro` |
| `team`, `business`, `go` | `team` |
| empty or unrecognized | `pro` |

Unknown defaults to **Pro, the least restrictive** — deliberately favoring
availability over restriction, so a Team/Enterprise label we haven't seen before
is never accidentally clamped to the Free list.

`auth.CodexModelsForPlan` (cc-core `auth/codex_models.go`) then returns that
tier's model list from a flat Go map, so the admin UI can reflect the same
catalog without loading upstream JSON.

`handleCodexModels` (`codex_proxy.go:56`) builds `/v1/models` as the **union**
of two sources, deduplicated:

1. every enabled OAuth OpenAI credential contributes `CodexModelsForPlan(plan)`;
2. the first enabled API-key credential contributes a live probe of the
   upstream's own `/v1/models` (`fetchCodexAPIKeyModels`), so BYOK users see
   exactly what their key is entitled to. A failed probe logs a warning and is
   skipped rather than failing the listing.

Output is OpenAI's shape: `{"object":"list","data":[{id, object, owned_by}, …]}`.

---

## 4. Usage extraction, and the `text/plain` bug class

Streaming usage arrives in the last SSE chunk — for chat/completions when
`stream_options.include_usage` is on (which the proxy always ensures), and for
`/v1/responses` inside the `response.completed` event. `streamSSEOpenAI`
(`codex_proxy.go:487`) parses each `data:` line as it relays it, so billing is
correct for streaming clients without buffering the response.

### The bug

The API-key branch used to choose SSE-vs-JSON parsing from the upstream's
`Content-Type` alone. Some relays (New-API-style gateways, and one production
vendor in particular) stream the `/v1/responses` SSE back as
`text/plain; charset=utf-8`. That fell through to the whole-body JSON parse,
which found no `usage` object in a stream of `data:` lines, and **silently billed
$0** — the "gpt-5.5 billing = $0" incident.

### What the code does now

`responseIsSSE` (`codex_proxy.go:442`) dispatches on the client's `stream` flag
plus **the actual bytes**, not the header:

1. trust `Content-Type: text/event-stream` if present;
2. otherwise `looksLikeSSE(br)` peeks the first 512 bytes off a `bufio.Reader`,
   skips leading blank lines, and checks whether the first real line starts with
   `data:` or `event:`.

`Peek` does not consume, so the same reader is handed to `streamSSEOpenAI`
afterward with nothing lost — `codex_openai_sse_test.go`
`TestLooksLikeSSENonConsuming` asserts exactly that, and `TestResponseIsSSE`
covers the `text/plain` and leading-blank-line cases. The OAuth branch and
sub2api both already dispatched on the requested stream rather than the response
header; this brought the API-key branch in line.

### The wider "fail closed on missing usage" policy

Robustness to the content type is only half of it. The branch also refuses to
invent numbers:

| Situation | Outcome |
| --- | --- |
| non-stream success with no `usage` | **502 to the client**, `reportCodexAPIKeyFault(502)`, nothing billed — a response that cannot be billed is not delivered |
| stream success with no usage (`StreamUpstreamNoUsage`) | bytes already delivered; bill **$0**, withhold `MarkSuccess`, cool the credential so traffic rotates to one that reports usage |
| client hung up mid-stream (`StreamClientCanceled`) | log status 499, bill whatever usage actually arrived, `MarkClientCancel` — health-neutral |

`outcome.Billable(counts)` gates on **observed** usage, never on an estimate.
cc-core's `usage/billing_guard.go` documents why the old estimate fallback was
deleted: audited across 825,929 production rows it billed ~10× over on the input
axis (100% of the prompt at the uncached rate, against ~92% real cache-hit
traffic) while pinning output to a flat 1000, and it could not tell a dropped
usage chunk from a Ctrl-C. The credential's breaker absorbs the cost now, not
the customer's wallet.

---

## 5. The WebSocket ingress

Opt-in via `codex_ws.enabled` (default **false** — it ships dark). Real
codex-tui speaks `/v1/responses` over a WebSocket rather than HTTP POST + SSE,
one long-lived socket carrying many turns. The motivation is protocol-level
ping/pong: a WS survives the multi-second silent gaps (reasoning → answer, tool
thinking) that truncate an idle HTTP SSE stream.

`internal/server/codex_ws.go` is the ingress; `cc-core/codexws` is the upstream
transport (`codexws/dial.go`, `codexws/headers.go`). The relay is a
**passthrough** — the client already speaks the Codex WS protocol, so frames are
forwarded verbatim. Only four things are parsed out, all best-effort: the model
(for acquisition + billing), `previous_response_id` (for the cross-group
boundary, §7), the response id (to bind a conversation to an account), and usage
(carried inside the terminal event).

### Pre-upgrade gates

Everything that can still answer with an HTTP status runs before the upgrade,
because after it no status can be sent — only a WebSocket close frame:

1. token's provider permission,
2. SaaS balance precheck (402 with `Retry-After`),
3. per-`(provider|token)` RPM (multiplied by `codex_concurrency_multiplier`),
4. per-`(provider|token)` concurrency,
5. **session fair-share cap** (below).

### Invariant A — bill per turn, asynchronously

```mermaid
sequenceDiagram
    participant C as codex-tui
    participant P as pumpCodexWS
    participant U as ChatGPT WS backend
    participant Q as billCh (buffered 64)
    participant W as bill goroutine

    C->>P: response.create (turn N)
    P->>U: frame verbatim
    U-->>P: deltas...
    U-->>P: response.completed (usage)
    Note over P: counts.Add(usage)<br/>delta = codexTurnDelta(counts, billed)<br/>billed = counts
    P->>Q: {delta, turnDuration}
    P-->>C: frame verbatim
    W->>W: pricing → SettleCharge → client ledger → 1 requestlog row
    Note over C,U: ...turns N+1, N+2, ... on the same socket...
    C--xP: socket closes
    Note over P: close(billCh); billWG.Wait()<br/>then usage.Record(session totals, cost 0)
```

`codexTurnDelta(cur, billed)` (`codex_ws.go:489`) is the whole invariant in one
pure function: the tokens consumed since the last settled turn — running session
total minus what has already been settled — tagged as exactly one request. It is
pure precisely so the "each turn bills only its own delta, never the running
total" property is directly testable, and `codex_ws_billing_test.go` asserts both
halves: each turn bills its own tokens, **and** the deltas sum back to the
session total, so nothing is double-charged and nothing is lost. The bug it
guards against made a one-hour, 170-turn session look like tens of millions of
cache-read tokens.

Mechanics:

- **A per-session buffered channel** (`codexWSBillQueue = 64`) drained by **one
  goroutine** runs the billing funnel — pricing lookup, SaaS `SettleCharge`,
  client ledger, request log — off the relay's hot path, so a slow database write
  never stalls the next turn's forwarding. This matches sub2api's worker-pool
  shape.
- **A full queue falls back to inline billing**, not to dropping the charge
  (`codex_ws.go:318`). Rare, and it bounds memory too.
- **The channel is drained, not abandoned, on close**: `close(billCh)` then
  `billWG.Wait()` before the handler returns. A normal disconnect loses nothing;
  only an outright process crash can drop turns still queued.
- **The auth's own token ledger is folded in once at close**, with cost
  explicitly zero (`codex_ws.go:336`). The per-turn path already settled cost,
  client billing, and the request log; `usage.Record` at close exists only to
  give the credential its load-balancing weight and token display without
  double-counting the money.
- **One request-log row per turn**, so the admin panel shows each turn's real
  cost as it happens rather than one hour-long row at the end.

What deferring settlement to session close cost, and why it was changed: the
credential's displayed cost lagged its real upstream usage (the quota percentage
ticked up live while total cost sat still), and a mid-stream process restart lost
the **entire session's** billing outright.

### Invariant B — session fair-share cap (`client_max_sessions`)

An HTTP request holds a pool slot for seconds. A WS session holds one for the
whole life of the socket, which chatgpt.com will keep open for up to an hour. Without
a cap, a couple of heavy WS users sit on most of the provider's slot capacity and
everyone else gets 503s from a completely healthy fleet.

The gate (`codex_ws.go:152`) uses cc-core's `Pool.SessionsHeld(provider,
clientToken, slotID)` and refuses **only slots this token does not already
hold**:

```go
if held, already := s.pool.SessionsHeld(provider, clientToken, slotID); !already && held >= maxSess {
```

`already == true` means this exact `(provider, token, sessionID)` slot is one the
token is already holding — a reconnect or continuation — so it is never refused.
An established session is never torn down; only a genuinely *new* slot beyond the
cap is rejected, and it is rejected before the upgrade so the client's user sees
a real 429 with an explanation and `Retry-After`. Default is `0` = unlimited. See
[[Configuration]].

### Credential acquisition and dial

Up to `codexWSMaxAcquire = 4` credentials are tried at dial time.
`AcquireWithOptions` is called with `AllowAPIKeyFallback: false` — the ChatGPT WS
backend only speaks OAuth, and an API-key relay handed back by the pool is
released and skipped. Dial failures classify: 401/403/429 go to
`pool.ReportUpstreamError` + `Unstick`; anything else is `MarkFailure`. Once the
first upstream frame reaches the client, the credential is locked — no silent
switch is possible after bytes are committed.

Upstream headers come from `codexws.BuildUpstreamHeaders` (cc-core
`codexws/headers.go`): the same pinned codex-tui `Originator` / `User-Agent` /
`Version` as the HTTP path, plus `Authorization`, `Chatgpt-Account-Id`,
`Session_id`, and an `OpenAI-Beta: responses_websockets=<date>` marker selected by
`codex_ws.beta_version` (`v2` default, `v1` available). The gorilla dialer owns
the `Upgrade` / `Connection` / `Sec-WebSocket-*` headers, so those must not be set
there.

### Teardown and keepalive

`pumpCodexWS` runs three goroutines: upstream→client, client→upstream, and a 20s
upstream ping ticker that also watches `ctx.Done()` for server shutdown. Teardown
always goes through `stop(code, reason)`, which sends a real WebSocket **Close
frame** before closing. A bare `Close()` is what codex-tui reports as "websocket
closed by server before response completed": mid-turn the socket simply dies with
no frame saying whether the server crashed, the upstream hiccuped, or the turn
finished. The codes distinguish a normal end (`CloseNormalClosure`) from a
retryable upstream drop (`CloseTryAgainLater`) from a restart
(`CloseServiceRestart`). A `midTurn` flag ensures a *clean* upstream close that
lands mid-turn is still surfaced as retryable, because from the client's point of
view the response was truncated either way.

### The ALPN pitfall

**Symptom in production:** the WS dial returned "malformed HTTP response" and
clients saw what looked like garbage bytes. The garbage was **HTTP/2 framing** —
specifically an h2 `SETTINGS` frame, which a WebSocket client cannot parse.

**Mechanism:** a WebSocket `Upgrade` cannot run over HTTP/2, so
`codexws.Dial` passes `[]string{"http/1.1"}` as the ALPN list. But uTLS's preset
Chrome fingerprints **hardcode `ALPN=[h2, http/1.1]` in their spec and ignore
`utls.Config.NextProtos`** — that is the point of a parrot, it reproduces a fixed
ClientHello. So the wire ClientHello still advertised h2, the server picked h2,
and answered in h2 to a client expecting HTTP/1.1.

**Fix** (`cc-core/auth/utls.go:347`, in `DialTLSConn`): build the handshake state
first, then walk the extension list and overwrite the `ALPNExtension`'s
`AlpnProtocols` **in place** before handshaking, so the ClientHello on the wire
actually advertises only the requested protocols. Ordinary HTTP callers pass
`["h2","http/1.1"]` — identical to Chrome's own list and order — so this is a
no-op for the fingerprint everywhere else. `cc-core/auth/utls_alpn_test.go`
(`TestUTLSALPNOverride`) pins the behavior against a local TLS server by asserting
the negotiated protocol.

Related dial-time hygiene: `codex_ws.go:261` truncates the dial error before
logging it, because gorilla renders an unparsed binary upstream reply as a long
`\x`-escaped string that would otherwise dump a screenful.

`codex_ws.force_http` exists in the config struct as an emergency degrade valve
(accept the client WS upgrade but bridge it over the proven HTTP path) — see the
caveat in "Known gaps" below.

---

## 6. Quota refresher

`internal/codexquota/refresher.go` is ~60 lines and does one thing: proactively
refresh the official ChatGPT usage view so a genuinely exhausted account leaves
the scheduler *before* a user request has to discover the limit.

| | |
| --- | --- |
| Started by | `cmd/server/main.go:191`, `go codexquota.Run(ctx, pool, cfg.UseUTLS, 5*time.Minute)` |
| Cadence | immediately on boot, then every 5 minutes until the context is canceled |
| Scope | every enabled, non-disabled **OAuth OpenAI** credential in the pool |
| Per-probe timeout | 30s |
| Upstream | `a.FetchCodexUsage` (cc-core `auth/codex_usage.go`) — `GET /backend-api/wham/usage`, carrying only `Authorization`, `Chatgpt-Account-Id`, and the codex-tui User-Agent (the CLI's own minimal set, not the web portal's browser headers) |

`FetchCodexUsage` owns the authoritative classification: `limit_reached: true`
marks account quota until reset, while transport or probe errors **never**
degrade a credential. The refresher's own error branch just logs — "the usage
endpoint is auxiliary; a failed probe must never freeze a credential that may
still serve traffic."

**Where it surfaces:** the probe persists two things on the credential —
`CodexUsage` (the full snapshot) and a projection of it into the same
`x-codex-*` key space that `CaptureCodexRateLimits` fills from live response
headers. Both are exposed by the admin API as `codex_usage` / `codex_usage_at`
and `codex_rate_limits` / `codex_rate_limits_at` (`internal/admin/admin.go:458`),
which is what renders the primary/secondary quota windows in the panel. There is
also an on-demand probe button behind `POST /api/auths/:id/codex-usage`. See
[[Admin-Panel]] and [[Credential-Pool]].

### 6b. The billing probe — the failure quota cannot predict

`(*Auth).FetchCodexSubscription` (cc-core `auth/codex_subscription.go`, added in
v0.8.66) answers the half of the picture `wham/usage` is blind to. Quota tells
you how much of the current window is left; this tells you whether the account
is still *paid for*.

| Question | Source field |
| --- | --- |
| When did the current term start? | `active_start` (`/subscriptions` only) |
| Which tier, and monthly or yearly? | `plan_type`, `billing_period` |
| Will it renew, or is it cancelled at term end? | `will_renew`, `cancellation_outcome` |
| Is it actually free, and why? | a gratis flag **or** a 100%-off promo — two independent sources |
| Is it about to die for billing reasons? | `is_delinquent` + `grace_period_end_timestamp` |

That last row is the operational point. **A delinquent account serves traffic
normally until its grace period ends, then loses entitlement outright.** No
quota reading, no health state, and nothing in the pool can predict it — the
credential looks perfect right up to the moment it doesn't. This probe is the
only advance warning available.

Two upstream `GET`s, both authorised by the OAuth access token the pool already
holds — no extra cookie, no separate login, no scraping:

| Endpoint | Unique contribution |
| --- | --- |
| `GET /backend-api/subscriptions?account_id=<id>` | `active_start`, seat counts, delinquency timestamps. **`account_id` is mandatory** — without it the endpoint answers `200` with an error envelope rather than a payload, which is exactly the shape that gets mistaken for success. |
| `GET /backend-api/accounts/check/v4-2023-04-27` | the discount block, `created_time`, `has_previously_paid_subscription`. Account-scoped via a map keyed by account id, with a `"default"` alias. |

Neither is a superset of the other, so one call fetches both and merges, and
**partial success counts as success** — the two fail independently and either
alone is worth rendering. An error is returned only when *both* fail, wrapping
both causes.

Like the usage probe, it must never degrade a credential on failure. Unlike the
usage probe, it presents as a **browser XHR** rather than as the Codex CLI,
because that is what the billing portal endpoints see from a real user. The
captured payloads are pinned verbatim in `auth/codex_subscription_test.go` and
should be treated the way `crack/` specs are: the struct field names are
downstream of the captures, not the other way round.

There is **no scheduled refresh** — unlike quota, nothing polls this. It is
triggered by `POST /api/auths/:id/codex-subscription` and cached in memory only,
so it is empty again after a restart. See [[Admin-Panel]] for the derived-view
rules and [[Operations]] for the troubleshooting entry.

---

## 7. Session tracking

`internal/server/codex_session.go` is the multi-tenant safety boundary for
`previous_response_id` continuation.

Codex CLI chains multi-turn conversations by sending the previous response's id
rather than resending context. That id is minted by one specific upstream
account. If a later turn were routed to a *different* account — in particular an
account belonging to a different credential group, i.e. a different tenant — the
upstream rejects it as a session-auth mismatch, and worse, one tenant's
conversation chain would be replayed against another tenant's account.

`codexRespAccountStore` binds `(group, responseID) → authID`:

| | |
| --- | --- |
| Key | `group + "|" + respID` — group-namespaced, which *is* the boundary |
| TTL | 1 hour, swept by a background janitor ticking at the TTL |
| `Bind` | called whenever a relayed event carries `response.id` |
| `Get` | miss ⇒ this chain does not belong to this group's sticky account |

On a miss, the caller **strips** `previous_response_id` from the body
(`removeCodexPreviousResponseID`) so the upstream rebuilds from the full input.
That costs a cold start; it does not cross tenants. Applied both to the WS
session's first frame and to every follow-up client→upstream frame
(`codex_ws.go:196`, `codex_ws.go:449`). An idle conversation that outlives the
TTL simply rotates its sticky account on the next turn, which is acceptable.

The keyspace mirrors sub2api's `{groupID}:{responseID}`, minus the Redis layer —
CPA-Claude is single-process. `codex_session_test.go` covers group isolation,
TTL expiry, and the strip/parse helpers.

---

## Known gaps and stale comments

Flagged for anyone working here:

- **`codex_ws.force_http` is declared but never read.** It exists in
  `internal/config/config.go:27` with a documented meaning (accept the client WS
  upgrade, bridge over the HTTP upstream) and nothing in the codebase references
  it. Setting it currently does nothing.
- **The quota refresher interval is hard-coded** to 5 minutes at the call site;
  it is not a config key.
- **Version-pin comments drift.** `internal/server/codex_ws.go` and
  `internal/config/config.go` still say "codex-tui 0.135.0"; `cc-core/codexws`
  says 0.144.1; the actual pinned constants in `cc-core/mimicry/codex.go` are
  **0.144.4**. The constants are the source of truth. Bumping the target is a
  cc-core change (re-capture, update `cc-core/crack/codex/SPEC.md` and the
  constants together, tag, then bump the dependency here).

---

*See also: [[Architecture-Overview]] · [[Credential-Pool]] ·
[[Anthropic-Forward-Path]] · [[Billing-and-Usage]] · [[Configuration]] ·
[[Operations]]*
