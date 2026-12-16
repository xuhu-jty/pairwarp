---
name: linkdesk-remote
description: Control a remote computer through PairWarp's zero-install cloud Remote MCP (6-digit pairing, auto-authenticated operator_url, compact UIA Markdown trees + since diffs, find_element, desktop_act with Actionability Auto-Wait, run_steps with atomic UI event wait, single-RTT browser_batch CDP, persistent QuickJS skills, and human handoff). Use when the user provides a 6-digit PairWarp code or asks to operate a paired remote computer.
---

# PairWarp Remote

Operate remote desktops safely at maximum speed and minimal token cost. Delegate multi-step remote GUI sessions to the `remote-operator` subagent when available so raw accessibility trees stay out of the main conversation.

## Core Loop

1. **Auth & Pair**: Call `remote_connect({ code })` with the 6-digit single-use code (or reuse active session via `remote_session({ action: "list" })`).
   - If `AUTH_REQUIRED` is returned, present `login_url` to the user to click once (binds this MCP session automatically — zero API keys), then retry `remote_connect`.
   - Immediately share the returned **`operator_url`** with the user so they can watch live and co-control/take over at any time.
2. **Persistent Skills First**: Check `skills({ action: "list" })` / `skills({ action: "run", id, params })` before exploring from scratch. On `needs_llm_recovery: true`, inspect once and update via `skills({ action: "save", ... })`.
3. **Target Narrowly & Diff**: Call `list_windows` -> `desktop_snapshot({ mode: "interactive" | "skeleton", pid, window_id, query })` (drill down with `root_token`, then pass `since: "latest"` on repeat reads) or `find_element({ pid, role, text })`.
4. **Act, Batch, Script & Wait**:
   - Single action: `desktop_act({ action, element_token, delivery_mode: "background", auto_wait_ms: 1500, observe_since: true })`.
   - Multi-step: `run_steps({ steps, pid, foreground_fallback: true, wait_event: { timeout_ms: 4000 }, observe: { since: "latest" } })`.
   - Event wait: `wait_ui({ pid, timeout_ms: 5000 })` (returns `since: "latest"` diff; respects `retryable: false` on timeout).
   - Loops/branching: `run_script({ script })` (QuickJS can call both desktop tools and `browser_batch`).
5. **Fast Off-Screen Browser (`browser_batch`)**:
   - Call `browser_prepare({ visibility: "background" })` (pre-warmed off-screen in `<5ms`), then run `browser_batch({ steps })` (`navigate`, `wait_selector`, `wait_text`, `click`, `fill`, `type`, `select`, `press_key`, `dialog`, `set_input_files`, `download`, `eval`, `extract`, `sleep`) in a single RTT.
   - Switch between silent background and foreground visual mode anytime via `remote_session({ action: "mode", mode: "background" | "present" })`.

## Security & Human Handoff Rules

- Never attempt to bypass `SENSITIVE_WINDOW_BLOCKED` or `UAC_SECURE_DESKTOP`.
- On `HUMAN_TAKEOVER_ACTIVE`, call `remote_handoff({ action: "wait_resume" })`. Never call `remote_handoff({ action: "resume" })` (human-only).
- On `SESSION_KILLED` (`Ctrl+Alt+Esc` or remote user clicked Disconnect), stop immediately and ask for a new pairing code.
