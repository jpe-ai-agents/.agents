---
name: promote-release
description: >-
  Follows a release into main on git-flow repos: confirms that the release-
  please PR merged on develop, watches the automatic promotion PR, clears what
  blocks it, and verifies the release tag and the moved major tag. Use when a
  release is waiting to reach main. Refuses on trunk repos; use merge-pr
  there.
---

# Promote Release

The shared workflow `_promotion-pr.yml` in `JacobPEvans/.github` owns
promotions. It opens a `promote/<version>` PR into `main` at the newest release
commit that `main` lacks, and the PR merges itself with a merge commit once its
checks pass. At most one is open at a time. The
[git-flow rule](https://github.com/jpe-ai-agents/ai-llm-prompts/blob/v1/auto-ai-agent/instructions/agentsmd/rules/on-demand/git-flow.md)
describes the model. This skill checks each stage and clears blockers.

**Hands off:** never open, label, update, push to or merge a promotion. Never
write a version, a changelog entry, a release PR or a tag by hand.

> **State warning**: PRs, checks and branches change between invocations. Run
> every command again.

## 1. Confirm git-flow

```bash
gh repo view --json defaultBranchRef --jq '.defaultBranchRef.name'
```

Anything but `develop`: stop. A trunk repo has no promotion.

## 2. Confirm the release is on develop

```bash
git fetch origin develop main
gh pr list --base develop --state all --limit 20 --json number,state,headRefName,mergedAt \
  --jq '.[] | select(.headRefName | startswith("release-please--"))'
git log --oneline origin/main..origin/develop
```

- No commits ahead of `main`: nothing to promote. Say so and stop.
- The release PR is still open: the PR Reconcile sweep merges it once it is
  green and four hours old, so releases batch. Merge it yourself with
  `/merge-pr <PR_NUMBER> --squash` only for an urgent release or when the sweep
  is down.

## 3. Follow the open promotion

```bash
gh pr list --base main --state open --json number,headRefName,url \
  --jq '.[] | select(.headRefName | startswith("promote/"))'
gh pr checks <PR_NUMBER>
```

- None open: the workflow opens one on the next release commit on `develop` or
  the next push to `main`. Report that and stop.
- Checks still running: watch them in the background.
- A check failed: read its log and fix the cause through a PR on `develop`. The
  next promotion carries the fix.

## 4. Verify the release

A promotion is done only when both hold:

1. The PR merged, and release-please tagged the release commit:
   `gh release view <VERSION>`.
2. The major tag moved to that commit:
   `git ls-remote --tags origin '<VERSION>*' 'v<MAJOR>*'`.

Report the PR URL, the merged commit and both tags. If a newer release is
waiting, its tag comes with the next promotion; say it is pending.

## Related Skills

- merge-pr (github-workflows) — merges an urgent release PR into `develop`
- gh-cli-patterns (github-workflows) — command shapes and default-branch detection
