# Remote SSH + Live CLI Debug Workflow

## -1) Cursor Constraint and New Method (Operator Relay)

Constraint:

- Cursor/agent-executed terminal commands are not suitable for human-interactive SSH prompts.

Operator Relay mode:

1. Agent provides one command block for user terminal.
2. User runs it locally (where password/host-key prompts are visible and editable).
3. User pastes output back to agent.
4. Agent analyzes output and provides the next command block.

Use this mode by default for any command that may prompt for password, host-key trust, or `sudo`.

## -2) Run Checklist and Non-Stop Policy (Mandatory)

Before first runtime command, create a run checklist file from template:

```bash
mkdir -p ./runs
cp ./CHECKLIST.template.md ./runs/<YYYYMMDD-HHMMSS>-<target>-checklist.md
```

Rules:

1. Never edit `CHECKLIST.template.md` directly.
2. Update run checklist after each major step with status, evidence, and next action.
3. Do not stop on partial progress; continue until mandatory gates pass.
4. Only pause when blocked by human-only actions (password/MFA/manual browser verification/external firewall console).
5. Execute mandatory steps strictly in order; do not start Step `N` before Step `N-1` is `PASS`.
6. Command-level gate: do not execute Step `N` commands/evidence collection before Step `N-1` is `PASS` (except recovery probes when state is unknown).
7. If sequence violation is found, reset first invalid step and all downstream mandatory steps to `PENDING`, clear invalid early evidence, then resume from that step.

## 0) Credentials Location and Handling (Mandatory)

Store credentials only on the user's machine:

- `~/.ssh/config` for host alias and connection parameters.
- `~/.ssh/<private_key>` for private key (permission `600`).
- `~/.ssh/known_hosts` for host fingerprint trust.
- SSH password: store in local password manager, or a local password file with `600` permission for `sshpass` mode.

Where `~/.ssh` is located:

- Linux/macOS: `~/.ssh/`
- Windows (OpenSSH): `%USERPROFILE%\\.ssh\\` (example: `C:\\Users\\alice\\.ssh\\`)

How to edit/create files:

- Linux/macOS:

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
nano ~/.ssh/config
chmod 600 ~/.ssh/config
```

- Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.ssh" | Out-Null
notepad "$env:USERPROFILE\.ssh\config"
```

`known_hosts` is typically created on first successful SSH connect. If needed, prefill it:

```bash
ssh-keyscan -H <host-or-ip> >> ~/.ssh/known_hosts
```

Do not paste passwords, private keys, or full secret connection strings in chat.
Use alias-only instructions in conversation (for example, `ssh openclaw-prod`).

Important:

- OpenSSH `~/.ssh/config` has no safe `Password` field. Do not try to write plaintext password into this file.
- For password-only servers, connect with alias and enter password interactively when prompted.
- Never ask user to paste password in chat.

Example `~/.ssh/config`:

```sshconfig
Host openclaw-prod
  HostName 203.0.113.10
  Port 22
  User ubuntu
  IdentityFile ~/.ssh/openclaw_prod_ed25519
  IdentitiesOnly yes
  ServerAliveInterval 30
  ServerAliveCountMax 120
```

Password-only host example (no private key):

```sshconfig
Host openclaw-pwd
  HostName 203.0.113.20
  Port 22
  User ubuntu
  PreferredAuthentications password
  PubkeyAuthentication no
  ServerAliveInterval 30
  ServerAliveCountMax 120
```

## 1) Connect to Linux Host

Connection gate (mandatory before first SSH connect):

1. Resolve alias locally and print effective target:

```bash
ssh -G openclaw-prod | grep -E '^(hostname|user|port|identityfile|preferredauthentications|pubkeyauthentication) '
```

2. Show resolved values to the user and request explicit confirmation.
3. Connect only after user confirms this target is correct.

Prefer alias-based key auth:

```bash
ssh openclaw-prod
```

Password-auth alias (interactive):

```bash
ssh openclaw-pwd
```

One-shot remote command:

```bash
ssh openclaw-prod "docker --version && docker compose version"
```

Password-auth one-shot command (interactive prompt):

