# AGENT_SETUP.md — AI Agent 自动化配置执行手册

> **用途**：本文件面向 AI Coding Agent（Claude Code / Codex / Cursor / Antigravity 等）。用户将本文件提供给你后，请严格按阶段执行探测、交互确认、幂等安装与分层验收，在 macOS 上打通 **「Mac 单套 T3 Code → Claude Cage（支持多账号/独立 NetNS）→ 反向委派 Mac 本地 Codex」**。

---

## 0. 全局硬性规则（Safety Invariants）

执行全程必须严格遵守，违反任一条立即停止并向用户汇报：

1. **零凭据泄露**：严禁读取、打印、记录或复制任何 Claude/Anthropic/Codex/Tailscale 的 OAuth Token、API Key、Cookie、邮箱地址或密码。调用 `auth status` 或 `claude-accounts.get` 时，只能提取布尔状态、账号编号（`number`）、稳定 ID（`id`）和是否绑定代理。
2. **零公网出口破坏**：严禁修改本机现有 VPN/代理、Mac 默认路由或 DNS，严禁修改 Cage 账号绑定的公网代理出口。Mac 端 Tailscale 必须保持 `CorpDNS=false`、`RouteAll=false`、`ExitNodeID=""`。
3. **写前必备份 + 原子替换**：修改 `~/.t3/userdata/settings.json`、已有包装脚本或已有 systemd unit 前，必须先备份带时间戳的原文件（权限 `0600`），并使用临时文件 + `mv`/`os.replace` 原子替换。
4. **Fail-closed 安全策略**：绝不允许在未核验 `environmentId` 匹配本机 Mac T3 的情况下启动会话；绝不静默跳过网桥校验。
5. **交互检查点（Human Gates）必须暂停等待用户确认**：
   - **Gate A（升级 Cage）**：若检测到 Cage 版本 `< 0.2.3`，先征得用户同意再升级（升级会重启 Cage 环境）。
   - **Gate B（Tailscale 登录/授权）**：需要用户在浏览器或系统设置完成登录/授权时，**绝不向用户索要密码**；直接提供 CLI 获取到的授权链接或指引步骤，等待用户回复“已授权”。
   - **Gate C（接管客机 3773 端口）**：若客机 `127.0.0.1:3773` 正被旧的 SSH 远程 T3 进程占用，必须先确认该进程属于 `~/.t3/runtime/versions/*/t3 serve`，并征得用户同意“可断开旧远程连接”后再终止。
   - **Gate D（选择接入账号与安装系统服务）**：探测完账号列表后，向用户确认要接入哪些账号编号，以及是否允许安装 systemd 单元（独立 NetNS 账号需要客机内 `sudo` 安装 `/etc/systemd/system/t3-cage-mcp-account<N>.service`）。

---

## Phase 0：只读环境探测（Discovery）

先执行只读探测，收集以下变量，**不要修改任何文件或进程**：

### 0.1 探测 Mac 宿主机基础组件

```bash
# 1. 查找 cage 与 jq 绝对路径
CAGE_BIN="$HOME/Applications/Cage.app/Contents/Resources/cage"
[ -x "$CAGE_BIN" ] || CAGE_BIN="/Applications/Cage.app/Contents/Resources/cage"
JQ_BIN="$(command -v jq || true)"

echo "CAGE_BIN=$CAGE_BIN (exists=$([ -x "$CAGE_BIN" ] && echo yes || echo no))"
[ -x "$CAGE_BIN" ] && echo "CAGE_VERSION=$("$CAGE_BIN" version)"
echo "JQ_BIN=$JQ_BIN"

# 2. 检查 T3 Code 监听地址、端口与 environment-id
lsof -nP -iTCP:3773 -sTCP:LISTEN || true
cat "$HOME/.t3/userdata/server-runtime.json" 2>/dev/null | "$JQ_BIN" '{host,port,serverVersion}' || true
echo "MAC_T3_ENV_ID=$(cat "$HOME/.t3/userdata/environment-id" 2>/dev/null || echo MISSING)"

# 3. 检查 Mac T3 是否已启用本地 codex provider
cat "$HOME/.t3/userdata/settings.json" 2>/dev/null | "$JQ_BIN" '.providerInstances | map_values({driver,displayName,enabled})' || true

# 4. 检查 Tailscale 客户端与当前状态
for ts in /Applications/Tailscale.app/Contents/MacOS/Tailscale /opt/homebrew/bin/tailscale /usr/local/bin/tailscale; do
    if [ -x "$ts" ]; then TS_BIN="$ts"; break; fi
done
echo "TS_BIN=${TS_BIN:-MISSING}"
if [ -n "${TS_BIN:-}" ]; then
    "$TS_BIN" status --json 2>&1 | "$JQ_BIN" '{BackendState,SelfIP:(.TailscaleIPs[0]//null)}' 2>/dev/null || true
    "$TS_BIN" debug prefs 2>/dev/null | "$JQ_BIN" '{CorpDNS,RouteAll,ExitNodeID}' || true
fi
```

