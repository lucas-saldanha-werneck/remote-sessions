---
name: fork-session
description: Fork the current Claude Code session into an independent copy (new session id, the original untouched) that starts connected to Remote Control in its own window. Built for the phone, where the Claude app has no fork button. Use when the user says "/fork-session", "fork this session", "fork it", "duplicate the session", "open a copy of this session", or "I want to try another direction without losing this one". Accepts an optional name ("fork as try-redis").
version: "0.6.0"
metadata:
  author: Lucas Saldanha Werneck <lucas@2olhares.com>
  tags: [fork, remote-control, sessions]
---

# fork-session

> **Not in T3 Code.** If `T3CODE_THREAD_ID` is set (or `CLAUDE_CODE_ENTRYPOINT` is `t3-code`), this skill does not apply: it depends on Remote Control and the Claude app, and T3 Code has its own phone app. Say so in one short line and stop.

Creates a COPY of the current session (new session id, all context up to the last completed turn) without stopping or changing the original. It starts with `--remote-control`, so it shows up in the Claude app's session list within seconds.

## Steps

1. **Session id** = this session's id: `$CLAUDE_CODE_SESSION_ID` when set (`claude-fork` uses it by default); otherwise the UUID in this session's transcript or scratchpad path.
2. **Name of the copy**: the one the user gave; otherwise `fork <short topic of this session>`. Only letters, digits, spaces and hyphens.
3. **Launch** from this session's folder:

   ```bash
   claude-fork --name "<name>"            # or: claude-fork <session-id> --name "<name>"
   ```

   With tmux installed the copy gets its own tmux session (`fork-HHMMSS`) and, on macOS, a new iTerm or Terminal window attached to it. Without tmux, macOS opens a window running the copy directly. On Linux without a desktop terminal it stays a detached tmux session; tell the user.
4. **Verify before claiming** (wait about 15 seconds, polling with a deadline):
   - process alive: `pgrep -fl -- --fork-session`
   - with tmux: `tmux capture-pane -p -t fork-HHMMSS`; a good start shows the "/remote-control is active" line and the idle prompt.
   - if available: `claude agents --json` lists the new session.
5. **Report**: the copy's name + "it should appear in your app list shortly". If the process died, paste the captured output; do NOT say it worked.
6. **To discard a copy**: `tmux kill-session -t fork-HHMMSS` (the attached window closes by itself; confirm with `pgrep -fl -- --fork-session`), or exit the copy normally.

Known limitations (phantom tasks, last turn missing): `references/limitations.md`.

If the copy did not start: paste the output of `tmux capture-pane -p -t fork-HHMMSS` and say it failed. On Linux without a desktop terminal it stays a detached tmux session: `tmux attach -t fork-HHMMSS`.
