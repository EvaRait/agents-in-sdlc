---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[自定义智能体][custom-agents-concept]是针对特定任务或领域定制的 Copilot AI 助手。智能体文件位于存储库的 `.github/agents` 目录中，并通过 Markdown 提供专门说明。

## 场景

Tailspin Toys 要为网站添加高对比度模式，以改善低对比度主题下的可读性。你将使用可访问性自定义智能体实现此功能。

## 审查可访问性智能体

1. 打开 `.github/agents/accessibility.md`。
2. 检查 YAML 前置元数据中的 `name` 和 `description`。
3. 审查核心职责、可访问性最佳实践、代码示例和常见陷阱。

## 创建并分配议题

1. 创建标题为 `Add high contrast mode to website` 的议题。
2. 在描述中说明需要切换高对比度模式，并将设置保存在浏览器的 local storage 中。
3. 将议题分配给 Copilot，并从自定义智能体列表中选择 **Accessibility agent**。

> [!NOTE]
> Copilot 会在后台处理任务。

## 总结和后续步骤

你已了解如何定义和使用自定义智能体。继续 [练习 4：监控和管理智能体][next-lesson]。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[next-lesson]: ../4-managing-agents/