**判定检查**：
- 若 `JQ_BIN` 缺失：提示安装 `brew install jq`（获准后执行）。
- 若 `CAGE_BIN` 不存在或 Cage 未启动：提示用户先打开并解锁 Claude Cage。
- 若 `CAGE_VERSION < 0.2.3`：触发 **Gate A**，说明 `v0.2.3+` 提供官方 `cage account run <编号>` 多账号入口，询问是否升级。
- 若 Mac T3 仅监听 `127.0.0.1:3773` 而非 `0.0.0.0:3773` / `*:3773`：暂停并提示用户在 T3 Code 设置中开启允许 Tailscale / 局域网访问，否则 Cage 无法经 Tailscale 到达 Mac `3773`。
- 若 Mac T3 未启用 `codex` provider：提示用户先确认 Mac 本地 Codex 已启用并可用。

### 0.2 探测 Cage 账号列表、Tailscale 与客机环境

```bash
# 定义过滤 Cage CLI 头部两行 Banner 的辅助函数（后续所有 cage run 解析 stdout 均需通过此过滤）
strip_cage_banner() {
    /usr/bin/perl -ne 'BEGIN {$|=1; $pre=1} if ($pre && /^  (?:Resources: CPUs: \d+, Memory: \d+ GiB, Disk: \d+ GiB|Base VM: built \d{4}-\d{2}-\d{2})\r?$/) {next} $pre=0; print'
}

# 1. 查询 Cage 账号列表（仅输出编号、稳定 ID、状态、是否绑定专属代理，不打印邮箱/凭据）
"$CAGE_BIN" agent call claude-accounts.get | "$JQ_BIN" '{
  status,
  accounts: [.data.accounts[]? | {
    number,
    id,
    status,
    enabled,
    hasBoundProxy: ((.proxy_node_id // "") != "")
  }]
}'

# 2. 查询 Cage 端 Tailscale 状态
"$CAGE_BIN" agent call tailscale.get | "$JQ_BIN" '{
  status,
  backend: .data.backend,
  peerCount: ((.data.peers // []) | length),
  forwardCount: ((.data.forwards // []) | length)
}'

# 3. 探测客机用户名、UID、socat、3773 端口占用、现有 netns
"$CAGE_BIN" run --workdir /tmp /bin/sh -c '
  echo "GUEST_USER=$(id -un)"
  echo "GUEST_UID=$(id -u)"
  echo "SOCAT=$(command -v socat || echo MISSING)"
  echo "PORT_3773=$(ss -Hltnp "sport = :3773" || true)"
  echo "NETNS=$(ls /run/netns 2>/dev/null | tr "\n" " ")"
  echo "SUDO_NOPASS=$(sudo -n true 2>/dev/null && echo yes || echo no)"
' </dev/null | strip_cage_banner
```

**汇总探测结果并执行 Gate D**：
向用户简要汇报：
- 发现的可用账号列表（账号编号 + 是否绑定专属代理 → 决定该账号采用 **单层 `socat`** 还是 **三层 `socat` + 私有 UDS** 模式）；
- Tailscale 两端是否已就绪；
- 客机 `3773` 当前是否空闲或被旧进程占用；
- 请用户确认需要配置哪些账号编号（例如全部，或指定 `01`、`02`）。

---

## Phase 1：Tailscale 组网与最小侵入配置

### 1.1 Mac 端 Tailscale

