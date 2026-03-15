# OpenCode 与 Oh My OpenCode 团队交付包

本手册面向团队开发场景，系统整理 `OpenCode` 与 `Oh My OpenCode` 的协作方式、实施流程、模板约定与示例材料，用于支持团队建立统一、可执行的 AI 辅助开发工作机制。

这套交付物覆盖四层内容：

- 统一认识：团队为什么这样用 AI 开发
- 统一流程：团队在真实项目里怎么推进任务
- 统一模板：团队如何把规则和命令落进仓库
- 统一示例：团队第一次接入时可以直接参考什么

另附背景材料，用于说明这套手册的方法来源和核心思路，便于团队在需要时追溯原始脉络。

## 目录说明

### [01-团队纲领](/Users/zhuyunfeng/dev/agent/opencode/01-团队纲领)

面向团队负责人、技术负责人、试点推动人。

核心文档：

- [OpenCode与OhMyOpenCode团队使用纲领.md](/Users/zhuyunfeng/dev/agent/opencode/01-团队纲领/OpenCode与OhMyOpenCode团队使用纲领.md)

用途：

- 说明 `OpenCode` 和 `Oh My OpenCode` 的分工
- 说明团队应采用的统一开发基线
- 说明推荐安装的 Skill、MCP、LSP
- 说明安装与初始化方式

### [02-落地手册](/Users/zhuyunfeng/dev/agent/opencode/02-落地手册)

面向一线开发者。

核心文档：

- [OpenCode与OhMyOpenCode团队落地操作手册.md](/Users/zhuyunfeng/dev/agent/opencode/02-落地手册/OpenCode与OhMyOpenCode团队落地操作手册.md)

用途：

- 说明第一次进入仓库应该做什么
- 说明小改动、增量功能、大专项、调试、提交前怎么做
- 说明 `TDD`、三方对齐、深度评估、收尾、`Git worktrees` 的实际用法

### [03-角色手册](/Users/zhuyunfeng/dev/agent/opencode/03-角色手册)

面向前端、后端、全栈开发者。

核心文档：

- [OpenCode前端开发操作手册.md](/Users/zhuyunfeng/dev/agent/opencode/03-角色手册/OpenCode前端开发操作手册.md)
- [OpenCode后端开发操作手册.md](/Users/zhuyunfeng/dev/agent/opencode/03-角色手册/OpenCode后端开发操作手册.md)
- [OpenCode全栈开发操作手册.md](/Users/zhuyunfeng/dev/agent/opencode/03-角色手册/OpenCode全栈开发操作手册.md)

用途：

- 按角色补充更贴近任务形态的使用方式
- 让前端、后端、全栈开发者有各自更稳定的工作流

### [04-模板](/Users/zhuyunfeng/dev/agent/opencode/04-模板)

面向需要把规范落进真实仓库的团队。

核心目录：

- [team-starter](/Users/zhuyunfeng/dev/agent/opencode/04-模板/team-starter)

用途：

- 提供可直接拷贝进项目的 `AGENTS.md`
- 提供 `opencode.jsonc.example`
- 提供一组团队常用命令模板

### [05-示例仓库](/Users/zhuyunfeng/dev/agent/opencode/05-示例仓库)

面向第一次接入 OpenCode 的团队。

核心目录：

- [sample-fullstack-web-repo](/Users/zhuyunfeng/dev/agent/opencode/05-示例仓库/sample-fullstack-web-repo)

用途：

- 展示一个全栈项目接入后的目录长什么样
- 展示规则、配置、命令应该如何组合
- 展示推荐命令顺序和配置写法

### [06-背景材料](/Users/zhuyunfeng/dev/agent/opencode/06-背景材料)

面向需要理解方法来源的人。

核心文档：

- [用好OpenCode系列整理.md](/Users/zhuyunfeng/dev/agent/opencode/06-背景材料/用好OpenCode系列整理.md)

用途：

- 整理《用好OpenCode》系列的主线脉络
- 作为整套团队手册的方法背景

## 建议阅读顺序

### 团队负责人

1. [OpenCode与OhMyOpenCode团队使用纲领.md](/Users/zhuyunfeng/dev/agent/opencode/01-团队纲领/OpenCode与OhMyOpenCode团队使用纲领.md)
2. [OpenCode与OhMyOpenCode团队落地操作手册.md](/Users/zhuyunfeng/dev/agent/opencode/02-落地手册/OpenCode与OhMyOpenCode团队落地操作手册.md)
3. [team-starter](/Users/zhuyunfeng/dev/agent/opencode/04-模板/team-starter)
4. [sample-fullstack-web-repo](/Users/zhuyunfeng/dev/agent/opencode/05-示例仓库/sample-fullstack-web-repo)

### 一线开发者

1. [OpenCode与OhMyOpenCode团队落地操作手册.md](/Users/zhuyunfeng/dev/agent/opencode/02-落地手册/OpenCode与OhMyOpenCode团队落地操作手册.md)
2. 对应角色手册
3. 项目内 `AGENTS.md`
4. 项目内 `.opencode/commands/`

### 试点项目维护者

1. [team-starter/README.md](/Users/zhuyunfeng/dev/agent/opencode/04-模板/team-starter/README.md)
2. [sample-fullstack-web-repo/README.md](/Users/zhuyunfeng/dev/agent/opencode/05-示例仓库/sample-fullstack-web-repo/README.md)
3. 项目实际落库

## 建议落地顺序

团队接入时，建议按下面顺序推进：

1. 先统一安装 `OpenCode`
2. 在试点仓库执行 `/init`
3. 合并 [team-starter](/Users/zhuyunfeng/dev/agent/opencode/04-模板/team-starter) 中的 `AGENTS.md`、`opencode.jsonc.example` 和命令模板
4. 团队先统一使用 `plan-feature`、`review-current-diff`、`ship-check`
5. 再逐步启用 `TDD`、三方对齐、深度评估、收尾和浏览器回归命令
6. 复杂任务再引入 `Oh My OpenCode`

## 适合直接下发给团队的文件

如果只准备发一批最核心材料，建议至少包含：

- [OpenCode与OhMyOpenCode团队使用纲领.md](/Users/zhuyunfeng/dev/agent/opencode/01-团队纲领/OpenCode与OhMyOpenCode团队使用纲领.md)
- [OpenCode与OhMyOpenCode团队落地操作手册.md](/Users/zhuyunfeng/dev/agent/opencode/02-落地手册/OpenCode与OhMyOpenCode团队落地操作手册.md)
- [team-starter](/Users/zhuyunfeng/dev/agent/opencode/04-模板/team-starter)
- [sample-fullstack-web-repo](/Users/zhuyunfeng/dev/agent/opencode/05-示例仓库/sample-fullstack-web-repo)
