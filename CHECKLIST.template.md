# OpenClaw Docker Linux 运行清单模板（只读）

模板规则：

- 本文件为模板，必须保持只读。
- 不得将运行进度写入此文件。
- 执行命令前先创建运行专用的副本。

复制命令：

```bash
mkdir -p ./runs
cp ./CHECKLIST.template.md ./runs/<YYYYMMDD-HHMMSS>-<target>-checklist.md
```

## 运行元数据

- 运行文件：
- 目标主机别名：
- 开始时间（UTC）：
- 最后更新时间（UTC）：
- 当前必需步骤：
- 是否需要操作员接力（`yes`/`no`）：
- 人工阻塞原因（如有）：

## 状态值

每步只能使用下列状态之一：

- `PENDING`
- `IN_PROGRESS`
- `PASS`
- `BLOCKED_HUMAN`
- `FAILED`
- `SKIPPED`

## 顺序守卫（强制）

1. 必需步骤必须按序执行：1 -> 2 -> 3 ... -> 10。
2. 步骤 `N` 在步骤 `N-1` 为 `PASS` 之前，不得为 `IN_PROGRESS` 或 `PASS`。
3. 命令执行门控：除非步骤 `N-1` 为 `PASS`，否则不得执行步骤 `N` 的命令或收集步骤 `N` 的佐证。
4. 当前步骤未 `PASS` 时，只运行用于修复当前步骤所需的命令。
5. 例外：会话中断或状态未知时允许恢复探针，但恢复探针的输出不得作为后续步骤的完成佐证。
6. 不得用推断或缺失的佐证回填 `PASS`。
7. 若出现乱序状态或命令执行，将第一个非法步骤及所有后续必需步骤重置为 `PENDING`，清除非法提前佐证，记录原因，从第一个非法步骤恢复。
8. 必需步骤不得标记为 `SKIPPED`，除非用户在对话中给出明确豁免，且豁免文字已记入佐证。

## 必需步骤

1. 从模板初始化清单（不得原地编辑）
- 状态：
- 佐证：
- 下一步：

2. SSH 目标已解析并经用户确认（`ssh -G ...`）
- 状态：
- 佐证：
- 下一步：

3. Docker 前置条件已校验（`docker --version`、`docker compose version`）
- 状态：
- 佐证：
- 下一步：

4. OpenClaw 已部署（`docker-setup.sh` 或等效方式）
- 状态：
- 佐证：
- 下一步：

5. 模型配置与健康检查通过（`configure`/`models status`/`doctor`/`agent probe`）
- 必须包含：
  - `openclaw config get agents.defaults.model.primary --json`
  - `openclaw models status --json`（无未解决的 provider-in-use 鉴权缺口；若有 `missingProvidersInUse` 则必须为空）
  - `openclaw doctor --json`（或 `openclaw doctor`），且无阻塞性的 provider/auth 失败
  - `openclaw agent --message "Reply exactly with MODEL_SETUP_OK."` 且输出包含 `MODEL_SETUP_OK`
- 防误通过：
  - 仅 `openclaw models list --all --provider <provider> --json` 不足以标记此步骤为 `PASS`。
  - 若默认模型指向 provider A 但仅 provider B 可达/可列，在修复前保持状态为 `FAILED` 或 `PENDING`。
  - 若探针在约 35–45s 超时并出现 `LLM request timed out.`，在判定原因前于同一时间窗口内记录 gateway 日志和上游模型服务日志。
  - 若宿主机端点检查成功但 gateway 容器内检查失败，归类为 Docker 网络拓扑问题；在修复容器内可达性之前不得标记 `PASS`。
  - 若上游返回协议不匹配提示（例如 legacy `/v1/chat/completions` 不受支持），在重试探针前记录 API 协议修复佐证（例如切换到 `openai-responses`）。
- 状态：
- 佐证：
- 下一步：

6. CLI 命令覆盖已通过
- 必须包含：
  - `openclaw models list --all --provider <provider> --json`
  - `openclaw gateway restart`
  - `openclaw gateway status --json`
- Docker 模式说明：`openclaw gateway restart` 可能打印非致命的服务提示（例如 `Gateway service disabled.`）；以 `gateway status --json` 成功为权威健康佐证。
- 硬门控：在步骤 5 为 `PASS` 之前，禁止执行步骤 6 的命令或收集佐证。
- 状态：
- 佐证：
- 下一步：

7. 目标主机上的 TUI 冒烟测试已通过
- 必须包含助手回复令牌：`TUI_SMOKE_OK`
- 硬门控：在步骤 6 为 `PASS` 之前，禁止执行步骤 7 的命令或收集佐证。
- 执行顺序：
  - 优先尝试 CLI 驱动的 TUI 探针：`openclaw tui --message "Reply exactly with TUI_SMOKE_OK." --timeout-ms <ms>`
  - 若 CLI 探针在当前环境下无法产生可用佐证，使用交互式 `openclaw tui` 并提供对话佐证。
