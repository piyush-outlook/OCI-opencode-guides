> Verified against OpenCode 2.6.4, .NET 10.0.116, Ubuntu 24.04, VS Code Remote - SSH — 2026-12-20.

# 10 — VS Code Remote-SSH Guide

Develop on the OCI VM from Windows with VS Code Remote-SSH while keeping all source code on the server.

## 1. Create the SSH alias first

The `oci-llm` alias does not exist yet. Add a `Host` block to `~/.ssh/config` on Windows:

```sshconfig
Host oci-llm
    HostName <VM_PUBLIC_IP>
    User ubuntu
    IdentityFile ~/.ssh/<KEY_NAME>
    IdentitiesOnly yes
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

Lock down the private key permissions in PowerShell:

```powershell
icacls "$env:USERPROFILE\.ssh\<KEY_NAME>" /inheritance:r /grant:r "$($env:USERNAME):(R)"
```

Verify the alias works:

```powershell
ssh oci-llm "hostname; whoami"
```

Why `IdentitiesOnly yes` matters: sshd has `MaxAuthTries 3`. Without `IdentitiesOnly`, the agent can offer several keys in a row, exhaust the attempts, and fail with "Too many authentication failures" even though the right key exists.

## 2. Install Remote - SSH and connect

1. On Windows VS Code, install the **Remote - SSH** extension (`ms-vscode-remote.remote-ssh`).
2. Run **Remote-SSH: Connect to Host...** from the Command Palette and choose `oci-llm`.
3. If asked for the remote platform, pick **Linux**.
4. Wait for the ARM64 VS Code Server to install on the VM.
5. Use **File > Open Folder** and open `/home/ubuntu/projects/<REPO>`.

Keep source on the server; nothing is cloned to Windows.

## 3. Install extensions remotely

Open the Extensions view and install in the remote host (**Install in SSH: oci-llm**):

- **C# Dev Kit** (`ms-dotnettools.csdevkit`)

Before installing, verify the remote toolchain in the integrated terminal:

```bash
dotnet --version
```

It should report `10.0.116`.

Notes:

- **C# Dev Kit license**: free for individuals, open-source, and academic use; paid in organizations.
- **IntelliCode for C# Dev Kit is optional** and not required — skip it if you don't need it.
- **ARM64 caveat**: some third-party extensions have no ARM64 Linux build; check compatibility before installing.
- Roslyn is heavy on a 2-OCPU VM — avoid running heavy builds or Playwright in OpenCode at the same time.

## 4. Settings and cleanup

User/remote settings snippet:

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

- `remote.SSH.remoteServerListenOnSocket` is optional. If the connection fails, set it back to `false`.
- `remote.restoreForwardedPorts` is optional; it restores previously forwarded ports on reconnect.
- Close extra remote windows when done to free memory.
- Run **Remote-SSH: Kill VS Code Server on Host...** to stop a stuck or unused server.
- `~/.vscode-server` grows over time and housekeeping does **not** prune it.

## 5. Port forwarding

- **5099** — dev app
- **3001** — future FreeLLMAPI
- **4096** — OpenCode web server (see warning below)

`./scripts/verify.sh` starts and stops the app by itself. For a manual preview, run the app on loopback:

```bash
ASPNETCORE_URLS=http://127.0.0.1:5099 dotnet run --project Pilot.csproj --no-launch-profile
```

Then forward port **5099** in the VS Code **Ports** panel.

For persistent forwarding in `~/.ssh/config`:

```sshconfig
LocalForward 127.0.0.1:3001 127.0.0.1:3001
```

For an ad hoc forward on the command line:

```powershell
ssh -L 5099:127.0.0.1:5099 oci-llm
```

Warning: forwarding **4096** bypasses Cloudflare Access and still requires the server password (`<OPENCODE_PASSWORD>`). Only do this deliberately.

## 6. OpenCode CLI in the integrated terminal

`--standalone` works without any password:

```bash
opencode run --standalone --model <provider/model> "..."
opencode --standalone
```

`--server http://127.0.0.1:4096` requires `<OPENCODE_PASSWORD>` in the environment:

```bash
export OPENCODE_PASSWORD="$(sudo sed -n 's/^OPENCODE_PASSWORD=//p' /etc/opencode.env | head -n 1)"
```

Do not put that in `~/.bashrc` and never print the value.

A bare `opencode` with no flag spawns the CLI daemon on port **49374**; stop it with:

```bash
opencode service stop
```

Git notes:

- `git push` prompts for approval in the web UI; that is expected.
- The VS Code GUI git buttons may hide passphrase prompts — prefer the integrated terminal.
- The local `.githooks/pre-push` only applies after running `git config core.hooksPath .githooks` in that clone.

## 7. Troubleshooting

### UNPROTECTED PRIVATE KEY FILE

Fix the key permissions in PowerShell:

```powershell
icacls "$env:USERPROFILE\.ssh\<KEY_NAME>" /inheritance:r /grant:r "$($env:USERNAME):(R)"
```

### Connection or install failures

Open the **Output** panel and select **Remote - SSH** for detailed logs. If the server is stuck, run **Remote-SSH: Kill VS Code Server on Host...** and reconnect.

### Too many authentication failures

sshd has `MaxAuthTries 3`. Make sure the host block has `IdentitiesOnly yes` so only the configured key is offered.

### Banned by fail2ban

The fail2ban jail has `bantime 1h`, `findtime 10m`, `maxretry 5`.

- Recover from a different network (for example a phone hotspot) or the OCI serial console — **not** Cloud Shell, which has no key.
- Unban an IP on the VM:

```bash
sudo fail2ban-client set sshd unbanip <IP>
```

## 8. Second PC

Either copy the existing key and fix its permissions with the `icacls` command above, or — better — generate a new ed25519 key on the second PC and append its `.pub` to `~/.ssh/authorized_keys` on the VM so each machine's access can be revoked independently.
