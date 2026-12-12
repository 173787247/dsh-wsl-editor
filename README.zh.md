# dsh-wsl-editor

> **DSH 0.3.0-rc.1：** 已适配 DeepSeek Harness `0.3.0-rc.1`（`engines.dsh: ^0.3.0-rc.1`）。
> **套件安装：** 见 [dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)。推荐 `KIT_SET=daily` | `llm` | `github` | `full`。故障树：[TROUBLESHOOTING.zh.md](https://github.com/173787247/dsh-wsl-kit/blob/master/docs/TROUBLESHOOTING.zh.md)。


DeepSeek Harness 插件：用 Windows 的 Cursor / VS Code / 记事本打开 WSL Linux 路径。

配套 **[dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)**。

[English → README.md](./README.md)

## 在套件里的位置

用 Windows 上的 Cursor、VS Code 或记事本打开一个 Linux 路径。

```mermaid
flowchart LR
  agent["dsh agent"] --> tool["win_editor"] --> win["Cursor / VS Code / 记事本"]
```

整套关系图和版本快照：[dsh-wsl-kit 中文说明](https://github.com/173787247/dsh-wsl-kit/blob/master/README.zh.md)。本插件是 **0.1.1**（full）。不要把那份总表抄进本 README。


## 兼容性

| 项 | 值 |
|----|----|
| **插件** | `dsh-wsl-editor` **0.1.1** |
| **最低 dsh** | ≥ **0.3.0-rc.1**（Windows 中继 `:3081` 一次性 `?token=`） |
| **最新验证** | 以 [dsh-wsl-kit 兼容性](https://github.com/173787247/dsh-wsl-kit#compatibility-2026-09) 为准（当前 **`0.3.0-rc.1`**）— 套件唯一真源 |
| **套件档位** | `full` 或单独安装 |
| **云端 Flash** | settings / `llm-deepseek` 使用 **`deepseek-flash`**（V4.1 Flash）；本插件不配置模型 id |
| **Agent Teams** | dsh rc.2 由核心支持（具名子代理 + 共享任务板）；旧实验 profile 已退役。本插件不依赖 |

套件版本地板：[`check-plugin-versions.sh`](https://github.com/173787247/dsh-wsl-kit/blob/master/scripts/check-plugin-versions.sh)。故障树：[TROUBLESHOOTING.zh.md](https://github.com/173787247/dsh-wsl-kit/blob/master/docs/TROUBLESHOOTING.zh.md)。

## 安装

```sh
dsh plugin --profile web add github:173787247/dsh-wsl-editor
```

重启 `dsh web` 并开**新**会话。工具：`win_editor`、`win_editor_status`。

| 工具 | 参数 | 说明 |
|------|------|------|
| `win_editor` | `path`，可选 `editor`、`line`、`column` | Cursor/Code 用 `-g file:line:column`；记事本忽略行列 |
| `win_editor_status` | （无） | 探测 Windows PATH 上是否有 cursor / code / notepad |

## 许可

MIT
