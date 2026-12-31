# Hooks

Hooks run shell commands at Claude Code lifecycle events. Add them to `.claude/settings.json` (shared) or `.claude/settings.local.json` (personal). For global hooks, use `~/.claude/settings.json`.

## Hook Types

| Hook | When it fires |
|------|--------------|
| `SessionStart` | When a session begins or resumes |
| `InstructionsLoaded` | When CLAUDE.md / rules files load |
| `UserPromptSubmit` | Before Claude processes a prompt; can block it |
| `PreToolUse` | Before a tool runs; can block it |
| `PostToolUse` | After a tool call succeeds |
| `PostToolUseFailure` | After a tool call fails |
| `SubagentStart` | When a sub-agent is spawned |
| `SubagentStop` | When a sub-agent finishes; can keep it working |
| `PreCompact` | Before context compaction; can block it |
| `Stop` | When Claude finishes responding; can keep it working |
| `SessionEnd` | When a session ends |

These are the common ones. The [hooks reference](https://code.claude.com/docs/en/hooks#hook-lifecycle) lists all of them.

## Matcher Syntax

- `Bash`: matches all Bash tool calls
- `Write|Edit`: matches Write or Edit tool calls
- `Agent`: matches sub-agent calls (the tool was called `Task` before v2.1.63)
- `*`: matches everything

## How blocking works

PreToolUse hooks receive the tool input as JSON on stdin. Use `jq` to test the command. To block, exit 0 and print a `deny` decision:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Why this was blocked"
  }
}
```

The older top-level `decision` and `reason` fields are deprecated for PreToolUse. Other events, such as `Stop`, still use them.

If the hook exits 0 and prints nothing, the call goes on to the normal permission check.

## Exit codes and timeouts

| Result | PreToolUse outcome |
|--------|--------------------|
| Exit 0 | The printed JSON decides; no JSON means no decision |
| Exit 2 | Blocked, and Claude sees stderr as the reason |
| Any other exit code, no valid JSON | Hook error, **the call proceeds** |
| Timeout (600 seconds by default for command hooks) | Output discarded, **the call proceeds** |

So a guard that crashes lets everything through. Set `"onFailure": "block"` on it (v2.1.295+): a crash, a missing script, invalid output or a timeout then blocks the call. On older versions, make the script turn its own errors into exit 2; that does not cover a timeout.

## Common Patterns

> These snippets are matcher fragments only. Each must sit inside its event key in `settings.json` — e.g. `{"hooks": {"PreToolUse": [ <fragment> ]}}`. See `examples/hooks/` for complete, paste-ready files.
>
> They need `jq`. With `onFailure` set, a machine without it blocks every Bash call. They catch the usual spelling of a command, not every way to write it.
> The push pattern also blocks some harmless commands: a force push to a branch like `main-menu`, or a push line that has `-f` and `main` in another command.

**Block `git add .` and `git add -A`** — force explicit file paths:
```json
{
  "matcher": "Bash",
  "hooks": [{
    "type": "command",
    "command": "jq --arg re '(^|[;&|\\n])\\s*git add\\s+(\\./?|-A|--all)(\\s|[;&|]|$)' --arg why 'Use explicit file paths with git add. Never use git add . or git add -A.' 'select(.tool_input.command // \"\" | test($re)) | {hookSpecificOutput: {hookEventName: \"PreToolUse\", permissionDecision: \"deny\", permissionDecisionReason: $why}}'",
    "onFailure": "block"
  }]
}
```

**Block force push to main/master:**
```json
{
  "matcher": "Bash",
  "hooks": [{
    "type": "command",
    "command": "jq --arg re '(^|[;&|\\n])\\s*git push\\b(?=.*(-f|--force)\\b).*\\b(main|master)\\b' --arg why 'Force push to main/master is blocked. This is a destructive operation.' 'select(.tool_input.command // \"\" | test($re)) | {hookSpecificOutput: {hookEventName: \"PreToolUse\", permissionDecision: \"deny\", permissionDecisionReason: $why}}'",
    "onFailure": "block"
  }]
}
```

**Block `rm -rf` on critical paths:**
```json
{
  "matcher": "Bash",
  "hooks": [{
    "type": "command",
    "command": "jq --arg re '\\brm\\s+-([a-zA-Z]*r[a-zA-Z]*f|[a-zA-Z]*f[a-zA-Z]*r)[a-zA-Z]*\\s+(/|~/?|\\$HOME/?|/(bin|etc|usr|var)/?|/home(/[^/\\s;&|]+)?/?)\\*?(\\s|[;&|]|$)' --arg why 'Blocked rm -rf targeting a critical path. This looks destructive.' 'select(.tool_input.command // \"\" | test($re)) | {hookSpecificOutput: {hookEventName: \"PreToolUse\", permissionDecision: \"deny\", permissionDecisionReason: $why}}'",
    "onFailure": "block"
  }]
}
```

> **Gotcha: path-prefix matching.** A naive pattern like `/home` will also block `rm -rf /home/user/.cache/old-stuff`. The pattern above requires each protected path to end there (`(\s|[;&|]|$)`), so it only blocks the exact directory — `rm -rf /home` and `rm -rf /home/user` are blocked, but `rm -rf /home/user/tmp/build` is allowed.

## Hook environment

`CLAUDE_CODE_MESSAGING_SOCKET` holds the current session's own inbox socket path.
Claude Code exports it to hooks and Bash commands before any hook runs, `SessionStart` included,
and each session exports its own, never one inherited from a parent.
A hook or background script can post into the session that spawned it by writing to that socket.
Where no `crossSessionInbound` value applies, Claude Code delivers a post it can verify came from the session's own child process.
Linux verifies that even after the child exits, macOS only while it is still running,
and not at all in a container where Claude Code is PID 1.
When it cannot verify, a `bypassPermissions` session holds the message for your approval instead.
See [cross-session messaging](multi-agent.md#cross-session-messaging).

## Where to put hooks

| File | Scope |
|------|-------|
| `~/.claude/settings.json` | All projects (global) |
| `.claude/settings.json` | This project (shared with team) |
| `.claude/settings.local.json` | This project (personal) |
| Managed settings, e.g. `/etc/claude-code/managed-settings.json` on Linux | Everyone the administrator deploys it to |

Hooks from all these files add up. `disableAllHooks` in a user, project or local file does not turn off managed hooks. Other [managed sources](https://code.claude.com/docs/en/managed-settings#delivery-mechanisms) exist, so check them before you call a hook missing.

See [official hooks docs](https://code.claude.com/docs/en/hooks) for the full reference. Example JSON configs in `examples/hooks/`.
