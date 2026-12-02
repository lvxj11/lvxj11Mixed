# Mihomo 目录说明

## 目录概述

在已安装好的 Alpine Linux 3.x（同一大版本）上部署 mihomo 旁路网关：一键脚本安装 mihomo、配置 nftables / TUN / 系统网络参数，并带上最简可启动配置模板与配套资源文件。

## 安装前须知

- 需 **root** 权限；要求 Alpine 3.x、支持 TUN 的内核、可联网
- **两个版本都可显式钉死以便复现**：
  - `ALPINE_VERSION`：从 `/etc/alpine-release` 读取并严格校验 3.x，跨大版本直接报错退出；取不到一律报错退出，不回退滚动版本
  - `MIHOMO_VERSION`：默认从 GitHub `releases/latest` 解析具体 tag；查询失败重试 2 次后报错退出，不回退滚动 tag。显式指定时按该 tag 查发布资源
- 脚本会检查「运行中的内核」与「已安装内核」是否一致：安装前查一次，`apk upgrade` 后再复查一次；不一致会提示「需要重启」并退出，请先 `reboot` 再重跑
- 把 `/etc/apk/repositories` 里的 `dl-cdn.alpinelinux.org` 换成南大镜像 `mirror.nju.edu.cn`（只换域名、保留版本路径与 main/community/testing 条目，原文件备份为 `.bak.<时间戳>`，可重复执行）；换源后 `apk update` + `apk upgrade`，若源指向 `latest-stable` / `edge` 会报错退出
- 自动取默认路由所在网卡（排除 `tun` / `veth` / `docker` 等虚拟接口），并把模板里的 `eth0` 替换成实际网卡名
- `assets/` 里的文件都是必需的：缺失一律报错退出。请连同 `assets/` 一起取用，不要只拷脚本
- **mihomo 二进制下载走并发竞速**：直连 + `gh-proxy.com` 代理两路同时下载、谁先下完用谁，两路都失败才报错退出。`MIHOMO_PROXY` 控制代理地址，设为空字符串则只走直连（`MIHOMO_PROXY= ./install-mihomo-alpine.sh`）
- 安装后以「最简可启动」配置启动；正式配置（订阅 / 节点 / 规则）与 `secret` 需自行补进 `/etc/mihomo/config.yaml`，详见第 2 节

## 随附工具

`PACKAGES_BASE` 随脚本一次装好，`apk add` 任一包名不存在会报错退出：

| 包 | 用途 |
|---|---|
| `yq-go` | YAML 检查 / 编辑；Alpine 3.20+ 的 `yq` 包名，在 community |
| `bind-tools` | `dig` / `nslookup`，排查 fake-ip / DoH 的 DNS 问题 |
| `conntrack-tools` | `conntrack -L`，查看 NAT 表与回程连接 |
| `iputils` | 完整版 `ping` / `traceroute6` |
| `socat` | 端口监听 / 转发 / 连通性测试 |
| `iperf3` | 吞吐 / 带宽测速 |
| `mtr` | 逐跳丢包与延迟探测，在 community |
| `lsof` | 查看端口占用（9090、7892、53） |
| `tree` | 树形展示目录 |
| `tmux` | 终端复用 / 会话保持 |
| `nano` / `vim` | 编辑器 |
| `rsync` | 增量同步 / 配置备份 |

按需删减改 `PACKAGES_BASE` 即可；脚本会为 `yq-go`、`mtr` 自动补 community 源。

## 文件说明

`assets/` 下靠文件名后缀区分处理方式：

- **`.template` = 需要脚本渲染**：`nftables.conf.template`、`sysctl.conf.template`，由 `sed` 把占位的 `eth0` 换成实际网卡名，复制到不带后缀的目标路径（`→ /etc/nftables.nft`、`→ /etc/sysctl.d/99-network-gateway.conf`）。
- **无后缀 = 原样拷贝**：`config.yaml`、`logrotate.conf`、`mihomo-service`、`network-optimization`、`update-ipv6-set.sh` 直接 `cp`（目标名与源名一致，或已显式写全）。

