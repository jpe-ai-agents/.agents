---
name: sandbox-subagent
description: Run or follow one coding job in the public sandbox with the untrusted-job client, when the user asks for it or the delegation hook sent the work there. Covers the brief, observing the job, one recovery, and proving the result.
---

# Sandbox subagent

The delegation hook places work. Use this skill for a direct request, or to
follow a job that already runs there.

## Before the start

- **The brief is public.** An untrusted agent reads all of it. Leave out private
  paths, logs, inventory, incident details and private repository content, and
  never include anything secret.
- **The brief is complete** and at most 16,384 characters: one repository, the
  allowed files, the expected behavior, the check commands, and whether you want
  a pull request.
- **Don't check the repository yourself.** The client and the dispatcher refuse one
  that isn't public, approved and protected by a pull request rule. A refusal ends
  the attempt; never change access or credentials to get past it.
- **At most three Qwen Cloud jobs at once.** `untrusted-job live` lists them.

## Start and follow

```sh
UNTRUSTED_OK=public untrusted-job start --tool qwen-code-qwencloud owner/repo '<brief>'
untrusted-job status <job-id>
untrusted-job result <job-id>
```

- `untrusted-job --help` lists the tools. `AGENT_MODEL` picks the Qwen Cloud model:
  leave it unset, or use `qwencloud-max` for a brief marked `[effort: max]`.
- An approved private repository runs on a local model only:
  `untrusted-job start --tool qwen-code-local --profile trusted-local owner/repo '<brief>'`.
- Keep the job ID. `start` waits about four minutes and can return while the job
  still works. Follow it with `status`. Never start the same task again, here or
  elsewhere, while the first job may still publish.
- Set a deadline first. A job that still runs at the deadline is reported as
  running, not as failed.

## One recovery

Fix the cause, then send
`UNTRUSTED_OK=public untrusted-job continue <job-id> '<public correction>'` within
the original scope. After a second failure, stop and hand the work back with what
you saw.

## Prove the result

A worker's claim and a pull request link prove nothing.

- Read the diff and run the requested checks yourself.
- **Pull request:** right repository and base, open and ready, only the expected
  files. Scan the exact head for leaks before the merge; a new head needs a new
  scan. The caller merges. This worker never approves, auto-merges or deploys.
- You asked for a pull request and got none: the job is incomplete. You asked for
  an answer only: check that no branch or pull request appeared.
- **Report** the repository, job ID, model named in the job log, end state, pull
  request and head, checks you ran, and open problems.
