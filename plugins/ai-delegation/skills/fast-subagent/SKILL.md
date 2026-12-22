---
name: fast-subagent
description: Use for any routine step whose result you can check, all session long. Summarize or extract from a file, log or diff, classify a batch, draft boilerplate, or take a first pass over code. One command; the router picks the backend.
license: MIT
metadata:
  version: 1.0.0
  author: ai-delegation maintainers
  hermes: '{"category":"research","related_skills":["openrouter-models","premium-agent-orchestration"],"tags":["delegation","routing","cost","local"]}'
---

# fast-subagent

Send a routine step to the router's fast role, then check the answer. Decide
again at every new step: the fifth log, the third file, the next test output.
Repeated calls keep the backend's prompt cache warm, so later calls cost less.

## When

Delegate a step when concrete evidence can prove its result.

| Delegate | Keep |
| --- | --- |
| Summarize a file, log or diff | What the user actually wants |
| Classify or triage a batch | Architecture and design |
| Extract fields into a schema | Tradeoffs, risk, security |
| Find where unfamiliar code does X | Contradictory evidence |
| Draft boilerplate from a pattern | Review of anything risky |
| Reduce command or test output | The final answer |

- **Judge the step, not the task.** One hard step doesn't make the other eight
  premium work.
- **The router never writes code.** Tag code edits
  `[task: code] [repo: owner/repository]` instead.
- **Never send** secrets, secret-store context, private topology or personal data.

## How

```sh
printf '%s\n' "$INSTRUCTION" "$INPUT" | scripts/fast-subagent.sh
```

The script is in this skill's folder and needs `bash`, `curl` and `jq`. It reads
the endpoint from the environment. The answer goes to stdout, and
`model=<what answered> fallbacks=<n>` goes to stderr. `--help` lists the options.

Write for a small model: short imperatives, an exact output shape, a row cap and
a stop. Send only what the step needs.

```text
Extract every failing test from the input. Do not explain or fix.
Output ONLY: test name | file | first error line
1. Copy text verbatim. Write UNKNOWN rather than guess.
2. At most 40 rows. STOP.
```

- **Several steps over the same text:** keep the leading text identical with
  `--prefix-file`, `--save-chain` and `--session-id`, so each call reuses the
  cached prefix.
- **Two or three calls at once, never more.** Many backends serve one at a time.
- **`--release` on the last call of a burst** frees the backend early.

## Check, then re-send only the failures

Run the check for each item: a grep hit, a test, a schema. Re-send only the items
that fail. Split an item that fails again, or record it as a tracked task. No
check available? Say that the result is unverified.

## When it says no

| Exit | Meaning | Do |
| --- | --- | --- |
| 2 | No endpoint in this session | Say so and record the step as a task |
| 3 | Access refused | Report it; never try another credential |
| 4 | Still busy after one wait | Send it later or split it; don't loop |
| 5 | Request failed | Report the message. `400` with an unknown model: the role isn't on this router. Context too long: send a smaller slice |
| 7 | Empty answer | Retry once with a higher `--max-tokens` |

Never do the work yourself without saying so, and never look for a provider key.

## Report

Say which results came from the router and quote the `model=` line when it
matters. The router's own database decides what `fast` means and in which order
backends are tried, so never assume or name a model.

## Related skills

- openrouter-models: prices, budget and prompt logging of hosted models
- premium-agent-orchestration (ai-delegation): what a lead session keeps
