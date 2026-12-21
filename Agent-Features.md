# Agent Features

[Home](https://github.com/dongritengfei/clitab/wiki) · [中文](https://github.com/dongritengfei/clitab/wiki/Agent-Features.zh) · [Repository](https://github.com/dongritengfei/clitab)

Everything on this page works best with the agent hooks installed — set them
up once via
[Agent Setup](https://github.com/dongritengfei/clitab/wiki/Agent-Setup).
(Session restore degrades gracefully without them.)

## Attention System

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

One deliberate exception: a session that is auto-submitting a queued prompt
does not flash — it flashes when it truly waits for you.

## Tab Dashboard

Each tab shows a small status area:

- **The running tool with a live timer** — e.g. `⚙ Bash · 12s` while the
  agent runs a command.
- **The last turn's duration** — how long the assistant took between your
  prompt and its stop.
- **Notifications waiting for you** — the message stays visible until you
  switch to that tab.
- **Queued prompts** — if you submitted a prompt while Claude was still
  working, Claude Code queues it; the dashboard reflects that the session is
  continuing without waiting for you. (Claude Code only: Qoder CLI fires no
  hook for a mid-turn prompt — it feeds the text to the running turn — so
  there is nothing for the dashboard to show.)

## Session Timeline

The right-hand panel (visible for the active tab) logs **what you sent** in
that tab's agent sessions:

- Every **prompt you submitted** — clamped to two lines, full text on hover.
- Every **answer you picked** in Claude's multiple-choice questions.
- **Click an entry** to scroll the terminal to that point; the target line
  gets a brief highlight.
- Entries whose output has scrolled out of the 5000-line history are
  **grayed out** and no longer navigable.
- A prompt submitted mid-turn is tagged **queued**; when Claude Code
  auto-submits it, the badge clears and the entry shows the exact time it
  started executing. (Claude Code only — Qoder CLI fires no hook for a
  mid-turn prompt, so such a prompt cannot appear here at all.)
- The timeline **spans agent sessions** within a tab: start a new `claude`
  or `qodercli` in the same tab and earlier entries stay navigable via the
  scrollback.

## Session Restore

Quit clitab and relaunch it, and the tabs you left behind come back: same
tabs, same order, same names and working directories.

- An agent session that was **still running** when you quit resumes where it
  stopped — the active tab automatically at startup, the others on first
  click. The resumed session keeps its transcript: the timeline shows its
  earlier prompts as **History** rows, and clicking one jumps to that prompt
  in the resumed terminal (no-op if the prompt is no longer in the scrollback).
- An agent you had **launched but never prompted** comes back as a fresh
  launch of the same binary — a new session, the screen you left behind.
- Launch flags such as `--yolo` are remembered from the shell integration's
  launch signal and replayed on both resume and relaunch.
- Degradation is silent everywhere: hooks not installed ⇒ no exact resume
  (tabs come back as plain shells; agents recorded by the shell integration
  still relaunch); a transcript deleted between quit and relaunch ⇒ the
  agent relaunches fresh instead of resuming.

Exact resume needs the
[agent hooks](https://github.com/dongritengfei/clitab/wiki/Agent-Setup) —
they carry the session id. The tab layout itself and the plain relaunch work
without hooks.
