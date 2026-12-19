# AX6 VIKINGYFY 精简构建仓库

本仓库基于 `VIKINGYFY/OpenWRT-CI` `3e80f29` 裁剪，目标是为红米 AX6 当前 **uBootKit + 原厂 MIBIB 单 rootfs（`redmi_ax6-stock`）** 布局生成有线主路由固件。

- 源码：`https://github.com/VIKINGYFY/immortalwrt`
- 分支：`owrt`
- 审计时源码提交：`8cfdd7fbf9c7d707152f40da328853c713bd357c`
- 内核：Linux 6.18 / `qualcommax/ipq807x`
- 设备：`redmi_ax6-stock`
- 默认 LAN：`10.0.0.1`
- Wi-Fi 名称/密码由 workflow 注入：`Redmi_AX6` / `12345678`
- root 密码：上游流程未注入固定密码，首次启动后自行设置；不要假设为旧 fanch 的 `password`。

## 1. 改了哪些文件

| 文件 | 作用 |
|---|---|
| `.github/workflows/AX6-STOCK.yml` | 新增 AX6 stock 手动构建入口，只调用本仓库的 `WRT-CORE.yml`。 |
| `Config/IPQ807X-AX6-STOCK.txt` | 从当前 `ipq807x.mk` 生成，关闭其他 ipq807x 设备，仅启用 `redmi_ax6-stock`。 |
| `Config/GENERAL.txt` | 替换上游全插件配置为 AX6 有线主路由精简配置。 |
| `Scripts/Packages.sh` | 完整保留上游主题源（argon/aurora/fluent/footstrap/kucat/shadcn/vantage）和 OpenClash；其他无关插件以注释形式保留。 |
| `docs/AX6-PACKAGE-AUDIT.md` | 上游包盘点、保留/裁剪原因、NSS/PPE 注意事项。 |
| `docs/AX6-PACKAGE-CHECKLIST.md` | 可追加插件勾选清单，按编号或名称确认。 |
| `docs/AX6-STOCK-PARTITION.md` | AX6 MIBIB/stock 分区、U-Boot、备份、刷机和救机边界。 |
| `docs/BUILD-VERIFICATION.md` | GitHub Actions TEST 构建、defconfig 符号核对和正式构建记录。 |

`Scripts/Settings.sh`、`Scripts/Handles.sh` 和 `WRT-CORE.yml` 暂未改动，继续沿用上游经过其 CI 使用的配置注入逻辑。

apk 软件源默认沿用上游 `VIKINGYFY/immortalwrt` 设置（当前上游指向 `mirrors.vsean.net`，会跳转到南大镜像），本仓库不追加或替换软件源。

当前显式加入的附加能力：BBR、UPnP、FullCone、PPE/NSS、iperf3、NAND 维护工具、OpenClash（含编译期 mihomo 内核选项）。其他可追加插件见 [`docs/AX6-PACKAGE-CHECKLIST.md`](docs/AX6-PACKAGE-CHECKLIST.md)。

## 2. 触发 GitHub Actions

1. 打开本仓库的 **Actions**。
2. 选择 **AX6-VIKINGYFY-STOCK**。
3. 点击 **Run workflow**。
   - `TEST=true`：只更新 feeds、合并配置并执行 `make defconfig`/`make clean`，不编译固件；用于尽早发现包名或 workflow 语法问题。
   - `TEST=false`：执行完整固件编译并发布 Release。
4. 构建完成后在 Release 或 Artifact 中下载：
   - `...redmi_ax6-stock-squashfs-factory...ubi`：uBootKit 首次刷入。
   - `...redmi_ax6-stock-squashfs-sysupgrade...bin`：同布局系统内升级。

> 上游 2026-12-18 的全量 AX6 stock Factory 约 62,259,200 字节、sysupgrade 约 60,057,870 字节，均低于当前约 102.5 MiB rootfs；本精简配置预计更小，但实际大小以首次成功产物为准。

## 3. 本地构建（可选，Ubuntu 24.04）

