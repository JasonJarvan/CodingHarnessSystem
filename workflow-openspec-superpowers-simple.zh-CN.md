# 面向简单明确需求的 OpenSpec + Superpowers 工作流

## 结论

对于简单且明确的需求，通常只用 `OpenSpec` 和 `Superpowers` 就足够。

前提是：

- 需求目标已经清楚
- 范围较小
- 不需要单独做路线图规划
- 不需要复杂的前期调研或多阶段拆解

在这种情况下，没有必要引入 `GSD`，也不一定需要把仓库级基线约束单独当成主流程的一部分。

## 适用场景

这套工作流适合：

- 小功能开发
- 明确的 bugfix
- 局部重构
- 小范围体验优化
- 已知方案的实现任务

这套工作流不适合：

- 需求仍然模糊
- 要先做架构权衡
- 需要里程碑和阶段规划
- 涉及多团队协调
- 对现有系统理解不足

## 工具职责分工

### OpenSpec

负责定义做什么。

适合承担：

- 明确变更范围
- 生成 proposal、specs、design、tasks
- 作为本次变更的唯一规格事实源
- 验证实现是否符合既定变更
- 完成后归档变更

核心命令：

- `/opsx:propose`
- `/opsx:apply`
- `/opsx:verify`
- `/opsx:archive`

如果你启用了扩展工作流，也可以使用：

- `/opsx:new`
- `/opsx:continue`
- `/opsx:ff`

### Superpowers

负责把事情做对。

适合承担：

- 工作树隔离
- 工程化任务拆解
- 测试先行
- 代码审查
- 完成前验证
- 分支收尾
- 故障排查

核心技能：

- `using-git-worktrees`
- `writing-plans`
- `test-driven-development`
- `requesting-code-review`
- `verification-before-completion`
- `finishing-a-development-branch`
- `systematic-debugging`

## 最小默认工作流

如果需求很小，而且你对改动很有把握，最小流程可以是：

```text
/opsx:propose
-> /opsx:apply
-> /opsx:verify
-> /opsx:archive
```

这适合：

- UI 文案调整
- 已知位置的小 bug 修复
- 小型配置改动
- 低风险的小功能

## 推荐默认工作流

如果虽然需求简单，但你仍然希望保持稳定的工程纪律，推荐使用这条流程：

```text
/opsx:propose
-> using-git-worktrees
-> /opsx:apply
-> requesting-code-review
-> /opsx:verify
-> finishing-a-development-branch
-> /opsx:archive
```

这条流程的含义是：

1. 用 `OpenSpec` 固化这次变更的范围和任务。
2. 用 `Superpowers` 建独立工作树，避免污染主分支。
3. 按 `OpenSpec` 的任务执行实现。
4. 在合并前做一次工程视角的代码审查。
5. 用 `OpenSpec` 检查实现是否真的符合规格。
6. 用 `Superpowers` 收尾分支、准备合并。
7. 用 `OpenSpec` 归档本次变更。

## 严谨版本

如果需求虽然明确，但代码影响面略大，建议加入测试先行和最终验证：

```text
/opsx:propose
-> using-git-worktrees
-> writing-plans
-> test-driven-development
-> /opsx:apply
-> requesting-code-review
-> verification-before-completion
-> /opsx:verify
-> finishing-a-development-branch
-> /opsx:archive
```

这适合：

- 涉及核心业务逻辑的小功能
- 容易引发回归的修复
- 多文件改动但目标明确的任务

## 如何选择

### 使用最小流程

适合满足以下条件的任务：

- 一个变更就能说清楚
- 不需要细化计划
- 风险低
- 可快速回滚
- 不改核心逻辑

### 使用推荐默认工作流

适合满足以下条件的任务：

- 需求清晰
- 改动不大但需要基本质量保证
- 希望保留 review、verify、archive 的完整闭环

### 使用严谨版本

适合满足以下条件的任务：

- 虽然需求清楚，但实现有一定技术风险
- 涉及状态管理、数据流、权限、核心分支逻辑
- 你不希望只靠人工目测判断

## 一句话选择规则

- 明确且很小：直接 `OpenSpec` 最小流
- 明确但要稳：`OpenSpec + Superpowers` 推荐流
- 明确但有风险：`OpenSpec + Superpowers` 严谨流

## 反模式

不要：

- 在需求已经很简单的情况下再引入 `GSD` 做重型规划
- 只写代码，不做 `OpenSpec /opsx:verify`
- 合并代码后不做 `OpenSpec /opsx:archive`
- 对有风险的小任务省掉 `Superpowers` 的 review 和 completion

## 推荐结论

对于简单且明确的需求，`OpenSpec + Superpowers` 是一套足够强、又不过度复杂的组合。

简化理解：

- `OpenSpec` 负责定义和验收
- `Superpowers` 负责执行和质量

如果后续需求复杂度上升，再额外引入 `GSD` 或更强的仓库级基线约束即可。
