# Solo Developer Workflow Playbook

## Purpose

This playbook is for a solo developer who wants a practical full-lifecycle workflow across:

`requirements -> analysis -> coding -> testing -> deployment -> release -> iteration`

It combines:

- `GSD`
- `OpenSpec`
- `Superpowers`

And it assumes repository-level baseline guardrails for memory, hooks, security, and quality gates.

## Core Rules

1. `OpenSpec` is the only specification source of truth for active changes.
2. `Superpowers` is the default execution discipline for non-trivial implementation.
3. `GSD` is used only when ambiguity, project scale, or codebase unfamiliarity is high.
4. Repository-level baseline guardrails cover memory, hooks, security, and quality gates.
5. Do not keep duplicate planning artifacts for the same active change in both `GSD` and `OpenSpec`.

## Tool Roles

### GSD

Use for:

- `map-codebase`
- project discovery
- large refactors
- roadmap decomposition
- multi-phase planning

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

- proposal
- specs
- design intent
- implementation tasks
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
- If repository hooks, templates, or local rules constrain file locations or formats, `OpenSpec` artifacts must conform to those repository-level conventions.

## Decision Guide

### Requirements

- Clear and small: use `OpenSpec /opsx:propose`
- Unclear: use `OpenSpec /opsx:explore`
- New product, unfamiliar repository, or major refactor: use `GSD map-codebase` and `GSD discuss-phase`

### Analysis

- Single change: use `OpenSpec`
- Roadmap or milestone planning: use `GSD`
- Architecture or security tradeoffs: use research-first analysis, then write the result into `OpenSpec`

### Coding

- Straightforward implementation: use `OpenSpec /opsx:apply`
- Multi-file or risky work: start with `Superpowers using-git-worktrees`
- If tasks need better engineering decomposition: use `Superpowers writing-plans`
- If work can be parallelized: use `Superpowers subagent-driven-development`

### Testing

- Spec compliance: use `OpenSpec /opsx:verify`
- Code quality and regression review: use `Superpowers requesting-code-review`
- Final technical confirmation: use `Superpowers verification-before-completion`
- Test-first workflow: use `Superpowers test-driven-development`

### Deployment and Release

- Branch completion and merge preparation: use `Superpowers finishing-a-development-branch`
- Safety checks: rely on repository-level guardrails
- Final change closure: use `OpenSpec /opsx:archive`

### Iteration

- New feature: create a new `OpenSpec` change
- Production bug: use `OpenSpec /opsx:explore` and `Superpowers systematic-debugging`
- Large follow-on initiative: return to `GSD`

## Default Operating Model

```text
OpenSpec
-> formal change definition

Superpowers
-> disciplined implementation

GSD
-> escalation path for ambiguity or roadmap work

Repository baseline guardrails
-> memory, hooks, security, and quality gates
```

## Default Command Flows

### Small Change

```text
/opsx:propose
-> /opsx:apply
-> /opsx:verify
-> /opsx:archive
```

### Standard Feature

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

### Complex Project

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

### Production Bug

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

- use `GSD` and `OpenSpec` as two parallel spec systems for the same active change
- skip `OpenSpec /opsx:verify` on meaningful changes
- skip `Superpowers` review and completion steps on risky work
- treat code merge as complete before `OpenSpec /opsx:archive`
