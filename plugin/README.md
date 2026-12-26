# PairWarp Remote

For a local stdio bridge, run `node plugin/scripts/launch-mcp.mjs` from the private checkout. The default tool list stays at 15. For a browser task set `PAIRWARP_MCP_URL` to `https://pairwarp.com/mcp?catalog=browser`. The bridge keeps only the five matching tools offered by the relay. It does not grant permission to use a device. Other choices include `desktop`, `flow`, `utility`, `panel` and `connect`. The first three require an existing session. A mixed request containing a tool outside the selected set stops before dispatch.

The `connect`, `desktop`, `flow` and `utility` profiles omit browser visibility controls. Use `browser` or the default catalog for a managed browser stage. `flow` advertises event waits and explicit delivery, leaving fixed delays, automatic foreground fallback and deprecated token retries out of discovery. Existing wire calls and the default 15 tools keep their original scope. Always honor the owner's selected mode.

For shared controls, select `catalog=panel` and read `tools/list` once. A panel-aware relay offers five tools including pairing. The v2.3.3 relay cannot check the target device type before consuming an invitation. Its stdio panel profile therefore offers four tools for an existing shared panel. Start with `remote_session(action="status", session_id=...)` and use that explicit ID for each call. Skip desktop discovery, coordinates and screenshots. A panel must stay visible, and the owner can stop sharing at any time.

Send a pause or disconnect as its own request, with the authorized `session_id` when possible. The stdio bridge prioritizes it over slow status reads. `CONTROL_STOP_REQUESTED` means the queued action was never sent. `SESSION_CHANGED` invalidates an older status read. Check the stop reply and read the current status. An earlier action already in transit may have taken effect. After human control ends, observe the target again before working.

Add PairWarp to an AI client that supports Streamable HTTP and browser-based OAuth. The controlled computer needs [PairWarp Host](https://github.com/xuhu-jty/pairwarp/releases). Owners can also share individual controls through [PairWarp Share](https://pairwarp.com/device/).

```json
{
  "mcpServers": {
    "pairwarp": {
      "url": "https://pairwarp.com/mcp?auth=oauth"
    }
  }
}
```

1. When your client opens the browser, check the address, requesting app, callback and account. Enter your email code only in the sign-in page. Approve the request only if you initiated it.
2. Choose a device that has an active time-limited grant, or ask its owner for a fresh six-digit pairing code. Treat the code as private. On a compatible host, compare the short session identifier with the owner and wait for them to approve access. The owner can limit the session to viewing. On older installations a valid code may immediately grant access.
3. Open the private operator link to watch and help. Use takeover to pause AI input. A local owner pause requires the owner to resume.
4. To withdraw AI access, open [the controller](https://pairwarp.com/viewer/), then choose **Account → AI Setup → Sign out all AI clients** on a supported relay. This ends AI-started sessions. Revoke any personal API keys and device grants separately.

For a client that lacks OAuth, use a dedicated key from **AI Setup** only if the client has secure credential storage. Never put it in a URL or chat. An MCP session identifier alone cannot sign you in.

See [the operator workflow](skills/pairwarp-remote/SKILL.md) and [the service guide](https://pairwarp.com/llms.txt). Features depend on the host, relay version and owner permissions.
