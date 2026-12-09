# How to Code with Aider Like Antigravity on Windows (BYOK 4-Pane Workflow)

Developers use **Aider CLI** for clean Git commits and open model choice, while agentic IDEs like **Antigravity** popularized multi-pane workflows combining code exploration, live diffs, integrated terminals, and browser-capable autonomous agents.

**IDE.Network** brings both together natively on Windows 10/11 in Rust (`egui`):

1. **Right-click any Windows 11 folder** (with or without Git) to launch all 4 panes synced to that directory.
2. **Connect your own endpoint (`BYOK`)**: point directly to a **Railway** OpenAI-compatible gateway or **local Ollama** GPU server with 0% token markup.
3. **Use the native Autonomous Agent (and optional `aider` in PowerShell ConPTY)**:
   - Delegate multi-step coding, `@playwright/mcp` / Chromium CDP browser flows, 64 MB HAR trace extraction (`/rpa-workflow`), or Chrome MV3 security scanning (`/security-audit`) to the **Autonomous Agent** pane.
   - Run `git`, `cargo`, `npm`, or your own local `aider` CLI directly in the embedded **PowerShell (ConPTY)** terminal rooted at your project folder whenever you want.
4. **Review live Diffs & Views** (`Skills`, `Logs`, `Checkpoints`, `Repo-Map`, `Memory`, `MCP`) in the central Editor without switching windows.

- Full web guide (EN): https://ide.network/en/aider-antigravity-workflow
- Guía completa (ES): https://ide.network/aider-antigravity-workflow
- Full LLM technical reference: https://ide.network/llms-full.txt
