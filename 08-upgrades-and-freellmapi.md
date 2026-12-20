> Verified against OpenCode 2.6.4, .NET 10.0.116, EF Core 10.0.16, Playwright 1.66.1, Ubuntu 24.04 — 2026-12-20.

# 08 — Upgrades and FreeLLMAPI

How to upgrade OpenCode and project toolchains safely, plus what is known about the planned local FreeLLMAPI endpoint.

## 1. Before upgrading OpenCode

Current server setup:

- OpenCode **v2.6.4**, installed under `/home/ubuntu/.opencode/bin/opencode`, run by systemd from `/home/ubuntu` as user `ubuntu`.
- Service binds `127.0.0.1:4096`; only `22/tcp` is public.
- Config: `~/.config/opencode/opencode.jsonc` (mirror to `~/oci-setup/config/opencode.jsonc`).
- Systemd unit: `~/oci-setup/config/opencode.service`.
- Credentials live in the SQLite `opencode.db` — never hand-edit or print it.
- Backups go to `~/backups` via the backup timer/script; do not print or copy secrets out of them.

Before upgrading (user runs these over SSH):

1. Confirm the nightly backup ran. Do not read or print backup contents.
2. Note the current version:

   ```bash
   opencode --version
   ```

3. Check the config still parses and agents load:

   ```bash
   opencode debug agents --standalone
   ```

4. Save any local config changes and confirm `~/.config/opencode/opencode.jsonc` matches `~/oci-setup/config/opencode.jsonc`.

## 2. Upgrading OpenCode (user-run)

`opencode upgrade --help` on v2.6.4 lists the `target` argument and `--method` choices (`curl`, `npm`, `pnpm`, `bun`, `yarn`, `vp`, `brew`, `winget`).

Upgrade to latest or pin a specific version:

```bash
opencode upgrade
# or pin / roll back to a known version:
opencode upgrade 2.6.4
```

If the install method must be forced:

```bash
opencode upgrade --method curl
```

After upgrading:

1. Check the version:

   ```bash
   opencode --version
   ```

2. Validate the config and agent permissions:

   ```bash
   opencode debug agents --standalone
   ```

3. Confirm providers and models are still visible (metadata only; never run `opencode auth export`):

   ```bash
   opencode auth list --standalone
   opencode models --standalone | cut -d/ -f1 | sort | uniq -c | sort -rn
   ```

4. Restart the systemd service (**user-only**, the agent has no sudo):

   ```bash
   sudo systemctl restart opencode
   ```

5. Open the web UI and confirm sign-in and sessions work.

### Rollback

- Reinstall the previous version, e.g. `opencode upgrade 2.6.4`, then `sudo systemctl restart opencode`.
- If config compatibility is the problem, restore the last known-good `opencode.jsonc` and re-validate with `opencode debug agents --standalone`.
- Restore `opencode.db` only from the backup with the service stopped; never hand-edit it or print its contents.

## 3. Upgrading project toolchains

- **.NET SDK**: currently `10.0.116`; check with `dotnet --version`. Keep `global.json` aligned when changing SDK versions.
- **EF Core**: pinned to `10.0.16`. NuGet latest is 11.x, which targets `net11.0` and fails with `NU1202` on the .NET 10 SDK — do not bump EF Core past 10.0.16 until the SDK moves to 11.
- **Playwright**: currently `1.66.1`; browsers live in `~/.cache/ms-playwright` (Chromium + headless shell + ffmpeg, ~709 MB). Upgrade deliberately and re-run screenshot tests.
- **Schema changes**: regenerate `docs/sql/schema.sql` in the same commit with `dotnet ef migrations script -o docs/sql/schema.sql` (SQLite rejects `--idempotent`).
- **Disk check first**: run `df -h /`; if under 20 GB free, run `./scripts/clean.sh` in the project (source is never touched).
- After any project upgrade, run `./scripts/verify.sh` and follow the PR/verification loop in guide 05.

## 4. FreeLLMAPI (planned local endpoint)

FreeLLMAPI is planned as a local OpenAI-compatible endpoint on `127.0.0.1:3001/v1`. It is not active yet.

### Binding and access

- Bind it to `127.0.0.1:3001`, never `0.0.0.0`. If run in Docker, publish loopback only: `-p 127.0.0.1:3001:3001`.
- Remote preview from Windows uses SSH/VS Code forwarding only:

  ```sshconfig
  LocalForward 127.0.0.1:3001 127.0.0.1:3001
  ```

  Do not expose port 3001 publicly; ufw allows only `22/tcp`.

### OpenCode provider config

Declare the custom provider in `~/.config/opencode/opencode.jsonc` using `{env:...}` or `{file:...}` substitution — never paste the key into the file or repo:

```jsonc
{
  "provider": {
    "freellmapi": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "FreeLLMAPI",
      "options": {
        "baseURL": "http://127.0.0.1:3001/v1",
        "apiKey": "{env:FREELLMAPI_API_KEY}"
      },
      "models": {
        "<model-id>": { "name": "<Model display name>" }
      }
    }
  }
}
```

### Validate and roll out (user-run restart)

1. Mirror `~/.config/opencode/opencode.jsonc` to `~/oci-setup/config/opencode.jsonc`.
2. Validate:

   ```bash
   opencode debug agents --standalone
   ```

3. Restart the service (user-only):

   ```bash
   sudo systemctl restart opencode
   ```

4. Test each new model with the tool-loop and vision checks in guide 04, and update its **Tested Model Status** table.
5. Privacy checklist: check free-tier training/logging terms before sending private repo code; prefer providers that do not train on inputs; never put secrets in prompts.

### Current active model reality (unchanged)

- Default / plan / build / verifier: `google/gemini-flash-lite-latest`
- Reviewer: `nvidia/nvidia/nemotron-3.5-super-vl-120b-a12b`
- Fallback: `openrouter/nvidia/nemotron-3.5-super-vl:free`
- Emergency-only: Groq `openai/gpt-oss-120b` (`groq/openai/gpt-oss-120b`)
