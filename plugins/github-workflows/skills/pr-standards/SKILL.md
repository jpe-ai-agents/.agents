---
name: pr-standards
description: Use when creating PRs, reviewing one for a workaround, or managing PR comments. Covers the checks before a PR is opened, workaround red flags and AI mentions.
---

# PR Standards

## Before you open a PR

Run these in order, for every layer of a stack too. `<default>` is the repo's
real default branch: `main` on trunk, `develop` on git-flow (detection:
`gh-cli-patterns`).

1. **Merged twin.** `gh pr list --state merged --head <branch> --limit 5 --json number,url`.
   If one exists and `git log origin/<default>..HEAD --oneline` is empty, stop:
   the work is merged. Remove the worktree.
2. **Open PR.** `gh pr list --state open --head <branch> --limit 5 --json number,url`.
   If one exists, push to its branch instead of opening another.
3. **Commits.** If `git log origin/<default>..HEAD --oneline` is empty, there is
   nothing to open. Clean up.

On a git-flow repo, feature and fix PRs target `develop`. Add a step to the
session's checklist: follow the release into `main` with `/promote-release`.

Titles and commit subjects follow the
[commit conventions](https://docs.jacobpevans.com/conventions/commit-conventions).
The body is plain prose in the repository's PR template.

## Is it a fix or a workaround?

A merged workaround becomes permanent. Four red flags:

1. **No upstream issue.** The PR names no upstream bug, version or repository
   where the real problem lives.
2. **Phantom mechanism.** It relies on a "sync workflow" or "auto-update" that
   `grep -r <name> .` doesn't find.
3. **Asymmetric change.** It touches one of several similar consumers of a
   shared pattern and doesn't say why.
4. **No exit criterion.** It doesn't say when the workaround can go: an
   upstream version, an infrastructure change, a date.

Three or more: recommend closing. Otherwise a workaround needs its upstream
issue and exit criterion before it merges.

## Mentioning AI reviewers

Tag an AI reviewer only to ask it for something, such as
`@gemini-code-assist review the security implications of this change`. Never tag
one to acknowledge, announce or thank: resolve the thread instead.

## Related Skills

- gh-cli-patterns (github-workflows) — default-branch detection, requesting AI reviews
- finalize-pr (github-workflows) — brings the PR to merge-ready
- pr-stacks — submits and merges stacked PRs
