# Team Starter 使用说明

这套模板用于为项目建立 OpenCode 团队基线。

接入顺序：

1. 在目标仓库执行 `/init`
2. 打开自动生成的 `AGENTS.md`
3. 将本目录的 `AGENTS.md` 中缺失的团队规则合并进去
4. 将 `.opencode/commands/` 复制到目标仓库

推荐目标结构：

```text
AGENTS.md
.opencode/
  commands/
```

这套模板默认提供三条命令：

- `plan-feature`
- `review-current-diff`
- `ship-check`

建议先从这三条开始，不要一开始堆很多命令。

扩展模板还包括：

- `opencode.jsonc.example`
- `read-module`
- `debug-issue`
- `pr-summary`
- `frontend-page-check`
- `tdd-feature`
- `triparty-alignment-check`
- `deep-evaluation`
- `finish-implementation`
- `browser-regression-check`

其中新增的进阶命令适合以下场景：

- `tdd-feature`：核心逻辑、回归修复、接口契约变化
- `triparty-alignment-check`：计划、设计、代码对齐检查
- `deep-evaluation`：中高风险改动提测或提 PR 前
- `finish-implementation`：收尾清理、文档同步、交付总结
- `browser-regression-check`：前端主流程和边界状态回归

## 推荐使用顺序

不同任务建议按下面的顺序启用命令，而不是每次临时拼 prompt。

### 小任务

1. `read-module`
2. `plan-feature`
3. 实现
4. `review-current-diff`
5. `ship-check`

### 高风险功能

1. `tdd-feature`
2. `plan-feature`
3. 实现
4. `triparty-alignment-check`
5. `deep-evaluation`
6. `finish-implementation`

### 前端页面或交互任务

在对应开发流程基础上，追加：

- `frontend-page-check`
- `browser-regression-check`

### 提交前

统一执行：

- `review-current-diff`
- `deep-evaluation`
- `finish-implementation`
- `pr-summary`

## 配置说明

[opencode.jsonc.example](/Users/zhuyunfeng/dev/agent/opencode/04-模板/team-starter/opencode.jsonc.example) 这份模板配置默认表达了三层团队共识：

- 规则入口统一走 [AGENTS.md](/Users/zhuyunfeng/dev/agent/opencode/04-模板/team-starter/AGENTS.md)
- 复杂任务增强层默认预装 `oh-my-opencode`
- 文档检索、代码检索和 Markdown 编辑能力默认打开

角色化手册：

- `../../03-角色手册/OpenCode前端开发操作手册.md`
- `../../03-角色手册/OpenCode后端开发操作手册.md`
- `../../03-角色手册/OpenCode全栈开发操作手册.md`
