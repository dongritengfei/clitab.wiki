# Getting Started

[Home](https://github.com/dongritengfei/clitab/wiki) · [中文](https://github.com/dongritengfei/clitab/wiki/Getting-Started.zh) · [Repository](https://github.com/dongritengfei/clitab)

## What is clitab

clitab is a tabbed terminal where every tab is a **real PTY running your own
shell** (`$SHELL`). It is designed for people who run several agent CLI
sessions — [Claude Code](https://claude.com/claude-code),
[Qoder CLI](https://docs.qoder.com/cli) — in parallel and want to see, at a
glance, which session is working, which one is waiting for input, and what
each of them is doing.

What makes it different from a generic terminal:

- Tabs are **named after their working directory**, and switch to the agent
  session's title while a session runs.
- Tabs **flash** when a session needs your attention.
- A **waiting queue** with a Dock badge, `⌘J` jump shortcut and macOS
  notifications tells you which tab to visit next.
- Each tab can show a small **dashboard** (running tool, live timer, last
  turn's duration) and a **timeline** of everything you sent to the agent.

The three columns — tab list, terminal, timeline — are **resizable**: drag a
divider to adjust, double-click it to reset that column. Column widths and the
terminal font size (`⌘=` / `⌘-` / `⌘0`) are remembered between launches.

**System requirements:** macOS on Apple Silicon (M1–M4) or Intel. Both builds
are native; nothing needs Rosetta.

## Installation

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

## Quick Start

1. Launch clitab — you get one tab running your shell.
2. Press `⌘T` for a new tab; it opens in the current tab's working
   directory. `cd` somewhere else first if you want a different one.
3. Run `claude` (or `qodercli`) in a tab. While the session runs, the tab
   shows the session's own title; it reverts to the directory name when the
   turn ends.
4. Optional, recommended: set up the [agent
   hooks](https://github.com/dongritengfei/clitab/wiki/Agent-Setup) to enable
   the dashboard, the session timeline, notifications and the waiting queue.
5. Learn `⌘J` early — it jumps straight to the next tab waiting for your
   input.

## Privacy, Security and Uninstalling

- clitab runs **entirely locally**. It makes no network calls, has no
  telemetry and no account; terminal traffic never leaves your machine.
- Shell-integration files live in a per-tab directory under `$TMPDIR` and
  are deleted when the session ends.
- Release builds are ad-hoc signed, not notarized — this is why Gatekeeper
  asks twice on a fresh download (see [Installation](#installation)).

**Uninstall:**

1. Quit clitab and delete `/Applications/clitab.app`.
2. If you installed the agent hooks, remove the five clitab entries from
   `~/.claude/settings.json` and/or `~/.qoder/settings.json` (they are the
   `printf '\033]7777;…'` commands under `UserPromptSubmit` / `PreToolUse` /
   `PostToolUse` / `Stop` / `Notification` — see
   [Agent Setup](https://github.com/dongritengfei/clitab/wiki/Agent-Setup)).
3. Nothing else persists; per-tab temp files were already removed with their
   sessions.
