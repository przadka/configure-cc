# Session Management Cheatsheet

## Core Commands

| Command | What it does | When to use |
|---------|-------------|-------------|
| `/fork` | New session with full conversation history | Parallel tasks from shared context |
| `/rewind` or `Esc+Esc` | Restore code and/or conversation to earlier point | Claude went off track, undo mistakes |
| `/compact` | Compress context, CLAUDE.md reloaded fresh | Session getting sluggish |
| `/resume` or `claude --continue` | Resume previous session | Coming back to unfinished work |
| `/bg` or `/background` | Move current session into agent view background | Step away from a long-running task without closing it |
| `/list-agents` or `/peers` | List sessions this one can reach | Check what Claude can message before asking it to |
| `/rename <name>` | Rename the current session | Give it a stable name other sessions address |

Press `←` on an empty prompt to background the current session and open agent view with it pre-selected.
Toggle off in `/config` if you don't want the shortcut.
See [guides/multi-agent.md](multi-agent.md#agent-view-recommended) for the full agent view workflow
and [cross-session messaging](multi-agent.md#cross-session-messaging) for talking between sessions.

## /fork patterns

**Pre-warming:** Load a master session with architecture context, then fork for each feature:
```bash
# Terminal 1: master session with full context loaded
claude

# Terminal 2: fork for a specific feature
claude --continue --fork-session
```

**Parallel exploration:** Try two approaches to the same problem without losing either.

## /rewind options

When you activate rewind, you choose what to restore:
- **Code only** — undo file changes, keep conversation
- **Conversation only** — roll back discussion, keep file changes
- **Both** — full reset to that point

Limitation: can't undo bash side effects (git push, rm, database changes).

## /compact tips

- CLAUDE.md survives compaction — it's reloaded from disk
- Instructions given only in conversation do NOT survive — add them to CLAUDE.md if they matter
- Use when you notice Claude forgetting instructions or repeating mistakes

## Session resume

```bash
# Pick from recent sessions (interactive)
claude --resume

# Continue the most recent session
claude --continue

# Resume a specific session by ID
claude --resume <session-id>
```

## Inspecting a transcript

The [status line input](statusline.md#available-json-fields) reports the transcript path in `transcript_path`.
To inspect a saved transcript, parse it locally as JSON Lines, one record at a time.
Start with record types before choosing what to extract:

```bash
jq -r '.type // "(no type)"' transcript.jsonl
```

Inspect the shape of `message.content` before extracting text or tool arguments.
Read candidate user records before quoting them; don't assume every record labeled `user` is a line the user typed.
Before sharing an extract, review the text and tool arguments for private data and credentials.

## Terminal clicks

If a link renders in WezTerm but a plain click does nothing, try Shift-click.
When the app is tracking the mouse, the terminal can forward clicks to the app instead of opening the link.
If Shift-click does not help, check WezTerm's `bypass_mouse_reporting_modifiers` setting.
