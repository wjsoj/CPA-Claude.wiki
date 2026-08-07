# Quick Start

Get a CPA-Claude gateway running, add the first upstream credential, issue a
client token, and point Claude Code / Codex CLI at it.

See [[Configuration]] for the full config reference, [[Architecture-Overview]]
for how the pieces fit, and [[Operations]] for day-2 concerns (systemd,
backups, retention).

## What you need

| Requirement | Version / notes |
| --- | --- |
| Go | `go 1.26.2` per `go.mod`. Only needed to build from source. |
| bun | Any recent version. Required by `make build` / `make web` — the admin SPA toolchain is bun, **not** npm (lockfile is `bun.lock`). |
| cgo | Not needed. SQLite is `modernc.org/sqlite` (pure Go). |
| tzdata | Needed on the host for `display_timezone` to resolve; without it buckets silently stay in UTC (`cmd/server/main.go:71`). |
| curl + tar | Only for `install.sh`. |

Nothing else is mandatory. An upstream HTTP/SOCKS proxy is optional and
configured per credential or globally (`default_proxy_url`).

## Install a release binary

```bash
curl -fsSL https://raw.githubusercontent.com/wjsoj/CPA-Claude/main/install.sh | bash
```

`install.sh` does the following:

1. Detects OS (`linux`/`darwin`) and arch (`amd64`/`arm64`); Windows users take
   the zip from Releases manually.
2. Resolves the tag. `latest` is looked up **directly** against
   `api.github.com` — never through the mirror, which commonly 403s that host.
3. Downloads `cpa-claude_<version>_<os>_<arch>.tar.gz` and verifies it against
   `checksums.txt` (a missing checksum entry warns and continues).
4. Installs the binary to `<prefix>/bin` (`sudo` only if the directory is not
   writable).
5. If a `cpa-claude.service` already exists it is **preserved**, reloaded, and
   restarted when it was active. Otherwise, on an interactive Linux TTY, it
   offers to create one, fetching `config.example.yaml` to the chosen path if
   no config is there yet.
6. Installs `cpa-claude-backup.service` + `cpa-claude-backup.timer` (daily
   `03:30` with a 900 s jitter). The oneshot is a clean no-op until
   `backup.enabled` is set.

Short-circuit: if the installed binary already reports the target tag, the
download is skipped and the service is simply restarted — which makes re-running
the installer a convenient "restart after a config edit". `--force` bypasses it.

| Flag | Env | Default | Effect |
| --- | --- | --- | --- |
| `--version <tag>` | `CPA_VERSION` | `latest` | Install this exact tag. |
| `--prefix <dir>` | `CPA_PREFIX` | `/usr/local` | Binary goes to `<dir>/bin`. |
| `--bin-dir <dir>` | `CPA_BIN_DIR` | `<prefix>/bin` | Override the binary dir directly. |
| `--mirror <url>` | `CPA_MIRROR` | `https://gh-proxy.com/` | Prefix for `github.com` / `raw.githubusercontent.com`. `direct`/`none`/`off` disables it. |
| `--force` | `CPA_FORCE=1` | off | Reinstall even when already at the target tag. |
| — | `GITHUB_TOKEN` | — | Sent as a bearer token on GitHub requests (rate limits). |

## Build from source

```bash
make build        # bun install + vite build, then go build -o bin/cpa-claude ./cmd/server
make web          # SPA only
make web-install  # bun install only
make web-dev      # Vite dev server on :5173, API proxied to :8317
make generate     # go generate ./... (runs the embedded bun build)
make tidy         # go mod tidy
make clean        # wipe dist/, node_modules/, bin/
go build ./...    # Go-only; skips the SPA
go test ./...     # all tests
```

`internal/admin/web/dist/` is embedded via `//go:embed all:web/dist`
(`internal/admin/admin.go:46`). Plain `go build ./...` works without bun as long
as that directory exists — it may hold nothing but `.gitkeep`, in which case the
panel 404s but the proxy itself is fine. CI runs `make web` before building, so
released binaries always carry a real SPA.

