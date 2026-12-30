# PairWarp

English · [简体中文](README.zh-CN.md)

See a remote computer on your phone or desktop. Help alongside your AI assistant, take over when you need to, and leave the owner in control.

[Open console](https://pairwarp.com/viewer/) · [Downloads](https://pairwarp.com/#download) · [Plans](https://pairwarp.com/#pricing)

## Choose a task

**Get help on this computer**

Open the desktop app. Share the one-time connection code privately with someone you trust. Match the separate ID on both screens. Choose view only, allow control for this session, or decline. You can pause or end access on the host.

**Control another computer**

Open the console in a browser. Sign in first if you want AI help. In **My devices**, return to the active session or pick an approved device. For first use, enter the owner's six-digit code and wait for approval. A guest connection cannot add AI in place. End it and reconnect after signing in.

**Ask AI to help (local free or remote)**

- **On this computer (free, zero cloud relay, zero quota)**: Open PairWarp and click **Local AI Direct (Free)** → **Connect Local AI** to configure `PairWarp-Host --mcp` + Operator Skill across Antigravity, Codex CLI, Claude Code, Claude Desktop, OpenCode, Cursor, Gemini CLI, and Windsurf with zero manual JSON/TOML edits, then call `remote_connect({ target: "local" })`.
- **Across devices (remote)**: Send your assistant this official link and tell it the task:

https://pairwarp.com/llms.txt

Key v3.3.1 capabilities: full-feature parity across Free & Pro including lossless **4K 4:4:4 focal text clarity** and **regional TURN relay** (local `--mcp` is free forever; cloud plans scale purely by monthly approved sessions & concurrency), **on-screen visible login/CAPTCHA handoff** (`remote_handoff` highlighting the target region on screen without stealing focus), **simultaneous human + AI shared control** (AI yields automatically while the human operates), and **WinRT/PP-OCRv5 + warm QuickJS local scripts** (`pw.ocr()`, `pw.waitUi()`, `pw.stepLabel()`, `skills`). Both local and remote share the exact same 13-tool Protocol v3 MCP surface and owner safety controls. Use the same PairWarp account for cloud remote sessions. Enter email verification codes only on the official sign-in page. Never send them to AI. The guide alone grants no access.

## Stay in control

- With shared input, you can click and type while AI works. Pause AI to take over, then resume. Moving the owner's mouse does not stop AI.
- Leaving the operator view can leave AI running. End the session to stop remote access. Revoke any temporary approval separately to block reconnection. Expired approval requires a new invitation.
- For private work, use background mode on supported windows. If a protected window or unsupported app blocks input, stop and ask the owner.
- No picture? Check approval, host pause, local screen permissions and network. After a timeout, use a fresh code.

## Supported platforms & scopes

| Platform | Role, virtual display & scope | Distribution |
| --- | --- | --- |
| **Windows (x64)** | Full desktop host & web controller; unified free local AI direct control (`PairWarp-Host.exe --mcp`, zero cloud quota) + remote control, shared input with AI, owner-controlled IDD virtual secondary display (`virtual_display_v1` when an IDD driver is installed) + zero-admin isolated hidden-desktop browser workspace, temporary code-free access (1/8/24h), `Ctrl+Alt+Esc` emergency stop | [Windows 3.3.1 x64 ZIP](https://github.com/xuhu-jty/pairwarp/releases/download/v3.3.1/PairWarp-Windows-x64.zip) |
| **macOS (Apple Silicon & Intel)** | Desktop host (Screen Recording & Accessibility permissions required) & web controller; owner-controlled native `CGVirtualDisplay` secondary virtual monitor, owner approval, pause & emergency stop | [macOS DMG / TAR.GZ](https://pairwarp.com/#download) |
| **Linux (x64)** | Desktop host (`.deb` / `.tar.gz`, X11; Wayland shows explicit limitation notice), owner-controlled rootless `Xvfb` isolated virtual X11 display, & headless `pairwarp-core` | [Linux x64 TAR.GZ / DEB](https://pairwarp.com/#download) |
| **Android (13+ / API 33+)** | Unified controller + no-ADB owner-initiated host mode (`android-host-v1`: MediaProjection screen share + optional owner-enabled AccessibilityService control, auto-stop on lock/screen-off/revoke) + Android 15 virtual work screen (`android-apps-v1`) | GitHub Releases (`PairWarp-Android.apk`) |
| **iOS (16+)** | Full native controller for Windows/macOS/Linux/Android + **strictly view-only** ReplayKit screen share (`ios-broadcast-v1`, visible system broadcast indicator, zero remote touch injection) | App Store (pending review) |

## Pick a release

[Windows 3.3.1 x64 ZIP](https://github.com/xuhu-jty/pairwarp/releases/download/v3.3.1/PairWarp-Windows-x64.zip) supports both free local AI direct control (0 cloud quota) and remote access with shared input, background actions in compatible apps, and temporary access. Close older versions. Extract PairWarp-Host.exe to a new writable folder and launch it directly (single executable using Windows built-in Microsoft Edge WebView2 Runtime, zero external DLLs). The separate Update.exe asset is for the in-app updater only.

Windows may report an unknown publisher on first launch (click **More info** → **Run anyway**). This build verifies its release manifest and automatic updates offline with Ed25519 signatures and does not yet bundle a commercial Authenticode publisher certificate. Existing preview installations stay on their own channel. [Linux x64, macOS, Android, and iOS downloads/status](https://pairwarp.com/#download) are listed on the official site. Platform permissions and features vary.

<details><summary>Advanced setup</summary>

If automatic setup is unavailable, add https://pairwarp.com/mcp?auth=oauth as a remote Streamable HTTP MCP server in a compatible client and complete OAuth. See the [operator guide](llms.txt) and [plugin notes](plugin/README.md). A client without remote MCP support can still use the browser console manually.

</details>

## Support

[Orders and support](https://pairwarp.com/viewer/?support=1) · [Security](SECURITY.md) · [Terms](https://pairwarp.com/terms) · [Privacy](https://pairwarp.com/privacy) · [Refunds](https://pairwarp.com/refund)

This repository contains public guides and release assets. PairWarp's core is proprietary.
