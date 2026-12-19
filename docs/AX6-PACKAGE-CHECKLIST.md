# AX6 固件插件勾选清单

当前策略：**AX6 有线主路由 + 下挂 AP/Mesh**。下列包名来自 VIKINGYFY 当前 `owrt` 源码、`OpenWRT-CI` 的 `Config/GENERAL.txt` 和 `Scripts/Packages.sh`。

- `[x]`：当前配置已选或目标默认包含。
- `[ ]`：当前未选，需要时把编号发给我，或直接在本文件勾选后提交。
- “默认”表示即使 `GENERAL.txt` 不写，也会由 `target/linux/qualcommax`、ipq807x 或 router 默认包选中。

## A. 当前已启用

| 选择 | 包/功能 | 说明 |
|---|---|---|
| [x] | 中文 LuCI、`default-settings-chn` | 中文界面和 ImmortalWrt 常用默认设置 |
| [x] | `kmod-tcp-bbr` | BBR TCP 拥塞控制，安装后写入 `net.ipv4.tcp_congestion_control=bbr` |
| [x] | FullCone + LuCI | `fullconenat-sonic`、`luci-app-fullconenat-sonic` |
| [x] | UPnP + LuCI | `miniupnpd-nftables`、`luci-app-upnp` |
| [x] | PPE QoS | `qca-ppe-qos`、`luci-app-qca-ppe-qos` 及中文包，目标默认 |
| [x] | NSS Wi-Fi/redirect 驱动 | `kmod-nss-wifi-drv`，ipq807x 默认，并自动依赖 `nss-firmware` |
| [x] | `iperf3` | 内网/NAT 吞吐测试 |
| [x] | `curl`、SFTP、OpenSSL 工具 | 下载、传文件、证书和排障 |
| [x] | `kmod-mtd-rw`、`nand-utils` | NAND/U-Boot 维护 |
| [x] | `luci-app-openclash` | OpenClash 界面和依赖 |
| [x] | `CONFIG_LUCI_APP_OPENCLASH_INCLUDE_CORE=y` | 编译期下载 arm64 mihomo 内核，刷完即可用；若 CI 下载内核失败，可改为刷后更新内核 |
| [x] | `vantage` 主题 | 沿用 VIKINGYFY CI 的 `Settings.sh` 主题注入 |

目标系统默认还包含：`dnsmasq-full`、`firewall4`、`nftables`、`kmod-nft-offload`、PPPoE、IPv6、`wpad-openssl`、ath11k 无线驱动/固件、DSA/QCA8K 交换驱动、USB3 基础驱动、`uboot-envtools`、`cpufreq`、`automount`、`e2fsprogs/f2fs-tools`。

> 注意：VIKINGYFY 当前的 NSS 是 `qca_edma + qca_ppe + nss-wifi-drv` 新架构，**不是**旧 qosmio 方案里的 `kmod-qca-nss-drv` + `kmod-qca-nss-ecm` 全套。

## B. 代理 / DNS / 分流

当前只保留 OpenClash，避免多套 TProxy、DNS 和防火墙规则冲突。

| 勾选 | 包 | 用途/备注 |
|---|---|---|
| [x] | OpenClash | Clash/Mihomo 图形界面；已包含编译期 mihomo 内核选项 |
| [ ] | Nikki | Mihomo 内核的另一套 LuCI 管理界面，规则生态新；不建议与 OpenClash 同时启用 |
| [ ] | Momo | Nikki 相关组件/辅助界面；通常与 Nikki 配套 |
| [ ] | PassWall | 多协议代理客户端，组件较多 |
| [ ] | PassWall2 | PassWall 新一代，多节点/多协议管理 |
| [ ] | HomeProxy + sing-box | ImmortalWrt 风格 sing-box 代理；VIKINGYFY 上游默认曾启用 |
| [ ] | DAE / daed | eBPF 透明代理；需额外确认 6.18/PPE/BTF 兼容性 |
| [ ] | MosDNS | DNS 分流/广告/自定义解析；与 OpenClash DNS 同时使用时要明确谁接管 53 端口 |

## C. DDNS / 内网穿透 / 组网

| 勾选 | 包 | 用途 |
|---|---|---|
| [ ] | `luci-app-ddns-go` | DDNS-Go 动态域名客户端 |
| [ ] | `luci-app-easytier` | EasyTier 异地组网 |
| [ ] | ZeroTier | 异地组网/VPN |
| [ ] | WireGuard | `kmod-wireguard`、`luci-proto-wireguard` |
| [ ] | NATMap + LuCI | NATMap TCP/UDP 端口映射/打洞 |
| [ ] | STUN/stuntman | NAT 类型探测/STUN 服务端相关工具 |
| [ ] | `luci-app-timecontrol` | 上网时间控制 |
| [ ] | `luci-app-wolultra` / WOLPlus | 网络唤醒增强界面 |
| [ ] | `luci-app-autoreboot` | 定时重启 |

## D. 测速 / 流量 / 运维面板

