---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

上下文是使用生成式 AI 的关键。[说明文件][instruction-files]可以明确项目要求、编码规范和文档标准。

在本练习中，你将：

- 了解存储库级说明和路径级说明如何影响 Copilot。
- 添加一项新的存储库级标准到 `.github/copilot-instructions.md`。

## 探索说明文件

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目概述、代码标准、脚本和存储库结构等章节。
3. 打开 `.github/instructions`，了解 Astro、Drizzle、测试等不同任务的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`，注意 `applyTo` 字段如何确定说明适用的文件。

## 添加存储库标准

在 `.github/copilot-instructions.md` 的 **Code formatting requirements** 部分添加：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

提交并合并此更改，使云智能体读取它。

## 总结和后续步骤

你已向项目添加新的存储库级标准。接下来，[将议题分配给 Copilot 云智能体][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
