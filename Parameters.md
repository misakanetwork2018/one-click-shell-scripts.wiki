# 全部参数

## 通用

| 参数 | 说明 | 默认 |
|---|---|---|
| `-h, --help` | 显示帮助 | — |
| `-q, --silent` | 静默模式，不提问 | 交互 |
| `-v, --version <版本>` | Xray 版本，支持 `26.11.9`、`v26.11.9`、`latest` | `latest` |
| `--force` | 已安装时直接覆盖，不询问 | 不覆盖 |
| `--mirror <前缀>` | 下载镜像前缀，如 `https://gh-proxy.com` | 直连 + 内置镜像回退 |
| `--no-verify` | 跳过 SHA256 校验（不推荐） | 校验 |
| `--no-deps` | 不自动安装依赖，缺失时报错 | 自动安装 |
| `--public-addr <地址>` | 分享链接中使用的服务器地址 | 自动检测 |
| `--run-user <用户>` | 服务运行用户 | `nobody` |

## API

| 参数 | 说明 | 默认 |
|---|---|---|
| `--api` / `--no-api` | 是否启用 API | 启用 |
| `--api-listen <地址>` | 监听地址 | `127.0.0.1` |
| `--api-port <端口>` | 监听端口 | `10085` |
| `--api-allow-remote` | 允许监听非本地地址 | 拒绝 |

API 监听非本地地址时必须显式加 `--api-allow-remote`，否则脚本拒绝启动。启用 API 时会同时生成 `stats`、`policy` 与把 `inboundTag: api` 路由到 `api` outbound 的规则。

## VLESS

| 参数 | 说明 | 默认 |
|---|---|---|
| `--vless` / `--no-vless` | 是否启用 | 启用 |
| `--vless-port <端口>` | 监听端口 | `443` |
| `--vless-uuid <uuid>` | 客户端 UUID | 自动生成 |
| `--vless-security <模式>` | `none` / `tls` / `reality` | `reality` |
| `--vless-flow <流控>` | `xtls-rprx-vision` / `none` | `xtls-rprx-vision` |
| `--vless-transport <传输>` | `tcp` / `ws` / `grpc` | `tcp` |
| `--vless-path <路径>` | ws 路径 | `/vless` |
| `--vless-service-name <名称>` | grpc 服务名 | `vless` |
| `--vless-cert <路径>` | TLS 证书文件 | — |
| `--vless-key <路径>` | TLS 私钥文件 | — |
| `--vless-reality-dest <目标>` | Reality 回落目标 | `www.cloudflare.com:443` |
| `--vless-reality-sni <列表>` | Reality SNI，逗号分隔 | 取 dest 主机名 |
| `--vless-reality-short-id <id>` | Reality shortId | 自动生成 |
| `--vless-reality-private-key <私钥>` | 复用已有 Reality 私钥 | 自动生成 |

## VMess

| 参数 | 说明 | 默认 |
|---|---|---|
| `--vmess` / `--no-vmess` | 是否启用 | 关闭 |
| `--vmess-port <端口>` | 监听端口 | `10001` |
| `--vmess-uuid <uuid>` | 客户端 UUID | 自动生成 |
| `--vmess-cipher <加密>` | `auto` / `aes-128-gcm` / `chacha20-poly1305` / `none` / `zero` | `auto` |
| `--vmess-transport <传输>` | `tcp` / `ws` / `grpc` | `tcp` |
| `--vmess-path <路径>` | ws 路径 | `/vmess` |
| `--vmess-service-name <名称>` | grpc 服务名 | `vmess` |
| `--vmess-security <模式>` | `none` / `tls` | `none` |
| `--vmess-cert <路径>` | TLS 证书文件 | — |
| `--vmess-key <路径>` | TLS 私钥文件 | — |

VMess 默认走裸 TCP（无 TLS）。需要 TLS 时指定 `--vmess-security tls` 并提供证书，或改用 `tcp` + 前置反代。

## Shadowsocks

| 参数 | 说明 | 默认 |
|---|---|---|
| `--ss` / `--no-ss` | 是否启用 | 关闭 |
| `--ss-port <端口>` | 监听端口 | `10002` |
| `--ss-method <方法>` | 加密方法 | `aes-256-gcm` |
| `--ss-password <密码>` | 密码 | 自动生成 |
| `--ss-network <网络>` | `tcp` / `udp` / `tcp,udp` | `tcp,udp` |

支持的方法：`aes-128-gcm`、`aes-256-gcm`、`chacha20-poly1305`、`2022-blake3-aes-128-gcm`、`2022-blake3-aes-256-gcm`、`2022-blake3-chacha20-poly1305`。

2022 系列方法的密码是固定长度密钥：aes-128 为 16 字节，其余为 32 字节，自动生成时会按长度生成；手动指定长度不符会报错。

## 账号

| 参数 | 说明 | 默认 |
|---|---|---|
| `--account` / `--no-account` | 是否生成默认凭据并输出分享链接 | 启用 |

`--no-account` 时 inbound 的 `clients` 为空数组，配置里不写任何客户端凭据，适合自己后续添加。

## 升级与卸载

| 参数 | 说明 |
|---|---|
| `--upgrade, -u` | 升级已安装的 Xray，可用 `-v` 指定目标版本 |
| `--uninstall` | 卸载服务与二进制，保留配置与日志 |
| `--purge` | 与 `--uninstall` 连用，同时删除配置与日志目录 |