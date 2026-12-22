---
title: "练习 6 - 使用 Playwright MCP 验证功能"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

本练习将配置 Playwright Model Context Protocol (MCP)服务器，并在浏览器中观察筛选功能。

## 配置 MCP

在 Copilot CLI 中连接 Playwright MCP 服务器，确认服务器已启用并可供智能体调用。

## 浏览器验证

让 Copilot 使用浏览器执行以下操作：

1. 打开 Tailspin Toys。
2. 应用筛选条件。
3. 检查结果是否符合筛选逻辑。
4. 报告可见内容、控制台或页面错误。

> [!IMPORTANT]
> MCP 浏览器观察是功能验证的补充，不应替代代码审查和项目测试。

## 总结和后续步骤

你已使用 Playwright MCP 在真实浏览器中验证筛选功能。继续 [练习 7：创建并使用 QA 智能体][next-lesson]。

[next-lesson]: ../7-qa-agent/