所有 `cp` 都显式写出目标文件名，不用「复制到目录」的写法；服务启动前脚本会自检这些目标文件确实存在。

### 1. install-mihomo-alpine.sh

Alpine 系统 mihomo 旁路网关一键安装脚本。

**主要功能**：
- 更换南大源、升级系统、复查内核；一次装好全部随附工具，不装 radvd
- 校验 Alpine / 内核版本，检测主网卡并替换模板中的网卡名
- 解析或接受显式指定的 mihomo 版本；检测架构与指令集（amd64 下按 avx2 / avx 选 v3 / v2 / v1），下载、解压、版本自检通过后才落位到 `/usr/local/bin/mihomo`
- 配置 nftables（IPv4 / IPv6 双栈伪装）、系统网络参数、mihomo 配置目录与 OpenRC 服务
- 配置日志轮转、网卡优化与 IPv6 网段更新脚本，并安装全局 `ll` 命令（见第 10 节）
- 关键资源缺失 / 版本解析失败 / 下载失败 / 部署产物缺失 / 服务启动失败，一律报错退出

**使用方法**：
```bash
chmod +x install-mihomo-alpine.sh
./install-mihomo-alpine.sh
```

**钉死版本（可复现）**：
```bash
# 只钉 Alpine 版本（仅 3.x 合法）
ALPINE_VERSION=3.23 ./install-mihomo-alpine.sh

# 只钉 mihomo 版本（按该 tag 查发布资源，不再看 latest）
MIHOMO_VERSION=v1.19.22 ./install-mihomo-alpine.sh

# 两个都钉死
ALPINE_VERSION=3.23 MIHOMO_VERSION=v1.19.22 ./install-mihomo-alpine.sh
```
安装完成的日志会打印实际使用的 Alpine 与 mihomo 版本。

### 2. assets/config.yaml

mihomo **最简可启动**配置模板（已用 `mihomo -t` 校验通过）。只保留启动 + 面板可访问 + TUN/DNS 接管的最小内容：

- 面板（Zashboard）：`external-controller`、`secret`、`external-ui-*`
- DNS（旁路网关核心，fake-ip）：`dns.listen: '[::]:53'`，与 `tun.dns-hijack` 端口一致
- 最简代理（占位「直连」，后期替换为真实订阅 / 节点）
- TUN：自动路由、自动重定向、`dns-hijack` 接管 53、回包排除内网段
- 不含 `proxy-providers` / `rule-providers` / 丰富代理组，这些由用户后期自行配置

**关键默认值**：

| 项 | 值 |
|----|----|
| `external-controller` | `[::]:9090` |
| `secret` | `""`（留空，首次打开面板免认证；**正式部署务必设置**） |
| `mixed-port` | `7892` |
| `dns.listen` | `[::]:53`（与 `tun.dns-hijack: any:53` 匹配，**不要改成 1053**） |

**注意**：
- 正式配置自行编辑 `/etc/mihomo/config.yaml` 后 `rc-service mihomo restart`；脚本**不会覆盖已存在的** `config.yaml`
- `secret` 留空后，`[::]:9090` + `allow-lan: true` 等于同网段任何人都能读写配置、切换节点，正式部署务必设置
- `proxies` 里不能用 mihomo 保留名 `DIRECT`（会报重复名），故模板里直连代理命名为「直连」

### 3. assets/sysctl.conf.template

系统网络参数优化模板：IP 转发（v4/v6）、关闭 `rp_filter`（旁路网关非对称路由必需）、IPv6 RA 接收、禁止重定向、BBR + fq、TCP Fast Open、连接跟踪、队列 / 缓冲区调优、安全加固。

脚本会先备份已有的 `/etc/sysctl.d/99-network-gateway.conf` 再部署并执行 `sysctl -p`；会 best-effort 加载 `tcp_bbr` / `sch_fq`，失败则报错退出。

### 4. assets/network-optimization

网卡硬件层优化脚本（if-up.d / hotplug）：`txqueuelen=5000`、开启 rx / tx / sg / tso / gso / **gro**、多队列 `ethtool -L combined $(nproc)`。

