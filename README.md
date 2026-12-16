<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hongkongkiwi-cloudflare/.github/main/assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/hongkongkiwi-cloudflare/.github/main/assets/hero-light.svg">
    <img src="https://raw.githubusercontent.com/hongkongkiwi-cloudflare/.github/main/assets/hero-light.svg" alt="Cloudflare Native — the open-source stack for your own edge" width="100%">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/stack-Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Built on Cloudflare">
  <img src="https://img.shields.io/badge/apps-open%20source-2ea44f?style=flat-square" alt="Open source">
  <img src="https://img.shields.io/badge/data-yours-111827?style=flat-square" alt="Your data stays yours">
  <img src="https://img.shields.io/badge/PRs-welcome-F38020?style=flat-square" alt="Pull requests welcome">
</p>

<p align="center">
  <sub>Mail · Calendars · Meetings · Projects · Invoices · Vaults · Secrets · Errors · Releases · Reviews</sub>
</p>

<p align="center">
  <a href="#the-catalogue"><b>Catalogue</b></a> &nbsp;·&nbsp;
  <a href="#the-platform"><b>Platform</b></a> &nbsp;·&nbsp;
  <a href="#deploy"><b>Deploy</b></a> &nbsp;·&nbsp;
  <a href="#principles"><b>Principles</b></a> &nbsp;·&nbsp;
  <a href="#contributing"><b>Contributing</b></a>
</p>

## Own the software. Rent the edge.

Cloudflare has become a complete platform: compute, SQL, object storage, queues, email, AI and zero-trust access in a single account. What was missing was a set of finished applications that use all of it.

That is what this org is building.

Every public project here is open source, runs on infrastructure you control, and leaves the data where it belongs. No control plane in the middle, no per-seat meter, no server to babysit. Fork one, put it on your domain, hand it to your team.

## The catalogue

The stack is growing. Tiny Company, Meet Bot, PR Reviewer and Pulumi Flare are in development; the rest are ready to run today.

