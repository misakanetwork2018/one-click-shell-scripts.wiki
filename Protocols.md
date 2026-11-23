# 协议配置

脚本支持三种入站协议，可任意组合。同一台机器上各协议使用不同端口。

## VLESS

VLESS 默认开启，端口 443，安全层默认 Reality。三个安全模式：

### Reality（默认）

`--vless-security reality`。脚本自动生成 x25519 密钥对与 shortId，写入配置并输出客户端链接。

- 回落目标：`--vless-reality-dest`，默认 `www.apple.com:443`。选一个支持 TLS 1.3 的境外站点，不要用会被墙的域名（Xray 会警告 microsoft 系目标增加 IP 被封锁概率）。TLS 1.2 站点（如 cisco.com）会导致客户端报 `REALITY: received real certificate`，务必避开。
- SNI：默认取回落目标的主机名；可 `--vless-reality-sni a.com,b.com` 指定多个，用逗号分隔。
- 私钥：自动生成；已有私钥时用 `--vless-reality-private-key` 复用，脚本会用 `xray x25519 -i` 推导对应公钥。
- 仅支持 tcp / grpc 传输，Reality 不支持 ws（脚本会直接拒绝这种组合）。

客户端需要支持 REALITY 的软件（Xray-core 1.8+、Sing-box、v2rayN/v2rayNG 新版、NekoBox 等）。链接里的 `pbk` 是服务端公钥、`sid` 是 shortId，两者都要保留。

### TLS

`--vless-security tls`，必须同时提供 `--vless-cert` 与 `--vless-key`：

```bash
sudo bash xray-install.sh -q --vless-security tls \
  --vless-cert /etc/ssl/fullchain.pem --vless-key /etc/ssl/privkey.pem
```

脚本会把证书复制到 `/usr/local/etc/xray/tls/`（证书 0644 root:root，私钥 0640 root:nogroup），配置指向副本，避免运行用户读不到原路径。证书路径不可读时脚本直接报错退出。

### 无 TLS

`--vless-security none`，适合前置了反向代理或内网场景。

### 传输

| 传输 | 参数 | 说明 |
|---|---|---|
| tcp | `--vless-transport tcp` | 默认，配合 flow `xtls-rprx-vision` |
| ws | `--vless-transport ws --vless-path /vless` | 需要前置反代做 TLS |
| grpc | `--vless-transport grpc --vless-service-name vless` | 需要前置反代做 TLS |

flow 只在 tcp 下有意义；`--vless-flow none` 关闭。

## VMess

默认关闭，`--vmess` 开启，端口 10001。

- 加密：`--vmess-cipher`，默认 `auto`（客户端协商）。
- 传输：tcp / ws / grpc，参数与 VLESS 相同（`--vmess-path`、`--vmess-service-name`）。
- 安全层：默认 `none`（裸 TCP），也可 `--vmess-security tls` + 证书。

VMess 明文协议已被识别特征明显，建议只在前置 TLS 反代后使用 ws/grpc 传输。

## Shadowsocks

默认关闭，`--ss` 开启，端口 10002，网络默认 `tcp,udp`。

支持方法：

| 方法 | 密码长度 |
|---|---|
| `aes-128-gcm` | 16 字节 |
| `aes-256-gcm` | 32 字节 |
| `chacha20-poly1305` | 32 字节 |
| `2022-blake3-aes-128-gcm` | 16 字节 |
| `2022-blake3-aes-256-gcm` | 32 字节 |
| `2022-blake3-chacha20-poly1305` | 32 字节 |

不指定密码时脚本按方法生成对应长度的随机密钥；手动指定长度不符会报错。2022 系列方法要求客户端同样支持（Sing-box、mihomo、新版客户端）。

## 分享链接

开启默认账号时，脚本在 `/usr/local/etc/xray/account.txt` 写入三类链接：

- `vless://<uuid>@<地址>:<端口>?encryption=none&security=...&type=...&...#vless`
- `vmess://<base64(JSON)>`
- `ss://<base64(method:password)>@<地址>:<端口>#ss`

`<地址>` 默认自动检测公网地址，可用 `--public-addr` 覆盖（NAT 后机器必须指定）。