---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

GitHub Copilot 云智能体可以在后台执行更新代码、添加功能等任务。完成后，它会创建草稿拉取请求供开发者审查。

## 场景

本练习将处理两项任务：为导出的函数补充 TSDoc 注释，以及在游戏详情页中展示相关游戏。

## 分配议题

1. 在 GitHub 存储库中选择 **Issues**，再选择 **New issue**。
2. 创建标题为 `Code lacks documentation` 的议题，说明需要为函数和方法添加有助于理解行为的 TSDoc 注释。
3. 在右侧选择 **Assign to Copilot**。

![将 Copilot 分配到议题](../../../_images/shared-assign-copilot.png)

4. 再创建标题为 `Show related games on the game details page` 的议题，并说明：
   - 在 `src/lib/` 中添加数据访问辅助函数。
   - 在游戏详情页展示“Related games”部分。
   - 处理没有相关游戏的情况。
   - 为辅助函数添加单元测试。

## 监控工作

将议题分配给 Copilot 后，会创建草稿拉取请求。智能体运行时可以从会话页面查看其计划、代码探索和进度。

> [!NOTE]
> 云智能体异步运行；不会立即看到全部结果，请稍后刷新存储库页面。

## 总结和后续步骤

你已了解如何向 Copilot 云智能体分配范围明确的议题，并让智能体在后台执行。接下来继续 [练习 3：自定义智能体][next-lesson]。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