## CLI

The binary dispatches on `os.Args[1]` before flag parsing
(`cmd/server/main.go:37`), so a bare `--config` invocation still means "run the
server".

### `cpa-claude` (default — run the server)

| Flag | Default | Effect |
| --- | --- | --- |
| `--config <path>` | `config.yaml` | Config file. Its directory is the anchor for every relative path in it. |
| `--version` | — | Print `cpa-claude <version> (commit=… built=…)` and exit. |

### `cpa-claude backup`

Snapshots the critical state, encrypts it to the X25519 recipient key, and
uploads `<prefix>YYYY-MM-DD.tar.gz.enc`, pruning objects older than
`backup.retention_days`. Exits non-zero on failure so the systemd oneshot
reports it. A no-op (exit 0) when `backup.enabled` is false.

| Flag | Default | Effect |
| --- | --- | --- |
| `--config <path>` | `config.yaml` | Config file (S3 target + recipient key). |

Manifest (`cmd/server/backup_cmd.go:197`): `saas.db` (via `VACUUM INTO`) and its
`.jwt_secret` if present, `tokens.json`, the config file, every file in
`auth_dir`, every file in `<config-dir>/secrets/`, `state.json`, `monitor.json`.
**`requests.db` is deliberately not in it** — see `log_jsonl_disabled` in
[[Configuration]].

### `cpa-claude backup keygen`

Takes no flags. Prints a fresh X25519 keypair. Put the public half in
`backup.recipient_pubkey`; keep the private half **offline** — it never needs to
exist on the server, and losing it makes every backup unrecoverable.

### `cpa-claude restore`

| Flag | Default | Effect |
| --- | --- | --- |
| `--config <path>` | `config.yaml` | Config file, used only for the S3 target. |
| `--date <YYYY-MM-DD>` | `latest` | Which dated object to pull. |
| `--identity <path>` | — | **Required.** Offline private key file; `-` reads stdin. |
| `--dest <dir>` | config file's directory | Where the archive is extracted. |
| `--s3-access-key-id <id>` | from config | Override — use a read-capable restore key, since the backup key should have no `GetObject`. |
| `--s3-secret-key <secret>` | from config | Override. `@/path` reads the secret from a file. |

### `cpa-claude export-requests`

Writes request-log records back out as JSONL — the escape hatch that makes
`log_jsonl_disabled` reversible. Output is the identical line format, so the
result can be dropped straight back into a log directory. Opens the index
**read-only**, so it is safe to run while the server holds the same database.

| Flag | Default | Effect |
| --- | --- | --- |
| `--config <path>` | `config.yaml` | Config file (`log_dir`, `display_timezone`). |
| `--from <YYYY-MM-DD>` | unbounded | Earliest day to include. Rejected with exit 2 if unparseable. |
| `--to <YYYY-MM-DD>` | unbounded | Latest day to include. |
| `--out <path>` | `-` | Output file (mode `0600`), or stdout. |

Record count goes to stderr; exits 2 when `log_dir` is unset.

## First run

**1. Write a config.**

```bash
cp config.example.yaml config.yaml
```

The two things that matter on the first pass:

```yaml
admin_token: "<a-long-random-string>"   # empty disables the panel entirely
admin_path: /mgmt-console               # change it; it hides the panel from /admin scans
```

There is no admin username/password and no bootstrap wizard — `admin_token` *is*
the credential. The panel's login screen exchanges it for a session; the API
underneath accepts `X-Admin-Token: <token>` or `Authorization: Bearer <token>`
(`internal/admin/admin.go:392`).

**2. Start it.**

```bash
cpa-claude --config config.yaml
```

Starting with zero credentials is allowed *if* `admin_token` is set — the server
logs `no upstream credentials loaded; waiting for admin panel uploads` and waits.
With neither, startup is fatal (`cmd/server/main.go:120`).

