> Verified against OpenCode 2.6.4, .NET 10.0.116, EF Core 10.0.16, Playwright 1.66.1, Ubuntu 24.04 — 2026-12-20.

# 05 — PR and Verification Loop

The daily per-feature workflow: plan → build → verify → screenshot → review → PR. The user merges; the agent never merges or pushes to `main`.

## 1. Start on a feature branch

Switch the OpenCode UI workspace folder to `~/projects/<REPO_NAME>`, then branch from updated `main`:

```bash
cd ~/projects/<REPO_NAME>
git checkout main
git pull --ff-only
git checkout -b feat/<SHORT_NAME>
```

## 2. Plan first

Use the **Plan** agent to restate the request as numbered, testable acceptance criteria. Plan is read-only (it denies edits outside its plan directory), so this is where scope and checks are agreed. **Never start coding before the acceptance criteria exist.**

## 3. Build in small commits

Implement on `feat/<SHORT_NAME>` in small, focused commits. Keep changes surgical and follow the repo's `AGENTS.md`. If a schema change is involved, regenerate `docs/sql/schema.sql` in the same commit.

## 4. Verify with `./scripts/verify.sh`

The script exits non-zero on any failure and ends with `PASS`. It:

1. Runs `dotnet restore`.
2. Builds with `dotnet build -c Debug --no-restore`.
3. Looks for a `*Tests.csproj` (within depth 4, skipping `obj/` and `bin/`). Runs `dotnet test <project> -c Debug --nologo` **only when one exists**; otherwise prints `(no test project)`. A failing test fails the run.
4. Starts the app on `127.0.0.1:5099` with `ASPNETCORE_ENVIRONMENT=Development` and `--no-launch-profile`, so it never binds a public interface or uses launchSettings.
5. Polls `/`, curls it, and expects the `EXPECT` status (default `200`). On mismatch it tails the app log and exits non-zero.
6. Reports `/health` (or `HEALTH_PATH`) as optional — it does not fail on a non-200.
7. Frees the port on exit by killing the app and, if `fuser` is available, freeing `${PORT}/tcp`.

Environment overrides:

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `5099` | Port bound on `127.0.0.1` |
| `PROJECT` | first `*.csproj` within depth 3 (excluding `obj/`, `bin/`) | Project to run |
| `EXPECT` | `200` | Space-separated acceptable status codes for `/`, e.g. `EXPECT="200 302" ./scripts/verify.sh` for apps that redirect to `/login` |
| `HEALTH_PATH` | `/health` | Optional endpoint whose status is reported |

## 5. Screenshot evidence with Playwright

Playwright 1.66.1 ships **no** `playwright.sh`. Use the bundled Node CLI:

```bash
NODE=./bin/Debug/net10.0/.playwright/node/linux-arm64/node
CLI=./bin/Debug/net10.0/.playwright/package/cli.js
"$NODE" "$CLI" screenshot --viewport-size=1280,900 http://127.0.0.1:5099/ <SCREENSHOT_PATH>
```

- The browser lives in `~/.cache/ms-playwright` (Chromium + headless shell + ffmpeg, ~709 MB, installed 2026-12-20).
- `install-deps chromium` needs root and was run once by the user over SSH; the agent cannot run it.
- The agent can run `"$NODE" "$CLI" install chromium` without sudo if the browser binaries are missing.
- Start the app on loopback before the shot and stop it afterwards.
- Save screenshots under `docs/evidence/`; `<SCREENSHOT_PATH>` is the committed file path and must be committed.

## 6. Verifier subagent (visual evidence)

Give the **verifier** subagent the screenshot path plus the numbered acceptance criteria. It runs on `google/gemini-flash-lite-latest` (vision verified) and must return **PASS/FAIL per criterion**. Never self-approve visual work.

## 7. Reviewer subagent (diff review)

Give the **reviewer** subagent the review scope:

```bash
git diff main...HEAD
```

It is read-only and runs on `nvidia/nvidia/nemotron-3.5-super-vl-120b-a12b`. It is **text-only** — its vision endpoint fails safety screening — so never attach screenshots to the reviewer. Reviewer checks the diff against the acceptance criteria without editing files.

## 8. Fix loop

If the verifier or reviewer reports a defect, fix it and re-verify. **Maximum 3 iterations**, then stop and report the blocker with what was tried. Do not claim success while any criterion is unverified.

## 9. Open the PR

Commit on the feature branch, then push:

```bash
git push -u origin feat/<SHORT_NAME>
```

The UI asks for approval; that is expected. Confirm it is a feature branch, never `main`.

Create the PR with:

```bash
gh pr create --base main --head feat/<SHORT_NAME> \
  --title "<title>" \
  --body "<criteria + evidence>"
```

The PR body must contain:

- The numbered acceptance criteria
- `curl` output for the checked page
- `verify.sh` result
- Screenshot path (`<SCREENSHOT_PATH>`)
- Verifier verdict (PASS/FAIL per criterion)
- Reviewer notes

The **user** merges `main` on GitHub. The agent never merges and never pushes to `main`.

## 10. Guardrails

- `.githooks/pre-push` blocks pushes to `main`/`master` by design.
- It only works after `git config core.hooksPath .githooks` is set in that clone — a fresh clone is unprotected until then.
- `git push --no-verify` skips the pre-push hook — **do not use it**.
- `git commit --no-verify` only skips pre-commit hooks, not the pre-push hook.
- Push approval prompts are expected; never bypass them.

## 11. Recovery

- `/undo` in the UI reverts the last snapshot-backed change (requires `"snapshots": true` in `opencode.jsonc`) and does **nothing** after a push.
- Before push: use `/undo` or `git restore`.
- After push: fix forward with another commit on the same branch.
- After merge: revert the PR or open a follow-up PR.

## 12. Completed example

PR #1 in `piyush-outlook/pilot` added the `/health` endpoint and a SQLite-backed `/Items` page. The verifier subagent returned PASS, and the user merged it as commit `4374982`.
