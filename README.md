# 软件工程 AI 自动化工作流与 Harness 搭建手册

这个仓库用于记录一套面向软件工程 AI 自动化的工作流设计，以及对应的 Harness 组织方式。

它的目标不是展示某个单点工具怎么用，而是回答下面几个更实际的问题：

- 当需求清晰或模糊时，应该怎样组织 AI 协作流程
- 当你是单人开发者或 3 到 10 人团队时，流程该如何调整
- `GSD`、`OpenSpec`、`Superpowers` 各自负责什么，边界在哪里
- 如何把“规划、规格、实现、验证、归档”串成一个稳定闭环

这个仓库本质上是一个工作流知识库，不是一个给 Codex CLI 或 Claude Code 直接加载仓库级指令的项目根目录。

## 这套系统由什么组成

这套工作流默认由四层组成：

- `GSD`
  负责高不确定问题、路线图、阶段规划、陌生代码库摸底和大型拆解。
- `OpenSpec`
  负责把一个活跃变更沉淀成正式 change，是实现阶段唯一的规格事实源。
- `Superpowers`
  负责工程执行纪律，例如 worktree、任务拆解、测试先行、代码审查、完成前验证和分支收尾。
- 仓库级基线约束
  负责 memory、hooks、安全、质量门禁和团队默认规则。

可以把它理解成：

```text
GSD
-> 解决“路线怎么走、问题怎么拆”

OpenSpec
-> 解决“这次变更到底做什么、怎么验收”

Superpowers
-> 解决“如何把这次变更稳妥地做出来”

仓库级基线约束
-> 解决“整个仓库有哪些长期有效的质量与安全护栏”
```

## 什么时候用哪条路径

### 需求小且明确

优先使用 `OpenSpec + Superpowers`。

适合：

- 小功能
- 明确 bugfix
- 局部重构
- 已知方案的实现任务

典型思路：

```text
/opsx:propose
-> /opsx:apply
-> /opsx:verify
-> /opsx:archive
```

如果希望工程纪律更稳一些，再补上 `using-git-worktrees`、`requesting-code-review`、`finishing-a-development-branch`。

### 需求模糊但仍是单人推进

仍然以 `OpenSpec + Superpowers` 为主，但重点从“直接实现”改成“先收敛问题，再进入实现”。

适合：

- 目标已知但方案不清楚
- 需要边探索边澄清
- 不希望因为过早编码导致返工

典型思路：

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

### 新项目、陌生系统、路线图或大规模重构

先引入 `GSD`，等每个可实施单元收敛后，再转成单独的 `OpenSpec` change 进入执行。

适合：

- 新产品启动
- 里程碑或阶段规划
- 大型重构
- 陌生代码库理解
- 多阶段任务拆解

原则是：

- `GSD` 负责规划，不直接作为活跃变更的在线规格
- 每个进入实施的单元，都应该先落成一个 `OpenSpec` change
- `Superpowers` 只围绕当前 change 执行，不直接依据路线图笔记开工

## 文档导航

### 中文文档

- [workflow-solo.zh-CN.md](/home/shenzhou/Codes/CodingAgentHarnessSystem/workflow-solo.zh-CN.md)
  单人开发者总工作流手册，适合建立完整生命周期的默认心智模型。
- [workflow-team.zh-CN.md](/home/shenzhou/Codes/CodingAgentHarnessSystem/workflow-team.zh-CN.md)
  3 到 10 人团队工作流手册，强调团队协作、质量门禁和共享规则。
- [workflow-openspec-superpowers-simple.zh-CN.md](/home/shenzhou/Codes/CodingAgentHarnessSystem/workflow-openspec-superpowers-simple.zh-CN.md)
  面向简单明确需求的工作流，适合小改动、小功能和低风险修复。
- [workflow-openspec-superpowers-vague.zh-CN.md](/home/shenzhou/Codes/CodingAgentHarnessSystem/workflow-openspec-superpowers-vague.zh-CN.md)
  面向单人开发且需求模糊场景的工作流，强调 `explore`、`brainstorming` 和逐步收敛。

### 英文文档

- [workflow-solo.en.md](/home/shenzhou/Codes/CodingAgentHarnessSystem/workflow-solo.en.md)
- [workflow-team.en.md](/home/shenzhou/Codes/CodingAgentHarnessSystem/workflow-team.en.md)

英文内容当前主要覆盖单人开发与团队两类基础手册。

## 推荐阅读顺序

如果你是第一次看这个仓库，建议按下面顺序阅读：

1. 先读 [workflow-solo.zh-CN.md](/home/shenzhou/Codes/CodingAgentHarnessSystem/workflow-solo.zh-CN.md)，理解这套系统的基础分层和默认命令流。
2. 如果你关注团队协作，再读 [workflow-team.zh-CN.md](/home/shenzhou/Codes/CodingAgentHarnessSystem/workflow-team.zh-CN.md)。
3. 如果你想快速落地简单场景，读 [workflow-openspec-superpowers-simple.zh-CN.md](/home/shenzhou/Codes/CodingAgentHarnessSystem/workflow-openspec-superpowers-simple.zh-CN.md)。
4. 如果你的需求还不清晰，读 [workflow-openspec-superpowers-vague.zh-CN.md](/home/shenzhou/Codes/CodingAgentHarnessSystem/workflow-openspec-superpowers-vague.zh-CN.md)。

## 使用原则

- `OpenSpec` 是活跃变更的唯一规格事实源。
- 不要对同一个活跃变更同时维护 `GSD` 和 `OpenSpec` 两套在线规格。
- `Superpowers` 负责执行纪律，不负责替代 `OpenSpec` 定义范围。
- 对重要变更，不要跳过 `verify`、review 和完成前验证。
- 代码合并不等于工作真正完成，归档同样是闭环的一部分。

## 仓库定位与命名说明

这个目录当前是工作流与 Harness 设计知识库，因此文档名保持中性命名。

除非你未来明确希望把这里变成某个真实项目的工作根目录，否则不要直接把这些文档重命名为 `AGENTS.md`、`CLAUDE.md` 或其他会被代理工具自动加载的仓库级指令文件。

## 仓库结构

```text
README.md
workflow-solo.zh-CN.md
workflow-team.zh-CN.md
workflow-openspec-superpowers-simple.zh-CN.md
workflow-openspec-superpowers-vague.zh-CN.md
workflow-solo.en.md
workflow-team.en.md
old_workflow/
```