不启用 `lro`：LRO 会不可逆地合并、改写报文头，对开启转发的路由器有害；GRO 可无损重分段，对转发安全。等待网卡就绪最多 2 秒，接口已存在就立即继续。

### 5. assets/nftables.conf.template

nftables 防火墙与 NAT 规则。

**规则说明**：
- `input` 默认 `drop`；`forward` / `output` 默认 `accept`
- 允许回环、已建立 / 相关连接；丢弃无效连接
- 放行 IPv4 ICMP；按类型精确放行常用 ICMPv6（含 ND）与 DHCPv6（udp/546）。单播旁路由不跑组播，故不放行 MLD 与 `nd-router-solicit`
- 允许私网网段：IPv4 `10/8`、`172.16/12`、`192.168/16`；IPv6 `::1`、`fe80::/10`、`fc00::/7`
- `nat` 表对出口网卡 `masquerade`，**IPv4 和 IPv6 同时生效**（`table inet`，需 Linux >= 5.2）。旁路由必须双栈都伪装，否则经本机转发的 IPv6 流量源地址仍是客户端地址，回包会被主路由直接送回客户端、形成非对称路由（能 ping 通但网页打不开）。因此不要加 `meta nfproto ipv4` 限定，也不要把 `table inet` 改成 `table ip`
- **DNS 劫持由 mihomo 完成，网关侧不做端口改写**：LAN 客户端把 DNS 发给主路由，主路由用 `dst-nat`（TCP + UDP）把目的地址整个改写成网关的 53；mihomo 的 `auto-redirect` 在 netfilter 层把 `dport 53` dnat 进 tun0，`tun.dns-hijack: any:53` 再交给 mihomo 的 DNS 解析器（`dns.listen: '[::]:53'`）。三层配合完成接管
  - 因此 `nftables.nft` 里没有 `prerouting` DNS 劫持规则；`dns.listen` 必须是 53，改成 1053 会让劫持下来的查询找不到监听者
  - 主路由用 `dst-nat` 改目的地址，而不是 mark 分流：mark 方式下 DNS 包到网关时目的地址仍是原值，对 IPv6 有较多不可预料的情况

**主路由侧（RouterOS 等）**：用 `dst-nat`（TCP + UDP）把 `dport 53` 的目的地址改写成 mihomo 网关的 53；普通流量仍走原有 mark 分流。改网关地址时需同步改 dnat(tcp) + dnat(udp) + 路由三处。

**验证命令**：
```bash
nft list ruleset | grep -A3 'hook prerouting'    # 确认 auto-redirect 的 dport 53 dnat 规则在
ss -lunp | grep 53                                # 确认 mihomo 在听 53（dns.listen）
dig @<网关IP> example.com                          # 返回 fake-ip 即说明劫持生效
```

脚本会先备份已有 `/etc/nftables.nft` 再覆盖，并按实际网卡名替换规则中的 `eth0`。

### 6. 关于 IPv6 路由通告（radvd）

本方案**刻意不启用** radvd：让旁路由宣告自己是 IPv6 默认网关等于接管整网 IPv6 网关，容易与主路由冲突。脚本不安装、不生成配置。

若确需旁路由接管 IPv6：`apk add radvd`，自行写 `/etc/radvd.conf`，`rc-update add radvd default`，并在 `nftables.conf.template` 的 ICMPv6 放行清单补 `nd-router-solicit` 及 MLD 相关类型。

### 7. assets/mihomo-service

mihomo OpenRC 服务脚本（启动 / 停止 / reload / 状态检查），部署到 `/etc/init.d/mihomo`。`depend()` 用 `after nftables`；`start_pre()` 只创建 `/var/log/mihomo`，数据目录统一由 `-d /etc/mihomo` 指定。

### 8. assets/logrotate.conf

日志轮转：`daily`、保留 7 份、`compress` + `delaycompress`、`missingok` / `notifempty` / `copytruncate`，部署到 `/etc/logrotate.d/mihomo`。

### 9. assets/update-ipv6-set.sh

动态更新 IPv6 直连网段到防火墙集合 `local_ipv6_list`：

