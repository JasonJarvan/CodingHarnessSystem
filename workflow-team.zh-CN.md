# 三到十人团队工作流手册

## 目的

这份手册面向 3 到 10 人的软件团队，用来建立一套稳定、可扩展的完整生命周期工作流：

`需求 -> 分析 -> 编码 -> 测试 -> 部署 -> 上线 -> 迭代`

它组合了以下三套体系：

- `GSD`
- `OpenSpec`
- `Superpowers`

并默认存在一层仓库级基线约束，用于承接质量、安全、hooks、记忆和团队默认规则。

## 核心规则

1. `OpenSpec` 是每个活跃实现变更的唯一规格事实源。
2. `GSD` 负责路线图、里程碑和阶段规划。
3. `Superpowers` 负责工程执行纪律。
4. 仓库级基线约束负责共享质量门禁、安全自动化、hooks、记忆和可复用团队默认规则。
5. 每个真正进入实施阶段的 feature、bugfix 或 refactor，都应该先落成一个 `OpenSpec` change。

## 工具职责

### GSD

适合用于：

- `map-codebase`
- 项目启动
- 阶段规划
- 路线图和里程碑设计
- 大型重构与存量系统理解

### OpenSpec

适合用于：

- `/opsx:explore`
- `/opsx:propose`
- `/opsx:new`
- `/opsx:continue`
- `/opsx:ff`
- `/opsx:apply`
- `/opsx:verify`
- `/opsx:archive`

它负责沉淀：

- 变更范围
- proposal
- specs
- design
- tasks
- 验证范围
- 归档后的变更历史

### Superpowers

适合用于：

- `using-git-worktrees`
- `writing-plans`
- `test-driven-development`
- `subagent-driven-development`
- `executing-plans`
- `requesting-code-review`
- `verification-before-completion`
- `finishing-a-development-branch`
- `systematic-debugging`

## 跨工作流接口约定

- `GSD` 只产出规划类工件，不作为活跃变更的在线规格来源。
- 来自 `GSD` 的每个可实施单元，在进入执行前都必须先转换成一个 `OpenSpec` change。
- `OpenSpec` 是唯一面向执行的正式工件；`Superpowers` 只能围绕当前 `OpenSpec` change 开展执行，而不能直接依据路线图笔记或阶段规划实施。
- `Superpowers` 不负责定义范围，只负责执行、验证、评审并收尾当前的 `OpenSpec` change。
- 如果仓库中的 hooks、模板或团队规则对文件位置或格式有约束，`OpenSpec` 产物必须遵循这些仓库级约定。

## 决策指南

### 需求阶段

- 单个明确功能或修复：用 `OpenSpec /opsx:propose`
- 需求不清晰：用 `OpenSpec /opsx:explore`
- 新计划、路线图问题或陌生系统：先用 `GSD`

### 分析阶段

- 项目群、版本或里程碑分析：用 `GSD`
- 正式变更分析：用 `OpenSpec`
- 涉及安全、性能、架构权衡：采用 research-first 的分析方式，并把最终结论写入 `OpenSpec`

### 编码阶段

- 每个重要变更都应先使用 `Superpowers using-git-worktrees`
- 如果变更需要更细的工程拆解：用 `Superpowers writing-plans`
- 如果存在多个可独立推进的任务：用 `Superpowers subagent-driven-development`
- 实施过程仍然必须遵循既定的 `OpenSpec` change

### 测试阶段

- 用 `OpenSpec /opsx:verify` 验证范围和行为
- 用 `Superpowers requesting-code-review` 验证质量和回归风险
- 用 `Superpowers verification-before-completion` 做最终完成确认
- 对核心逻辑或高风险改动，优先用 `Superpowers test-driven-development`

### 部署与上线阶段

- 用 `Superpowers finishing-a-development-branch` 准备收尾和合并
- 应用仓库级质量与安全护栏
- 用 `OpenSpec /opsx:archive` 完成规格归档

### 迭代阶段

- 新版本或大型计划：从 `GSD` 开始
- 单个 feature 级后续工作：创建新的 `OpenSpec` change
- 事故响应：用 `OpenSpec /opsx:explore` 和 `Superpowers systematic-debugging`

## 默认运行模型

```text
GSD
-> 路线图和阶段规划层

OpenSpec
-> 变更契约与实现事实层

Superpowers
-> 执行、测试、评审与完成层

仓库级基线约束
-> 质量、安全、hooks、记忆与团队默认规则
```

## 默认命令流

### 季度或里程碑规划

```text
GSD discuss-phase
-> GSD plan-phase
```

### 功能交付

```text
/opsx:propose
-> using-git-worktrees
-> writing-plans
-> test-driven-development
-> /opsx:apply
-> requesting-code-review
-> /opsx:verify
-> finishing-a-development-branch
-> /opsx:archive
```

### 紧急修复

```text
/opsx:explore
-> systematic-debugging
-> /opsx:propose fix-<issue>
-> /opsx:apply
-> verification-before-completion
-> finishing-a-development-branch
-> /opsx:archive
```

## 反模式

不要：

- 同时在 `GSD` 和 `OpenSpec` 中维护同一个活跃变更的两套在线规格系统
- 只拿路线图笔记就直接进入大规模实现，而不先创建 `OpenSpec` change
- 对高风险团队改动跳过 review、verification 或 branch completion
- 在没有完成规格归档前就把已合并代码视为真正完成
