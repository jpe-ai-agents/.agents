---
name: refresh-repo
description: >-
  Fast-forwards the local default branch and reports whether open pull
  requests are ready. Use when a session starts in a repository or a pull
  request has just merged.
---

# Git Refresh

> **State warning**: branches and PRs change between invocations. Run every
> command again before reporting.

## 1. Check the open PRs

```bash
gh pr list --state open --limit 50 --json number,title,headRefName
```

Run the [readiness gate](../gh-cli-patterns/SKILL.md#canonical-pr-readiness-gate)
for each one, whatever branch you are on. This skill only reports; it repairs
nothing.

## 2. Fast-forward the local default branch

1. `git fetch origin --no-tags`
2. Read the default branch from `origin/HEAD`. If that isn't set, use the
   detection in [gh-cli-patterns](../gh-cli-patterns/SKILL.md#canonical-default-branch-detection).
3. Find the worktree that has it checked out with `git worktree list --porcelain`.
   - Clean: `git -C <path> merge --ff-only origin/<default>`.
   - Dirty: report it and skip.
   - Checked out nowhere: `git fetch origin <default>:<default>`, which refuses
     anything but a fast-forward.
4. If an update is refused, report
   `git rev-list --left-right --count <default>...origin/<default>` and skip.
   Never force, reset or rebase the default branch.

## Report

Each PR's readiness, and the default branch as fast-forwarded, already current,
or skipped with the reason.

For branch creation and PR-branch sync, follow the
[Git Town rule](https://github.com/jpe-ai-agents/ai-llm-prompts/blob/v1/auto-ai-agent/instructions/agentsmd/rules/on-demand/git-flow.md).
