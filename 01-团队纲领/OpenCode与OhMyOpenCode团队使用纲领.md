# OpenCode + Oh My OpenCode 团队使用纲领

配套落地文档：

- `../02-落地手册/OpenCode与OhMyOpenCode团队落地操作手册.md`
- `../04-模板/team-starter/`

## 1. 总体介绍

`OpenCode` 适合做团队统一的 AI 编码基线，`Oh My OpenCode` 适合做复杂任务的增强层。

团队推荐的定位如下：

- `OpenCode` 负责统一工作方式：项目规则、计划、执行、共享、评审、收尾。
- `Oh My OpenCode` 负责放大复杂任务能力：多代理协同、长流程执行、深度初始化、复杂编排。

团队不建议一开始就把所有任务都交给多代理自动流。正确顺序是：

1. 先用 `OpenCode` 建立统一开发基线。
2. 再用 `Oh My OpenCode` 提升复杂任务上限。

统一基线的核心不是“让 AI 写更多代码”，而是让团队形成下面这套稳定模式：

- 先读代码，再改代码
- 先计划，再执行
- 先对齐边界，再开始实现
- 每次改动都带验证
- 评审与收尾进入正式流程

团队对 AI 的基本分工建议如下：

- 人负责：需求边界、架构决策、质量标准、是否合并、是否上线。
- AI 负责：代码阅读、方案归纳、任务拆解、批量修改、测试辅助、评审辅助、收尾检查。

在团队使用上，`OpenCode` 和 `Oh My OpenCode` 不是替代关系，而是分层关系：

- 小任务、常规增量开发：优先使用 `OpenCode`
- 大任务、长流程、复杂专项：在 `OpenCode` 基线之上使用 `Oh My OpenCode`

## 2. 团队开发规范建议流程

### 2.1 团队统一基线

每个仓库至少应包含以下内容：

```text
AGENTS.md
opencode.jsonc
.opencode/
  commands/
  skills/
```

大型仓库或 monorepo 建议进一步引入：

```text
.opencode/agents/
.opencode/plugins/
```

统一原则如下：

- `AGENTS.md` 作为项目级 AI 操作说明书，必须提交到 Git。
- `opencode.jsonc` 作为项目级团队配置，存放团队共同规则，不依赖个人本地配置。
- `.opencode/commands/` 用来沉淀团队高频命令。
- `.opencode/skills/` 用来沉淀团队可复用能力。

### 2.2 开发标准流程

#### 阶段一：进入项目

每个开发者进入仓库后，先完成三件事：

1. 阅读 `AGENTS.md`
2. 确认项目级配置与命令约定
3. 用 `Plan mode` 理解当前模块、任务边界和验证方式

不允许直接跳过项目规则开始改代码。

#### 阶段二：开始任务

所有任务默认按下面的顺序推进：

1. 理解需求与边界
2. 阅读相关代码与文档
3. 输出计划或改动方案
4. 确认影响范围与验证方式
5. 进入实现

团队不建议在以下情况下直接让 AI 开始写代码：

- 需求边界不清
- 影响范围不清
- 验证方式不清
- 设计约束不清

#### 阶段三：执行实现

执行阶段建议遵守以下规则：

- 小任务优先单线程推进，避免无意义并行
- 中等复杂度任务先按计划逐步落地
- 大任务分阶段执行，不做一次性大爆改
- 对已有系统做改动时，优先使用增量开发方式
- 涉及新项目、重构、长流程专项时，再引入 `Oh My OpenCode`

高风险改动建议额外加入两条工程约束：

- 优先采用 `TDD` 或至少“先写失败验证，再进入实现”的方式
- 涉及多个可选方案时，优先用 `Git worktrees` 隔离实验分支，不在主工作目录来回污染

#### 阶段四：验证与评审

每次改动都应至少完成下面几项：

- AI 自查本次改动是否符合目标
- 运行最小必要测试
- 检查是否影响文档、配置、迁移说明
- 复核风险点与未覆盖点

