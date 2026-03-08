# OpenClaw Model Config and Image Hygiene

## 1) `openclaw.json` Location and Backup

Default config file path on Linux:

```bash
~/.openclaw/openclaw.json
```

Backup before changes:

```bash
mkdir -p ~/.openclaw
test -f ~/.openclaw/openclaw.json && cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.bak.$(date +%Y%m%d-%H%M%S) || true
```

## 2) Collect Model/Provider Information (Mandatory)

Collect this information before writing config:

- Provider key (`openai`, `anthropic`, `openrouter`, or custom provider name).
- API access method (env var name for API key; do not paste key in chat).
- Base URL (required for custom gateways and many proxy setups).
- API type for custom provider (`openai-completions`, `anthropic-messages`, or `openai-responses`).
- Primary model id to set as default.
- Optional fallback and background model ids.

## 3) Preferred Auto Flow (Recommended)

Use OpenClaw wizard to collect and write model config:

```bash
openclaw configure --section models
```

Then verify generated values:

```bash
openclaw config get models.providers --json
openclaw config get agents.defaults.model.primary --json
openclaw models status --json
openclaw doctor --json
```

## 4) CLI-Driven Flow (When Wizard Is Not Used)

Inspect currently configured providers:

```bash
openclaw config get models.providers --json
```

List available models for a specific provider:

```bash
openclaw models list --all --provider openai --json
```

Example provider override:

```bash
openclaw config set models.providers.openai.baseUrl https://openrouter.ai/api/v1
```

Set default primary model:

```bash
openclaw config set agents.defaults.model.primary openai/gpt-5.2
```

Re-validate:

```bash
openclaw models status --json
openclaw doctor --json
```

Model readiness pass gate (mandatory before declaring model setup done):

```bash
openclaw config get agents.defaults.model.primary --json
openclaw models status --json
openclaw doctor --json || openclaw doctor
openclaw agent --message "Reply exactly with MODEL_SETUP_OK."
```

Pass conditions:

1. Default primary model is explicitly set and matches intended provider.
2. `openclaw models status --json` does not show unresolved provider-in-use auth gap (for example, non-empty `missingProvidersInUse`).
3. `doctor` output has no blocking provider/auth failure.
4. Agent probe output contains `MODEL_SETUP_OK`.

## 4.1 Docker Network Reachability Gate (Mandatory for Docker installs)

When OpenClaw runs in Docker, model reachability must be verified from the gateway container context.

Run both checks:

```bash
# Host perspective (can be misleading if only this succeeds)
curl -fsS http://<model-host>:<port>/v1/models >/dev/null

# Gateway-container perspective (authoritative for agent runtime)
docker exec openclaw-openclaw-gateway-1 sh -lc 'curl -fsS http://<model-host>:<port>/v1/models >/dev/null'
```

If host succeeds but container fails:

1. Treat as Docker network topology issue, not model latency issue.
2. Put model service and OpenClaw gateway on a shared Docker network.
3. Prefer container DNS URL (for example `http://new-api:3000/`) for `baseUrl`.
4. Re-run `openclaw agent --message "Reply exactly with MODEL_SETUP_OK."`.

Validation hint:

- Check model service logs for requests from gateway network IP (for example `172.x.x.x`) during probe window.

False-pass guard:

- `openclaw models list --all --provider <provider> --json` only proves listability for that provider; it does not prove default-model readiness.
- If default model is `anthropic/...` but only `openai` list check succeeds, model setup is not complete.

## 4.2 API Protocol Compatibility Gate (chat/completions vs responses)

Use this gate when agent probe times out or upstream returns HTTP 400 unexpectedly.

Quick check (run from gateway-container context in Docker mode):

```bash
docker exec openclaw-openclaw-gateway-1 sh -lc '
  curl -sS -m 8 -o /tmp/cc.out -w "chat_http=%{http_code}\n" \
    -H "Authorization: Bearer <API_KEY>" -H "Content-Type: application/json" \
    -d "{\"model\":\"<MODEL>\",\"messages\":[{\"role\":\"user\",\"content\":\"Reply exactly with MODEL_SETUP_OK.\"}],\"max_tokens\":80}" \
    http://<model-host>:<port>/v1/chat/completions || true
  head -c 240 /tmp/cc.out; echo
  curl -sS -m 8 -o /tmp/resp.out -w "resp_http=%{http_code}\n" \
    -H "Authorization: Bearer <API_KEY>" -H "Content-Type: application/json" \
    -d "{\"model\":\"<MODEL>\",\"input\":[{\"role\":\"user\",\"content\":[{\"type\":\"input_text\",\"text\":\"Reply exactly with MODEL_SETUP_OK.\"}]}],\"max_output_tokens\":80}" \
    http://<model-host>:<port>/v1/responses || true
  head -c 240 /tmp/resp.out; echo
'
```

Interpretation:

1. `/v1/chat/completions` returns legacy/protocol error while `/v1/responses` succeeds:
   - Set provider API type to `openai-responses`.
   - Re-run `openclaw models status --json`, `openclaw doctor --json`, and the `MODEL_SETUP_OK` probe.
2. Both fail with auth errors:
   - Fix API key/provider auth path first.
3. Host-side checks succeed but gateway-container checks fail:
   - Return to Docker network reachability fix in section `4.1`; do not treat as model latency.

Guardrails:

- Do not classify protocol mismatch as timeout/latency.
- Do not keep increasing timeout before protocol and in-container reachability are verified.

## 5) Image Duplication Guard Before Any Pull

Run inventory checks before `docker pull`, `docker compose pull`, `docker compose up --pull`, or `./docker-setup.sh`.

```bash
TARGET_IMAGE="${OPENCLAW_IMAGE:-ghcr.io/openclaw/openclaw:latest}"
echo "TARGET_IMAGE=$TARGET_IMAGE"
docker image inspect "$TARGET_IMAGE" >/dev/null 2>&1 && echo "TARGET_PRESENT=1" || echo "TARGET_PRESENT=0"
docker image ls --digests --format '{{.Repository}}:{{.Tag}}|{{.ID}}|{{.Digest}}' | grep -E '(openclaw/openclaw|openclaw-cli)' || true
docker image ls --filter dangling=true --format '{{.ID}} {{.Repository}}:{{.Tag}}' | head -n 20
```

Policy:

1. If `TARGET_PRESENT=1` and user did not explicitly request refresh, skip manual pull and use:

```bash
docker compose up -d --pull missing
```

2. Pull only when image missing or user explicitly requests refresh.
3. Never loop repeated pull commands in the same run.

## 6) Post-Deploy Sanity Check for Extra Images

```bash
docker image ls --digests --format '{{.Repository}}:{{.Tag}}|{{.ID}}|{{.Digest}}' | grep -E '(openclaw/openclaw|openclaw-cli)' || true
docker image ls --filter dangling=true --format '{{.ID}} {{.Repository}}:{{.Tag}}' | head -n 20
```

If multiple stale/dangling layers appear, ask user before cleanup:

```bash
docker image prune -f
```

## 7) Source URLs

- https://docs.openclaw.ai/reference/cli
- https://docs.openclaw.ai/operations/models
- https://docs.openclaw.ai/config/reference
