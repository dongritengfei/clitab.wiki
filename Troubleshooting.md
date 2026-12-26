# Troubleshooting

[Home](https://github.com/dongritengfei/clitab/wiki) · [中文](https://github.com/dongritengfei/clitab/wiki/Troubleshooting.zh) · [Repository](https://github.com/dongritengfei/clitab)

**The dashboard never appears.** Test the protocol directly, without the
agent: in a clitab tab run

```bash
printf '\033]7777;{"e":"tool","tool":"Test"}\033\\'
```

The tab's status line should read `⚙ Test · 0s`. If it does, the protocol
works and the hook config is the problem — validate your settings JSON
(`jq . ~/.claude/settings.json` or `jq . ~/.qoder/settings.json`).

**Timer/duration works but no tool names or notice text.** jq is missing;
install it (`brew install jq`) or accept the degraded display.

**Manual printf works but hooks don't.** Check the agent version
(`claude --version` — hooks need v1.0.24+; `qodercli --version` — verified
on 1.1.65), make sure you restarted the agent after installing the config,
and make sure it runs directly in the tab (not via tmux or another wrapper
— the hooks need the agent's process to own the tab's tty:
`ps -o tty= -p <agent-pid>` must not show `??`).

**macOS notifications never show up.** Check System Settings → Notifications
→ clitab. Remember notifications appear only while clitab is in the
background.

**Tab titles don't follow the directory.** Automatic cwd titles need a
supported shell (bash or zsh). Other shells work fine but keep whatever
title they set themselves.

**Pasted images disappear after a week.** Screenshots and copied images are
cached under `~/Library/Caches/com.clitab.app/pasted-images/` and cleaned up
after 7 days; pasting the same image again reuses the cached file.

**App won't open after download.** See the Gatekeeper steps in [Getting
Started](https://github.com/dongritengfei/clitab/wiki/Getting-Started#first-launch-gatekeeper).

For protocol-level details (what each event means, how the tty transport
works), see
[AGENT_HOOKS.md](https://github.com/dongritengfei/clitab/blob/main/AGENT_HOOKS.md).
