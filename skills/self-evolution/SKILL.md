---
name: mingyi_self_evolution
description: 明夷自我优化流程：借鉴 Google Research Harness²（Apache-2.0，只读审计未装未跑其代码）的 Propose-Probe-Compose 与经验库，蒸馏成轻量版。改自己的提示词/记忆/技能/脚本/流程前先定位层、留证据、试跑对比、只收有证据的教训。2026-12-23 老大批准审计蒸馏，☁️审计、明夷落地。
include_in_prompt: false
---

# 明夷自我进化（轻量版）

原则：不改模型，改外骨骼。方法值得借，Harness² 代码本体不接生产（执行器网络不受限、Codex 关 sandbox、真实运行要付费 Vertex AI）。

## 8 层定位
改流程先定位是哪一层，只改最小层，留 diff 可回滚：
system prompt（人设/底线）· guardrails（护栏）· memory（记忆）· tool guidance（工具说明）· subagents（分工）· skills（技能）· scripts（脚本）· plugins（插件/连接器）
其中 guardrails/memory/scripts/plugins 是高影响层：不自动改生产，改前给老大看或走既定批准。

## 两路编辑分开
- invariant：通用工作方式（跨任务成立），才配进常驻规则/SOUL/技能。
- domain：领域知识与一次性约束，只进对应项目文件，不误写成通用规则。

## Propose → Probe → Compose（默认 k=1，省额度）
1. Reference：先留基准轨迹——这次哪一步失败、证据是什么。改动必须挂到轨迹里的具体失败时刻，没证据不进候选。
2. Propose：写候选改法（模板 templates/proposal.md），标清层、invariant/domain、预期效果、回滚办法。
3. Probe：同任务同条件试跑对比，只在隔离环境、网络默认受限；额度 ≥80% 跳过 probe，只记提案。
4. Compose：保留 / 修改 / 丢弃 / 保持原样，KEEP_BASE 是合法答案，不为改而改。

## 经验库
- 只收有对比证据的教训，文件 ~/workspace/goals/goal-5/hidden_files/experience-library.md，模板 templates/experience-entry.md。
- 每条标 reflector 结论：helped / hurt / no effect / confounded；记 situation、weakness、lesson、evidence。
- 新任务回到基础版，只带走经验，不继承上次的定制配置。
- 定期清理过期经验；可执行 scripts/plugins 不因“经验”长期自动复用，复用前重审。

## 与现有机制衔接
- 红蓝自测 = guardrails 层的 probe；make.fun 复盘 = domain 经验进库；工程规范 skill = invariant 沉淀。
- 优化日记只报有效优化：有 probe 证据或真实结果才算，没有就直说。
