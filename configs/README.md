# Orca / DSH 配置清单

这份清单记录**当前这台机器**上的 Orca 与 DSH 配置快照，用来在多设备之间同步。
所有条目都来自命令输出，不是凭印象写的；每份文件末尾都写了它对应的读取命令。

## 换设备怎么用

1. 装 Orca（[orca.dev](https://orca.dev)），版本对齐 `configs/orca-host.md` 里记的版本。
2. 从这份仓库按顺序恢复：`configs/sync-to-new-device.md`。
3. 恢复完逐条跑一遍"验证命令"，输出和这里一致就算同步成功。
4. 新设备与旧设备**不一致时以实际命令输出为准**，并回写更新这里的记录。

## 这份清单的边界

- 公开仓库：**不写** token、cookie、邮箱、内网 IP、SSH 地址、代理端口以外的网络标识。
- 只写"怎么配"，不写"配了什么值"中属于凭据的部分。
- 需要哪些凭据、在哪一层注入、远端怎么补，见 `configs/agent-keys.md`（同样只写槽位，不写值）。
- 机器相关的路径按 `%USERPROFILE%` 相对写法记，避免写死用户名。

## 怎么更新

在真实设备上跑下面这些命令，把结果按各文件末尾的命令说明回填：

```powershell
orca --version
orca bot connectors
orca bot list
orca agent installed
orca plugin list
orca plugin catalog list
orca account list
orca host list
orca environment list
orca automations list
orca mcp list
orca skills installed
orca project list
orca repo list
```

最后提交：`git add configs && git commit -m "configs: refresh snapshot" && git push`
