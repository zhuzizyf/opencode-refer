---
description: 对当前改动做深度评估，确认是否具备合并条件
---

请对当前改动做深度评估，不要只给结论。

先阅读：

- `AGENTS.md`
- !`git diff --stat`
- !`git diff -- . ':(exclude)package-lock.json' ':(exclude)pnpm-lock.yaml'`

请输出：

1. 目标达成情况
2. 主流程和边界流程检查结果
3. 调用链、数据结构或状态流风险
4. 文档、配置、测试、迁移遗漏
5. 当前验证是否足以支撑合并
6. 还不能放心合并的点

要求：

- 优先指出高风险问题
- 不要把普通 review 和深度评估混成同一层次
