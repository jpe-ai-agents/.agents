# agent-skills

Shared [Agent Skills](https://agentskills.io) for Claude Code, Codex and
Antigravity: pull requests, delegation, homelab operations and skill authoring.

## Quick start

For one repository, with
[Agent Package Manager](https://microsoft.github.io/apm/):

```bash
apm install jpe-ai-agents/agent-skills/packages/core#v0
```

For every Claude Code session:

```bash
claude plugin marketplace add jpe-ai-agents/agent-skills
claude plugin install github-workflows@jpe-agent-skills
```

## Usage

A repository names the packages it needs in its `apm.yml` and commits the
installed files. Every package below brings `core` with it.

| Package | What it covers |
| --- | --- |
| `core` | Pull request stacks and pre-commit setup |
| `security` | GitHub Actions that run AI agents, and agent instructions |
| `diagrams` | Animated HTML diagrams and draw.io files |
| `web` | Visual design for web interfaces |
| `homelab` | Proxmox, OpenTofu and Ansible operations; Splunkbase MCP server |
| `ai` | Model routing, Hugging Face and Langfuse; code search MCP server |
| `authoring` | Writing, checking and trimming skills and instruction files |
| `plugins` | Building Claude Code plugins, hooks, commands and MCP servers |

| Claude Code plugin | What it covers |
| --- | --- |
| `github-workflows` | Pull requests from commit to merge, promotion and cleanup |
| `ai-cli-harness-better-practices` | Goals, follow-ups and session wrap-up |
| `ai-delegation` | Handing work to other models |
| `openbao` | Finding credentials in OpenBao by path |
| `homelab-ops` | Reading system state from monitoring first |
| `estate-lsp` | Language servers for Nix, Terraform and YAML |

## Configuration

- **Version:** `#v0` follows the newest 0.x release. The lockfile that
  `apm install` writes records the exact commit.
- **Tools:** the repository that installs a package sets
  `targets: [claude, codex]` in its own `apm.yml`. The packages here set none.
- **MCP servers:** a package you name directly brings its MCP servers after you
  approve them once.

## Contributing

Changes arrive by pull request. See [AGENTS.md](AGENTS.md).

## License

Apache-2.0. See [LICENSE](LICENSE). Third-party skills keep their own licenses.

---

> Part of a [larger ecosystem of repos](https://docs.jacobpevans.com).
