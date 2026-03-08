# Checklist, Autonomy, and Recovery Rules

## 1) Autonomous Execution Contract (Mandatory)

The executing AI must continue working until all mandatory acceptance gates pass.

Do not stop early for:

- Partial success
- "Looks good" assumptions without evidence
- Single failed command without remediation attempts
- Marking `PASS` on incomplete or contradictory evidence

Only pause for human-required actions that the AI cannot perform directly, for example:

- SSH password entry / MFA / host-key acceptance
- Manual firewall console approval outside CLI access
- User-only browser interaction confirmation

For each human-required action:

1. Provide one exact operator-relay command block.
2. Explain expected output in one line.
3. Continue automatically after output is provided.

## 2) Checklist Template Rule (Mandatory)

`./CHECKLIST.template.md` is read-only.

Do not write to the template file.
Always create a run-specific checklist file:

```bash
mkdir -p ./runs
cp ./CHECKLIST.template.md ./runs/<YYYYMMDD-HHMMSS>-<target>-checklist.md
```

Allowed write target for run tracking:

- `./runs/*.md`

Avoid generating unrelated files elsewhere in workspace.

Evidence recording rule (mandatory):

1. For each step, record command(s), key output, and decision rationale.
2. Use UTC timestamps for major state transitions or recovery events.
3. Keep secrets redacted in evidence (`__OPENCLAW_REDACTED__` style), and never write raw credentials into checklist files.

## 2.1) Strict Sequence Rule (Mandatory)

Mandatory steps must be executed in checklist order.

Rules:

1. Step `N` cannot be marked `IN_PROGRESS` or `PASS` before Step `N-1` is `PASS`.
2. Command-level gate: do not execute Step `N` commands or collect Step `N` evidence before Step `N-1` is `PASS`.
3. Do not jump to later steps to "collect data first" unless current step explicitly requires it.
4. Do not mark `PASS` from assumptions, stale logs, or inferred completion.
5. While current step is not `PASS`, only run commands that can directly close the current step.
6. Recovery probes are the only allowed cross-step exception when state is unknown; probe outputs are diagnostic only and cannot be counted as completion evidence for later steps.

Violation handling:

1. Detect first out-of-order step.
2. Reset that step and all downstream mandatory steps to `PENDING`.
3. Remove/ignore invalid early evidence collected for later steps.
4. Record violation note in evidence.
5. Resume from first invalid step.

## 3) Recovery Point Logic (Mandatory)

If a command stops unexpectedly (timeout, disconnect, shell close, crash), do not restart from scratch by default.
First infer the recovery point using probes:

```bash
docker compose ps
docker compose logs --tail=120
openclaw gateway status --json
openclaw models status --json
curl -fsSI http://127.0.0.1:18789/ | head -n 1
```

If remote installation is used, also run local-side reachability probe after tunnel setup:

```bash
curl -fsSI http://127.0.0.1:18789/ | head -n 1
```

Recovery decision rule:

1. Map probe results to the earliest unmet mandatory checklist step.
2. Resume from that step only.
3. Record "Recovery Snapshot" in run checklist before continuing.

Even if checklist updates are missing or stale, recover from probes and continue.

## 4) Completion Gate (Mandatory)

Never declare installation complete until all are true:

1. CLI coverage passed (`models list`, `gateway restart`, `gateway status`).
2. TUI smoke test passed with real assistant reply token.
3. Local CLI Control UI gate passed from user machine (not remote shell).
4. User is explicitly invited to perform Control UI validation and confirms result.
5. Final `openclaw doctor` check confirms no runtime-impacting issues.

Model false-pass guard (mandatory):

- Never mark "model setup passed" using `models list` evidence alone.
- If default model provider/auth and runtime probe are inconsistent, force status to `FAILED` or `PENDING` and remediate.

TUI false-block guard (mandatory):

- Never mark TUI smoke step as `BLOCKED_HUMAN` before attempting CLI-driven probe (`openclaw tui --message ...`).
- Use `BLOCKED_HUMAN` only when remaining required path is truly human-only after CLI probe failure.

Doctor final-gate guard (mandatory):

- Do not treat all doctor warnings as blocking by default.
- Do not ignore runtime-impacting doctor findings.
- Record per-warning decision in evidence: `blocking` or `non-blocking + reason`.
