# PairWarp

English · [简体中文](README.zh-CN.md)

See a remote computer on your phone or desktop. Help alongside your AI assistant, take over when you need to, and leave the owner in control.

[Open console](https://pairwarp.com/viewer/) · [Downloads](https://pairwarp.com/#download) · [Plans](https://pairwarp.com/#pricing)

## Choose a task

**Get help on this computer**

Open the desktop app. Share the one-time connection code privately with someone you trust. Match the separate ID on both screens. Choose view only, allow control for this session, or decline. You can pause or end access on the host.

**Control another computer**

Open the console in a browser. Sign in first if you want AI help. In **My devices**, return to the active session or pick an approved device. For first use, enter the owner's six-digit code and wait for approval. A guest connection cannot add AI in place. End it and reconnect after signing in.

**Ask AI to help**

Send your assistant this official link and tell it the task.

https://pairwarp.com/llms.txt

A compatible assistant can guide you through setup. Use the same PairWarp account in both places. Enter email verification codes only on the official sign-in page. Never send them to AI. The guide alone grants no access.

## Stay in control

- With shared input, you can click and type while AI works. Pause AI to take over, then resume. Moving the owner's mouse does not stop AI.
- Leaving the operator view can leave AI running. End the session to stop remote access. Revoke any temporary approval separately to block reconnection. Expired approval requires a new invitation.
- For private work, use background mode on supported windows. If a protected window or unsupported app blocks input, stop and ask the owner.
- No picture? Check approval, host pause, local screen permissions and network. After a timeout, use a fresh code.

## Pick a release

[Windows 2.3.3 x64 ZIP](https://github.com/xuhu-jty/pairwarp/releases/download/v2.3.3/PairWarp-Windows-x64.zip) supports shared input with AI, background actions in compatible apps and temporary access. Close older versions. Extract the entire ZIP to a new writable folder, keep WebView2Loader.dll next to PairWarp-Host.exe and launch PairWarp-Host.exe. Microsoft Edge WebView2 Runtime is required. The separate Update.exe asset is for the in-app updater only.

Windows may report an unknown publisher. This build uses Ed25519 for its release manifest and updates and does not have an Authenticode publisher certificate. Existing preview installations stay on their own channel. [Linux x64 and macOS v2.3.2 downloads](https://pairwarp.com/#download) remain available. Platform permissions and features vary.

<details><summary>Advanced setup</summary>

If automatic setup is unavailable, add https://pairwarp.com/mcp?auth=oauth as a remote Streamable HTTP MCP server in a compatible client and complete OAuth. See the [operator guide](llms.txt) and [plugin notes](plugin/README.md). A client without remote MCP support can still use the browser console manually.

</details>

## Support

[Orders and support](https://pairwarp.com/viewer/?support=1) · [Security](SECURITY.md) · [Terms](https://pairwarp.com/terms) · [Privacy](https://pairwarp.com/privacy) · [Refunds](https://pairwarp.com/refund)

This repository contains public guides and release assets. PairWarp's core is proprietary.
