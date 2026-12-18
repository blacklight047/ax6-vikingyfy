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

## 4. 第一次正式构建失败记录

- Run：`50303183671`
- Job：`155162149142`
- 提交：`f0e31fb50ff483e73482a6bdcd5ad76e5333c8e5`
- 参数：`TEST=false`
- 开始：2026-12-18 21:16:57（北京时间）
- 结束：2026-12-19 00:04:31（北京时间）
- 运行时长：约 2 小时 47 分
- 结论：`failure`，失败步骤为 `Compile Firmware`；打包、Artifact、Release 均跳过，未生成固件。

GitHub Check Annotation 中的直接错误为 Runner 系统盘耗尽：

```text
System.IO.IOException: No space left on device :
'/home/runner/actions-runner/extracted/_diag/Worker_...log'
```

该错误说明 Runner 在编译过程中磁盘写满，连 Worker 自身诊断日志都无法写入；不是某个 OpenWrt 包给出的普通编译错误。由于任务异常退出且 `Machine Information` 步骤没有设置 `if: always()`，本次没有留下失败前的 `df -h` / `du` 输出，因此不能从现有日志精确指出最后占满磁盘的目录。

## 5. 与此前成功 fanchmwrt 构建的差异

此前 `blacklight047/fanchmwrt-ax6` 两次正式构建成功：

| Run | 源码/布局 | 时长 | Runner |
|---|---|---:|---|
| `50069471640` | fanchmwrt 普通 `redmi_ax6` | 约 2 小时 23 分 | `ubuntu-latest` |
| `50148339007` | fanchmwrt `redmi_ax6-stock` | 约 2 小时 26 分 | `ubuntu-24.04` |

旧 workflow 在检出代码前显式执行了磁盘清理：

```bash
sudo rm -rf /usr/share/dotnet /usr/local/lib/android /opt/ghc \
            /opt/hostedtoolcache/CodeQL /usr/local/share/boost
sudo docker image prune -af || true
df -h /
```

当前 VIKINGYFY `WRT-CORE.yml` 只执行 `purge firefox`、`apt full-upgrade`、`autoremove`、`clean`，没有删除 GitHub Runner 预装的 Android、.NET、GHC、CodeQL、Boost 和 Docker 镜像。

配置层面还有一个差异：

```text
# 旧 fanchmwrt 最终 config.buildinfo
# CONFIG_DEVEL is not set
# CONFIG_CCACHE 未成为有效 =y 配置（CCACHE 位于 DEVEL 选项下，defconfig 后未启用）

# 当前 VIKINGYFY TEST 生成配置
CONFIG_DEVEL=y
CONFIG_CCACHE=y
CONFIG_CCACHE_DIR=""
```

当前配置显式启用了 `DEVEL` 和 ccache。ccache 默认位于构建树的 `.ccache`，虽然构建目录被软链到 `/mnt/build_wrt`，但 `/` 仍承载 Runner 预装工具、apt 数据、`/tmp`、`$HOME`、Rust 工具链和 Worker 日志；在缺少失败前磁盘水位输出时，不能断定唯一增长源是 ccache。

包数量和固件体积不是直接证据：

```text
旧 fanchmwrt manifest：332 行；CONFIG_PACKAGE_*=y 约 349 项
当前 VIKINGYFY TEST .config：CONFIG_PACKAGE_*=y 约 307 项
旧 stock factory UBI：29,491,200 字节
```

因此本次更像是 **Runner 可用磁盘/临时构建空间不足**，而不是最终固件镜像本身过大。新基座为 Linux 6.18、qualcommax 新 PPE/NSS 架构，并引入 Rust/BPF host toolchain 处理，构建树和 host 工具占用可能高于旧 6.12 fanchmwrt，但需要下一次加入磁盘监控后才能量化。

## 6. 修复补丁与复验

已实施以下修改：

1. `WRT-CORE.yml` 在检出代码前清理 .NET、Android、GHC、CodeQL、Boost 和无用 Docker 镜像。
2. 初始化时创建独立临时目录并设置 `TMPDIR`；编译前记录 `df`、inode 和 `dl/build_dir/staging_dir/.ccache/tmp` 占用。
3. `Machine Information` 改为 `if: always()` 且 `continue-on-error`，避免编译异常后丢失磁盘现场。
4. `Config/GENERAL.txt` 首次冷构建显式关闭 `CONFIG_DEVEL` 和 `CONFIG_CCACHE`，减少额外开发选项和缓存写入；toolchain/staging 缓存稳定后再评估是否重新开启。

