# OCI OpenCode Guides

Practical guides for developing on the OCI server with OpenCode.

| Title | File | What it covers |
| --- | --- | --- |
| New private repo workflow | [01-new-private-repo-workflow.md](01-new-private-repo-workflow.md) | Choosing the OpenCode UI or SSH for a new private GitHub repo, cloning into `~/projects/<repo>`, copying template and repo scripts, tailoring `AGENTS.md`, pushing the initial scaffold before enabling the pre-push hook, switching the UI workspace folder, and PAT scope. |
| OpenCode Web UI guide | [02-opencode-web-ui-guide.md](02-opencode-web-ui-guide.md) | Beginner walkthrough of https://opencode.yettolearn.dev: Access OTP and server password, agents and models, file/shell context, undo, persistence across restarts, and troubleshooting. |
| AGENTS.md guide | [03-agents-md-guide.md](03-agents-md-guide.md) | How OpenCode loads project and global agent instructions, what belongs in global vs repo `AGENTS.md`, why rules are copied locally rather than fetched from a URL, and a reusable repo-level starter. |
| Adding free models guide | [04-adding-free-models-guide.md](04-adding-free-models-guide.md) | Adding provider keys vs custom OpenAI-compatible endpoints, discovering and testing free models with tool-loop and vision checks, privacy checklist, safe config rollout, and a test-status table. |
