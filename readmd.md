# macOS 轻量 WebDAV 备份服务

这是一个基于 `WsgiDAV` 和 macOS 用户级 `launchd` 的轻量 WebDAV 备份服务部署说明。目标是快速在本机部署一个适合配置备份的小型 WebDAV 服务，支持局域网 `192.168.1.*` 和 Tailscale/内网隧道常见的 `100.64.0.*` 地址访问。

公开仓库不要提交真实密码、日志、备份文件或本机运行配置。下面的密码使用占位值，实际部署时请自行替换。

## 部署结果

- WebDAV 服务：`WsgiDAV`
- 后台常驻：macOS 用户级 `launchd` LaunchAgent
- 监听地址：`0.0.0.0`
- 默认端口：`58881`
- 存储方式：按用户名分目录保存备份
- 兼容方式：`/` 和 `/<username>/` 可以同时映射到同一个用户备份目录

目录结构示例：

```text
~/WebDAV/
  backups/
    users/
      myclashverge/
  config/
  launchd/
  logs/
  scripts/
```

## 快速部署

```bash
export BASE_DIR="$HOME/WebDAV"
export WEBDAV_USER="myclashverge"
export WEBDAV_PASSWORD="CHANGE_ME_STRONG_PASSWORD"
export WEBDAV_PORT="58881"
export SERVICE_LABEL="com.parsifal.local-webdav"

mkdir -p "$BASE_DIR"/{backups/users/$WEBDAV_USER,config,launchd,logs,scripts}

python3 -m pip install --break-system-packages 'WsgiDAV>=4,<5' cheroot
```

## 写入 WebDAV 配置

创建 `config/wsgidav.yaml`：

```bash
cat > "$BASE_DIR/config/wsgidav.yaml" <<EOF
host: "0.0.0.0"
port: ${WEBDAV_PORT}
server: "cheroot"

middleware_stack:
  - "wsgidav.error_printer.ErrorPrinter"
  - "wsgidav.http_authenticator.HTTPAuthenticator"
  - "wsgidav.request_resolver.RequestResolver"

provider_mapping:
  "/": "${BASE_DIR}/backups/users/${WEBDAV_USER}"
  "/${WEBDAV_USER}": "${BASE_DIR}/backups/users/${WEBDAV_USER}"

http_authenticator:
  domain_controller: null
  accept_basic: true
  accept_digest: true
  default_to_digest: true

simple_dc:
  user_mapping:
    "/":
      ${WEBDAV_USER}:
        password: "${WEBDAV_PASSWORD}"
        roles: ["admin"]
    "/${WEBDAV_USER}":
      ${WEBDAV_USER}:
        password: "${WEBDAV_PASSWORD}"
        roles: ["admin"]

dir_browser:
  enable: false

property_manager: true
lock_storage: true
verbose: 3

logging:
  enable: true
  enable_loggers: []
EOF

chmod 600 "$BASE_DIR/config/wsgidav.yaml"
```

这里保留根路径 `/` 的原因是兼容已经配置好的客户端。例如 Clash Verge 这类客户端可能继续向 `/clash-verge-rev-backup/...` 写入备份；根路径映射到用户目录后，旧 URL 不需要修改，文件仍会落到该用户自己的备份目录。

## 创建 LaunchAgent

```bash
cat > "$BASE_DIR/launchd/${SERVICE_LABEL}.plist" <<EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>${SERVICE_LABEL}</string>

  <key>ProgramArguments</key>
  <array>
    <string>/opt/homebrew/bin/wsgidav</string>
    <string>--config</string>
    <string>${BASE_DIR}/config/wsgidav.yaml</string>
  </array>

  <key>WorkingDirectory</key>
  <string>${BASE_DIR}</string>

  <key>RunAtLoad</key>
  <true/>

  <key>KeepAlive</key>
  <true/>

  <key>StandardOutPath</key>
  <string>${BASE_DIR}/logs/webdav.stdout.log</string>

  <key>StandardErrorPath</key>
  <string>${BASE_DIR}/logs/webdav.stderr.log</string>

  <key>EnvironmentVariables</key>
  <dict>
    <key>PATH</key>
    <string>/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
  </dict>
</dict>
</plist>
EOF

plutil -lint "$BASE_DIR/launchd/${SERVICE_LABEL}.plist"
```

安装并启动：

```bash
mkdir -p "$HOME/Library/LaunchAgents"
cp "$BASE_DIR/launchd/${SERVICE_LABEL}.plist" "$HOME/Library/LaunchAgents/"
chmod 644 "$HOME/Library/LaunchAgents/${SERVICE_LABEL}.plist"

launchctl bootout "gui/$(id -u)" "$HOME/Library/LaunchAgents/${SERVICE_LABEL}.plist" 2>/dev/null || true
launchctl bootstrap "gui/$(id -u)" "$HOME/Library/LaunchAgents/${SERVICE_LABEL}.plist"
launchctl enable "gui/$(id -u)/${SERVICE_LABEL}"
launchctl kickstart -k "gui/$(id -u)/${SERVICE_LABEL}"
```

## 访问地址

查看本机地址：

```bash
ipconfig getifaddr en0 2>/dev/null || ipconfig getifaddr en1 2>/dev/null
ifconfig | grep '100.64.'
```

常用访问地址：

```text
http://192.168.1.x:58881/
http://100.64.0.x:58881/
http://192.168.1.x:58881/myclashverge/
http://100.64.0.x:58881/myclashverge/
```

客户端使用 `WEBDAV_USER` 和 `WEBDAV_PASSWORD` 中配置的账号密码登录。

## 验证命令

```bash
export BASE_URL="http://127.0.0.1:58881"
export AUTH="${WEBDAV_USER}:${WEBDAV_PASSWORD}"

curl --anyauth -u "$AUTH" -X PROPFIND -H 'Depth: 0' "$BASE_URL/"
curl --anyauth -u "$AUTH" -X PROPFIND -H 'Depth: 0' "$BASE_URL/${WEBDAV_USER}/"

printf 'webdav smoke\n' > /tmp/webdav-smoke.txt
curl --anyauth -u "$AUTH" -T /tmp/webdav-smoke.txt "$BASE_URL/test.txt"
curl --anyauth -u "$AUTH" -o /tmp/webdav-smoke.downloaded "$BASE_URL/test.txt"
cmp /tmp/webdav-smoke.txt /tmp/webdav-smoke.downloaded
curl --anyauth -u "$AUTH" -X DELETE "$BASE_URL/test.txt"
```

预期状态码：

- 未认证访问：`401`
- 认证后 `PROPFIND`：`207`
- 上传成功：`201`
- 下载成功：`200`
- 删除成功：`204`

## 服务管理

```bash
launchctl print "gui/$(id -u)/${SERVICE_LABEL}"
launchctl kickstart -k "gui/$(id -u)/${SERVICE_LABEL}"
launchctl bootout "gui/$(id -u)" "$HOME/Library/LaunchAgents/${SERVICE_LABEL}.plist"
tail -f "$BASE_DIR/logs/webdav.stdout.log"
```

## 注意事项

- 该方案默认是 HTTP，不是 HTTPS，只适合可信局域网、VPN 或 Tailscale 类私有网络。
- macOS 防火墙需要允许 Homebrew Python 接收入站连接。
- 如果旧客户端已经使用根路径 `/`，不要只保留 `/<username>/`，否则旧客户端可能显示连接失败。
- 新增用户时，为每个用户创建 `backups/users/<username>`，并在 `provider_mapping` 与 `simple_dc.user_mapping` 中新增对应条目。
