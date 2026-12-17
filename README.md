<div align="center">

# Sing-Box-Plus

**sing-box 一键部署与管理脚本 · 20 个节点（直连 10 + WARP 10）**

[![version](https://img.shields.io/badge/version-v4.8.2-blue)](#更新日志)
[![sing-box](https://img.shields.io/badge/sing--box-v1.13.7-green)](https://github.com/SagerNet/sing-box)
![os](https://img.shields.io/badge/OS-Debian%20%7C%20Ubuntu%20%7C%20CentOS%20%7C%20Rocky%20%7C%20Alma%20%7C%20Fedora-lightgrey)

</div>

一条命令部署 10 种协议、20 个节点。端口切换、BBR 加速、分享链接、订阅链接都在一个菜单里完成。

- **10 种协议**：Reality（VLESS / gRPC / Trojan）、Hysteria2（含混淆）、TUIC v5、AnyTLS、VMess、Shadowsocks
- **WARP 出站**：每种协议各带一个走 Cloudflare WARP 的节点（官方 warp-cli），流媒体解锁更友好
- **订阅链接**：本机生成订阅地址，换端口后订阅内容自动更新
- **改配置不怕出错**：新配置先通过 `sing-box check` 才替换，换端口失败会自动回滚
- **Reality 偷域名**：每个节点从域名池随机抽取，抽取前先在服务器本机检测是否可用
- **systemd 托管**：开机自启，自动放行 ufw / firewalld / iptables

> [!IMPORTANT]
> **v4.8.2 已发布（2026-11-10）**：修复 v2rayNG 导入 Hysteria2 证书指纹链接后指纹没有填上的问题。老用户请重新下载脚本，执行一次 `1) 安装/部署`，端口和密码不变；用 v2rayNG 的，把 4 条 `pinnedPeerCertSha256` 节点重新导入。从 v4.8.1 之前的版本升级的，原来使用微软域名的 Reality 节点也需要重新导入。详见[更新日志](#更新日志)。

## 目录

- [快速开始](#快速开始)
- [节点一览](#节点一览)
- [功能菜单](#功能菜单)
- [使用说明](#使用说明)
- [客户端注意事项](#客户端注意事项)
- [云防火墙放行](#云防火墙放行)
- [进阶配置](#进阶配置)
- [文件位置](#文件位置)
- [常见问题](#常见问题)
- [卸载](#卸载)
- [更新日志](#更新日志)

## 快速开始

**环境要求**

| 项目 | 要求 |
| --- | --- |
| 系统 | Debian 11+、Ubuntu 20.04+、CentOS Stream 9+、Rocky 9+、AlmaLinux 9+、Fedora 38+ |
| 架构 | x86_64、ARM64 |
| 权限 | root |

已在 [Vultr](https://www.vultr.com/?ref=7048874) 上测试通过。

**安装 / 更新**（两条命令任选一条）

```bash
wget -O sing-box-plus.sh https://raw.githubusercontent.com/Alvin9999-max/Sing-Box-Plus/refs/heads/main/sing-box-plus.sh && chmod +x sing-box-plus.sh && bash sing-box-plus.sh
```

```bash
curl -fsSL -o sing-box-plus.sh https://raw.githubusercontent.com/Alvin9999-max/Sing-Box-Plus/refs/heads/main/sing-box-plus.sh && chmod +x sing-box-plus.sh && bash sing-box-plus.sh
```

首次运行选 `1) 安装/部署`，完成后会直接打印全部分享链接。之后输入 `bash sing-box-plus.sh` 进入管理菜单。

## 节点一览

| # | 协议 | 传输 | 端口 | 安全层 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 1 | VLESS Reality | TCP（xtls-rprx-vision） | TCP | Reality | |
| 2 | VLESS gRPC Reality | gRPC | TCP | Reality | |
| 3 | Trojan Reality | TCP | TCP | Reality | |
| 4 | VMess | WebSocket（`/vm`） | TCP | 无 TLS | |
| 5 | Hysteria2 | QUIC | UDP | 自签证书 | v2rayN / v2rayNG 用证书指纹链接 |
| 6 | Hysteria2 + Salamander | QUIC（混淆） | UDP | 自签证书 | 同上 |
| 7 | Shadowsocks 2022 | — | TCP + UDP | 2022-blake3-aes-256-gcm | 容易被封，不推荐 |
| 8 | Shadowsocks | — | TCP + UDP | aes-256-gcm | 容易被封，不推荐 |
| 9 | TUIC v5 | QUIC（BBR） | UDP | 自签证书 | v2rayNG 不支持 |
| 10 | AnyTLS | TCP | TCP | 自签证书 | 需要较新的客户端；v2rayNG 不支持 |

**WARP 节点**：上面 10 种各一个，节点名带 `-warp`，出站经 Cloudflare WARP，出口 IP 变成 Cloudflare 的，适合 Gemini、Netflix、Disney+、YouTube 等流媒体解锁。

> [!NOTE]
> **关于 AnyTLS**：sing-box v1.12 引入的协议，用标准 TLS 流量伪装，并通过 Padding 抵抗流量分析。客户端需要 sing-box 1.12+、较新版本的 Mihomo (Clash.Meta) 或 Hiddify，老版本 v2rayN / Shadowrocket 可能不支持。

## 功能菜单

```text
 🚀 Sing-Box-Plus 管理脚本 v4.8.2 🚀
 脚本更新地址: https://gitlab.com/zhifan999/Sing-Box-Plus
=============================================================
系统加速状态：已启用 / 未启用 BBR
Sing-Box 启动状态：运行中 / 未运行 / 未安装
=============================================================
  1) 安装/部署（20 节点）
  2) 查看分享链接（IPv4）
  6) 查看分享链接（IPv6）
  7) 订阅链接（本机 HTTP，开启/查看/关闭）
  3) 重启服务
  4) 一键更换所有端口
  5) 一键开启 BBR
  8) 卸载
  0) 退出
=============================================================
```

| 选项 | 功能 | 说明 |
| --- | --- | --- |
| `1` | 安装/部署 | 首次安装；已安装时重新生成配置，端口和密码不变 |
| `2` | 查看分享链接（IPv4） | 直连 10 + WARP 10，另附 4 条 Hysteria2 证书指纹链接（`pcs` + `pinSHA256`） |
| `6` | 查看分享链接（IPv6） | 没有公网 IPv6 时自动回退到 IPv4 |
| `7` | 订阅链接 | 开启、查看、更换地址、关闭 |
| `3` | 重启服务 | 只重启，不重新生成配置 |
| `4` | 一键更换所有端口 | 20 个端口全部换新，自动放行并重启；失败自动回滚 |
| `5` | 一键开启 BBR | 设置 `fq + bbr` |
| `8` | 卸载 | 输入 `y` 确认后删除 `/opt/sing-box` |

## 使用说明

### 首次部署

选 `1) 安装/部署`，脚本会依次完成：

1. 安装依赖、sing-box（固定 v1.13.7）和 warp-cli
2. 生成 UUID、Reality 密钥、密码、自签证书和 20 个不重复的端口
3. 写入 `config.json`，通过 `sing-box check` 后注册 systemd 并启动
4. 放行本机防火墙端口，打印全部分享链接

云服务器如果有安全组，还要手动放行端口，见[云防火墙放行](#云防火墙放行)。

### 查看分享链接

链接按直连 10 个、WARP 10 个分组输出。Reality 节点的 `sni` 是各自抽到的偷域名，每个节点可能不同，安装后固定不变。

链接示例（片段）：

```text
vless://<UUID>@<IP>:<PORT>?encryption=none&flow=xtls-rprx-vision&security=reality&sni=<偷域名>&fp=chrome&pbk=<REALITY_PUB>&sid=<SID>&type=tcp#vless-reality
hy2://<密码>@<IP>:<PORT>?insecure=1&allowInsecure=1&sni=<REALITY_SERVER>#hysteria2
hy2://<密码>@<IP>:<PORT>?sni=<REALITY_SERVER>&pcs=<证书SHA256>&pinSHA256=<证书SHA256>#hysteria2-pinnedPeerCertSha256
tuic://<UUID>:<UUID>@<IP>:<PORT>?congestion_control=bbr&alpn=h3&insecure=1&allow_insecure=1&allowInsecure=1&sni=<REALITY_SERVER>#tuic-v5
anytls://<密码>@<IP>:<PORT>?insecure=1&sni=<REALITY_SERVER>#anytls
ss://<base64(method:password)>@<IP>:<PORT>#ss2022
vmess://<base64(JSON)>
```

### 订阅链接

选 `7) 订阅链接` 开启后，会得到一个订阅地址：

```text
http://<IP>:<端口>/<随机口令>/sub.txt
```

- 内容是全部节点的 base64 订阅，v2rayN、Shadowrocket、NekoBox、Hiddify 都能直接添加
- 换端口、重新部署后订阅内容自动更新，地址不变
- 可以随时更换地址（旧地址立即失效）或关闭
- 订阅端口是 TCP，云服务器有安全组的要放行

> [!CAUTION]
> 订阅走 **HTTP 明文**：客户端拉订阅时，全部节点的地址和密钥会明文经过网络。建议导入完就关掉，或者定期更换订阅地址。

### 更换端口

选 `4) 一键更换所有端口`：20 个端口全部换新，会避开本机已在用的端口，然后自动重写配置、放行端口、重启服务。新配置没有通过检查时，会自动恢复原端口，服务不受影响。换完后客户端要重新导入；开了订阅的话，刷新订阅就行。

### 从旧版本升级

1. 用[安装命令](#快速开始)重新下载脚本
2. 选 `1) 安装/部署`

端口和密码保持不变。旧版本缺的节点会补上（比如 v4.6.0 之前没有 AnyTLS）；还在用微软域名的 Reality 节点会自动换成可用的域名，这几个节点需要重新导入。

## 客户端注意事项

| 客户端 | 注意事项 |
| --- | --- |
| v2rayN | Xray-core v26.2.6+ 已移除 `allowInsecure`，Hysteria2 请用 4 条证书指纹链接（`pinnedPeerCertSha256`）；TUIC 请用 v4.8.1 生成的链接（含 `allow_insecure=1`），否则导入后不会勾选跳过证书校验 |
| v2rayNG | Hysteria2 同样用 4 条证书指纹链接。v2rayNG 只认 `pinSHA256=`，请用 v4.8.2 生成的链接，旧链接导入后证书指纹是空的<br>**v2rayNG 不支持 TUIC 和 AnyTLS**，这两种节点导入不了，不是脚本的问题。安卓上要用这两种节点，可以换 sing-box 官方客户端（SFA） |
| sing-box（SFA / SFI / SFM） | AnyTLS 需要 1.12+ |
| Mihomo (Clash.Meta) / Hiddify | AnyTLS 需要较新版本 |
| Shadowrocket | 老版本不支持 AnyTLS |

v4.8.1 起新装生成的密码只有数字和小写字母。链接里不会再出现 `%3D` 这类转义，手动填写客户端时可以直接复制。

## 云防火墙放行

脚本会自动用 `ufw / firewalld / iptables` 放行本机端口。云服务商的**安全组 / 云防火墙**要手动放行，用下面的命令查出需要放行的端口：

```bash
echo "=== 必须放行到云防火墙的端口 ==="
echo "[TCP]"
jq -r '.inbounds[]|[.listen_port, (if .type|test("hysteria2|tuic") then "" else "tcp" end)]|@tsv' /opt/sing-box/config.json \
| awk -F'\t' '$2=="tcp"{print $1}' | sort -n | uniq | paste -sd',' -
echo "[UDP]"
jq -r '.inbounds[]|[.listen_port, (if .type|test("hysteria2|tuic") then "udp" else (if .type=="shadowsocks" then "both" else "" end) end)]|@tsv' /opt/sing-box/config.json \
| awk -F'\t' '$2=="udp"{print $1} $2=="both"{print $1}' | sort -n | uniq | paste -sd',' -
echo "[订阅端口 TCP，开启了订阅才有]"
sed -n 's/^SUB_PORT=//p' /opt/sing-box/sub.env 2>/dev/null
```

## 进阶配置

### 配置项

| 配置项 | 默认值 | 作用 | 修改方式 |
| --- | --- | --- | --- |
| `ENABLE_WARP` | `true` | `false` 时不用 WARP，-warp 节点也走直连 | `env.conf` |
| `REALITY_SERVER` | `www.microsoft.com` | 自签证书的域名，以及 hy2 / tuic / anytls 链接里的 `sni`（**不是** Reality 偷域名） | `env.conf` |
| `REALITY_SERVER_PORT` | `443` | Reality 握手目标的端口 | `env.conf` |
| `GRPC_SERVICE` | `grpc` | VLESS gRPC 的 serviceName | `env.conf` |
| `VMESS_WS_PATH` | `/vm` | VMess WebSocket 路径 | `env.conf` |
| `REALITY_SERVERS` | 内置 11 个域名 | Reality 偷域名池，只对还没抽过域名的节点生效 | 环境变量 |
| `REALITY_CHECK` | `true` | 抽取偷域名前检测 TLS1.3 + X25519 + h2；服务器出网受限时可设为 `false` | 环境变量 |
| `SINGBOX_TAG` | `v1.13.7` | 安装的 sing-box 版本 | 环境变量 |

**改 `/opt/sing-box/env.conf`**：改完执行 `1) 安装/部署` 重新生成配置。`3) 重启服务` 不会重新生成配置，改了不生效。改 gRPC / WS 路径后，对应节点要重新导入。

**环境变量**：写在命令前面，然后选 `1) 安装/部署`，例如：

```bash
REALITY_SERVERS="www.apple.com swift.org" bash sing-box-plus.sh
SINGBOX_TAG=v1.13.7 bash sing-box-plus.sh
```

### 使用正式证书

把 `fullchain.pem` 和 `key.pem` 放到 `/opt/sing-box/cert/`，文件名保持不变，然后重启服务。证书指纹会变，Hysteria2 证书指纹链接要重新导入。

## 文件位置

| 路径 | 说明 |
| --- | --- |
| `/usr/local/bin/sing-box` | sing-box 程序 |
| `/opt/sing-box/config.json` | 主配置（自动生成） |
| `/opt/sing-box/creds.env` | 凭据：UUID、Reality 密钥、各协议密码、Reality 偷域名 |
| `/opt/sing-box/ports.env` | 20 个端口 |
| `/opt/sing-box/env.conf` | 全局配置（见[配置项](#配置项)） |
| `/opt/sing-box/cert/` | 自签证书 `fullchain.pem`、`key.pem` |
| `/opt/sing-box/data/` | sing-box 数据目录 |
| `/opt/sing-box/sub.env`、`sub/` | 订阅端口、口令和订阅文件（开启订阅后才有） |
| `/opt/sing-box/warp.env`、`wgcf/` | WARP 参数；wgcf 为历史版本保留 |

## 常见问题

### 部署与升级

<details>
<summary>查看链接时报 <code>RS_VR: unbound variable</code></summary>

v4.7.0 之前安装、后来更新了脚本的用户会遇到，v4.8.1 已修复。重新下载脚本就能正常查看。建议再执行一次 `1) 安装/部署`，见[从旧版本升级](#从旧版本升级)。

</details>

<details>
<summary>部署或换端口时提示"新配置未通过 sing-box check"</summary>

新配置要先通过 `sing-box check` 才会替换正在用的 `config.json`，所以服务不会被坏配置弄挂，换端口时端口也会自动回滚。出问题的配置留在 `/opt/sing-box/config.json.new`。请把报错和这个文件发到 [Issues](https://gitlab.com/zhifan999/Sing-Box-Plus/-/issues)，发之前**删掉里面的密码和密钥**。

</details>

<details>
<summary>下载 sing-box 失败：<code>curl: (22) 404</code></summary>

一般是 GitHub 访问不稳定。脚本内置了架构和版本回退，可以稍后重试；也可以手动把程序上传到 `/usr/local/bin/sing-box`，并执行 `chmod 0755`。

</details>

### 连接问题

<details>
<summary>Reality 节点连不上，或查看链接提示"还在用已失效的偷域名"</summary>

微软官网调整了 TLS 特征，`www.microsoft.com` 不能再作为 Reality 偷域名，v4.8.1 已从域名池去掉。

- 执行 `1) 安装/部署`，用微软域名的节点会自动换成可用域名。端口和密码不变，只有这些节点的 `sni` 会变，重新导入即可。
- 想手动换某个节点的偷域名：删掉 `/opt/sing-box/creds.env` 里对应的那一行，再执行 `1) 安装/部署` 重新抽取。

| 变量 | 对应节点 |
| --- | --- |
| `RS_VR` / `RS_VRW` | vless-reality / vless-reality-warp |
| `RS_GR` / `RS_GRW` | vless-grpc-reality / vless-grpc-reality-warp |
| `RS_TR` / `RS_TRW` | trojan-reality / trojan-reality-warp |

</details>

<details>
<summary>更换端口后节点无法使用</summary>

先确认云防火墙已放行新端口（见[云防火墙放行](#云防火墙放行)），再看监听状态和日志：

```bash
ss -lntup | grep sing-box
journalctl -u sing-box.service --no-pager -n 100
```

日志里出现 `bind: address already in use`，说明端口和其他程序冲突了，再执行一次 `4) 一键更换所有端口` 即可。v4.8.1 起分配端口时会避开本机已在用的端口。

</details>

<details>
<summary>订阅地址打不开</summary>

- 云服务器有安全组的话，放行订阅端口（TCP），端口号在订阅地址里
- 查看订阅服务的状态和日志：

```bash
systemctl status sing-box-plus-sub.service --no-pager
journalctl -u sing-box-plus-sub.service -n 50 --no-pager
```

- 如果更换过订阅地址，旧地址会失效，要用新地址重新添加

</details>

### 客户端

<details>
<summary>v2rayN 导入 TUIC 后没有勾选"跳过证书校验"，连不上</summary>

v2rayN 解析 TUIC 链接只认 `allow_insecure=1`，v4.8.1 的链接已加上。之前导入的节点删掉重新导入，或者在 v2rayN 里手动勾选"跳过证书校验"。

</details>

<details>
<summary>v2rayNG 导入 Hysteria2 证书指纹链接后，pinnedPeerCertSha256 是空的</summary>

v2rayNG 解析 Hysteria2 链接时只认 Hysteria2 官方的 `pinSHA256=`，不读 `pcs=`（[#18](https://github.com/Alvin9999-newpac/Sing-Box-Plus/issues/18)）。v4.8.2 起链接里 `pcs=` 和 `pinSHA256=` 都带上，v2rayN、v2rayNG、PassWall 都能直接用。重新下载脚本，选 `2) 查看分享链接`，把 4 条 `pinnedPeerCertSha256` 节点删掉重新导入即可。

</details>

<details>
<summary>密码里有 <code>%3D</code>、<code>%2B</code>，手动填客户端后连不上</summary>

这是链接里的转义：`%3D` 是 `=`，`%2B` 是 `+`，`%2F` 是 `/`，手动填写时要换回原字符。v4.8.1 起新装生成的密码只有数字和小写字母，不会再有这个问题。

已安装的想换成新格式密码：删掉 `/opt/sing-box/creds.env` 里 `HY2_PWD`、`HY2_PWD2`、`HY2_OBFS_PWD`、`ANYTLS_PWD` 这四行，再执行 `1) 安装/部署`，然后重新导入 hy2 和 anytls 节点。其他节点不受影响。

</details>

<details>
<summary>AnyTLS 节点导入报错或无法识别</summary>

客户端版本太老，见[客户端注意事项](#客户端注意事项)。也可以手动添加节点：地址、端口、密码、SNI 照链接填，并开启跳过证书校验（insecure）。

</details>

### WARP（旧版本）

<details>
<summary>WARP 报错 <code>illegal base64 data at input byte 40</code></summary>

旧版 wgcf 生成的 profile 里，`PublicKey` / `PrivateKey` / `Reserved` 带了引号、回车、空格，或者缺失。v4.5.0 起默认使用 warp-cli，新部署一般不会遇到。还有旧的坏值的话，重置后重新部署：

```bash
rm -f /opt/sing-box/warp.env
rm -f /opt/sing-box/wgcf/wgcf-profile.conf
bash sing-box-plus.sh   # 选 1) 安装/部署
```

</details>

<details>
<summary>提示 <code>legacy wireguard outbound is deprecated</code></summary>

这是 sing-box 1.12.x 的提示，不影响使用。v4.5.0 起已改用 warp-cli，新部署不会再出现。

</details>

## 卸载

菜单选 `8) 卸载`，输入 `y` 确认：停止服务、关闭订阅、删除 `/opt/sing-box`，全部密钥、端口、证书都会删掉，已导入的节点随之失效。

`8) 卸载` 不会删除 sing-box 程序和 WARP。如需彻底清理：

```bash
systemctl stop sing-box.service
systemctl disable sing-box.service
rm -f /etc/systemd/system/sing-box.service
systemctl disable --now sing-box-plus-sub.service 2>/dev/null
rm -f /etc/systemd/system/sing-box-plus-sub.service
systemctl daemon-reload
rm -rf /opt/sing-box
rm -f /usr/local/bin/sing-box
```

## 更新日志

| 版本 | 日期 | 变更 |
| --- | --- | --- |
| v4.8.2 | 2026‑11 | 修复 [#18](https://github.com/Alvin9999-newpac/Sing-Box-Plus/issues/18)：Hysteria2 证书指纹链接同时带上 `pinSHA256=`，v2rayNG 导入后能自动填上证书指纹 |
| v4.8.1 | 2026‑11 | 新增 `7) 订阅链接`（[#14](https://github.com/Alvin9999-newpac/Sing-Box-Plus/issues/14)）<br>修复 [#15](https://github.com/Alvin9999-newpac/Sing-Box-Plus/issues/15) [#16](https://github.com/Alvin9999-newpac/Sing-Box-Plus/issues/16) [#17](https://github.com/Alvin9999-newpac/Sing-Box-Plus/issues/17)：老版本升级后查看链接报错、Reality 去掉微软域名、Hysteria2 混淆版 `pcs` 链接、TUIC 跳过证书校验、新密码去掉符号<br>修复端口可能重复、ufw 未启用时端口没放行、关闭 WARP 后无法启动等问题；配置先检查再替换，卸载前增加确认 |
| v4.8.0 | 2026‑07 | 修复 Hysteria2 的 2 个 `pcs` 节点链接；修复导入 v2rayN 后证书指纹不显示的问题 |
| v4.7.0 | 2026‑06 | Reality 节点改为从多个域名中随机选择 |
| v4.6.0 | 2026‑05 | 新增 AnyTLS 节点（直连 + WARP），节点总数 18 → 20 |
| v4.5.0 | 2026‑05 | sing-box 版本固定为 v1.13.7 |

---

有问题欢迎到 [Issues](https://github.com/Alvin9999-max/Sing-Box-Plus/issues) 反馈，或发邮件到 rebeccalane27@gmail.com。