1. 若未安装 Tailscale：引导用户安装 Tailscale for macOS，不擅自修改本机现有 VPN 或代理配置。
2. 若未登录（`BackendState == NeedsLogin`）：
   - 先设置最小侵入参数（不接管 DNS、不接受子网路由、不选出口节点）：
     ```bash
     "$TS_BIN" set --accept-dns=false --accept-routes=false --exit-node=""
     ```
   - 触发登录或获取 `AuthURL`：若客户端 GUI 点击 Sign in 无反应，查看 `systemextensionsctl list | grep -i tailscale`：
     - 若出现 `terminating_for_disable`：说明 macOS 系统扩展停用卡死，**停止操作并告知用户需重启 Mac 恢复**（不要重复点击启用或重装）。
     - 若扩展正常但 UI 按钮不弹浏览器：运行 `"$TS_BIN" status --json` 或 `"$TS_BIN" up --accept-dns=false --accept-routes=false` 获取登录链接并交由用户浏览器授权（**Gate B**）。
3. 确认最终状态满足：
   - `"$TS_BIN" ip -4` 返回合法 `100.64.0.0/10` 地址（记为 `MAC_TS_IP`）；
   - `"$TS_BIN" debug prefs | jq '{CorpDNS,RouteAll,ExitNodeID}'` 为 `false / false / ""`。
   - 本机自检：`curl --noproxy '*' -sS -o /dev/null -w '%{http_code}\n' "http://${MAC_TS_IP}:3773/mcp"` 返回 `401`。

### 1.2 Cage 端 Tailscale 与动态转发连通性检查

1. 若 Cage 端 `backend != "Running"`：引导用户在 Cage 工作台 **Tailscale → 安装/连接并登录**（或提供 Cage 返回的授权 URL），使用与 Mac 相同的账号加入同一 tailnet（**Gate B**）。
2. 两端均在线后，通过 Cage Agent API 申请动态端口并从客机实测连通性与 `environmentId`：

```bash
MAC_TS_IP=$("$TS_BIN" ip -4)
MAC_T3_ENV_ID=$(cat "$HOME/.t3/userdata/environment-id")

DYN_PORT=$(printf '{"host":"%s","port":3773}' "$MAC_TS_IP" |
  "$CAGE_BIN" agent request POST /api/tailscale/open-service --input - |
  "$JQ_BIN" -er --arg ip "$MAC_TS_IP" '
    select(.status == "completed")
    | .data.body.forwards[]
    | select(.host == $ip and .port == 3773)
    | .address
    | capture("^127\\.0\\.0\\.1:(?<p>[0-9]{1,5})$").p
  ')

echo "DYN_PORT=$DYN_PORT"

# 验证 /mcp 返回 401 且 environmentId 匹配 Mac
"$CAGE_BIN" run --workdir /tmp /bin/sh -c '
  set -eu
  code=$(curl --noproxy "*" -sS --max-time 5 -o /dev/null -w "%{http_code}" "http://127.0.0.1:$1/mcp")
  env_id=$(curl --noproxy "*" -fsS --max-time 5 "http://127.0.0.1:$1/.well-known/t3/environment" | python3 -c "import sys,json; print(json.load(sys.stdin)[\"environmentId\"])")
  echo "HTTP_CODE=$code"
  echo "MATCH=$([ "$env_id" = "$2" ] && echo YES || echo NO)"
' sh "$DYN_PORT" "$MAC_T3_ENV_ID" </dev/null | strip_cage_banner
```

**继续条件**：`HTTP_CODE=401` 且 `MATCH=YES`。否则停止排查 Tailscale ACL 或 Mac T3 监听地址。

---

## Phase 2：确保客机 `socat` 就绪并安全接管客机 `3773`

1. 若 Phase 0 发现客机缺少 `socat`，在客机安装：`sudo apt-get update && sudo apt-get install -y socat`。
2. 检查客机 `127.0.0.1:3773` 监听进程：
   - **空闲或已由 `socat` 监听**：直接进入 Phase 3。
   - **被其他进程占用**：检查 PID 对应的 `/proc/$pid/exe` 和 `/proc/$pid/cmdline`：
     - 若为 `$HOME/.t3/runtime/versions/*/t3` 且参数含 `serve`（旧 SSH 远程 T3 服务）：触发 **Gate C**，征得用户同意后执行 `kill -TERM "$pid"` 并等待端口释放。
     - 若为未知进程：**禁止强杀**，报告进程详情并交由用户决策。

