# Anthropic Forward Path

What happens to a single `POST /v1/messages` between the client socket and `api.anthropic.com`.

This is the deepest page in the wiki. Read [[Architecture-Overview]] for the endpoint × provider split and [[Credential-Pool]] for how a credential is chosen before starting here. The OpenAI-shaped twin of this page is [[Codex-Path]].

Two modules are in play, and the distinction matters throughout:

| Module | Where | What lives there |
| --- | --- | --- |
| `CPA-Claude` (this repo) | `internal/server/proxy.go` | the request loop, gating, error classification, billing glue |
| `github.com/wjsoj/cc-core` | `mimicry/`, `sidecar/`, `stream/`, `advisor/`, `auth/` | the fingerprint constants, the sidecar traffic emulator, SSE relay, sub-call accounting |

File references below are `internal/server/proxy.go:58` for this repo and `mimicry/headers.go:38` (cc-core) for the dependency.

---

## 1. `forward()` — the per-request pipeline

`internal/server/proxy.go:58`. Entered from `handleMessages` (`:45`) and `handleCountTokens` (`:49`), both of which just bind the provider and the upstream path.

```mermaid
flowchart TD
    A[read body + peek model/stream] --> B[client-guard UA filter]
    B --> C[token provider gate]
    C --> D[SaaS balance pre-check]
    D --> E[RPM gate, sliding 60s]
    E --> F[concurrency gate, in-flight counter]
    F --> G[forwardWithFailover]
    G --> H{Acquire credential}
    H -->|OAuth| I[doForward]
    H -->|API key| J[doForwardAnthropicAPIKey]
    H -->|nil| K[poolUnavailable → 503]
    I -->|retry=true| G
    J -->|retry=true| G
    I -->|done=true| L[response delivered + billed]
    J -->|done=true| L
```

Ordered steps, with the reason each sits where it does:

| Step | Code | Note |
| --- | --- | --- |
| Slot identity | `clientSlotID` `:472` | reads `X-Claude-Code-Session-Id`, else `Session_id`, else `""`. One CLI window = one pool slot. |
| Client guard | `:97` | blocklist on User-Agent, Anthropic endpoint only, `nil` when disabled. Raw SDKs and scripting clients must not ride the OAuth mimicry layer. |
| Provider gate | `:131` | a client token may be restricted to one provider; reject before any routing work. |
| Balance pre-check | `:145` | SaaS only; also primes the pricing-group lookup needed at settle time. No-op when billing is disabled. |
| RPM gate | `:196` | sliding 60s window keyed `provider|clientToken`. Checked **before** the concurrency gate so a burst of 429s never briefly occupies slots. |
| Concurrency gate | `:240` | in-flight counter, same per-provider key. Claude saturation must not block the same token's Codex traffic. |
| Failover loop | `forwardWithFailover` `:284` | the actual upstream work. |

### `forwardWithFailover`

`internal/server/proxy.go:284`. `const maxAttempts = 12` at `:285`.

Frame that constant correctly: **it is a backstop, not a target.** The loop terminates naturally, because every credential it tries is added to `tried` and passed back as `ExcludeIDs` on the next `AcquireWithOptions` call — so `Acquire` returns `nil` as soon as every healthy candidate has been tried, usually after one. `maxAttempts` only bounds a pathologically large all-failing fleet.

Two outcomes when the pool runs dry:

- A **withheld upstream error** exists (`lastDeferred`) → replay it verbatim. `deferredResponse` (`:510`) holds the status, headers and body of a credential-level error (429 / 401 / 403 / ban) that `doForward` refused to write through. Replaying the genuine 429 with its `Retry-After` is better than a synthetic 503 because Claude Code backs off correctly on it.
- Nothing was withheld → `poolUnavailable` composes a 503 (see §8).

A credential-level error is deliberately **not** logged when it is withheld (`:893`) — the client never saw it, and a row per withheld 429 would inflate the error dashboard. The authoritative row is written by whatever finally reaches the client.

### `doForward` vs `doForwardAnthropicAPIKey`

