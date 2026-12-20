# 04 — Adding Free Models Guide

How to connect new providers and endpoints, find and test new free models, and roll out config changes safely.

## Current server snapshot

Metadata inspected with `--standalone` (no background daemon left behind):

- **Stored credentials (`opencode auth list --standalone`)**: Gemini API key, Groq, Mistral, Nvidia, OpenRouter — each source shown as `stored`.
- **Available models (`opencode models --standalone`)**: 417 lines total — openrouter 346, google 20, mistral 18, nvidia 16, opencode 10, groq 7.
- **`:free` models**: 12 (see the filter commands in section 2).
- **Active agents (`opencode debug agents --standalone`)**:
  - `build`, `plan`, `verifier` → `google/gemini-flash-lite-latest`
  - `reviewer` → `nvidia/nvidia/nemotron-3.5-super-vl-120b-a12b`
  - `reviewer` and `verifier` deny `edit` and `shell` on `*`
  - `plan` denies `edit` except `/home/ubuntu/.opencode/plan/*`
  - Secret reads (`*.env`, `*.env.*`) are `ask`; shell patterns such as `sudo`, `rm -rf /`, `opencode auth export`, and force-push are `deny`; `git push` and `gh pr create` are `ask` (Build allows `gh pr create`)

## 1. Adding a brand-new provider API key vs a custom OpenAI-compatible provider

### Brand-new provider API key

Run the interactive login as the user, over SSH or via the TUI `/connect` command:

```bash
opencode auth login
```

This is interactive — the agent cannot run it. In OpenCode v2, credentials live in the SQLite `opencode.db`, which is never hand-edited. Do not read or print that database or stored keys.

### Custom OpenAI-compatible endpoint

For a future endpoint such as FreeLLMAPI at `127.0.0.1:3001/v1`, declare it in `~/.config/opencode/opencode.jsonc`:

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

`{env:VAR}` and `{file:...}` substitutions are supported in v2 config text, so secrets can be referenced without pasting values into `opencode.jsonc`.

## 2. Discovering and testing new free models

List providers and free models:

```bash
opencode models --standalone | cut -d/ -f1 | sort | uniq -c | sort -rn
opencode models --standalone | grep -E ':free$'
```

A plain `"reply ok"` prompt proves nothing: it exercises no tool loop, no streaming, and no vision. Use the tests below.

### Tool-loop test (ephemeral server, no duplicate daemon)

```bash
timeout 180 opencode run --standalone --auto --model <provider/model> \
  "Use the write tool to create /tmp/oc-loop.txt containing exactly DONE, then read it back and reply with only its contents."
```

**PASS** = both tool calls succeed and the final answer is exactly `DONE` within the timeout.

Do **not** use `--server http://127.0.0.1:4096` in agent-run tests: the systemd server requires `<OPENCODE_PASSWORD>` and the agent cannot read `/etc/opencode.env`. That variant is for the user only.

### Vision test for verifier candidates

```bash
timeout 180 opencode run --standalone --auto --model <provider/model> \
  --file ~/projects/pilot/docs/evidence/items.png \
  "Reply with only the page title shown in this image."
```

PASS = the reply matches the page title in the screenshot. The `verifier` subagent inspects screenshots/UI evidence; the `reviewer` checks diffs read-only.

## 3. Privacy and data-retention checklist

Before sending private repo code to a free tier:

- Check the provider's free-tier training and logging terms.
- Prefer providers that do not train on inputs.
- Never put secrets, keys, or customer data in prompts.
- Remember that prompts may include repo code, file contents, and screenshots.

## 4. Safe config rollout

1. Edit `~/.config/opencode/opencode.jsonc`.
2. Mirror it to `~/oci-setup/config/opencode.jsonc`.
3. Validate the config:

   ```bash
   opencode debug agents --standalone
   ```

4. Restart the service (**user-only step**, the agent has no sudo):

   ```bash
   sudo systemctl restart opencode
   ```

### Current reality (do not overstate separation)

- Default / plan / build / verifier: `google/gemini-flash-lite-latest`
- Reviewer: `nvidia/nvidia/nemotron-3.5-super-vl-120b-a12b`
- Fallback: `openrouter/nvidia/nemotron-3.5-super-vl:free`
- Emergency-only: Groq `openai/gpt-oss-120b` (`groq/openai/gpt-oss-120b`)

## 5. Tested Model Status

| Model ID | Status | Tool-loop | Vision | Quota/ITPM notes | Recommended role |
| --- | --- | --- | --- | --- | --- |
| `google/gemini-flash-lite-latest` | Active | Pass | Pass | Free tier; worked on this box for text, tools, and vision | Default / plan / build / verifier |
| `nvidia/nvidia/nemotron-3.5-super-vl-120b-a12b` | Active | Pass | Vision endpoint failed safety screening on this box | Free tier; use for diff review, not screenshots | Reviewer |
| `openrouter/nvidia/nemotron-3.5-super-vl:free` | Fallback | Untested | Untested | `:free` alias; free-tier quota/availability risk | Fallback |
| `groq/openai/gpt-oss-120b` | Emergency-only | Pass (works on this box) | N/A | Free tier ~8000 TPM vs OpenCode baseline ~7.3k TPM | Emergency fallback, not assigned |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