---

## Phase 3：安装客机侧 systemd `socat` 服务

### 3.1 安装公共主网桥（所有账号共享，必装）

无论单账号还是多账号、是否绑定专属代理，均需在客机安装 `~/.config/systemd/user/t3-cage-mcp.service`：

```bash
"$CAGE_BIN" run --workdir /tmp /bin/sh -c '
  set -eu
  umask 077
  dest="$HOME/.config/systemd/user"
  mkdir -p "$dest"
  unit="$dest/t3-cage-mcp.service"
  [ ! -e "$unit" ] || cp -p "$unit" "$unit.bak.$(date +%s)"
  cat > "$unit" <<'\''EOF'\''
[Unit]
Description=T3 Code MCP loopback bridge

[Service]
# 开机提前占住客机 3773，防止旧 SSH 远程 T3 抢占；
# 未刷新动态映射前上游为 0（拒绝转发），杜绝误连失效端口。
Environment=UPSTREAM_PORT=0
EnvironmentFile=-%t/t3-cage-mcp/upstream.env
Restart=on-failure
RestartSec=3
ExecStart=/usr/bin/socat TCP4-LISTEN:3773,bind=127.0.0.1,reuseaddr,fork TCP4:127.0.0.1:${UPSTREAM_PORT}

[Install]
WantedBy=default.target
EOF
  systemctl --user daemon-reload
  systemctl --user enable t3-cage-mcp.service
' </dev/null | strip_cage_banner
```

### 3.2 判断每个目标账号是否需要独立 NetNS 穿透（关键分支）

对用户选定的每一个账号 `<NUM>`（稳定 ID 为 `<ACCOUNT_ID>`）：

1. 先触发一次官方只读探测，确保该账号的托管网络已初始化：
   ```bash
   "$CAGE_BIN" account run "<NUM>" -- auth status </dev/null >/dev/null
   ```
2. 检查客机是否存在 `/run/netns/net-<ACCOUNT_ID>`：
   - **不存在（无独立 NetNS）**：该账号与客机共享 `127.0.0.1`，**跳过 3.3**，直接进入 Phase 4（使用简版包装脚本，不含 NetNS 启动段）。
   - **存在（有独立 NetNS，绑定了专属代理）**：**必须执行 3.3**，为该账号安装两层额外 `socat`（私有 Unix Socket 中继 + 账号 NetNS 入口）。

### 3.3 为每个独立 NetNS 账号安装 UDS 中继 + NetNS 入口

将下列命令中的 `<NUM>`（如 `01` / `02`）、`<ACCOUNT_ID>`（24 位 hex ID）、`<GUEST_USER>`、`<GUEST_UID>` 替换为 Phase 0 探测到的实际值后执行：

```bash
"$CAGE_BIN" run --workdir /tmp /bin/sh -s -- "<NUM>" "<ACCOUNT_ID>" "<GUEST_USER>" "<GUEST_UID>" <<'GUEST'
set -eu
NUM="$1"
ACC_ID="$2"
GUSER="$3"
GUID="$4"

# 1. User unit: 私有 Unix Domain Socket 中继（客机主网络）
umask 077
user_dir="$HOME/.config/systemd/user"
mkdir -p "$user_dir"
local_unit="$user_dir/t3-cage-mcp-local-${NUM}.service"
[ ! -e "$local_unit" ] || cp -p "$local_unit" "$local_unit.bak.$(date +%s)"
cat > "$local_unit" <<EOF
[Unit]
Description=Private Unix socket to the verified T3 guest loopback bridge (Account ${NUM})
Requires=t3-cage-mcp.service
After=t3-cage-mcp.service

[Service]
UMask=0077
ExecStart=/usr/bin/socat UNIX-LISTEN:%t/t3-cage-mcp/account${NUM}.sock,mode=0600,unlink-early,fork TCP4:127.0.0.1:3773
Restart=on-failure
RestartSec=3
EOF

# 2. System unit: 账号 NetNS 内 127.0.0.1:3773 入口（最小权限沙箱 + BindReadOnlyPaths）
tmp_sys=$(mktemp)
cat > "$tmp_sys" <<EOF
[Unit]
Description=Account ${NUM} loopback ingress for Mac T3 MCP

[Service]
User=${GUSER}
Group=${GUSER}
NetworkNamespacePath=/run/netns/net-${ACC_ID}
ExecStart=/usr/bin/socat TCP4-LISTEN:3773,bind=127.0.0.1,reuseaddr,fork UNIX-CONNECT:/run/t3-cage-${NUM}/account${NUM}.sock
NoNewPrivileges=yes
CapabilityBoundingSet=
RestrictAddressFamilies=AF_UNIX AF_INET
ProtectSystem=strict
ProtectHome=yes
RuntimeDirectory=t3-cage-${NUM}
BindReadOnlyPaths=/run/user/${GUID}/t3-cage-mcp:/run/t3-cage-${NUM}
PrivateTmp=yes
UMask=0077
Restart=on-failure
RestartSec=3
EOF

sys_unit="/etc/systemd/system/t3-cage-mcp-account${NUM}.service"
if [ -e "$sys_unit" ]; then
    sudo -n cp -p "$sys_unit" "${sys_unit}.bak.$(date +%s)"
fi
sudo -n install -o root -g root -m 644 "$tmp_sys" "$sys_unit"
rm -f "$tmp_sys"

systemctl --user daemon-reload
sudo -n systemctl daemon-reload
GUEST
```

