# CPA-Claude

A native **Claude (Anthropic) + OpenAI Codex** API proxy written in Go. It fans
client requests across a fleet of upstream credentials — OAuth subscriptions and
API keys — over **two independent HTTP endpoints**, one per provider, sharing a
single pool, ledger, and control plane.

```
       Claude Code / Codex CLI / raw API callers
                        │
             ┌──────────┴──────────┐
             │  client token auth  │   RPM + concurrency + budget gates
             └──────────┬──────────┘
        ┌───────────────┴───────────────┐
   :8317 Claude engine            :8318 Codex engine
   /v1/messages                   /v1/chat/completions, /v1/responses
        └───────────────┬───────────────┘
             shared credential pool · usage ledger · pricing
             client tokens · request log · admin panel
                        │
        ┌───────────────┴───────────────┐
   api.anthropic.com              api.openai.com
   (OAuth + API key)              chatgpt.com/backend-api (OAuth)
```

## Start here

| If you want to… | Read |
| --- | --- |
| Get it built and serving traffic | [[Quick-Start]] |
| Know what every config key does | [[Configuration]] |
| Understand the system as a whole | [[Architecture Overview\|Architecture-Overview]] |
| Know how a credential gets picked, and why one goes dark | [[Credential Pool\|Credential-Pool]] |
| Follow a `/v1/messages` request end to end | [[Anthropic Forward Path\|Anthropic-Forward-Path]] |
| Follow an OpenAI-format or WebSocket request | [[Codex Path\|Codex-Path]] |
| Operate the panel, or understand the request-log index | [[Admin Panel\|Admin-Panel]] |
| Set quotas, prices, and per-token limits | [[Billing & Usage\|Billing-and-Usage]] |
| Deploy, back up, monitor, or debug a live host | [[Operations]] |
| Contribute code without breaking an invariant | [[Development]] |

## What it does

- **Two endpoints, one fleet.** Each can be enabled independently. The admin
  panel and the public `/status` mount on whichever endpoint is primary.
- **Native passthrough on the Anthropic path** — no protocol translation, SSE
  streaming preserved end to end.
- **Slot-based concurrency per credential.** Each OAuth credential carries a
  concurrency cap; an active client session occupies one slot and releases it
  when idle. See [[Credential Pool|Credential-Pool]].
- **Sticky per-session routing** keyed on `provider | client token`, so
  saturating one provider can never block a client's traffic to the other.
- **Automatic API-key fallback** when every OAuth credential is saturated,
  quota-exceeded, or unhealthy.
- **Per-credential upstream proxy** (`http`, `https`, `socks5`, `socks5h`),
  so different accounts can egress from different addresses.
- **uTLS Chrome transport** for TLS-fingerprint parity.
- **Client-fidelity emulation** — header and body normalization plus auxiliary
  background traffic, so a proxied subscription account presents the same shape
  as a first-party client. See [[Anthropic Forward Path|Anthropic-Forward-Path]].
- **Persistent usage ledger and pricing** — four token counters per request
  (input, output, cache read, cache create) costed per model, surviving
  restarts. See [[Billing & Usage|Billing-and-Usage]].
- **Per-request log with a SQLite index**, so admin aggregates are queries
  rather than full scans. See [[Admin Panel|Admin-Panel]].
- **Embedded React admin panel** for credential, token, and quota management.

## Project layout at a glance

The reusable proxy core — credential pool and health, usage ledger, pricing,
client tokens, request log, rate limiting, client-fidelity layers, and the OAuth
flows — lives in the external module **`github.com/wjsoj/cc-core`**. This
repository wires that core into two provider-specific endpoints and adds the
admin surface. Knowing which side of that boundary a change belongs on is the
first thing to learn: see [[Architecture Overview|Architecture-Overview]] and
[[Development]].

## Credit

CPA-Claude is a derivative of
[**CLIProxyAPI**](https://github.com/router-for-me/CLIProxyAPI) (MIT), which
supports many more providers and ships its own management UI, TUI, and
translator layer. The Anthropic OAuth refresh flow, the Codex OAuth flow and JWT
parsing, and the uTLS Chrome transport were borrowed from it. CPA-Claude keeps
the Claude + Codex passthroughs and adds slot-based concurrency, per-credential
proxies, persistent usage tracking, and per-provider endpoint routing.

Licensed MIT — see
[LICENSE](https://github.com/wjsoj/CPA-Claude/blob/main/LICENSE) for the full
text and the attribution note.