| | `doForward` (`:546`) | `doForwardAnthropicAPIKey` (`:1106`) |
| --- | --- | --- |
| Credential | OAuth bearer | `x-api-key` |
| Mimicry | both layers applied | **none** — request forwarded essentially verbatim |
| Transport | `auth.ClientFor(proxy, useUTLS)` — uTLS Chrome fingerprint | plain Go transport |
| Sidecar | `Notify` fires; first request waits on bootstrap | never |
| Health model | `MarkSuccess` / `MarkFailure` / ban + 429 classification inline | `classifyUpstreamStatus` (`upstream_health.go`) → fault classes feeding cc-core's API-key circuit breaker |
| Request rewriting allowed | model rewrite, thinking-signature sanitize, body mimicry | model rewrite only (plus the matching response-side rewrite) |

Both share the `(retry, done, deferred)` contract, so the failover loop treats them identically. `doForward` additionally takes an `isRetry` flag which suppresses the blocking bootstrap-wait — a transparent credential switch must not re-stack a sidecar wait per alternate credential.

Both also carry a two-tier reactive recovery for `thinking`-block rejections (`:776` and `:1177`): tier 1 strips stale signatures from past turns and replays on the *same* credential; tier 2, for the "latest assistant message cannot be modified" flavour where stripping cannot help, replays with thinking disabled entirely. The trigger is the **body wording** (`thinkingsig.IsThinkingError`), not the status code, because relays re-wrap Anthropic's 400 as 500/529.

---

## 2. Ingress hygiene

Two filters run on every forwarded request.

**`hopHeaders`** (`internal/server/proxy.go:30`) is the standard RFC hop-by-hop set (`Connection`, `Keep-Alive`, `Proxy-*`, `Te`, `Trailer`, `Transfer-Encoding`, `Upgrade`) plus three of ours: `Authorization`, `X-Api-Key`, `X-Client-Ip`. The credential comes from the pool, so anything the client sent in those three is dropped rather than merged. It is applied by `copyForwardableHeaders` (`:1419`) on the way out and by `writeResponseHeaders` (`:1434`) / `replayDeferred` (`:519`) on the way back.

**`stripIngressHeaders`** (`:1406`) removes everything that describes *how the request reached us*: prefix match on `cf-`, `cdn-`, `x-forwarded-`, `x-real-`, plus `Forwarded`, `Via`, `Cookie`, `Referer`, `Origin`, `True-Client-Ip`.

This cannot be loosened. The concrete failure: when the server sits behind a Cloudflare Tunnel, `cloudflared` injects `Cdn-Loop: cloudflare` and a pile of `Cf-*` headers. `api.anthropic.com` is itself behind Cloudflare, so those headers trip CF's loop-prevention WAF and the request comes back as a 403 HTML page — with no useful error body, and looking to the pool like a credential fault. The match is by prefix specifically so future CF header additions stay covered.

---

## 3. The two mimicry layers

Both layers live in cc-core's `mimicry` package. This repo only adapts: `applyAnthropicHeaders` (`internal/server/proxy.go:1451`) is a five-line shim onto `mimicry.ApplyClaudeCodeHeaders`, and `kindToMimicry` (`:1456`) translates the credential kind. Nothing about the fingerprint is decided here — that is what keeps this fork and its sibling in lockstep.

Everything below applies to the **OAuth path only**. API-key credentials are forwarded verbatim: the third-party-detection signal being hidden only exists for subscription accounts.

### Header layer — `mimicry/headers.go:38` (cc-core)

`ApplyClaudeCodeHeaders` pins, in order:

| Header | Constant / source | Meaning |
| --- | --- | --- |
| `Authorization` / `x-api-key` | pool credential | always overwritten, never taken from the client |
| `Anthropic-Version` | `mimicry.ClaudeAnthropicVersion` | the pinned API version date |
| `Anthropic-Beta` | `ClaudeAnthropicBetaFull` (main OAuth), `ClaudeAnthropicBetaCountTokens` (count_tokens), `ClaudeAnthropicBetaApikey` (API-key path) | exact list, exact order. A beta the real CLI sends but we drop downgrades billing; a beta we add that it doesn't send is equally a tell. Only injected when the client sent no list of its own. |
| `User-Agent` | `ClaudeCLIUserAgent` | pins the UA to the targeted CLI release; a client UA already starting `claude-cli/` is kept |
| `X-App` | `"cli"` | |
| `X-Stainless-*` | `ClaudeStainlessLang` / `Runtime` / `RuntimeV` / `PackageV` / `OS` / `Arch` / `Timeout` / `RetryCnt` | the SDK + host profile the official client advertises |
| `X-Claude-Code-Session-Id` | `SessionIDFor(id, body)` | must match `metadata.user_id.session_id` in the body |
| `x-client-request-id` | `NewRequestUUID()` | first-party endpoint only |
| `Anthropic-Dangerous-Direct-Browser-Access` | `"true"` | first-party endpoint only |
| `Accept-Encoding` | `gzip, br` | matches real CC — see §7 |