| 勾选 | 包 | 用途 |
|---|---|---|
| [ ] | `luci-app-netspeedtest` | 网速测试/LAN 测速面板，可能带 homebox、ookla-speedtest |
| [ ] | `luci-app-netwizard` | 网络设置向导 |
| [ ] | `luci-app-gecoosac` | 集客 AC/无线 AP 管理类界面；是否适配当前下游 UNR030Z 需实测 |
| [ ] | `luci-app-netmonitor` | 网络监控类插件 |
| [ ] | `htop` | 进程/CPU 监控 |
| [ ] | `coremark` | CPU 跑分 |
| [ ] | `ip-full` | 完整 `ip` 命令，策略路由/隧道排障常用 |
| [ ] | `luci-proto-relay` | relayd 伪桥接/中继协议；纯桥接 AP 模式一般不需要 |

## E. 存储 / 文件共享 / 下载

AX6 有 USB3，但当前定位是主路由，默认不启用 NAS/下载服务。

| 勾选 | 包 | 用途 |
|---|---|---|
| [ ] | Samba4 | 局域网文件共享 |
| [ ] | `luci-app-diskmanager` | VIKINGYFY 源里的磁盘管理 |
| [ ] | `luci-app-diskman` | 另一套 DiskMan 磁盘管理 |
| [ ] | `automount` | 自动挂载；目标默认实际可能已带，若要彻底移除需在 defconfig 产物中确认 |
| [ ] | `kmod-fs-btrfs` | Btrfs 文件系统 |
| [ ] | `kmod-fs-ksmbd` | 内核态 SMB 服务端 |
| [ ] | `kmod-fs-ntfs3` | NTFS 读写 |
| [ ] | exFAT/F2FS 工具 | `exfat-mkfs`、`exfat-fsck`、`mkf2fs` 等 |
| [ ] | `kmod-usb-storage`、UAS | U 盘/移动硬盘存储 |
| [ ] | `luci-app-qbittorrent` | qBittorrent 下载器，依赖较重 |
| [ ] | `luci-app-openlist2` | 文件列表/网盘聚合 |
| [ ] | `luci-app-quickfile` | 轻量文件管理 |
| [ ] | `luci-app-chfs` | 轻量 Web 文件服务 |

## F. 蜂窝 / USB 网卡 / 模组

当前 WAN 为有线/PPPoE，默认不启用。

| 勾选 | 包 | 用途 |
|---|---|---|
| [ ] | QModem | 蜂窝模组管理框架 |
| [ ] | `qmodem-generic` | QModem 通用支持 |
| [ ] | FM350 工具 | Fibocom FM350 模组相关 |
| [ ] | H5000M 网络模式工具 | 特定模组切换 |
| [ ] | MT5700 / MT5700M 工具 | 特定 5G 模组 |
| [ ] | USB 网卡驱动 | NCM/MBIM/QMI/RNDIS/RTL8152/AX88179 等 |
| [ ] | `usb-modeswitch` | 上网卡模式切换 |

## G. 主题

上游主题源全部保留，不再从 `Scripts/Packages.sh` 删除。默认安装主题由上游 CI 机制的 `WRT_THEME=vantage` 决定：

| 勾选 | 主题 |
|---|---|
| [x] | `vantage` |
| [ ] | `argon` + argon-config |
| [ ] | `aurora` + aurora-config |
| [ ] | `fluent` |
| [ ] | `footstrap` |
| [ ] | `kucat` + kucat-config |
| [ ] | `shadcn` |

## H. 上游 GENERAL 中还有、当前未显式加入的内核能力

这些不是 LuCI 界面，是否需要取决于后续功能；多数会由所选插件自动拉依赖。

- 网络：`kmod-bonding`、`proto-bonding`、`kmod-dummy`、`kmod-veth`、`kmod-wireguard`。
- VPN/隧道：`kmod-tun`（OpenClash 会自动选）、`kmod-ovpn-backports`。
- 防火墙扩展：`kmod-nft-tproxy`（OpenClash 会自动选）、`kmod-nft-queue`、`kmod-nft-connlimit`、`kmod-nft-bridge`、`kmod-nft-netdev`、`kmod-nft-xfrm`。
- 诊断：`kmod-inet-diag`、`kmod-netlink-diag`、`kmod-inet-mptcp-diag`。
- 存储/硬件：AHCI/NVMe、USB Audio、Apple USB 网络/手机配对工具等。

## I. 不建议加入的旧加速组件

| 不建议 | 原因 |
|---|---|
| `kmod-qca-nss-drv` + `kmod-qca-nss-ecm` 强开组合 | 更接近旧 qosmio/6.12 方案；当前 VIKINGYFY `owrt` 是 6.18 的 PPE/EDMA + 新 `nss-wifi-drv` 架构 |
| SFE/Shortcut-FE + fwx-fastnat 与硬件 flow offload 同时开 | 多套转发路径可能重复或互相绕过；当前源码默认已开 flow offload/hw offload/fullcone |
| 来源不明的 AX6 `board-2.bin`/BDF 替换 | 无线校准/射频参数有地区、功率和稳定性风险；当前问题在下游 AP 回传，不应先替换 AX6 校准 |

## 回复方式

直接回复编号或名称即可，例如：

```text
加：C1、C4、D2、G2
不加：OpenClash 内核不要编译期下载
主题换成 argon
```

在你确认前，我不会把 NAS、下载、蜂窝、多套代理等重组件默认加入。
