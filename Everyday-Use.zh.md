# 日常使用

[首页](https://github.com/dongritengfei/clitab/wiki) · [English](https://github.com/dongritengfei/clitab/wiki/Everyday-Use) · [仓库](https://github.com/dongritengfei/clitab)

## 标签管理

### 基本操作

- **新建标签** `⌘T` —— 在当前标签的工作目录启动你的 `$SHELL`。
- **关闭标签** `⌘W` —— 若标签里还有进程在运行,clitab 会先询问。
- **切换** —— `⌃Tab` / `⌃⇧Tab` 循环,`⌘1`…`⌘8` 跳到第 1–8 个标签,
  `⌘9` 跳到最后一个。焦点在标签列表上时,方向键 / Home / End 也可移动。
- **拖拽排序** —— `⌘1–9` 快捷键跟随新顺序。
- **点击标签,立即输入** —— 激活标签会把光标移进它的终端,无需二次点击。
- 隐藏标签保持完全存活并保留尺寸,后台会话照常运行、照常渲染。

### 自动标签名

标签标题是它的**工作目录**,由 shell 集成在每次提示符时自动上报。当
agent(Claude Code / Qoder CLI)为会话设置终端标题后,标签改显示**会话
标题**,并在助手回合结束时恢复为目录名。

bash 与 zsh 开箱即用:一个轻量的 shell 集成包装自动上报目录,不往终端里
输入任何内容,也不改动你的配置。其他 shell 照常可用,只是标题保留它们
自己设置的内容。

标签、会话与滚动历史在窗口重载后保留;[会话时间线](https://github.com/dongritengfei/clitab/wiki/Agent-Features.zh#会话时间线)不保留。

## 从 Finder 打开

在 Finder 中右键文件夹,选择**服务 → "New clitab Tab Here"**,即可在
该目录打开一个标签。支持:

- **文件夹** —— 在该文件夹打开标签。
- **文件** —— 在文件所在目录打开标签。
- **Finder 窗口背景** —— 在窗口的文件夹打开标签。

clitab 不需要处于运行状态:未运行时,首次启动会接住该路径并作为初始
标签打开。

## 终端搜索

`⌘F` 为活动标签打开搜索栏:

- **边输入边高亮**匹配,覆盖屏幕与滚动历史。
- `Enter` / `⇧Enter` 向前 / 向后循环匹配。
- `Esc` 关闭搜索栏,把光标还给 shell。
