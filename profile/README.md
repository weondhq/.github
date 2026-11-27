<div align="center">
  <a href="https://weond.com">
    <img src="https://weond.com/favicon.svg" width="56" height="56" alt="Weond" />
  </a>

  <h1>Weond</h1>
  <p><strong>Ship apps &amp; infrastructure, not the ops.</strong></p>

  <p>
    <a href="https://weond.com">Website</a> ·
    <a href="https://docs.weond.com">Documentation</a> ·
    <a href="https://weond.com/changelog">Changelog</a> ·
    <a href="https://weond.com/blog">Engineering Blog</a> ·
    <a href="https://discord.gg/ap35reDauc">Discord</a> ·
    <a href="https://x.com/weondhq">X (@weondhq)</a>
  </p>

  <p>
    <a href="https://status.weond.com">
      <img src="https://api.weond.com/api/status/badge.svg" alt="Weond System Status" />
    </a>
  </p>
</div>

---

**Weond** is a Git-to-edge cloud platform for deploying web apps, SSR frameworks, serverless edge functions, background workers, and isolated full-stack Linux **Edge Containers** directly from GitHub or GitLab — with flat workspace pricing (zero per-seat tax) and hard monthly spend caps.

- **Three Execution Targets** — Edge Pages, Edge Functions (JS/TS & WASM), and isolated Linux Edge Containers (Go, Rust, Node/Bun, Python, PHP/Laravel, Rails, Java, .NET, or any `Dockerfile`) with scale-to-zero and `*.internal` private networking.
- **Git-Native Workflow** — Push-to-deploy, isolated `<slug>--<branch>.weond.app` preview environments, automatic TLS 1.3 custom domains, and instant zero-downtime rollbacks.
- **Built-in Primitives** — Scheduled UTC cron jobs, portless background workers, AES-256-GCM sealed secrets, 1-click workspace plugins (Supabase, Upstash, Resend, Sentry), and live SSE / OTLP log drains.

### Ecosystem &amp; Tooling

| Project | Description |
| :--- | :--- |
| **[weondhq/cli](https://github.com/weondhq/cli)** | `weoc` — Official Rust CLI for deployments, rollbacks, live logs, domains, secrets, crons &amp; workers |
| **[weondhq/templates](https://github.com/weondhq/templates)** | Production-ready starter templates for one-click GitHub repository creation and deployment |
| **[@weond/mcp-server](https://docs.weond.com/mcp)** | Official MCP server (`npx -y @weond/mcp-server`) for Cursor, Claude Code, Antigravity, Windsurf &amp; VS Code |

### Quick CLI Install

```bash
# macOS & Linux
curl -fsSL https://weond.com/cli | sh

# Windows (PowerShell)
irm https://weond.com/cli.ps1 | iex
```

### Deploy to Weond Button

Add one-click deployments to any public GitHub repository README:

[![Deploy to Weond](https://weond.com/button.svg)](https://weond.com/new)

```markdown
[![Deploy to Weond](https://weond.com/button.svg)](https://weond.com/new?repo=https://github.com/OWNER/REPO)
```

---

<div align="center">
  <sub>
    <a href="https://status.weond.com">System Status</a> ·
    <a href="https://weond.com/llms.txt">llms.txt</a> ·
    <a href="mailto:hello@weond.com">hello@weond.com</a>
  </sub>
</div>