Client-supplied values win over defaults (`ensureHeader`), except the credential headers.

`POST /v1/messages/count_tokens` is treated as its **own request class**: a shorter beta list, and no `X-Stainless-Timeout` — the real CLI omits it there while keeping `X-Stainless-Retry-Count`. Sending the main list on count_tokens is a tell in itself.

There is also a context-mode split: `ClaudeAnthropicBeta1M` is the (longer) list the real CLI sends when the 1M context window is active. It is **not** injected automatically, because a request body carries no 1M marker for cc-core to infer from — it is exported so a fork offering an explicit 1M mode sends the captured list rather than hand-assembling one.

> **The version constants move as a unit.** `CLICurrentVersion` and `ClaudeCLIUserAgent` (`mimicry/fingerprint.go:40-41`, both `2.1.220` at cc-core v0.8.65) must agree, because the body's billing block bakes `cc_version=<CLICurrentVersion>.<3-hex fingerprint>` while the header advertises the version inside the UA string. If they drift, a request claims one CLI version in its User-Agent and a different one in its body — which is itself the third-party signal the whole layer exists to avoid. `ClaudeStainlessRuntimeV` is shared with the sidecar's telemetry `node_version` for the same reason: the live captures show them moving together with the bundled runtime.

### Body layer — `mimicry/body.go:99` (cc-core)

`ApplyClaudeCodeBodyMimicry(body, model, id)` is called once, from `doForward` at `internal/server/proxy.go:622`, and only on `/v1/messages` (`count_tokens` is neither billed nor worth modifying). It is best-effort: any step that fails returns the original body so the request still ships.

It rewrites `system` into the canonical layout the real CLI emits:

| Position | Content | cache_control |
| --- | --- | --- |
| `system[0]` | the `x-anthropic-billing-header` attribution block (`cc_version=…; cc_entrypoint=…; cch=…`) | none |
| `system[1]` | `mimicry.ClaudeCodeSystemPrompt` — the one-line "You are Claude Code…" block | none (bare, matching capture) |
| `system[2..]` | **the client's original system prompt, verbatim**, as text blocks | ephemeral `ClaudeDefaultCacheTTL` (`1h`) with `scope=global` on the second-to-last block, plain ephemeral on the last |

Then: cache breakpoints are normalized onto the last message only; `metadata.user_id` is written as the JSON object shape CC ≥ 2.1.78 emits — `{"device_id":…, "account_uuid":…, "session_id":…}` — via `BuildJSONUserID`; and finally `signBillingHeaderCCH` replaces the `cch=` placeholder with a digest of the *finalized* bytes. The signing step must be last: any later edit invalidates it.

Two properties worth stating plainly:

- **The client's prompt is preserved verbatim.** It stays in `system`, is not relocated into `messages`, and is not reworded. Only the wrapper around it is normalized. (A stray `[user, assistant]` pair injected at `messages[0..1]` is itself a third-party-tool fingerprint, which is why the naive "move system into a user turn" approach is not used.)
- The layer deliberately does **not** inject `thinking`, `output_config`, or `context_management`, even though the real CLI sends them. They are beta-gated and change response semantics in ways that break downstream clients which aren't real CC. `diagnostics` is omitted purely to keep the injection surface minimal.

**Skip conditions** (`mimicry/body.go:100-117`):

| Condition | Why |
| --- | --- |
| body is not a JSON object | not an Anthropic payload |
| model name contains `haiku` | Anthropic doesn't third-party-check Haiku |
| `system` already carries the billing attribution block | genuine CC passing through — the robust signal, it survives prompt drift *and* an upstream gateway that mangled the UA |
| `system` starts with a known CC prompt prefix (`ClaudeCodePromptPrefixes`) | ditto, the weaker signal |

