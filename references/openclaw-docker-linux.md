# OpenClaw on Linux via Docker

## Remote Server Entry

If target is a remote Linux server, connect first:

```bash
ssh <host-alias-from-ssh-config>
```

If this SSH command may require human interaction (password prompt, host-key confirmation, sudo prompt), run it in user terminal via Operator Relay mode instead of agent-executed terminal.
If server only supports password login initially, complete the one-time key bootstrap in `references/remote-cli-debug.md` first, then continue with key-based alias.

## Run Checklist Initialization (Mandatory)

Create a run-specific checklist file before first runtime command:

```bash
mkdir -p ./runs
cp ./CHECKLIST.template.md ./runs/<YYYYMMDD-HHMMSS>-<target>-checklist.md
```

Rules:

- Never write progress to `CHECKLIST.template.md`.
- Update the run checklist continuously.
- Do not stop at partial success; continue until all mandatory gates pass or human-only action is required.
- Execute mandatory checklist steps strictly in numeric order.
- If a later step was updated before its prerequisite step passed, reset from first invalid step and continue from there.

## Mirror Accelerator Prompt (Mainland China)

Before any image download, ask user whether to enable a mirror accelerator.

Recommended prompt:

```text
检测到可能需要下载镜像。是否启用加速？
Docker Hub 加速源:
1) 毫秒镜像 (推荐): https://docker.1ms.run
2) DaoCloud: https://docker.m.daocloud.io
3) 轩辕镜像: https://docker.xuanyuan.me
4) 1Panel: https://docker.1panel.live
GHCR 加速源:
5) https://ghcr.chenby.cn
6) https://ghcr.milu.moe
7) https://ghcr.nju.edu.cn
8) https://ghcr.registry.cyou
请回复序号，或回复“不使用加速”。
```

If user chooses a mirror, rewrite image reference with selected mirror prefix.

Docker Hub example:

```bash
docker pull docker.1ms.run/library/nginx:latest
```

GHCR example:

```bash
docker pull ghcr.chenby.cn/openclaw/openclaw:latest
```

## Image Inventory Gate (Mandatory)

Before any image download command, run:

```bash
TARGET_IMAGE="${OPENCLAW_IMAGE:-ghcr.io/openclaw/openclaw:latest}"
echo "TARGET_IMAGE=$TARGET_IMAGE"
docker image inspect "$TARGET_IMAGE" >/dev/null 2>&1 && echo "TARGET_PRESENT=1" || echo "TARGET_PRESENT=0"
docker image ls --digests --format '{{.Repository}}:{{.Tag}}|{{.ID}}|{{.Digest}}' | grep -E '(openclaw/openclaw|openclaw-cli)' || true
```

If `TARGET_PRESENT=1` and user did not request refresh, skip repeated pull and continue with:

```bash
docker compose up -d --pull missing
```

## Quick Install