**3. Add the first upstream credential.** Open
`http://127.0.0.1:8317/mgmt-console/` and use one of:

- **Sign in with Claude** — standard Anthropic PKCE. Opens the authorize URL in a
  new tab; paste the callback URL back to complete the token exchange.
- **Session cookie** — paste a Claude session cookie plus a mandatory upstream
  proxy URL. The proxy is not optional: driving `claude.com` from a bare server
  IP fails Cloudflare's checks and risks the account.
- **Upload** an existing OAuth JSON into `auth_dir` (files from upstream
  CLIProxyAPI drop in unchanged).
- **Add an API key** — or declare keys in `config.yaml` under `api_keys`; each
  entry materializes as a file in `auth_dir` on first load.

See [[Credential-Pool]] for what the pool does with them.

**4. Issue a client token.** Tokens live in `tokens.json` next to `state_file`,
**not** in `config.yaml`. Create one from the panel's Tokens page, or:

```bash
curl -sX POST http://127.0.0.1:8317/mgmt-console/api/tokens \
  -H "X-Admin-Token: <admin-token>" -H 'Content-Type: application/json' \
  -d '{"generate":true,"name":"laptop","max_concurrent":10,"rpm":60}'
```

The full token value is returned exactly once. Client auth **fails closed** —
an empty token store does not open the proxy up (`internal/server/server.go`,
`clientAuth`).

## Pointing a client at the proxy

Clients authenticate with `Authorization: Bearer <token>` or `x-api-key:
<token>`.

**Claude Code** — the gateway root, no `/v1` suffix:

```bash
export ANTHROPIC_BASE_URL="https://proxy.example.com"
export ANTHROPIC_AUTH_TOKEN="<your-token>"
claude
```

Or persist it in `~/.claude/settings.json`:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://proxy.example.com",
    "ANTHROPIC_AUTH_TOKEN": "<your-token>"
  }
}
```

**Codex CLI** — the Codex endpoint, `/v1` suffix, `wire_api = "responses"`:

```toml
# ~/.codex/config.toml
model_provider = "cpaclaude"

[model_providers.cpaclaude]
name = "CPA-Claude"
base_url = "https://proxy.example.com/v1"
wire_api = "responses"
requires_openai_auth = true
```

```json
// ~/.codex/auth.json   (chmod 600)
{ "OPENAI_API_KEY": "<your-token>" }
```

The panel's onboarding page generates these snippets — plus one-click
`ccswitch://` and `cherrystudio://` deep links — for a given token.

## Smoke test

```bash
curl -s http://127.0.0.1:8317/healthz
# {"status":"ok","endpoint":"claude"}

curl -s http://127.0.0.1:8317/v1/messages \
  -H "Authorization: Bearer <your-token>" \
  -H "content-type: application/json" \
  -H "anthropic-version: 2023-06-01" \
  -d '{"model":"claude-haiku-4-5","max_tokens":16,
       "messages":[{"role":"user","content":"say hi"}]}'
```

Codex, once `endpoints.codex.disabled: false`:

```bash
curl -s http://127.0.0.1:8318/v1/models -H "Authorization: Bearer <your-token>"
```

Other useful routes: `GET /status.json` (client-authed JSON pool snapshot),
`GET /status/` (public dashboard, primary endpoint only),
`GET /healthz` on each endpoint.

Note that with `client_guard.enabled: true`, `curl` is on the built-in blocklist
for the **Claude** endpoint — turn it off (the default) or test from a real
client. The Codex endpoint is exempt.

## Routing quick sketch

1. Sticky reuse of the credential this `(provider, client_token)` already holds.
2. Otherwise fewest-active-sessions among healthy OAuth in the matching group
   with spare `max_concurrent`.
3. API-key fallback when every OAuth is saturated, quota-exceeded, or dead.
4. On 401/403/429 the credential is flagged and the request retries on a
   different one, up to 12 rounds.

Full semantics in [[Credential-Pool]] and [[Anthropic-Forward-Path]].
