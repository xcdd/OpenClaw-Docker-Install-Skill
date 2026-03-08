# CLI Command Coverage, TUI Acceptance, IM Plugins, and Skill Packs

## Scope Guard (Mandatory)

- This repository is for writing the skill.
- Runtime commands below must execute on the target Linux host (local or remote via SSH), not on the authoring machine.

## 1) Mandatory Command Documentation Coverage

Use these live docs pages as the source of truth for syntax and flags:

- `openclaw models ...`: https://docs.openclaw.ai/cli/models
- `openclaw gateway ...`: https://docs.openclaw.ai/cli/gateway
- `openclaw tui`: https://docs.openclaw.ai/cli/tui
- `openclaw docs ...`: https://docs.openclaw.ai/cli/docs

Rules:

1. Do not assume flags from memory when syntax is uncertain or a command fails unexpectedly.
2. Query live docs first with `openclaw docs <query terms...>` (for example: `models list`, `gateway restart`, `tui`).
3. Open the linked `docs.openclaw.ai` page and use current syntax from official docs.

## 2) Mandatory Command Validation (Pre-Completion)

Run only after model onboarding is complete.

Pre-check:

```bash
openclaw config get agents.defaults.model.primary --json
openclaw models status --json
openclaw doctor --json
```

Pre-check pass conditions:

1. Default primary model is explicitly set and points to the intended provider.
2. `models status` shows no unresolved provider-in-use auth gap (for example, non-empty `missingProvidersInUse`).
3. `doctor` has no blocking provider/auth failure.

False-pass guard:

- Provider model listing success is not enough for this phase.
- If default model provider is unauthenticated, keep status `FAILED`/`PENDING` even when another provider can list models.

Mandatory command checks:

```bash
openclaw models list --all --provider openai --json
openclaw gateway restart
openclaw gateway status --json
```

Pass gate:

1. All commands exit successfully.
2. `openclaw models list` returns model entries from the selected provider.
3. `openclaw gateway status --json` reports running/healthy state.

If failed:

```bash
openclaw docs "models list"
openclaw docs "gateway restart"
openclaw docs "gateway status"
openclaw models status --json
openclaw doctor --json
docker compose logs --tail=200
```

Apply exactly one fix, then rerun the command checks until pass.
Do not stop at first failure unless blocked by a human-only action.

## 3) Mandatory TUI Smoke Test (Installation Completion Gate)

Run TUI smoke test with CLI-first execution order.

Preferred (CLI-driven probe):

```bash
timeout 10s openclaw --no-color tui --message "Reply exactly with TUI_SMOKE_OK." --timeout-ms 120000 > /tmp/openclaw-tui-smoke.txt 2>&1 || true
grep -q "TUI_SMOKE_OK" /tmp/openclaw-tui-smoke.txt && echo "TUI_TEST=PASS" || echo "TUI_TEST=FAIL"
```

Notes:

- Outer timeout is fixed at `10s` in this skill to prevent TUI from hanging at the input box after successful output.
- Pass/fail must be decided by token presence (`TUI_SMOKE_OK`) in captured output, not by process exit code.

If CLI-driven probe cannot provide usable evidence in current environment, fallback to interactive mode.

Interactive fallback (`openclaw tui` is interactive; run in user terminal via Operator Relay):

```text
[Please run in your own terminal]
openclaw tui

[Then paste output here]
```

Inside TUI, send this prompt:

```text
Reply exactly with TUI_SMOKE_OK.
```

Pass gate:

1. CLI-driven probe output contains `TUI_SMOKE_OK`, or interactive TUI session contains `TUI_SMOKE_OK`.
2. Keep evidence in the incident/install log (command + output, or prompt + assistant reply transcript).

False-block guard:

- Do not mark this step `BLOCKED_HUMAN` before attempting CLI-driven probe.
- `BLOCKED_HUMAN` is valid only when CLI-driven probe failed and remaining path requires human-only interaction.

Non-interactive fallback (diagnostic only; does not replace TUI gate):

```bash
openclaw agent --message "Reply exactly with TUI_SMOKE_OK."
```

Installation completion rule:

- Never mark installation complete until the TUI pass gate is satisfied.

## 4) Mandatory Local CLI Control UI Gate + Human Verification

This gate must run on the local machine CLI (not inside remote SSH shell).

If target is remote, start local tunnel first in user terminal:

```text
[Please run in your own terminal]
ssh -N -L 18789:127.0.0.1:18789 <host-alias>

[Keep this terminal open]
```

Then run local CLI checks in another local terminal:

```bash
curl -fsSI http://127.0.0.1:18789/ | head -n 1
curl -fsS http://127.0.0.1:18789/ | grep -Eio "openclaw|control ui|device identity required" | head -n 5 || true
```

