# Control UI Secure Context and Firewall Auto-Remediation

## 1) Trigger Detection (Mandatory)

After initial install, always scan recent logs and the Control UI response body:

```bash
docker compose logs --tail=400 | grep -Ei "control ui requires device identity|device identity required|localhost secure context" || true
curl -fsS http://127.0.0.1:18789/ | grep -Eio "device identity required|control ui requires device identity|allowInsecureAuth" | head -n 5 || true
```

If either check indicates a device-identity/secure-context block, run the remediation sequence below before declaring success.

## 1.1) LAN-Origin vs Localhost Mismatch Detection (Mandatory)

If localhost tunnel checks look healthy but user browser on LAN URL still fails, verify websocket origin in gateway logs:

```bash
docker compose logs --tail=400 | grep -Ei "origin=http://.*:18789|code=1008|device identity required" || true
```

Interpretation:

- `origin=http://127.0.0.1:18789` usually follows localhost secure-context path.
- `origin=http://<LAN-IP>:18789` with `code=1008 reason=device identity required` indicates non-localhost insecure-origin block.
- Treat this as secure-context/origin policy issue, not generic service-down.

## 2) Preferred Fix A: Localhost Access via SSH Tunnel

For remote servers, use local port forwarding and access Control UI from localhost:

```bash
ssh -N -L 18789:127.0.0.1:18789 <host-alias-from-ssh-config>
```

Background variant:

```bash
ssh -fN -L 18789:127.0.0.1:18789 <host-alias-from-ssh-config>
```

Then open:

```text
http://127.0.0.1:18789/
```

## 3) Preferred Fix B: HTTPS Access for Non-Localhost Browsing

If user needs to open Control UI from non-localhost browser URL, use HTTPS (recommended):

```bash
# Native gateway mode (official integrated path):
openclaw gateway --tailscale serve
```

For Docker deployment, run Tailscale Serve or another HTTPS reverse proxy on the host and forward HTTPS traffic to `http://127.0.0.1:18789`.

## 4) HTTP Fallback (Last Resort): allowInsecureAuth With Token/Password Auth

Use this only when user must keep plain HTTP and accepts security downgrade.

Host CLI variant:

```bash
openclaw config get gateway.auth.mode --json
openclaw config set gateway.auth.mode token
openclaw config set gateway.controlUi.allowInsecureAuth true
openclaw config get gateway.controlUi.allowInsecureAuth --json
```

Docker Compose CLI variant:

```bash
docker compose run --rm openclaw-cli config get gateway.auth.mode --json
docker compose run --rm openclaw-cli config set gateway.auth.mode token
docker compose run --rm openclaw-cli config set gateway.auth.token <OPENCLAW_GATEWAY_TOKEN>
docker compose run --rm openclaw-cli config set gateway.controlUi.allowInsecureAuth true
docker compose run --rm openclaw-cli config get gateway.controlUi.allowInsecureAuth --json
docker compose restart openclaw-gateway
```

If current build still shows `device identity required` after this change, require HTTPS or localhost access instead of plain HTTP.

LAN break-glass link format (redact token in logs/checklist):

```text
http://<lan-host>:18789/#token=<OPENCLAW_GATEWAY_TOKEN>
```

Safety rule:

- Use this only with explicit user approval of insecure HTTP risk.
- Rotate/regenerate token after incident and migrate to HTTPS when feasible.

## 5) If LAN Direct Access Is Required: Firewall Allow Rule (Trusted CIDR Only)

Never open `18789` to `0.0.0.0/0`. Use trusted CIDR only (example `192.168.2.0/24`).

```bash
TRUSTED_CIDR="192.168.2.0/24"
PORT=18789

if command -v ufw >/dev/null 2>&1; then
  sudo ufw allow from "$TRUSTED_CIDR" to any port "$PORT" proto tcp
  sudo ufw status | grep "$PORT" || true
elif command -v firewall-cmd >/dev/null 2>&1; then
  sudo firewall-cmd --permanent --add-rich-rule="rule family=ipv4 source address=${TRUSTED_CIDR} port protocol=tcp port=${PORT} accept"
  sudo firewall-cmd --reload
  sudo firewall-cmd --list-rich-rules | grep "port=\"${PORT}\"" || true
else
  sudo iptables -C INPUT -p tcp -s "$TRUSTED_CIDR" --dport "$PORT" -j ACCEPT 2>/dev/null || \
  sudo iptables -I INPUT -p tcp -s "$TRUSTED_CIDR" --dport "$PORT" -j ACCEPT
  sudo iptables -S INPUT | grep -- "--dport ${PORT}" || true
fi
```

## 6) Post-Remediation Verification (Completion Gate)

```bash
ss -lntp | grep 18789
curl -I http://127.0.0.1:18789/
docker compose logs --tail=200 | grep -Ei "control ui requires device identity|device identity required" || true
curl -fsS http://127.0.0.1:18789/ | grep -Eio "device identity required|control ui requires device identity" | head -n 3 || true
docker compose logs --tail=200 | grep -Ei "origin=http://.*:18789|code=1008|device identity required" || true
```

Do not mark installation complete until the browser no longer shows `device identity required`.

If block remains on LAN URL, require localhost tunnel path or deploy HTTPS before using non-localhost URL.
