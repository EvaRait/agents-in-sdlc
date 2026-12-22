---
slug: zh-cn/real-world-development/cli
title: "GitHub Copilot CLI"
description: "学习 Copilot CLI 模式、自定义、MCP 工具和拉取请求自动化，并交付两项 Tailspin Toys 更改。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** 将 GitHub Copilot 放入终端，使其成为代理式编码助手。它可以探索代码库、生成代码、运行命令并连接外部工具，让你无需切换到图形编辑器即可保持工作流畅。

本研讨会使用一个连续的 Tailspin Toys 工作流：

1. 在 GitHub Codespaces 中准备项目、安装 Copilot CLI 并熟悉环境。
2. 添加星级评分，使用浏览器审查，并手动合并第一个拉取请求。
3. 根据筛选议题在 Plan 模式中制定方案，在 Autopilot 模式中构建，并在 Interactive 模式中审查。
4. 更新存储库说明并应用到筛选工作。
5. 自定义现有 `quality-checks` 技能并运行项目检查。
6. 添加 Playwright Model Context Protocol (MCP)服务器，在浏览器中观察筛选功能。
7. 创建质量保证 (QA)自定义智能体，审查需求、覆盖率和验证证据。
8. 审查完整筛选变更，并使用 Agent Merge 合并拉取请求。
9. 探索用于上下文、模型、共享和可选云委派的斜杠命令。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 Codespace |
| [1. 安装 Copilot CLI][ex1] | 安装 | 安装并验证 Copilot CLI，然后熟悉环境 |
| [2. 添加星级评分：快速获得成果][ex2] | 首次更改 | 展示现有评分和空值回退，然后合并第一个拉取请求 |
| [3. 智能体模式：Plan 和 Autopilot][ex3] | 智能体模式 | 根据议题规划功能，使用 Autopilot 构建，并在 Interactive 模式中审查 |
| [4. 使用自定义说明指导 Copilot][ex4] | 上下文 | 探索并更新说明，然后应用到筛选工作 |
| [5. 自定义并使用 quality-checks 技能][ex5] | 可重复检查 | 探索现有技能、更改报告格式并运行检查 |
| [6. 使用 Playwright MCP 验证功能][ex6] | 浏览器观察 | 在 CLI 中配置 MCP 并观察筛选行为 |
| [7. 创建并使用 QA 智能体][ex7] | 需求和覆盖率 | 创建并选择专用智能体，收集最终验证证据 |
| [8. 创建并合并功能拉取请求][ex8] | 审查和合并 | 审查完整更改、创建拉取请求并使用 Agent Merge |
| [9. GitHub Copilot CLI 强力工具][ex9] | CLI 功能 | 探索上下文、模型、共享和可选云委派 |
| [10. 回顾和后续步骤][ex10] | 总结 | 回顾工作流、可复用的自定义和后续资源 |
| [可选：集成 Foundry][foundry] | 托管智能体 | 准备模型、部署目录型智能体并连接到网站 |

## 先决条件

参加本工作坊前，请确保已具备以下条件：

- [ ] 拥有 GitHub 账户，并已启用 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 对终端/命令行操作有基本了解
- [ ] 已安装并配置 Git

> [!TIP]
> 没有付费计划？已验证学生可通过 [GitHub Education][callout-student-plan-education] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本工作坊所用的智能体、MCP、代码审查和 Copilot CLI 功能，因此可以完整完成所有路径。

[student-plan]: https://github.com/education/students

> [!NOTE]
> 如果使用的是 Copilot Business 或 Copilot Enterprise，请确认管理员已启用 Copilot CLI。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
