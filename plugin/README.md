# PairWarp Remote Plugin

Zero-install cloud Remote MCP plugin for **PairWarp** (`https://pairwarp.com`).

## Install (Zero Local CLI, Zero API Key Copy-Paste)

Point any MCP-compatible AI client (Antigravity, Claude, Cursor, Windsurf, VS Code) at:

```json
{
  "mcpServers": {
    "pairwarp": {
      "url": "https://pairwarp.com/mcp"
    }
  }
}
```

- **Discovery**: `https://pairwarp.com/.well-known/mcp.json` · `https://pairwarp.com/llms.txt`
- **Authentication**: Automatic **OAuth 2.1 (PKCE)** via email OTP, with automatic one-time `login_url` fallback for non-OAuth harnesses.
- **No local CLI or bridge script** is required on the controller side.
