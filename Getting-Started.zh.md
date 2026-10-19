# 快速上手

[首页](https://github.com/dongritengfei/clitab/wiki) · [English](https://github.com/dongritengfei/clitab/wiki/Getting-Started) · [仓库](https://github.com/dongritengfei/clitab)

## clitab 是什么

clitab 是一个多标签终端,每个标签都是一个运行你自己 shell(`$SHELL`)的
**真实 PTY**。它为并行运行多个 agent CLI 会话
([Claude Code](https://claude.com/claude-code)、[Qoder CLI](https://docs.qoder.com/cli))
的人而设计:哪个会话在工作、哪个在等你输入、各自在做什么,一眼看清。

与普通终端的区别:

- 标签以**工作目录**命名,agent 会话运行时自动切换为**会话标题**。
- 会话需要你关注时,标签会**闪烁**。
- **等待队列** + Dock 角标 + `⌘J` 跳转 + macOS 通知,告诉你下一个该去
  哪个标签。
- 每个标签可以显示小型**仪表盘**(正在运行的工具、实时计时、上一回合
  耗时),以及记录你发送内容的**时间线**。

三栏(标签列表、终端、时间线)的宽度可**拖拽调整**:拖动栏间分割线,
双击复位该栏。栏宽与终端字号(`⌘=` / `⌘-` / `⌘0`)在重启后保留。

**系统要求:** macOS,Apple Silicon(M1–M4)或 Intel。两种构建均为原生,
无需 Rosetta。

## 安装

从 [Releases](https://github.com/dongritengfei/clitab/releases) 下载对应
芯片的 `.dmg` —— Apple Silicon 选 `aarch64`,Intel 选 `x64` —— 把
**clitab** 拖入 Applications。

### 首次启动:Gatekeeper

发布版本为 ad-hoc 签名但**未公证**,下载的文件带有隔离属性,因此首次
下载时 macOS Gatekeeper 会拦截两次 —— `.dmg` 一次,app 一次。都是
一次性的 **Open Anyway(仍要打开)** 点击:

1. 双击 `.dmg`;macOS 弹窗拒绝,提示文件"无法打开"。点 **OK**。
2. 打开**系统设置 → 隐私与安全性**,滚动到**安全性**一节:
   "*clitab_….dmg* 已被阻止…"旁边有 **Open Anyway** 按钮。点击并用
   密码(或 Touch ID)确认;磁盘映像随后正常挂载。
3. 把 **clitab** 拖入 Applications。首次打开 app 本身会被同样拦截:
   回到**隐私与安全性**,点击 "*clitab* 已被阻止…" 旁边的
   **Open Anyway**。仅此一次,之后正常启动。

终端捷径(跳过两次弹窗):在打开 `.dmg` **之前**清除其隔离属性,
从中拷贝的 app 就不会继承:

```bash
xattr -d com.apple.quarantine ~/Downloads/clitab_*.dmg
```

> macOS 15 Sequoia 及以后,右键 → 打开不再能绕过这种签名的 Gatekeeper
> 拦截 —— 请用上文的 **Open Anyway**。

## 快速开始

1. 启动 clitab —— 你会得到一个运行你 shell 的标签。
2. 按 `⌘T` 新建标签;它在当前标签的工作目录打开。想换目录,先 `cd`。
3. 在标签里运行 `claude`(或 `qodercli`)。会话期间标签显示会话自己的
   标题;回合结束后恢复为目录名。
4. 可选但推荐:配置 [agent
   hooks](https://github.com/dongritengfei/clitab/wiki/Agent-Setup.zh),
   启用仪表盘、会话时间线、通知与等待队列。
5. 早点熟悉 `⌘J` —— 它直接跳到下一个等待你输入的标签。

## 隐私、安全与卸载

- clitab **完全本地运行**。没有网络请求、没有遥测、没有账号;终端流量
  不离开你的机器。
- shell 集成文件位于 `$TMPDIR` 下每标签独立的目录,会话结束时删除。
- 发布版本为 ad-hoc 签名、未公证 —— 这就是首次下载时 Gatekeeper 拦截
  两次的原因(见[安装](#安装))。

**卸载:**

1. 退出 clitab,删除 `/Applications/clitab.app`。
2. 若安装过 agent hooks,从 `~/.claude/settings.json` 和/或
   `~/.qoder/settings.json` 中移除五条 clitab 条目(即
   `UserPromptSubmit` / `PreToolUse` / `PostToolUse` / `Stop` /
   `Notification` 下那些 `printf '\033]7777;…'` 命令,见
   [Agent 配置](https://github.com/dongritengfei/clitab/wiki/Agent-Setup.zh))。
3. 没有其他残留;每标签的临时文件已随会话删除。
