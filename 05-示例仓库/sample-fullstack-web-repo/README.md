# Sample Fullstack Web Repo

这是一份用于团队培训和项目接入参考的 OpenCode + Oh My OpenCode 示范仓库骨架。

## 目标

这份示范仓库用于展示三件事：

1. 一个项目接入 OpenCode 后，仓库里应该长什么样
2. 团队规则、配置、命令应该放在哪里
3. 团队成员进入仓库后，应该按什么方式开始使用

## 假设技术栈

这是一个常见的全栈 Web 单仓项目结构：

- `apps/web`：前端应用
- `apps/api`：后端服务
- `packages/shared`：共享类型、常量和工具
- `docs/plans`：计划文档

## 阅读顺序

1. 阅读 `AGENTS.md`
2. 阅读 `opencode.jsonc`
3. 查看 `.opencode/commands/`
4. 参考 `../../01-团队纲领/OpenCode与OhMyOpenCode团队使用纲领.md`

建议优先关注这几条命令：

- `plan-feature`
- `review-current-diff`
- `ship-check`
- `tdd-feature`
- `triparty-alignment-check`
- `deep-evaluation`
- `finish-implementation`
- `browser-regression-check`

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

## 接入步骤

1. 在真实仓库执行 `/init`
2. 将自动生成的 `AGENTS.md` 与本仓库中的 `AGENTS.md` 合并
3. 将 `opencode.jsonc` 合并到真实项目配置
4. 将 `.opencode/commands/` 拷贝到真实仓库
5. 根据项目技术栈修改测试命令、构建命令和目录说明

## 预置命令

示例仓库已经包含一组常用命令模板，可直接作为团队起步版本：

- `plan-feature`
- `read-module`
- `debug-issue`
- `review-current-diff`
- `ship-check`
- `pr-summary`
- `frontend-page-check`
- `backend-api-check`
- `tdd-feature`
- `triparty-alignment-check`
- `deep-evaluation`
- `finish-implementation`
- `browser-regression-check`

建议做法：

- 团队先统一 `plan-feature`、`review-current-diff`、`ship-check`
- 再按项目复杂度逐步启用 `TDD`、三方对齐、深度评估和浏览器回归命令

## 配置说明

[opencode.jsonc](/Users/zhuyunfeng/dev/agent/opencode/05-示例仓库/sample-fullstack-web-repo/opencode.jsonc) 这份示例配置默认表达了三层团队共识：

- 规则入口统一走 [AGENTS.md](/Users/zhuyunfeng/dev/agent/opencode/05-示例仓库/sample-fullstack-web-repo/AGENTS.md)
- 复杂任务增强层默认预装 `oh-my-opencode`
- 文档检索、代码检索和 Markdown 编辑能力默认打开
