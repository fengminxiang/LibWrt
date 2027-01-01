# LibWrt 精简固件：JDCloud RE-SS-01 + Open-Box（sing-box + Geo）+ UPnP + Cloudflare Tunnel

本目录是一个可直接推送到 GitHub 仓库的云编译配方。它使用 GitHub Actions 从源码编译 LibWrt，并把第三方构建包 `kiddin9/luci-app-open-box` 编进固件。

> 当前 Windows 会话只负责生成和校验配方，不产出固件二进制。实际固件由 GitHub Actions 的 Linux 构建机编译。

## 1. 目标设备与实测信息

以下信息由只读登录路由器得到：

| 项目 | 值 |
|---|---|
| 型号 | JDCloud RE-SS-01（板级名 `jdcloud,re-ss-01`） |
| 当前系统 | LibWrt 25.12-SNAPSHOT `r39096-edada9f7a9` |
| Target / Subtarget | `qualcommax/ipq60xx` |
| 包架构 | `aarch64_cortex-a53` |
| 内核 | Linux 6.12.122 |
| 内存 | MemTotal 约 415 MB（约 405 MiB） |
| 存储 | `/overlay` 约 923 MB，可用约 837 MB；`/tmp` 约 202 MB |
| 包管理器 | `apk`（apk-tools 3.0.5） |
| 当前代理解 | 已安装 `luci-app-openclash`、`luci-app-passwall` |
| 当前缺失依赖 | `kmod-nft-queue`（Open-Box 需要，旧固件未装） |

## 2. 这个精简版包含什么

构建目标固定为：

```
CONFIG_TARGET_qualcommax=y
CONFIG_TARGET_qualcommax_ipq60xx=y
CONFIG_TARGET_qualcommax_ipq60xx_DEVICE_jdcloud_re-ss-01=y
```

包选择：

- `luci-app-open-box`：Open-Box 面板与 LuCI 兜底页（第三方构建包）
- `sing-box` 内核：由 Open-Box 的 `-kernel.tar.gz` 组件提供
- GeoSite / GeoIP 数据：由 Open-Box 的 `-geo.tar.gz` 组件提供
- 不打包 `mihomo` 内核
- 不包含 OpenClash、PassWall、HomeProxy、`luci-app-sing-box` 等其它代理面板
- `luci-app-upnp` + `miniupnpd-nftables`：UPnP IGD / PCP / NAT-PMP 的 LuCI 页面，使用适配 `firewall4/nftables` 的后端
- `luci-app-cloudflared` + `cloudflared`：Cloudflare Zero Trust Tunnel 的 LuCI 页面和隧道客户端（ImmortalWrt packages 当前版本 `2026.12.2`）
- 保留 LibWrt 该 target 的默认基础包（LuCI、Wi-Fi/NSS 驱动、eMMC 相关工具等），以及 Open-Box 显式依赖：
  `kmod-tun`、`kmod-nft-queue`、`kmod-nft-nat`、`kmod-veth`、`ip-full`、`ca-bundle`、`curl`、`luci-base`

Open-Box 默认面板端口：**3036**。

## 3. 固定版本

配方中固定了以下版本，便于复现：

| 组件 | 版本 / 提交 |
|---|---|
| LibWrt | 分支 `25.12-nss`，提交 `f82a549437f81c710febe33360d85fc03a70df67`（2026-12-30） |
| Open-Box | `v0.1.536` |
| `kiddin9/luci-app-open-box` | 提交 `75af23c217c3bd4b1c1bdd90eeefe9f2866ddab9` |

上游 `v0.1.536` 的 arm64 组件 SHA256 已硬编码在工作流里，构建前会强制校验：

- app：`1dbd5fbb...d100d29`
- kernel：`bf0ac962...aebbe68`
- geo：`09d4bc98...f079ccba`

完整值见 `.github/workflows/build-libwrt-openbox.yml` 的 `env`。

注意：LibWrt 的 feeds 在其 `feeds.conf.default` 中指向 ImmortalWrt/OpenWrt 的 `openwrt-25.12` 分支，因此每次构建时 feeds 会拉取当时的该分支最新提交；只有 LibWrt 主仓库和 Open-Box 相关组件被精确固定。

## 4. 在 GitHub 上编译

1. 新建一个 GitHub 仓库（建议 public；public 仓库的 Actions 分钟数通常不受私有仓库额度限制）。
2. 把本目录里的内容放到仓库根目录，确保最终结构包含：

   ```
   .github/workflows/build-libwrt-openbox.yml
   configs/jdcloud-re-ss-01-openbox-slim.config
   README.md
   ```

3. 推送到 GitHub。
4. 打开仓库的 **Actions** 页面，选择 **Build LibWrt + Open-Box Slim (JDCloud RE-SS-01)**，点击 **Run workflow**。
5. 等待完成。首次从零编译工具链和 NSS 相关包耗时较长（数小时），工作流超时上限设为 355 分钟。下载缓存会通过 `actions/cache` 保存，后续重跑会快一些。
6. 进入本次运行页面，下载 Artifact：`libwrt-jdcloud-re-ss-01-openbox-0.1.536-slim`。

Artifact 内通常包含：

- `libwrt-qualcommax-ipq60xx-jdcloud_re-ss-01-...-sysupgrade.bin`
- `libwrt-qualcommax-ipq60xx-jdcloud_re-ss-01-...-factory.bin`
- `sha256sums`、`FIRMWARE.sha256`
- `build.config`、`final.config`、`BUILD-INFO.txt`

