# 03 — AGENTS.md Guide

How OpenCode loads agent instructions, what belongs in the global file versus each repo, and how to start a repo-level `AGENTS.md`.

## Load order

Verified in the OpenCode docs:

**Project instructions** (category 1):
1. Project `AGENTS.md` — used when present.
2. Project `CLAUDE.md` — fallback only when project `AGENTS.md` is absent.

**Global instructions** (category 2):
1. Global `~/.config/opencode/AGENTS.md` — used when present.
2. Global `~/.claude/CLAUDE.md` — fallback only when global `AGENTS.md` is absent.

Rules:

- The **first match wins** in each category. Having a project `AGENTS.md` means a project `CLAUDE.md` is not loaded; having `~/.config/opencode/AGENTS.md` means `~/.claude/CLAUDE.md` is not loaded.
- Set `OPENCODE_DISABLE_CLAUDE_CODE_PROMPT=1` to disable the `~/.claude/CLAUDE.md` import.

## What lives where

**Global `~/.config/opencode/AGENTS.md`** holds the portable working principles and server-wide rules:

- The four behavioural principles (Think before coding, Simplicity first, Surgical changes, Goal-driven execution)
- The verification protocol (acceptance criteria → smallest change → verify → max 3 iterations → feature branch + PR)
- Repo conventions that apply to every project here (secrets via user-secrets/env vars, schema regeneration, `.gitignore`, free-space check)
- Guardrails (loopback binding, no sudo/rm -rf/force-push/main push, inspect before installing, never send secrets to providers, verifier subagent check)

Keeping these only in the global file means they are maintained in one place, always loaded for every session, and not duplicated or allowed to drift across repos.

**Each repo's `AGENTS.md`** stays short and contains only project facts:

- What the app does, stack and pinned versions
- Exact commands (restore, build, run, test, migrations, clean, verify)
- Layout and repo-specific rules/quirks (e.g. migrations reviewed before applying, anything the agent must not touch)

Do not copy the global principles or verification protocol into repo files — they would duplicate the global file and risk divergent versions.

## Why rules are copied locally, not fetched from a URL

- In OpenCode v2, `instructions` in `opencode.jsonc` accepts local paths/globs, not remote URLs.
- Remote text is unpinned and untrusted: it can change without review and is a prompt-injection vector. Copy the guidelines into the repo, review them, and curate changes deliberately.

## Repo-level AGENTS.md starter

Based on `~/oci-setup/config/AGENTS.project.md`:

```markdown
# <Project name>

<One sentence: what this application does.>

## Stack

- .NET <version> (pinned in `global.json`)
- ASP.NET Core <MVC | Web API | Console>
- Database: <SQLite | Postgres | MongoDB>
- Tests: <xUnit / NUnit>

## Commands

| Purpose | Command |
| --- | --- |
| Restore | `dotnet restore` |
| Build | `dotnet build -c Debug` |
| Run | `dotnet run --project src/<Project>` |
| Test | `dotnet test` |
| New migration | `dotnet ef migrations add <Name>` |
| Regenerate SQL | `dotnet ef migrations script --idempotent -o docs/sql/schema.sql` |
| Clean | `./scripts/clean.sh` |
| Verify | `./scripts/verify.sh` |

## Layout

```
src/            application code
tests/          test projects
docs/sql/       generated schema.sql (committed)
scripts/        clean.sh, verify.sh
```

## Rules specific to this repo

- Schema changes regenerate `docs/sql/schema.sql` in the same commit.
- Dev server binds `127.0.0.1:<port>`.
- Migrations are reviewed before they are applied to a real database.
- <Anything the agent must not touch.>
```
