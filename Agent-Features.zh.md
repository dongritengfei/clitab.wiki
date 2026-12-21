# Agent 功能

[首页](https://github.com/dongritengfei/clitab/wiki) · [English](https://github.com/dongritengfei/clitab/wiki/Agent-Features) · [仓库](https://github.com/dongritengfei/clitab)

本页功能在装好 agent hooks 后效果最佳 —— 先按
[Agent 配置](https://github.com/dongritengfei/clitab/wiki/Agent-Setup.zh)
完成一次性安装。(会话恢复在未安装 hooks 时也会优雅降级。)

## 注意力系统

当会话需要你(请求输入、发送通知,或任何程序响铃)时:

- 对应**标签闪烁**,在你所在的任何标签里都能看到。
- 它加入**等待队列**:Dock 角标显示等待中的标签数量,`⌘J` 跳到下一个。
- clitab **处于后台**时,每个等待的会话都会弹出一条 macOS 通知;点击
  通知直达对应标签。通知只在 clitab 处于后台时出现 —— 这是有意为之。

**在标签里打字**才会让它离开队列。只是切过去看一眼不算 —— 设计假设是:
只有你回应了,会话才算真正处理完。

一个有意的例外:正在自动提交排队 prompt 的会话不会闪烁 —— 它真正等你时
才会闪。

## 标签仪表盘

每个标签显示一块小型状态区:

- **正在运行的工具 + 实时计时** —— 例如 agent 执行命令时显示
  `⚙ Bash · 12s`。
- **上一回合耗时** —— 从你的 prompt 到助手停止之间的时长。
- **等待处理的通知** —— 消息一直显示,直到你切换到该标签。
- **排队的 prompt** —— 若你在 Claude 工作时提交了 prompt,Claude Code
  会将其排队;仪表盘会反映会话正在继续、并未等你。(仅 Claude Code:
  Qoder CLI 对回合中输入的 prompt 不触发 hook —— 文本被直接交给运行中的
  回合 —— 仪表盘无从显示。)

## 会话时间线

右侧面板(仅活动标签显示)记录你在该标签的 agent 会话中**发送的内容**:

- 每条**你提交的 prompt** —— 收敛为两行,悬停显示全文。
- 你在 Claude 多选题里**选择的每个答案**。
- **点击条目**滚动到终端对应位置,目标行短暂高亮。
- 输出已滚出 5000 行历史的条目**置灰**,不再可跳转。
- 回合中提交的 prompt 会标记**排队中**;Claude Code 自动提交后徽标
  消失,条目显示实际开始执行的时间。(仅 Claude Code —— Qoder CLI 对
  回合中输入的 prompt 不触发 hook,它完全无法出现在时间线里。)
- 时间线**跨 agent 会话**存续:在同一标签里启动新的 `claude` /
  `qodercli`,之前的条目仍可通过滚动历史跳转。

## 会话恢复

退出 clitab 再重新打开,离开时的标签会原样回来:相同的标签、顺序、名称
与工作目录。

- 退出时**仍在运行**的 agent 会话会接续到离开的位置 —— 活动标签在启动时
  自动恢复,其余标签在首次点击时恢复。接续的会话保留其 transcript:时间线
  会把它此前的 prompt 以 **History** 行展示,点击即可跳转到恢复后终端中的
  对应位置(prompt 已不在滚动历史中时无动作)。
- **已启动但从未提交 prompt** 的 agent 会重新拉起一个全新会话 —— 回到你
  离开时的界面。
- 诸如 `--yolo` 的启动参数由 shell 集成的启动信号记录,会话恢复与重新拉起
  时都会一并重放。
- 各处都静默降级:未安装 hooks ⇒ 无法精确接续(标签以普通 shell 恢复;
  shell 集成记录过的 agent 仍会重新拉起);transcript 在退出与重开之间被
  删除 ⇒ 改为重新拉起全新会话。

精确接续需要 [agent hooks](https://github.com/dongritengfei/clitab/wiki/Agent-Setup.zh)
(它们携带会话 id);标签布局本身与重新拉起不依赖 hooks。