On the two "already Claude Code" paths the body is **not** rewritten — only the `cch` signature is refreshed so it covers the bytes actually being sent. Rewriting there would destroy the client's own prompt-cache prefix, and a changed `system` invalidates every downstream cache breakpoint: `cache_read` collapses, `cache_creation` grows every turn, and per-request cost blows up by an order of magnitude.

One more body-side normalization runs even for real-CC passthrough: `mimicry.NormalizeDateline` (`internal/server/proxy.go:628`) erases the "Today's date is …" steganography beacon that real CC embeds once it notices a non-official base URL. That beacon rides the client's own body, so skipping the mimicry rewrite would not have removed it.

---

## 4. SimIdentity — the per-account fingerprint anchor

`mimicry.SimIdentity{AccountKey, AccountUUID, ClientToken}` (`mimicry/identity.go:23`) is constructed once per request at `internal/server/proxy.go:604` and threaded through both layers, so the header session id and the body session id cannot disagree.

| Derivation | Function | Keyed on | Behaviour |
| --- | --- | --- | --- |
| `device_id` | `DeviceIDFor` `identity.go:33` | account anchor only | sha256 → 64-hex. **Identical for every request through the same OAuth account**, across credential-file rotations and across all client tokens. Mimics the real CLI's `machine-id` sha256. |
| `session_id` | `SessionIDFor` `identity.go:47` | account + client token + sha256(first user message) | UUIDv4-shaped. Stable for a whole multi-turn conversation; a new conversation rotates it. |
| `session_id` (official-CC requests) | `SessionIDForSource` `identity.go:66` | account + client token + the client's own session id | genuine CC reuses one source session across main / title / suggestion requests whose first user messages differ, so those classes must not use the first-message derivation. |
| account anchor | `Auth.AccountKey()` (cc-core `auth`) | `AccountUUID > Email > ID` | the fallback chain exists because `account_uuid` was added to the credential file later; pre-existing credentials still resolve stably via email, and new logins capture the real UUID from the OAuth token-exchange response. |

**The invariant:** one OAuth account routed by N downstream client tokens must present upstream as **one device running N concurrent Claude Code sessions** — exactly what one person opening N `claude` windows looks like. Anything that would give the same account two device ids, or two tokens the same session id, breaks it.

**Content-addressed rule:** every identifier in this system is derived from a hash of stable inputs. There are no random UUIDs anywhere on the path except `x-client-request-id` (which the real client also regenerates per request) and the internal telemetry `event_id`. If you need a new stable identifier, derive it from `accountKey` — or from `accountKey + clientToken` if it should differ per downstream user.

---

## 5. Sidecar traffic emulation

Manager: cc-core `sidecar/sidecar.go`, constructed in `internal/server/server.go:107` and stopped in `Shutdown` (`:283`). The forward path touches it in exactly two places: `Notify` at `internal/server/proxy.go:620` and the bootstrap-wait select at `:639`.

### Why it exists

An OAuth bearer whose very first observed traffic is a `/v1/messages` carrying a full system prompt and tool definitions is a single-shot fingerprint of a non-CLI client. Real Claude Code fires a burst of auxiliary calls at process start, then keeps a telemetry heartbeat running for as long as the process lives. The sidecar reproduces that envelope.

### What `Notify` starts

`Notify(a, clientToken)` (`sidecar/sidecar.go:265`) returns a channel closed once bootstrap reaches the quota-probe step. It is a no-op returning `nil` for non-OAuth credentials.

A virtual session is keyed by **account anchor**, and multiple client tokens funnelling through one OAuth account share it — upstream sees one device with one bootstrap and one heartbeat stream regardless of fan-in. On first touch (or on wake from an idle session past the TTL) it:

1. Pins the account's host profile to the credential file (`EnsureHostProfile`, off the hot path).
2. Computes the account's `bootstrapSessionID`.
3. Starts `runBootstrap` — unless within `bootstrapCooldown`.
4. Starts `runHeartbeat`.

```mermaid
gantt
    title Sidecar timeline for one virtual session
    dateFormat X
    axisFormat %Ss
    section Bootstrap burst
    growthbook_eval            :0, 1
    oauth/account/settings     :0, 1
    claude_code_grove          :0, 1
    claude_cli/bootstrap       :1, 1
    penguin_mode               :1, 1
    quota_probe (Haiku)        :1, 1
    mcp-registry               :2, 1
    v1/mcp_servers             :2, 1
    code/triggers              :2, 1
    downloads/releases         :2, 1
    section Business traffic
    first /v1/messages unblocks :2, 2
    section Heartbeat
    event_logging batches       :8, 30
```

