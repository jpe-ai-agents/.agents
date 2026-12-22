---
name: gh-cli-patterns
description: >-
  Canonical gh commands for the skills in this plugin: allowed JSON fields,
  GraphQL fallbacks, flag rules, the PR-readiness gate, code-scanning alerts,
  review threads and comment bodies. Use when writing or running a gh command,
  or when gh reports an unknown JSON field.
---

# gh CLI Canonical Patterns — github-workflows

## Placeholder Convention

Two visually distinct notations — never mix them up:

| Notation | Meaning | Example |
| --- | --- | --- |
| `$varName` | GraphQL variable name — **keep as literal text** in the query body | `$prNumber` |
| `<UPPER_NAME>` | Shell template — **replace before running** | `<PR_NUMBER>` |

Standard replacements:

```text
<OWNER>          → $(gh repo view --json owner --jq '.owner.login')
<REPO>           → $(gh repo view --json name  --jq '.name')
<PR_NUMBER>      → $(gh pr view  --json number --jq '.number')  (integer)
<THREAD_ID>      → PRRT_* node ID from the fetch-threads query (string)
<DATABASE_ID>    → numeric comment ID from the fetch-threads query
<BASE>           → PR base branch name from `gh pr view --json baseRefName --jq '.baseRefName'`
<DEFAULT_BRANCH> → see Canonical Default-Branch Detection below
```

## Canonical Default-Branch Detection

Read the branch model fresh for every repo, never from the local branch name:

```bash
gh repo view --json defaultBranchRef --jq '.defaultBranchRef.name'
# or, without gh: git remote show origin | grep 'HEAD branch'
```

