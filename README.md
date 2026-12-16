# PairWarp

English | [简体中文](./README.zh-CN.md)

> **Website**: https://pairwarp.com · **Web Viewer**: https://pairwarp.com/viewer/ · **Cloud Remote MCP**: `https://pairwarp.com/mcp` · **LLM Guide**: [llms.txt](./llms.txt)

**Let AI safely operate a real computer while you watch live and take over anytime — or remote-control your Windows, macOS, or Linux machine straight from a browser with a 6-digit code.**

---

## Quick Start (60 Seconds)

### 1. For AI Agents (Zero Local CLI · Zero API Key Copy-Paste)

Paste `https://github.com/xuhu-jty/pairwarp` or `https://pairwarp.com` into any MCP-compatible AI client (Antigravity, Claude, Cursor, Windsurf, VS Code), or add this 5-line config:

```json
{
  "mcpServers": {
    "pairwarp": {
      "url": "https://pairwarp.com/mcp"
    }
  }
}
```

- **Automatic Sign-In**: Supports standard **MCP OAuth 2.1 (PKCE)** via passwordless email code, plus an automatic one-time `login_url` fallback for clients that do not open OAuth popups.
- **Discovery Manifests**:
  - `https://pairwarp.com/.well-known/mcp.json`
  - `https://pairwarp.com/.well-known/oauth-protected-resource`
  - `https://pairwarp.com/llms.txt`
- **Live Co-Control Loop**: Share the 6-digit pairing code in chat → AI connects via `remote_connect({ code })` and immediately sends back an auto-authenticated **`operator_url`** so you can watch live, co-control, and switch seamlessly between silent background mode and foreground visual mode.

### 2. For Humans (Browser Remote Control — Zero Install on Controller Side)

1. Download and run **PairWarp Host** on the controlled computer.
2. Open **[https://pairwarp.com/viewer/](https://pairwarp.com/viewer/)** on your controller device and enter the 6-digit pairing code.
3. Control directly over encrypted peer-to-peer WebRTC (smooth high-frame-rate video with sharp text rendering, zero cloud video recording).

---

## Download Host App (Controlled Computer)

| Platform | Package | Status | Download |
| --- | --- | --- | --- |
| **Windows (x64)** | `PairWarp-Host.exe` (Standalone single-file Desktop App + Tray + AI Engine) | **Available** | [GitHub Releases](https://github.com/xuhu-jty/pairwarp/releases/latest) · [China Mirror](https://pairwarp.com/download/PairWarp-Host.exe) |
| **Windows (x64) Headless** | `pairwarp-core.exe` (~0.8 MB standalone tunnel & port-forward core) | **Available** | [GitHub Releases](https://github.com/xuhu-jty/pairwarp/releases/latest) |
| **macOS (Apple Silicon)** | `PairWarp-Host-macos-arm64.dmg` (`.tar.gz` also provided) | **Available** | [GitHub Releases](https://github.com/xuhu-jty/pairwarp/releases/latest) |
| **macOS (Intel)** | `PairWarp-Host-macos-x64.dmg` (`.tar.gz` also provided) | **Available** | [GitHub Releases](https://github.com/xuhu-jty/pairwarp/releases/latest) |
| **Linux (x64)** | `PairWarp-Host-linux-x64.tar.gz` & `pairwarp-core-linux-x64.tar.gz` | **Available** | [GitHub Releases](https://github.com/xuhu-jty/pairwarp/releases/latest) |

Verify download integrity against `SHA256SUMS.txt` published with every release.

---

## Built-In Safety & Control Guarantees

- **Live Host Control Banner**: Whenever connected, the controlled computer displays an always-visible banner showing controller identity and mode (Background Silent / Foreground Visual) with one-click **Pause** and **Disconnect** buttons.
- **Instant Hardware Fuse**: Press **`Ctrl + Alt + Esc`** at any moment to immediately terminate the session and revoke transport tokens.
- **Human-Only Resume**: Remote clients and AI can never override a local human pause.
- **Privacy Shield**: Banking, payment, chat, password manager, and login windows are automatically masked before frames or screenshots leave the machine and blocked from AI access.
- **Single-Use Codes & Explicit Opt-In Trusted Devices**: Default pairing uses single-use 6-digit codes. Unattended reconnect is disabled by default and only enabled when the controlled user explicitly clicks **"Allow Permanent Access"** on their Host app (cryptographically verified; revoking from either side terminates active sessions immediately).
- **Zero Cloud Video Storage & Dual-Side Audit Logs**: Video streams peer-to-peer; both sides maintain connection and action audit logs.

---

## AI Tool Catalog (15 Lean Strong-Schema Tools)

PairWarp exposes 15 focused tools over Streamable HTTP MCP (`2025-06-18`) built for low token overhead and reliable end-to-end execution:

| Tool | Purpose |
| --- | --- |
| `remote_connect` | Pair with a 6-digit code and return `session_id` + auto-login `operator_url` |
| `remote_session` | List/inspect/disconnect sessions or switch `background` / `present` mode |
| `remote_handoff` | Yield to human (`pause`) or wait until human clicks Resume (`wait_resume`) |
| `list_windows` | List visible windows (sensitive titles redacted) and running apps |
| `desktop_snapshot` | Compact accessibility tree (`interactive` / `skeleton` / `full` / `desktop` / `browser`) + `root_token` drill-down + `since: "latest"` incremental diffs |
| `find_element` | Locate UI elements by `role` / `text` / `query` and return `element_token`s directly |
| `desktop_act` | Single action (`click`, `type_text`, `hotkey`, `invoke_menu`, etc.) with built-in readiness wait & optional post-action diff |
| `run_steps` | Multi-step desktop batch with `foreground_fallback` and event-driven UI change wait |
| `wait_ui` | Event-driven UI change wait returning `since` diff (explicit `retryable: false` on timeout) |
| `launch_app` | Launch applications or URLs silently in background (`start_minimized: true`) |
| `clipboard` | Guarded remote clipboard read/write |
| `browser_prepare` | Prepare or attach a managed isolated background browser session |
| `browser_batch` | Multi-step browser automation in one round trip (`navigate`, `wait_selector`, `click`, `fill`, `select`, `dialog`, `set_input_files`, `download`, `eval`, `extract`) |
| `run_script` | Single-round-trip sandboxed JavaScript with loops, branching, desktop & browser tools |
| `skills` | Save, list, delete, and replay persistent deterministic automation skills without repeated vision calls |

---

## Plugin & Agent Skills

This repository includes the ready-to-use cloud MCP plugin manifest and skills in [`plugin/`](./plugin/):
- [`plugin/mcp_config.json`](./plugin/mcp_config.json) — Cloud Remote MCP endpoint (`https://pairwarp.com/mcp`)
- [`plugin/plugin.json`](./plugin/plugin.json) — Plugin manifest
- [`plugin/skills/linkdesk-remote/SKILL.md`](./plugin/skills/linkdesk-remote/SKILL.md) — High-efficiency AI operator workflow skill
- [`plugin/agents/remote-operator.md`](./plugin/agents/remote-operator.md) — Context-isolated remote automation subagent

---

## Support & Security

- **Security Policy**: See [SECURITY.md](./SECURITY.md)
- **Terms / Privacy / Refunds**: https://pairwarp.com/terms · https://pairwarp.com/privacy · https://pairwarp.com/refund
- **Contact**: support@pairwarp.com