```bash
ssh openclaw-pwd "docker --version && docker compose version"
```

Password prompt handling guardrails:

1. Do not run interactive password-auth SSH via agent tool.
2. Send this reminder before user runs the command:
   - "即将触发 SSH 密码输入，请在你的终端输入密码（输入时不会回显）。"
3. Ask user to paste terminal output after command completes.
4. If repeated prompt/timeouts occur in user terminal, switch to local-file `sshpass` flow below.

Operator Relay template (copy for each step):

```text
[Please run in your own terminal]
<command>

[Then paste output here]
```

## 1.1) Password Login via Local File (Optional Non-Interactive)

Use this only when interactive prompt is not practical.

1. Prepare local password file (never in chat):

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
printf '%s\n' '<password>' > ~/.ssh/openclaw-pwd.pass
chmod 600 ~/.ssh/openclaw-pwd.pass
```

2. Connect with `sshpass`:

```bash
sshpass -f ~/.ssh/openclaw-pwd.pass ssh openclaw-pwd
```

3. Run one-shot command with `sshpass`:

```bash
sshpass -f ~/.ssh/openclaw-pwd.pass ssh openclaw-pwd "docker --version && docker compose version"
```

4. Clean up password file after session:

```bash
shred -u ~/.ssh/openclaw-pwd.pass 2>/dev/null || rm -f ~/.ssh/openclaw-pwd.pass
```

Install `sshpass` if missing:

- Debian/Ubuntu: `sudo apt-get update && sudo apt-get install -y sshpass`
- Fedora/RHEL: `sudo dnf install -y sshpass`
- Alpine: `sudo apk add sshpass`

## 1.2) One-Time Password Bootstrap to Key Auth (Recommended)

Use this when password login works but repeatable automation is blocked by interactive prompts.
Run all steps in user terminal (Operator Relay), not agent-executed terminal.

1. Ensure local key exists:

```bash
ls -l ~/.ssh/*.pub
```

If no key exists, generate one:

```bash
ssh-keygen -t ed25519 -C "openclaw-access" -f ~/.ssh/openclaw_ed25519
chmod 600 ~/.ssh/openclaw_ed25519
chmod 644 ~/.ssh/openclaw_ed25519.pub
```

2. Preferred bootstrap (auto append):

```bash
ssh-copy-id -i ~/.ssh/openclaw_ed25519.pub openclaw-pwd
```

3. Manual bootstrap fallback (equivalent to your tested method):

```bash
ssh openclaw-pwd
mkdir -p ~/.ssh
chmod 700 ~/.ssh
echo 'ssh-ed25519 AAAA... your_key_comment' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
exit
```

Use the exact content of local public key file:

```bash
cat ~/.ssh/openclaw_ed25519.pub
```

4. Update ssh alias to prefer key auth after bootstrap:

```sshconfig
Host openclaw-prod
  HostName 203.0.113.20
  Port 22
  User ubuntu
  IdentityFile ~/.ssh/openclaw_ed25519
  IdentitiesOnly yes
```

5. Verify key-only login:

```bash
ssh -o PreferredAuthentications=publickey openclaw-prod "whoami && hostname"
```

## 2) Keep a Stable Interactive Session

Use `tmux` so long-running tasks survive disconnects:

```bash
tmux new -s openclaw
```

Detach:

```bash
Ctrl+b d
```

Re-attach:

```bash
tmux attach -t openclaw
```

## 3) Install/OpenClaw on Remote

Before running any image download command on remote host, ask user if mirror accelerator should be used (Docker Hub mirrors and GHCR mirrors; see `references/openclaw-docker-linux.md`).
Run image inventory gate from `references/openclaw-model-config-and-image-hygiene.md` and avoid repeated pull when target image already exists.

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
chmod +x docker-setup.sh
./docker-setup.sh
```

After container setup, run model onboarding and validation before declaring completion:

```bash
openclaw configure --section models
openclaw models status --json
openclaw doctor --json
```

Then run the mandatory command and TUI completion gate from:
`references/hello-world-plugins-and-skills.md`

Required gate commands include:

```bash
openclaw models list --all --provider openai --json
openclaw gateway restart
openclaw gateway status --json
timeout 10s openclaw --no-color tui --message "Reply exactly with TUI_SMOKE_OK." --timeout-ms 120000 > /tmp/openclaw-tui-smoke.txt 2>&1 || true
grep -q "TUI_SMOKE_OK" /tmp/openclaw-tui-smoke.txt && echo "TUI_TEST=PASS" || echo "TUI_TEST=FAIL"
```

If CLI-driven TUI probe cannot provide usable evidence, fallback to interactive TUI in user terminal:

```text
[Please run in your own terminal]
openclaw tui
```

Do not declare installation complete until TUI evidence includes a real assistant reply token `TUI_SMOKE_OK`.
Do not mark Step 7 `BLOCKED_HUMAN` before attempting CLI-driven TUI probe.

Then run mandatory local CLI Control UI gate and ask for human verification:

```text
[Please run in your own terminal]
ssh -N -L 18789:127.0.0.1:18789 <host-alias>

[Keep this terminal open]
```

In another local terminal (must be local, not remote SSH shell):

```bash
curl -fsSI http://127.0.0.1:18789/ | head -n 1
curl -fsS http://127.0.0.1:18789/ | grep -Eio "openclaw|control ui|device identity required" | head -n 5 || true
```

Human verification invite template:

```text
请在你的本地浏览器打开 http://127.0.0.1:18789/ ，验证可以正常进入中控并完成一次交互测试。
完成后请回复：HUMAN_UI_TEST=PASS 或 HUMAN_UI_TEST=FAIL，并附上你看到的异常信息（如有）。
```

Do not declare installation complete until local CLI gate passes and user confirms `HUMAN_UI_TEST=PASS`.

Then run post-install secure-context remediation workflow:

```bash
docker compose logs --tail=400 | grep -Ei "control ui requires device identity|device identity required|localhost secure context" || true
curl -fsS http://127.0.0.1:18789/ | grep -Eio "device identity required|control ui requires device identity|allowInsecureAuth" | head -n 5 || true
```

If warning appears, apply tunnel/firewall flow from:
`references/control-ui-secure-context-and-firewall.md`

No-timeout policy for deploy/image stages:

- Do not set timeout for `./docker-setup.sh`, `docker pull`, `docker build`, `docker compose up`.
- Let these commands block until completion or explicit manual cancel.
- Keep a second terminal on logs for progress visibility.

## 4) Live Observability During Fixes

Keep logs streaming in one terminal:

```bash
docker compose logs -f --tail=200
```

Collect state snapshots in another terminal:

```bash
docker compose ps
docker compose config
docker compose images
```

Check local service reachability:

```bash
curl -I http://127.0.0.1:18789/
ss -lntp | grep 18789
```

## 5) Pairing/Auth Error Path

For `unauthorized` or `disconnected (1008): pairing required`:

```bash
docker compose run --rm openclaw-cli dashboard --no-open
docker compose run --rm openclaw-cli devices list
docker compose run --rm openclaw-cli devices approve <requestId>
```

## 6) Debug Loop (Mandatory)

Run this loop until resolved:

1. Capture evidence (`docker compose ps`, logs, error text, recent commands).
2. Apply exactly one change.
3. Re-test (`curl`, dashboard access, device pairing state).
4. Record outcome and next action.

Do not apply multiple fixes at once; isolate the cause.
Do not stop after reporting the issue; continue the loop until pass or human-only block.
When issue category is unclear or repeats, load `references/linux-docker-common-pitfalls-and-best-practices.md` and follow the closest symptom-driven path.

## 7) Recovery When Commands Stop Unexpectedly (Mandatory)

If command execution is interrupted (disconnect/timeout/crash), recover instead of restarting blindly.

Run probes:

```bash
docker compose ps
docker compose logs --tail=120
openclaw gateway status --json
openclaw models status --json
curl -fsSI http://127.0.0.1:18789/ | head -n 1
```

Recovery rule:

1. Infer earliest unmet mandatory step from probe output.
2. Resume from that step.
3. Record recovery snapshot in run checklist.
