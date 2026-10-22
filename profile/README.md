<div align="center">

<a href="https://trqsh.uz">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/trqsh-tunnel/.github/b9c93532be83971c8f314b443631e2c0f867e954/profile/assets/hero-mobile.svg" />
    <img src="https://raw.githubusercontent.com/trqsh-tunnel/.github/b9c93532be83971c8f314b443631e2c0f867e954/profile/assets/hero.svg" width="1280" alt="trqsh — Your localhost, live on the internet. Open-source developer tunneling with QUIC-first transport." />
  </picture>
</a>

<br />

[Website](https://trqsh.uz) &nbsp; / &nbsp; [Documentation](https://github.com/trqsh-tunnel/trqsh/blob/main/docs/README.md) &nbsp; / &nbsp; [Download CLI](https://github.com/trqsh-tunnel/trqshcli/releases) &nbsp; / &nbsp; [Contribute](https://github.com/trqsh-tunnel/trqsh/blob/main/CONTRIBUTING.md)

[![CI](https://github.com/trqsh-tunnel/trqsh/actions/workflows/ci.yml/badge.svg?style=flat-square)](https://github.com/trqsh-tunnel/trqsh/actions/workflows/ci.yml)
[![Go](https://img.shields.io/badge/built_with-Go-00ADD8?style=flat-square&logo=go&logoColor=white)](https://github.com/trqsh-tunnel/trqsh)
[![QUIC first](https://img.shields.io/badge/transport-QUIC_first-2dd4bf?style=flat-square)](https://github.com/trqsh-tunnel/trqsh#why-trqsh)
[![License](https://img.shields.io/badge/license-Apache--2.0-2dd4bf?style=flat-square)](https://github.com/trqsh-tunnel/trqsh/blob/main/LICENSE)

### Local development. Public possibilities.

We build **trqsh**, an open-source alternative to ngrok and Cloudflare Tunnel.\
Bring local HTTP, TCP, and UDP services online with an interactive console or desktop app.

</div>

<br />

<table>
  <tr>
    <td width="22%" valign="top"><b>01 &nbsp; Connect</b></td>
    <td>QUIC-first transport with a TLS-over-TCP fallback when UDP is blocked. Use reserved subdomains or verified custom domains for stable HTTP endpoints.</td>
  </tr>
  <tr>
    <td valign="top"><b>02 &nbsp; Inspect</b></td>
    <td>Manage tunnels from the console or desktop app. Inspect and replay HTTP traffic locally, or automate workflows with the loopback agent API.</td>
  </tr>
  <tr>
    <td valign="top"><b>03 &nbsp; Make it yours</b></td>
    <td>Explore the source, run your own stack, or contribute. The agent, edge, control plane, and web interfaces are open source.</td>
  </tr>
</table>

<sub>HTTP, TCP, and UDP availability depends on plan entitlements and edge networking. See the <a href="https://github.com/trqsh-tunnel/trqsh/blob/main/docs/README.md">guides and limitations</a>.</sub>

## From localhost to live

Keep your local app running on port **3000**, then install and open trqsh:

```sh
npm install -g @trqsh-uz/trqsh
trqsh
```

Inside the interactive console, log in and open your tunnel:

```text
/login
/http 3000
/ls
```

Approve the device code in your browser when prompted, then **use the public HTTPS URL printed by the console**. Run `/pin traffic` to watch completed HTTP exchanges, and `/down` to stop the daemon and its tunnels.

<details>
<summary><b>More installation options and console commands</b></summary>

On macOS or Linux, you can also use the install script:

```sh
curl -fsSL https://trqsh.uz/install.sh | sh
trqsh --version
trqsh
```

Prebuilt binaries, checksums, and available packages live in [CLI releases](https://github.com/trqsh-tunnel/trqshcli/releases).

| Command | What it does |
| :--- | :--- |
| `/pin traffic` | Watch completed HTTP exchanges. |
| `/stop all` | Stop this agent's tunnels. |
| `/quit` | Leave the console while the daemon and tunnels keep running. |
| `/down` | Stop the daemon and exit. |
| `/uninstall` | Explain local-data removal. Use the original package manager to remove the program. |

See the [documentation index](https://github.com/trqsh-tunnel/trqsh/blob/main/docs/README.md) for configuration, automation, and troubleshooting.

</details>

## Explore our projects

| Project | What you'll find |
| :--- | :--- |
| [**trqsh**](https://github.com/trqsh-tunnel/trqsh) | Our Go tunneling platform: agent, edge, control API, Next.js dashboard, Tauri desktop app, and deployment tools. |
| [**trqshcli**](https://github.com/trqsh-tunnel/trqshcli) | CLI releases, prebuilt binaries, checksums, and packages. |
| [**coinprice**](https://github.com/trqsh-tunnel/coinprice) | A Python Telegram bot for crypto prices in USD, RUB, and UZS, with watchlists and alerts. |
| [**.github**](https://github.com/trqsh-tunnel/.github) | This organization's profile and brand assets. |

## Under the hood

**Go** at the core. **QUIC / HTTP/3** for transport. **Redis + PostgreSQL** for coordination and storage. **Next.js + Tauri** for web and desktop.

<details>
<summary><b>Architecture and self-hosting</b></summary>

```text
Local service  <-->  trqsh agent  <== QUIC / TCP ==>  trqsh edge  <-->  Public client
                                                       |
                                                  Control API
                                                       |
                                               PostgreSQL + Redis
```

- **Agent** (`cmd/trqsh`): authenticates with an edge, registers tunnels, and forwards streams to local services.
- **Edge** (`cmd/trqshd`): accepts public traffic, resolves subdomains and SNI through a Redis registry, and connects clients to agents.
- **Control plane** (`cmd/trqshapi`): manages identity, API keys, domains, quotas, and billing; enforces entitlements at tunnel bind time.

The repository includes Docker, Helm, and Terraform deployment tooling. Start with the [self-hosting guide](https://github.com/trqsh-tunnel/trqsh/blob/main/docs/content/self-hosting.md), [development setup](https://github.com/trqsh-tunnel/trqsh/blob/main/docs/DEVELOPMENT.md), or [deployment guide](https://github.com/trqsh-tunnel/trqsh/blob/main/deploy/README.md).

</details>

<details>
<summary><b>Security model</b></summary>

Public HTTPS terminates at the edge; the agent-to-edge connection is encrypted. The documented HTTP upstream uses local plain HTTP. The platform includes hashed API keys, bounded protocol frames, rate limiting, timeouts, and production configuration checks. CI runs gosec, govulncheck, CodeQL, and Trivy.

Read the [security policy](https://github.com/trqsh-tunnel/trqsh/blob/main/SECURITY.md) for the full security model, deployment hardening, and vulnerability reporting.

</details>

## Build with us

Found a bug, have an idea, or want to improve the docs? [Open an issue](https://github.com/trqsh-tunnel/trqsh/issues) or read the [contribution guide](https://github.com/trqsh-tunnel/trqsh/blob/main/CONTRIBUTING.md). Our [code of conduct](https://github.com/trqsh-tunnel/trqsh/blob/main/CODE_OF_CONDUCT.md) helps keep collaboration welcoming.

The trqsh platform is currently licensed under [Apache-2.0](https://github.com/trqsh-tunnel/trqsh/blob/main/LICENSE). See its [licensing notes](https://github.com/trqsh-tunnel/trqsh/blob/main/docs/open-source/LICENSING.md) for planned changes.

---

<div align="center">

**A local idea. A public URL.**

<sub>Created and maintained by <a href="https://github.com/Hamroqulovv">Otabek Hamroqulov</a> · <a href="https://trqsh.uz">trqsh.uz</a> · <a href="https://github.com/trqsh-tunnel/trqsh">Explore the source ↗</a></sub>

</div>
