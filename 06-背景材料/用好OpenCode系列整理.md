# 《用好OpenCode》系列整理

## 说明

- 本文用于整理《用好OpenCode》系列的篇目、主线脉络和关键主题。
- 内容来源包括已成功抓取的微信原文、微信文章标题和搜狗微信搜索摘要。
- 凡是写明“推测”“从摘要看”的地方，都表示该结论仍需以原文精读进一步确认。

## 系列范围

目前可确认的系列共 `17` 篇，编号覆盖：

- `零`
- `一`
- `二`
- `三`
- `四`
- `五`
- `六`
- `七`
- `八`
- `九`
- `十`
- `十一`
- `十二`
- `十三`
- `十四`
- `十五`
- `十六`

目前 `(六)` 已确认原文：

- [《用好OpenCode：SKILL大公开整合（六）》](https://mp.weixin.qq.com/s/r6UDcg6dkOWpct0Dwk2OYw)

## 系列清单

以下按发布时间排序。`关注点` 用于概括每篇的核心主题。

1. 2026-01-29 [《用好OpenCode:深入superpowers(二)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:深入superpowers(二))
   关注点：继续展开 `superpowers`，明确提到 `TDD` 和 `Git worktrees` 两个核心能力。

2. 2026-01-30 [《用好OpenCode:定制符合自己习惯的Skill(三)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:定制符合自己习惯的Skill(三))
   关注点：把通用能力变成适合自己工作流的 Skill，开始进入“个性化工程化”的阶段。

3. 2026-02-02 [《用好OpenCode:SKILL大公开(五)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:SKILL大公开(五))
   关注点：从摘要看，这篇把传统软件工程里的自查、走查、审查机制搬进 OpenCode 工作流。

4. 2026-02-03 [《用好OpenCode：SKILL大公开整合（六）》](https://mp.weixin.qq.com/s/r6UDcg6dkOWpct0Dwk2OYw)
   关注点：把 `(四)` 的“三方对齐”和 `(五)` 的“代码链审查”整合成一个更强的执行 Skill，强调 `业务流程优先`、`三方对齐`、`质量门禁`、`强制更新设计文档与清理代码`，本质上是在给“按计划执行”加上更严格的工程约束。

5. 2026-02-04 [《用好OpenCode:增量开发(七)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:增量开发(七))
   关注点：如何在已有复杂系统上做增量迭代，强调理解现有系统、拆任务和逐步落地。

6. 2026-02-04 [《用好OpenCode:从Superpowers开始(一)》](https://mp.weixin.qq.com/s/oDEMPxluIKWlfG8Y1cn60g)
   关注点：系列起手式，反对“一把梭 prompt”的 Vibe Coding，主张先计划、先约束、先把 AI 管住。

7. 2026-02-05 [《用好OpenCode:SKILL大公开(八)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:SKILL大公开(八))
   关注点：从摘要看，这篇在讲一个“超级 Skill”，偏向强制任务管理、过程约束和稳定执行。

8. 2026-02-06 [《用好OpenCode:自我提升(九)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:自我提升(九))
   关注点：从工具技巧转向人本身，讨论 AI 编程时代工程师如何提升自己的判断力与成长路径。

9. 2026-02-09 [《用好OpenCode:如何与前端协作(十)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:如何与前端协作(十))
   关注点：围绕前后端协作、接口文档或 API 对接展开，偏跨角色协同。

10. 2026-02-09 [《用好OpenCode:SKILL大公开对齐(四)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:SKILL大公开对齐(四))
   关注点：标题直接指向“对齐”，核心应该是让 AI 输出与人的标准、目标、质量预期对齐。

11. 2026-02-10 [《用好OpenCode:入门指南(零)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:入门指南(零))
    关注点：从摘要看，这篇更像安装与配置基线，涉及 `opencode.json/opencode.jsonc` 的位置与优先级。

12. 2026-02-11 [《用好OpenCode: SKILL大公开之深度评估(十一)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:%20SKILL大公开之深度评估(十一))
    关注点：在“对齐”和“审查”之后，进一步强调“深度评估”，说明系列在不断补齐质量闭环。

13. 2026-02-12 [《用好OpenCode:全量开发第一步(十二)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:全量开发第一步(十二))
    关注点：开始从增量场景转向新项目全量开发，先复盘“人类全栈专家会怎么做”。

14. 2026-02-28 [《用好OpenCode: SKILL大公开之收尾(十三)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:%20SKILL大公开之收尾(十三))
    关注点：系列补上“开发收尾”能力，说明作者不仅关注生成，更关注交付前最后一公里。

15. 2026-03-04 [《用好OpenCode:工程师思维与品味(十四)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:工程师思维与品味(十四))
    关注点：从摘要看，这篇把话题提升到工程价值观层面，强调清晰思考、谨慎设计、逐步构建、严格验证。

16. 2026-03-04 [《用好OpenCode:对比Oh My OpenCode(十五)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:对比Oh%20My%20OpenCode(十五))
    关注点：横向比较 OpenCode 和 Oh My OpenCode，帮助读者判断生态、理念和适用场景。

17. 2026-03-09 [《用好OpenCode:开发全流程简介(十六)》](https://weixin.sogou.com/weixin?type=2&ie=utf8&query=用好OpenCode:开发全流程简介(十六))
    关注点：系列阶段性收束，把前面分散的 Skill 和方法串成完整开发流程。

## 系列外补充文章

这篇不属于《用好OpenCode》编号系列，但非常像系列前的铺垫文章，值得一起看：

1. 2026-01-27 [《别折腾那些花架子 IDE 了，OpenCode 才是干活人的正解》](https://mp.weixin.qq.com/s/6y59iTkVZqZPVeY-gOUGag)
   关注点：强调 `CLI` 优先的使用方式，推荐补齐 `MCP`、`Markdown LSP`、`superpowers skill` 和浏览器自动化测试能力。它的价值不在方法论闭环，而在于给团队补了“基础环境应该怎么配”的起手式。

## 主线总结

### 1. 这不是“AI 替你写代码”，而是“你用工程纪律驾驭 AI”

系列最核心的态度，不是“把需求扔给 OpenCode”，而是：

- 先定义计划
- 先设定边界
- 先把质量标准说清楚
- 再让 AI 进入执行阶段

也就是说，作者明显在反对无约束的 `Vibe Coding`，强调“人负责设计与判断，AI负责高强度执行”。

### 2. `superpowers` 是切入点，但不是终点

从 `(一)` 和 `(二)` 看，`superpowers` 更像这个系列的起步框架。它帮助用户建立几个关键习惯：

- 用 `docs/plans` 管住上下文和计划
- 用子代理或并行思路榨干 AI 的执行力
- 用 `TDD`、`Git worktrees` 之类的工程手法降低试错成本

也就是说，`superpowers` 在这里不是一个“炫技插件”，而是一套把 AI 拉回工程秩序的方法。

### 3. 系列真正的重心，是把“Skill + 评估 + 收尾”做成闭环

从 `(三)`、`(四)`、`(五)`、`(六)`、`(八)`、`(十一)`、`(十三)` 连起来看，作者在反复强化一件事：

- Skill 不是装饰，而是把经验沉淀成可重复调用的工作单元
- 对齐不是一次性 prompt，而是持续约束输出方向
- 评估不是生成后随便看一眼，而是深度检查
- 收尾不是附属动作，而是正式交付的一部分

这说明作者理解 OpenCode 的方式，不是“聊天式辅助工具”，而是“可配置、可评审、可交付的工程代理”。

### 4. 系列覆盖了两类开发场景：增量开发和全量开发

这一点很重要，因为很多 AI 编程文章只讲“从零生成 demo”。

这个系列至少同时覆盖：

- 增量开发：在已有复杂项目上定位、理解、拆解、修改、回归
- 全量开发：从新项目的起步、规划、流程、最终串联，到形成完整方法

这比单纯展示“生成速度”更接近真实工程环境。

### 5. 作者并不只关心工具，还在讨论工程师的角色升级

`(九) 自我提升`、`(十四) 工程师思维与品味`、`(十五) 对比 Oh My OpenCode` 这几篇说明，作者关心的不只是“怎么配工具”，还包括：

- 工程师在 AI 时代最稀缺的能力是什么
- 如何保持审美、判断力和架构意识
- 不同工具生态背后的方法论差异

换句话说，这个系列不是单纯教程，更像“AI 编程时代的软件工程实践观”。

## 整体判断

如果把这套内容压缩成一句话，大概是：

> OpenCode 的正确打开方式，不是把它当写码机器人，而是把它放进一套有计划、有技能、有评估、有收尾的软件工程体系里。

再展开一点，我认为这套系列主要在回答四个问题：

1. AI 编程为什么经常失控，问题到底出在哪。
2. 如何用 `superpowers`、Skill、评估机制把失控概率降下来。
3. 如何把 OpenCode 从“会生成代码”升级成“能参与真实项目流程”。
4. 在这个过程中，工程师本人要保留哪些不可外包的能力。

## 值得重点精读的部分

如果要做详细拆解，建议优先深挖这几段：

1. `(一) + (二)`：系列的总方法论起点，决定作者如何看待 `superpowers`。
2. `(三) + (四) + (五)`：Skill 与对齐机制，是整个工作流的骨架。
3. `(十一) + (十三)`：深度评估与收尾，决定这套方法是否真的能用于生产。
4. `(七) + (十二) + (十六)`：增量开发、全量开发、全流程串联，是落地价值最高的部分。
5. `(十四) + (十五)`：工程师思维和工具比较，适合提炼成“方法论总结篇”。

## 待补充项

- 当前总结中仍有部分内容主要基于标题和摘要，尚未逐篇抽取完整段落与作者论证结构。
- 目前已确认并抓取的原文包括前置文章、第一篇和第六篇；其余篇目仍建议继续补成原始微信链接，而不是只保留搜狗检索入口。

## 一句话版结论

这套《用好OpenCode》系列，不是在教人“怎么更快生成代码”，而是在教人“怎么把 OpenCode 纳入一套真正像软件工程的开发流程”，其关键词是：`计划`、`Skill`、`对齐`、`评估`、`收尾`、`增量/全量开发`、`工程师判断力`。
