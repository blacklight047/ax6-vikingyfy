# AX6 VIKINGYFY 构建验证记录

## 1. 仓库

- GitHub：`https://github.com/blacklight047/ax6-vikingyfy`
- 源码：`https://github.com/VIKINGYFY/immortalwrt`
- 分支：`owrt`
- 审计源码提交：`8cfdd7fbf9c7d707152f40da328853c713bd357c`

## 2. 第一次启动失败与修复

| Run | 提交 | 结果 | 原因/处理 |
|---|---|---|---|
| `50302176361` | `ffe1c93` | `startup_failure` | 调用 `WRT-CORE.yml` 时传入了未在 reusable workflow 中声明的 `CI_NAME` 输入；GitHub 在 job 启动前拒绝。 |
| `f0e31fb` | `f0e31fb` | 修复 | 删除 `CI_NAME`，并将 `WRT_TEST` 直接映射为 `inputs.TEST`。 |

修复提交：

```text
f0e31fb ci: remove unsupported reusable workflow input
```

## 3. TEST=true 配置生成构建

- Run：`50302355771`
- 提交：`f0e31fb50ff483e73482a6bdcd5ad76e5333c8e5`
- 结果：`success`
- Release：`IPQ807X-AX6-STOCK-VIKINGYFY-owrt-26.12.18-21.12.50`
- 配置产物：`Config-IPQ807X-AX6-STOCK-VIKINGYFY-owrt-26.12.18-21.12.50.txt`

生成后的 `.config` 已确认以下符号没有被 `make defconfig` 丢弃：

```text
CONFIG_TARGET_qualcommax=y
CONFIG_TARGET_qualcommax_ipq807x=y
CONFIG_TARGET_DEVICE_qualcommax_ipq807x_DEVICE_redmi_ax6-stock=y

CONFIG_PACKAGE_kmod-tcp-bbr=y

CONFIG_PACKAGE_luci-app-openclash=y
CONFIG_LUCI_APP_OPENCLASH_INCLUDE_CORE=y

CONFIG_PACKAGE_qca-ppe-qos=y
CONFIG_PACKAGE_luci-app-qca-ppe-qos=y
CONFIG_PACKAGE_nss-firmware=y
CONFIG_PACKAGE_nss-firmware-ipq807x=y
CONFIG_PACKAGE_kmod-nss-wifi-drv=y
CONFIG_ATH11K_NSS_WIFI=y

CONFIG_PACKAGE_fullconenat-sonic=y
CONFIG_PACKAGE_luci-app-fullconenat-sonic=y
CONFIG_PACKAGE_luci-i18n-fullconenat-sonic-zh-cn=y

CONFIG_PACKAGE_luci-app-upnp=y
CONFIG_PACKAGE_luci-i18n-upnp-zh-cn=y
CONFIG_PACKAGE_miniupnpd-nftables=y
```

OpenClash 关键依赖也已由 defconfig 自动选中：

```text
CONFIG_PACKAGE_dnsmasq-full=y
CONFIG_PACKAGE_ip-full=y
CONFIG_PACKAGE_unzip=y
CONFIG_PACKAGE_ruby=y
CONFIG_PACKAGE_ruby-yaml=y
CONFIG_PACKAGE_kmod-tun=y
CONFIG_PACKAGE_kmod-nft-tproxy=y
CONFIG_PACKAGE_kmod-inet-diag=y
```

目标设备数量检查：最终只有一个 `=y` 的 ipq807x 设备 profile：

```text
CONFIG_TARGET_DEVICE_qualcommax_ipq807x_DEVICE_redmi_ax6-stock=y
```

普通 `redmi_ax6` 与其他设备均为 not set。

说明：生成配置中仍可能出现 `luci-app-passwall`、`luci-app-homeproxy` 的 Kconfig 子选项文本，这是 ImmortalWrt LuCI feed 自带包的配置定义；主包状态均为 not set，不会编译安装。判断是否编入应以 `CONFIG_PACKAGE_<name>=y` 和最终 manifest 为准，而不是只看到子选项。

## 4. 正式构建

- Run：`50303183671`
- 提交：`f0e31fb50ff483e73482a6bdcd5ad76e5333c8e5`
- 参数：`TEST=false`
- 触发时间：2026-12-18 21:16:48（北京时间）
- 状态：已进入队列/运行中

正式构建为冷缓存的可能性较高；OpenClash 的 mihomo 内核会在编译期下载。最终应下载：

```text
...redmi_ax6-stock-squashfs-factory...ubi
...redmi_ax6-stock-squashfs-sysupgrade...bin
```

刷机前仍需核对 Release 中的 manifest，确认 OpenClash、mihomo 内核打包结果、BBR、PPE/NSS、FullCone 和 UPnP 均在产物内。
