# 02 — OpenCode Web UI Guide

A beginner-friendly guide to the OpenCode web UI at **https://opencode.yettolearn.dev**.

## Signing in

There are two layers of authentication:

1. **Cloudflare Access** — enter your allowed email (`<YOUR_ALLOWED_EMAIL>`) and use the **One-time PIN** sent to that address.
2. **Server password** — enter the server password (`<OPENCODE_PASSWORD>`). If a username field is shown, use `opencode`.

Pairing codes and `opencode pair` belong to the OpenCode desktop app, not this web UI.

## What runs behind the UI

- OpenCode **2.6.4**, managed by systemd and bound to `127.0.0.1:4096`.
- Only **22/tcp** is public. `http://80.225.223.67:4096` must time out — that is expected; the UI is reached through the HTTPS URL above.

## Models and agents

| Role | Model |
| --- | --- |
| Default / plan / build / verifier | `google/gemini-flash-lite-latest` |
| Reviewer | `nvidia/nvidia/nemotron-3.5-super-vl-120b-a12b` |
| Fallback | `openrouter/nvidia/nemotron-3.5-super-vl:free` |
| Emergency only | Groq `gpt-oss-120b` |

The UI exposes:

- **Build vs Plan agents** — Build edits files and runs commands; Plan is for thinking through changes before editing.
- **Subagents** — `reviewer` checks a diff against acceptance criteria and is read-only; `verifier` inspects screenshots/UI evidence.
- **Model selector** — pick a model if needed, though the defaults above are already configured.

## Working in a session

- **Workspace folder switching** — point the session at the repo you want to work on (for a new repo, `~/projects/<REPO_NAME>`).
- **`@`** — reference file context.
- **`/`** — slash commands.
- **`!`** — shell mode.
- **`/undo`** — undo the last change.
- **Persistence** — sessions survive `systemctl restart opencode`.

## Troubleshooting

### 502 / 1033

The Cloudflare tunnel or hostname is misconfigured. Check the tunnel and hostname configuration on the server.

### 401

Wrong server password. Extract only the first line of the password value to compare:

```bash
sudo sed -n 's/^OPENCODE_PASSWORD=//p' /etc/opencode.env | head -n 1
```

Never print the whole environment file or paste the value anywhere.

### Access session expired

Redo the Cloudflare Access One-time PIN flow.

### Rotating the server password

Edit `/etc/opencode.env` (never print its value), then restart the service:

```bash
sudo systemctl restart opencode
```

## Toolchain on the server

- .NET SDK **10.0.116**
- EF Core pinned **10.0.16**
- Playwright **1.66.1**
