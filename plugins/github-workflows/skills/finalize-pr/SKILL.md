---
name: finalize-pr
description: >-
  Automatically finalize pull requests for merge by resolving CodeQL violations,
  PR feedback, merge conflicts, and CI failures. Handles single PR (current
  branch or by number), all open PRs in the repo, or all open PRs across the org.
  Includes bot-authored PRs in all modes.
metadata:
  argument-hint: "[PR_NUMBER | all | org]"
---

# Finalize PR

Drives existing PRs to merge-ready without manual steps: monitor, fix, verify,
refresh the PR text. Repair what can be repaired. Keep draft and human holds,
and report missing authority or missing gate evidence instead of looping on it.

> **State warning**: reviewers, CI and merge state change between invocations.
> Re-fetch live state on every run. Earlier messages and subagent reports are
> snapshots, never evidence.

[gh-cli-patterns](../gh-cli-patterns/SKILL.md) has the commands, placeholders,
readiness gate and report format used below.

## Phase 1: Find the PRs

| Argument | Target |
| --- | --- |
| _(none)_ | The PR of the current branch |
| `42` | PR #42 |
| `all` | Every open PR in this repo (limit 50) |
| `org` | Every open PR in the org that owns this repo (50 in total); never cross into another org |

- Treat bot-authored PRs like any other, and tag them in the report.
- For `all` and `org`: show the list first, check that the working tree is
  clean, and note the current branch so you can return to it. Then run phases 2
  to 5 for one PR at a time.

### 1.5 Context brief

`/ship` passes a brief. Without one, write 5 to 10 lines from the PR body and
`git log --oneline origin/<BASE>..HEAD`: the purpose, the key changes, and
patterns that look wrong but are intended. `/resolve-pr-threads` needs it to
judge reviewer feedback.

## Phase 2: Fix loop

Start 2.1 and 2.2 together. Never sit waiting on CI while other work is open.

### 2.1 Watch CI in the background

Read live ruleset adoption as the [PR pipeline](../gh-cli-patterns/references/pr-pipeline.md)
describes. Repositories that require `gate / AI Merge Gate` use its bounded
native watch. Others use `gh pr checks <PR_NUMBER> --watch`. A push voids the
result: start a new watch on the new head.

### 2.2 Fix everything else

Fixes that touch different files can run in parallel through
`/agentops:orchestrate`. Validate locally after each one.

- **Code-scanning alerts**: run the canonical alert count. For each open alert,
  read the alert and its help text as gh-cli-patterns shows, then fix the code.
- **Review feedback**: run `/resolve-pr-threads`. It ends cleanly when nothing
  is open.
- **`BEHIND` or conflicts**: sync the branch as the
  [Git Town rule](https://github.com/jpe-ai-agents/ai-llm-prompts/blob/v1/auto-ai-agent/instructions/agentsmd/rules/on-demand/git-flow.md)
  says and resolve conflicts locally.
- **`promote/<version>` PR**: stop. `/promote-release` owns it.

### 2.3 Fix CI failures

Fetch the failed run's log, fix locally, validate, commit, push, and watch
again. Return to 2.2 when new problems appear.

### 2.4 Simplify once

After all fixes, run `/simplify` once over the accumulated changes. If it
changes anything, validate, commit and push. The pass before the first push
belongs to `/ship`.

## Phase 3: Verify against live state

Run the [readiness gate](../gh-cli-patterns/SKILL.md#canonical-pr-readiness-gate)
and the separate [alert count](../gh-cli-patterns/SKILL.md#canonical-code-scanning-alert-count)
now, even if they passed 30 seconds ago. `mergeable` only means "no Git
conflicts". Local linters and tests must pass too.

| Gate says | Do |
| --- | --- |
| Not open, draft, or held by a person | Report it. Never mark a draft ready to get past the gate |
| `BEHIND`, `DIRTY` or conflicts | 2.2 |
| Open feedback, threads or alerts | 2.2 |
| A required check failed | 2.3 |
| A required check never reported | [github-actions-silent-failures](../github-actions-silent-failures/SKILL.md) |
| Only the gate identity's approval is missing | Do the approval part of the PR pipeline, then read the whole gate again |
| Changes requested, missing authority or missing attestation | Report it, don't loop |

## Phase 4: Refresh the PR text

Delegate this so the full diff stays out of the main context:
[references/phase-4-metadata.md](references/phase-4-metadata.md).

Then read live ruleset adoption again. Where the rules require
`gate / AI Merge Gate`, follow the PR pipeline to its end. Elsewhere, don't
approve, classify or arm auto-merge. When the caller asked to prepare only,
verify read-only and list the merge steps that remain.

## Phase 5: Report

Use the canonical PR status summary: `PR Status` for one PR,
`Finalization Summary` for `all` and `org`, printed once at the end. In a
batch, log a PR that needs a person with its reason, return to the original
branch, and go on.

On a git-flow repo, add a mandatory step to the session's checklist: follow the
release into `main` with `/promote-release` after the PR merges. An armed
auto-merge is not a merge until you read it back.

## Related Skills

- merge-pr (github-workflows) — merges a PR this skill reports ready
- resolve-pr-threads (github-workflows) — resolves review feedback in phase 2
- pr-standards (github-workflows) — PR authoring and review standards
