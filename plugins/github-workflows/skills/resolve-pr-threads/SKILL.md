---
name: resolve-pr-threads
description: >-
  Orchestrates resolution of all GitHub PR feedback, including review threads,
  comments, review bodies, and review-bot findings, by grouping related feedback,
  checking each claim against the code with /agentops:research before acting,
  processing groups sequentially, and resolving threads via GraphQL. Use when you need to batch-process
  review feedback to unblock a PR merge.
allowed-tools: Read, Edit, Write, Grep, Glob, Bash(gh *), Bash(git *), Skill
metadata:
  argument-hint: "[PR_NUMBER|all]"
---

# Resolve PR Feedback

Groups related feedback, checks every claim against the code, then fixes it or
answers with proof. Every answer carries its ledger marker, and each finished
thread gets resolved.

> **State warning**: thread IDs and status change as reviews arrive. Fetch
> everything again on each run.

With no argument it works on the current branch's PR. `all` runs the steps
below for each open PR that has unaddressed feedback, one PR at a time.

## Rules

- [gh-cli-patterns](../gh-cli-patterns/SKILL.md) has the thread queries,
  mutations and placeholders.
- [The PR feedback ledger](../gh-cli-patterns/references/pr-feedback-ledger.md)
  has the comment sources, item IDs, exclusions, bot findings, coverage gaps
  and markers.
- Answer an inline comment inside its own thread. A top-level comment never
  replaces a thread reply.
- One pass: process what exists now, then return. The caller runs this again
  for feedback that arrives later.

## 1. Build the ledger

Fetch the review threads and the ledger's three comment sources in parallel,
without a date filter, so that a later commit can't hide feedback. For each
unresolved thread keep `id` (the `PRRT_` node ID), `path`, `line` and every
comment's numeric `databaseId`.

## 2. Group

- Threads in the same file within 30 lines form one group, five at most. Any
  other thread stands alone.
- Group related comments, review bodies and bot findings, five at most, and
  keep each item's ledger ID.
- Print the numbered list of groups before you start.

## 3. Work through the groups

One group at a time, threads first, without subagents:

1. Read the code at each location.
2. Check the claim. Use `/agentops:research` when it needs evidence and
   `/agentops:validate` when a fix needs a fresh go/no-go. Never accept or
   reject feedback without this check.
3. Fix the issue and commit without pushing, or answer with evidence that can
   be verified. An acknowledgment is not an answer.
4. Reply with the item's exact marker. Inline comments take the REST thread
   reply with the numeric `databaseId`; review bodies and issue comments take
   an issue comment, as the ledger shows.
5. Request a new review from anyone who asked for changes, as the ledger says.

If a reply fails, fetch the item and its thread again, check that `databaseId`
is a number, and retry. The reply must land in its thread.

Record each item as fixed (commit), answered (evidence) or needs a person
(reason).

## 4. Resolve, verify, push

1. Resolve each handled thread with the canonical mutation, one after another.
   Leave threads that need a person open.
2. Run the canonical count. It must return `{"unresolved": 0, "overflow": false}`
   unless a person is needed, and every ledger item must have its marker,
   edited comments and bot findings included.
3. `git push`.

## Report

```text
PR #<PR_NUMBER> - Review Feedback Summary
Threads: {groupCount} groups ({threadCount} total) | Handled: {n} | Needs human: {n}
Feedback: {n} items | Fixed: {n} | Answered: {n} | Unaddressed: {n}
Status: COMPLETE | PARTIAL ({n} need attention)
```

## Troubleshooting

| Error | Fix |
| --- | --- |
| `Could not resolve to a node` | The thread ID is stale. Fetch the threads again |
| Exactly 100 threads returned | Page limit. Resolve these, then run again |
| REST reply returns 403 or 404 | A node ID was used instead of `databaseId`, or the token can't write to this repo |
| A feedback item has no marker | It wasn't answered, or was edited after the reply. Answer the current version |
| `\!` in a jq expression | The shell escaped `!`. Write `(.x == y \| not)` instead of `!=` |

## Related Skills

- finalize-pr (github-workflows) — runs this skill while finalizing a PR
- pr-standards (github-workflows) — PR authoring and review standards