| Project | What it gives you | Under the hood |
| :-- | :-- | :-- |
| **[Mailflare](https://github.com/hongkongkiwi-cloudflare/cf-mailflare)**<br/><sub>Email & workspace</sub> | Your own Google Workspace: custom-domain mail, calendar, Drive, booking and AI agents. 34 languages, D1 and R2 by default. | `Workers` `D1` `R2` `Email Routing` `Email Sending` |
| **[It's a Plan](https://github.com/hongkongkiwi-cloudflare/cf-itsaplan)**<br/><sub>Planning</sub> | A Linear alternative where AI agents sit on the same board as your team. Projects, cycles, timelines, docs, dashboards and imports from Linear, Trello and Plane. | `TypeScript` `Docker` |
| **Tiny Company**<br/><sub>Back office · in development</sub> | Quotations, invoices, expenses, client documents and Hong Kong company secretary records for one small company per installation. | `Workers` `D1` `R2` |
| **[NodeWarden](https://github.com/hongkongkiwi-cloudflare/cf-nodewarden)**<br/><sub>Passwords</sub> | A Bitwarden-compatible vault server with TOTP, passkeys, attachments, live device sync and scheduled backups. Your existing clients keep working. | `Workers` `D1` `R2` `KV` `Durable Objects` |
| **[OpenWarp](https://github.com/hongkongkiwi-cloudflare/cf-openwarp)**<br/><sub>Secrets</sub> | A Phase-compatible secrets manager: workspaces, environments, CLI injection, provider sync, change requests and client-held encryption. | `Rust` `Workers` `Durable Objects` |
| **[OSV MCP](https://github.com/hongkongkiwi-cloudflare/cf-osv-mcp)**<br/><sub>Vulnerabilities</sub> | An authenticated MCP server for OSV lookups — one package, a batch, or a full advisory — ready for Claude, Cursor or your own agent. | `Workers` `MCP` `TypeScript` |
| **[IP Security Analyzer](https://github.com/hongkongkiwi-cloudflare/cf-ip-security-analyzer)**<br/><sub>Network forensics</sub> | VPN, proxy and hosting detection with reputation, geo, header checks and a WebRTC leak test. One file, one Worker. | `Worker` `IPinfo` `AbuseIPDB` |
| **[SlapDrop](https://github.com/hongkongkiwi-cloudflare/cf-slapdrop)**<br/><sub>Releases</sub> | Android APK distribution without Google Play: direct-to-R2 uploads, QR install pages, version history and passcodes. English, 繁中 and 简中. | `Workers` `R2` `D1` |
| **[Rustrak](https://github.com/hongkongkiwi-cloudflare/cf-rustrak)**<br/><sub>Observability</sub> | Sentry-compatible error tracking, logs, transactions, release health and AI-agent traces in one small Rust process. Change one URL; keep your SDK. | `Rust` `Sentry protocol` `SQLite` `Docker` |
| **[Meet Bot](https://github.com/hongkongkiwi-cloudflare/cf-meet-bot)**<br/><sub>Meetings · in development</sub> | A Google Meet assistant with operator-assisted capture, delayed transcription, summaries, Linear approvals and Google Docs or Slack export. | `Rust` `Containers` `Workers` `D1` `R2` |
| **[Pulumi Flare](https://github.com/hongkongkiwi-cloudflare/cf-pulumi-flare)**<br/><sub>Infrastructure state · in development</sub> | A Pulumi-compatible state and update backend. The stock `pulumi` CLI works against your own Worker, with stack history in D1 and checkpoints in R2. | `Workers` `D1` `R2` |
| **[PR Reviewer](https://github.com/hongkongkiwi-cloudflare/cf-pr-reviewer)**<br/><sub>Code review · in development</sub> | A GitHub App, CLI and dashboard that review pull requests with deterministic checks plus AI, learn from human feedback and prepare verified follow-up PRs. | `Workers` `KV` `Vectorize` `Workers AI` `Access` |

Each ready project carries a copy-paste deploy section in its README.

## The platform

This is what a full application stack looks like without a single virtual machine.

| Layer | What Cloudflare provides | Where you see it |
| :-- | :-- | :-- |
| **Compute** | Workers for request-time code, Containers for long-running services | Every app; Rustrak, It's a Plan and Meet Bot ship as containers |
| **Data** | D1 for SQLite at the edge, Durable Objects for per-tenant SQLite and coordination | Mailflare, NodeWarden, SlapDrop, OpenWarp, Meet Bot, Tiny Company, PR Reviewer, Pulumi Flare |
| **Storage** | R2 for files, with no egress fees | Mailflare, NodeWarden, SlapDrop, Meet Bot, Tiny Company, Pulumi Flare |
| **Cache & memory** | KV for hot state, Vectorize for embeddings, Workers AI for inference | NodeWarden, PR Reviewer |
| **Messaging** | Email Routing and Email Sending for real domain mail | Mailflare |
| **Access** | Cloudflare Access in front of internal tools | PR Reviewer |
| **Delivery** | Wrangler configuration, migrations and bindings committed with the code | Every repository |

> [!NOTE]
> Cloudflare's free allowances cover personal use for most of this stack. The usual first paid upgrades are heavy outbound email and large media storage.

## Deploy

Workers-native projects are normal Wrangler projects: the configuration, migrations and bindings live in the repo, and the secrets live in your account.

```sh
# 1. Pick a project
gh repo clone hongkongkiwi-cloudflare/cf-slapdrop
cd cf-slapdrop

# 2. Install and create the resources named in wrangler.jsonc
pnpm install
npx wrangler login
npx wrangler d1 create slapdrop-db
npx wrangler r2 bucket create slapdrop-apks

# 3. Ship it
npx wrangler deploy
```

The exact commands differ per app, and each README has a copy-paste deploy section. Attach a custom domain from the Cloudflare dashboard when it is live.

Container-first apps follow the same idea:

```sh
docker compose up -d
```

Rustrak's compose file is the entire install. It's a Plan documents Docker, Railway and Coolify in its repository.

## Principles

**Workers first.** Compute and data belong at the edge. If a workload needs a container, it gets one, not a VM farm.

**Your account, your data.** There is no shared control plane. Deploy into your own Cloudflare account and the data stays under your control.

**Finished, not a demo.** These are products with auth, migrations, backups, translations and deploy docs, not weekend samples.

**Boring deployments.** Configuration in git, secrets in the platform, one command to ship. If a deploy needs a ritual, it is not ready.

**Upstream-friendly.** Most projects are Cloudflare-focused forks. We track upstream, keep changes legible and send fixes back where they belong.

## Standing on shoulders

Mailflare, NodeWarden, It's a Plan, Rustrak and IP Security Analyzer are maintained here as forks of their upstream projects. OSV MCP is a TypeScript port of [StacklokLabs/osv-mcp](https://github.com/StacklokLabs/osv-mcp), and OpenWarp is an independent implementation inspired by Phase's public documentation.

Each repository keeps its own license and credits its upstream. Check the license before you fork or redistribute.

## Contributing

Found a broken deploy, a stale binding or a feature that belongs on the edge? Open an issue in the affected repository. Pull requests are welcome, especially Cloudflare targets, Wrangler fixes and documentation.

If you maintain a Cloudflare-native project that would fit the stack, open an issue here and tell us about it. For security problems, use the repository's private vulnerability reporting instead of a public issue.

If something here replaces a bill for you, star the repo. That is how the next person finds it.

---

<p align="center">
  <sub><b>Hongkong Kiwi Cloudflare Apps</b> · Made in Hong Kong. Served from everywhere.</sub><br/>
  <sub>Open source. Your account. Your data.</sub>
</p>
