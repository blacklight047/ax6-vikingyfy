# AX6 插件清单审计与裁剪

- 基座源码：`https://github.com/VIKINGYFY/immortalwrt`
- 分支：`owrt`
- 审计提交：`8cfdd7fbf9c7d707152f40da328853c713bd357c`（2026-12-18）
- CI 骨架：`https://github.com/VIKINGYFY/OpenWRT-CI`
- CI 提交：`3e80f298def7924dced45344c06743999d080b76`
- 目标设备：`qualcommax/ipq807x` / `redmi_ax6-stock`
- 适用定位：AX6 作为有线路由主路由；无线 AP/Mesh 由下挂九联 UNR030Z 承担。

> 修订：当前配置已按用户要求加入 `kmod-tcp-bbr` 与 `luci-app-openclash`，并开启 OpenClash 编译期 mihomo 内核选项。其他代理套件仍不启用。可勾选清单见 [`AX6-PACKAGE-CHECKLIST.md`](AX6-PACKAGE-CHECKLIST.md)。

## 1. 上游默认带了什么

### 1.1 qualcommax 目标默认包

VIKINGYFY `target/linux/qualcommax/Makefile` 与 `target/linux/qualcommax/ipq807x/target.mk` 已包含：

- 基础路由：`dnsmasq-full`、`firewall4`、`nftables`、`kmod-nft-offload`、`odhcp6c`、`odhcpd-ipv6only`、`ppp`、`ppp-mod-pppoe`。
- 交换/网卡：`kmod-dsa`、`kmod-dsa-qca8k`、`kmod-phy-qca83xx`、`kmod-phy-aquantia`。
- 无线：`kmod-ath11k`、`kmod-ath11k-ahb`、`kmod-ath11k-pci`、`ath11k-firmware-ipq8074-ddwrt`、`wpad-openssl`。
- NSS/PPE：`qca-ppe-qos`、`luci-app-qca-ppe-qos`、中文翻译，以及 ipq807x 默认的 `kmod-nss-wifi-drv`。
- 系统：`autocore`、`automount`、`cpufreq`、`e2fsprogs`、`f2fs-tools`、`losetup`、`luci`、`uboot-envtools`。

因此本仓库没有重复声明 PPPoE、IPv6、DSA、ath11k、基础防火墙等符号；`make defconfig` 会按目标默认值选中。

### 1.2 VIKINGYFY 源码内的定制包

源码树中可见或由 feed 引入的定制能力包括：

- `luci-app-qca-ppe-qos`：Qualcomm PPE/QoS 配置。
- `fullconenat-sonic`、`luci-app-fullconenat-sonic`：FullCone NAT。
- `luci-app-router-tool`：路由工具，会按平台下发软硬流量卸载默认值。
- `luci-app-xiaomi-controller`：小米路由器相关控制。
- `luci-app-athena-led`：京东云雅典娜 LED/设备控制，AX6 不使用。
- 若干 PoE、PON、modem、存储和媒体类扩展。

### 1.3 上游 CI `Config/GENERAL.txt` 额外启用项

原配置明确启用了：

- 代理：`luci-app-homeproxy`。
- 管理/服务：自动重启、`gecoosac`、磁盘管理、NATMap、Samba4、UPnP、WOL Ultra。
- 存储：Btrfs、ksmbd、FUSE、NVMe、USB 存储、exFAT、分区工具、SMART。
- 网络：bonding、WireGuard、OVPN、TUN、nftables 扩展、netlink/diag。
- 蜂窝/USB 网卡：QMI/MBIM/NCM/RNDIS/华为/ Sierra 等驱动和 `usb-modeswitch`。
- 其他：`coremark`、`htop`、`iperf3`、`ip-full`、`stuntman-client`、Apple 设备 USB 支持等。

`Scripts/Packages.sh` 还会拉取多套主题、Nikki/Momo、OpenClash、PassWall/PassWall2、EasyTier、QModem、DiskMan、MosDNS、OpenList2、qBittorrent、QuickFile、DDNS-Go、Speedtest、NetWizard、TimeControl、NATMap/STUN 等第三方源。

## 2. 本 AX6 配置保留什么

`Config/GENERAL.txt` 显式保留或启用：

| 类别 | 包/配置 | 原因 |
|---|---|---|
| 中文界面 | `luci`、`LUCI_LANG_zh_Hans`、`default-settings-chn` | 日常管理 |
| FullCone | `fullconenat-sonic`、`luci-app-fullconenat-sonic`、中文包 | P2P/主机 NAT 类型兼容 |
| UPnP | `luci-app-upnp`、`miniupnpd-nftables`、中文包 | 游戏/下载端口映射 |
| BBR | `kmod-tcp-bbr` | TCP 拥塞控制；不替代 PPE/flow offload |
| OpenClash | `luci-app-openclash`、`CONFIG_LUCI_APP_OPENCLASH_INCLUDE_CORE=y` | 代理界面，并在编译期下载 arm64 mihomo 内核 |
| PPE/NSS | `qca-ppe-qos`、`luci-app-qca-ppe-qos`、`nss-firmware`、`kmod-nss-wifi-drv` | 跟住 VIKINGYFY 6.18 新一代数据路径 |
| 测速/排障 | `iperf3`、`curl`、`openssl-util`、`openssh-sftp-server` | 有线 NAT 与内网吞吐验证 |
| NAND 维护 | `kmod-mtd-rw`、`nand-utils`、`mtd` | 后续 U-Boot/分区维护 |
| 构建 | `CCACHE`、`DEVEL`、关闭 initramfs | 缩短重复构建，减少产物数量 |

