# 项目 AI 协作规则

## 1. 项目概况

这是一个全栈 Web 单仓项目，目录职责如下：

- `apps/web`：前端页面、组件、路由、状态管理
- `apps/api`：接口、服务、数据访问、任务逻辑
- `packages/shared`：前后端共享类型、常量、工具
- `docs/plans`：较大任务的实施计划

## 2. 修改前必须做的事

开始修改前，必须先完成：

1. 阅读相关模块和依赖文件
2. 说明本次改动的影响范围
3. 说明验证方式
4. 如果任务是中等复杂度及以上，先输出计划

遇到以下情况，必须升级工作方式：

- 核心逻辑、回归修复、接口契约变化：先用 `/tdd-feature`
- 跨模块功能、需求描述抽象、设计和实现容易偏航：先用 `/triparty-alignment-check`
- 即将提测或提 PR 的中高风险改动：补做 `/deep-evaluation`

## 3. 目录级工作方式

### `apps/web`

- 先理解页面结构、路由入口、状态来源
- 不要顺手重构整个页面树
- 页面改动必须检查 loading / empty / error 态

### `apps/api`

- 先梳理请求入口、service、repository、数据结构
- 不要私自改动接口协议和数据库结构
- 服务改动必须说明回归风险

### `packages/shared`

- 改动共享类型时，必须检查前后端是否同步
- 不要把业务逻辑堆进共享包

## 4. 执行约束

- 先阅读，再修改
- 先计划，再执行
- 小步修改，避免一次性大改
- 不私自引入新依赖
- 不私自扩大改动范围
- 不私自做与当前任务无关的重构
- 核心逻辑优先采用 TDD 或先写失败验证再实现
- 有两种以上实现思路时，优先隔离实验方案，不在主工作目录反复污染

## 5. 验证要求

每次修改后至少完成：

1. 总结改动内容
2. 运行最小必要验证
3. 说明尚未验证的风险点
4. 检查是否需要补文档、测试或配置说明

高风险改动额外要求：

1. 做一次深度评估
2. 进入收尾检查
3. 输出可直接用于 PR 的总结

如果无法运行验证，必须明确说明原因。

## 6. 输出要求

每次完成任务后，输出至少包含：

- 改了什么
- 修改了哪些文件
- 做了什么验证
- 还有什么风险或待确认项

## 7. 需要先问人的情况

遇到以下情况必须先问人：

- 需求边界不清
- 需要新增依赖
- 需要大规模重构
- 需要改数据库结构或接口协议
- 需要删除较多旧代码
- 验证结果与预期不一致

## 8. 推荐命令与使用顺序

### 通用基线

默认顺序：

1. `/read-module`
2. `/plan-feature`
3. 实现
4. `/review-current-diff`
5. `/ship-check`

### 高风险功能

推荐顺序：

1. `/tdd-feature`
2. `/plan-feature`
3. 实现
4. `/triparty-alignment-check`
5. `/deep-evaluation`
6. `/finish-implementation`

### 调试类任务

推荐顺序：

1. `/read-module`
2. `/debug-issue`
3. 实现修复
4. `/review-current-diff`
5. `/ship-check`

### 前端任务

按需追加：

- `/frontend-page-check`
- `/browser-regression-check`

### 后端任务

按需追加：

- `/backend-api-check`

### 提交前

建议组合：

- `/review-current-diff`
- `/deep-evaluation`
- `/finish-implementation`
- `/pr-summary`

## 9. 项目自定义信息

- 包管理器：`pnpm`
- 前端构建：`pnpm --filter web build`
- 前端测试：`pnpm --filter web test`
- 后端构建：`pnpm --filter api build`
- 后端测试：`pnpm --filter api test`
- 全量检查：`pnpm lint && pnpm test`