---

## Phase 4：在 Mac 安装按账号包装脚本

为每个目标账号 `<NUM>` 在 Mac 上创建 `~/.local/bin/claude-cage-t3-<NUM>`（如已有同名文件，先备份为 `.bak.<timestamp>`）。

脚本模板（生成时替换 `JQ_BIN`、`ACCOUNT_NUM`、`ACCOUNT_ID`、`HAS_NETNS` 四个参数）：

```bash
#!/bin/bash
set -u

# ===== 由 Agent 按探测结果写入的账号参数 =====
ACCOUNT_NUM="<NUM>"
ACCOUNT_ID="<ACCOUNT_ID>"
HAS_NETNS="<yes_or_no>"
JQ_BIN="<JQ_BIN>"
# ============================================

LOCAL_UDS_SVC="t3-cage-mcp-local-${ACCOUNT_NUM}.service"
ACCOUNT_NS_SVC="t3-cage-mcp-account${ACCOUNT_NUM}.service"

cage="$HOME/Applications/Cage.app/Contents/Resources/cage"
[ -x "$cage" ] || cage=/Applications/Cage.app/Contents/Resources/cage
t3_port=3773
mac_ip=

get_mac_ip() {
    for ts in /Applications/Tailscale.app/Contents/MacOS/Tailscale /opt/homebrew/bin/tailscale /usr/local/bin/tailscale; do
        [ -x "$ts" ] || continue
        mac_ip=$("$ts" ip -4 2>/dev/null) || continue
        printf '%s\n' "$mac_ip" | awk -F. 'NF==4 && $1==100 && $2>=64 && $2<=127 && $3~/^[0-9]+$/ && $3<=255 && $4~/^[0-9]+$/ && $4<=255 {ok=1} END {exit !(NR==1 && ok)}' && return 0
    done
    return 1
}

strip_cage_banner() {
    /usr/bin/perl -ne 'BEGIN {$|=1; $pre=1} if ($pre && /^  (?:Resources: CPUs: \d+, Memory: \d+ GiB, Disk: \d+ GiB|Base VM: built \d{4}-\d{2}-\d{2})\r?$/) {next} $pre=0; print'
}

refresh_bridge() {
    get_mac_ip || return 1
    mapping=$(printf '{"host":"%s","port":%s}' "$mac_ip" "$t3_port" |
        "$cage" agent request POST /api/tailscale/open-service --input -) || return 1
    address=$(printf '%s' "$mapping" | "$JQ_BIN" -er --arg ip "$mac_ip" --argjson port "$t3_port" '
        select(.status == "completed")
        | .data.body.forwards[]
        | select(.host == $ip and .port == $port)
        | .address
        | select(test("^127\\.0\\.0\\.1:[0-9]{1,5}$"))
    ') || return 1
    upstream_port=${address##*:}
    [ "$upstream_port" != "$t3_port" ] || return 1

    # 并发加锁更新客机主网桥 upstream.env
    "$cage" run --workdir /tmp /bin/sh -c '
        set -eu
        umask 077
        config="${XDG_RUNTIME_DIR:-/run/user/$(id -u)}/t3-cage-mcp"
        mkdir -p "$config"
        service=t3-cage-mcp.service
        exec 9>"$config/update.lock"
        flock -x 9
        if [ "$(cat "$config/upstream.env" 2>/dev/null || true)" = "UPSTREAM_PORT=$1" ]; then
            systemctl --user start "$service"
        else
            temporary=$(mktemp "$config/upstream.XXXXXX")
            printf "UPSTREAM_PORT=%s\n" "$1" > "$temporary"
            mv -f "$temporary" "$config/upstream.env"
            systemctl --user restart "$service"
        fi
    ' sh "$upstream_port" </dev/null || return 1

    # Fail-closed 强校验：确认客机 127.0.0.1:3773 指向当前 Mac T3
    expected=$(cat "$HOME/.t3/userdata/environment-id") || return 1
    [ -n "$expected" ] || return 1
    actual=$("$cage" run --workdir /tmp /usr/bin/curl -fsS --noproxy '*' --max-time 4 \
        http://127.0.0.1:3773/.well-known/t3/environment </dev/null | strip_cage_banner | "$JQ_BIN" -er .environmentId) || return 1
    [ "$expected" = "$actual" ] || return 1

    # 独立 NetNS 账号：确保 UDS 中继运行且 NetNS 入口附着在当前最新命名空间
    if [ "$HAS_NETNS" = "yes" ]; then
        "$cage" run --workdir /tmp /bin/sh -c '
            set -eu
            systemctl --user start "$1"
            ns="/run/netns/net-$2"
            svc="$3"
            test -e "$ns" || exit 7
            pid=$(systemctl show -p MainPID --value "$svc")
            if [ "$pid" = 0 ] || ! test "/proc/$pid/ns/net" -ef "$ns"; then
                sudo -n systemctl restart "$svc"
            fi
            systemctl is-active --quiet "$svc"
        ' sh "$LOCAL_UDS_SVC" "$ACCOUNT_ID" "$ACCOUNT_NS_SVC" </dev/null || return 1
    fi
}

case "${1:-}" in
    --version|-v|--help|-h|auth) ;;
    *)
        "$cage" account run "$ACCOUNT_NUM" -- auth status </dev/null >/dev/null || exit 1
        for attempt in 1 2 3 4 5 6; do
            if refresh_bridge >/dev/null 2>&1; then
                break
            fi
            if [ "$attempt" -eq 6 ]; then
                printf '%s\n' 'Cage: T3 MCP bridge unavailable. Check Cage and Tailscale connectivity and guest port 3773.' >&2
                exit 1
            fi
            sleep 2
        done
        ;;
esac

exec "$cage" account run "$ACCOUNT_NUM" -- "$@" > >(strip_cage_banner)
```

