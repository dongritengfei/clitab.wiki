# Agent Setup

[Home](https://github.com/dongritengfei/clitab/wiki) · [中文](https://github.com/dongritengfei/clitab/wiki/Agent-Setup.zh) · [Repository](https://github.com/dongritengfei/clitab)

The **tab dashboard**, **session timeline**, **attention triage queue** and
**macOS notifications** are powered by your agent's hooks speaking a private
OSC 7777 protocol — what each of them does is described in
[Agent Features](https://github.com/dongritengfei/clitab/wiki/Agent-Features).
Without any setup, clitab already picks up the session title from the escape
sequences the agent emits and flashes the tab on BEL / OSC 9 attention
signals.

Other terminals (iTerm2, Terminal.app) silently ignore these sequences, so
the config is safe to keep in your global settings even if you also use other
terminals. Qoder CLI's hook system mirrors Claude Code's: both setups below
are the same five hooks; the configs differ in one detail, noted under Qoder
CLI.

## Claude Code

Set it up by pasting the prompt below into Claude Code running in a clitab
tab and pressing Enter — it merges the hooks into `~/.claude/settings.json`
for you, preserving whatever is already there, and validates the result:

````text
Merge the clitab terminal's Claude Code hooks config into my ~/.claude/settings.json:
- Read the existing file first (create it if missing) and preserve everything already in it; for the five hook events (UserPromptSubmit / PreToolUse / PostToolUse / Stop / Notification) that already have entries, append the entries below to the existing arrays instead of replacing them; if one of the commands below is already present, skip it rather than adding a duplicate;
- Merge the command strings verbatim — do not alter any escaping, quoting or whitespace;
- When done, validate the file with `jq . ~/.claude/settings.json` (or `python3 -m json.tool` if jq is unavailable);
- Check for jq with `command -v jq`; if it is missing, tell me `brew install jq` is optional (without it the dashboard just omits tool names and notification text; timers and flashing still work);
- Finally, remind me to restart Claude Code so the hooks take effect.

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "t=$(ps -o tty= -p $PPID 2>/dev/null | tr -d ' '); j=$(jq -c '{e:\"prompt\",msg:.prompt}' 2>/dev/null || printf '{\"e\":\"prompt\"}'); [ -n \"$t\" ] && [ \"$t\" != '??' ] && printf '\\033]7777;%s\\033\\\\' \"$j\" > /dev/$t 2>/dev/null; true"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "t=$(ps -o tty= -p $PPID 2>/dev/null | tr -d ' '); j=$(jq -c '{e:\"tool\",tool:.tool_name}' 2>/dev/null); [ -n \"$t\" ] && [ \"$t\" != '??' ] && [ -n \"$j\" ] && printf '\\033]7777;%s\\033\\\\' \"$j\" > /dev/$t 2>/dev/null; true"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "t=$(ps -o tty= -p $PPID 2>/dev/null | tr -d ' '); j=$(jq -c 'select(.tool_name==\"AskUserQuestion\") | {e:\"answer\",msg:(.tool_response|if type==\"string\" then (sub(\"^Your questions have been answered: \"; \"\") | sub(\"[.]? You can now continue with these answers in mind[.]?$\"; \"\")) elif type==\"object\" and (.answers|type)==\"object\" then (.answers|to_entries|map((.key|@json) + \"=\" + (.value|if type==\"array\" then join(\"/\") else tostring end|@json))|join(\", \")) else tostring end)}' 2>/dev/null); [ -n \"$t\" ] && [ \"$t\" != '??' ] && [ -n \"$j\" ] && printf '\\033]7777;%s\\033\\\\' \"$j\" > /dev/$t 2>/dev/null; true"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "t=$(ps -o tty= -p $PPID 2>/dev/null | tr -d ' '); [ -n \"$t\" ] && [ \"$t\" != '??' ] && printf '\\033]7777;{\"e\":\"stop\"}\\033\\\\' > /dev/$t 2>/dev/null; true"
          }
        ]
      }
    ],
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "t=$(ps -o tty= -p $PPID 2>/dev/null | tr -d ' '); j=$(jq -c '{e:\"notify\",msg:.message}' 2>/dev/null || printf '{\"e\":\"notify\"}'); [ -n \"$t\" ] && [ \"$t\" != '??' ] && printf '\\033]7777;%s\\033\\\\' \"$j\" > /dev/$t 2>/dev/null; true"
          }
        ]
      }
    ]
  }
}
```
````

## Qoder CLI

Paste the prompt below into Qoder CLI running in a clitab tab and press
Enter — it merges the hooks into `~/.qoder/settings.json` for you,
preserving whatever is already there, and validates the result:

````text
Merge the clitab terminal's Qoder CLI hooks config into my ~/.qoder/settings.json:
- Read the existing file first (create it if missing) and preserve everything already in it; for the five hook events (UserPromptSubmit / PreToolUse / PostToolUse / Stop / Notification) that already have entries, append the entries below to the existing arrays instead of replacing them; if one of the commands below is already present, skip it rather than adding a duplicate;
- Merge the command strings verbatim — do not alter any escaping, quoting or whitespace;
- When done, validate the file with `jq . ~/.qoder/settings.json` (or `python3 -m json.tool` if jq is unavailable);
- Check for jq with `command -v jq`; if it is missing, tell me `brew install jq` is optional (without it the dashboard just omits tool names and notification text; timers and flashing still work);
- Finally, remind me to restart Qoder CLI so the hooks take effect.

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "t=$(ps -o tty= -p $PPID 2>/dev/null | tr -d ' '); j=$(jq -c '{e:\"prompt\",msg:.prompt}' 2>/dev/null || printf '{\"e\":\"prompt\"}'); [ -n \"$t\" ] && [ \"$t\" != '??' ] && printf '\\033]7777;%s\\033\\\\' \"$j\" > /dev/$t 2>/dev/null; true"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "t=$(ps -o tty= -p $PPID 2>/dev/null | tr -d ' '); j=$(jq -c '{e:\"tool\",tool:.tool_name}' 2>/dev/null); [ -n \"$t\" ] && [ \"$t\" != '??' ] && [ -n \"$j\" ] && printf '\\033]7777;%s\\033\\\\' \"$j\" > /dev/$t 2>/dev/null; true"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "t=$(ps -o tty= -p $PPID 2>/dev/null | tr -d ' '); j=$(jq -c 'select(.tool_name==\"AskUserQuestion\") | {e:\"answer\",msg:(.tool_response|if type==\"string\" then (sub(\"^Your questions have been answered: \"; \"\") | sub(\"[.]? You can now continue with these answers in mind[.]?$\"; \"\")) elif type==\"object\" and (.answers|type)==\"object\" then (.answers|to_entries|map((.key|@json) + \"=\" + (.value|if type==\"array\" then join(\"/\") else tostring end|@json))|join(\", \")) else tostring end)}' 2>/dev/null); [ -n \"$t\" ] && [ \"$t\" != '??' ] && [ -n \"$j\" ] && printf '\\033]7777;%s\\033\\\\' \"$j\" > /dev/$t 2>/dev/null; true"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "t=$(ps -o tty= -p $PPID 2>/dev/null | tr -d ' '); [ -n \"$t\" ] && [ \"$t\" != '??' ] && printf '\\033]7777;{\"e\":\"stop\"}\\033\\\\' > /dev/$t 2>/dev/null; true"
          }
        ]
      }
    ],
    "Notification": [
      {
        "matcher": "permission_prompt|idle_prompt|elicitation_dialog",
        "hooks": [
          {
            "type": "command",
            "command": "t=$(ps -o tty= -p $PPID 2>/dev/null | tr -d ' '); j=$(jq -c '{e:\"notify\",msg:.message}' 2>/dev/null || printf '{\"e\":\"notify\"}'); [ -n \"$t\" ] && [ \"$t\" != '??' ] && printf '\\033]7777;%s\\033\\\\' \"$j\" > /dev/$t 2>/dev/null; true"
          }
        ]
      }
    ]
  }
}
```
````

