---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查生成的文档

打开 Copilot 创建的文档拉取请求，在 **Files changed** 中检查 TSDoc 注释、TypeScript 规范和文件注释头。

> [!NOTE]
> GitHub Copilot 默认限制外部资源访问；防火墙警告符合预期。

## 请求更改

可以在拉取请求的对话或代码行内留言，并使用 `@copilot` 标签邀请 Copilot 修改。例如，可要求：

- 在每个代码文件顶部添加说明用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 注释。
- 创建描述 Astro 应用结构的 README。

审查更新后，将草稿拉取请求标记为可审查并合并。

## 审查相关游戏功能

审查为相关游戏议题生成的拉取请求，确认页面展示同类别游戏、处理无相关游戏的情况，并通过现有测试。

## 审查可访问性功能

审查高对比度模式和浅色模式的实现，重点检查：

- 模式切换界面。
- local storage 持久化。
- 高对比度和浅色样式。
- ARIA 标签和键盘导航。
- 模式切换逻辑。

## 总结

你已完成云智能体研讨会：添加自定义说明、分配议题、使用自定义智能体、监控并引导会话，以及审查和迭代拉取请求。

[previous-lesson]: ../4-managing-agents/
