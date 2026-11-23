# 故障排查

## 下载失败或卡住

脚本下载 release 资产时优先直连 GitHub，失败后自动依次尝试 `gh-proxy.com`、`ghproxy.net`、`ghfast.top`。仍失败时手动指定镜像：

```bash
sudo bash xray-install.sh -q --mirror https://gh-proxy.com
```

`--mirror` 指定后只走该源，不再回退。镜像只影响下载，SHA256 校验照常执行。

## raw.githubusercontent.com 打不开

一键命令的脚本本身也是从 GitHub 取的。可以先把脚本下载到本地再上传，或用任意可用的 GitHub 代理前缀替换：

```bash
curl -fsSL https://gh-proxy.com/https://raw.githubusercontent.com/misakanetwork2018/one-click-shell-scripts/main/xray-install.sh -o xray-install.sh
```

## 提示「已有 Xray 安装」

静默模式下检测到二进制或 systemd 服务存在会直接退出。确认要覆盖时加 `--force`；想保留旧配置时加 `--upgrade` 只换二进制。

## 端口被占用

脚本启动前会检查端口冲突并报出具体端口。换端口：

```bash
sudo bash xray-install.sh -q --vless-port 8443 --api-port 10086
```

也可先用 `ss -lntp | grep <端口>` 确认占用进程。

## 服务起不来

```bash
systemctl status xray
journalctl -u xray -n 50 --no-pager
```

常见原因：

- 证书路径不可读：运行用户是 `nobody`，证书必须脚本能复制到 `/usr/local/etc/xray/tls/` 下；直接用 `/root` 下的文件会失败。
- 端口被占用：见上。
- 配置错误：直接跑 `xray run -test -config /usr/local/etc/xray/config.json` 看具体报错行。

脚本启动后会检查 `ActiveState=active` 且 `SubState=running`，只 `active` 不算成功（`Restart=on-failure` 下会瞬时 active）。

## Reality 客户端连不上

- 客户端必须支持 REALITY，且 `pbk`（公钥）与 `sid`（shortId）与 `account.txt` 一致。
- `sni` 必须与服务端 `serverNames` 列表中的某一项完全一致。
- 回落目标必须支持 TLS 1.3 且从服务器可达；`curl -v https://www.apple.com` 能在服务器上跑通再换别的目标。若用了只支持 TLS 1.2 的站点（如 cisco.com），客户端会报 `REALITY: received real certificate (potential MITM or redirection)`，改用 apple.com 等 TLS 1.3 站点即可。
- 传输只支持 tcp/grpc，客户端选 ws 一定连不上。

## VMess / Shadowsocks 连不上

- VMess 默认裸 TCP 且无 TLS，客户端 `security` 要选 `none`、`type` 选 `tcp`，端口对 10001。
- Shadowsocks 2022 系列必须用 2022 版客户端；普通客户端只支持 aes/chacha20 系列。
- `ss-network` 默认 `tcp,udp`，客户端只开 tcp 时 UDP 转发不可用是正常现象。

## API 访问不到

默认只监听 `127.0.0.1:10085`。远程访问需要两步：

```bash
sudo bash xray-install.sh -q --api --api-listen 0.0.0.0 --api-allow-remote --force
```

外层还需防火墙放行该端口并限制来源 IP——API 无认证，暴露公网等于把流量统计和重置能力交出去。

本机查询：

```bash
xray api statsquery --server=127.0.0.1:10085
```

## 依赖安装失败

脚本按 `apt-get` → `dnf` → `yum` → `zypper` → `pacman` 顺序找包管理器。失败时手工装 `curl`（或 `wget`）、`unzip`、`ca-certificates`，然后加 `--no-deps` 跳过自动安装：

```bash
sudo bash xray-install.sh -q --no-deps
```