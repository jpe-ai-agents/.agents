---
name: ship
description: >-
  Commits, pushes, opens pull requests and hands them to finalize-pr. Use when
  changes are ready to leave the worktree, or when recent pull requests still
  need finishing.
allowed-tools: Bash(git *), Bash(gh *), Bash(pre-commit *), Bash(npm run lint*), Bash(make lint*), Agent, Read, Grep, Glob, Skill
---

# Ship

Commits, pushes, opens the PR and runs `/finalize-pr`, in one command.

> **Not resumable.** Start from step 0 on every invocation. "Already verified"
> from an earlier message is a stale snapshot.

## 0. Check the working directory

Run `git rev-parse --git-dir`. If it fails, stop and report: the worktree was
probably removed after a merge, so the work needs a new session and worktree.
Don't move elsewhere or carry on.

## 1. Collect the PRs

**Uncommitted changes** (`git status --porcelain`):

1. Check for a competing claim: `gh pr list --state open --json number,title,isDraft,headRefName,body`.
   If another session's PR covers the same issue or files, don't open a
   duplicate. Report it and offer to consolidate.
2. On the default branch, start a branch as the
   [Git Town rule](https://github.com/jpe-ai-agents/ai-llm-prompts/blob/v1/auto-ai-agent/instructions/agentsmd/rules/on-demand/git-flow.md)
   says.
3. Stage only the relevant files, never `-A`, and commit with a Conventional
   Commits message.
4. Run `/simplify` on the change, then the project's linters and tests. Amend
   the new, unpushed commit with what they fix.
5. `git push -u origin HEAD`.
6. Open the PR ready for review, with the repository's template filled in and
   the session id in the body. Use a draft only when it must wait for a person.
   Don't arm auto-merge.

**PRs that already exist**: add the PR of the current branch and any PR this
session opened or was asked about. Remove duplicates. If the list is empty,
report "Nothing to ship" and stop.

## 2. Write the context brief

Reviewer feedback gets followed blindly unless `/finalize-pr` knows the intent.
Give it 10 to 20 lines per PR:

```text
## Context for PR #<PR_NUMBER>
**Purpose**: what was built and why, from the user's request
**Key decisions**: each choice and its reason
**Intentional patterns**: what looks wrong but is right
**Out of scope**: what this PR leaves alone
```

## 3. Finalize

Run `/finalize-pr <PR_NUMBER>` for one PR at a time; parallel runs hit GitHub's
rate limits. Don't run `/resolve-pr-threads` yourself: `/finalize-pr` does, and
two runs race on the same threads and pushes.

In a Claude project, use one thread per repository instead; see
[the claude-projects rule](https://github.com/jpe-ai-agents/ai-llm-prompts/blob/v1/auto-ai-agent/instructions/agentsmd/rules/on-demand/claude-projects.md).

## 4. Check again and report

For each PR reported ready, run both live checks from gh-cli-patterns yourself:
the [readiness gate](../gh-cli-patterns/SKILL.md#canonical-pr-readiness-gate)
and the [alert count](../gh-cli-patterns/SKILL.md#canonical-code-scanning-alert-count).

- One fails on an open PR: run `/finalize-pr` again, then both checks. Don't
  loop on a hold, missing authority or a missing attestation.
- The PR already merged: verify `MERGED` and the merged head instead.

Print the canonical PR status summary, titled `Ship Summary`.

On a git-flow repo, add a mandatory step to the session's checklist: follow the
release into `main` with `/promote-release` once the PR has merged.

## Related Skills

- finalize-pr (github-workflows) — brings each PR to merge-ready
- merge-pr (github-workflows) — merges a PR this skill reports ready
- gh-cli-patterns (github-workflows) — command shapes, gates and report format
