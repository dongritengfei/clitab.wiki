# Everyday Use

[Home](https://github.com/dongritengfei/clitab/wiki) · [中文](https://github.com/dongritengfei/clitab/wiki/Everyday-Use.zh) · [Repository](https://github.com/dongritengfei/clitab)

## Managing Tabs

### Basics

- **New tab** `⌘T` — spawns your `$SHELL` in the current tab's working
  directory.
- **Close tab** `⌘W` — if a process is still running in the tab, clitab asks
  first.
- **Switch** — `⌘1`…`⌘8` jump to tabs 1–8, `⌘9` jumps to the last tab.
  With the tab list focused, arrow keys / Home / End also move between tabs.
- **Drag to reorder** — the `⌘1–9` shortcuts follow the new arrangement.
- **Click a tab, type immediately** — activating a tab moves the caret into
  its terminal; no second click needed.
- Hidden tabs stay fully alive and keep their size, so background sessions
  keep running and rendering exactly as if visible.

### Automatic tab names

The title of a tab is its **working directory**, reported automatically on
every shell prompt. When the agent (Claude Code, Qoder CLI) sets a terminal
title for its session, the tab shows the **session title** instead, and
reverts to the directory when the assistant's turn ends.

This works out of the box on bash and zsh — a lightweight shell-integration
wrapper reports the directory without typing anything into your terminal and
without touching your config. Other shells work fine but keep whatever title
they set themselves.

Tabs, sessions and scrollback survive a window reload; the [session
timeline](https://github.com/dongritengfei/clitab/wiki/Agent-Features#session-timeline)
does not. Quit and relaunch the app and the whole tab row comes back — see
[session restore](https://github.com/dongritengfei/clitab/wiki/Agent-Features#session-restore).

## Opening from Finder

Right-click a folder in Finder and choose **Services → "New clitab Tab
Here"** to open a tab in that directory. It works on:

- **Folders** — opens a tab in that folder.
- **Files** — opens a tab in the containing folder.
- **The Finder window background** — opens a tab in the window's folder.

clitab does not need to be running: if it is not, the first launch picks up
the path and opens it as the initial tab.

## Terminal Search

`⌘F` opens the search bar for the active tab:

- Matches highlight **as you type**, across the screen and the scrollback.
- `Enter` / `⇧Enter` cycle forward / backward through matches.
- `Esc` closes the bar and returns the caret to the shell.

## Clickable Links

Hover a link in the terminal — it underlines with a pointer cursor. Click to
open it:

- `http://` / `https://` URLs open in your default browser.
- Absolute paths and `~/` paths (optionally with `:line` or `:line:column`,
  and shell-escaped spaces) open in the default app — only when the path
  actually exists.
- Links stay clickable when the terminal soft-wraps them or an agent TUI
  hard-wraps them across rows; OSC 8 hyperlinks work too.

## TUI-Aware Copy

Copying from an agent TUI (Claude Code, Qoder CLI) reflows hard-wrapped
output: selecting across a paragraph the TUI wrapped at the column edge
yields the logical line instead of a newline per visual row. Real line
breaks, indentation, lists, block markers and blank lines are kept as they
are; plain shell tabs still copy verbatim line-for-line.

## Reading History While Agents Run

Scroll away from the bottom and the view stays where you left it while
output keeps streaming below. When new output arrives, a `New output ↓` pill
appears near the bottom — click it, or scroll back to the bottom, to follow
live output again. Submitting a prompt or interrupting returns to the tail
automatically. The pinned input strip (below) lets you answer while you read.

## Paste Files and Images

Pressing `⌘V` in the terminal (or the pinned input strip) resolves the
clipboard in this priority order:

- **Files and folders copied in Finder** — pasted as shell-escaped absolute
  paths. Multiple items become one space-separated line with a trailing
  space; spaces and shell metacharacters are backslash-escaped, while
  non-ASCII names stay raw.
- **Plain text** — pasted unchanged, keeping normal multi-line and bracketed
  paste behavior.
- **Images without a path** — screenshots, "Copy Image" from a browser, or
  images copied from Preview/Photos are saved as PNGs under
  `~/Library/Caches/com.clitab.app/pasted-images/` and the file's absolute
  path is pasted. Pasting the same image again reuses the existing file;
  files older than 7 days are removed at launch. Other pathless content falls
  back to normal paste behavior.

Paths are sent literally, so agent prompts show the absolute path instead of
an attachment or file mention. Paste is silent on success; if saving an image
fails, clitab shows its top error banner and pastes nothing.

## Pinned Input Strip

Scroll up to read history — a long agent question, a diff, a log — and a
mirror of the terminal's bottom rows appears pinned to the bottom of the
pane. It is a live, fully interactive view of the same screen: the agent's
input line, its Tab-completion dropdowns and your caret are all right there,
so you can read above and type below at the same time.

- **Just type** — click the strip (or press `⌘⇧B`) and type. `Enter`
  submits, `Shift+Enter` inserts a newline; Tab completion, selection and
  IME all work exactly as in the terminal.
- **Your reading position is safe** — while the strip is on, typing never
  snaps the main view back to the bottom.
- **Scrolling continues** — the wheel over the strip scrolls the history
  underneath it.
- **Auto-sizing** — the strip fits whatever is live at the bottom: just the
  input line at rest, one row taller per `Shift+Enter` newline, and the full
  height of a `/` completion menu while one is open.
- The strip disappears when you scroll back to the bottom, and stays out of
  the way in full-screen apps like vim or less.
- Turn it off completely with View ▸ **Pinned Input Strip**; `⌘⇧B` moves the
  caret between the terminal and the strip.