**Bootstrap** (`realBootstrapSteps`, `sidecar/sidecar.go:397`) replays the captured burst — GrowthBook eval at T+0, `oauth/account/settings` and `claude_code_grove` at T+0.16s, `claude_cli/bootstrap` and `penguin_mode` at T+1.25s, the Haiku **quota probe** at T+1.27s, `mcp-registry` / `v1/mcp_servers` at T+1.95s, `code/triggers` at T+1.96s, and the public `downloads.claude.ai` release check at T+2.38s. Each step pins its own `User-Agent` — the real CLI mixes four HTTP client identities (`uaBun`, `uaAxios`, `uaClaudeCode`, `uaClaudeCLI`) across these endpoints, and using the wrong one on any endpoint is itself detectable. Each also pins its own `Anthropic-Beta` (or omits it), and the two endpoints that are public catalogs carry `noAuth: true` — sending a Bearer to a public CDN is a tell. Offsets are jittered by `bootstrapJitterFrac` (±15%): replaying the captured ladder bit-exact every session is a fingerprint too.

**Heartbeat** (`runHeartbeat`, `:817`) starts at T+8s and POSTs `/api/event_logging/v2/batch`. Cadence scales with observed business activity rather than ticking flat — hot (≤30s since last request) ≈18s, warm (≤90s) ≈45s, colder than that the goroutine exits. All intervals carry ±40% jitter so two co-running sessions don't emit in lockstep. The first batch of a genuinely new session is the fat first-launch telemetry dump; subsequent ones are a single steady-state event.

**Datadog heartbeat** (`runDatadogHeartbeat`, `:1172`) is implemented — a ~25s ±40% POST to Anthropic's Datadog log intake in that vendor's flatter event shape — but is **intentionally not started**: the hardcoded public intake key is a pinned fingerprint that Anthropic could rotate or monitor. Re-enabling it is a one-line change, which is why `isHeartbeatIdle` is retained.

### Session ids

Two distinct session identifiers, easy to confuse:

| Id | Scope | Derived from |
| --- | --- | --- |
| `bootstrapSessionID` | shared by every sidecar stream of one account (bootstrap, quota probe, event_logging) | sha256 of the account anchor. Matches real CC, where one process instance carries one session UUID across all auxiliary streams. |
| chat `session_id` | one conversation, one client token | `mimicry.SessionIDFor` (§4) |

### Lifecycle

| Rule | Value |
| --- | --- |
| Idle session TTL / GC eviction | 30 min (`gcLoop`, sweeps every 5 min, cancels the session context on eviction) |
| Bootstrap re-fire cooldown per account | 12 h — one account should look like "launched the CLI in the morning, maybe again in the evening", not like it relaunches hourly |
| Heartbeat self-stop | after 90 s with no business traffic |
| Per-call timeout | 30 s; every step is best-effort and never propagates a failure to user traffic |
| Bootstrap-wait cap | `sidecar.BootstrapWaitCap` = 5 s — the first business request waits for the quota-probe step so upstream sees the canonical ordering, but a wedged sidecar cannot hang the user |
| Shutdown | `Manager.Stop` cancels every live session context |

API-key credentials never enter any of this (`Notify` returns `nil` for `Kind != KindOAuth`).

### Per-account host differentiation

The machine-identifying fields in the telemetry env block would otherwise be one pinned profile from a single capture. With N OAuth accounts all reporting the identical — and rare — machine, "many different users on one identical rare box" becomes its own detection signal, arguably stronger than the one being hidden.

`auth.HostProfile` / `auth.ProfileFor(accountKey)` (cc-core `auth/hostprofile.go`) fix that: each account draws a stable, internally consistent Linux host from a weighted pool (common distros weighted heavily, rare ones lightly), sha256-anchored exactly like `DeviceIDFor`, and persisted to the credential file on first sidecar touch by `EnsureHostProfile`. `HostProfileOrDefault` falls back to the derived pick so body builders never see an unset profile.

