# Operations

The runbook for someone actually running CPA-Claude on a host: how releases get
onto it, how it runs as a service, what it writes to disk, how you know it is
healthy, how you back it up, and what to look at when something is wrong.

For what the moving parts *are*, see [[Architecture-Overview]],
[[Credential-Pool]], and [[Admin-Panel]]. For config keys, see
[[Configuration]].

---

## 1. Deploying

### The release model

The norm is: **install from a published GitHub release. Do not copy a
locally-built binary onto a server.** A local `go build` produces a binary with
`version=dev`, which the installer's already-at-tag short-circuit cannot reason
about, and — unless you ran `make build` with `bun` on PATH — it may embed a
stale or empty admin SPA.

The pipeline is:

1. Push a `v*` tag. `.github/workflows/release.yml` triggers on `push: tags: v*`.
2. The workflow sets up Go 1.24 + bun, runs `make web` (the SPA build is
   mandatory — see [Upgrading](#8-upgrading)), verifies `go build ./...`, then
   runs GoReleaser.
3. `.goreleaser.yaml` builds `CGO_ENABLED=0` binaries for linux/darwin/windows ×
   amd64/arm64 (no windows/arm64), stamps `main.version` / `main.commit` /
   `main.buildDate` via ldflags, packs `tar.gz` archives named
   `cpa-claude_<version>_<os>_<arch>.tar.gz` (zip on Windows) alongside
   `README.md`, `LICENSE*`, `config.example.yaml`, and emits `checksums.txt`.
4. On the host, run `install.sh`, which fetches that release.

```bash
# Cut a release
git tag v0.19.60 && git push origin v0.19.60
# ...wait for the release workflow to publish the assets, then on the host:
curl -fsSL https://raw.githubusercontent.com/wjsoj/CPA-Claude/main/install.sh | bash
```

### What `install.sh` actually does

`install.sh` is a self-contained bash installer. Reading it top to bottom:

| Step | Behavior |
| --- | --- |
| Dependencies | Requires `curl` and `tar` (`install.sh:216`). |
| Platform detect | `uname -s` → `linux`/`darwin` (anything else errors, Windows users take the zip manually); `uname -m` → `amd64`/`arm64` (`install.sh:226`). |
| Tag resolution | `--version` / `CPA_VERSION`, default `latest`, resolved from `api.github.com/repos/wjsoj/CPA-Claude/releases/latest`. The API call always goes **direct**, never through the mirror (`install.sh:254`). |
| Mirror | `--mirror` / `CPA_MIRROR`, defaulting to a `gh-proxy.com/` prefix for the binary download only. `--mirror direct` (or `none`/`off`) disables it (`install.sh:71`). |
| Already-at-tag | If `<bin>/cpa-claude --version` already reports the resolved tag, it skips the download entirely and just restarts `cpa-claude.service` if one exists — so re-running the installer doubles as "restart after a config edit". `--force` / `CPA_FORCE=1` bypasses this (`install.sh:277`). |
| Download + verify | Fetches the asset and `checksums.txt`, compares sha256, and aborts on mismatch. A missing checksum entry is a warning, not a failure (`install.sh:305`). |
| Install | `install -m 0755` into `<prefix>/bin` (default prefix `/usr/local`, overridable with `--prefix` or `--bin-dir`), using `sudo` only when the directory is not writable (`install.sh:344`). |
| Upgrade path | If `/etc/systemd/system/cpa-claude.service` already exists, it is **preserved** — no unit is rewritten. The installer does `daemon-reload`, ensures the backup timer exists (deriving `--config` and `User=` by parsing `systemctl cat`), and restarts the service only if it was active (`install.sh:357`). |
| First install | On Linux with a TTY it offers to create `cpa-claude.service` running as the invoking user, fetching `config.example.yaml` to `~/.config/cpa-claude/config.yaml` if no config exists (`install.sh:373`). It does **not** enable/start the unit for you. |
| Backup timer | Either path installs `cpa-claude-backup.service` (oneshot) + `cpa-claude-backup.timer` (daily 03:30 with 15 min jitter, `Persistent=true`) and enables the timer. The oneshot is a clean no-op until `backup.enabled: true` (`install.sh:141`). |

Common invocations:

```bash
# Pin a tag, no mirror
curl -fsSL https://raw.githubusercontent.com/wjsoj/CPA-Claude/main/install.sh \
  | bash -s -- --version v0.19.60 --mirror direct

# User-local install
curl -fsSL .../install.sh | bash -s -- --prefix ~/.local

# Force a reinstall of the same tag
curl -fsSL .../install.sh | bash -s -- --version v0.19.60 --force
```

---

## 2. Running as a service

The unit `install.sh` writes (`install.sh:113`) is deliberately minimal:

```ini
[Unit]
Description=CPA-Claude relay
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=<service-user>
WorkingDirectory=<service-user-home>
ExecStart=/usr/local/bin/cpa-claude --config /home/<service-user>/.config/cpa-claude/config.yaml
Restart=on-failure
RestartSec=3
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

`PrivateTmp=true` matters beyond hygiene: the `backup` subcommand stages its
archive in the system temp dir rather than the config dir (which may be
root-owned while the service runs unprivileged) — see `cmd/server/backup_cmd.go:69`.

**`WorkingDirectory` is tested for existence, not just for emptiness.** A system
user created with `useradd --no-create-home` still has a home directory *named*
in its passwd entry — the directory just doesn't exist. systemd then kills the
unit at CHDIR with `status=200` before the binary ever runs, and the failure
looks like nothing at all: no application log, because there was no
application. `install.sh` therefore does `[ -d "$workdir" ] || workdir="/"`
rather than testing for an empty string.

This is worth knowing because of how it presents on a timer-driven unit. A
sibling deployment's off-host backup was disabled this way for 20 days — 20
failed runs, 0 uploads, and nothing in the service's own logs to say so. If a
oneshot unit is failing with no output, check `systemctl status` for
`status=200/CHDIR` before looking at the binary.

### OOM hardening

The stock unit is not enough on a **shared host with no swap and a userspace OOM
killer** (earlyoom, systemd-oomd, or the kernel's own). An API proxy is close to
the worst possible OOM victim:

- It is long-lived and holds *live* state that is expensive to rebuild — sticky
  credential assignments, active pool slots, in-flight SSE streams, the usage
  ledger's unflushed tail.
- Its RSS is dominated by buffered response bodies, so it looks "fat" to a
  score-by-memory heuristic exactly when it is *busiest and most useful*, not
  when it is leaking.
- Killing it fails every concurrent client at once and can strand upstream
  credentials mid-refresh, whereas the batch job next to it on the box could
  simply be re-run.

Add a drop-in rather than editing the installed unit (the installer preserves
existing units, but a drop-in survives any future rewrite):

```bash
sudo systemctl edit cpa-claude.service
```

```ini
[Service]
# Make the OOM killer look elsewhere first.
OOMScoreAdjust=-800
# Restart on clean exits too, not just failures.
Restart=always
```

```bash
sudo systemctl daemon-reload && sudo systemctl restart cpa-claude.service
```

`Restart=always` pairs with the negative score: if the process is killed anyway,
it comes back rather than sitting dead until someone notices. Shutdown is
graceful — `cmd/server/main.go:217` traps SIGINT/SIGTERM, cancels the background
refresher, shuts the HTTP engines down with a 10 s timeout, then flushes and
fsyncs the usage store and closes the request-log index before the writer.

---

## 3. Logging

There are **two** independent log streams. Do not confuse them.

### Server log (operational)

`internal/logging/logging.go` is deliberately tiny: it parses `log_level` from
the config, falls back to `info` on an unparseable value, and installs a logrus
text formatter with `FullTimestamp` and a `2006-01-02 15:04:05` layout.

- **Levels**: `trace | debug | info | warn | error` (`config.example.yaml:25`).
- **Format**: human-readable logrus text. Not JSON — this stream is for a human
  reading `journalctl`, not for ingestion.
- **Destination**: stdout/stderr. Under systemd that means the journal; there is
  no file target and no rotation inside the process. Rotation is the journal's
  job (`/etc/systemd/journald.conf`).

```bash
journalctl -u cpa-claude.service -f
journalctl -u cpa-claude.service --since "1 hour ago" -p warning
```

Useful lines this stream carries: credential inventory at boot, the endpoint
table (`endpoint claude [anthropic] → …  (primary — admin panel mounted here)`),
`usage/request-log buckets aligned to …`, index availability, `proxy: retrying
with a different credential`, and the monitor's probe outcomes.

### Request log (per-request telemetry)

Entirely separate: one record per terminal request, written under `log_dir` as
`requests-YYYY-MM-DD.jsonl` and/or into the `requests.db` SQLite index. Raising
`log_level` does not add request records, and lowering it does not remove them.
Its schema, the index, the archive-off tradeoff, and every aggregate built on it
are documented on [[Admin-Panel]] and [[Billing-and-Usage]]; retention and disk
behavior is in [Retention and disk](#7-retention-and-disk) below.

---

## 4. Monitoring and health

### Liveness

Every endpoint serves `GET /healthz` unauthenticated
(`internal/server/server.go:311`, `:339`), returning
`{"status":"ok","endpoint":"claude"|"codex"}`. That is the right target for a
load balancer or an external uptime check — it binds as soon as the engine
exists, so a Codex endpoint answers `/healthz` even before credentials are
usable.

`GET /status.json` on the Claude engine is the authenticated pool + usage
snapshot (`internal/server/server.go:322`), gated by client auth.

### The public status dashboard

The primary endpoint additionally mounts a public status site
(`internal/admin/status.go:28`):

| Route | Purpose |
| --- | --- |
| `/status` | 302 → `/status/` |
| `/status/` | the dashboard page (assets under `/status/assets/*`) |
| `/status/api/overview` | headline numbers |
| `/status/api/monitor` | the monitor snapshot described below |
| `/status/api/dashboard` | dashboard payload |
| `/status/api/query`, `/status/api/history` | POST lookups |

### What the monitor probes

`internal/monitor/monitor.go` keeps **one logical health record per provider**
(Claude, OpenAI) and combines two signals:

- **Passive** — zero cost, always live. `liveCounts` (`monitor.go:462`) walks
  `auth.Pool.Status()` and reports, per provider, how many credentials are
  healthy, the total, and whether at least one healthy credential has a free
  concurrency slot (`MaxConcurrent == 0` counts as always-free).
- **Active** — every `monitor.interval_minutes` (default 10; first probe 15 s
  after boot, `monitor.go:179`). It sends one `max_tokens: 1` `"ping"` request
  **directly to a healthy API-key credential's upstream** —
  `/v1/messages` for Anthropic, `/v1/chat/completions` for OpenAI, honoring the
  credential's `base_url`, model map and `proxy_url`
  (`monitor.go:273`, `monitor.go:316`). Round trip capped at 30 s.

**OAuth (subscription) credentials are never actively probed** — probing burns
quota and risks the account. A provider served only by OAuth records a *passive*
sample instead: `200` when the pool has healthy credentials, a synthetic `503`
("no healthy credentials") when it does not (`monitor.go:256`).

Config lives under `monitor:` in `config.example.yaml:242` — `enabled`,
`interval_minutes`, `client_token`, `claude_model` (default a Haiku), and
`openai_model`. History is persisted to `monitor.json` beside the config, written
via temp-file + atomic rename (`monitor.go:624`).

### What counts as an alert

The subtlety, and the reason this section has a test: **the active probe is not
allowed to paint the badge red.** It hits exactly one API-key credential and
never the OAuth path that real traffic takes, so it cannot prove the pool is
unable to serve.

- `Sample.realFailure()` (`monitor.go:99`) counts only a genuine origin 5xx.
  Cloudflare edge codes 520–527 are CF↔origin transport failures and are
  explicitly excluded; a transport error (`Status == 0`) is likewise no signal.
- `Sample.healthySignal()` (`monitor.go:111`) — a sample is green if it
  succeeded, **or** the pool had a healthy credential at that moment
  (`PoolHealthy`), **or** it was not a real failure. Only a genuine 5xx with no
  healthy credentials left docks the daily rollup.
- `deriveStatus()` (`monitor.go:543`) derives the badge from passive capacity
  alone: no credentials or none healthy → `down`; healthy + a free slot →
  `operational`; healthy but every slot busy → `degraded`.

`internal/monitor/monitor_test.go` is the ground truth for all of this, and is
worth reading before changing any of it:

- `TestHealthySignalDefersToPool` pins the full matrix — 5xx with a healthy pool
  is green, 5xx with a dead pool is red, CF 522 is green even with a dead pool,
  a 4xx probe rejection is green, and the passive `503` (no creds) is red.
- `TestDeriveStatus` asserts that a probe 500, a transport error, a CF 522, a
  400 bad probe body, a 403 rejected key, and a 429 per-key rate limit **all**
  leave the badge `operational` while healthy credentials remain — and that
  "healthy but saturated" is the only route to `degraded`.
- `TestRecordRollupAndPrune`, `TestPruneDaysKeeps90`, `TestLastDaysFillsGaps`,
  `TestUptimePct`, `TestRecentWindow` pin the history shape: a 48 h fine-grained
  window feeding the 24 h timeline, 90 daily rollups with gaps filled as
  zero-total placeholders.

So: **an operator alert is "healthy credential count hit zero"**, i.e. the badge
going `down` or `/status/api/monitor` reporting `healthy_creds: 0`. A red bar in
the uptime strip means the same thing. Individual probe failures are logged at
debug and are not actionable on their own.

### Upstream response validation

Related, and the reason a "healthy" credential can still be wrong:
`internal/server/upstream_health.go` classifies every upstream exchange.

- `classifyUpstreamStatus` (`upstream_health.go:67`) splits faults four ways:
  `faultClient` (400/404/405/413/422 and unknown 4xx — forwarded verbatim, never
  retried, never dents credential health), `faultUpstream` (408, 429, all 5xx),
  `faultCredential` (401, 402, 403), `faultNone`. Counting a client's malformed
  400 toward a circuit breaker is how one broken caller trips the breaker for
  everyone sharing the channel.
- `validateAnthropicResponse` (`upstream_health.go:112`) peeks (non-consuming)
  at the first bytes of a 2xx and requires either an SSE field line or a JSON
  object. This exists because a dead relay in front of `api.anthropic.com`
  answers `200 OK` with an HTML block page — which previously marked the
  credential healthy, streamed nothing to the client, and billed zero tokens.
  The check is shape-based, not `Content-Type`-based, because relays legitimately
  stream valid SSE under `text/plain`.

`internal/server/upstream_health_test.go` pins both, including the HTML block
page, the empty body, the bare JSON array, the `text/plain` SSE that must pass,
and the invariant that peeking never consumes the body.

---

## 5. Backup and disaster recovery

### > **Warning: the request-log SQLite index is NOT in the backup manifest.**

`requests.db` is not backed up. While the JSONL archive is on, that is fine —
the index is derived state and rebuilds itself from the `.jsonl` files. With
`log_jsonl_disabled: true` the index is the *only* copy of request history, and
it is in exactly one unbacked place. Before turning the archive off, read the
tradeoff on [[Admin-Panel]] and set up a periodic
[`export-requests`](#6-exporting-request-history) to a location you do back up.

### What is in the manifest

`buildManifest` (`cmd/server/backup_cmd.go:197`) collects:

| Entry | Source | Note |
| --- | --- | --- |
| `tokens.json` | beside `state_file` | **critical** — all client access. Logs a warning if absent. |
| `auths/` | `auth_dir`, flattened as `auths/<file>` | upstream OAuth refresh tokens — unrecoverable if lost |
| `config.yaml` | the `--config` path | |
| `saas.db` | `saas.db_path`, via `backup.SnapshotSQLite` (VACUUM INTO) | consistent WAL-free copy; only if present |
| `saas.db.jwt_secret` | beside it | only if present |
| `secrets/` | `<config-dir>/secrets` | best effort |
| `state.json` | `state_file` | usage ledger, best effort |
| `monitor.json` | `<config-dir>/monitor.json` | probe history, best effort |
| `invoices/` | `saas.invoice.pdf_dir` | issued invoice PDFs — **operator-uploaded, not generated**, so nothing can recreate them |

Not in it: `requests.db`, the `requests-*.jsonl` archive, and the binary itself.

### The manifest completeness guard

`assertManifestComplete` fails the run when something the config says should
exist did not make it into the archive: `saas.db` missing while `saas.enabled`
is true, or zero credentials collected while `auth_dir` is set. The error is
`refusing to ship an incomplete backup — missing …`.

This replaced a bare `len(entries) == 0` check, which was close to no guard at
all. **The failure mode it exists to prevent is the dangerous one:** point a
config at the wrong directory and every collector silently skips. The archive
ships with one file, the upload logs "uploaded 1 files", and the systemd
oneshot goes green. That is strictly worse than a failed backup — a failed unit
is visible, an empty archive is not. It encrypts, uploads, and restores
cleanly, and you discover it is empty at the moment you need it. This was
observed for real during a restore drill.

If a backup starts failing with this error after a config move, the fix is to
correct the paths, never to bypass the check.

### Where it goes, and encryption at rest

`runBackup` tars the manifest, seals it to an **X25519 public key**, and uploads
it to an S3-compatible bucket as `<prefix>YYYY-MM-DD.tar.gz.enc`
(`cmd/server/backup_cmd.go:62`, cc-core `backup/backup.go:65`). Config lives in
`internal/config/backup.go`:

```yaml
backup:
  enabled: true
  retention_days: 7            # rolling window; older dated objects pruned after each success
  recipient_pubkey: "<base64-x25519-public-key>"
  s3:
    endpoint: "<s3-endpoint-host>"
    region: "<region>"
    bucket: "<bucket>"
    prefix: "cpa-claude/"      # default when empty
    # Least-privilege WRITE key: PutObject + ListBucket + DeleteObject, NO GetObject.
    access_key_id: "@/etc/cpa-claude/s3_key_id"
    secret_access_key: "@/etc/cpa-claude/s3_secret"
```

- The `@/path` syntax (`cmd/server/backup_cmd.go:268`) reads the value from a
  file, so secrets stay out of the committed YAML.
- **The private key never lives on the server.** Backups are sealed to the public
  key only, so a compromise of the host *or* the bucket cannot read them.
  Correspondingly, **losing the private key makes every backup unrecoverable** —
  store it offline in at least two safe places.
- Retention defaults to 7 days; the endpoint defaults are applied in
  `applyDefaults` (`internal/config/backup.go:36`).

### Setting it up

```bash
# 1. Generate the keypair ONCE. Public → config, private → offline, never on the host.
cpa-claude backup keygen

# 2. Fill in backup.* in the config, then verify by hand.
cpa-claude backup --config /path/to/config.yaml
# → backup: uploaded N files → s3://<bucket>/cpa-claude/YYYY-MM-DD.tar.gz.enc

# 3. Schedule. install.sh already wrote and enabled these; confirm:
systemctl list-timers | grep cpa-claude-backup
systemctl status cpa-claude-backup.service
```

The timer fires daily at 03:30 with up to 15 minutes of jitter and
`Persistent=true` (a missed run catches up after a reboot). The oneshot exits 0
with a log line when `backup.enabled` is false, and non-zero on failure so
systemd surfaces it (`cmd/server/backup_cmd.go:48`).

### Restore procedure

Rebuilding a lost server needs exactly two things kept **offline**: the X25519
private key, and a **read-only** restore S3 key (GetObject + ListBucket) that is
separate from the server's write-only key.

```bash
# 1. Install the binary. Do NOT start the service yet.
curl -fsSL https://raw.githubusercontent.com/wjsoj/CPA-Claude/main/install.sh \
  | bash -s -- --version vX.Y.Z --force

# 2. Recreate the config dir.
mkdir -p ~/.config/cpa-claude

# 3. Restore the newest backup. The identity and read creds are passed on the
#    CLI so they never persist on the recovered host. The --config here only
#    needs backup.s3.{endpoint,region,bucket,prefix} to be filled in.
cpa-claude restore \
  --config ~/.config/cpa-claude/config.yaml \
  --date latest \
  --identity /path/to/offline/private-key \
  --s3-access-key-id <RESTORE_KEY_ID> \
  --s3-secret-key <RESTORE_KEY_SECRET> \
  --dest ~/.config/cpa-claude/

# 4. Put the WRITE-ONLY server key and recipient_pubkey back in the config.

# 5. Start.
sudo systemctl enable --now cpa-claude.service cpa-claude-backup.timer
```

Flags come from `runRestoreCmd` (`cmd/server/backup_cmd.go:92`): `--config`,
`--date` (`YYYY-MM-DD` or `latest`), `--identity` (a file path, or `-` for
stdin), `--dest` (defaults to the config's directory), and the two S3 overrides
(`--s3-secret-key` also accepts `@/path`).

**Verify after restore:**

- `systemctl status cpa-claude` — active.
- The admin panel lists the restored client tokens.
- Upstream OAuth credentials refresh without re-auth (i.e. `auths/` came back
  intact) — watch `journalctl` for refresh lines.
- `systemctl list-timers | grep cpa-claude-backup` — next run scheduled.

**After recovery:** rotate every credential that briefly existed on the recovered
host — at minimum the restore S3 key, and per your own policy the upstream
credentials too. See [Security hardening](#10-security-hardening).

---

## 6. Exporting request history

`cpa-claude export-requests` (`cmd/server/export_cmd.go`) writes indexed records
back out as JSONL — identical line format, so the output can be dropped straight
back into a log directory or piped to `jq`.

```bash
cpa-claude export-requests --config /path/to/config.yaml \
  --from 2026-07-01 --to 2026-07-31 \
  --out /var/backups/requests-2026-07.jsonl
```

| Flag | Meaning |
| --- | --- |
| `--config` | config path (default `config.yaml`) |
| `--from` | earliest day, `YYYY-MM-DD`, inclusive; empty = unbounded |
| `--to` | latest day, `YYYY-MM-DD`, inclusive; empty = unbounded |
| `--out` | output file, or `-` for stdout (default) |

Both dates are validated up front and a bad format exits 2. The record count goes
to **stderr**, so `--out -` pipes cleanly. The command re-applies
`requestlog.SetBucketLocation` from `display_timezone` before opening, because
day labels are materialized into the index in the display zone — the export has
to agree with the running server about what that zone is
(`cmd/server/export_cmd.go:51`).

### It opens the index read-only — why that matters

As of `6febd27`, the command uses `requestlog.OpenStoreForRead` rather than
`OpenStore` (`cmd/server/export_cmd.go:58`). The read-write `OpenStore` starts a
scanner that tails and writes the same database the live server is already
writing to. That is not corrupting — inserts are idempotent on
`(src_file, src_off)` — but it puts **two ingesters on one archive**: the
per-file row bookkeeping double-counts and both processes burn CPU re-reading the
same tail. The read-only handle opens `mode=ro`, starts no loop, and refuses a
schema newer than the binary knows rather than answering partially
(cc-core `requestlog/store_write.go:212`).

Practically: **it is safe to run `export-requests` against a live production
server.** The one requirement is that the exporting binary's schema version
matches the index — run the same version the server is running.

---

## 7. Retention and disk

What grows, in rough order of how fast:

| Artifact | Location | Growth | Pruned by |
| --- | --- | --- | --- |
| Request JSONL | `<log_dir>/requests-YYYY-MM-DD.jsonl` | one line per terminal request; hundreds of MB at scale | `Writer.gc()` on daily rotation, deleting files older than `log_retention_days` |
| Request index | `<log_dir>/requests.db` | one row per request + the `agg_cube` rollup | `pruneBefore` (`DELETE` + `incremental_vacuum`) to the same cutoff |
| Usage ledger | `state_file` (`state.json`) | bounded by credential count × windows | self-bounded; rewritten in place |
| Client tokens | `tokens.json` beside `state_file` | one entry per token | manual, via [[Admin-Panel]] |
| Credential files | `auth_dir/*.json` | one per upstream account | manual |
| Monitor history | `monitor.json` | 48 h of samples + 90 daily rollups per provider | `record`/`pruneDaysLocked` on every probe |
| Server log | journal | by `log_level` and traffic | journald (`SystemMaxUse=`) |

`log_retention_days` defaults to 90 in `config.example.yaml:42`; `0` means keep
forever. Retention runs on log rotation, which is cheap
(cc-core `requestlog/requestlog.go:425`).

**Retention behaves differently with the archive on vs off:**

- **Archive on** (default) — `gc()` prunes the index to the cutoff *and* deletes
  the expired `requests-*.jsonl` files. The index is derived state: delete
  `requests.db` at any time and it rebuilds from the files on the next start.
- **Archive off** (`log_jsonl_disabled: true`) — no files are written, so there
  is no file whose absence could signal expiry. `pruneBefore` is what enforces
  retention *at all*. The index becomes the only copy: it is not in the backup
  manifest, `RewriteClientMask` becomes a single `UPDATE` instead of a rewrite of
  every rotated file, and `export-requests` is the only way back to a `.jsonl`.
  `log_jsonl_disabled` and `log_index_disabled` are mutually exclusive — config
  `Load` refuses the pair.

> **Do not change `display_timezone` while the archive is off** without exporting
> first. A zone change invalidates every materialized day label, and
> `reconcileBucketLocation` responds by `DELETE`-ing `req`, `agg_cube` and
> `ingest` and rebuilding from the JSONL (cc-core `requestlog/store.go:519`).
> With no JSONL there is nothing to rebuild from.

Sizing rule of thumb from a production archive: ~980k records ≈ 434 MB of JSONL,
with `agg_cube` collapsing that to ~10k rollup rows.

---

## 8. Upgrading

### Bumping cc-core

Most of what matters — the credential pool and health model, usage ledger,
pricing, client tokens, request log, rate limiting, the Claude Code
mimicry/sidecar fingerprint, Anthropic OAuth, Codex JWT — lives in
`github.com/wjsoj/cc-core`, not this repo. The rule is:

**Fingerprint / mimicry / sidecar / auth changes land in cc-core first. Then both
consuming forks bump the dependency.** Never patch a fingerprint constant locally
— the two forks would drift, and the version in the `User-Agent` would disagree
with the `cc_version=` baked into the request body, which is itself a
fingerprint signal.

```bash
go get github.com/wjsoj/cc-core@v0.8.66
make tidy
go build ./... && go test ./...
git commit -am "chore(deps): pin cc-core to v0.8.66"
```

The commit history is the model to copy: `chore(deps): bump cc-core vX -> vY
(<what changed>)`, one dependency bump per commit, message naming the CC or
codex-tui version the fingerprint now targets.

### The SPA build requirement

The admin panel is a React + Vite app at `internal/admin/web/`, built with **bun,
not npm**, into `internal/admin/web/dist/` and embedded with `//go:embed`.

- `make build` = `bun install` + `bun run build` + `go build -o bin/cpa-claude`.
  It requires `bun` on PATH.
- Plain `go build ./...` skips the SPA and embeds whatever is already in `dist/`
  — fine for backend-only iteration, wrong for anything you ship.
- Both CI and the release workflow run `make web` before `go build`, so the SPA
  is mandatory in releases. This is the other reason not to deploy a local
  build: a `go build`-only binary can ship a stale panel.

### Migration and rollback

- **Migrations are forward-only and automatic.** The request-log index applies
  its schema migrations on `OpenStore`; the OAuth credential-file format is
  append-only, and `parseFile` tolerates missing fields with fallbacks, so old
  credential files keep loading across upgrades.
- **Rolling back the binary is easy; rolling back across an index migration is
  not.** An older binary opening a newer `requests.db` will refuse it rather than
  answer partially. If you must downgrade past a schema bump, export first
  (`export-requests`), move `requests.db` aside, and let the older binary rebuild
  from the JSONL.
- Roll back with the installer, which will restart the preserved unit:
  ```bash
  curl -fsSL .../install.sh | bash -s -- --version v0.19.59 --force
  ```
- Back up before any upgrade you are unsure about — `cpa-claude backup --config
  <cfg>` is a one-command snapshot of everything that is not reproducible.

---

## 9. Troubleshooting

| Symptom | Likely cause | What to check |
| --- | --- | --- |
| Whole pool goes dark at once; every credential unhealthy within seconds | A wire-level flap misclassified as a credential failure. A CDN edge killing a pooled HTTP/2 connection fails every in-flight stream simultaneously; if those aren't classified transient, the burst of `MarkFailure` crosses the 5-consecutive hard-fail threshold on every credential at once | `journalctl` for `connection reset`, `PROTOCOL_ERROR`, `REFUSED_STREAM`, `http2: client conn not usable`, `client connection lost`. These must be retried on the *same* credential (cc-core `auth/retry.go`, `IsTransientNetErr`). If a new fragment isn't in the list, it lands in cc-core, not here. Degraded credentials self-recover after ~5 min of quarantine; hard-failures need a manual clear from [[Admin-Panel]] |
| `503` from `/v1/messages` or `/v1/responses` | Every credential was excluded. The body says which of five distinct reasons | `poolUnavailable` (`internal/server/proxy.go:402`) composes it: *no credentials configured* (0 s); *all hard-failed or disabled — retrying will not help* (0 s, needs an operator); *all rate-limited or out of quota, earliest resets in T* (`Retry-After: T`); *N of M temporarily degraded, being re-probed* (30 s); *all at their concurrency limit* (5 s). `Retry-After` is set only when waiting actually helps. Match the reason to the fix: raise `max_concurrent`, add credentials, or clear hard-failures |
| Panel pages that were fast now take 10–30 s | An aggregate stopped hitting the index and fell back to a full scan of `req` (or of the JSONL, if the index failed to open) | `journalctl` at boot for `request log: index unavailable (…); queries fall back to scanning`. Otherwise: a query whose filters `cubeEligible` rejects — any sub-day `From`/`To` bound forces a row scan instead of grouping `agg_cube`. See [[Admin-Panel]]. Watch for a cache TTL shorter than the query it is caching, which can never be hit |
| Panel is empty / historical days missing right after a config change | `display_timezone` changed, so `reconcileBucketLocation` dropped every derived row and is rebuilding the index from the JSONL | `journalctl` for `requestlog: display zone changed X -> Y; rebuilding index`. Wait for the rebuild. **If `log_jsonl_disabled: true`, there is nothing to rebuild from** — restore from an `export-requests` dump |
| Codex WebSocket client receives apparent garbage / binary noise | Protocol negotiated wrong on the upstream dial — a uTLS Chrome fingerprint advertises `h2` in ALPN, so the "WebSocket" is actually carrying HTTP/2 frames | Confirm the build is new enough that the WS dial pins ALPN to `http/1.1` (cc-core; landed as `db3a5df` here). Also check `codex_ws.enabled` and the `client_max_sessions` fair-share cap — a WS session holds its pool slot for the socket's whole life |
| WS session drops with no explanation | The socket used to be dropped silently on error | Current builds send a close frame with a reason and log why (`5bc3215`). Read the close reason in the client and the matching server log line |
| Credential looks healthy but logs only zero-token rows | A relay in front of the upstream answered `200 OK` with an HTML block page or an empty body | `validateAnthropicResponse` (`internal/server/upstream_health.go:112`) now rejects these as contract violations. If you see them, the relay is dead or blocking — check its `base_url` and any per-credential `proxy_url` |
| One broken client appears to degrade the channel for everyone | A client-side 4xx being counted toward credential health | `classifyUpstreamStatus` (`upstream_health.go:67`) must classify 400/404/405/413/422 as `faultClient`: forwarded verbatim, no retry, no health impact. Only 408/429/5xx and 401/402/403 count |
| Behind Cloudflare Tunnel, upstream rejects everything | Ingress headers leaking through. `Cdn-Loop: cloudflare` trips CF's loop-prevention WAF on `api.anthropic.com` | The `hopHeaders` map and `stripIngressHeaders` in `internal/server/proxy.go` must stay strict. Do not loosen the filter to "fix" a header you want to pass through |
| Payment top-ups intermittently hang, then succeed on retry | A payment gateway CDN edge IP blackholing TCP — the connection neither completes nor is refused, so a default client waits indefinitely | Mitigated by a short connect timeout plus a retry that lands on a different edge IP. If it recurs, confirm the timeout is actually short (single-digit seconds, not the default), and take it up with the gateway to have the bad IP pulled from rotation — a client-side timeout is a band-aid, not the fix |
| Service disappears with no crash log | OOM killer, on a shared host with no swap | `journalctl -k | grep -i "killed process"`, `journalctl -u earlyoom` or `systemd-oomd`. Apply the `OOMScoreAdjust=-800` + `Restart=always` drop-in from [Running as a service](#2-running-as-a-service) |
| `install.sh` downloads nothing and just restarts | Working as designed: the on-disk binary already reports the resolved tag | Pass `--force` (or `CPA_FORCE=1`) to reinstall the same tag |
| `install.sh` fails at download but the tag resolved fine | The mirror is the problem, not GitHub — tag resolution always goes direct, only the asset goes through the mirror | Retry with `--mirror direct` |
| `export-requests: index schema is vN, this build expects vM` | The CLI binary and the running server are different versions | Run `export-requests` with the same binary version the service is running |
| A oneshot/timer unit fails instantly with no application output | systemd `status=200/CHDIR` — `WorkingDirectory` names a home directory that `useradd --no-create-home` never created | `systemctl status <unit>`; reinstall so the unit falls back to `/`, see [Running as a service](#2-running-as-a-service) |
| `refusing to ship an incomplete backup — missing …` | A config path no longer resolves, so a collector silently skipped | Fix the path. Do **not** bypass the guard — it is what stands between you and a green-but-empty archive |
| Backup unit green, archive suspiciously small | Predates the completeness guard | Upgrade, then verify with a real `restore` drill into a scratch directory |
| A Codex OAuth credential stops serving with no prior quota or health signal | Billing delinquency — the account works until its grace period ends, then loses entitlement | Probe it: `POST /api/auths/:id/codex-subscription`. Nothing in the pool's health or quota view can predict this |

---

## 10. Security hardening

CPA-Claude holds **live upstream credentials** — OAuth refresh tokens that
resurrect themselves indefinitely, and API keys that bill real money. Treat the
host as a credential store, not as a stateless proxy.

**Restrict admin panel exposure.** The panel (`admin_path`, default `/admin/`)
mounts on the primary endpoint and can upload credential files, mint client
tokens, and clear health state. Set a strong `admin_token`, change `admin_path`
off the default, and prefer binding the proxy to loopback with a reverse proxy in
front rather than exposing it directly. If the panel does not need to be
reachable from the internet, restrict it at the reverse proxy by source address —
`/healthz` and `/status/` are the only surfaces that need to be public.

**Put TLS in front.** Terminate TLS at a reverse proxy (Caddy, nginx, a tunnel)
rather than serving the proxy's plain HTTP ports publicly. Client tokens travel
in `Authorization: Bearer` headers on every request; there is no second factor
behind them. If you use a tunnel, keep the ingress-header stripping in
`proxy.go` intact — see the Cloudflare row in the troubleshooting table.

**Rotate on any host compromise.** If the machine is compromised — by any route,
including a component that has nothing to do with this service — assume every
secret that was on disk is disclosed and rotate all of it: client tokens in
`tokens.json`, every credential in `auth_dir` (revoke upstream, do not merely
delete the file), the admin token, the backup S3 write key, and any
`@/path`-referenced secret files. The backup **private** key is unaffected if
you kept it offline as instructed — that is the point of sealing to a public key.

**Keep third-party agents on the host patched and locked down.** Monitoring
agents, metrics exporters, and their web control panels are a common way in on
a shared box, and they typically run with more privilege than they need. Patch
them, do not expose their panels to the internet, put real authentication in
front of any that have one, and prefer running them unprivileged. A proxy holding
live credentials should not share a host with an unmaintained agent.

**Least privilege elsewhere:**

- Run the service as a dedicated unprivileged user; keep `NoNewPrivileges=true`
  and `PrivateTmp=true`.
- `config.yaml`, `tokens.json`, `state.json` and everything in `auth_dir` are
  written `0600`/`0640` — keep it that way, and keep the whole config directory
  off any world-readable path.
- Use the `@/path` secret-file syntax so credentials are not in the YAML you
  might paste into an issue.
- The backup S3 key should be write-only (PutObject + ListBucket + DeleteObject,
  **no** GetObject). The read-only restore key stays offline with the private
  key, and is used only during a recovery.
- Every credential in `auth_dir` may set its own `proxy_url`; egressing distinct
  accounts from distinct IPs limits what a single compromised egress path can
  correlate.