上游主题源完整保留（argon、aurora、fluent、footstrap、kucat、shadcn、vantage），默认安装主题仍由上游 CI 机制的 `WRT_THEME=vantage` 决定，由 `Scripts/Settings.sh` 自动写入。默认 apk 软件源同样沿用上游设置，本仓库不修改。

## 3. 本配置不主动加入什么

以下内容没有在 AX6 主路由配置中启用；第三方源码拉取脚本也已最小化，避免无意义下载和依赖冲突。

### 3.1 代理与 DNS 分流

当前只启用 **OpenClash**，不启用：

- HomeProxy / sing-box。
- Nikki / Momo。
- PassWall / PassWall2。
- DAE / daed。
- MosDNS。

原因：多套透明代理并存会互相覆盖防火墙 include、DNS 劫持、nftables 规则和策略路由。OpenClash 自身也会引入 `nft-tproxy`、DNS 重定向、连接跟踪等变量，因此首次测速时应分别验证“关闭 OpenClash”和“启用 OpenClash”两组结果。

OpenClash 编译期内核选项 `CONFIG_LUCI_APP_OPENCLASH_INCLUDE_CORE=y` 会从其 core 仓库下载 arm64 mihomo 二进制。若 GitHub Actions 因网络问题下载失败，可将该选项改为 `n`，先保证 LuCI 包构建成功，刷入后再在界面中更新内核。

启用时必须同步验证：

- 代理流量是否绕过 PPE/NSS flowtable 并走 CPU；
- 直连流量是否保持硬件/flow offload；
- DNS 劫持是否与 dnsmasq、firewall4、FullCone 冲突；
- 关闭代理后测速是否恢复，以区分运营商、WAN、LAN 和下游 AP 瓶颈。

### 3.2 NAS/下载/磁盘

不启用 Samba4、DiskManager/DiskMan、OpenList2、qBittorrent、QuickFile、Btrfs、ksmbd、NTFS/exFAT、USB 存储和 NVMe 工具。

AX6 的 USB 能力不是当前主路由吞吐目标，移除后可缩小镜像、减少服务攻击面和构建依赖。

### 3.3 蜂窝/USB 网卡

不启用 QModem、FM350、H5000M、MT5700、MBIM/QMI/NCM/RNDIS 和 `usb-modeswitch`。

当前拓扑是有线光纤/以太网 WAN，不需要 4G/5G 模组。

### 3.4 其他非必要服务

不主动启用：

- EasyTier、ZeroTier、WireGuard。
- DDNS-Go、NATMap、STUN。
- NetWizard、Speedtest、TimeControl。
- qBittorrent、Samba、WOL Ultra、gecoosac。
- 多套主题和 MosDNS/广告过滤。

这些功能可在确认基础测速达标后按需追加，不应在第一次基线固件中同时引入。

## 4. 不建议照搬 DaeWRT 的旧 NSS 包清单

Homura141/DaeWRT-CI 的成功产物中出现过：

- `kmod-qca-nss-drv`
- `kmod-qca-nss-ecm`
- `nss-firmware`
- `kmod-nft-offload`

但其固定的是 VIKINGYFY 旧 `main` 提交 `f9b0ce7`（2026-10-15），而当前活跃 `owrt` 分支已经是 Linux 6.18 和另一套封装：

- 有线端口数据路径围绕 `qca_edma`、`qca_ppe`。
- NSS 侧主要是 `nss-firmware` 与 `kmod-nss-wifi-drv`。
- `qca-ppe-qos` 作为目标默认管理组件。
- firewall/router-tool 默认开启 flow offload 与硬件 offload。

因此不要把 qosmio 6.12 时代或 DaeWRT 旧脚本里的 `kmod-qca-nss-drv`、`kmod-qca-nss-ecm` 强开配置直接追加到本仓库。是否存在可编译的 ECM 包，应以当前 `owrt` feeds 和 `make defconfig` 结果为准；强写不存在或不兼容的符号不会产生对应功能，还会让配置审计失真。

## 5. 无线处理

本配置没有删除 ath11k 固件、无线驱动或 `wpad-openssl`，也没有在首次启动时强制关闭 AX6 自带 Wi-Fi。

原因：

- 当前测速瓶颈发生在下挂 UNR030Z AP/Mesh 路径，但保留 AX6 射频可作为备用管理/无线接入。
- 删除无线包会使首次排障少一条接入路径。
- 是否关闭 AX6 Wi-Fi 属于部署行为，可在确认网线直连和 UNR030Z 拓扑后于 LuCI 中操作，不必在基线镜像中永久删除。

若最终确定 AX6 只做有线路由，可在首次启动后关闭其 Wi-Fi，或后续再做 `NOWIFI` 变体；当前 `AX6-STOCK.yml` 不使用 `WIFI-NO` 命名，避免 `Settings.sh` 误替换 DTS 为 nowifi 版本。

## 6. 第一次构建后必须核对

下载构建产物后，在刷机前检查 manifest/config：

```sh
grep -E 'CONFIG_TARGET_DEVICE_.*redmi_ax6' config.buildinfo
grep -E 'qca-ppe|nss|fullcone|upnp|iperf3|tcp-bbr|openclash|mihomo|passwall|homeproxy|dae' manifest
```

刷机后检查：

```sh
cat /proc/mtd
uci show firewall | grep -E 'flow_offloading|fullcone'
fw4 print | grep -E 'flowtable|fullcone'
ip -br link
iperf3 -s
```

若包没有进入 manifest，优先检查：

1. `Scripts/Packages.sh` 是否提供了对应 LuCI 包；
2. feed 中实际包名是否与 `CONFIG_PACKAGE_*` 一致；
3. 内核版本/依赖是否导致 `make defconfig` 丢弃符号；
4. `WRT-CORE.yml` 是否仍执行了上游 `Handles.sh` 和 `Settings.sh` 的追加逻辑。
