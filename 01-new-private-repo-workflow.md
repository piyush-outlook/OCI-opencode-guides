# 01 — New Private Repo Workflow

This guide covers turning a newly created private GitHub repo into a ready-to-work project under `~/projects/<REPO_NAME>`.

## 1. OpenCode UI or SSH?

- **OpenCode UI** (`https://opencode.yettolearn.dev`): use it for day-to-day work inside an existing repo — planning, editing, running `/` commands, and reviewing diffs/screenshots. It is the default once the workspace folder is switched to the new repo.
- **SSH**: use it for one-time bootstrap steps that need interactive auth or system-level setup — cloning a repo that still needs credentials, copying files from `~/oci-setup/`, tailoring `AGENTS.md`, and configuring git hooks. Avoid pasting secrets into the UI.

## 2. Clone into `~/projects/<REPO_NAME>`

Over SSH (or in the OpenCode terminal), from your home directory:

```bash
cd ~/projects
git clone git@github.com:OWNER/<REPO_NAME>.git
cd ~/projects/<REPO_NAME>
```

SSH keys handle clone and push. Do not store a GitHub token in the repo.

## 3. Copy template and repo scripts

Copy the base template files into the repo root:

```bash
cd ~/projects/<REPO_NAME>
cp -a ~/oci-setup/template/. .
```

This brings in `global.json`, `.gitignore`, and `.githooks/pre-push`.

Copy the repo-level helper scripts and make them executable:

```bash
mkdir -p scripts
cp ~/oci-setup/scripts/clean.sh ~/oci-setup/scripts/verify.sh scripts/
chmod +x scripts/clean.sh scripts/verify.sh
```

Repo scripts live in `./scripts/` and are executed directly, so they only need `chmod +x`.

The `sudo install -m 755` form is **only** for installing system-wide scripts into `/usr/local/bin`, for example:

```bash
sudo install -m 755 ~/oci-setup/scripts/housekeeping.sh /usr/local/bin/housekeeping
```

Do not use `sudo install` for the repo's `scripts/` directory.

## 4. Tailor `AGENTS.md`

`AGENTS.md` is project-specific; there is no template file to copy verbatim. Start from the project template and adapt it:

```bash
cp ~/oci-setup/config/AGENTS.project.md AGENTS.md
```

Then edit `AGENTS.md` to replace the placeholders:

- Project name and one-sentence description
- Stack: .NET version (match `global.json`), ASP.NET Core project type, database, test framework
- Commands and layout (keep them accurate for the real repo)
- Repo-specific rules: schema changes regenerate `docs/sql/schema.sql` in the same commit, dev server binds `127.0.0.1:<port>`, migrations are reviewed before applying, and anything the agent must not touch

## 5. Push the initial scaffold to `main` BEFORE enabling the hook

The `.githooks/pre-push` hook blocks direct pushes to `main` (and `master`) by design. Push the initial scaffold first, then enable the hook:

```bash
git add .
git commit -m "Initial scaffold"
git push -u origin main
```

Only after that succeeds:

```bash
git config core.hooksPath .githooks
```

From this point on, every change goes through a feature branch and a pull request:

```bash
git switch -c feature/<name>
# ... changes, commit ...
git push -u origin feature/<name>
```

If you enable the hook first, the initial push will be rejected with `BLOCKED: direct push to main`.

## 6. Switch the OpenCode UI workspace folder

1. Open `https://opencode.yettolearn.dev` and sign in.
2. Switch the workspace folder to `~/projects/<REPO_NAME>`.
3. Confirm the session is working in the new repo before starting work.

## 7. Fine-grained PAT scope

SSH handles `git clone` and `git push`. A fine-grained personal access token is only needed for GitHub API operations such as `gh pr create`:

- **Contents**: Read and write
- **Pull requests**: Read and write

Without **Administration** permission, calls to the branch-protection API return **403**. That is expected: branch protection is not required here, because the repo's `.githooks/pre-push` hook enforces the no-direct-push-to-main rule.
