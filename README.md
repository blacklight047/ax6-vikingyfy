# ax6-vikingyfy

红米 AX6（IPQ8071A / 512MB RAM / 128MB NAND）专用 ImmortalWrt 固件构建仓库。

本仓库基于 [`VIKINGYFY/OpenWRT-CI`](https://github.com/VIKINGYFY/OpenWRT-CI) 的 GitHub Actions 骨架裁剪，源码使用 [`VIKINGYFY/immortalwrt`](https://github.com/VIKINGYFY/immortalwrt) 的 `owrt` 分支，目标是适配当前机器的 **uBootKit + 原厂 MIBIB 单 `rootfs` 分区布局**，即 `redmi_ax6-stock`，而不是需要重新划分 UBI 布局的普通 `redmi_ax6` expand 固件。

## 当前构建信息

- GitHub 仓库：<https://github.com/blacklight047/ax6-vikingyfy>
- 源码分支：`VIKINGYFY/immortalwrt@owrt`
- 审计源码提交：`8cfdd7fbf9c7d707152f40da328853c713bd357c`
- 目标平台：`qualcommax/ipq807x`
- 设备配置：`redmi_ax6-stock`
- 默认 LAN IP：`10.0.0.1`
- 默认 Wi-Fi：`Redmi_AX6` / `12345678`
- root 密码：CI 未注入固定密码，首次启动后自行设置，不能沿用旧 fanchmwrt 密码。

构建验证记录见 [`docs/BUILD-VERIFICATION.md`](docs/BUILD-VERIFICATION.md)。

## 已加入的主要功能

- BBR TCP 拥塞控制：`kmod-tcp-bbr`
- OpenClash 及编译期 mihomo 内核选项
- Qualcomm PPE/QoS、NSS firmware、`kmod-nss-wifi-drv`
- FullCone NAT
- UPnP / miniupnpd
- 中文 LuCI 翻译
- iperf3、NAND/UBI 维护工具

OpenClash 会自动拉入 `dnsmasq-full`、`ruby`、`ruby-yaml`、`unzip`、`kmod-tun`、`kmod-nft-tproxy` 等依赖。HomeProxy、PassWall、DAE 等其他代理主包没有启用。

## GitHub Actions 构建

1. 打开仓库的 **Actions**。
2. 选择 **AX6-VIKINGYFY-STOCK**。
3. 手动运行 workflow：
   - `TEST=true`：只更新 feeds、合并配置、执行 `make defconfig` 和清理，用于验证包名和配置符号。
   - `TEST=false`：执行完整固件编译并发布 Release。
4. 构建完成后，在 Release 中下载：
   - `...redmi_ax6-stock-squashfs-factory...ubi`：uBootKit 恢复页面首次刷入。
   - `...redmi_ax6-stock-squashfs-sysupgrade...bin`：已经运行同布局系统后的升级包。

详细本地构建方法见 [`AX6-README.md`](AX6-README.md)。

## 刷机红线

- 必须选择文件名和 manifest 中明确带 `redmi_ax6-stock` 的产物。
- 不要把普通 `redmi_ax6` expand 固件直接刷入当前原厂 MIBIB 单 `rootfs` 布局。
- 不要在 uBootKit 中随意更新 MIBIB、ART 或分区表。
- 首次从旧系统切换时不保留旧配置，刷后重新配置 PPPoE、LAN、DHCP 和无线。
- 刷机、重启和 UBI 写入期间不能断电。

分区、备份 MD5、uBootKit 写入和救机边界见 [`docs/AX6-STOCK-PARTITION.md`](docs/AX6-STOCK-PARTITION.md)。

## 文档目录

| 文档 | 内容 |
|---|---|
| [`AX6-README.md`](AX6-README.md) | 本地构建、Actions 参数、刷后检查和性能排查。 |
| [`docs/AX6-STOCK-PARTITION.md`](docs/AX6-STOCK-PARTITION.md) | AX6 stock/MIBIB 分区、U-Boot、备份和救机说明。 |
| [`docs/AX6-PACKAGE-AUDIT.md`](docs/AX6-PACKAGE-AUDIT.md) | VIKINGYFY 默认包、裁剪原因和 PPE/NSS 架构说明。 |
| [`docs/AX6-PACKAGE-CHECKLIST.md`](docs/AX6-PACKAGE-CHECKLIST.md) | 可选插件清单。 |
| [`docs/BUILD-VERIFICATION.md`](docs/BUILD-VERIFICATION.md) | GitHub Actions 运行记录、defconfig 符号核对和正式构建状态。 |

## 上游致谢

- VIKINGYFY OpenWrt CI 与 ImmortalWrt 源码
- ImmortalWrt / OpenWrt 社区
- 沉心 uBootKit 及相关高通 U-Boot 项目

本仓库只保留当前 AX6 stock 构建所需配置和个人刷机记录，不包含上游群推广、付费中转或与本设备无关的多机型定时构建。
