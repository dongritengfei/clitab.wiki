# 故障排除

[首页](https://github.com/dongritengfei/clitab/wiki) · [English](https://github.com/dongritengfei/clitab/wiki/Troubleshooting) · [仓库](https://github.com/dongritengfei/clitab)

**仪表盘从不出现。** 不经过 agent 直接测试协议:在 clitab 标签里运行

```bash
printf '\033]7777;{"e":"tool","tool":"Test"}\033\\'
```

标签状态行应显示 `⚙ Test · 0s`。若显示,说明协议正常,问题在 hook
配置 —— 校验你的设置 JSON(`jq . ~/.claude/settings.json` 或
`jq . ~/.qoder/settings.json`)。

**计时/耗时正常但没有工具名或通知文本。** 缺少 jq;安装它
(`brew install jq`),或接受降级显示。

**手动 printf 有效但 hooks 无效。** 检查 agent 版本(`claude --version`
—— hooks 需要 v1.0.24+;`qodercli --version` —— 在 1.1.65 上验证),确认
装完配置后重启过 agent,并确认 agent 直接运行在标签里(不要经过 tmux 等
包装 —— hooks 需要 agent 的进程持有该标签的 tty:
`ps -o tty= -p <agent-pid>` 不能显示 `??`)。

**macOS 通知从不出现。** 检查系统设置 → 通知 → clitab。记住通知只在
clitab 处于后台时出现。

**标签标题不跟随目录。** 自动目录标题需要受支持的 shell(bash 或 zsh)。
其他 shell 照常可用,只是保留它们自己设置的标题。

**粘贴的图片过一周会消失。** 截图与复制的图片缓存在
`~/Library/Caches/com.clitab.app/pasted-images/`,7 天后会自动清理;再次
粘贴同一张图片会复用缓存文件。

**下载后 app 打不开。** 见[快速上手](https://github.com/dongritengfei/clitab/wiki/Getting-Started.zh#首次启动gatekeeper)的
Gatekeeper 步骤。

协议层细节(每类事件的含义、tty 传输原理)见
[AGENT_HOOKS.md](https://github.com/dongritengfei/clitab/blob/main/AGENT_HOOKS.md)。