团队建议把评审动作标准化为固定命令，例如：

- `review`
- `test`
- `plan-feature`
- `ship-check`
- `read-module`

目标是让每个人调用 AI 的姿势一致，减少 prompt 漂移。

#### 阶段五：收尾与共享

以下动作建议进入正式流程，不视为可选项：

- 使用 `/share` 共享关键任务会话
- 在交接、评审、复杂问题分析时共享上下文
- 对重要改动补齐文档与说明
- 对失败案例和高质量方法沉淀为 Skill 或命令

### 2.3 任务分流建议

#### 适合只用 OpenCode 的任务

- 单文件改动
- 小 bug 修复
- 文案与配置调整
- 已经边界明确的小功能
- 日常代码阅读与模块解释

#### 适合 OpenCode + Oh My OpenCode 的任务

- 跨模块增量开发
- 大仓库复杂功能
- 新项目初始化
- 复杂重构
- 长流程自主执行任务
- 需要多角色并行研究、实现、验证的专项任务

### 2.4 大仓库建议

对于大型仓库，建议使用 `Oh My OpenCode` 的 `/init-deep` 生成分层 `AGENTS.md`。

适用场景：

- monorepo
- 多服务仓库
- 前后端混合仓库
- 大量文档与规则需要分层管理的项目

原则是：

- 根目录保留全局规则
- 子目录补充分层规则
- 不把所有约束塞进一个超长根文档

### 2.5 OpenCode 与 Oh My OpenCode 分工建议

团队建议按任务复杂度做分层，而不是按个人习惯随意切换。

| 场景 | 优先工具 | 原因 |
| --- | --- | --- |
| 单文件修改、小 bug、配置调整 | `OpenCode` | 上下文短、边界清，直接按规则推进成本最低 |
| 常规增量开发 | `OpenCode` | 重点是计划、执行、验证、收尾的一致性 |
| 跨模块但边界仍清晰的功能 | `OpenCode`，必要时局部引入 `Oh My OpenCode` | 先保持单主线，避免一开始就进入复杂编排 |
| 新项目初始化、大重构、长流程专项 | `OpenCode + Oh My OpenCode` | 需要多阶段拆解、分层规则和更强执行流 |
| 多角色并行研究、实现、验证 | `Oh My OpenCode` | 更适合多代理编排和长时执行 |

团队原则：

- 没有明确收益时，不为“更自动化”而升级到复杂编排
- 先把 `OpenCode` 基线跑稳，再扩大自动执行范围

## 3. 建议安装的 Skill 与 MCP

本节只保留团队普适性最强、收益最高的一组。

### 3.1 团队默认推荐 Skill

#### `writing-plans`

用途：

- 先写计划，再进入实现
- 适合需求不大但边界需要先澄清的任务

价值：

- 降低直接开写导致的偏航
- 把执行前的思考显性化

#### `executing-plans`

用途：

- 严格按计划执行任务
- 适合增量开发、分阶段开发

价值：

- 避免执行过程中随意漂移
- 让 AI 保持在既定边界内推进

#### `brainstorming`

用途：

- 生成候选方案
- 对比取舍

价值：

- 适合设计前期讨论
- 比直接写代码更适合早期澄清

#### `systematic-debugging`

用途：

- 系统化排查 bug
- 基于日志、堆栈、调用链定位问题

价值：

- 避免 AI 只做表面修补
- 适合线上问题和复杂回归问题

#### `using-git-worktrees`

用途：

- 并行尝试不同方案
- 隔离实验性改动

价值：

- 降低上下文污染
- 降低试错成本

#### `subagent-driven-development`

用途：

- 主代理负责拆分任务
- 子代理负责具体实现或局部分析

价值：

- 适合中大型任务
- 有助于控制上下文体积

#### `dispatching-parallel-agents`

用途：

- 并行处理多块独立工作

价值：

- 适合独立子任务较多的专项开发
- 不适合边界不清的小任务

### 3.2 团队增强推荐 Skill

