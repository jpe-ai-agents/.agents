---
name: wrap-up
description: >-
  Closes a session. A finished plan gets a short retrospective, a follow-up
  prompt and, in a repository, a refresh and branch cleanup. An unfinished one
  gets resume prompts. Use when a session ends or the user asks to wrap up.
---

# Post-Session Wrap-Up

> **State warning**: tasks, the plan checklist and branches change between
> invocations. Gather them again from step 0; never trust earlier output.

Step 0 decides between two paths:

| Outcome | Path |
| --- | --- |
| Plan complete, or no plan | **A**: retrospective, follow-ups, next-session prompt; in a repository also refresh and prune |
| Plan incomplete | **B**: resume blocks only, no cleanup |

`/wrap-up purge-pr <PR_NUMBER>` closes one obsolete PR and removes its branch
and worktree. It skips everything below; see
[references/path-b-and-purge-pr.md](references/path-b-and-purge-pr.md#focused-mode-purge-a-specific-pr).

**Hand off the bulk read.** The checklist, task list, promotion log and open-PR
list are long and need little thought. Send them through `fast-subagent`
(ai-delegation) with the
[extraction prompt](references/path-b-and-purge-pr.md#small-model-extraction-prompt),
at most 30 log lines and 30 PRs. If the router can't take it, read them yourself
and say so in the summary. The verdict on the path is always yours.

## 0. Decide the path

Read the plan checklist and the task list. Check each "done" claim with
`/agentops:research` before you count it. List unfinished work and issues: this
is the step 0 report.

**Path A** needs every task and every checklist item done. In a repository,
release state counts too:

```bash
git rev-parse --is-inside-work-tree >/dev/null 2>&1 || { echo "not a repository"; exit 0; }
default_branch=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null)
default_branch=${default_branch#origin/}
[ -n "$default_branch" ] || default_branch=$(
  gh repo view --json defaultBranchRef --jq '.defaultBranchRef.name' 2>/dev/null)
if [ -z "$default_branch" ]; then
  echo "UNKNOWN: default branch not resolved"
elif [ "$default_branch" = develop ]; then
  if git fetch origin develop main; then
    git log --oneline origin/main..origin/develop
  else
    echo "UNKNOWN: fetch failed"
  fi
else
  echo "trunk repository: nothing to promote"
fi
```

- Keep this in one block: variables don't survive into the next command.
- `UNKNOWN` is not "clean". The plan stays incomplete until
  the promotion state is known.
- This session's commits in the log still wait for their promotion into `main`.
  Follow them with `/promote-release`; until they land, take path B.

Anything else unfinished: **path B**.

## Path A

Run A1 and A2 together, then A3, then A4. Outside a repository skip A1 and say
so in the summary.

- **A1. Refresh and prune.** `/refresh-repo`, then `/prune-branches`.
- **A2. Retrospective.** `/agentops:postmortem`: what went as planned, what
  didn't, and proven causes kept apart from coincidence. Outside a repository,
  record "session log only, no git history".
- **A3. Record follow-ups.** Pass the follow-ups from the step 0 report to
  `track-followups`, which creates each one and returns its identifier. A
  follow-up that is only listed gets lost.
- **A4. Next-session prompt.** If A3 has follow-ups, recorded or only
  listed, run `/goal` for them.
  Print the goal and its character count with the working directory, the plan
  path, the remaining work and full URLs. Refer to items from A3 by
  identifier, and to a listed one by its title and "not filed".
  A tracker task is work to do and an incident ticket is an incident; never
  relabel one as the other. Without follow-ups, say so and invent nothing.

For a handoff document, point the user to `/agentops:doc`; don't run it here.

```text
Wrap-Up Summary
  Plan:             <path or "none">
  Plan status:      complete
  Refresh:          done | skipped (<reason>)
  Retrospective:    done | skipped (<reason>)
  Branch cleanup:   done | skipped (<reason>)
  Follow-ups filed: <n> (<identifiers>) | none | listed only (<reason>)
  Follow-up prompt: done | skipped
  Promotion:        done | N/A
```

## Path B

Skip path A entirely: pruning could remove the worktree the user needs to
resume in.

Print one self-contained resume block for each coherent group of remaining work,
in dependency order. Done when every open checklist item and task sits in
exactly one block, and each block has its working directory, plan path,
remaining items with line numbers, full URLs and a real `/goal` statement.
Grouping rules, block format and summary:
[references/path-b-and-purge-pr.md](references/path-b-and-purge-pr.md).

## Related Skills

- `/goal`, track-followups (this plugin) — the objective, and the created items
- refresh-repo, prune-branches, promote-release (github-workflows)
- fast-subagent (ai-delegation) — the bulk read
- pr-standards (github-workflows) — the workaround test that justifies `purge-pr`