The scope is deliberately narrow — **Linux only, sidecar only**:

| Varies per account | Stays fixed | Why fixed |
| --- | --- | --- |
| `distro_id`, `kernel`, `terminal`, `shell` | `platform`/`os`, `arch` (x64) | one ground-truth capture; no macOS/Windows capture exists to model their *different env-block structure*, and inventing that structure would be a worse fingerprint than uniformity |
| | `node_version`, `is_running_with_bun`, the Bun sidecar UA | the runtime bundle moves with the CC release, not with the user's machine |
| | the chat path's `x-stainless-*` headers | those describe the SDK, not the host |

The four varying fields were chosen because they have identical *structure* across all Linux hosts — only the values differ — so varying them requires no new capture evidence. Kernel strings use each distro's real `uname -r` format: a malformed kernel string for a claimed distro is a stronger "fake" signal than uniformity would have been. Grow the pool by **appending only**; re-weighting would remap many accounts at once, and "every machine changed distro overnight" is exactly the signal being avoided.

---

## 6. Advisor sub-call billing

The `advisor-tool-2026-03-01` beta lets Anthropic run a stronger model as a server-side sub-call inside a single `/v1/messages` response. The accounting type is cc-core's `advisor.SubUsage`; the proxy-side glue is `recordSubUsage` (`internal/server/proxy.go:1635`).

**Wire shape** — `usage.iterations[]`, present on `message_delta` (and on the whole-body `usage` for non-streaming), parsed via the `Iterations` field on `usageJSON` (`:1551`):

| Entry `type` | Model | In top-level totals? |
| --- | --- | --- |
| `"message"` | the outer/orchestrator model | **yes** — top-level usage is the sum of these |
| `"advisor_message"` | carries its own `model` field | **no** — must be billed separately or it is served free |

`internal/server/advisor_usage_test.go` locks this in against a captured response.

**Why `ReplaceFrom` overwrites rather than appends:** SSE emits the **cumulative** iterations slice on every event, so a partial array on one event followed by the full array on the next must produce the full array, not their concatenation. Both call sites do the same thing — `mergeSSEUsage` (`:1755`) and `extractUsageFromJSON` (`:1692`) — and the "last non-empty observation wins" rule is regression-tested.

**What `recordSubUsage` does**, per distinct sub-model:

1. Charges the tokens to the **same auth that handled the parent** (`s.usage.Record`), so the credential bears the full load for scheduling weight — with `Requests` left at 0, because the parent already counted +1.
2. Prices under the **sub-model's own name** (`s.pricing.Cost(provider, subModel, …)`), not the parent's.
3. Settles the SaaS charge under the sub-model's own provider+model so the right multiplier is picked.
4. Emits a **separate request-log row** with `Path` suffixed `#advisor:<model>`, so the admin panel's by-model views separate orchestrator cost from advisor cost instead of conflating them. `DurationMs`/`Stream`/`Attempts` are intentionally zero — this row is a sub-call summary, not an independent request, and wall time here would double-count.
5. Returns the total advisor USD so the caller folds it into a single `RecordClient` call.

**The parent request count stays at one.** One `/v1/messages` is one request no matter how many sub-models ran. No-op when the response was an error or there were no iterations.

In captured traffic advisor sub-calls always run cache-cold; the four-counter parsing is kept in case Anthropic enables advisor caching later.

---

## 7. Response handling

### Decompression

`ccstream.Decompress(resp)` (cc-core `stream`) is called immediately after `client.Do` on both paths — `internal/server/proxy.go:704` and `:1163` — before anything reads the body.

It has to exist because the header layer advertises `Accept-Encoding: gzip, br` to match the real client, while every internal consumer wants plain bytes: usage parsing, the SSE scanner, the model rewrite, the error-body capture for the request log. The `Content-Encoding` header is stripped on the way out so the client receives identity. The API-key path calls it too even though it advertises nothing itself — some relays return gzipped 4xx error pages regardless, and without this the captured error snippet in the log is binary noise.

### SSE relay

`streamSSE` (`:1480`) is the proxy-specific glue — model rewrite, usage accumulation, flusher dispatch — over cc-core's `stream.SSEScanner` and `stream.Relay`, which own framing, keepalive, lazy commit and write locking.

Three behaviours matter operationally:

