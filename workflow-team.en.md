# Team Workflow Playbook for 3 to 10 Engineers

## Purpose

This playbook is for a small engineering team that needs a stable and scalable workflow across:

`requirements -> analysis -> coding -> testing -> deployment -> release -> iteration`

It combines:

- `GSD`
- `OpenSpec`
- `Superpowers`

And it assumes repository-level baseline guardrails for quality, security, hooks, memory, and team defaults.

## Core Rules

1. `OpenSpec` is the only specification source of truth for each active implementation change.
2. `GSD` is used for roadmap, milestone, and phase planning.
3. `Superpowers` is used for engineering execution rigor.
4. Repository-level baseline guardrails cover shared quality gates, security automation, hooks, memory, and reusable team defaults.
5. Every implementable feature, bug fix, or refactor should become an `OpenSpec` change before active execution starts.

## Tool Roles

### GSD

Use for:

- `map-codebase`
- project setup
- phase planning
- roadmap and milestone design
- large refactors and brownfield understanding

### OpenSpec

Use for:

- `/opsx:explore`
- `/opsx:propose`
- `/opsx:new`
- `/opsx:continue`
- `/opsx:ff`
- `/opsx:apply`
- `/opsx:verify`
- `/opsx:archive`

Use it for:

- change scope
- proposal
- specs
- design
- tasks
- verification scope
- archived change history

### Superpowers

Use for:

- `using-git-worktrees`
- `writing-plans`
- `test-driven-development`
- `subagent-driven-development`
- `executing-plans`
- `requesting-code-review`
- `verification-before-completion`
- `finishing-a-development-branch`
- `systematic-debugging`

## Cross-Workflow Interface Rules

- `GSD` produces planning artifacts only, not the live specification for an active change.
- Every implementable unit from `GSD` must be converted into one `OpenSpec` change before execution starts.
- `OpenSpec` is the only execution-facing formal artifact. `Superpowers` should execute against the current `OpenSpec` change, not against roadmap notes or phase plans.
- `Superpowers` does not define scope. It executes, verifies, reviews, and closes the current `OpenSpec` change.
- If repository hooks, templates, or team rules constrain file locations or formats, `OpenSpec` artifacts must conform to those repository-level conventions.

## Decision Guide

### Requirements

- Single clear feature or fix: use `OpenSpec /opsx:propose`
- Unclear requirement: use `OpenSpec /opsx:explore`
- New initiative, roadmap problem, or unfamiliar system: start with `GSD`

### Analysis

- Program and milestone analysis: use `GSD`
- Formal change analysis: use `OpenSpec`
- Security, performance, and architecture tradeoffs: use research-first analysis and repository guardrails, then capture the final decision in `OpenSpec`

### Coding

- Every meaningful change should use `Superpowers using-git-worktrees`
- If a change needs stronger decomposition, use `Superpowers writing-plans`
- If multiple independent tasks exist, use `Superpowers subagent-driven-development`
- Implementation should still follow the agreed `OpenSpec` change

### Testing

- Validate scope and behavior with `OpenSpec /opsx:verify`
- Validate quality and regression risk with `Superpowers requesting-code-review`
- Validate final completion with `Superpowers verification-before-completion`
- Prefer `Superpowers test-driven-development` for risky or core logic changes

### Deployment and Release

- Prepare branch completion with `Superpowers finishing-a-development-branch`
- Apply repository-level quality and security guardrails
- Archive the completed change with `OpenSpec /opsx:archive`

### Iteration

- New version or major initiative: start in `GSD`
- Feature-level follow-up: create a new `OpenSpec` change
- Incident response: use `OpenSpec /opsx:explore` and `Superpowers systematic-debugging`

## Default Operating Model

```text
GSD
-> roadmap and phase planning

OpenSpec
-> change contract and implementation truth

Superpowers
-> execution, testing, review, and completion

Repository baseline guardrails
-> quality, security, hooks, memory, and team defaults
```

## Default Command Flows

### Quarterly or Milestone Planning

```text
GSD discuss-phase
-> GSD plan-phase
```

### Feature Delivery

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

### Emergency Fix

```text
/opsx:explore
-> systematic-debugging
-> /opsx:propose fix-<issue>
-> /opsx:apply
-> verification-before-completion
-> finishing-a-development-branch
-> /opsx:archive
```

## Anti-Patterns

Do not:

- maintain separate live specification systems in both `GSD` and `OpenSpec`
- start major implementation directly from roadmap notes without creating an `OpenSpec` change
- skip review, verification, or branch completion on risky team changes
- treat merged code as complete before specification archive is finished
