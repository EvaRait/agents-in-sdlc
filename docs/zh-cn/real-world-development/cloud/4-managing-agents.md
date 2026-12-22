---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

云智能体异步且自主运行，但仍需要监控任务并在必要时调整范围。[智能体页面][agents-page]是集中监控任务的控制台。

## 审查任务

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务，包括文档更新、游戏 API 和高对比度模式。
3. 选择正在运行的任务，审查其检出代码、配置环境和执行步骤。
4. 使用右侧的拉取请求面板查看更改。

## 引导会话

在高对比度模式任务运行时，可以发送补充要求：

```plaintext
While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
```

按 <kbd>Enter</kbd>发送提示，并观察 Copilot 将新要求纳入工作流程。

> [!NOTE]
> 智能体具体执行步骤可能因任务状态和所选方案而异。

## 总结和后续步骤

你已使用智能体控制台监控任务并引导进行中的会话。继续 [练习 5：迭代 Copilot 的工作][next-lesson]。

[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[next-lesson]: ../5-iterating/
