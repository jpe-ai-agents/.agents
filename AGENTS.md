# Agent instructions

- A skill belongs to the organization whose repositories it acts on. This
  repository holds the ones that several organizations share.
- Before you add a line, ask whether an agent would get this wrong without it.
  If a skill, rule, tool or docs page already says it, link to that instead.
- Skills that every session needs go in `plugins/<plugin>/skills/<name>/`.
  Skills that some repositories need go in
  `packages/<package>/.apm/skills/<name>/`.
- Third-party skills stay in their own repositories. A package's `apm.yml` pins
  each one to a commit, with the tag or branch in a comment. Read the whole
  skill before you add it or move its pin. Its source must be in
  [`apm-policy.yml`](https://github.com/JacobPEvans/.github/blob/main/apm-policy.yml).
- A package leaves `targets:` out, because that setting limits which tools its
  users get it for.
- release-please writes every version. Only a person moves this repository to
  1.0.
- Check with `pre-commit run --all-files` and `claude plugin validate .`.
- This repository is public: no hostnames, addresses or private names.
