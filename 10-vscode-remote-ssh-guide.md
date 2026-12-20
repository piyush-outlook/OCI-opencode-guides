> Verified against OpenCode 2.6.4, .NET 10.0.116, Ubuntu 24.04, VS Code Remote - SSH — 2026-12-20.

# 10 — VS Code Remote-SSH Guide

Connect to the OCI VM from Windows 11 with VS Code Remote - SSH while the OpenCode web UI remains the agent chat surface.

## 1. Why Remote - SSH

- The VS Code Server runs on the VM and the Windows client connects over TCP 22 — no new firewall rules (ufw allows only 22/tcp).
- Source code stays on the server; nothing is cloned to Windows.
- The OpenCode web UI remains the agent chat surface. Remote - SSH gives you the editor, terminal, and port preview.

## 2. One-time Windows setup (PowerShell)

Windows 11 already ships the OpenSSH client; check it:

```powershell
ssh -V
```

Create `%USERPROFILE%\.ssh\config` (it may not exist yet) and add the `oci-llm` host block:

```sshconfig
Host oci-llm
    HostName <VM_PUBLIC_IP>
    User ubuntu
    IdentityFile ~/.ssh/<KEY_NAME>
    IdentitiesOnly yes
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

Windows OpenSSH enforces ACLs on the config file as well as the key. Fix both:

```powershell
icacls "$env:USERPROFILE\.ssh\config" /inheritance:r /grant:r "$($env:USERNAME):(F)"
icacls "$env:USERPROFILE\.ssh\<KEY_NAME>" /inheritance:r /grant:r "$($env:USERNAME):(R)"
```

The error `Bad owner or permissions on C:\Users\<WINDOWS_USER>/.ssh/config` is caused by inherited ACEs from another account, not by the key itself. Removing inheritance and granting only your Windows account fixes it.

`IdentitiesOnly yes` matters because sshd runs with `MaxAuthTries 3`. An SSH agent offering several keys can exhaust the attempts and trigger `Too many authentication failures` even when the right key is present.

Verify:

```powershell
ssh oci-llm "hostname; whoami; dotnet --version"
```

It must print the instance name, `ubuntu`, and `10.0.116`.

## 3. Install Remote - SSH

Install the extension either from PowerShell:

```powershell
code --install-extension ms-vscode-remote.remote-ssh
```

or from the Extensions panel (publisher **Microsoft**).

Then press `Ctrl+Shift+P` → **Remote-SSH: Connect to Host...** → `oci-llm` → **Linux** if asked.

The first connection downloads the ARM64 VS Code Server. When connected, the bottom-left badge becomes `SSH: oci-llm`. This opens a second VS Code window; the existing local workspace stays open untouched.

## 4. Open the project

In the SSH window, choose **File > Open Folder** → `/home/ubuntu/projects/<REPO>` → trust the authors.

Do not open a local Windows clone of the same repo — one copy lives on the VM.

## 5. Extensions installed remotely

In the SSH window, open Extensions → **C# Dev Kit** (`ms-dotnettools.csdevkit`) → **Install in SSH: oci-llm**. The Windows install does not carry over to the remote host.

- Check the license: free for individuals, open source, and academic use; paid in organizations.
- Verify `dotnet --version` in the remote terminal first (`10.0.116`).
- **IntelliCode for C# Dev Kit** is optional and not required — skip it.
- ARM64 caveat: some third-party extensions may not support ARM64 Linux.
- Roslyn is heavy on 2 OCPU — avoid running heavy builds or Playwright at the same time as the agent.

## 6. Lightweight settings

Open User settings JSON with `Ctrl+Shift+P` → **Preferences: Open User Settings (JSON)** and add:

```json
{
  "remote.SSH.remoteServerListenOnSocket": true,
  "remote.restoreForwardedPorts": true,
  "files.watcherExclude": {
    "**/.git/objects/**": true,
    "**/.git/subtree-cache/**": true,
    "**/bin/**": true,
    "**/obj/**": true,
    "**/node_modules/**": true
  }
}
```

- `remote.SSH.remoteServerListenOnSocket` is optional. If the connection fails after enabling it, set it back to `false`.
- `remote.restoreForwardedPorts` is optional; it restores previously forwarded ports on reconnect.

Cleanup:

- Close extra remote windows when finished.
- Run **Remote-SSH: Kill VS Code Server on Host...** to stop an unused or stuck server.
- `~/.vscode-server` grows across updates, and the housekeeping timer does not prune it.

## 7. Previewing apps with port forwarding

- **5099** — dev app
- **3001** — future FreeLLMAPI

`./scripts/verify.sh` starts and stops the app by itself. For a preview, run the app manually on loopback:

```bash
ASPNETCORE_URLS=http://127.0.0.1:5099 dotnet run --project <PROJECT>.csproj --no-launch-profile
```

Then forward port **5099** in the VS Code **Ports** panel and open `http://localhost:5099`.

Persistent forwarding in `~/.ssh/config`:

```sshconfig
LocalForward 127.0.0.1:3001 127.0.0.1:3001
```

Ad hoc form:

```powershell
ssh -L 5099:127.0.0.1:5099 oci-llm
```

Note: forwarding **4096** (the OpenCode API) bypasses Cloudflare Access and still requires the server password (`<OPENCODE_PASSWORD>`), so prefer the web UI.

## 8. OpenCode coexistence in the integrated terminal

The integrated terminal runs on the VM.

- `opencode run --standalone --model <provider/model> "..."` or `opencode --standalone` works with no password and leaves nothing running.
- `--server http://127.0.0.1:4096` attaches to the systemd server and shares sessions with the web UI, but requires `<OPENCODE_PASSWORD>` in the environment:

  ```bash
  export OPENCODE_PASSWORD="$(sudo sed -n 's/^OPENCODE_PASSWORD=//p' /etc/opencode.env | head -n 1)"
  ```

  Do not add that to `~/.bashrc` and do not print the value.
- A bare `opencode` with no flag spawns the CLI daemon on port **49374**; stop it with:

  ```bash
  opencode service stop
  ```

- `git push` asks for approval in the web UI. The `.githooks/pre-push` guard only applies after `git config core.hooksPath .githooks` in that clone.

## 9. Troubleshooting

### Permission errors (config or key)

```powershell
icacls "$env:USERPROFILE\.ssh\config" /inheritance:r /grant:r "$($env:USERNAME):(F)"
icacls "$env:USERPROFILE\.ssh\<KEY_NAME>" /inheritance:r /grant:r "$($env:USERNAME):(R)"
```

### Connection or server-install failure

Open **Output** → **Remote - SSH** for the failure line. Then run **Remote-SSH: Kill VS Code Server on Host...** and reconnect.

### Too many authentication failures

sshd uses `MaxAuthTries 3`. Use `IdentitiesOnly yes` in the host block so only the configured key is offered.

### fail2ban ban

The fail2ban jail is configured with `bantime 1h`, `findtime 10m`, `maxretry 5`. Recover from a different network (for example a phone hotspot) or the OCI serial console — **not** Cloud Shell, which does not hold the private key. Unban with:

```bash
sudo fail2ban-client set sshd unbanip <IP>
```

### VS Code Server disk footprint

`~/.vscode-server` grows across updates and can consume disk. Disconnect first, then remove old server versions while disconnected.

## 10. Second Windows PC

Either copy the key and run the same `icacls` steps, or — better — generate a new ed25519 key on that machine and append its `.pub` line to `~/.ssh/authorized_keys` on the VM so each machine can be revoked independently.
