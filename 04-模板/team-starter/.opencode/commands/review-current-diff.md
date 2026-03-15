---
description: 评审当前 diff，检查风险与遗漏
---

请 review 当前工作区改动。

先阅读：

- `AGENTS.md`
- !`git diff --stat`
- !`git diff -- . ':(exclude)package-lock.json' ':(exclude)pnpm-lock.yaml'`

请输出：

1. 改动摘要
2. 可能的 bug 或回归风险
3. 是否存在遗漏的测试、文档或清理动作
4. 是否有超出任务范围的改动

优先指出高风险问题，不要只做表面总结。