- 优先取默认路由所在网卡，排除虚拟接口；提取以 `2` 开头的 IPv6 直连前缀，长于 `/60` 的聚合到 `/60`（适配 `/60` 委派），`/60` 及更短的保持原样
- 加入集合时设 `24h` 超时；剩余不足 2 小时才删除重建，避免频繁改动
- 顺带把 mihomo 的 `inet6_local_address_set` 里长于 `/60` 的元素归一到本机公网 `/60`，保证其 DNS 劫持规则能匹配到；集合不存在时跳过，不影响 `local_ipv6_list`

脚本已自动部署到 `/etc/periodic/15min/update-ipv6-set` 并由 crond 定期执行，可手动触发：

```bash
/etc/periodic/15min/update-ipv6-set
```

### 10. 全局 ll 命令

`install_ll_command()` 用 heredoc 生成 `/usr/local/bin/ll`（755），等价于 `exec ls -alhF "$@"`。用全局可执行文件而非 shell 别名：别名只对交互式登录 shell 生效，脚本 / cron / `doas` / `ssh 单命令` 里都不可用。该文件也列在部署自检清单里。

## 安装流程

1. **安装 Alpine 系统**：参考 [../Alpine](../Alpine/README.md)
2. **安装 mihomo 服务**：
   ```bash
   chmod +x install-mihomo-alpine.sh
   ./install-mihomo-alpine.sh
   ```
3. **配置 mihomo**：编辑 `/etc/mihomo/config.yaml`，添加订阅 / 节点 / 代理组 / 规则，并设置 `secret`，然后 `rc-service mihomo restart`
4. **（可选）IPv6 路由通告**：默认不启用，见第 6 节

## 服务管理

```bash
# 查看服务状态
rc-service mihomo status
rc-service nftables status
rc-service qemu-guest-agent status

# 启动/停止/重启
rc-service mihomo start
rc-service mihomo stop
rc-service mihomo restart

# 查看日志
tail -f /var/log/mihomo/mihomo.log
```

> `nftables` 加入 boot 运行级；`sshd / mihomo / crond / qemu-guest-agent` 加入 default 运行级。

## Web 面板

安装完成后访问 `http://<服务器IP>:9090`。首次 `secret` 为空，打开页面无需密钥即可直接使用。**正式部署务必设置 `secret`**：控制器绑在 `[::]:9090` 且 `allow-lan: true`，留空等于把读写配置、切换节点的权限开放给同网段所有人。外部 UI 为 Zashboard。

## 故障排查

| 问题 | 排查命令 |
|------|----------|
| 脚本提示内核版本不匹配 | 先 `reboot` 再重跑 |
| 软件源更换后 `apk update` 失败 | `cat /etc/apk/repositories` 确认南大源可达；原文件已备份为 `.bak.<时间戳>` |
| 提示「滚动版本」而退出 | 把 `/etc/apk/repositories` 固定到 `v3.x` 具体版本再运行 |
| 工具安装失败 | `apk search <包名>` 确认该包在 v3.x 的 main/community 中存在 |
| 提示「缺少必需的资源文件」 | 从脚本所在目录连同 `assets/` 一起取用 |
| 版本查询 / 下载反复失败 | 检查网络；用 `MIHOMO_VERSION=v1.19.22` 显式钉死；必要时 `MIHOMO_PROXY= ./install-mihomo-alpine.sh` 关闭代理 |
| `sysctl -p` 失败 | `modprobe tcp_bbr sch_fq` 后重跑，或确认内核支持 BBR / fq |
| mihomo 无法启动 | 脚本会直接报错退出；`tail /var/log/mihomo/mihomo.log` |
| DNS 劫持不生效（`dig @<网关IP>` 返回真 IP 或超时） | `nft list ruleset \| grep -A3 'hook prerouting'` 确认 auto-redirect 的 `dport 53 dnat` 在；`ss -lunp \| grep 53` 确认 mihomo 在听 53；确认主路由 `dst-nat` 改写了 `dport 53` |

## 相关链接

- [mihomo](https://github.com/MetaCubeX/mihomo)
- [meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)
- [Alpine Linux](https://alpinelinux.org/)
- [南京大学开源镜像站帮助文档](https://doc.nju.edu.cn/books/e1654)
