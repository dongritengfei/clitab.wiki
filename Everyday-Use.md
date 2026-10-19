# Everyday Use

[Home](https://github.com/dongritengfei/clitab/wiki) · [中文](https://github.com/dongritengfei/clitab/wiki/Everyday-Use.zh) · [Repository](https://github.com/dongritengfei/clitab)

## Managing Tabs

### Basics

- **New tab** `⌘T` — spawns your `$SHELL` in the current tab's working
  directory.
- **Close tab** `⌘W` — if a process is still running in the tab, clitab asks
  first.
- **Switch** — `⌃Tab` / `⌃⇧Tab` cycle, `⌘1`…`⌘8` jump to tabs 1–8, `⌘9`
  jumps to the last tab. With the tab list focused, arrow keys / Home / End
  also move between tabs.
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
does not.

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