```bash
docker --version
docker compose version
```

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
chmod +x docker-setup.sh
./docker-setup.sh
```

Deploy/image wait policy:

- Run `./docker-setup.sh` without timeout.
- During image pull/build, do not auto-timeout; wait for completion and observe logs.

## Model Configuration (Mandatory Before Completion)

Collect models/providers and generate config with:

```bash
openclaw configure --section models
```

Verify:

```bash
openclaw config get models.providers --json
openclaw config get agents.defaults.model.primary --json
openclaw models status --json
openclaw doctor --json
```

For advanced CLI-only flow and image hygiene details, use:
`references/openclaw-model-config-and-image-hygiene.md`

## Mandatory Command + TUI Acceptance Gate

Before declaring installation success, run mandatory command checks:

```bash
openclaw models list --all --provider openai --json
openclaw gateway restart
openclaw gateway status --json
```

Then run mandatory TUI smoke test (CLI-first):

```bash
timeout 10s openclaw --no-color tui --message "Reply exactly with TUI_SMOKE_OK." --timeout-ms 120000 > /tmp/openclaw-tui-smoke.txt 2>&1 || true
grep -q "TUI_SMOKE_OK" /tmp/openclaw-tui-smoke.txt && echo "TUI_TEST=PASS" || echo "TUI_TEST=FAIL"
```

If CLI-driven probe cannot provide usable evidence, fallback to interactive mode:

```text
[Please run in your own terminal]
openclaw tui
```

Inside interactive TUI, send `Reply exactly with TUI_SMOKE_OK.` and capture transcript.

Do not mark this step `BLOCKED_HUMAN` before attempting CLI-driven TUI probe.

## Mandatory Local CLI Control UI Gate + Human Verification

If remote installation is used, keep local tunnel open first:

```text
[Please run in your own terminal]
ssh -N -L 18789:127.0.0.1:18789 <host-alias>
```

Then run local CLI check (must be local machine CLI, not remote SSH shell):

```bash
curl -fsSI http://127.0.0.1:18789/ | head -n 1
curl -fsS http://127.0.0.1:18789/ | grep -Eio "openclaw|control ui|device identity required" | head -n 5 || true
```

Invite human validation:

```text
请在你的本地浏览器打开 http://127.0.0.1:18789/ ，验证可以正常进入中控并完成一次交互测试。
完成后请回复：HUMAN_UI_TEST=PASS 或 HUMAN_UI_TEST=FAIL，并附上你看到的异常信息（如有）。
```

If any mandatory gate fails, do not close the task. Run diagnostics and fix, then repeat test.

Detailed acceptance + optional plugin/skill steps:
`references/hello-world-plugins-and-skills.md`

## Final Doctor Runtime Gate (Mandatory Before Closure)

```bash
openclaw doctor --json || openclaw doctor
```

Closure rule:

- Do not close if doctor output contains runtime-impacting unresolved issues.
- For remaining warnings, record classification in checklist evidence:
  - `blocking` (must fix), or
  - `non-blocking` with rationale.

Open:

```text
http://127.0.0.1:18789/
```

Paste the generated token into Control UI settings.

## Post-Install Auto Remediation (Mandatory)

Immediately after first startup, handle secure-context and firewall issues:

```bash
docker compose logs --tail=400 | grep -Ei "control ui requires device identity|device identity required|localhost secure context" || true
curl -fsS http://127.0.0.1:18789/ | grep -Eio "device identity required|control ui requires device identity|allowInsecureAuth" | head -n 5 || true
```

If warning exists or page text indicates `device identity required`:

1. Prefer localhost path: `ssh -N -L 18789:127.0.0.1:18789 <host-alias>` and use `http://127.0.0.1:18789/`.
2. For non-localhost browser access, prefer HTTPS path (Tailscale Serve or HTTPS reverse proxy).
3. If user must keep plain HTTP, apply `gateway.controlUi.allowInsecureAuth: true` in token/password auth mode, then re-test.
4. If user requires LAN direct access, apply trusted-CIDR firewall allow rule for `18789/tcp`.

Use the full command set in:
`references/control-ui-secure-context-and-firewall.md`

## Pairing/Auth Troubleshooting

If control channel shows `unauthorized` or `disconnected (1008): pairing required`:

```bash
docker compose run --rm openclaw-cli dashboard --no-open
docker compose run --rm openclaw-cli devices list
docker compose run --rm openclaw-cli devices approve <requestId>
```

## Linux Docker Pitfalls Playbook (Use During Debug)

For recurrent install/runtime blockers on Linux Docker (permissions, bind mode mismatch, remote `--url` auth behavior, persistence, compose readiness, rootless socket path), load:

`references/linux-docker-common-pitfalls-and-best-practices.md`

Apply the matching fix path, then re-run mandatory acceptance gates.

## Optional Image Override

Use official GHCR image explicitly:

```bash
export OPENCLAW_IMAGE="ghcr.io/openclaw/openclaw:latest"
./docker-setup.sh
```

If user selected a GHCR mirror, override to mirror image:

```bash
export OPENCLAW_IMAGE="ghcr.chenby.cn/openclaw/openclaw:latest"
./docker-setup.sh
```

## Source URLs

- https://docs.openclaw.ai/install/index
- https://docs.openclaw.ai/install/docker
- https://github.com/openclaw/openclaw
- https://docs.docker.com/engine/install/
- https://docs.docker.com/compose/install/linux/