安装后必须检查语法与可执行权限：
```bash
chmod 755 "$HOME/.local/bin/claude-cage-t3-<NUM>"
bash -n "$HOME/.local/bin/claude-cage-t3-<NUM>"
"$HOME/.local/bin/claude-cage-t3-<NUM>" --version
"$HOME/.local/bin/claude-cage-t3-<NUM>" -p --help </dev/null | head -3
```
*(执行 `-p --help` 会顺带触发一次完整的网桥刷新与 NetNS 服务拉起，便于进入 Phase 6 验收。)*

---

## Phase 5：原子更新 Mac T3 Code Provider 配置

使用 Python 原子更新 `~/.t3/userdata/settings.json`：
1. 先以 `0600` 权限备份原文件为 `settings.before-cage-socat-<ns>.json`。
2. 保留已有所有其他 Provider（如 `codex` 等）及已有线程使用的 Provider key 不变。
3. 为每个目标账号 `<NUM>` 添加/更新 Provider：
   - Key：`claudeAgent_cage_<NUM>`（若此前已存在指向同一账号的 `claudeAgent_cage`，可保留原 key 仅更新 `displayName` 以兼容旧线程）
   - `driver`: `"claudeAgent"`
   - `displayName`: `"Cage Claude <NUM>"`
   - `enabled`: `true`
   - `config.binaryPath`: `"$HOME/.local/bin/claude-cage-t3-<NUM>"`（必须为绝对路径）
   - 不设置 `CLAUDE_CONFIG_DIR` 与额外 `launchArgs`。
