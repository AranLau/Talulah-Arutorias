# Orca 主机配置快照

记录时间：2026-12-11　平台：Windows（win32）
来源：下表每一行后面标注的命令，在本机实际执行所得。

## 版本与运行时

| 项 | 值 | 来源 |
|---|---|---|
| Orca 版本 | 1.4.305 | `orca --version` |
| 运行时状态 | appRunning=true, runtimeState=ready, graphState=ready | `orca status` |

## 已安装的 agent

| id | 名称 | 来源 |
|---|---|---|
| claude | Claude | `orca agent installed` |
| antigravity | Antigravity | 同上 |
| hermes | Hermes | 同上 |
| copilot | GitHub Copilot | 同上 |
| dsh | DeepSeek Harness（默认） | 同上 |

## Bot

| 项 | 值 |
|---|---|
| Bot | Start-DSH（agent: dsh） |
| 职责 | 初始化 Orca 设置，严格溯源 |
| Chat 数 | 1（Home Chat） |
| 绑定项目 | Talulah-Arutorias → `github:AranLau/Talulah-Arutorias` |

来源：`orca bot list`、`orca bot chats`、`orca project list`

## 连接器（`orca bot connectors`）

| 服务 | 用哪个工具 | 身份 | 登录/唤醒状态 |
|---|---|---|---|
| GitHub | `gh` | 主人（AranLau） | 已登录；**唤醒已连接**（@提及与关注事件会叫醒 bot） |
| Linear | `orca linear` | 主人 | 未登录 |
| Google | `orca gmail/calendar/contacts` | 主人 | 未登录 |
| Slack | `orca slack` | bot 自己（Start-DSH） | 未连接 |

## 插件（`orca plugin list` / `orca plugin catalog list`）

已安装 2 个，均为官方数据类插件：

- `stablyai.orca-github-vscode-theme` 1.0.0
- `stablyai.orca-vscode-default-themes` 1.0.0

插件目录（catalogs）：

- Orca Official Plugins — `https://github.com/stablyai/orca-plugins.git` (main) — official
- Orca Community Plugins — `https://github.com/stablyai/orca-community-plugins.git` (main)

## Agent 账号（`orca account list`）

- Claude / Codex / OpenCode / Devin：均使用 system default，无托管账号。
- Antigravity：1 个托管账号（邮箱已隐去，恢复时在 Settings 里重新登录即可）。

## 主机与环境（`orca host list` / `orca environment list`）

- `local`：本机（win32）。
- 另有 5 个已保存的 SSH 目标（crm-server、debian-box、hub-jump、pc-b、github.com），**当前均未连接**，地址不记录在此。
- 已保存的远程 Orca 环境：0 个（`No saved environments`）。

## 自动化与 MCP

- `orca automations list` → 无
- `orca mcp list` → 无 MCP server

## Skills（`orca skills installed`）

来源分布：

| 来源 | 说明 |
|---|---|
| Hermes home | 数量最多（一百多条） |
| Agent skills home | Orca 自带：`orca-cli`、`orchestration`、`orca-computer-use`、`agent-reach`、`grilling`、`watch` 等 |
| Claude Code home | `grill-me`、`grilling`、`agent-reach`、`watch` |
| Codex home / Codex home bundled / Codex plugin cache | Codex 自带与插件缓存 |
| Antigravity 插件 | `agy-powertools`、`agy-hud` 提供的 skill |

具体清单在真机上跑 `orca skills installed` 复核；不在此逐条抄录（会随插件更新变动）。

## 本机 git 网络注意

本机 `git` 直连 github.com 会被本地代理掐断（HTTPS 的 schannel/openssl 都失败，SSH 443 被直接关闭）。
可用做法——让 git 走本机代理（端口按实际代理而定）：

```powershell
git config http.proxy http://127.0.0.1:7897
```

`gh` 走自己的网络栈，不受此影响；`gh` 的 GraphQL 偶发 504 时改用 REST 接口可绕过。
