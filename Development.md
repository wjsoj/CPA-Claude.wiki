# Development

How to work on CPA-Claude without breaking the invariants that aren't obvious from reading a single file.

Start with [[Architecture-Overview]] for what the pieces are; this page is about *changing* them.

---

## 1. Dev loop

### Go-only iteration

```bash
go build ./...      # skips the SPA entirely
go vet ./...
go test ./...       # whole suite, a few seconds
```

`go build ./...` works without `bun` on PATH **as long as `internal/admin/web/dist/` exists** — the admin panel is embedded with `//go:embed all:web/dist` (`internal/admin/admin.go:46`), and `go:embed` fails on a missing directory. The repo ships `dist/.gitkeep` and `.gitignore` keeps `dist/*` out of the tree, so a fresh clone has an empty-but-present `dist/` and backend-only iteration compiles fine — you just get an empty panel.

### Full build

```bash
make build          # bun install + vite build, then go build -o bin/cpa-claude ./cmd/server
```

`make build` requires `bun`. Other targets: `make web` (SPA only), `make web-install`, `make generate` (runs the `//go:generate` in `internal/admin/admin.go:38`, which is the same bun build with `--frozen-lockfile`), `make tidy`, `make clean`.

### Frontend hot reload against a running backend

```bash
# terminal 1 — the real server on its normal port
./bin/cpa-claude --config config.yaml

# terminal 2 — Vite on :5173, proxying API calls to the backend
make web-dev
```

`internal/admin/web/vite.config.ts` proxies `/mgmt-console/api` → `http://localhost:8317` with `changeOrigin: false`. Two consequences worth knowing:

- The proxy path is **hardcoded to the default `admin_path`**. If your local config sets a different `admin_path`, edit the proxy key in `vite.config.ts` to match (don't commit that).
- `base: "./"` — assets are referenced relatively because the panel is mounted under a configurable prefix and served from an explicit Go route. Don't switch it to an absolute base.

### Running one test or one group

```bash
go test ./internal/server/... -run TestCodexTurnDelta -v
go test ./internal/saas/db/... -run 'TestChargeMemberFirst_.*' -v
go test ./internal/server/... -race -run TestForwardWithFailover
go test ./... -count=1                    # defeat the result cache
```

The heavy timing-sensitive tests live in cc-core, not here (see [§3](#3-test-suite-map)).

### What CI actually runs

`.github/workflows/ci.yml` (push/PR to `main`):

1. `actions/setup-go` + `oven-sh/setup-bun`
2. `make web` — the SPA build is **mandatory**, and it runs `tsc --noEmit` before `vite build`, so a TypeScript type error fails CI even though nothing else type-checks the panel
3. `go build ./...`
4. `go vet ./...`

**CI does not run `go test`.** Nothing gates a merge on the suite — run it locally before you push. This is the single most important thing to know about the pipeline.

`.github/workflows/release.yml` fires on a `v*` tag: same setup, `make web`, `go build ./...`, then GoReleaser v2 with `GITHUB_TOKEN`. Tag pushes are the only way binaries get published; never hand-build and upload.

One rough edge: both workflows pin `go-version: "1.24"` while `go.mod` declares `go 1.26.2`. The Go toolchain auto-downloads the newer toolchain on demand, so it builds — but if you ever see a confusing toolchain message in CI, that mismatch is why.

---

## 2. Where a change belongs

### Fork topology

```
            github.com/wjsoj/cc-core          ← the reusable proxy core
                      │
        ┌─────────────┴─────────────┐
   CPA-Claude (this repo)      hypitoken (sibling fork)
   proxy + admin + saas        + shop / market / extra providers
```

Both forks are separate repos that *consume* cc-core as an ordinary Go module dependency. There is no monorepo and no `replace` directive in either `go.mod` — the dependency is a pinned version (`github.com/wjsoj/cc-core v0.8.65` at time of writing).

cc-core ships its own `README.md` documenting its package layout and a **stability matrix**: `auth`, `thinkingsig`, `usage`, `pricing`, `requestlog`, `clienttoken`, `ratelimit`, `advisor`, `stream` are marked stable; `mimicry` and `sidecar` are marked "may evolve" because a client-version bump rewrites their pinned constants in lockstep. Read that matrix before you rely on a signature.

### Decision table

| I want to change… | Repo | Why |
|---|---|---|
| Credential scheduling, stickiness, health states, cooldowns | **cc-core** (`auth/pool.go`, `auth/health*.go`) | Both forks share the scheduler; a fix here fixes both |
| Transient-vs-credential error classification | **cc-core** (`auth/retry.go`) | Misclassification has taken a whole pool dark before — one implementation only |
| Claude Code header/body mimicry, fingerprint constants | **cc-core** (`mimicry/`) | Constants must move together with the capture that pins them |
| Sidecar bootstrap steps, heartbeat shape, host profiles | **cc-core** (`sidecar/`, `auth/hostprofile.go`) | Same |
| Anthropic OAuth login / refresh / session-cookie flow | **cc-core** (`auth/login.go`, `auth/login_session.go`) | Both flows funnel into one token-exchange |
| Codex JWT parsing, per-plan model catalog | **cc-core** (`auth/codex_jwt.go`, `auth/codex_models.go`) | Shared |
| Codex WebSocket upstream transport | **cc-core** (`codexws/`) | Shared |
| Pricing catalog entries, cost math | **cc-core** (`pricing/`) | Built-in catalog is shared; per-deploy overrides stay in config |
| Usage ledger buckets, persistence | **cc-core** (`usage/`) | Shared wire format (`state.json`) |
| Request-log record schema, SQLite index, aggregates | **cc-core** (`requestlog/`) | The record shape is a deliberate superset across forks |
| Client-token store and per-token policy | **cc-core** (`clienttoken/`) | Shared |
| The forward loop, failover rounds, 503 composition | **this repo** (`internal/server/proxy.go`) | Fork-specific wiring |
| SSE relay/billing decisions, advisor sub-call billing | **this repo** (`internal/server/`) | cc-core parses; the fork decides what to charge |
| Route table, engine-per-endpoint construction | **this repo** (`internal/server/server.go`) | |
| Admin HTTP API and the React panel | **this repo** (`internal/admin/`) | Each fork has its own panel |
| Config keys and defaults | **this repo** (`internal/config/config.go`) | |
| Wallets, orders, invoices, workspaces, group quotas | **this repo** (`internal/saas/`) | |
| Uptime probing / status page rollups | **this repo** (`internal/monitor/`, `internal/admin/status.go`) | |

Rule of thumb: **if getting it wrong would make upstream notice you aren't a real client, it belongs in cc-core.** Everything identity-bearing is centralized so the two forks can never drift into presenting two different fingerprints from the same codebase lineage.

### Developing against a local cc-core checkout

Clone cc-core next to this repo, then add a temporary `replace`:

```bash
cd /path/to/CPA-Claude
go mod edit -replace github.com/wjsoj/cc-core=../cc-core
go build ./... && go test ./...
```

Undo before committing — a `replace` pointing at a local path breaks CI and every other clone:

```bash
go mod edit -dropreplace github.com/wjsoj/cc-core
go mod tidy
```

A `go.work` file at the parent directory works too and has the advantage of never touching `go.mod`; keep it out of the repo either way. Never commit either.

### Release / bump sequence

1. Land the change in cc-core; `go test ./...` there.
2. Tag a cc-core release (semver; `CHANGELOG.md` records breaking changes — there is no deprecation cycle before v1.0.0).
3. In this repo:
   ```bash
   go get github.com/wjsoj/cc-core@v0.8.66
   make tidy
   go build ./... && go test ./...
   ```
   Commit as `chore(deps): bump cc-core v0.8.65 -> v0.8.66 (<what changed>)`. The git log is full of exactly this shape — a dependency bump is a first-class commit, not a drive-by edit.
4. Repeat step 3 in the sibling fork. **A fingerprint change that lands in only one fork is a bug**: two deployments then present different client identities.
5. Tag this repo `vX.Y.Z` to trigger GoReleaser; deploy from the published asset, never from a locally built binary.

---

## 3. Test suite map

`go test ./...` covers 21 test files. Almost every one is a named regression, not a smoke test — the file headers say which incident they lock down. Read the header comment before changing the code under test.

### `internal/server/` — proxy, failover, streaming, billing

| File | Covers | Regression it locks down |
|---|---|---|
| `retry_failover_test.go` | `forwardWithFailover` credential rotation | Quota error on credential A must roll to B; when all are exhausted the client sees the *real* upstream error, not a generic one; a retryable credential error is withheld from the client, not forwarded |
| `apikey_failover_test.go` | API-key path health accounting | **Ground truth.** A dead relay answering `200` with an HTML block page used to be marked healthy, streamed through as success, and billed zero tokens. Now a contract violation is an upstream fault: withheld, retried, and counted against the credential — while a genuine *client* fault is not retried |
| `upstream_health_test.go` | `classifyUpstreamStatus`, `upstreamFaultRetryable`, `validateAnthropicResponse` | The exhaustive status→consequence table shared by the Anthropic and Codex paths. Change this table and you change failover everywhere |
| `ban_detection_test.go` | `parseClaudeUsageLimitBody`, unified ratelimit-rejected parsing | **Ground truth** for reading a usage-limit / stealth-ban body and deriving the reset time. Misparsing means a live credential gets frozen or a banned one keeps being handed out |
| `pool_unavailable_test.go` | The 503 body composition | Replays a real outage shape: a transient flap degrades every Codex credential, `Acquire` comes back empty. The 503 must name the actual reason and only offer `Retry-After` when waiting helps — the old opaque message made the outage unreadable |
| `sse_relay_test.go` | Anthropic SSE relay commit semantics | A stream that dies after the `200` but before any event **must not commit response headers**, so failover can still retry transparently. Also: completed vs truncated-after-first-byte outcomes |
| `sse_usage_test.go` | `mergeSSEUsage` | `message_start` and `message_delta` both carry input/cache counters; they must **overlay (overwrite-if-positive), not sum**. Adding them double-counted every streaming request's input tokens. Also: zeros must not clobber, malformed frames must not corrupt |
| `advisor_usage_test.go` | `advisor.SubUsage` iteration parsing | **Ground truth** for the advisor server-side sub-call wire shape: top-level usage is the sum of `type:"message"` iterations only; `advisor_message` entries bill separately under their own model. Cumulative SSE emission means observations *replace*, not append. Also covers the non-streaming shape and a missing `model` field |
| `billing_observed_usage_test.go` | The observed-usage rule | Distilled from an audit of ~826k production rows that found billing wrong in both directions. One rule: **only an observed quantity may be billed** — a request counter only increments on observation, and the cache-creation breakdown is observation-only across a whole stream |
| `codex_sse_test.go` | Codex backend SSE | Same no-commit-before-first-byte invariant as the Anthropic path, plus terminal-event detection and truncated/completed classification |
| `codex_openai_sse_test.go` | `responseIsSSE`, `looksLikeSSE`, OpenAI usage extraction | Some relays return the `/v1/responses` stream as `text/plain` instead of `text/event-stream`. The body peek must still recognise it (and must be non-consuming) or the whole-body JSON parse loses usage — the "billing = \$0" bug |
| `codex_proxy_test.go` | Codex retryable-status set, relay pausing | Which statuses roll back into the forward loop; `401/402/403` are retryable on a relay because another key may work, while the rejected key leaves rotation. Repeated 5xx pause the relay |
| `codex_capacity_test.go` | Model-capacity vs genuine quota | An upstream "model at capacity" error must stay **credential-local** and not freeze the credential; a genuine quota exhaustion must remove it from the scheduler |
| `codex_session_test.go` | `previous_response_id` binding store | **Cross-group isolation:** a binding made in group A must never resolve in group B. Plus TTL expiry and the strip/extract helpers |
| `codex_ws_billing_test.go` | `codexTurnDelta` | **Ground truth for per-turn WS billing.** One socket accumulates across many turns; each turn must bill only its own delta (never the running total — a ~170-turn session once looked like tens of millions of cache-read tokens) and the deltas must sum back to the session total exactly, one `Requests` per turn |
| `codex_ws_test.go` | Upgrade detection, upstream URL, model/response-id extraction | Case-insensitive and combined `Connection` header forms |
| `saas_billing_test.go` | Per-key price override, API-key fallback gate, wallet settings endpoints | An override `> 0` replaces the pricing-group multiplier; `0` falls back to the group rate |

### `internal/saas/` — money

| File | Covers | Regression it locks down |
|---|---|---|
| `db/workspace_test.go` | `ChargeMemberFirst` and workspace linkage | **Ground truth for workspace group quotas.** Pool-then-personal ordering, pool drain, daily cap, monthly cap, no-membership and disabled paths — plus two **concurrency** tests that a cap can't be raced past and a pool can't be over-drained. Also token re-key linkage, idempotent paid-order crediting, and the unique-member conflict |
| `billing/team_test.go` | Team auth, member lifecycle | The sole admin can never be removed |
| `billing/zpay_retry_test.go` | Payment gateway retry policy | Simulates a single dead CDN IP: a transient connection reset on the first attempt is retried and the second succeeds. A *business* error is **not** retried, and a caller cancellation stops immediately. Also asserts the production client's timeouts |

### `internal/monitor/`

| File | Covers |
|---|---|
| `monitor_test.go` | Rollup + prune, 90-day retention, gap filling in `LastDays`, uptime percentage, status derivation, recent-window logic. Notably: a 4xx probe rejection is *no signal* and counts healthy — only 5xx docks the day. The healthy signal defers to the pool |

### The sidecar test lives in cc-core

There is **no `internal/server/sidecar_test.go` in this repo** — the sidecar and its tests were consolidated into cc-core. `cc-core/sidecar/sidecar_test.go` runs against a live `httptest.Server` with **real wall-clock timing** (multi-second sleeps; the bootstrap-cooldown case alone sleeps 3s), so the package takes several seconds and can be flaky on a loaded machine.

If you add a bootstrap step, you must extend that test's expectation map: `TestBootstrapFiresAllStepsWithCorrectUA` builds a `wants` map keyed by request path and asserts both directions — every expected path was hit with the right `User-Agent` and `Anthropic-Beta`, **and** no unexpected path was hit. The suite also pins fire-once-per-session, dedup across client tokens, skip-for-API-keys, the disabled path, refire-after-idle, cooldown suppression, and the heartbeat/Datadog body shapes.

---

## 4. Codebase conventions

Each of these is load-bearing — violating one produces a bug that looks like something else.

### bun, not npm

Every JS toolchain invocation uses `bun`. The lockfile is `internal/admin/web/bun.lock`; there is no `package-lock.json`. The `Makefile`, the `//go:generate` directive, and both CI workflows all invoke bun. `npx` will technically run, but installing with npm produces a lockfile the repo doesn't track and CI's `--frozen-lockfile` will reject the drift.

### All identity derivation is content-addressed

No random UUIDs anywhere in the identity path. The only randomness in the fingerprint layer is `mimicry.NewRequestUUID()`, used for the per-request `x-client-request-id` header (`cc-core/mimicry/headers.go`) and the internal telemetry `event_id` in the sidecar — both of which are genuinely per-request in a real client. Everything else is derived:

- `DeviceIDFor(accountKey)` — stable per OAuth account, across credential-file rotations and across every client token routed through it.
- `SessionIDFor(accountKey, clientToken, firstUserMessage)` — stable within a conversation, rotating with a new one. The same function feeds both the body's session id and the session-id header so the two can never disagree.
- `auth.HostProfile` / `ProfileFor(accountKey)` — the sidecar's advertised host, sha256-anchored the same way.

**If you need a new stable identifier, derive it from the account key** — or from account key + client token if it must differ per downstream user. A `uuid.New()` in this path means the same account presents a new machine on every restart, which is exactly the signal the mimicry layer exists to suppress. (Note the sidecar *does* use `math/rand` for jitter and process-metric noise — that's deliberate volatility in fields a real process would vary, not identity.)

### OAuth credential file fields are append-only

`parseFile` in `cc-core/auth/oauth.go` reads every field through the optional-cast pattern:

```go
label, _ := raw["label"].(string)
if v, ok := raw["max_concurrent"].(float64); ok { /* … */ }
```

A missing field yields the zero value and a sensible fallback, never an error. New fields must follow the same pattern. Never make a field required, never rename one, never change its type — old credential files on disk must keep loading after an upgrade, and there is no migration step for them.

### Per-provider stickiness keys on normalized provider + client token

The key is `auth.NormalizeProvider(provider) + "|" + clientToken` (see `internal/server/codex_ws.go:116`). One client token is used against both endpoints, but the two providers must not share a pool slot, an RPM budget, or a concurrency budget — Claude saturation must never block that client's Codex traffic. Don't collapse the key to just the token, and don't skip `NormalizeProvider` (raw provider strings have legacy spellings; an empty string means Anthropic).

### Hop-by-hop and ingress headers are stripped before forwarding

`hopHeaders` (`internal/server/proxy.go:30`) and `stripIngressHeaders` (`internal/server/proxy.go:1400`) are applied on every upstream request on every path — Anthropic OAuth, Anthropic API-key, Codex API-key, Codex OAuth, and both retry paths. Behind a CDN tunnel, a leaked loop-detection header (`Cdn-Loop`) trips the upstream WAF and the request fails in a way that looks like a credential problem. **Don't loosen this filter**, and if you add a new upstream request path, call `stripIngressHeaders` on it.

### Other conventions a newcomer would plausibly violate

- **Never read `config.yaml`, `auths/`, `tokens.json`, `logs/`, or `state.json` into anything you commit or log.** They are gitignored for a reason and contain live credentials.
- **The engine split is per-endpoint, not per-route.** Adding a route means deciding which engine(s) it belongs to (`buildClaudeEngine` / `buildCodexEngine`, `internal/server/server.go:308` and `:336`), and whether it should only exist on the primary endpoint (admin, status, billing routes are primary-only).
- **`Pool.Release` is called exactly once per request** and `Acquire`/`Release`/`Unstick` must all be handed the *same* session id. An early return that skips `Release` leaks an active-session slot forever.
- **Decompress before you parse.** The proxy advertises `gzip, br` to match a real client; `maybeDecompressResponse` un-packs it. Every internal consumer (usage parsing, SSE streamer, model rewrite) expects plain bytes — don't add a parser upstream of the decompression.
- **The request-log index must be opened after `SetBucketLocation` and before the writer.** The index materializes day labels in the display timezone; opening it first bakes in the wrong zone and forces a rebuild.
- **Aggregates must stay on the index.** The panel's whole cost model is that low-cardinality filters are answered by grouping a pre-summed cube. A query that adds a sub-day time bound silently falls back to a row scan — measured at tens of seconds on a production-sized archive. If you add a filter, check it against `cubeEligible` in cc-core.
- **Commit messages follow Conventional Commits** with a scope that names the subsystem (`fix(codex-ws): …`, `perf(admin): …`, `chore(deps): …`). The git log is uniform; match it.

---

## 5. Adding things

### A new admin API endpoint

1. Add the handler to `internal/admin/admin.go` (or the topical file — `saas_admin.go`, `invoices.go`, `inbox.go`, `status.go`).
2. Register it in `(*Handler).Register` (`internal/admin/admin.go:245`) inside the `api := r.Group(base + "/api")` block, so it inherits the admin auth middleware and the configurable `admin_path` prefix. Public status routes go through `RegisterStatus` instead.
3. Add the client call in the React panel under `internal/admin/web/src/`. Remember `bun run build` runs `tsc --noEmit` first — a type error fails CI.
4. If the endpoint reads request history, go through the request-log index API rather than scanning; check the filter is cube-eligible.
5. Watch out for the panel's load budget: the SPA must issue **one** `/api/summary` per load. Don't add a second call to an expensive aggregate as an auth probe.

### A new config key

All in `internal/config/config.go`:

1. Add the field to the right struct with a `yaml:"…"` tag. Use `,omitempty` unless the key is always meaningful, so a written-back config stays readable.
2. Add its default to `applyDefaults` — the pattern is `if c.Field == zero { c.Field = default }`. Named constants for defaults that other packages need (e.g. `DefaultCodexConcurrencyMultiplier`).
3. Add validation to `Load`, *after* `applyDefaults`, returning a `fmt.Errorf("config: …")`. The existing example refuses `log_jsonl_disabled` together with `log_index_disabled` because that combination leaves the request-log writer with nowhere to put a record — reject impossible combinations at startup rather than discovering them at runtime.
4. Document it in [[Configuration]].
5. If the key changes a default that affects existing deployments, prefer defaulting to the old behavior. Note how the Codex endpoint defaults to *configured but disabled* so upgrading a binary never flips on a new listener.

### A new provider or route

1. Routes attach in `buildClaudeEngine` / `buildCodexEngine` (`internal/server/server.go:308`, `:336`). Decide the engine, and whether it is primary-only.
2. A genuinely new provider means a new engine builder plus a new `EndpointConfig` in `internal/config/config.go`, and `pickPrimary` (`server.go:218`) needs to know about it.
3. The provider constant and `NormalizeProvider` live in cc-core `auth` — a new provider is a cc-core change first.
4. Every new upstream request path needs: `stripIngressHeaders`, a `Pool.Acquire`/`Release` pair with a consistent session id, `classifyUpstreamStatus` for its error handling, and a usage-recording path that only bills observed quantities.

### A new sidecar step

This is a **cc-core** change (`cc-core/sidecar/`).

1. Confirm the step exists in a capture — a sidecar request nobody's real client makes is worse than none.
2. Add it to the bootstrap sequence with its own relative delay, its own `User-Agent`, and its own `Anthropic-Beta` (a real client mixes several client identities across these calls; a uniform UA is itself a signal). Mark public endpoints as unauthenticated.
3. Extend the `wants` map in `cc-core/sidecar/sidecar_test.go` — the test fails both on a missing expected path and on an unexpected one.
4. Keep it off the API-key path: only OAuth subscription credentials get sidecars.
5. Tag cc-core, bump both forks.

### A new model price entry

Built-in prices live in cc-core `pricing/pricing.go` (`builtIn`, `builtInProviderDefaults`); the fork only supplies overrides.

- **Permanent / correct-for-everyone** → add to the cc-core built-in catalog and extend `pricing/pricing_test.go`, then bump both forks. Mind the four-level fallback (exact → prefix → provider default → global default) and that lookup is thinking-suffix and dated-variant aware, so a prefix entry may already cover your model.
- **Deployment-specific** → set it under the `pricing:` key in `config.yaml` (`pricing.Config` = `default` / `provider_defaults` / `models`, each a `ModelPrice` with `input_per_1m`, `output_per_1m`, `cache_read_per_1m`, `cache_create_per_1m`, optional `cache_create_1h_per_1m`).
- Introductory or promotional rates that expire are a trap: they silently under-bill after the expiry date, and nothing in the code will tell you. Record the expiry somewhere you will actually see it. See [[Billing-and-Usage]].

---

## 6. The capture archive

Every fingerprint constant — the pinned client version, the user-agent, the beta lists, the system-block layout, the sidecar step timings and their per-step user-agents — is derived from **recorded real-client traffic**, not from guesswork. That archive is the ground truth. If a constant and a capture disagree, the capture wins.

**It lives in cc-core (`crack/`), not in this repo.** It was consolidated there so the captures sit next to the code they pin; both forks dropped their local copies. It is organized by client, one directory per capture target, each with its own `SPEC.md` that states the authoritative constants and the diff against the previous target. Only the current target per client is kept (plus one older Claude capture retained specifically as the login-flow baseline, because it contains probe rows the newer one doesn't); superseded versions are pruned and live in git history. There is also a comparison note covering how the OAuth path differs from the third-party API-key path, and a `scripts/` directory holding the redaction tooling.

Committed rows are **structurally redacted**: shape is verbatim (keys, block layout, cache-control placement, beta lists, versions, env axes, metadata shape); all identity and prose is masked. Raw dumps are never committed.

### Bumping the targeted client version

1. Capture a fresh session of the real client through a proxy; export the dump.
2. Run the redaction script (`crack/scripts/extract_live.py`) over the dump into a new per-version rows directory. Never hand-edit rows — the script is what guarantees the masking is complete.
3. Write the new `SPEC.md` as a **diff against the previous target**, not a fresh description. That diff is what reviewers read.
4. Update the constants in cc-core `mimicry/` and `sidecar/` (and `auth/codex_*` for the Codex path). The version string appears in more than one place — the user-agent and the version baked into the request body must agree, because the disagreement is itself a detectable signal. Move them together.
5. `go test ./...` in cc-core, then tag a release.
6. Bump the cc-core dependency in **both** forks.

The git log here shows this rhythm clearly: a run of `chore(deps): bump cc-core … (CC 2.1.xxx fingerprint)` commits, each one a whole client-version bump collapsed into a single dependency change on this side.

### Stale local `crack/` in this repo

A `crack/` directory still exists in the working tree, containing only `crack/scripts/`. **It is untracked** — `git ls-files crack` returns nothing, and `.gitignore` explicitly excludes `crack/scripts/redaction_map.json` as a local-only file holding real captured secrets. It is a leftover from before the consolidation into cc-core and has no role in the build. Do not read it, do not commit it, and don't treat it as a source of truth; the archive in cc-core is the only one. Deleting it locally is safe once you no longer need the local redaction map.

---

## 7. Gotchas

Things that look like bugs and are not.

- **CI never runs the tests.** Deliberate-by-omission, but real: `go test` is your responsibility before pushing.
- **`go.mod` says Go 1.26 while CI pins 1.24.** The toolchain auto-upgrades; the build is fine.
- **The Codex endpoint defaults to configured-but-disabled.** Upgrading the binary must never open a listener the operator didn't ask for.
- **A retryable upstream error is *withheld* from the client, not forwarded.** The client should see the outcome of the last attempt, not the first failure — surfacing it early would defeat failover.
- **A `200` response can be classified as a failure.** A dead relay answers 200 with an HTML block page; response-contract validation is what catches it. Without this the credential looks healthy while billing zero tokens.
- **Some wire errors are retried on the *same* credential and never call `MarkFailure`.** Connection resets, `PROTOCOL_ERROR`/`REFUSED_STREAM`, and http2 connection-loss are transport flaps, not bad credentials. Classifying them as credential failures once took an entire pool dark in minutes.
- **A degraded credential is re-probed rather than quarantined forever.** Without the periodic re-probe, a flap that degrades everything is terminal: unhealthy → never acquired → never a success to reset the counter → dark until someone clicks a button.
- **A "model at capacity" error stays credential-local.** It is about the model, not the key; freezing the credential would be wrong.
- **`message_start` and `message_delta` usage overlays instead of summing.** Newer responses echo the input counters in the delta; adding them doubles every streaming request's input bill.
- **Advisor sub-usage *replaces* on each observation.** SSE emits the iterations array cumulatively, so appending would multiply the charge. Parent request count stays at one no matter how many sub-models ran.
- **WS billing settles per turn, asynchronously, not at socket close.** A socket can live an hour; deferring made cost lag reality and lost the whole session's billing on a mid-stream restart.
- **`api_keys` order in the config is meaningful** and the panel exposes a reorder endpoint — the list is a rotation order, not a set.
- **Body mimicry is skipped for some requests entirely** — for the cheapest model family, and for requests whose system prompt already looks like the real client passing through. Rewriting those would make them *less* authentic.
- **Sidecars never fire for API-key credentials.** The detection signal being hidden only applies to OAuth subscription accounts; sidecar traffic on an API key would be the anomaly.
- **The panel's asset paths are relative, and the Vite dev proxy path is hardcoded.** Both follow from the admin panel being mounted under a configurable prefix.
- **`bin/`, `dist/*`, `logs/`, `auths/`, `config.yaml`, `tokens.json` are gitignored but `dist/.gitkeep` is not.** `go:embed` needs the directory to exist even when empty.

---

See also: [[Architecture-Overview]] · [[Credential-Pool]] · [[Anthropic-Forward-Path]] · [[Codex-Path]] · [[Admin-Panel]] · [[Billing-and-Usage]] · [[Configuration]] · [[Operations]]