下面这组更适合复杂项目或已经进入成熟阶段的团队：

#### `code-chain-review`

用途：

- 复核业务流程和分层调用链

价值：

- 适合接口链路、服务链路、页面链路检查

#### `triparty-alignment-assessment`

用途：

- 评估计划、设计、代码三方是否对齐

价值：

- 适合中高风险功能
- 适合作为正式评审前的质量门禁

#### `finish-implementation`

用途：

- 做最后的测试、清理、呈现与收尾

价值：

- 把“最后一公里”流程固定下来

#### `writing-skills`

用途：

- 把团队经验和个人高质量做法沉淀为 Skill

价值：

- 适合把优秀做法从个人经验升级为团队资产
- 适合把稳定有效的个人工作流标准化，再推广到团队

团队建议：

- 先在个人任务中验证 Skill 是否稳定有效
- 连续多次复用成功后，再沉淀到 `.opencode/skills/`
- Skill 只固化稳定动作，不把一次性的临时 prompt 包装成 Skill

### 3.3 推荐使用顺序

#### 小任务

推荐顺序：

`brainstorming` -> `writing-plans` -> 实现 -> `finish-implementation`

适用场景：

- 小 bug
- 小范围配置修改
- 单文件改动

#### 增量开发

推荐顺序：

`writing-plans` -> `executing-plans` -> `code-chain-review` -> `finish-implementation`

适用场景：

- 现有系统加功能
- 跨模块修改
- 有回归风险的迭代开发

补充要求：

- 涉及核心逻辑、修复回归、接口契约变化时，优先采用 `TDD`
- 涉及两种以上实现思路时，优先配合 `using-git-worktrees`

#### 复杂专项

推荐顺序：

`brainstorming` -> `writing-plans` -> `subagent-driven-development` / `dispatching-parallel-agents` -> `triparty-alignment-assessment` -> `finish-implementation`

适用场景：

- 大重构
- 新项目多阶段开发
- 长流程专项
- 需要多代理协作的任务

### 3.4 团队默认推荐 MCP

#### `Context7`

用途：

- 检索官方文档与最新 API 用法

价值：

- 降低 AI 生成过期 API 的概率
- 团队建议常开

#### Web Search / Exa

用途：

- 做外部资料检索与最新信息补充

价值：

- 适合技术调研、方案比对、依赖核对

#### `grep_app`

用途：

- 搜索 GitHub 上的真实代码模式

价值：

- 适合研究成熟项目做法
- 适合验证社区常见实现模式

### 3.5 按需安装的 MCP / 工具

#### 浏览器自动化

推荐用于：

- 页面回归
- 自动点击
- 截图
- 表单测试

不建议长期常驻开启，按需使用即可。

#### `chrome-devtools`

推荐用于：

- 前端页面调试
- DOM 与网络行为检查

适合前端任务，不建议所有开发者默认常开。

### 3.6 团队默认推荐 LSP

#### `Markdown LSP`

推荐理由：

- `AGENTS.md`
- 计划文档
- Skill 文档
- 团队说明文档

这些核心资产本身就是 Markdown。补齐 Markdown LSP 后，AI 在搜索、编辑、引用文档时会更稳定。

建议使用 `marksman`。

## 4. 安装方法（Linux / macOS / Windows）

### 4.1 OpenCode 安装

#### Linux

推荐安装命令：

```bash
curl -fsSL https://opencode.ai/install | bash
```

安装后执行：

```bash
opencode
```

进入项目后执行：

```bash
/init
```

团队要求：

- 执行 `/init` 后生成的 `AGENTS.md` 提交到 Git
- 项目根目录补齐 `opencode.jsonc`

#### macOS

推荐安装命令：

```bash
curl -fsSL https://opencode.ai/install | bash
```

安装后执行：

```bash
opencode
```

进入项目后执行：

```bash
/init
```

团队要求与 Linux 一致。

#### Windows

团队推荐方案：`WSL`

官方文档明确建议在 Windows 上使用 `WSL` 运行 OpenCode，以获得更好的文件系统性能、终端支持和开发工具兼容性。

