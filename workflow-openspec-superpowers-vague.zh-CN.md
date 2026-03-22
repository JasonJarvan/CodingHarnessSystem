# 面向单人开发且需求模糊场景的 OpenSpec + Superpowers 工作流

## 结论

对于单人开发、且需求还不够清晰的任务，`OpenSpec + Superpowers` 依然够用，但流程重点要从“直接实现”改成“先澄清，再实现”。

核心原则：

- 先把问题空间走通，再写实现代码
- 先固定边界和验收，再追求速度
- 每次只推进一个最小可验证增量

在这种场景下，最危险的不是写得慢，而是“需求没收敛就开始堆实现”。

## 适用场景

这套工作流适合：

- 你一个人推进端到端交付
- 用户诉求是方向性的，不是可直接编码的任务单
- 目标已知但路径未知
- 需要边做边澄清边验证
- 允许用小步试错换确定性

这套工作流不适合：

- 需求已经非常明确且范围极小
- 只改一两行且无需额外探索
- 多团队协同且需要正式项目管理流程
- 已有固定模板可直接复用

## 工具职责分工

### OpenSpec

负责“把模糊需求收敛成可执行变更”。

适合承担：

- 用 `/opsx:explore` 梳理问题空间、目标、约束、未知项
- 用 `/opsx:propose` 固化候选方案、边界、验收标准
- 用 `/opsx:apply` 按收敛后的任务执行落地
- 用 `/opsx:verify` 确认实现与规格一致
- 用 `/opsx:archive` 形成可追溯闭环

核心命令：

- `/opsx:explore`
- `/opsx:propose`
- `/opsx:apply`
- `/opsx:verify`
- `/opsx:archive`

### Superpowers

负责“在单人开发约束下保持工程纪律，避免个人认知偏差”。

适合承担：

- 通过 `brainstorming` 把模糊诉求转成结构化设计
- 用 `writing-plans` 把探索结论转成可执行任务序列
- 用 `test-driven-development` 约束实现边界，防止过度开发
- 用 `requesting-code-review` 做自我实现的外部视角审查
- 用 `verification-before-completion` 做完成前证据化确认
- 用 `finishing-a-development-branch` 收尾分支并准备合并
- 用 `systematic-debugging` 处理探索期和实现期出现的不确定故障

核心技能：

- `brainstorming`
- `using-git-worktrees`
- `writing-plans`
- `test-driven-development`
- `requesting-code-review`
- `verification-before-completion`
- `finishing-a-development-branch`
- `systematic-debugging`

## 推荐默认工作流（模糊需求版）

如果你是单人开发，且需求尚未完全明确，推荐默认流如下：

```text
/opsx:explore
-> brainstorming
-> /opsx:propose
-> using-git-worktrees
-> writing-plans
-> /opsx:apply
-> requesting-code-review
-> /opsx:verify
-> finishing-a-development-branch
-> /opsx:archive
```

这条流程的含义是：

1. 先探索，不急着给唯一方案。
2. 用结构化讨论把目标、约束、成功标准说清楚。
3. 把探索结果固化成可执行变更，而不是停留在口头共识。
4. 在隔离环境中开发，降低试错成本。
5. 把任务拆成小步验证，避免一次性大改。
6. 先实现最小可验证版本，再迭代扩展。
7. 引入审查和验证，防止单人开发时的自我确认偏差。
8. 完成后做收尾与归档，保证后续可维护性。

## 强探索版本（高不确定性）

当你面对的是“目标模糊 + 方案多解 + 风险未知”的任务，建议采用更稳的流程：

```text
/opsx:explore
-> brainstorming
-> /opsx:propose (候选方案 A/B/C)
-> writing-plans
-> test-driven-development
-> /opsx:apply (先最小实现)
-> /opsx:verify
-> /opsx:explore (基于反馈二次收敛)
-> /opsx:propose (更新规格)
-> /opsx:apply (补齐实现)
-> requesting-code-review
-> verification-before-completion
-> finishing-a-development-branch
-> /opsx:archive
```

这适合：

- 你无法一次性定义完整验收标准
- 需要通过原型或小步上线来反向澄清需求
- 同一个目标存在多种实现路径，且代价差异较大

## 什么时候可以从探索切到实现

满足以下条件后，再进入大规模编码：

- 目标用户与使用场景已明确
- 这次只做什么、不做什么已写入规格
- 最小可交付结果（MVP）可被一句话描述
- 至少有 3-5 条可验证验收标准
- 已识别主要风险并给出回退策略

如果以上任一项仍不明确，优先继续 `/opsx:explore`，而不是继续写代码。

## 单人开发场景的防跑偏机制

为降低单人开发常见风险，建议固定三条机制：

- 时间盒：每轮探索或实现设置 30-90 分钟上限，超时即复盘
- 假设清单：把“我认为”改成“可验证假设”，逐条确认
- 验收清单：每次提交前都对照 `/opsx:verify` 标准逐项打勾

## 如何选择

### 使用推荐默认工作流

适合满足以下条件的任务：

- 需求有方向，但细节不完整
- 你希望控制风险，同时维持交付速度
- 改动中等，不希望重复返工

### 使用强探索版本

适合满足以下条件的任务：

- 问题定义本身仍在变化
- 需要边做边验证，可能多轮收敛
- 你担心早做实现会导致大面积重写

## 一句话选择规则

- 模糊但可收敛：用推荐默认工作流
- 模糊且高不确定：用强探索版本并允许多轮 explore/propose

## 反模式

不要：

- 在需求模糊时直接跳过 `/opsx:explore`
- 还没收敛边界就进入大规模实现
- 把“个人判断”当成“规格事实”而不落到 `OpenSpec`
- 省略 `/opsx:verify` 和 `/opsx:archive`，导致结果不可追溯
- 在高不确定任务中一次性做完所有实现，不留反馈节点

## 推荐结论

对于单人开发且需求模糊的任务，最佳策略不是“更快写完”，而是“更快收敛正确问题”。

简化理解：

- `OpenSpec` 负责把模糊问题变成清晰变更
- `Superpowers` 负责让单人执行仍具备团队级工程纪律

先收敛，再实现；小步验证，持续归档。这就是单人高不确定场景下最稳的交付方式。
