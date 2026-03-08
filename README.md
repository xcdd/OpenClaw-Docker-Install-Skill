# OpenClaw Docker Linux

OpenClaw Docker Linux skill：在 Linux 上通过 Docker 安装与排查 OpenClaw，支持 SSH 远程执行、清单式自主调试，以及 Control UI / 配对 / 鉴权问题修复。

## 适用场景

- Docker 方式安装 OpenClaw
- 首次配对、看板 Token 配置
- 模型 / 提供商接入与 `openclaw.json` 生成
- 配对 / 鉴权错误修复（如 `unauthorized`、`disconnected (1008): pairing required`）

## 安装方式

**Cursor / Codex**

将本仓库克隆到 skill 目录：

```bash
git clone https://github.com/xcdd/OpenClaw-Docker-Install-Skill.git ~/.cursor/skills/OpenClaw-Docker-Install-Skill
```

## 目录结构

| 路径 | 说明 |
|------|------|
| `SKILL.md` | 主技能说明与工作流 |
| `CHECKLIST.template.md` | 运行清单模板（只读） |
| `references/` | 安装命令、调试流程、模型配置等参考文档 |
| `runs/` | 每次运行生成的 checklist 副本（不随仓库发布） |
| `agents/` | skill 界面与描述配置 |

## 使用前提

- 准备好 Linux 系统主机，建议系统Debian或者Ubuntu。并且可以使用 SSH 访问。
- （仅通过Docker安装方式）安装好 Docker Engine 与 Docker Compose v2 ，如果没有安装，该Skill会尝试引导安装

## TODO

- [ ] 引入 CLI 安装方式
- [ ] 可视化安装进度
