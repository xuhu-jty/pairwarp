# PairWarp

> **Website**: https://pairwarp.com · **Web Viewer**: https://pairwarp.com/viewer/ · **Cloud Remote MCP**: `https://pairwarp.com/mcp` · **LLM Guide**: [llms.txt](./llms.txt)

**Let AI safely operate a real computer while you watch live and take over anytime — or remote-control any Windows PC from your browser with a 6-digit code.**

让 AI 安全操作真实电脑（你实时看着、随时暂停或接管），或在浏览器里用 6 位一次性连接码 10 秒高清远程控制任意 Windows 电脑。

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

- **Automatic Sign-In**: Supports standard **MCP OAuth 2.1 (PKCE)** via passwordless email code, plus an automatic one-time `login_url` fallback for harnesses that do not open OAuth popups.
- **Discovery Manifests**:
  - `https://pairwarp.com/.well-known/mcp.json`
  - `https://pairwarp.com/.well-known/oauth-protected-resource`
  - `https://pairwarp.com/llms.txt`
- **Live Co-Control Loop**: Send the 6-digit pairing code in chat → AI connects via `remote_connect({ code })` and immediately shares an auto-authenticated **`operator_url`** so you can watch live, co-control, and switch seamlessly between silent background mode and foreground visual mode.

### 2. For Humans (Browser Remote Control — Zero Install on Controller Side)

1. Download and run **`PairWarp-Host.exe`** on the remote Windows computer (乙方).
2. Open **[https://pairwarp.com/viewer/](https://pairwarp.com/viewer/)** on your device (甲方) and enter the 6-digit pairing code.
3. Control directly over encrypted peer-to-peer WebRTC (hardware H.264 60fps + 4:4:4 crisp text refine, zero server video recording).

---

## Download Host App (Controlled Computer / 被控端)

| Platform | Package | Status | Download |
| --- | --- | --- | --- |
| **Windows (x64)** | `PairWarp-Host.exe` (Desktop GUI + Tray + AI Engine) | **Available** | [GitHub Releases](https://github.com/xuhu-jty/pairwarp/releases/latest) · [China Mirror](https://pairwarp.com/download/PairWarp-Host.exe) |
| **Windows (x64) Headless** | `pairwarp-core.exe` (~0.8 MB Ed25519 tunnel & port-forward core) | **Available** | [GitHub Releases](https://github.com/xuhu-jty/pairwarp/releases/latest) |
| **macOS (Apple Silicon / Intel)** | `.dmg` | *Coming Soon* | — |
| **Linux (x64)** | `.tar.gz` | *Coming Soon* | — |

Verify download integrity against `SHA256SUMS.txt` published with every release.

---

## Built-In Safety & Anti-Abuse

- **Live Host Control Banner**: Whenever connected, the controlled computer displays an always-visible banner showing controller identity and mode (Background Silent / Foreground Visual) with one-click **Pause** and **Disconnect** buttons.
- **Instant Hardware Fuse**: Press **`Ctrl + Alt + Esc`** at any moment to immediately kill the session and revoke transport tokens.
- **Human-Only Resume**: AI can never override a local human pause.
- **Privacy Shield**: Banking, payment, WeChat/Alipay, password manager, and login windows are automatically masked before frames or screenshots leave the machine, and blocked from AI access.
- **Single-Use Codes & Explicit Opt-In Trusted Devices**: Default pairing uses single-use 6-digit codes. Unattended reconnect is only enabled when the controlled user explicitly clicks **"Allow Permanent Access"** on their Host app (Ed25519 cryptographically verified; revoking from either side terminates active sessions immediately).
- **Zero Cloud Video Storage & Dual-Side Audit Logs**: Video streams peer-to-peer; both sides maintain tamper-visible connection & action audit logs.

---

## AI Tool Catalog (15 Lean Strong-Schema Tools)

PairWarp exposes 15 focused tools over Streamable HTTP MCP (`2025-06-18`) designed for minimum token overhead and maximum execution speed:

| Tool | Purpose |
| --- | --- |
| `remote_connect` | Pair with a 6-digit code and return `session_id` + auto-login `operator_url` |
| `remote_session` | List/inspect/disconnect sessions or switch `background` / `present` mode |
| `remote_handoff` | Yield to human (`pause`) or wait until human clicks Resume (`wait_resume`) |
| `list_windows` | List visible windows (sensitive titles redacted) and running apps |
| `desktop_snapshot` | Compact UIA Markdown tree (`interactive` / `skeleton` / `full` / `desktop` / `browser`) + `root_token` drill-down + `since: "latest"` incremental diffs |
| `find_element` | Locate UI elements by `role` / `text` / `query` and return `element_token`s directly |
| `desktop_act` | Single action (`click`, `type_text`, `hotkey`, `invoke_menu`, etc.) with Actionability Auto-Wait & optional post-action diff |
| `run_steps` | Multi-step batch with `foreground_fallback` and atomic pre-armed Win32 UI event wait |
| `wait_ui` | Event-driven OS UI change wait returning `since` diff (explicit `retryable: false` on timeout) |
| `launch_app` | Launch applications or URLs silently in background (`start_minimized: true`) |
| `clipboard` | Guarded remote clipboard read/write |
| `browser_prepare` | Attach/launch pre-warmed off-screen isolated CDP browser |
| `browser_batch` | Multi-step CDP browser automation in one RTT (`navigate`, `wait_selector`, `click`, `fill`, `select`, `dialog`, `set_input_files`, `download`, `eval`, `extract`) |
| `run_script` | Single-RTT QuickJS script with loops, branching, desktop & browser tools |
| `skills` | Save, list, delete, and replay persistent deterministic QuickJS skills (`<50ms`, zero vision tokens) |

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
