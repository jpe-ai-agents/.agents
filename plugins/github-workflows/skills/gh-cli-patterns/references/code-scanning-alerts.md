# Code-scanning alert count

Replace `<OWNER>`, `<REPO>` before running.

```bash
cscount() {  # argument: <OWNER>/<REPO>
  local out
  if out=$(gh api "repos/${1}/code-scanning/alerts?state=open&per_page=100" \
             --jq 'length' 2>&1); then
    printf '%s\n' "$out"; return 0
  fi
  case "$out" in
    *"must be enabled"*|*"no analysis found"*) echo 0; return 0 ;;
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

**Never collapse every error to `0`.** The same status code covers very different
conditions, so branch on the message:

| Message | Meaning | Correct result |
| --- | --- | --- |
| `Code Security must be enabled...` | Scanning is off — there are genuinely no alerts | `0` |
| `no analysis found` (404) | Scanning is on and has no results yet | `0` |
| `Resource not accessible by integration` | The token lacks the scope — the query answered nothing | **fail loudly** |
| `Not Found` (404) | The repository is missing, or the token can't see it | **fail loudly** |

Treating either of the last two as `0` turns a missing permission into a clean bill of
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
  --jq '[.statusCheckRollup[]? | select((.name // .context)|test("CodeQL|Analyze"))
         | "\(.name // .context)=\(.conclusion // .state // .status)"] | join(" ")'
```

Absence of a CodeQL check does not prove code scanning is disabled: it is often
enabled through org-level **default setup**, which adds check runs to the PR
without any workflow file in the repo. Grepping `.github/workflows` for
`codeql.yml` will miss it.
