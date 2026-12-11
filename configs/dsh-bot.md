# DSH Bot 配置（Start-DSH）

来源：`orca bot list` + bot home 的实际文件结构。

## 基本信息

| 项 | 值 |
|---|---|
| 名称 | Start-DSH |
| Agent | dsh（DeepSeek Harness） |
| Bot home | `%USERPROFILE%\.orca\bots\start-dsh` |
| Chat | 1 个 Home Chat |

## Home 目录结构

```
start-dsh/
├── AGENTS.md      # Orca 写入的规则入口，每次启动读
├── CLAUDE.md      # 指向 AGENTS.md，Orca 写入，改动会被覆盖
├── SOUL.md        # 身份与工作方式：先查后说、默认只读、改动先批准
├── MEMORY.md      # 一行一条事实，最新在上，细节进 memory/<topic>.md
├── memory/        # 主题笔记（只放 Markdown）
└── skills/        # 自己的 skill（可选，SKILL.md 形式）
```

注意：`AGENTS.md`、`CLAUDE.md`、`bot.json` 由 Orca 写入，手改会被覆盖；要改行为就改 `SOUL.md` 和 `MEMORY.md`。

## SOUL 里的硬约束

- **先查后说**：判断只基于命令实际输出（`orca bot connectors`、`orca repo list`、`orca bot list`、`orca bot item show` 等）。
- **默认只读**：改动（连接器、设置、外部评论/标签/PR）先说明依据，等主人点头。
- **Never**：未经许可不在外部评论、打标签、发帖。

## 记忆约定

- 一行一条事实，带日期，最新在上。
- 细节写 `memory/<topic>.md`，不塞进 MEMORY.md。
- 不存秘密（token、cookie、密码）。
- 删除/替换一行用 `orca bot memory forget --fact '<原话>'`，直接手删会被写回。

## 换设备时的恢复动作

1. 在 Orca 里新建同作用域的 bot（或使用同一账号下的 bot）。
2. 把本仓库 `configs/dsh-bot.md` 与 `configs/orca-host.md` 的内容作为新 bot 的配置基线。
3. 新 bot 的 `SOUL.md` 按上面"SOUL 里的硬约束"重写；`MEMORY.md` 从本清单重建（不要从别的设备直接拷 token/日志）。
4. 用 `orca bot connectors` 复核新设备上的连接器状态。
