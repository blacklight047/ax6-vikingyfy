# AX6 分区、U-Boot 与刷机注意事项

本文记录红米 AX6（RA69 / IPQ8071A / 512MB RAM / 128MB NAND）在当前机器上的分区路线。**跨固件首次刷入时必须选择 `redmi_ax6-stock` 与 Factory UBI，不能按普通 `redmi_ax6` expand 布局固件刷写。**

## 1. 两种设备布局的区别

VIKINGYFY `target/linux/qualcommax/image/ipq807x.mk` 同时定义：

- `redmi_ax6`：OpenWrt 自定义/expand 布局，通常需要匹配对应的 `ubi_kernel`、`rootfs`/`rootfs_1` 等分区。
- `redmi_ax6-stock`：继承 `redmi_ax6`，但清空 `KERNEL_SIZE` 和 `ARTIFACTS`，设备变体标注为 `(stock layout)`，ALT0 标注为 `(custom U-Boot layout)`，用于原厂 MIBIB 单 rootfs 布局。

当前机器从旧 Skylakc U-Boot 时期保留的是原厂 MIBIB 合并布局。关键 rootfs 分区：

```text
rootfs 大小：0x6640000
十进制：107,479,040 字节
换算：102.500 MiB（按 MiB）/ 107.479 MB
```

该布局没有 expand 布局所需的独立 `ubi_kernel`、`rootfs_1` 等分区。因此：

- 为 `redmi_ax6`（不带 `-stock`）构建的多分区固件不能直接按当前 MIBIB 布局工作。
- 为 `redmi_ax6-stock` 构建的 Factory UBI 才对应单 rootfs/UBI 写入路线。
- 小娱 XY-C5/XY-C1 多为 Breed + 适合的 MT7621 固件布局，ImmortalWrt/FanchmWrt 可按兼容镜像互刷；AX6 的 NAND/MIBIB/U-Boot 布局约束更强，不能把小娱的通刷经验直接套用。

## 2. 当前 U-Boot

已从旧 Skylakc U-Boot 替换为沉心 uBootKit：

| 项目 | 值 |
|---|---|
| 文件 | `uboot-ipq807x-redmi_ax6-260816_142236_3011049.bin` |
| 大小 | `655360` 字节（640 KiB） |
| MD5 | `C0B0AD765089E49B4FC3A308F8BA7DD5` |
| 来源 | `https://github.com/chenxin527/uboot-qsdk12.5-build` Release `26.08.16-14.22.36-3011049` |
| U-Boot Web | `http://192.168.1.1` |
| 恢复地址 | 电脑可固定 `192.168.1.2/24`；uBootKit 支持 DHCP 时也可自动获取 |
| 写入分区 | `/dev/mtd7`，名称通常为 `0:APPSBL`，大小 `0x100000`（1 MiB），只写入前 640 KiB |

进入 uBootKit：

1. AX6 断电。
2. 按住 Reset 后插电。
3. 等待指示灯闪烁约 3 次后常亮，再松开 Reset。
4. 电脑接 LAN 口，访问 `http://192.168.1.1`。

在 uBootKit 中不要随意执行 MIBIB、ART、CDT、整片闪存或分区表更新；保持现有 MIBIB 分区表。

## 3. 已备份分区

备份目录：

```text
C:\Users\Administrator\Doubao\chats\2026-12-17\new-chat-8\backups-ax6-20261218\
```

| 文件 | 分区/含义 | MD5 |
|---|---|---|
| `mtd1-1MiB-backup.bin` | MIBIB/分区表相关 | `526236f4e08d5da45a08ec034e87b8d8` |
| `mtd6-APPSBLENV-512KiB-backup.bin` | U-Boot 环境变量 | `2c6ed64a72701d40379a3adac72241e4` |
| `mtd7-APPSBL-old-1MiB-backup.bin` | 旧 Skylakc U-Boot 完整 1 MiB | `5fa16ecbb4a79545be1925b160d5c66b` |
| `mtd8-ART-512KiB-backup.bin` | 无线校准数据 ART | `a2fcb5b061760245e8c9b1ecd9072380` |

旧 U-Boot 前 640 KiB 的 MD5 记录为：

```text
204f94f7b0ae8ec93cc3545ddb9841ff
```

如果 SSH 中编号与上表不一致，以 `cat /proc/mtd` 的名称、大小和偏移为准，不能只按 `mtd7` 编号写入。

## 4. VIKINGYFY 固件刷写路线

### 4.1 第一次从 fanch/ImmortalWrt 换到 VIKINGYFY

优先使用 uBootKit Factory UBI，不保留旧配置：

1. 确认产物文件名包含：
   `qualcommax-ipq807x-redmi_ax6-stock-squashfs-factory.ubi`。
2. 电脑网线接 AX6 LAN，断开 WAN，避免与上级路由网段冲突。
3. 进入 uBootKit Web。
4. 在“更新/固件更新”中选择 Factory `.ubi`。
5. 上传后等待 2–5 分钟，期间不要断电。
6. 启动后用网线连接 LAN，电脑优先 DHCP。
7. VIKINGYFY CI 配置的默认 LAN IP 为 `10.0.0.1`；若 DHCP 异常，电脑固定 `10.0.0.2/24` 后访问。
8. 首次启动通常没有预设 root 密码；按 LuCI/终端提示设置密码，不要沿用旧 fanch 密码作为必然事实。

uBootKit 网页刷写时不要选择 `sysupgrade.bin`。`sysupgrade.bin` 用于已经运行同布局 OpenWrt 后的系统内升级。

### 4.2 后续系统内升级

确认当前系统也是 `redmi_ax6-stock` 后，可使用：

- LuCI 的系统升级页面；或
- `sysupgrade` 命令。

跨大版本或不确定配置兼容性时，不保留旧配置，重新配置 PPPoE、LAN、Wi-Fi 和防火墙。

### 4.3 不能刷的镜像

- 文件名只有 `redmi_ax6`、没有 `-stock` 的 expand 布局 Factory/Sysupgrade。
- 为其他 IPQ807x 机型生成的镜像。
- 来源不明、分区表或 U-Boot 安装器要求更新 MIBIB 的“一键刷机包”。
- 旧 Skylakc U-Boot 与新 expand 固件组合。

## 5. 刷后分区核对

系统启动后执行：

```sh
cat /proc/mtd
ubinfo -a
mount | grep -E 'ubi|rootfs'
fw_printenv 2>/dev/null || true
```

预期应仍能看到与原厂 MIBIB 对应的单 rootfs 区域，而不是凭空出现 expand 布局的 `ubi_kernel`、`rootfs_1`。若 `ubinfo` 或 rootfs 容量异常，不要继续写入 U-Boot 或执行分区表更新。

## 6. 救机边界

- uBootKit 可进入 Web 时，优先重传匹配的 `redmi_ax6-stock` Factory UBI。
- 旧一键脚本依赖旧 U-Boot/uIP 恢复协议和自带 ImmortalWrt stock Factory UBI；是否适用取决于当前 U-Boot 模式，不能在 AX6 完全无 IP、U-Boot 类型未确认时盲目重放。
- U-Boot、MIBIB、ART 均损坏且 Web/TFTP 不响应时，通常需要 1.8V USB-TTL 串口或 NAND 编程器。
- 任何 `mtd write`、擦除 `APPSBLENV`、擦除 MIBIB 的操作前，都应先确认对应分区备份已复制到电脑。