第一次补丁提交 `393c840` 将 `TMPDIR` 设到了 `/mnt/build_wrt/tmp`，但 `/mnt/build_wrt` 同时是 `git clone ./wrt` 的克隆根目录，导致 clone 目标非空。对应 TEST Run `50340620804` 在 Clone Code 阶段失败：

```text
fatal: destination path './wrt' already exists and is not an empty directory.
```

修复提交 `00406ef` 将临时目录改到克隆树外的 `/mnt/wrt-tmp`。

复验结果：

- TEST Run：`50341413789`
- 提交：`00406ef07e5509d5210d64a34e1bfce9f6a091b1`
- 结论：`success`
- Release：`IPQ807X-AX6-STOCK-VIKINGYFY-owrt-26.12.19-00.46.28`
- 本地配置副本：`build-verification-ax6-vikingyfy/TEST-config-50341413789-diskfix.txt`

生成配置仍包含 `redmi_ax6-stock`、BBR、OpenClash + 编译期 core、PPE/QoS、NSS firmware/driver、FullCone、UPnP；同时确认：

```text
# CONFIG_DEVEL is not set
```

`CONFIG_CCACHE` 属于 DEVEL 选项；DEVEL 关闭后配置中不再出现独立的 `CONFIG_CCACHE` 符号，仅保留 `CONFIG_CCACHE_DIR=""`。不能把未出现的 `# CONFIG_CCACHE is not set` 行当作已直接确认。

失败的中间 TEST Runner 诊断显示当前被调度到的系统盘为：

```text
/dev/root  145G  37G  109G  26%  /
```

该容量与第一次正式构建时的 Runner 镜像/规格可能不同；现有证据只能确认第一次任务死于磁盘耗尽，不能把两次运行的底层 VM 规格视为完全一致。TEST 不执行完整编译，因此磁盘补丁是否足以支撑完整固件仍以新的正式 Run 为准。

## 7. 修复后的正式构建与记录丢失

- Run：`50342190076`
- 提交：`00406ef07e5509d5210d64a34e1bfce9f6a091b1`
- 参数：`TEST=false`
- 触发时间：2026-12-19 00:48 左右（北京时间）
- 01:47 左右检查时：磁盘清理、环境初始化、feeds、插件下载、编译前磁盘检查已通过，`Compile Firmware` 仍在运行。

后续记录被上游遗留的 `Auto-Clean` 工作流删除：该 Run 在 Actions 页面变为 404，旧 Release 和 Tag 也被清空。因此本次无法从 GitHub 回收 `50342190076` 的最终结论、日志、manifest 和固件；不能据此判定磁盘补丁已通过完整冷编译验证。

正式构建成功后应下载：

```text
...redmi_ax6-stock-squashfs-factory...ubi
...redmi_ax6-stock-squashfs-sysupgrade...bin
```

刷机前仍需核对 Release 中的 manifest，确认 OpenClash、mihomo 内核打包结果、BBR、PPE/NSS、FullCone 和 UPnP 均在产物内。

## 8. Auto-Clean 遗留工作流事故

2026-12-19 02:05（北京时间），上游遗留的 `Auto-Clean.yml` 被定时触发并成功运行，Run：`50356617436`。该工作流使用：

```yaml
delete_releases: true
releases_keep_latest: 0
delete_tags: true
delete_workflows: true
workflows_keep_day: 0
```

后果：

1. 旧 Release、Tag 和历史 workflow 运行记录被删除。
2. `Auto-Clean` 完成后又触发了上游遗留的多机型工作流：`AIROHA-ALL`、`MTK-ALL`、`OWRT-ALL`、`QCA-ALL`、`QCB-ALL`；这些矩阵构建的目标不是 AX6 stock，不应继续占用 Runner 分钟数。
3. 被取消的无关 Run：
   - `50356679882`：QCA-ALL
   - `50356679811`：AIROHA-ALL
   - `50356679733`：QCB-ALL
   - `50356679686`：MTK-ALL
   - `50356679675`：OWRT-ALL

清理范围：

- 保留：`AX6-STOCK.yml`、`WRT-CORE.yml`、`Config/IPQ807X-AX6-STOCK.txt`、`Config/GENERAL.txt`。
- 删除：上游多机型触发工作流、`Auto-Clean`、`Cache-Clean`、通用 `WRT-TEST`，以及对应非 AX6 设备配置文件。
- 本仓库不再保留定时清理 Release/Tag/工作流记录的逻辑，避免下一次成功固件被自动删除。

