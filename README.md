# OCI OpenCode Guides

Practical guides for developing on the OCI server with OpenCode.

| # | Guide | What it covers | Last verified |
| --- | --- | --- | --- |
| 01 | [01-new-private-repo-workflow.md](01-new-private-repo-workflow.md) | Choosing the OpenCode UI or SSH for a new private GitHub repo, cloning into `~/projects/<repo>`, copying template and repo scripts, tailoring `AGENTS.md`, pushing the initial scaffold before enabling the pre-push hook, switching the UI workspace folder, and PAT scope. | 2026-12-20 |
| 02 | [02-opencode-web-ui-guide.md](02-opencode-web-ui-guide.md) | Beginner walkthrough of https://opencode.yettolearn.dev: Access OTP and server password, agents and models, file/shell context, undo, persistence across restarts, and troubleshooting. | 2026-12-20 |
| 03 | [03-agents-md-guide.md](03-agents-md-guide.md) | How OpenCode loads project and global agent instructions, what belongs in global vs repo `AGENTS.md`, why rules are copied locally rather than fetched from a URL, and a reusable repo-level starter. | 2026-12-20 |
| 04 | [04-adding-free-models-guide.md](04-adding-free-models-guide.md) | Adding provider keys vs custom OpenAI-compatible endpoints, discovering and testing free models with tool-loop and vision checks, privacy checklist, safe config rollout, and a test-status table. | 2026-12-20 |
| 05 | [05-pr-and-verification-loop.md](05-pr-and-verification-loop.md) | Daily per-feature workflow: feature branch, Plan acceptance criteria, verify.sh, Playwright screenshots, verifier/reviewer subagents, fix loop, PR, guardrails, and recovery. | 2026-12-20 |
| 08 | [08-upgrades-and-freellmapi.md](08-upgrades-and-freellmapi.md) | Upgrading OpenCode and project toolchains safely (backup, validation, rollback), EF Core pinning, and planned local FreeLLMAPI provider setup and port forwarding. | 2026-12-20 |
| 09 | [09-prompting-cheatsheet.md](09-prompting-cheatsheet.md) | Copy-paste prompt templates for MVC/API features, bug reproduction tests, EF Core migrations, Postgres switch, disk audit, verifier/reviewer calls, and weekly usage checks. | 2026-12-20 |
| 10 | [10-vscode-remote-ssh-guide.md](10-vscode-remote-ssh-guide.md) | Windows 11 VS Code Remote-SSH setup: `oci-llm` alias and Windows ACLs for config/key, remote C# Dev Kit, port forwarding, OpenCode CLI coexistence, and troubleshooting (fail2ban, key errors). | 2026-12-20 |

## Planned

- `06-security-secrets-and-guardrails.md`
- `07-vm-ops-backups-and-troubleshooting.md`