4. 通过 `tempfile.mkstemp` + `os.replace` 原子落盘，并校验输出 JSON 可正常解析。

---

## Phase 6：四层自动化验收（Verification）

全部 4 层必须逐一通过才算完成：

### Layer 1：客机服务状态与 NetNS 链路校验

```bash
MAC_T3_ENV_ID=$(cat "$HOME/.t3/userdata/environment-id")
"$CAGE_BIN" run --workdir /tmp /bin/sh -s -- "<NUM>" "<ACCOUNT_ID>" "<GUEST_USER>" "<HAS_NETNS>" "$MAC_T3_ENV_ID" <<'GUEST'
set -eu
NUM="$1"; ACC_ID="$2"; GUSER="$3"; HAS_NETNS="$4"; EXPECTED_ID="$5"

systemctl --user is-active t3-cage-mcp.service
if [ "$HAS_NETNS" = "yes" ]; then
  systemctl --user is-active "t3-cage-mcp-local-${NUM}.service"
  systemctl is-active "t3-cage-mcp-account${NUM}.service"
  actual=$(sudo -n ip netns exec "net-${ACC_ID}" runuser -u "$GUSER" -- \
    curl --noproxy '*' -fsS --max-time 5 http://127.0.0.1:3773/.well-known/t3/environment |
    python3 -c 'import sys,json; print(json.load(sys.stdin)["environmentId"])')
  code=$(sudo -n ip netns exec "net-${ACC_ID}" runuser -u "$GUSER" -- \
    curl --noproxy '*' -sS --max-time 5 -o /dev/null -w '%{http_code}' http://127.0.0.1:3773/mcp)
else
  actual=$(curl --noproxy '*' -fsS --max-time 5 http://127.0.0.1:3773/.well-known/t3/environment |
    python3 -c 'import sys,json; print(json.load(sys.stdin)["environmentId"])')
  code=$(curl --noproxy '*' -sS --max-time 5 -o /dev/null -w '%{http_code}' http://127.0.0.1:3773/mcp)
fi

test "$actual" = "$EXPECTED_ID"
test "$code" = "401"
echo "LAYER1_PASS account=${NUM} http=${code}"
GUEST
```

### Layer 2：包装脚本登录态与多账号身份互异校验（脱敏）

```bash
python3 - <<'PY'
import json, pathlib, subprocess, sys
# 自动检测已安装的按账号包装脚本
scripts = sorted((pathlib.Path.home() / ".local/bin").glob("claude-cage-t3-*"))
identities = []
for p in scripts:
    if not p.is_file(): continue
    name = p.name
    r = subprocess.run([str(p), "auth", "status"], capture_output=True, text=True, timeout=40, check=True)
    data = json.loads(r.stdout)
    ok = bool(data.get("loggedIn"))
    ident = data.get("accountUuid") or data.get("email")
    print(f"{name}: loggedIn={ok}, identity_present={bool(ident)}")
    assert ok, f"{name} is not logged in"
    if ident: identities.append(ident)
if len(identities) >= 2:
    print("distinct_accounts=", len(set(identities)) == len(identities))
PY
```

### Layer 3：Mac Tailscale 最小侵入复核

```bash
"$TS_BIN" debug prefs | "$JQ_BIN" '{CorpDNS,RouteAll,ExitNodeID}'
# 必须全部为 false / false / ""
```

### Layer 4：端到端只读编排验收（Claude `Linux` → MCP → Mac Codex `Darwin`）

1. 在临时目录创建只读验收项目（不污染用户真实代码仓库）：
   ```bash
   mkdir -p /tmp/cage-t3-socat-verify
   cd /tmp/cage-t3-socat-verify
   [ -d .git ] || git init -q
   printf 'Cage T3 verification\n' > check.txt
   ```