Two Qoder-specific notes:

- The `Notification` matcher admits only the types that genuinely wait on
  you (`permission_prompt` / `idle_prompt` / `elicitation_dialog`) — Qoder
  also emits notifications nobody needs to act on (like `auth_success`).
- **A prompt typed mid-turn never reaches the dashboard or the timeline.**
  Qoder shows it as `Queued (press ↑ to edit)` but fires no
  `UserPromptSubmit` for it — the text is fed to the *running* turn instead
  of being auto-submitted as a new one, so there is no hook event for clitab
  to key on. (Verified on 1.1.65.)

## After installing (both agents)

- **Restart the agent** (Claude Code / Qoder CLI) after the config lands, or
  the hooks won't fire.
- Hooks need Claude Code **v1.0.24+** (`claude --version`); Qoder CLI is
  verified on **1.1.65** (`qodercli --version`).
- [jq](https://jqlang.github.io/jq/) is recommended (`brew install jq`): it
  powers tool names, notification text, submitted-prompt text and recorded
  answers. Without jq everything degrades gracefully — turn start/stop and
  flashing still work, only the detail text is missing.

---

This page is the canonical copy of the install prompts — when a hook command
changes, update both `Agent-Setup.md` and `Agent-Setup.zh.md` (keep the JSON
byte-identical). Developer-facing protocol reference (event payloads, tty
transport, Qoder limitations):
[AGENT_HOOKS.md](https://github.com/dongritengfei/clitab/blob/main/AGENT_HOOKS.md)
