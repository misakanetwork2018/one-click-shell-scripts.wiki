# Xray 一键安装脚本

`xray-install.sh` 面向 systemd 发行版：一条命令完成 Xray 安装、配置生成、服务启动、默认账号与分享链接输出，也支持升级和卸载。

## 系统要求

- Linux + systemd（Debian/Ubuntu、CentOS/RHEL/Rocky/Alma、Fedora，以及带 pacman 的 Arch）
- root 权限
- bash 4 及以上
- 支持架构：`x86_64`、`aarch64`、`armv7l`、`armv6l`、`armv5tel`、`i386`、`loongarch64`

依赖 `curl`（或 `wget`）、`unzip`、`ca-certificates`，缺失时脚本会按系统自动安装。

## 快速开始

交互安装（推荐首次使用，逐项询问，回车接受默认值）：

```bash
curl -fsSL https://raw.githubusercontent.com/misakanetwork2018/one-click-shell-scripts/main/xray-install.sh -o xray-install.sh
sudo bash xray-install.sh
```

静默安装（全默认）：

```bash
curl -fsSL https://raw.githubusercontent.com/misakanetwork2018/one-click-shell-scripts/main/xray-install.sh | sudo bash -s -- --silent
```

默认行为：

| 项目 | 默认值 |
|---|---|
| VLESS | 开启，443，Reality，flow `xtls-rprx-vision` |
| VMess | 关闭 |
| Shadowsocks | 关闭 |
| API | 开启，仅监听 `127.0.0.1:10085` |
| 默认账号 | 开启，生成 UUID/密码并输出分享链接 |

## 安装后

| 产物 | 路径 |
|---|---|
| 二进制 | `/usr/local/bin/xray` |
| 配置 | `/usr/local/etc/xray/config.json` |
| 账号与链接 | `/usr/local/etc/xray/account.txt`（权限 600） |
| 日志 | `/var/log/xray/` |
| 服务 | `/etc/systemd/system/xray.service` |

## 文档

- [安装与验证](Getting-Started)
- [全部参数](Parameters)
- [协议配置（VLESS / VMess / Shadowsocks）](Protocols)
- [升级与卸载](Upgrade-and-Uninstall)
- [故障排查](Troubleshooting)