## 9. 清理后复验

- 清理提交：`d17aa971a475b77bb15bacbafab0878da458378c`
- TEST Run：`50365802819`
- 参数：`TEST=true`
- 结论：`success`
- Release：`IPQ807X-AX6-STOCK-VIKINGYFY-owrt-26.12.19-02.57.55`
- 本地配置副本：`build-verification-ax6-vikingyfy/TEST-config-50365802819-cleanup.txt`

已核对配置仍只启用一个目标设备：

```text
CONFIG_TARGET_DEVICE_qualcommax_ipq807x_DEVICE_redmi_ax6-stock=y
```

关键包符号仍为 `=y`：

```text
CONFIG_PACKAGE_kmod-tcp-bbr=y
CONFIG_PACKAGE_luci-app-openclash=y
CONFIG_LUCI_APP_OPENCLASH_INCLUDE_CORE=y
CONFIG_PACKAGE_qca-ppe-qos=y
CONFIG_PACKAGE_nss-firmware=y
CONFIG_PACKAGE_kmod-nss-wifi-drv=y
CONFIG_PACKAGE_fullconenat-sonic=y
CONFIG_PACKAGE_luci-app-upnp=y
```

`# CONFIG_DEVEL is not set` 已确认；CCACHE 随 DEVEL 关闭而不再出现独立符号。TEST 不执行完整编译，正式固件仍需以下一次 `TEST=false` Run 的产物和 manifest 为准。

## 10. 清理后正式构建

- 正式 Run：`50369500719`
- 提交：`fbb8a2264f358122dc511aa0bb9615d582fa2bd4`
- 参数：`TEST=false`
- 触发时间：2026-12-19 03:17 左右（北京时间）
- 早期状态：磁盘清理、环境初始化、源码克隆、feeds、Custom Packages、Custom Settings、Rust 工具链已通过；检查时处于 `Download Packages`，`Compile Firmware` 尚未开始。
- 本次仓库已移除 `Auto-Clean`、`Cache-Clean` 和多机型上游工作流；成功后的 Release/Tag 不应再被定时任务删除。
- 结论：`failure`，运行约 1 小时 39 分，失败于 `Compile Firmware`（提交 `luci-app-openclash`）。

### 失败根因：OpenClash Meta core 架构变量被二次展开

失败日志（`build-verification-ax6-vikingyfy/formal-50369500719-failed.log`）中执行到的命令：

```text
if [ -z "ORE_ARCH" ]; then ... ; curl ... "https://raw.githubusercontent.com/vernesong/OpenClash/core/master/meta/clash-ORE_ARCH.tar.gz"
curl: (22) The requested URL returned error: 404
ERROR: package/luci-app-openclash failed to build.
```

上游 `vernesong/OpenClash` dev 分支 `luci-app-openclash/Makefile` 的 `Build/Compile` 使用 `$$CORE_ARCH`。OpenWrt 的 `BuildPackage` 会先 `eval` 一次，再在 recipe 执行时展开一次，`$$CORE_ARCH` 因此变成 `ORE_ARCH`，下载 URL 404。该问题与磁盘无关：本次日志显示 `Disk Usage Before Compile` 通过，编译后 `/dev/root` 仅使用约 8%，`build_dir` 约 13G。

修复：在 `Scripts/Handles.sh` 增加幂等 sed，将未转义的 `$$CORE_ARCH` 改为 `$$$$CORE_ARCH`（已是四个 `$` 时不再改动）：

```bash
sed -i -E 's/(^|[^$])\$\$CORE_ARCH/\1$$$$CORE_ARCH/g' "$PACKAGE_PATH/luci-app-openclash/Makefile"
```

并确认 `https://raw.githubusercontent.com/vernesong/OpenClash/core/master/meta/clash-linux-arm64.tar.gz` 返回 HTTP 200。提交：`e6decc5 fix: patch OpenClash core arch variable expansion`。

## 11. 修复 OpenClash 后的正式构建

- 正式 Run：`50389720170`
- 提交：`e6decc5ce705832fca3871cd579bd5c10d1701c3`
- 参数：`TEST=false`
- 触发时间：2026-12-19 04:00 左右（北京时间）
- 状态：早期检查已通过 Free Disk Space、Checkout、Initialization、Clone、Feeds、Custom Packages、Custom Settings，进入 `Download Packages`；完整编译结果待回收。
