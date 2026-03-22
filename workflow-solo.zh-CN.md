# 个人开发者工作流手册

## 目的

这份手册面向个人开发者，用来组织一套覆盖完整软件生命周期的实用工作流：

`需求 -> 分析 -> 编码 -> 测试 -> 部署 -> 上线 -> 迭代`

它组合了以下三套体系：

- `GSD`
- `OpenSpec`
- `Superpowers`

并默认存在一层仓库级基线约束，用于承接记忆、hooks、安全和质量门禁。

## 核心规则

1. `OpenSpec` 是活跃变更的唯一规格事实源。
2. `Superpowers` 是非平凡实现任务的默认工程执行纪律层。
3. `GSD` 只在问题不清晰、项目规模较大或代码库陌生时介入。
4. 仓库级基线约束负责记忆、hooks、安全和质量门禁。
5. 同一个活跃变更，不要在 `GSD` 和 `OpenSpec` 中同时维护两套规划产物。

## 工具职责

### GSD

适合用于：

- `map-codebase`
- 项目摸底
- 大型重构
- 路线图拆解
- 多阶段规划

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

- proposal
- specs
- 设计意图
- 实施任务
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
- 如果仓库中的 hooks、模板或本地规则对文件位置或格式有约束，`OpenSpec` 产物必须遵循这些仓库级约定。

## 决策指南

### 需求阶段

- 需求清晰且范围小：用 `OpenSpec /opsx:propose`
- 需求还不清晰：用 `OpenSpec /opsx:explore`
- 新产品、陌生仓库或大型重构：先用 `GSD map-codebase` 和 `GSD discuss-phase`

### 分析阶段

- 单一变更：用 `OpenSpec`
- 路线图或里程碑规划：用 `GSD`
- 涉及架构或安全权衡：先采用 research-first 的分析方式，再把结论写回 `OpenSpec`

### 编码阶段

- 实现较直接：用 `OpenSpec /opsx:apply`
- 跨多个文件或风险较高：先用 `Superpowers using-git-worktrees`
- 如果任务拆解不够工程化：用 `Superpowers writing-plans`
- 如果任务可并行：用 `Superpowers subagent-driven-development`

### 测试阶段

- 验证是否符合规格：用 `OpenSpec /opsx:verify`
- 验证代码质量和回归风险：用 `Superpowers requesting-code-review`
- 做最终技术确认：用 `Superpowers verification-before-completion`
- 想坚持测试先行：用 `Superpowers test-driven-development`

### 部署与上线阶段

- 分支收尾和合并准备：用 `Superpowers finishing-a-development-branch`
- 安全与发布门禁：依赖仓库级基线约束
- 变更最终闭环：用 `OpenSpec /opsx:archive`

### 迭代阶段

- 新功能：创建新的 `OpenSpec` change
- 生产故障：用 `OpenSpec /opsx:explore` 加 `Superpowers systematic-debugging`
- 后续大型计划：回到 `GSD`

## 默认运行模型

```text
OpenSpec
-> 正式变更定义层

Superpowers
-> 工程化执行层

GSD
-> 面向高不确定问题和路线图工作的升级路径

仓库级基线约束
-> 记忆、hooks、安全与质量门禁
```

## 默认命令流

### 小改动

```text
/opsx:propose
-> /opsx:apply
-> /opsx:verify
-> /opsx:archive
```

### 标准功能开发

```text
/opsx:explore
-> /opsx:propose
-> using-git-worktrees
-> /opsx:apply
-> requesting-code-review
-> /opsx:verify
-> finishing-a-development-branch
-> /opsx:archive
```

### 复杂项目

```text
GSD map-codebase
-> GSD discuss-phase
-> /opsx:propose
-> writing-plans
-> test-driven-development
-> /opsx:apply
-> requesting-code-review
-> /opsx:verify
-> /opsx:archive
```

### 生产故障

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

- 对同一个活跃变更同时把 `GSD` 和 `OpenSpec` 当成双规格系统
- 对重要变更跳过 `OpenSpec /opsx:verify`
- 对高风险改动跳过 `Superpowers` 的 review 和 completion 步骤
- 在没有完成 `OpenSpec /opsx:archive` 之前就把代码合并视为真正完成
