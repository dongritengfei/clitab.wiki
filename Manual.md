# clitab User Manual

A tabbed terminal for macOS built for Claude Code sessions.

[Home](https://github.com/dongritengfei/clitab/wiki) · [中文手册](https://github.com/dongritengfei/clitab/wiki/%E6%89%8B%E5%86%8C) · [Repository](https://github.com/dongritengfei/clitab)

![clitab overview: the tab list, a live Claude Code session with its dashboard, and the session timeline panel](https://raw.githubusercontent.com/wiki/dongritengfei/clitab/images/overview.jpg)

## Contents

1. [Introduction](#1-introduction)
2. [Installation and First Launch](#2-installation-and-first-launch)
3. [Quick Start](#3-quick-start)
4. [Managing Tabs](#4-managing-tabs)
5. [Opening from Finder](#5-opening-from-finder)
6. [Claude Code Integration](#6-claude-code-integration)
7. [Attention System](#7-attention-system)
8. [Tab Dashboard](#8-tab-dashboard)
9. [Session Timeline](#9-session-timeline)
10. [Terminal Search](#10-terminal-search)
11. [Keyboard Shortcuts](#11-keyboard-shortcuts)
12. [Troubleshooting](#12-troubleshooting)
13. [Privacy, Security and Uninstalling](#13-privacy-security-and-uninstalling)

---

## 1. Introduction

clitab is a tabbed terminal where every tab is a **real PTY running your own
shell** (`$SHELL`). It is designed for people who run several
[Claude Code](https://claude.com/claude-code) sessions in parallel and want to
see, at a glance, which session is working, which one is waiting for input,
and what each of them is doing.

What makes it different from a generic terminal:

- Tabs are **named after their working directory**, and switch to the Claude
  Code session title while a session runs.
- Tabs **flash** when a session needs your attention.
- A **waiting queue** with a Dock badge, `⌘J` jump shortcut and macOS
  notifications tells you which tab to visit next.
- Each tab can show a small **dashboard** (running tool, live timer, last
  turn's duration) and a **timeline** of everything you sent to Claude.

**System requirements:** macOS on Apple Silicon (M1–M4) or Intel. Both builds
are native; nothing needs Rosetta.

## 2. Installation and First Launch

### Download

Download the `.dmg` for your chip from
[Releases](https://github.com/dongritengfei/clitab/releases) —
`aarch64` for Apple Silicon, `x64` for Intel — and drag **clitab** into
Applications.

### First launch: Gatekeeper

Release builds are ad-hoc signed but **not notarized**, and downloaded files
carry the quarantine attribute, so on a fresh download macOS Gatekeeper
intervenes twice — once for the `.dmg`, once for the app. Both are one-time
**Open Anyway** clicks:

1. Double-click the `.dmg`; macOS refuses with a dialog saying the file
   "cannot be opened". Click **OK**.
2. Open **System Settings → Privacy & Security** and scroll to the
   **Security** section: "*clitab_….dmg* was blocked to protect your Mac"
   with an **Open Anyway** button. Click it and confirm with your password
   (or Touch ID); the disk image then mounts normally.
3. Drag **clitab** into Applications. The first time you open it, the app
   itself is blocked the same way: back in **Privacy & Security**, click
   **Open Anyway** next to "*clitab* was blocked…". One-time — later
   launches open normally.

Terminal shortcut (skips both prompts): clear the quarantine flag on the
downloaded `.dmg` *before* opening it; apps copied from it then inherit
nothing:

```bash
xattr -d com.apple.quarantine ~/Downloads/clitab_*.dmg
```

> On macOS 15 Sequoia and later, right-click → Open no longer bypasses
> Gatekeeper for a signature like this one — use **Open Anyway** above.

### Building from source

`npm run package:macos` needs no Gatekeeper steps: the bundle is ad-hoc
signed and never quarantined, so it opens directly. See the
[README](https://github.com/dongritengfei/clitab#development) for the full
development workflow.

## 3. Quick Start

1. Launch clitab — you get one tab running your shell.
2. Press `⌘T` for a new tab; it opens in the current tab's working
   directory. `cd` somewhere else first if you want a different one.
3. Run `claude` in a tab. While the session runs, the tab shows the
   session's own title; it reverts to the directory name when the turn ends.
4. Optional, recommended: set up the [Claude Code
   hooks](#6-claude-code-integration) to enable the dashboard, the session
   timeline, notifications and the waiting queue.
5. Learn `⌘J` early — it jumps straight to the next tab waiting for your
   input.

## 4. Managing Tabs

### Basics

- **New tab** `⌘T` — spawns your `$SHELL` in the current tab's working
  directory.
- **Close tab** `⌘W` — if a process is still running in the tab, clitab asks
  first.
- **Switch** — `⌃Tab` / `⌃⇧Tab` cycle, `⌘1`…`⌘8` jump to tabs 1–8, `⌘9`
  jumps to the last tab. With the tab list focused, arrow keys / Home / End
  also move between tabs.
- **Click a tab, type immediately** — activating a tab moves the caret into
  its terminal; no second click needed.
- Hidden tabs stay fully alive and keep their size, so background sessions
  keep running and rendering exactly as if visible.

### Automatic tab names

The title of a tab is its **working directory**, reported automatically on
every shell prompt. When Claude Code sets a terminal title for its session,
the tab shows the **session title** instead, and reverts to the directory
when the assistant's turn ends.

This works through a lightweight shell-integration wrapper: bash gets a
`--rcfile`, zsh a `ZDOTDIR` that links your own startup files — your config
loads untouched and nothing is typed into your terminal. Other shells are
left alone (they still work as normal terminals, but their titles won't
follow the directory automatically).

### Surviving window reloads

The most recent 256 KB of each tab's output is kept in a ring buffer and
replayed when the window reloads, so your scrollback survives. Repaint-style
TUI output (Claude Code, vim, …) gets a clean start instead of a ghosted
replay — the live program repaints itself immediately.

Note: the [session timeline](#9-session-timeline) is renderer state and does
**not** survive a window reload; tabs, sessions and scrollback do.

### Text handling

- 5000-line scrollback per tab.
- `⌘C` / `⌘V` / `⌘A` copy / paste / select all, acting on the current
  selection.
- Trackpad tap-to-drag does not accidentally select text: synthesized
  buttonless mouse events are filtered out, so accidental brushes across the
  trackpad leave your selection alone.

## 5. Opening from Finder

Right-click a folder in Finder and choose **Services → "New clitab Tab
Here"** to open a tab in that directory. It works on:

- **Folders** — opens a tab in that folder.
- **Files** — opens a tab in the containing folder.
- **The Finder window background** — opens a tab in the window's folder.

clitab does not need to be running: if it is not, the first launch picks up
the path and opens it as the initial tab.

## 6. Claude Code Integration

### Zero-config parts

Run `claude` in any tab like you would in a normal terminal. Without any
setup, clitab already:

- picks up the session title from the escape sequences Claude Code emits;
- flashes the tab on BEL / OSC 9 attention signals.

### What the hooks add

The **tab dashboard**, **session timeline**, **attention triage queue** and
**macOS notifications** are powered by Claude Code hooks speaking a private
OSC 7777 protocol. Other terminals (iTerm2, Terminal.app) silently ignore
these sequences, so the config is safe to keep in your global settings even
if you also use other terminals.

Two ways to set it up:

- **Automatic (recommended):** paste the prompt below into Claude Code
  running in a clitab tab and press Enter. It merges the hooks into
  `~/.claude/settings.json` for you, preserving whatever is already there,
  and validates the result.
- **Manual:** add the JSON from
  [CLAUDE_HOOKS.md](https://github.com/dongritengfei/clitab/blob/main/CLAUDE_HOOKS.md)
  to your Claude Code settings. That page also explains how the protocol
  works and has troubleshooting steps.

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

Either way:

- **Restart Claude Code** after the config lands, or the hooks won't fire.
- Hooks need Claude Code **v1.0.24+** (`claude --version`).
- [jq](https://jqlang.github.io/jq/) is recommended (`brew install jq`): it
  powers tool names, notification text, submitted-prompt text and recorded
  answers. Without jq everything degrades gracefully — turn start/stop and
  flashing still work, only the detail text is missing.

## 7. Attention System

When a session needs you (asks for input, sends a notification, or any
program rings the bell):

- Its **tab flashes**, visible from whichever tab you are in.
- It joins the **waiting queue**: the Dock badge counts how many tabs are
  waiting, and `⌘J` jumps to the next one.
- While clitab is **in the background**, a macOS notification announces each
  waiting session; clicking the notification goes straight to that tab.
  Notifications appear only while clitab is in the background — this is
  intentional.

A tab **leaves the queue when you type in it**. Switching to it and looking
at it is not enough — the assumption is that a session is only truly handled
once you've responded.

One deliberate exception: when Claude Code is auto-submitting a queued
prompt, the tab does *not* flash at the end of that turn — the session isn't
idle, it's starting the next prompt right now. It flashes when it actually
waits for you.

## 8. Tab Dashboard

With the [hooks](#6-claude-code-integration) installed, each tab shows a
small status area:

- **The running tool with a live timer** — e.g. `⚙ Bash · 12s` while Claude
  runs a command.
- **The last turn's duration** — how long the assistant took between your
  prompt and its stop.
- **Notifications waiting for you** — the message stays visible until you
  switch to that tab.
- **Queued prompts** — if you submitted a prompt while Claude was still
  working, Claude Code queues it; the dashboard reflects that the session is
  continuing without waiting for you.

## 9. Session Timeline

The right-hand panel (visible for the active tab) logs **what you sent** in
that tab's Claude Code sessions:

- Every **prompt you submitted** — clamped to two lines, full text on hover.
- Every **answer you picked** in Claude's multiple-choice questions.

Notices, tool activity and turn-end transitions deliberately produce no
rows — the [dashboard](#8-tab-dashboard) already owns that state. The
timeline is your input history, nothing else.

- **Click an entry** to scroll the terminal to that point; the target line
  gets a brief highlight.
- Entries whose output has scrolled out of the 5000-line history are
  **grayed out** and no longer navigable.
- A prompt submitted mid-turn is tagged **queued**; when Claude Code
  auto-submits it, the badge clears and the entry shows the exact time it
  started executing.
- The timeline **spans Claude sessions** within a tab: start a new `claude`
  in the same tab and earlier entries stay navigable via the scrollback.
- The timeline dies with the tab or a window reload — it is renderer state
  by design.

## 10. Terminal Search

`⌘F` opens the search bar for the active tab:

- Matches highlight **as you type**, across the screen and the scrollback.
- `Enter` / `⇧Enter` cycle forward / backward through matches.
- `Esc` closes the bar and returns the caret to the shell.

## 11. Keyboard Shortcuts

All tab shortcuts are defined in the native menu, so they work **even when
the terminal does not have keyboard focus**.

| Key | Action |
| --- | --- |
| `⌘T` | New tab |
| `⌘W` | Close tab (asks first if a process is still running) |
| `⌃Tab` / `⌃⇧Tab` | Next / previous tab |
| `⌘J` | Jump to the next tab waiting for input |
| `⌘1` … `⌘8` | Jump to tab 1–8 |
| `⌘9` | Jump to the last tab |
| `⌘F` | Search the active terminal (Enter / ⇧Enter cycle matches, Esc closes) |
| `⌘C` / `⌘V` / `⌘A` | Copy / paste / select all |

In the tab list, arrow keys / Home / End move between tabs.

Two terminal-level behaviors worth knowing:

- **Shift+Enter** inserts a newline in Claude Code's prompt instead of
  submitting (clitab hand-encodes it so Claude Code understands it).
- Trackpad **tap-to-drag** never selects text by accident.

## 12. Troubleshooting

**The dashboard never appears.** Test the protocol directly, without Claude:
in a clitab tab run

```bash
printf '\033]7777;{"e":"tool","tool":"Test"}\033\\'
```

The tab's status line should read `⚙ Test · 0s`. If it does, the protocol
works and the hook config is the problem — validate your settings JSON
(`jq . ~/.claude/settings.json`).

**Timer/duration works but no tool names or notice text.** jq is missing;
install it (`brew install jq`) or accept the degraded display.

**Manual printf works but hooks don't.** Check `claude --version` (hooks
need v1.0.24+), make sure you restarted Claude Code after installing the
config, and make sure Claude runs directly in the tab (not via tmux or
another wrapper — the hooks need Claude's process to own the tab's tty).

**macOS notifications never show up.** Check System Settings → Notifications
→ clitab. Remember notifications appear only while clitab is in the
background.

**Tab titles don't follow the directory.** Automatic cwd titles need a
supported shell (bash or zsh). Other shells work fine but keep whatever
title they set themselves.

**App won't open after download.** See the Gatekeeper steps in
[Installation](#2-installation-and-first-launch).

## 13. Privacy, Security and Uninstalling

- clitab runs **entirely locally**. It makes no network calls, has no
  telemetry and no account; terminal traffic never leaves your machine.
- Shell-integration files live in a per-tab directory under `$TMPDIR` and
  are deleted when the session ends.
- Release builds are ad-hoc signed, not notarized — this is why Gatekeeper
  asks twice on a fresh download (see [Installation](#2-installation-and-first-launch)).

**Uninstall:**

1. Quit clitab and delete `/Applications/clitab.app`.
2. If you installed the Claude Code hooks, remove the five clitab entries
   from `~/.claude/settings.json` (they are the `printf '\033]7777;…'`
   commands under `UserPromptSubmit` / `PreToolUse` / `PostToolUse` /
   `Stop` / `Notification` — see
   [CLAUDE_HOOKS.md](https://github.com/dongritengfei/clitab/blob/main/CLAUDE_HOOKS.md)).
3. Nothing else persists; per-tab temp files were already removed with their
   sessions.

---

[Home](https://github.com/dongritengfei/clitab/wiki) · [中文手册](https://github.com/dongritengfei/clitab/wiki/%E6%89%8B%E5%86%8C) · [Repository](https://github.com/dongritengfei/clitab)
