<div align="center">

# trqsh-tunnel — trqsh

**Your localhost, live on the internet.** Fast, open-source developer tunneling — a QUIC-first ngrok / Cloudflare Tunnel alternative. Agent, edge, control plane, dashboard & desktop app.

[![CI](https://github.com/trqsh-tunnel/trqsh/actions/workflows/ci.yml/badge.svg)](https://github.com/trqsh-tunnel/trqsh/actions/workflows/ci.yml)
[![Go](https://img.shields.io/badge/Go-1.26%2B-00ADD8)](https://go.dev)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/trqsh-tunnel/trqsh/blob/main/LICENSE)
[![Topic](https://img.shields.io/badge/QUIC--first-tunneling-2dd4bf)](https://github.com/trqsh-tunnel/trqsh)

**Created and maintained by [Otabek Hamroqulov](https://github.com/Hamroqulovv)**

</div>

```text
# In your terminal: trqsh
# Inside its console:
/login
/http 3000
/ls
```

The console prints the actual assigned public URL. Keep your local HTTP app running on port 3000. `/quit` leaves its background daemon and tunnels running; `/down` stops them.

## Why trqsh

Sourced from [`trqsh-tunnel/trqsh`](https://github.com/trqsh-tunnel/trqsh#why-trqsh):

- **QUIC-first transport**, with TLS-over-TCP + yamux fallback where UDP is blocked.
- **HTTP, TCP and UDP workflows**, subject to plan entitlements and edge networking.
- **Interactive console and desktop UI**, with local tunnel management and HTTP replay.
- **Reserved subdomains and verified custom domains** for stable HTTP endpoints.
- **Loopback agent API** for scripts and integrations; a separate cloud Control API.
- **Apache-2.0 source** for the agent, edge, control plane and web interfaces.

## Repositories

| Repo | What it is |
|------|------------|
| [**`trqsh-tunnel/trqsh`](https://github.com/trqsh-tunnel/trqsh)** | Main monorepo — `cmd/{trqshd,trqsh,trqshapi}` (edge, agent/CLI, control plane), `internal/{server,agent,api,billing}`, `desktop/` (Tauri v2 app), `web/{dashboard,site}` (Next.js), `deploy/` (docker, helm, terraform, CI/CD), `docs/`, `plan/`. Go, Apache-2.0. |
| [**`trqsh-tunnel/trqshcli`](https://github.com/trqsh-tunnel/trqshcli)** | Release artifacts for the CLI — prebuilt binaries, checksums, and packages via GoReleaser. Install via `curl -fsSL https://trqsh.uz/install.sh \| sh`, `npm i -g @trqsh-uz/trqsh`, `pip install trqsh`, `brew`, `scoop`, `winget`, or `.deb`/`.rpm` from Releases. |
| [**`trqsh-tunnel/coinprice`](https://github.com/trqsh-tunnel/coinprice)** | Telegram bot for live crypto prices in USD/RUB/UZS with watchlist auto-alerts, premium subscriptions and admin panel. Python + aiogram 3. |
| [`.github`](https://github.com/trqsh-tunnel/.github) | This org profile + community health files. |

## Quickstart

```bash
# macOS / Linux
curl -fsSL https://trqsh.uz/install.sh | sh
# Windows / macOS / Linux with npm
npm install -g @trqsh-uz/trqsh

trqsh --version
trqsh                # open the interactive console
```

Inside the console:

```text
/login               # approve the device code in your browser
/http 3000           # public HTTPS URL for a local HTTP app
/pin traffic         # watch completed HTTP exchanges
/stop all            # stop this agent's tunnels
/down                # stop the daemon and exit
```

Full guides: [`trqsh/docs`](https://github.com/trqsh-tunnel/trqsh/tree/main/docs) index, website `/docs`, Control API Swagger at `/docs` on the API origin. Uninstall: `/uninstall` / `/uninstall yes` + remove via original package manager (`npm uninstall -g @trqsh-uz/trqsh`, `python -m pip uninstall trqsh`).

## Architecture

```text
 Developer machine            trqsh Cloud                        Public
 ┌──────────────┐   QUIC/TCP  ┌───────────────────────────┐    ┌─────────┐
 │ trqsh agent   │────mux──────▶│ edge (trqshd)             │◀───│ browser │
 │ localhost:3k │             │  ingress + vhost/SNI router│    │ *.trqsh.uz│
 │ inspector    │             │  registry (Redis)          │    └─────────┘
 └──────────────┘             │  ┌──────────────────────┐  │
                              │  │ control API (trqshapi)│──┼──▶ Postgres
                              │  │ auth · quotas · domains│  │   Redis
                              │  └──────────┬───────────┘  │
                              │     optional │ billing      │
                              └──────────────┴─────────────┘
```

- **agent** (`cmd/trqsh`) opens an authenticated, multiplexed session to its configured **edge**, registers tunnels, and forwards streams to local services.
- **edge** (`cmd/trqshd`) accepts public traffic, resolves subdomain/SNI → session via a Redis registry, and welds the two connections.
- **control plane** (`cmd/trqshapi`) owns identity, API keys, domains, quotas, and billing, and enforces entitlements at the edge on every bind.

## Built with

Go 1.26 · QUIC (`quic-go`) / HTTP/3 · yamux · Redis · PostgreSQL · Next.js dashboard + site · Tauri v2 desktop · Docker / Helm / Terraform (DigitalOcean DOKS) · GitHub Actions (CI, CodeQL, gosec, govulncheck, Trivy, cosign-signed releases).

Local stack: `docker compose -p trqsh-local -f deploy/docker-compose.dev.yml -f deploy/docker-compose.local.yml --profile web up -d --build --wait` → site `:3004`, dashboard `:3005`, API `:8081`, transport `:4443`. See [`docs/DEVELOPMENT.md`](https://github.com/trqsh-tunnel/trqsh/blob/main/docs/DEVELOPMENT.md) and [`deploy/README.md`](https://github.com/trqsh-tunnel/trqsh/blob/main/deploy).

## Security

Public HTTPS terminates at the edge; agent→edge transport is encrypted. argon2id-hashed API keys, HMAC-pinned JWTs, constant-time comparisons, bounded frames, per-IP rate limits, server timeouts, fail-closed production config (`TRQSH_ENV=production` refuses dev-default secrets). See [`SECURITY.md`](https://github.com/trqsh-tunnel/trqsh/blob/main/SECURITY.md) to report a vulnerability.

## Contributing & License

See [`CONTRIBUTING.md`](https://github.com/trqsh-tunnel/trqsh/blob/main/CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](https://github.com/trqsh-tunnel/trqsh/blob/main/CODE_OF_CONDUCT.md).

**Apache-2.0** — [`trqsh-tunnel/trqsh/LICENSE`](https://github.com/trqsh-tunnel/trqsh/blob/main/LICENSE). Whole stack open: agent/CLI, edge, control plane, billing. Self-host, fork, or build on it.

---

<sub>© 2026 trqsh-tunnel · Author [@Hamroqulovv](https://github.com/Hamroqulovv) (Otabek Hamroqulov) · [`trqsh`](https://github.com/trqsh-tunnel/trqsh) · [`trqshcli`](https://github.com/trqsh-tunnel/trqshcli) · [`trqsh.uz`](https://trqsh.uz)</sub>
