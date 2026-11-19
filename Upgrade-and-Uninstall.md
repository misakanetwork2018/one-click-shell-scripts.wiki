# 升级与卸载

## 升级

```bash
sudo bash xray-install.sh --upgrade -q
```

行为：

1. 检查是否已安装；未安装直接退出（提示「未检测到已安装的 Xray」）。
2. 读取当前版本，解析目标版本（默认最新，可用 `-v` 指定）。
3. 版本相同则输出「当前已是最新版本」，不做任何改动。
4. 备份旧二进制为 `/usr/local/bin/xray.bak.<时间戳>`。
5. 下载并替换二进制；用现有配置跑 `xray run -test`。
6. 重启服务并确认 `SubState=running`。

任一步失败都会回滚：恢复备份二进制、重启旧版本服务，然后退出。**升级不会改动 `config.json` 和 `account.txt`**。

升级到指定版本：

```bash
sudo bash xray-install.sh --upgrade -q -v 26.11.9
```

## 卸载

```bash
sudo bash xray-install.sh --uninstall -q
```

删除：systemd 服务（stop + disable + 删 unit + `daemon-reload`）、`/usr/local/bin/xray`、遗留的 `xray.bak.*` 备份。

保留：`/usr/local/etc/xray/`（配置与账号）、`/var/log/xray/`。

连配置和日志一起删除：

```bash
sudo bash xray-install.sh --uninstall --purge -q
```

交互模式下 `--uninstall` 会先确认，`--purge` 会再单独确认一次；静默模式直接执行。

## 重新安装

不需要先卸载，`--force` 覆盖安装即可：

```bash
sudo bash xray-install.sh -q --force
```

覆盖安装会用新生成的配置替换旧配置，旧配置自动备份为 `config.json.bak.<时间戳>`。想保留旧凭据时用 `--vless-uuid` 等参数显式指定。