# OpenClaw Linux Docker: Common Pitfalls and Best Practices

Last verified via internet sources: 2026-03-04
Primary sources: `docs.openclaw.ai` and `docs.docker.com`

## Purpose

This reference is a symptom-driven playbook for Linux Docker deployments.
Use it when install/setup/debug gets stuck and map the current symptom to one fix path.

## Agent Usage Contract

1. Match current symptom to the closest pitfall below.
2. Run the listed fix commands.
3. Run the listed validation command(s).
4. If still failing, continue to next candidate pitfall without stopping.
5. Before closure, re-run mandatory acceptance gates from skill checklist (including final `openclaw doctor`).

## Fast Triage (safe order)

```bash
openclaw status
openclaw gateway status --json
openclaw models status --json
openclaw channels status --probe
openclaw doctor
openclaw logs --follow
```

## Common Pitfalls and Fixes

### 1) Build fails with `Killed` or `exit code 137`

Symptoms:
- Build fails during dependency install (often `pnpm install --frozen-lockfile`).
- Error shows `Killed` or `137`.

Likely cause:
- Host VM memory is insufficient.

Fix:
- Ensure build host has at least 2 GB RAM.
- Retry build after increasing VM size if needed.

Validate:
```bash
docker compose build
docker compose up -d openclaw-gateway
```

Source: https://docs.openclaw.ai/install/docker

### 2) `EACCES` under `/home/node/.openclaw`

Symptoms:
- Permission denied while reading/writing OpenClaw state/config paths.

Likely cause:
- Host-mounted paths not owned by uid/gid `1000:1000` while container runs as `node`.

Fix:
```bash
sudo chown -R 1000:1000 /path/to/openclaw-config /path/to/openclaw-workspace
```

Validate:
```bash
docker compose run --rm openclaw-cli status
```

Source: https://docs.openclaw.ai/install/docker

### 3) Control UI shows `unauthorized` or `disconnected (1008): pairing required`

Symptoms:
- Control UI loops reconnect or denies access.

Likely cause:
- Device/token approval not completed.

Fix:
```bash
docker compose run --rm openclaw-cli dashboard --no-open
docker compose run --rm openclaw-cli devices list
docker compose run --rm openclaw-cli devices approve <requestId>
```

Validate:
- Reload Control UI and confirm websocket/session is stable.

Sources:
- https://docs.openclaw.ai/install/docker
- https://docs.openclaw.ai/web/dashboard

### 4) CLI points to bridge IP (`ws://172.x.x.x:18789`) and keeps failing

Symptoms:
- Remote CLI repeatedly uses bridge IP and fails pairing/auth.

Likely cause:
- Gateway network mode/bind mismatch or stale gateway target config.

Fix:
```bash
docker compose run --rm openclaw-cli config set gateway.mode local
docker compose run --rm openclaw-cli config set gateway.bind lan
docker compose run --rm openclaw-cli devices list --url ws://127.0.0.1:18789
```

Important:
- Use bind mode values (`lan`, `loopback`, `custom`, `tailnet`, `auto`), not host alias strings.

Source: https://docs.openclaw.ai/install/docker

### 5) Host cannot open `http://127.0.0.1:18789/` after deploy

Symptoms:
- Control UI endpoint is unreachable from host/browser.

Likely cause:
- Wrong bind mode for intended access path.

Fix:
- For Docker host/browser access, keep gateway bind as `lan`.

Validate:
```bash
curl -fsSI http://127.0.0.1:18789/ | head -n 1
```

Sources:
- https://docs.openclaw.ai/install/docker
- https://docs.openclaw.ai/gateway/network-model

### 6) `--url` calls fail even though local config has credentials

Symptoms:
- `openclaw ... --url ...` fails auth unexpectedly.

Likely cause:
- When `--url` is set, config/env credential fallback is disabled.

Fix:
- Always pass explicit `--token` or `--password` with `--url`.

Validate:
```bash
openclaw gateway status --url ws://127.0.0.1:18789 --token <token>
```

Sources:
- https://docs.openclaw.ai/gateway/remote
- https://docs.openclaw.ai/gateway/troubleshooting

### 7) State disappears after restart/recreate

Symptoms:
- Config/sessions are lost after container recreate.

Likely cause:
- State stored in ephemeral container filesystem rather than persistent host/volume.

Fix:
- Persist `/home/node/.openclaw/` and `/home/node/.openclaw/workspace` on host.
- For full home persistence, use named volume:

```bash
export OPENCLAW_HOME_VOLUME="openclaw_home"
./docker-setup.sh
```

Source: https://docs.openclaw.ai/install/docker

### 8) Extra mounts do not apply

Symptoms:
- Custom mounts are missing despite env updates.

Likely cause:
- `docker-compose.extra.yml` not regenerated or not included.

