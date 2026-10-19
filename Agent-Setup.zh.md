# Agent 配置

[首页](https://github.com/dongritengfei/clitab/wiki) · [English](https://github.com/dongritengfei/clitab/wiki/Agent-Setup) · [仓库](https://github.com/dongritengfei/clitab)

**标签仪表盘**、**会话时间线**、**注意力分诊队列**和 **macOS 通知**由
agent hooks 驱动,走一个私有 OSC 7777 协议 —— 各功能的说明见
[Agent 功能](https://github.com/dongritengfei/clitab/wiki/Agent-Features.zh)。
无需任何设置,clitab 已经能从 agent 发出的转义序列中获取会话标题,并在
BEL / OSC 9 注意力信号时闪烁标签。

其他终端(iTerm2、Terminal.app)会静默忽略这些序列,所以即使你也用别的
终端,这份配置放在全局设置里也是安全的。Qoder CLI 的 hook 系统与 Claude
Code 同构,两份配置都是同样的五个 hooks;差异只有一处,见 Qoder CLI 小节
的说明。

## Claude Code

安装方式:把下面的整段提示词粘贴给运行在 clitab 标签里的 Claude Code 并
回车 —— 它会把 hooks 合并进 `~/.claude/settings.json`,保留已有内容,并
校验结果:

````text
请把 clitab 终端的 Claude Code hooks 配置合并进我的 ~/.claude/settings.json:
- 先读取现有文件(不存在则创建),保留所有已有配置;五个 hook 事件(UserPromptSubmit / PreToolUse / PostToolUse / Stop / Notification)已有条目时,把下面的条目追加进对应数组,不要覆盖;下面某条命令已存在时跳过,不要重复添加;
- 命令字符串必须逐字合并,不要改动任何转义、引号或空格;
- 完成后运行 `jq . ~/.claude/settings.json` 校验 JSON 合法(没有 jq 就用 `python3 -m json.tool`);
- 用 `command -v jq` 检查 jq;缺失时告诉我可选执行 `brew install jq`(不装也能用,仪表盘只是不显示工具名与通知文本,计时与闪烁不受影响);
- 最后提醒我重启 Claude Code,hooks 才会生效。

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

把下面的整段提示词粘贴给运行在 clitab 标签里的 Qoder CLI 并回车 —— 它会
把 hooks 合并进 `~/.qoder/settings.json`,保留已有内容,并校验结果:

````text
请把 clitab 终端的 Qoder CLI hooks 配置合并进我的 ~/.qoder/settings.json:
- 先读取现有文件(不存在则创建),保留所有已有配置;五个 hook 事件(UserPromptSubmit / PreToolUse / PostToolUse / Stop / Notification)已有条目时,把下面的条目追加进对应数组,不要覆盖;下面某条命令已存在时跳过,不要重复添加;
- 命令字符串必须逐字合并,不要改动任何转义、引号或空格;
- 完成后运行 `jq . ~/.qoder/settings.json` 校验 JSON 合法(没有 jq 就用 `python3 -m json.tool`);
- 用 `command -v jq` 检查 jq;缺失时告诉我可选执行 `brew install jq`(不装也能用,仪表盘只是不显示工具名与通知文本,计时与闪烁不受影响);
- 最后提醒我重启 Qoder CLI,hooks 才会生效。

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

Qoder 的两个专属说明:

- `Notification` 的 matcher 只放行真正"在等你"的通知类型
  (`permission_prompt` / `idle_prompt` / `elicitation_dialog`)—— Qoder
  还会发出 `auth_success` 这类无需任何人处理的通知。
- **回合中输入的 prompt 不会出现在仪表盘和时间线里。** Qoder 会把它显示为
  `Queued (press ↑ to edit)`,但不会为它触发 `UserPromptSubmit` —— 文本被
  直接交给*正在运行*的回合,而不是像 Claude Code 那样在回合结束后作为新
  回合自动提交,clitab 没有可以锚定的 hook 事件。(在 1.1.65 上验证。)

## 安装之后(两个 agent 通用)

- 配置写入后**重启 agent**(Claude Code / Qoder CLI),否则 hooks 不会
  触发。
- hooks 需要 Claude Code **v1.0.24+**(`claude --version`);Qoder CLI 在
  **1.1.65** 上验证(`qodercli --version`)。
- 推荐安装 [jq](https://jqlang.github.io/jq/)(`brew install jq`):
  工具名、通知文本、提交的 prompt 文本和时间线记录的答案都靠它。没有
  jq 时一切优雅降级 —— 回合开始/结束与闪烁照常工作,只是缺少细节文本。

---

本页是安装提示词的唯一正本 —— hook 命令变更时,请同步更新
`Agent-Setup.md` 与 `Agent-Setup.zh.md`(JSON 保持逐字节一致)。协议层
细节(开发者向:事件 payload、tty 传输、Qoder 限制)见
[AGENT_HOOKS.md](https://github.com/dongritengfei/clitab/blob/main/AGENT_HOOKS.md)
