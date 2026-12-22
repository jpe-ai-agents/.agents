---
name: merge-pr
description: >-
  Merges a pull request into its base branch after the readiness gate passes,
  by squash unless --merge is given. Use when a pull request is ready to land.
  On a git-flow repository, promotion into main belongs to /promote-release.
metadata:
  argument-hint: "[PR_NUMBER] [--squash|-s|--merge]"
---

# Merge PR

Checks readiness, repairs soft blocks through `/finalize-pr`, then merges the
exact head it checked.

> **State warning**: PR state, checks and branches change between invocations.
> Run every command again; never reuse an earlier result.

## 1. Pick the method

```bash
gh pr view <PR_NUMBER> --json baseRefName,headRefName,headRefOid
gh repo view --json defaultBranchRef,mergeCommitAllowed,squashMergeAllowed
```

Decide before any merge attempt. The first line that fits wins:

1. **The base is `main` and the default branch is `develop`** (git-flow): merge
   commit only.
   - `--squash` was passed: abort now, without finalizing. `main` bans squash
     and rebase.
   - The head is `promote/<version>`: stop. Promotions merge themselves; use
     `/promote-release`.
   - The head is `hotfix/<name>`: go on with a merge commit.
2. **`--squash`, `-s` or `--merge` was passed**: use it. If the repo disallows
   it, abort and say what the repo allows.
3. **No flag**: squash an ordinary PR. Use a merge commit for a hotfix branch
   or a stack whose commits must stay apart, as the
   [git-flow rule](https://github.com/jpe-ai-agents/ai-llm-prompts/blob/v1/auto-ai-agent/instructions/agentsmd/rules/on-demand/git-flow.md)
   says. If the repo disallows that method, use the one it allows and say so in
   the report.

Merging one layer of a stack also lands every unmerged layer below it and
retargets the layers above. See `/pr-stacks`.

## 2. Check readiness

Run the [readiness gate](../gh-cli-patterns/SKILL.md#canonical-pr-readiness-gate)
and the separate [alert count](../gh-cli-patterns/SKILL.md#canonical-code-scanning-alert-count)
on every invocation.

- **Hard stop**: the PR is closed, merged, a draft, held by a person, or has
  more than 100 review threads. Report it and end.
- **Anything else that fails**: run `/finalize-pr <PR_NUMBER>` and ask it to
  prepare only, so this skill keeps the merge. Then run both checks again. If
  one still fails, abort and name the field.
- **The live rules require `gate / AI Merge Gate`**: follow the
  [PR pipeline](../gh-cli-patterns/references/pr-pipeline.md) for the verdict,
  the class and the gate identity's approval. Don't finalize again for a
  missing approval.
- **The PR came from a public sandbox**: a different model reviews this exact
  head and a leak scan passes before the owning agent merges.

## 3. Merge

For a squash, write a Conventional Commits title under 70 characters and two or
three lines on what changed and why. A merge commit keeps GitHub's subject.

```bash
gh pr merge <PR_NUMBER> --match-head-commit <HEAD_SHA> --squash --subject "<title>" --body "<body>"
gh pr merge <PR_NUMBER> --match-head-commit <HEAD_SHA> --merge
```

- Add `--auto` only where the PR pipeline says so. Everywhere else the
  organization's workflow arms auto-merge, never an agent.
- Leave out `--delete-branch`: it switches branches, which fails in a worktree.
- Never use `--admin`. A refused permission or a failed gate ends the run;
  don't retry with another method or route.

## 4. Clean up after a confirmed merge

Read the PR back. If auto-merge is only armed, report that and stop here.

1. Delete the remote branch if GitHub hasn't: `git push origin --delete <BRANCH>`.
2. Find its worktree with `git worktree list --porcelain` and run
   `git worktree remove <path>`, never with `--force`.
3. Run `git branch -d <BRANCH>`. After a squash Git calls the branch unmerged:
   use `-D` only when its tip equals the merged head.
4. Fast-forward the base branch as `/refresh-repo` does.

On a git-flow repo the change isn't live yet: follow it with
`/promote-release`.

## Related Skills

- finalize-pr (github-workflows) — repairs soft blocks
- promote-release (github-workflows) — follows a release into `main`
- pr-stacks — merges stacked PRs
