# Claude Code 源码走读

[**在线阅读 ↗**](https://lsh33lxm.github.io/minnn-learning-notes/)　·　[**下载完整离线包（ZIP）**](https://github.com/lsh33lxm/minnn-learning-notes/releases/download/learn-claude-code-2026-12-17/learn-claude-code.zip)

[![点击进入 Claude Code 交互式源码走读](preview.png)](https://lsh33lxm.github.io/minnn-learning-notes/)

从「把过期时间改成 2 小时并跑测试」这条指令出发，沿着请求流程看模型如何选择工具、检查权限和保存会话。点击流程图、正文或右栏中的文件名，就能在新标签页查看对应行。

| 想了解什么 | 从这里开始 |
| --- | --- |
| 一次请求经过哪些模块？ | [全景图](https://lsh33lxm.github.io/minnn-learning-notes/#ch00) · [启动与配置](https://lsh33lxm.github.io/minnn-learning-notes/#ch01) · [消息队列与主循环](https://lsh33lxm.github.io/minnn-learning-notes/#ch02) |
| 怎么接收模型响应、执行命令和改文件？ | [流式响应与重试](https://lsh33lxm.github.io/minnn-learning-notes/#ch03) · [工具调度与权限](https://lsh33lxm.github.io/minnn-learning-notes/#ch04) · [Edit 与 Bash](https://lsh33lxm.github.io/minnn-learning-notes/#ch05) |
| 对话太长或者中途退出怎么办？ | [上下文压缩](https://lsh33lxm.github.io/minnn-learning-notes/#ch06) · [会话恢复](https://lsh33lxm.github.io/minnn-learning-notes/#ch07) |
| 如何扩展能力、分配子任务？ | [Skill、Hook 与 MCP](https://lsh33lxm.github.io/minnn-learning-notes/#ch08) · [多 Agent 与记忆](https://lsh33lxm.github.io/minnn-learning-notes/#ch09) |

## 离线阅读

下载上方的 `learn-claude-code.zip`，完整解压后双击 **`index.html`**。请保留同级的 `reader` 和 `claude-code-main` 文件夹。浏览器会高亮目标行，也可以点「在 VS Code 打开」查看原文件。无需安装依赖或运行项目。

GitHub 自动生成的 Source code 压缩包只包含笔记仓库。完整源码和离线阅读页在上方的独立下载包中。

## 源码版本

走读对应社区项目 [Claude Code Best V5 · cbb8359](https://github.com/claude-code-best/claude-code/tree/cbb835937ade900da164eaf3df1d3bc18a2b74ec)。在线链接固定到这个版本，避免上游更新后行号错位。仅供学习研究，Claude Code 相关权利归 Anthropic 所有，详见[上游说明](https://github.com/claude-code-best/claude-code/blob/cbb835937ade900da164eaf3df1d3bc18a2b74ec/README.md#许可证)。
