---
title: "练习 1 - 自定义说明"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

自定义说明可以让 Copilot了解项目的编码规范、结构和文档要求。

## 探索说明

1. 打开 `.github/copilot-instructions.md`。
2. 查看代码标准、脚本和存储库结构。
3. 打开 `.github/instructions`，了解适用于特定文件或任务的说明。

## 添加说明

将项目范围的规则添加到 `.github/copilot-instructions.md`，例如：

- 导出的函数需要 TSDoc 注释。
- 文件顶部需要说明用途的注释块。
- 修改前先运行相关测试。

保存并提交更改，然后继续由 Copilot 创建拉取请求。

## 下一步

继续 [练习 2：智能体模式][next-lesson]。

[next-lesson]: ../2-agent-mode/