2. 通过 `t3` CLI（或指导用户在 Mac T3 UI 中）将该临时目录加入项目，并对每个已配置的 `Cage Claude <NUM>` 发起一次只读对话（多账号时可并行测试），提示词如下：
   ```text
   请做一次只读验收（不要修改任何文件）：
   1. 在你自己的 Bash 运行 uname -s 并读取当前目录的 check.txt；
   2. 调用 t3-code 的 orchestrator_capabilities，确认同一本地环境下的 codex provider 与可用模型；
   3. 使用 delegate_task 委派给该本地 codex provider，让子任务执行 uname -s 和 pwd 并原样返回；
   4. 等待子任务完成，汇报 taskId 以及 Claude 和 Codex 各自的原始输出。
   ```
3. **端到端通过标准**：
   - Claude 自身输出 `uname -s` 为 **`Linux`**，且正确读出 `check.txt`；
   - `orchestrator_capabilities` 与 `delegate_task` 均调用成功；
   - Codex 子任务输出 `uname -s` 为 **`Darwin`**，且 `pwd` 为 Mac 本机路径（`/private/tmp/cage-t3-socat-verify` 或 `/tmp/cage-t3-socat-verify`）。
4. 验收通过后，询问用户是否需要移除临时测试项目 `/tmp/cage-t3-socat-verify`。

---

## Phase 7：故障自动诊断与修复决策表

执行过程中遇到以下报错时，按对应动作自愈或上报：

| 报错特征 | 根因定位 | Agent 处理动作 |
| --- | --- | --- |
| `terminating_for_disable not in state to be enabled` | macOS Tailscale 系统扩展停用卡死 | **停止操作**，告知用户保存工作后重启 Mac 再继续，切勿重装 Tailscale |
| `ECONNREFUSED`（Claude 调 MCP 失败，但客机主网 `3773` 返回 `401`） | 该账号在独立 NetNS 内，缺少 UDS + NetNS 入口服务 | 检查 `/run/netns/net-<ACCOUNT_ID>`，补装 Phase 3.3 两个 unit 并将脚本 `HAS_NETNS` 设为 `yes` |
| `socat ... connect(AF=1 ...): Permission denied` | system unit 启用 `ProtectHome=yes` / `ProtectSystem=strict` 导致无法直接访问 `/run/user/<UID>/...` | 确保 socket 位于 `%t/t3-cage-mcp/account<N>.sock`，且 system unit 配置了 `RuntimeDirectory` + `BindReadOnlyPaths=/run/user/<UID>/t3-cage-mcp:/run/t3-cage-<N>` |
| T3 启动 Claude 报 JSON 解析错误 / 握手超时 | stdout 头部混入 Cage CLI 的 `Resources:` / `Base VM:` 两行输出，或预检吞掉了 stdin | 确认包装脚本首行为 `#!/bin/bash`，末尾使用 `> >(strip_cage_banner)`，且所有预检命令均带 `</dev/null` |
| `cage account run` 命令不存在 | Cage 版本低于 `0.2.3` | 触发 **Gate A**，请用户确认后升级至 Cage `>= 0.2.3` |
| 客机 `3773` 被 `node-MainThread` 占用 | 旧 T3 SSH 远程服务端仍在运行 | 核对 `/proc/$pid/exe` 为 `~/.t3/runtime/versions/*/t3` 后触发 **Gate C**，获准后终止并启用 `t3-cage-mcp.service` 占位 |
| 重启后 NetNS `socat` 显示 `active` 但连接报错 | 旧 `socat` 仍附着在失效 NetNS 句柄上 | 运行 `cage account run <N> -- auth status` 刷新 NetNS，并执行 `sudo -n systemctl restart t3-cage-mcp-account<N>.service` |

---

## Phase 8：最终交付报告规范（Output Contract）

全部验收通过后，向用户输出简洁清晰的总结，必须包含：
1. **已接入的 Provider 列表**（显示名、对应账号编号、模式为单层还是独立 NetNS 三层转发、包装脚本路径）；
2. **四层验收结果摘要**（含 Claude `Linux` vs Codex `Darwin` 实测结果）；
3. **网络安全核对结果**（确认 Mac Tailscale `CorpDNS=false`、`RouteAll=false`、`ExitNodeID=""`，未改本机现有 VPN/代理与账号公网出口）；
4. **日常使用一句话指引**（如何在 Mac T3 新建对话选择对应 `Cage Claude <N>` 并委派给本地 Codex）及**备份文件位置**；
5. **严格遵守脱敏要求**：报告中不得出现真实邮箱、Token、私网密钥或非必要敏感信息。
