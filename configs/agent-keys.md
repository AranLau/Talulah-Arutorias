# Agent 凭据槽位（只写怎么配，不写值）

记录时间：2026-12-15　平台：Windows（win32）
来源：本机 `cc-switch.db`、`live-state.json`、`~/.claude/settings.local.json` 的实际结构，以及 Orca 官方文档
[Environment variables & secrets](https://orca.dev/docs/model/secrets-and-environment)。

**铁律：本文件不出现任何 token、endpoint 完整地址、key 值。凭据值永远不进本仓库。**

## 两条链路（先分清形态再配）

| 链路 | 位置 | 机制 | 形态 |
|---|---|---|---|
| 本机 | cc-switch 本地代理 | `cc-switch.exe` 监听 `127.0.0.1:15721`；`~/.claude/settings.local.json` 写 `ANTHROPIC_AUTH_TOKEN=PROXY_MANAGED` + `ANTHROPIC_BASE_URL=http://127.0.0.1:15721`；真 key 只存 `cc-switch.db`，代理转发时替换 | **代理形态** |
| 远端（公用 PC） | Orca Secrets & environment | 无代理、无落盘明文；secret 值存远端 OS keychain，Orca spawn agent/终端那一刻注入子进程环境 | **直连形态** |

本机代理现状快照（2026-12-15）：

- claude 应用 proxy 模式已启用（`proxy_enabled=1, enabled=1`，`127.0.0.1:15721`，请求日志开启），路由到 Xiaomi MiMo provider（`is_current=1`，健康检查通过）。
- codex / gemini / grokbuild / agy 有代理配置行但 `enabled=0`。
- `auto_failover_enabled=0`（故障转移关闭）；用量统计记在 cc-switch 内。
- `settings.json` 里的 `enableLocalProxy: false` 是另一个总开关，实际生效的是 per-app `proxy_config.enabled`。

## 远端需要的环境变量槽位

| 变量 | 敏感 | 说明 |
|---|---|---|
| `ANTHROPIC_BASE_URL` | 否 | MiMo Token Plan 的 Anthropic 兼容端点；**值不入库**，从本机 cc-switch provider 设置（直连形态 env）读取，配远端时手动带过去 |
| `ANTHROPIC_AUTH_TOKEN` | **是** | MiMo Token Plan 的 API token；只进远端 Orca Secrets（OS keychain），不进任何文件、不进本机的 `PROXY_MANAGED` 占位 |
| `ANTHROPIC_MODEL` | 否 | `mimo-v2.6-pro[1m]` |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` / `ANTHROPIC_DEFAULT_HAIKU_MODEL` | 否 | `mimo-v2.6-flash[1m]` |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_FABLE_MODEL` | 否 | `mimo-v2.6-pro[1m]` |
| `ANTHROPIC_DEFAULT_*_MODEL_NAME` | 否 | 显示名：sonnet/haiku → `mimo-v2.6-flash`，opus/fable → `mimo-v2.6-pro` |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 否 | `mimo-v2.6-flash[1m]` |
| `API_TIMEOUT_MS` | 否 | `3000000` |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | 否 | `1` |

**形态警告**：上表是**直连形态**（以 cc-switch provider 的 env 为准）。本机
`~/.claude/settings.local.json` 是**代理形态**（claude-* 模型名 + `PROXY_MANAGED` +
`127.0.0.1:15721`），**不要抄它去远端**——远端没有你的代理，抄了会把请求发到
不存在的 localhost 并用假 token 失败。

## 远端配置步骤（以 pengcheng8.liu 为例）

1. 远端装 Orca，版本对齐 `configs/orca-host.md`；在本机 Orca 通过 host 选择器绑定远端，
   或远端直接跑 Orca（登录一律在远端重新做，见 `sync-to-new-device.md`）。
2. 项目 Settings → **Secrets & environment**（按 host 绑定，选远端那台）：
   - Plain env：填上表所有"否"的行。
   - Secret：声明 `ANTHROPIC_AUTH_TOKEN`，值类型选 **This device**（存该 host 的
     OS keychain / safeStorage），填一次真 token。
3. 点 **Check** 确认解析 Ready（端到端测试，不落盘）。
4. （可选）把 secret **名字**写进仓库根 `orca.yaml` 的 `secrets:` 键，让槽位随仓库走；
   **值绝不进 orca.yaml**（见 [orca.yaml 文档](https://orca.dev/docs/model/orca-yaml)）。
5. 验证：
   - 从 Orca 进项目开 cc → 模型解析为 `mimo-v2.6-flash` / `mimo-v2.6-pro` 即通。
   - 从普通（非 Orca）shell 开 cc → 应无 token、鉴权失败——**这是隔离生效的预期表现**。

## 安全边界（公用 PC 上的实话）

- 注入范围 = **Orca spawn 的进程**（agent、worktree 终端、hook、bot）。非 Orca 进程
  环境里没有 token：没有全局 env、没有 `.env`、没有开放 localhost 代理——"orca 以外
  不可调取"靠的是**没有常驻凭据可捡**，不是靠藏文件。
- 边界是"Orca 以内"：Orca 项目内的普通终端也会被注入，`echo $ANTHROPIC_AUTH_TOKEN`
  能读到。字面上仍符合"orca 以外拿不到"，但要知道这个口子。
- 实习生用**独立 Windows 账号** → keychain 按用户隔离，完全拿不到；**共用账号** →
  无随手可捡的凭据，但同账号进程理论上仍可触达 keychain，绝对隔离做不到。
  公用 PC 建议给实习生单独账号。
- **远端不装 cc-switch、不开 15721 代理**：开放的 localhost 代理 = orca 以外任何本机
  进程都能花你的 token plan，正是要避免的形态。
- 本机 `PROXY_MANAGED` 代理形态只属于本机，不复制到任何远端。

## 换设备时的恢复动作

1. 按上表在新设备重建 env 槽位（直连形态）。
2. token 从密码管理器/原账号重新获取，手动填进新设备的 Orca Secrets；**不走 git**。
3. 与 `configs/sync-to-new-device.md` 配套执行；不一致时以实际命令输出为准并回写本文件。