`main` means trunk, `develop` means git-flow. The
[git-flow rule](https://github.com/jpe-ai-agents/ai-llm-prompts/blob/v1/auto-ai-agent/instructions/agentsmd/rules/on-demand/git-flow.md)
says what each branch accepts and by which merge method. On a git-flow repo, a
PR whose base is `main` is a promotion or a hotfix, never a feature PR, and
`main` takes merge commits only.

## `gh pr view --json` — REST-Only

`reviewThreads` is **not** a valid `--json` field — it is GraphQL-only. Any
`gh pr view --json reviewThreads` call fails with `Unknown JSON field: "reviewThreads"`.

Other GraphQL-only fields: inline thread structure, resolution status, full
`mergeStateStatus` enum.

**Rule**: if the field isn't returned by `gh pr view --json` (no value), use `gh api graphql`.

## REST vs GraphQL

| Operation | Use |
| --- | --- |
| Fetch unresolved threads | GraphQL — see Canonical Review-Thread Queries |
| Verify thread resolution count | GraphQL — see Canonical Review-Thread Queries |
| Resolve a thread | GraphQL — `resolveReviewThread` mutation |
| Reply to a thread | GraphQL (`addPullRequestReviewThreadReply`) or REST (simpler for markdown/special chars) |
| Reply to a PR-level comment | REST `repos/<OWNER>/<REPO>/issues/<PR_NUMBER>/comments` |
| PR state fields (`state`, `mergeable`, `mergeStateStatus`, etc.) | `gh pr view --json` if listed; else GraphQL |

## Flag Semantics

| Flag | Use |
| --- | --- |
| `-f key=value` | String — for the `-f query='...'` GraphQL body and string variables |
| `-F key=value` | Auto-typed — for `Int!` and `Boolean!` GraphQL variables |
| `--raw-field 'key=value'` | Literal string, no `$var` expansion — for queries using inline `<PLACEHOLDER>` substitution |

**Never interpolate shell `$VARS` inside a GraphQL query string.** Declare typed variables
with `-f`/`-F` instead.

## Canonical PR-Readiness Gate

For waiting, gate-identity approval, classification, and exact-head merge,
first determine adoption from authoritative live rules using the canonical
[PR pipeline](references/pr-pipeline.md). Gate verdict/classification and
gate-identity approval apply only if `gate / AI Merge Gate` is required;
otherwise the existing readiness gate and organization flow remain unchanged.
In adopting repositories, missing attestations block; draft/human holds and
unresolved threads always block. Public-sandbox output retains independent
agy review, leak scan, and manual owning-agent merge.

Use `first: 100` (never `first: 25` or `last: 100`). Always include `pageInfo`.

Replace `<OWNER>`, `<REPO>`, `<PR_NUMBER>` before running (see Placeholder Convention above).

```bash
gh api graphql -f query='
  query($owner:String!,$repo:String!,$prNumber:Int!){
    repository(owner:$owner,name:$repo){
      pullRequest(number:$prNumber){
        headRefOid baseRefName state mergeable mergeStateStatus isDraft reviewDecision
        commits(last:1){nodes{commit{statusCheckRollup{
          state
          contexts(first:100){nodes{... on CheckRun{name} ... on StatusContext{context}} pageInfo{hasNextPage}}
        }}}}
        reviewThreads(first:100){nodes{isResolved} pageInfo{hasNextPage}}
      }
    }
  }' -f owner=<OWNER> -f repo=<REPO> -F prNumber=<PR_NUMBER>
```

Inside the `-f query='...'` body, `$owner`/`$repo`/`$prNumber` are GraphQL variable names —
keep them literal. After the closing `'`, `-f owner=<OWNER>` etc. bind values — replace the
`<ANGLE_BRACKET>` placeholders with actual strings.

Required values — abort if any fail:

- `state`: `OPEN`. Abort message: "PR is not open".
- `mergeable`: `MERGEABLE`. Abort message: "PR has git conflicts".
- `mergeStateStatus`: `CLEAN` or `HAS_HOOKS`; see cancelled-advisory exception below. Abort message:
  "PR blocked: {value}".
- `isDraft`: `false`. Abort message: "PR is a draft".
- `reviewDecision`: `APPROVED` or `null`. Abort message: "Review decision: {value}".
- Required check conclusions: All satisfy live branch rules; compare individual results, not
  aggregate rollup. Abort message: "Required CI is not passing".
- Required status-check contexts: Every required `context` exactly matches a CheckRun `name` or
  StatusContext `context` in `statusCheckRollup.contexts`. Abort message: For each absent context,
  report `required check never reported: <context>` and follow
  [github-actions-silent-failures](../github-actions-silent-failures/SKILL.md).
- `statusCheckRollup.contexts.pageInfo.hasNextPage`: `false`. Abort message: "Status-check rollup is
  paginated — list every context with `gh pr checks <PR_NUMBER> --json name --jq '.[].name'` before
  comparing".
- PR feedback ledger: Zero unaddressed items. Abort message: "Unaddressed PR feedback — run
  `/resolve-pr-threads`".
- All `reviewThreads.isResolved`: `true`. Abort message: "Unresolved threads".
- `reviewThreads.pageInfo.hasNextPage`: `false`. Abort message: ">100 threads — paginate".

Read the required contexts from the base branch rules and compare them with
the rollup context names (`.name // .context`) before declaring the gate ready:

```bash
gh api repos/<OWNER>/<REPO>/rules/branches/<BASE> \
  --jq '[.[]|select(.type=="required_status_checks")|.parameters.required_status_checks[].context]'
```

When a PR is `BLOCKED` with all reported checks green, inspect the full branch
rules and repository rulesets to identify non-check merge gates (such as
`update` bypass-only rules or external `workflows` rules):

```bash
gh api repos/<OWNER>/<REPO>/rules/branches/<BASE>
gh api "repos/<OWNER>/<REPO>/rulesets?includes_parents=true"
gh api repos/<OWNER>/<REPO>/rulesets/<RULESET_ID>
```

Fetch and evaluate the complete [PR feedback ledger](references/pr-feedback-ledger.md).
An absent required context is reported by name as `required check never reported`,
never as a bare `BLOCKED` result.

> NOT-ready `mergeStateStatus` values: `BEHIND`, `BLOCKED`, `DIRTY`, `DRAFT`, `UNKNOWN`.
> `UNSTABLE` is blocked unless caused solely by a cancelled advisory check,
> with every required check and all other gates passing. A cancelled advisory
> is not red CI. Use the per-check comparison in the [PR pipeline](references/pr-pipeline.md).

## Canonical Code-Scanning Alert Count

Replace `<OWNER>`, `<REPO>` before running.

```bash
cscount() {  # argument: <OWNER>/<REPO>
  local out
  if out=$(gh api "repos/${1}/code-scanning/alerts?state=open&per_page=100" \
             --jq 'length' 2>&1); then
    printf '%s\n' "$out"; return 0
  fi
  case "$out" in
    *"must be enabled"*|*"no analysis found"*|*"HTTP 404"*) echo 0; return 0 ;;
    *) printf 'ALERT COUNT UNKNOWN: %s\n' "$out" >&2; return 1 ;;
  esac
}
```

`per_page=100` covers realistic alert counts. Must return `0`. Otherwise
fix each open alert from its own help text, and never dismiss one to pass:

```bash
gh api "repos/<OWNER>/<REPO>/code-scanning/alerts?state=open&per_page=100" \
  --jq '.[] | [.number, .rule.id, .most_recent_instance.location.path, .most_recent_instance.location.start_line] | @tsv'
gh api repos/<OWNER>/<REPO>/code-scanning/alerts/<ALERT_NUMBER> --jq '.rule.help'
```

**Never collapse every error to `0`.** Two very different conditions both return
**HTTP 403**, so branch on the message, not the status code:

| Message | Meaning | Correct result |
| --- | --- | --- |
| `Code Security must be enabled...` | Scanning is off — there are genuinely no alerts | `0` |
| `Resource not accessible by integration` | The token lacks the scope — the query answered nothing | **fail loudly** |

Treating the second as `0` turns a missing permission into a clean bill of
health, which is how an unreviewed PR passes an alert gate.

A 403 here is a credential problem, not a repository problem:

- GitHub App installation tokens need **`security_events: read`**. `checks` and
  `statuses` only expose an analysis's pass/fail rollup, never the alerts.
- Classic PATs need the `security_events` scope (`repo` alone is not enough on
  private repos).

If you cannot get that scope, read the check run instead of guessing — this
reports whether the analysis passed, though not the individual alerts:

```bash
gh pr view <PR_NUMBER> --repo <OWNER>/<REPO> --json statusCheckRollup \
  --jq '[.statusCheckRollup[]? | select(.name|test("CodeQL|Analyze"))
         | "\(.name)=\(.conclusion // .status)"] | join(" ")'
```

Absence of a CodeQL check does not prove code scanning is disabled: it is often
enabled through org-level **default setup**, which adds check runs to the PR
without any workflow file in the repo. Grepping `.github/workflows` for
`codeql.yml` will miss it.

## Canonical Review-Thread Queries

Replace `<OWNER>`, `<REPO>`, `<PR_NUMBER>` using inline literal substitution before running
(uses `--raw-field` — no `-f`/`-F` variable binding).

**Fetch unresolved threads** (`id` = `PRRT_*` node ID for mutations, `databaseId` = numeric ID for REST replies):

```bash
gh api graphql --raw-field 'query=query {
  repository(owner: "<OWNER>", name: "<REPO>") {
    pullRequest(number: <PR_NUMBER>) {
      reviewThreads(first: 100) {
        nodes {
          id isResolved path line startLine
          comments(first: 100) {
            nodes { id databaseId body author { login } createdAt }
          }
        }
      }
    }
  }
}'
```

**Count unresolved** (must equal `0` before merging; checks overflow):

```bash
gh api graphql --raw-field 'query=query {
  repository(owner: "<OWNER>", name: "<REPO>") {
    pullRequest(number: <PR_NUMBER>) {
      reviewThreads(first: 100) { nodes { isResolved } pageInfo { hasNextPage } }
    }
  }
}' --jq '{unresolved: ([.data.repository.pullRequest.reviewThreads.nodes[]
  | select(.isResolved == false)] | length),
  overflow: .data.repository.pullRequest.reviewThreads.pageInfo.hasNextPage}'
```

Must return `{"unresolved": 0, "overflow": false}`. Non-zero `unresolved` or `overflow: true`
means threads remain.

## Review-Thread Mutations

| Operation | Correct | WRONG — do not use |
| --- | --- | --- |
| Reply | `addPullRequestReviewThreadReply` | `addPullRequestReviewComment` (creates new comment, not a reply) |
| Resolve | `resolveReviewThread` | `resolvePullRequestReviewThread` (does not exist) |

Replace `<THREAD_ID>` and `<DATABASE_ID>` before running.

```bash
# Reply via GraphQL (use REST below for markdown/special characters)
gh api graphql --raw-field 'query=mutation {
  addPullRequestReviewThreadReply(
    input: {pullRequestReviewThreadId: "<THREAD_ID>", body: "reply text"}
  ) { comment { id body } }
}'

# Reply via REST (simpler for markdown and special characters)
gh api repos/<OWNER>/<REPO>/pulls/<PR_NUMBER>/comments/<DATABASE_ID>/replies -f body="reply text"

# Resolve
gh api graphql --raw-field 'query=mutation {
  resolveReviewThread(input: {threadId: "<THREAD_ID>"}) { thread { id isResolved } }
}'
```

Failure guide: stale `<THREAD_ID>` → re-fetch threads; permission error → `gh auth status`;
wrong mutation name → check table above.

## Canonical Owner-Wide PR Manifest

Enumerate open PRs across an owner's repositories in one pass:

```bash
gh search prs --owner <OWNER> --state open --limit 200 \
  --json repository,number,title,createdAt,author,isDraft,url
```

An app installation token sees only repositories included in that installation,
so the manifest covers only those repositories. State that coverage limit in
any sweep or status report.

## Canonical PR Status Summary

The one format for PR status output, titles and queries included:
[references/pr-status-summary.md](references/pr-status-summary.md). Skills point
here and never define their own.

## Requesting AI Reviews

```bash
gh pr comment <PR_NUMBER> --body "@claude review this PR"
gh pr comment <PR_NUMBER> --body "/gemini review"
gh api -X POST repos/<OWNER>/<REPO>/pulls/<PR_NUMBER>/requested_reviewers -f 'reviewers[]=copilot-pull-request-reviewer[bot]'
```

Ask each reviewer once per PR; the ones a repo has not installed stay silent.

## Heredoc Body Pattern

```bash
gh pr edit <PR_NUMBER> --body "$(cat <<'EOF'
body content here
EOF
)"
```

The quoted `'EOF'` stops shell expansion. The same pattern works for
`gh pr create`, `gh pr comment` and `gh issue comment`; use
`--body-file <file>` when the body is already in a file.

## Related Skills

- **pr-standards** (github-workflows) — PR creation guards, issue linking