```bash
git clone -b owrt https://github.com/VIKINGYFY/immortalwrt.git wrt
cd wrt

./scripts/feeds update -a
./scripts/feeds install -a

# 合并本仓库配置
cat ../viking-ax6-ci/Config/IPQ807X-AX6-STOCK.txt \
    ../viking-ax6-ci/Config/GENERAL.txt >> .config

# 按 CI 方式安装主题并执行 Settings.sh 中的 IP/主机名/主题替换
../viking-ax6-ci/Scripts/Packages.sh
../viking-ax6-ci/Scripts/Settings.sh

make defconfig
make -j"$(nproc)"
```

本地路径、feed 和依赖问题需按实际报错处理；GitHub Actions 与上游环境更一致。

## 4. 刷机前检查

详细步骤见 [`docs/AX6-STOCK-PARTITION.md`](docs/AX6-STOCK-PARTITION.md)。最短路径：

1. 确认文件名带 `redmi_ax6-stock`，不是普通 `redmi_ax6` expand 镜像。
2. 电脑接 AX6 LAN，断开 WAN。
3. 按住 Reset 上电进入 uBootKit（`192.168.1.1`）。
4. 上传 Factory `.ubi`，等待 2–5 分钟，不断电。
5. 启动后访问 `http://10.0.0.1`。
6. 不保留旧 fanch 配置，重新配置 PPPoE/LAN/DHCP。

## 5. 刷后性能核对

```sh
# 分区与 UBI
cat /proc/mtd
ubinfo -a

# 硬件卸载/FullCone 默认值
uci show firewall | grep -E 'flow_offloading|fullcone'

# PPE/NSS 模块
lsmod | grep -E 'ppe|nss|edma|ath11k'

# 有线测速：电脑接 AX6 LAN，另一台设备或对端运行 iperf3
iperf3 -s
```

当前手机经下挂 UNR030Z Mesh/AP 测速只有 600 多 Mbps 的问题，不能仅凭更换固件判定解决。仍需对照：

- 电脑有线直连 AX6 的 WAN→LAN 测速；
- AX6 WAN 协商速率、PPPoE 拨号和 CPU/PPE 计数；
- 关闭代理/DPI/SFE 类规则后的差异；
- UNR030Z 回传频段、信道、信号、漫游 BSSID 和手机协商速率。

## 6. 当前验证状态与未验证项

- 仓库 `blacklight047/ax6-vikingyfy` 已转为公开并推送。
- `TEST=true` Run `50302355771` 已成功；最终 `.config` 中目标设备、BBR、OpenClash、PPE/NSS、FullCone、UPnP 和中文翻译符号均已核对，详见 `docs/BUILD-VERIFICATION.md`。
- 第一次正式 Run `50303183671` 在编译约 2 小时 47 分后因 GitHub Runner 磁盘耗尽失败，未生成固件。
- 磁盘清理、`TMPDIR`、磁盘监控和关闭冷构建 ccache 的补丁已通过 TEST Run `50341413789`；后续正式 Run `50342190076` 的记录被上游遗留 Auto-Clean 工作流删除。清理遗留工作流后，TEST Run `50365802819` 已通过；正式 Run `50369500719` 因 OpenClash Meta core 架构变量被二次展开（下载 `clash-ORE_ARCH.tar.gz` 404）失败，已在 `Scripts/Handles.sh` 修复并触发新正式 Run `50389720170`。详见 `docs/BUILD-VERIFICATION.md`。
- OpenClash 的 `INCLUDE_CORE=y` 会在 CI 编译期下载 mihomo arm64 内核；若该下载步骤失败，需要改为 `n` 后重新构建，或刷入后在 OpenClash 界面更新内核。
- 未移植 DaeWRT 的自定义 `board-2.bin`、旧 `kmod-qca-nss-drv/ecm` 脚本或 sysctl；这些改动没有足够实机收益证据，且可能与当前 6.18 PPE/NSS 架构冲突。
- 手机经 UNR030Z AP/Mesh 测速偏低的问题仍需刷后按有线直连、PPPoE、PPE 计数、代理开关和 Mesh 回传/协商速率逐项对照，不能仅凭固件编译成功判定无线瓶颈已解决。