- **Lazy header commit.** Response headers commit on the first downstream byte via the `commit` callback. A stream that breaks *before* any output reaches the client (the common "RST right after 200") can therefore fail over transparently to another credential — `doForward` checks `!res.sawTerminal && !res.wroteAny` at `:966` and returns `retry=true`. Once bytes are committed the request is uninterruptible and a break is logged instead.
- **Synthetic keepalive.** After 10 s of downstream silence the relay emits an Anthropic `ping` event. This is exactly what the real API sends during gaps, so Claude Code handles it natively; without it, Cloudflare Tunnel or a client idle timeout will cut a long stream while the model is mid-think or running an advisor sub-call.
- **Terminal tracking.** `message_stop` / `error` set `sawTerminal`. A truncated upstream is reported as truncated rather than looking like a clean end-of-stream.

### Usage extraction

| Path | Function | Semantics |
| --- | --- | --- |
| Streaming | `mergeSSEUsage` `:1712` | **overwrite-if-positive**, not additive. `message_start` carries the input/cache baseline and `message_delta` the cumulative final usage; summing them would double-count input and cache. A later zero never clobbers an earlier non-zero. |
| Non-streaming | `extractUsageFromJSON` `:1686` | reads the top-level `usage` object once |

`usage.Counts.Requests` is a **usage-observed latch**, not a completion flag (`usageJSON.observed()`, `:1571`). It is left at zero until some billable quantity actually appears. Hard-setting it to 1 on a 200 made the downstream `counts.Requests > 0` billing gate a tautology: a 200 carrying no usage at all passed the gate, priced out to $0, and was served free — a 2026-08 audit of the sibling deployment found thousands of such rows concentrated in the most expensive models. A separate `ledger` copy restores `Requests = 1` for the auth-side load ledger only (`:1002`), and `usage.MissingUsage` logs a loud warning when a 200 reported nothing. See [[Billing-and-Usage]].

The stream also reads `usage.cache_creation.ephemeral_1h_input_tokens` when present (`:1562`), because the body layer rewrites every cache breakpoint to a 1h TTL and Anthropic prices a 1h write at 2× input against a 5m write's 1.25×. Without that field there is no way to tell after the fact which rate a request should have paid.

---

## 8. Pool exhaustion

`poolUnavailable(provider, allowFallback)` (`internal/server/proxy.go:402`) runs when `Acquire` returned `nil` and nothing was withheld. It walks `pool.Status()` for this provider — skipping API-key credentials the requesting token isn't allowed to fall back to, so the message never describes credentials that were never eligible — and tallies each into one bucket: disabled, hard-failed, cooling (quota/rate-limit with a future reset), degraded, or saturated.

The distinction the caller actually needs is **transient vs. not**, so `Retry-After` is set only when waiting will genuinely help:

| Condition | Message says | `Retry-After` |
| --- | --- | --- |
| no credentials configured for this provider | nothing is configured | — |
| all hard-failed or disabled | needs an operator; retrying will not help | — |
| some cooling on quota/rate-limit | how long until the **earliest** reset | until that reset (min 1 s) |
| some degraded | quarantined after upstream errors, being re-probed automatically | 30 s |
| some saturated | fleet is healthy but at its concurrency limit | 5 s |
| fallthrough | no credential currently available | 15 s |

The 503 body is the composed message. When the loop *did* obtain credentials and every one of them bounced, `forwardWithFailover` prefixes the count (`:327`) so the message reads "tried all N available anthropic credentials for this request and none could serve it; …" rather than implying the pool was empty. Behaviour is pinned by `internal/server/pool_unavailable_test.go`.

Remember that this synthetic 503 is the *second* choice: if any credential returned a real 429/401/403 on the way here, that response is replayed verbatim instead, headers and all.

---

## See also

- [[Credential-Pool]] — `Acquire` / `Release` / `Unstick`, health states, the transient-vs-credential classification the retry loop depends on
- [[Billing-and-Usage]] — pricing, the usage ledger, the request log rows this path emits
- [[Codex-Path]] — the OpenAI-shaped forward path, including the WebSocket ingress
- [[Configuration]] — `use_utls`, `anthropic_base_url`, client guard, per-token RPM and concurrency
- [[Operations]] — what a 503 or a burst of withheld 429s looks like in practice