升级现有 LibWrt 时应使用 **sysupgrade.bin**；`factory.bin` 不要随意使用，除非你明确知道该机型的恢复/刷写流程。实际文件名以产物为准。

> 如果 Actions 在编译阶段超时或 runner 磁盘不足，可以重跑利用下载缓存；仍不够时需要使用更长的自托管 runner 或拆分构建。验证实际编译结果前，无法保证免费 runner 一定在 6 小时内完成。

## 5. 刷机前必须做的备份

当前路由器里有 OpenClash 和 PassWall，新固件不会包含它们。刷机前建议备份：

```sh
sysupgrade -b /tmp/libwrt-backup-$(date +%Y%m%d).tar.gz
cp /etc/config/openclash /tmp/ 2>/dev/null
cp /etc/config/passwall /tmp/ 2>/dev/null
```

然后用 `scp` 把备份从 `/tmp` 取回电脑。当前 LAN IP 为 `10.1.1.1`。

刷写：

- 推荐先备份，再通过 LuCI 的 **系统 → 备份/升级 → 刷写新固件** 上传 `...-sysupgrade.bin`。
- 如需保留当前 LAN IP、Wi-Fi 等设置，可在 LuCI 中保留配置。但旧 OpenClash/PassWall 的残留配置可能留在 `/etc/config` 中，不要再去启用它们；若出现异常，重新刷机并选择不保留配置。
- 不保留配置会回到 LibWrt 默认（通常为 `192.168.1.1`，具体以固件为准）。
- 刷机有变砖风险；在未确认产物和备份齐全前不要执行。需要的话可以把编译出的固件校验值和文件名发回来，再一起确认刷写步骤。

## 6. 刷机后的预期检查

```sh
cat /etc/openwrt_release
apk info | grep -E 'luci-app-open-box|luci-app-upnp|miniupnpd-nftables|luci-app-cloudflared|cloudflared|kmod-nft-queue|kmod-tun|kmod-nft-nat|kmod-veth'
ls -lh /opt/open-box/bin
/etc/init.d/openbox-panel status
```

预期：

- `/etc/openwrt_release` 的 target 为 `qualcommax/ipq60xx`，架构 `aarch64_cortex-a53`
- 能看到 `luci-app-open-box`、`kmod-nft-queue` 等包
- 能看到 `luci-app-upnp`、`miniupnpd-nftables`、`luci-app-cloudflared`、`cloudflared`
- `/opt/open-box/bin` 下存在 `openbox-panel` 和 `sing-box`，不存在 `mihomo`
- 首次启动只启用面板，Open-Box 代理内核需要进入面板配置后才会启动
- 面板地址：`http://10.1.1.1:3036`
- LuCI 中应出现 **服务 → Open-Box** 兜底页
- LuCI 中应出现 UPnP 配置页面和 Cloudflared 配置页面；Cloudflared 需要填写 Cloudflare Zero Trust 隧道的 Token 或配置后才会工作

首次打开面板需要设置管理密码。不要把 3036 面板端口暴露到公网。

### UPnP 与 Cloudflare Tunnel 说明

- **UPnP**：用于局域网设备请求路由器自动做端口映射（游戏、P2P、部分联机设备）。会按需开放 WAN 端口，存在一定安全暴露面；不需要时可关闭服务。
- **Cloudflared**：用于把路由器/内网的 Web、SSH 等服务通过 Cloudflare 隧道发布到公网，属于反向隧道，**不是用于日常浏览翻墙的代理客户端**。需要自己的 Cloudflare 账号、域名和 Zero Trust Tunnel Token/配置，并且路由器要能访问 Cloudflare。
- 这两个应用均来自 ImmortalWrt 官方 `luci`/`packages` 的 `openwrt-25.12` 分支，不需要额外第三方源。

## 7. 如何更新 Open-Box 版本

编辑 `.github/workflows/build-libwrt-openbox.yml` 顶部的 `env`：

1. 修改 `OPENBOX_VERSION`；
2. 同时修改 `OPENBOX_APP_SHA256`、`OPENBOX_KERNEL_SHA256`、`OPENBOX_GEO_SHA256` 为对应版本 arm64 资产的 `.sha256` 值；
3. 确认上游 Release 中存在：
   - `open-box-v<版本>-linux-arm64-app.tar.gz`
   - `open-box-v<版本>-linux-arm64-kernel.tar.gz`
   - `open-box-v<版本>-linux-arm64-geo.tar.gz`
4. 如果第三方构建包的 Makefile 结构发生变化，也需要更新 `OPENBOX_WRAPPER_COMMIT`。

## 8. 许可与风险

- Open-Box 自有程序闭源；本配方只是把上游发布的 arm64 预编译组件封装进 OpenWrt 固件，并没有编译 Open-Box 源码。
- 第三方构建包 `kiddin9/luci-app-open-box` 的 Makefile 默认使用 `HASH:=skip`；本工作流额外硬编码并校验了三个 arm64 组件的 SHA256，降低下载被替换的风险。
- 上游 Release 的 Ed25519 签名清单没有在本工作流中验证；如需更高保证，可自行增加验签步骤。
- Open-Box 会接管 DNS、nftables 和 TUN，不要再同时启用 OpenClash、PassWall、HomeProxy、luci-app-sing-box 等代理面板。