Pass gate:

1. Local CLI can reach `http://127.0.0.1:18789/`.
2. Response does not indicate unresolved `device identity required` blocker.
3. AI explicitly invites user to open `http://127.0.0.1:18789/` and validate interactive behavior.
4. User confirms validation result in chat.

Invite template:

```text
请在你的本地浏览器打开 http://127.0.0.1:18789/ ，验证可以正常进入中控并完成一次交互测试。
完成后请回复：HUMAN_UI_TEST=PASS 或 HUMAN_UI_TEST=FAIL，并附上你看到的异常信息（如有）。
```

## 5) Final Doctor Runtime Gate (Mandatory Before Closure)

Run final doctor check after previous mandatory gates:

```bash
openclaw doctor --json || openclaw doctor
```

Pass gate:

1. No runtime-impacting issue remains unresolved.
2. Any remaining warning is explicitly classified and recorded in evidence:
   - `blocking` (must fix before close), or
   - `non-blocking` with rationale.

Runtime-impacting examples (must not close):

- In-use default model/provider auth failure.
- Gateway/control UI path failure that blocks normal usage.
- Pairing/auth path failure that blocks normal operation.

## 5.1) Optional Extension Order Gate (Mandatory)

Execution order:

1. Run optional sections `6` and `7` only after mandatory sections `2-5` are fully passed.
2. In checklist terms, do not run `O1`/`O2` before mandatory Steps `1-10` are `PASS`.
3. If user requested `O1`/`O2`, keep run open until optional gate is `PASS` (or explicit user waiver is recorded).

After optional changes, run a quick regression:

```bash
openclaw gateway restart
openclaw gateway status --json
openclaw doctor --json || openclaw doctor
```

## 6) Optional IM Channel Plugins (Feishu, Mattermost, MS Teams)

List current plugins:

```bash
openclaw plugins list
```

### 6.1 Feishu: Prefer official onboarding plugin flow (new default)

```bash
openclaw -v
```

Precheck:

1. Linux host only (this flow is not for Windows host).
2. OpenClaw version should be `>= 2026.2.26`.
3. In Feishu Open Platform, ensure:
   - Event subscription mode uses long connection.
   - Event `im.message.receive_v1` is enabled.
   - If card actions are needed, card callback over long connection is also enabled.
4. Docker boundary guard:
   - Docker deployment default: run onboarding inside temporary `openclaw-cli` container in user terminal (Operator Relay).
   - Do not mutate host global npm/openclaw binaries unless user explicitly asks for host migration and confirms risk.

Docker-first install path (recommended):

```text
[Please run in your own terminal]
docker compose run --rm --entrypoint sh openclaw-cli -lc '
  set -e
  npm config set prefix /home/node/.npm-global
  export PATH=/home/node/.npm-global/bin:$PATH
  npm config set registry https://registry.npmjs.org
  curl -fsSL -o /tmp/feishu-openclaw-plugin-onboard-cli.tgz https://sf3-cn.feishucdn.com/obj/open-platform-opendoc/90600c5361ebe210fdae13020544bdc7_GmKPCTpnyF.tgz
  npm install /tmp/feishu-openclaw-plugin-onboard-cli.tgz -g
  rm -f /tmp/feishu-openclaw-plugin-onboard-cli.tgz
  feishu-plugin-onboard install
'
```

If npm registry DNS/network error appears (for example `EAI_AGAIN`), retry with mirror:

```bash
docker compose run --rm --entrypoint sh openclaw-cli -lc '
  npm config set registry https://registry.npmmirror.com
  npm config get registry
'
```

Host-side fallback path (only when user explicitly requests host migration):

```text
[Please run in your own terminal]
npm config set registry https://registry.npmjs.org
curl -fsSL -o /tmp/feishu-openclaw-plugin-onboard-cli.tgz https://sf3-cn.feishucdn.com/obj/open-platform-opendoc/90600c5361ebe210fdae13020544bdc7_GmKPCTpnyF.tgz
npm install /tmp/feishu-openclaw-plugin-onboard-cli.tgz -g
rm -f /tmp/feishu-openclaw-plugin-onboard-cli.tgz
feishu-plugin-onboard install
```

If app credentials are not auto-detected, rerun install and provide App ID/App Secret.

Run gateway and verify plugin status:

```bash
openclaw gateway restart
openclaw plugins list
```

Feishu pass criteria:

1. `openclaw plugins list` shows:
   - `feishu-openclaw-plugin` = `loaded`
   - stock `feishu` = `disabled`
2. Feishu bot can return a pairing code after receiving a DM.
3. Pairing approval succeeds:

```bash
openclaw pairing approve feishu <PAIRING_CODE> --notify
```

