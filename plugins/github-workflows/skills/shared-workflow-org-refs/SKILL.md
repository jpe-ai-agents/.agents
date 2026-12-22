---
name: shared-workflow-org-refs
description: "Use when creating or editing GitHub Actions workflows that call reusable workflows (uses: OWNER/repo/.github/workflows/...). Refs must name the literal current home; the shared CI homes are under JacobPEvans."
---

# Shared Workflow References

Two hard limits in GitHub Actions:

- `uses:` takes no expressions or variables, so the owner is always written out.
- `uses:` doesn't follow repository moves or renames. Git, the API and the
  browser do. After a move every caller fails at parse time: the run has zero
  jobs and says "workflow was not found".

| Shared workflows | Home |
| --- | --- |
| CI gate, Nix, release (`_release.yml`), lint, Renovate presets | `JacobPEvans/.github` |
| AI review and agent workflows | `JacobPEvans/.github-ai` |

## Rules

- Call these homes at `@v1`. Third-party actions stay pinned to a commit.
- Don't swap a reusable-workflow call for `gh workflow run` or a checkout just
  to use a variable. That loses the required check, inputs and outputs, and
  `secrets: inherit`.

## When a shared repo moves

1. Find the callers: `gh search code 'OLD_OWNER/REPO' --owner <OWNER>` for every
   owner that has callers, limited to `.github/workflows/*.yml`.
2. In each repo change only the owner in `uses:`, keep the path and ref, and
   open one PR per repo.