推荐步骤：

1. 按 Microsoft 官方文档安装 `WSL`
2. 在 `WSL` 的 Linux 终端中安装 `OpenCode`
3. 在 `WSL` 中运行项目和 `OpenCode`

在 `WSL` 中的安装命令：

```bash
curl -fsSL https://opencode.ai/install | bash
```

进入项目后执行：

```bash
opencode
/init
```

Windows 团队使用建议：

- 代码仓库优先放在 `WSL` 文件系统中，例如 `~/code/`
- 浏览器访问或桌面端联动时，仍以 `WSL` 中运行的 OpenCode 为准
- 需要 Web 模式时，在 `WSL` 中运行 `opencode web`

### 4.2 Oh My OpenCode 安装

#### 统一推荐安装方式

```bash
bunx oh-my-opencode install
```

备选：

```bash
npx oh-my-opencode install
```

自动化安装示例：

```bash
bunx oh-my-opencode install --no-tui --claude=<yes|no|max20> --gemini=<yes|no> --copilot=<yes|no> [--openai=<yes|no>] [--opencode-go=<yes|no>] [--opencode-zen=<yes|no>] [--zai-coding-plan=<yes|no>]
```

安装完成后应确认：

```bash
opencode --version
cat ~/.config/opencode/opencode.json
```

团队要求：

- `opencode --version` 建议为 `1.0.150` 或更高
- `~/.config/opencode/opencode.json` 中应包含 `"oh-my-opencode"`

#### Linux

推荐方式：

- 已有 `Bun` 时使用 `bunx`
- 已有 `Node.js` 时使用 `npx`

安装完成后，CLI 会以独立二进制形式运行，后续日常使用不依赖 Bun/Node 运行时。

#### macOS

推荐方式与 Linux 一致：

- 优先 `bunx`
- 备选 `npx`

安装完成后，CLI 同样以独立二进制形式运行。

#### Windows

推荐方式：在 `WSL` 中安装并运行

原因：

- 团队的 `OpenCode` 基线已经建议放在 `WSL`
- `Oh My OpenCode` 作为 `OpenCode` 插件层，放在同一运行环境最稳定

推荐流程：

1. 先在 `WSL` 中安装 `OpenCode`
2. 再在 `WSL` 中执行 `bunx oh-my-opencode install` 或 `npx oh-my-opencode install`
3. 验证插件是否写入 `~/.config/opencode/opencode.json`

### 4.3 团队统一初始化动作

所有开发者完成安装后，统一执行下面的项目初始化动作：

1. 进入仓库执行 `/init`
2. 检查并提交 `AGENTS.md`
3. 补齐项目级 `opencode.jsonc`
4. 创建团队级 `.opencode/commands/`
5. 创建团队级 `.opencode/skills/`
6. 大仓库视情况执行 `/init-deep`

### 4.4 团队首批统一安装建议

团队首批落地建议统一到这一组：

- OpenCode
- Oh My OpenCode
- Context7
- Web Search / Exa
- grep_app
- Markdown LSP (`marksman`)
- 团队统一 Skill 包

可按需追加：

- 浏览器自动化工具
- `chrome-devtools`

### 4.5 配置文件位置与优先级建议

团队文档、命令、规则应尽量放在仓库内，而不是只放个人本地环境。

推荐分层：

- `AGENTS.md`：项目规则、输出要求、禁止事项
- `opencode.jsonc`：项目级配置、插件、MCP、LSP、共享指令
- `.opencode/commands/`：团队高频命令
- `.opencode/skills/`：团队沉淀的复用能力

团队使用建议：

- 项目级配置优先表达团队共识，个人本地配置只放个人偏好
- 任何会影响团队行为一致性的规则，都应进入仓库文件并纳入 Git
- `AGENTS.md` 写原则与约束，`opencode.jsonc` 写配置与连接项，不要混写
- 新仓库初始化后，先确认项目级配置是否齐全，再开始真实开发