If `--notify` is unavailable in current CLI build, use:

```bash
openclaw pairing approve feishu <PAIRING_CODE>
```

Common troubleshooting from field runs:

1. If bot is connected but does not reply, verify `im.message.receive_v1` is enabled and app is re-published after permission changes.
2. If `feishu-plugin-onboard` command is missing after install, reinstall the CLI package and retry.
3. If plugin install reported success but runtime still uses stock `feishu`, check `openclaw plugins list` and restart gateway.
4. If pairing stays pending, confirm the user actually sent the first DM in Feishu and use `openclaw pairing list feishu`.
5. If installer outputs plugin scanner warnings (for example risky/dangerous code patterns), require explicit user acknowledgment before keeping plugin enabled.

### 6.2 Mattermost / MS Teams (unchanged path)

```bash
openclaw plugins install @openclaw/mattermost
openclaw plugins install @openclaw/msteams
openclaw gateway restart
openclaw channels list
```

Compatibility note:

- Some builds do not expose legacy `openclaw channels add ...` or `openclaw message send --channel ...` flags. Query docs first:

```bash
openclaw docs "channels"
openclaw docs "message send"
```

## 7) Install Several Advanced-Practice Skill Packs (ClawHub)

Important command split:

- `openclaw skills ...` checks loaded skills.
- `clawhub install ...` installs new skill packs.

Install ClawHub CLI:

```bash
npm install -g clawhub
```

If global install is blocked by permissions, use `npx` instead:

```bash
npx -y clawhub --cli-version
```

Docker-first path (recommended for Docker deployments):

```bash
docker compose run --rm --entrypoint sh openclaw-cli -lc 'npx -y clawhub --workdir /home/node/.openclaw --cli-version'
```

If global install fails with `EACCES`, do not escalate to root by default; stay on `npx`.

Search candidates by scenario and let user pick slugs:

```bash
clawhub search "linux docker ops"
clawhub search "incident response runbook"
clawhub search "database backup automation"
```

`npx` equivalent:

```bash
npx -y clawhub search --no-input "linux docker ops"
npx -y clawhub search --no-input "incident response runbook"
npx -y clawhub search --no-input "database backup automation"
```

Docker-first `npx` equivalent:

```bash
docker compose run --rm --entrypoint sh openclaw-cli -lc 'npx -y clawhub --workdir /home/node/.openclaw search --no-input "linux docker ops"'
docker compose run --rm --entrypoint sh openclaw-cli -lc 'npx -y clawhub --workdir /home/node/.openclaw search --no-input "incident response runbook"'
docker compose run --rm --entrypoint sh openclaw-cli -lc 'npx -y clawhub --workdir /home/node/.openclaw search --no-input "database backup automation"'
```

Install at least 3 selected skill packs:

```bash
clawhub install <skill-pack-slug-1>
clawhub install <skill-pack-slug-2>
clawhub install <skill-pack-slug-3>
```

`npx` equivalent:

```bash
npx -y clawhub install <skill-pack-slug-1>
npx -y clawhub install <skill-pack-slug-2>
npx -y clawhub install <skill-pack-slug-3>
```

Docker-first install equivalent:

```bash
docker compose run --rm --entrypoint sh openclaw-cli -lc 'npx -y clawhub --workdir /home/node/.openclaw install <skill-pack-slug-1>'
docker compose run --rm --entrypoint sh openclaw-cli -lc 'npx -y clawhub --workdir /home/node/.openclaw install <skill-pack-slug-2>'
docker compose run --rm --entrypoint sh openclaw-cli -lc 'npx -y clawhub --workdir /home/node/.openclaw install <skill-pack-slug-3>'
```

Verify load status:

```bash
openclaw skills list
openclaw skills check
```

Docker validation equivalent:

```bash
docker compose run --rm openclaw-cli skills list --json
docker compose run --rm openclaw-cli skills check
```

Field note:

- Registry rate-limit or transient fetch errors can occur; retry with alternate candidate slugs or after short wait, then re-run verification.

## Source URLs

- https://docs.openclaw.ai/cli/models
- https://docs.openclaw.ai/cli/gateway
- https://docs.openclaw.ai/cli/tui
- https://docs.openclaw.ai/cli/docs
- https://docs.openclaw.ai/cli/agent
- https://docs.openclaw.ai/cli/message
- https://docs.openclaw.ai/cli/plugins
- https://docs.openclaw.ai/cli/skills
- https://docs.openclaw.ai/channels/feishu
- https://docs.openclaw.ai/channels/mattermost
- https://docs.openclaw.ai/channels/msteams
- https://docs.openclaw.ai/install/development-channels
- https://docs.openclaw.ai/tools/clawhub
- https://openclaw.ai/
