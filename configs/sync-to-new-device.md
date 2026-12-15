# 同步到新设备

## 前提结论（有出处，别跳过）

- Orca **没有**云端设置同步。任务时点（Orca 1.4.305）上游两个相关功能都未合并：
  - [stablyai/orca#9341 feat(settings): sync local settings to remote servers](https://github.com/stablyai/orca/pull/9341) — open
  - [stablyai/orca#26826 Add settings backup, import review, and recovery points](https://github.com/stablyai/orca/pull/26826) — open
- 所以多设备只有两条路：
  - **A. 远程服务器**：一台电脑跑 Orca 服务端、另一台只当界面（Tailscale 连），配置只在服务端一份。见 [Remote Orca Servers 文档](https://orca.dev/docs/remote-servers)。
  - **B. 本仓库（git 当同步载体）**：配置写成文字，人在另一台机器上按步骤恢复。就是你现在这条。

## B 方案的完整步骤

### 0. 新设备先装好

- Orca（版本对齐 `configs/orca-host.md`）
- `gh` 并登录同一 GitHub 账号：`gh auth status` 应显示 `Logged in to github.com`
- 需要时装 `git`，并确认能访问 github.com

### 1. 取清单

```powershell
git clone https://github.com/AranLau/Talulah-Arutorias.git
```

### 2. 恢复 Orca 本体

| 步骤 | 命令 | 对照文件 |
|---|---|---|
| 登录 GitHub 并开通唤醒 | `orca bot connectors --offer github` | `configs/orca-host.md` 连接器表 |
| 配 agent 凭据槽位 | 按 `configs/agent-keys.md` 在项目 Secrets & environment 填直连形态 env + secret | `configs/agent-keys.md` |
| 装插件 | `orca plugin install stablyai.orca-github-vscode-theme` 等 | 同上「插件」 |
| 加插件目录 | 需要时 `orca plugin catalog add <git-url> --approve` | 同上 |
| 登录各 agent 账号 | 用 `orca account add` 或在 Settings 里登录 | 同上「Agent 账号」 |
| 其它服务 | `orca bot connectors --offer linear|google|slack` | 同上 |

**不要**从旧设备拷 token、keyring 或登录态；登录一律在新设备重新做。

### 3. 恢复 bot

- 新建 bot，把 `configs/dsh-bot.md` 里的 SOUL 约束和记忆约定写进新 bot 的 `SOUL.md`。
- 跑一次 `orca bot connectors` 确认状态与清单一致。

### 4. 验证（全绿才算同步完成）

```powershell
orca --version                 # 期望 1.4.305 或更高
orca bot connectors            # GitHub: Signed in. 且 "Connected: Orca wakes ..."
orca plugin list               # 至少 2 个主题插件
orca plugin catalog list       # official + community 两个目录
orca agent installed           # 5 个 agent 全在
orca environment list          # 无远程环境时显示 No saved environments
orca automations list          # 无
orca mcp list                  # 无
```

另验凭据槽位（见 `configs/agent-keys.md`）：

- 项目 Secrets & environment 点 **Check** → Ready。
- 从 Orca 进项目开 cc → 模型解析为 `mimo-v2.6-flash` / `mimo-v2.6-pro`。
- 从非 Orca shell 开 cc → 鉴权失败（预期，说明没有常驻凭据泄露）。

## 已知坑

1. **git 直连 github.com 失败**（本机实测）：HTTPS 报 schannel/openssl 握手失败，SSH 走 443 被直接关闭。让 git 走本地代理：

   ```powershell
   git config http.proxy http://127.0.0.1:7897
   ```

   `gh` 不受影响；`gh` GraphQL 偶发 504 时改用 REST 即可。

2. **空仓库不能直接建 blob**：GitHub 的 Git Data API 在无提交的仓库上返回 409 `Git Repository is empty`。要么先用 Contents API 建一个提交，要么直接用 `git push`（本仓库已完成首次推送，可正常 push）。

3. **公开仓库**：恢复时只写到 `configs/`，不要把本机的 token、邮箱、内网地址写进来。
