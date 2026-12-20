> Verified against OpenCode 2.6.4, .NET 10.0.116, EF Core 10.0.16, Playwright 1.66.1, Ubuntu 24.04 — 2026-12-20.

# 09 — Prompting Cheatsheet

## 1. New ASP.NET Core MVC feature

Use when: starting a new feature (controller/model/view or API endpoint) in `~/projects/<REPO_NAME>`.

```
Workspace folder: ~/projects/<REPO_NAME>. Branch: feat/<SHORT_NAME> (from updated main; never main).
Task: implement <feature description> in ASP.NET Core MVC (.NET 10.0.116) using <controller/model/view or API endpoint details>.
Plan first: restate the request as numbered, testable acceptance criteria. Do not start coding until they exist.
Implement the smallest change satisfying each criterion. Run ./scripts/verify.sh (add PORT=, PROJECT=, EXPECT=, HEALTH_PATH= overrides if needed).
Run the app on 127.0.0.1:5099, capture <SCREENSHOT_PATH> in docs/evidence/ with the bundled Playwright CLI, and stop the app.
Ask the verifier subagent to inspect <SCREENSHOT_PATH> against the numbered criteria and return PASS/FAIL per criterion.
Ask the reviewer subagent to review `git diff main...HEAD` (text-only; do not attach screenshots).
Commit, push feat/<SHORT_NAME> (approval expected), and open a PR with gh pr create --base main --head feat/<SHORT_NAME>.
PR body must include: numbered acceptance criteria, curl output, verify.sh result, screenshot path <SCREENSHOT_PATH>, verifier verdict, reviewer notes. Never push main or merge.
```

## 2. Bug reproduction first

Use when: fixing a reported bug.

```
Bug: <symptom and reproduction steps>.
First write a failing xUnit test that reproduces it. Confirm it fails for the expected reason.
If the repo has no test project yet, STOP and ask the user before adding one.
Then fix the bug and confirm the test passes. Run ./scripts/verify.sh and report the result.
Keep the test in the PR and follow the feature branch + PR loop.
```

## 3. EF Core migration + SQL

Use when: changing the EF Core model or schema.

```
Schema change: <describe model change>.
Keep EF Core packages pinned to 10.0.16. NuGet latest is 11.x, which targets net11.0 and fails with NU1202 on the .NET 10 SDK.
Run: dotnet ef migrations add <Name>
Then: dotnet ef migrations script -o docs/sql/schema.sql
SQLite rejects --idempotent, so do not pass it here; note this deviation in the PR body.
Commit the migration files and docs/sql/schema.sql together in the same commit. Run ./scripts/verify.sh and include the result in the PR.
```

## 4. Switch SQLite to Docker Postgres

Use when: moving a project from SQLite to PostgreSQL in Docker.

```
Switch ~/projects/<REPO_NAME> from SQLite to Docker Postgres.
Compose port: publish with -p 127.0.0.1:5432:5432 only — never publish 5432 on all interfaces, because Docker bypasses ufw.
Connection string: put it in dotnet user-secrets or an environment variable, never in the repo.
Update EF Core provider/migrations, regenerate docs/sql/schema.sql, and keep scripts/clean.sh relevant to the Postgres/container workflow.
Free-tier reminder: check provider training/logging terms before sending code; prefer providers that do not train on inputs; never put secrets or connection strings in prompts.
Run ./scripts/verify.sh and follow the feature branch + PR loop.
```

## 5. Disk audit

Use when: checking server disk pressure before or after large operations.

```
Check disk usage:
df -h /
du -sh ~/projects/* ~/.cache/* ~/backups 2>/dev/null | sort -h
docker system df
Rule: if / has under 20 GB free, run ./scripts/clean.sh in the affected project (it removes containers/images/build output and never touches source).
Report the numbers and what was cleaned.
```

## 6. Invoke verifier cleanly

Use when: UI/screenshot evidence needs an independent check.

```
Verifier subagent: inspect <SCREENSHOT_PATH> against these numbered acceptance criteria:
1. <criterion>
2. <criterion>
3. <criterion>
Return PASS or FAIL for each criterion, citing what is visible in the screenshot. Maximum 3 fix/re-verify iterations; if still failing, report the blocker and what was tried.
```

## 7. Invoke reviewer cleanly

Use when: checking a feature diff before opening or updating a PR.

```
Reviewer subagent: review `git diff main...HEAD` against these numbered acceptance criteria:
1. <criterion>
2. <criterion>
3. <criterion>
Text-only review: never attach screenshots or images — the reviewer model rejects image input.
Report defects by file/line and PASS/FAIL per criterion. Maximum 3 fix/re-review iterations.
```

## 8. Weekly usage check

Use when: doing the weekly model-usage and cost review.

```
Run `opencode stats --help` first to confirm the flags; never invent flags that are not listed.
Then run:
opencode stats --models --cost --days 7 --standalone
Summarize usage and cost without printing credentials, keys, or prompt contents.
```

## 9. Guide pointers

- New repo setup: [01-new-private-repo-workflow.md](01-new-private-repo-workflow.md).
- Web UI walkthrough: [02-opencode-web-ui-guide.md](02-opencode-web-ui-guide.md).
- AGENTS.md load order and starter: [03-agents-md-guide.md](03-agents-md-guide.md).
- Free models and testing: [04-adding-free-models-guide.md](04-adding-free-models-guide.md).
- PR and verification loop: [05-pr-and-verification-loop.md](05-pr-and-verification-loop.md).
- Security: 06 (planned).
- Ops: 07 (planned).
- Upgrades: 08 (planned).