Fix:
```bash
docker compose -f docker-compose.yml -f docker-compose.extra.yml <command>
```
- Re-run setup when mount-related env vars change.

Source: https://docs.openclaw.ai/install/docker

### 9) Headless OAuth callback fails in setup flow

Symptoms:
- Browser callback on `http://127.0.0.1:1455/auth/callback` ends with error in wizard flow.

Likely cause:
- Callback capture limitation in headless/containerized path.

Fix:
- Copy full redirected URL from browser and paste it back into the wizard prompt.

Source: https://docs.openclaw.ai/install/docker

### 10) CI pipeline hangs around `docker compose run`

Symptoms:
- CI stuck or pseudo-TTY noise.

Likely cause:
- Interactive TTY allocation in non-interactive environment.

Fix:
```bash
docker compose run -T --rm openclaw-cli gateway probe
docker compose run -T --rm openclaw-cli devices list --json
```

Source: https://docs.openclaw.ai/install/docker

### 11) Services start in order but dependencies are not ready

Symptoms:
- Dependent service starts too early and fails transiently.

Likely cause:
- Compose dependency order != readiness unless healthchecks are configured.

Fix:
- Add healthchecks and use `depends_on: condition: service_healthy` for readiness-sensitive dependencies.

Source: https://docs.docker.com/compose/how-tos/startup-order/

### 12) Bind mount behavior is misunderstood on Linux host

Symptoms:
- Mount path errors, unexpected files, or wrong host path assumptions.

Likely cause:
- Bind source path does not exist, or daemon host path semantics are misunderstood.

Fix:
- Verify source path exists on Docker daemon host.
- Prefer explicit `--mount` syntax for clarity.
- Use read-only mounts (`:ro`) when write access is unnecessary.

Source: https://docs.docker.com/engine/storage/bind-mounts/

### 13) Agent probe times out, but host-side model curl is fast

Symptoms:
- `openclaw agent --agent ... --message ...` returns `LLM request timed out.` around 35-45s.
- Host-side `curl http://<model-host>:<port>/v1/...` is fast.
- Upstream model service logs show no request during probe window.

Likely cause:
- OpenClaw gateway container cannot route to model endpoint due to Docker network isolation.
- Host-reachable address is not container-reachable.

Fix:
```bash
# 1) Inspect networks
docker inspect -f '{{.Name}} {{range .NetworkSettings.Networks}}{{.NetworkID}} {{.IPAddress}} {{end}}' openclaw-openclaw-gateway-1
docker inspect -f '{{.Name}} {{range .NetworkSettings.Networks}}{{.NetworkID}} {{.IPAddress}} {{end}}' <model-container>

# 2) Attach model container to OpenClaw network (example)
docker network connect openclaw_default <model-container>

# 3) Verify from gateway container
docker exec openclaw-openclaw-gateway-1 sh -lc 'curl -sS -m 5 http://<model-service-name>:<port>/v1/models | head -c 200'
```

Then set provider `baseUrl` to container DNS URL (for example `http://new-api:3000/`), restart gateway, and re-run Step 5 probe.

Validate:
```bash
docker compose run --rm openclaw-cli agent --agent main --message 'Reply exactly with MODEL_SETUP_OK.'
docker logs --since 2m <model-container>
```

Success criteria:
- No `LLM request timed out`.
- Model service logs contain request from gateway network IP.

## Linux Docker Best Practices (for OpenClaw)

1. Keep one gateway instance per host unless intentional multi-profile isolation is required.
2. Prefer localhost + SSH tunnel or HTTPS/Tailscale for remote access; do not publicly expose Control UI.
3. Treat Control UI as privileged admin surface and rotate/regenerate tokens if leak is suspected.
4. Keep OpenClaw state on host-mounted persistent paths; do not rely on container filesystem persistence.
5. For CI/non-interactive automation, use `docker compose run -T` for CLI calls.
6. If Docker rootless is used, verify socket path and permissions (for example `/run/user/1000/docker.sock`).
7. Always run final `openclaw doctor` and classify warnings as `blocking` or `non-blocking + reason`.

Sources:
- https://docs.openclaw.ai/web/control-ui
- https://docs.openclaw.ai/gateway/remote
- https://docs.openclaw.ai/help/troubleshooting
- https://docs.docker.com/engine/security/rootless/

## Source Index

- https://docs.openclaw.ai/install/docker
- https://docs.openclaw.ai/web/control-ui
- https://docs.openclaw.ai/web/dashboard
- https://docs.openclaw.ai/help/troubleshooting
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/gateway/remote
- https://docs.openclaw.ai/gateway/network-model
- https://docs.docker.com/compose/how-tos/startup-order/
- https://docs.docker.com/engine/storage/bind-mounts/
- https://docs.docker.com/engine/security/rootless/
