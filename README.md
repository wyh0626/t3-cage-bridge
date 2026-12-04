# t3-cage-bridge

用 Mac 本地这一套 [T3 Code](https://t3.codes)，直接拉起 [Cage](https://github.com/Lee-xeo/Claude-Cage) 虚拟机里的 Claude Code，并让虚拟机里的 Claude 反向把任务委派给 Mac 本地的 Codex。

Claude 继续待在 Cage 里保留各账号的专属代理出口；Codex 和会话管理留在 Mac 上；多个 Cage 账号可以在 T3 里同时开对话，不用来回切默认账号。

![Mac T3 Code 联动 Cage Claude 与本地 Codex](docs/architecture.png)

> 仅支持 macOS。个人维护项目，与 T3 Tools、Cage、Anthropic 无关联。

## 跟之前 SSH 方案的区别

之前在[这篇文章](https://www.ainewslog.com/zh/guides/claude-code-cage-t3-code/)里用的是 **T3 SSH 远程环境**（旧版文档和脚本已归档至 [`archive/ssh-mode/`](archive/ssh-mode/)），虚拟机里要单独跑一套 T3 服务端。

换成现在这套 **Mac 单 T3 + Tailscale & `socat` 回连** 后：

- **虚拟机里的 Claude 可以直接叫 Mac 本地 Codex 干活**（通过同一套 Mac T3 的 `delegate_task`）。
- **不用在客机再维护一套 T3 服务端**，项目、线程、父子任务全在 Mac 本机环境里。
- **多账号并发切换**：新建对话时直接选 `Cage Claude 01`、`Cage Claude 02`，各走各的专属代理，互不干扰。

## 怎么配置

### 推荐：直接喂给 AI 配好

仓库里的 [`AGENT_SETUP.md`](AGENT_SETUP.md) 是专门写给 AI Agent（Claude Code / Codex / Cursor 等）的完整执行手册。打开你本地的 AI 工具，把文件发给它，附下面这段话就行：

```text
按 AGENT_SETUP.md 帮我配置当前 Mac 和 Cage 环境，完成后按文档验收。
```

AI 会自动识别你的 Cage 版本、账号列表以及每个账号有没有绑定专属代理（有就配三层转发，没有就配单层），配完还会自动验证 Claude（`Linux`）能否成功委派 Mac Codex（`Darwin`）。

### 想自己看懂或手动配

整套链路的核心只有三件事：

1. **回连 Mac**：T3 启动 Claude 时会注入 `http://127.0.0.1:3773/mcp`。客机里的 `socat` 监听客机 `127.0.0.1:3773`，经 Cage 内置 Tailscale 的动态端口转回 Mac 的 `3773`。
2. **穿透账号隔离网络**：Cage `0.2.3+` 给绑定了专属代理的账号分配了独立的 Linux NetNS，每个账号有自己的 `127.0.0.1`，看不到客机主网络的 `socat`。所以加一层私有 Unix Socket 把 `3773` 桥接进账号 NetNS——走本地文件套接字，不碰路由表，账号的公网出口完全不变。
3. **包装脚本**：Mac 上每个账号放一个包装脚本（`~/.local/bin/claude-cage-t3-<编号>`），启动前自动刷新 Tailscale 端口、核对 Mac 的 `environmentId` 防止连错实例，并过滤掉 Cage CLI 输出到 stdout 的两行资源提示以免打断 JSON 握手。

完整的 systemd 单元、包装脚本代码和逐层验收命令都在 [`AGENT_SETUP.md`](AGENT_SETUP.md) 里，手动配可以直接对照照抄。

## 准备和注意

- **软件版本**：macOS、Mac 端 T3 Code（已启用本地 Codex）、Claude Cage `>= 0.2.3`、Tailscale、`jq`，以及客机里的 `socat`。
- **Tailscale 设置**：这套方案里 Mac 端 Tailscale 只用来接收 Cage 到 `3773` 的入站连接。建议在 Mac 的 Tailscale 设置里把 **Use Tailscale DNS**、**Use Tailscale subnets** 关掉，**Exit Node** 选 **None**，只保留 **Allow incoming connections** 开启，避免干扰本机现有的 VPN、代理或 DNS。
- **旧 SSH 方案迁移**：如果之前用过 SSH 模式，客机的 `127.0.0.1:3773` 可能还被旧的远程 T3 进程占着，切换前需要先停掉它。
- **关于 Worktree**：首次接入建议在普通项目目录验证；独立 Git worktree 的 `.git` 指向目录外的主仓库元数据，使用前先在客机确认 `git status`。

## 日常使用

打开 Mac 的 T3 Code，选**本机环境**，新建对话时选 **`Cage Claude 01`** 或 **`Cage Claude 02`**，直接跟 Claude 说把某步交给 Mac 本地的 Codex 就行：

> 先分析一下当前模块，然后用 `delegate_task` 让 Mac 本地的 Codex 跑一下本地构建，把结果告诉我。

## 常见问题

| 现象 | 原因 | 办法 |
|---|---|---|
| Mac 上点 Tailscale 的 Sign in 没反应，或报 `terminating_for_disable` | macOS 网络扩展停用卡住了 | 保存工作后重启 Mac；重启后按钮仍不动的话，用 Tailscale CLI 拿登录链接在浏览器打开 |
| Claude 能跑 Bash，但调 MCP 报 `ECONNREFUSED` | 该账号有独立 NetNS，没装账号级 `socat` | 按 `AGENT_SETUP.md` Phase 3.3 给该账号补装 UDS 中继和 NetNS 入口服务 |
| 账号 `socat` 日志报 `Permission denied` | 系统服务开启了家目录和系统目录保护 | 把 socket 放到 `%t/t3-cage-mcp/`，用 `BindReadOnlyPaths` 只读映射进去 |
| T3 启动 Claude 报 JSON 解析错或握手失败 | Cage 往 stdout 打印了两行 VM 资源提示 | 确认包装脚本用了 `bash` 且保留了 `strip_cage_banner`，预检命令加了 `</dev/null` |
| 虚拟机重启后连不上 | 账号 NetNS 尚未初始化或 `socat` 绑在旧命名空间 | 包装脚本启动前会跑 `cage account run <编号> -- auth status` 并检查 `/proc/$pid/ns/net` 自动重启 |

## 停用

在 T3 里切回原 provider、结束 `Cage Claude *` 对话，然后在客机停掉转发服务即可：

```sh
systemctl --user disable --now t3-cage-mcp.service t3-cage-mcp-local-*.service
sudo systemctl stop 't3-cage-mcp-account*.service'
```

## 参考

- 上一代 SSH 桥接笔记：[解决 Claude Code 本地环境问题的终极方案：Cage + T3 Code 配置指南](https://www.ainewslog.com/zh/guides/claude-code-cage-t3-code/)
- [Claude Cage 官方文档](https://claude-cage.com/docs/) · [外部客户端接入讨论 #1253](https://github.com/Lee-xeo/Claude-Cage/issues/1253)
- [Tailscale 与其他 VPN 共存说明](https://tailscale.com/docs/reference/faq/other-vpns)