- 防误阻塞：
  - 不得仅因命令为 `tui` 而将此步骤标记为 `BLOCKED_HUMAN`。
  - 只有在尝试 CLI 驱动探针且因需人工介入而失败时，才允许 `BLOCKED_HUMAN`。
- 状态：
- 佐证：
- 下一步：

8. 本地 CLI Control UI 门控通过（必须为本地，非远程 shell）
- 必须包含针对 `http://127.0.0.1:18789/` 的本地 CLI 检查
- 状态：
- 佐证：
- 下一步：

9. 已邀请人工验证 Control UI
- 必须提供明确的邀请说明，并请用户确认结果。
- 若用户测试 LAN URL 时出现 `device identity required` 而 localhost 隧道正常，佐证须包含 origin/错误日志行及修复选择（HTTPS/localhost 或 break-glass token 路径）。
- 若采用 break-glass token 模式，佐证须包含明确的用户风险接受及脱敏后的 tokenized LAN URL 格式（`http://<lan-host>:18789/#token=<REDACTED>`）。
- 状态：
- 佐证：
- 下一步：

10. 仅在所有必需步骤为 `PASS` 后关闭事件
- 必须包含最终 doctor 运行门控：
  - 在前置门控后执行 `openclaw doctor --json`（或 `openclaw doctor`）。
  - 输出无影响运行的严重问题。
  - 任何剩余警告须在佐证中记录非阻塞理由。
- 状态：
- 佐证：
- 下一步：

## 恢复快照（用于中断后的运行）

- 最后已知完成的步骤：
- 最后执行的命令：
- 最后错误文本：
- 恢复探针时间戳（UTC）：
- 恢复后的下一步：

## 用户请求的可选门控（条件性）

仅当用户在当前运行中明确请求时跟踪。
执行顺序门控：可选门控不得在必需步骤 1–10 全部 `PASS` 之前执行。

O1. 已请求 IM 频道插件接入（飞书 / Mattermost / MS Teams）
- 本 skill 中飞书默认路径：优先使用官方 onboarding 插件（`feishu-plugin-onboard`）而非内置 `feishu` 插件。
- 需提供 Docker 边界守卫佐证：
  - 是否需要宿主机侧包安装、
  - 对宿主机环境变更的明确用户确认、
  - 交互式 onboarding 命令的 Operator Relay 执行证明。
- 飞书佐证应包含：
  - 主机/版本预检（`openclaw -v`、Linux 主机）、
  - onboarding 安装执行（`feishu-plugin-onboard install`）、
  - `openclaw plugins list` 证明（`feishu-openclaw-plugin` 已加载、内置 `feishu` 已禁用）、
  - 配对批准佐证（`openclaw pairing approve feishu <code>`）。
- 若缺少 `feishu-plugin-onboard`，记录安装尝试及修复佐证。
- 若出现 registry/DNS 问题（例如 `EAI_AGAIN`），记录镜像切换重试佐证。
- 若安装器输出插件扫描风险警告，在保持插件启用前记录明确的用户确认决定。
- 状态：
- 佐证：
- 下一步：

O2. 已请求 ClawHub skill-pack 安装
- 推荐的 Docker 佐证模式：
  - `npx -y clawhub --workdir /home/node/.openclaw --cli-version`
  - 通过 `npx -y clawhub --workdir /home/node/.openclaw install <slug>` 至少安装 3 个
  - 通过 `openclaw skills list` 和 `openclaw skills check` 验证
- 若全局安装因 `EACCES` 失败，记录回退到 `npx`（除非用户要求，否则不要求提权 root）。
- 状态：
- 佐证：
- 下一步：

O3. 已请求 Memory Search 启用与验证
- 必须包含：
  - `openclaw config get agents.defaults.memorySearch --json`
  - `openclaw memory status --deep --index --verbose`
  - `openclaw memory search --query "<known marker>"`
- 凭据完整性守卫：
  - `agents.defaults.memorySearch.remote.apiKey` 不得为脱敏占位字符串（例如 `__OPENCLAW_REDACTED__`）。
  - 在佐证中隐藏真实密钥。
- 防误失败：
  - `web_search` 依赖链的警告（例如缺少 Brave Search 密钥）本身不导致 O3 失败。
- 状态：
- 佐证：
- 下一步：

## 完成规则

在满足以下条件之前不得声明完成：

1. 步骤 1–10 均为 `PASS`。
2. 无未解决的 `BLOCKED_HUMAN` 项。
3. 所有必需门控均有佐证记录。
4. 最终 `openclaw doctor` 输出经复查，确认对运行无阻塞。
5. 用户请求的任何可选门控（`O1`/`O2`/`O3`）为 `PASS`，或在佐证中记录明确的用户豁免。
