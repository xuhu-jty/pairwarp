# PairWarp MCP (Unified Local + Remote · Protocol v3)

One compiled PairWarp app (`PairWarp-Host --mcp`) serves both **free zero-relay local control** and **cloud remote control** using the exact same **13-tool Protocol v3 MCP catalog** — no Node.js launcher scripts or exposed source code required.

## Option 1: Local Free + Remote Unified Entry (`PairWarp-Host --mcp`)

Install [PairWarp](https://github.com/xuhu-jty/pairwarp/releases), open the app, and click **Local AI Direct (Free)** → **Connect Local AI**. PairWarp auto-detects and mounts up to **8 popular AI clients** (Antigravity, Codex CLI, Claude Code, Claude Desktop, OpenCode, Cursor, Gemini CLI, Windsurf) with atomic `.pairwarp.bak` backup and Operator Skill installation:

```json
{
  "mcpServers": {
    "pairwarp": {
      "command": "<path-to-PairWarp-Host>",
      "args": ["--mcp"]
    }
  }
}
```

- Say **"connect locally"** → calls `remote_connect({ target: "local" })`, talking directly to the local PairWarp app over loopback with **zero cloud traffic, zero quota cost, and offline support**.
- Say **"connect my phone / remote PC / code 123456"** → automatically routes through `https://pairwarp.com/mcp` using your PairWarp account.
- Local AI sessions respect the exact same owner controls (prompt-to-allow by default, optional **Trust local AI** toggle, sensitive-window guard, foreground/background mode, and `Ctrl+Alt+Esc` emergency stop).

## Option 2: Cloud-Only Remote MCP (Web AI Clients)

For cloud-only AI clients that support Streamable HTTP and browser-based OAuth:

```json
{
  "mcpServers": {
    "pairwarp": {
      "url": "https://pairwarp.com/mcp?auth=oauth"
    }
  }
}
```

1. When your client opens the browser, check the address, requesting app, callback, and account. Enter your email code only on the sign-in page.
2. Choose an authorized device or enter a fresh 6-digit pairing code. Compare the short check ID on both screens and wait for owner approval.
3. Open the private `operator_url` to watch and help. Pause AI to take over; only the owner can resume from a local pause.
4. To withdraw AI access, open [the controller](https://pairwarp.com/viewer/) → **Account → AI Setup → Sign out all AI clients**.

See [the operator workflow](skills/pairwarp-remote/SKILL.md) and [the service guide](https://pairwarp.com/llms.txt). PairWarp ships zero hardcoded API keys or bundled proprietary models.
