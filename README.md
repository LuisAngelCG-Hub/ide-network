<p align="center">
  <img src="assets/logo.png" alt="IDE.Network Logo" width="72" height="72" />
</p>

<h1 align="center">IDE.Network — Native Windows Agentic IDE (Rust + BYOK)</h1>

<p align="center">
  Native <strong>Rust + <code>egui</code></strong> desktop IDE for Windows 10/11 built for developers who want an <strong>Antigravity-style multi-pane autonomous agent</strong> with <strong>100% BYOK</strong> freedom (and an embedded PowerShell ConPTY pane where you can also run <code>aider</code> or any CLI) — with <strong>0% token markup</strong>.
</p>

<p align="center">
  <a href="https://ide.network/">Website</a> ·
  <a href="https://ide.network/en/aider-antigravity-workflow">English Guide (Aider + Antigravity Workflow)</a> ·
  <a href="https://ide.network/aider-antigravity-workflow">Guía en Español</a> ·
  <a href="https://releases.ide.network/IDE.Network-v1.6.1.exe">Download v1.6.1 (Windows x64)</a>
</p>

<p align="center">
  <a href="https://ide.network/" title="Watch full 1080p interactive demo on ide.network">
    <img src="assets/ide-network-demo.gif" alt="IDE.Network live Windows 11 demo showing right-click launch, syntax-highlighted Editor, Diffs, Ollama + Cloud BYOK multi-model picker, /security Skill, and readable .md artifact viewer" width="840" />
  </a>
  <br />
  <sub>
    <strong>Live Demo Highlight</strong> · Windows Shell Launch · Editor &amp; Diffs · Multi-Model BYOK (Cloud + Ollama) · <code>/security</code> Skill · Readable <code>.md</code> Viewer —
    <a href="https://ide.network/">Watch full 1080p video on ide.network ↗</a>
  </sub>
</p>

---

## Why move from terminal-only Aider to a native Agentic IDE?

Plain **Aider CLI** is fast and Git-disciplined, but terminal-only workflows lack a visual Explorer, live Diffs, checkpoints, and browser automation. Closed cloud agentic IDEs add those panes, but lock you into proprietary quotas and model filters.

**IDE.Network** gives you **4 synchronized panes** in one lightweight Windows binary:

1. **File Explorer & Git Repo Changes** — Launches via the native Windows 11 right-click context menu on any folder (with or without Git initialized).
2. **Live Editor, Diffs & `Views` Menu** — Immediate visual inspection plus compact views for `Skills`, `Logs`, `Checkpoints`, `Repo-Map`, `Memory`, and `MCP Telemetry`.
3. **Synced PowerShell (ConPTY) Terminal** — Rooted directly at your active project folder so `git`, `cargo`, `npm`, or your local `aider` CLI work immediately without switching windows.
4. **Native Autonomous Rust Agent** — Official `@playwright/mcp`, native Chromium CDP, Windows UIAutomation, plus external file attachment by pasting full Windows paths.

---

## Architecture Comparison

| Capability | Plain Aider CLI | Closed Cloud Agentic IDE | IDE.Network (v1.6.1) |
| --- | --- | --- | --- |
| **Runtime & UI** | Terminal-only text loop | Heavy Electron shell with cloud lock-in | Native Windows **Rust + `egui`** (4 synced panes) |
| **Model & API Pricing** | BYOK API or local Ollama | Vendor-gated tiers & token markups | **100% BYOK (0% fee)**: Railway, OpenAI-compatible, Abliterated, Ollama |
| **Autonomous Tooling** | Git edits + shell runs | Proprietary built-in agent only | Native **Rust Agent** with bounded synthesis + **PowerShell ConPTY** (run `aider` or any CLI) |
| **Browser & Desktop RPA** | Manual external scripts | Vendor-controlled headless preview | **`@playwright/mcp`** + native **Chromium CDP** + **UIAutomation** |
| **Token Efficiency & Security** | Full-file / repo-map prompts | Large hidden system prompts | **-60% initial prompt tokens** + HAR/RPA (64 MB) & MV3 security scanner |

---

## Deterministic Rust Engines (v1.6.1)

- `inspect_api_trace` / `rpa_extract_contract`: Parses HAR/DevScope traces up to **64 MB** (`POST` vs `PUT`, `application/x-www-form-urlencoded`, OTP/dynamic correlation).
- `security_static_scan`: Chrome MV3 manifest auditing, DOM XSS/RCE sinks, CORS policies, and masked secret detection.
- `http_probe`: Live latency, CORS `OPTIONS` preflight, OWASP headers, and `Set-Cookie` inspection.
- `inspect_hashes_and_archives`: SHA-256 verification and `.zip` / `.crx` inspection without extraction.
- **-60% initial prompt overhead** via intent-based tool routing and selective built-in Skills (`/rpa-workflow`, `/security-audit`).

---

## Model Freedom (100% BYOK)

Connect directly from your PC to:
- **Local Ollama** (free GPU inference)
- **Railway / OpenAI-compatible gateways** (frontier commercial models as well as **Abliterated / Uncensored / Unrestricted** variants)

All API keys stay local on your machine; no prompts or source code pass through IDE.Network servers.

---

## Download & Pricing

- **Windows x64 Installer (v1.6.1):** https://releases.ide.network/IDE.Network-v1.6.1.exe (`sha256: 8376b8fb38f8c8c1203969329c1c49a14a7d94caa4076f90d58138658f47f0a0`)
- **Monthly Crypto (Binance Pay USDT, 0% fee):** `$5 USDT/month` (up to 2 Windows PCs)
- **Pro Card:** `$15 / 3 months` or `$49 / year`
- **Fixed Build v1.x Perpetual:** `$29 one-time` (1 Windows PC)

See the full walkthrough: **[How to Code with Aider Like Antigravity on Windows](https://ide.network/en/aider-antigravity-workflow)**.
