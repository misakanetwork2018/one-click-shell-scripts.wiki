# 安装与验证

## 两种运行方式

**交互**：逐项询问版本、API、VLESS、VMess、Shadowsocks、账号；已经通过参数指定的项会自动跳过。

```bash
sudo bash xray-install.sh
```

**静默**：全程不提问，未指定的项使用默认值。

```bash
sudo bash xray-install.sh --silent
```

注意：交互模式要求标准输入是终端。用 `curl ... | bash` 方式执行时必须带 `--silent`，否则脚本会拒绝运行（避免把脚本内容当成用户输入读走）。

## 安装流程

1. 检查 root、Linux、systemd、架构（非 systemd 系统直接退出）。
2. 检测并安装缺失依赖（`curl`/`wget`、`unzip`、`ca-certificates`）。
3. 解析目标版本：不指定时查询 GitHub 最新 release。
4. 下载 `Xray-linux-<arch>.zip`，用 release 的 `.dgst` 校验 SHA256。
5. 解压并安装到 `/usr/local/bin/xray`。
6. 生成配置：按开关拼装 inbound、API、路由规则。
7. 用 `xray run -test` 校验配置，失败则退出且不覆盖现有配置。
8. 写入 systemd unit，启动服务并确认 `SubState=running`。
9. 生成默认凭据（UUID、Reality 密钥对、shortId、SS 密码），写入配置并输出分享链接。

已存在安装时：静默模式没有 `--force` 会直接退出；交互模式会询问是否覆盖，覆盖前备份旧配置为 `config.json.bak.<时间戳>`。

## 验证

```bash
systemctl status xray
ss -lntp | grep -E ':(443|10085)\b'
cat /usr/local/etc/xray/account.txt
```

API 可用性（默认仅本机）：

```bash
xray api statsquery --server=127.0.0.1:10085
```

查询并重置流量统计：

```bash
xray api statsquery --server=127.0.0.1:10085 -reset
```

## 常见参数组合

```bash
# 指定版本 + 静默
sudo bash xray-install.sh --silent -v 26.11.9

# VLESS TLS（自带证书）+ VMess + Shadowsocks，不开 API
sudo bash xray-install.sh -q \
  --vless-security tls --vless-cert /etc/ssl/fullchain.pem --vless-key /etc/ssl/privkey.pem \
  --vmess --ss --no-api

# 只开 Shadowsocks
sudo bash xray-install.sh -q --no-vless --no-api --ss --ss-port 8388
```

完整参数见 [全部参数](Parameters)。