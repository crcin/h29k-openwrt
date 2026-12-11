# H29K 云编译

给 `ouyangzq/H29KorH69K-OPENWRT` 打的 GitHub Actions 编译流水线。仓库里只有 workflow，源码在跑到时现拉。

## 产物

`h29k-firmware` artifact：

- `daocaoren-rockchip-armv8-hinlink_opc-h29k-squashfs-sysupgrade.img.gz` — 刷机用
- `*.manifest` — 包清单
- `sha256sums`

## 和上游仓库默认镜像的差异

只改了 `.config`，没动仓库里的 dts / 补丁：

| 项 | 上游默认 | 这里 |
|---|---|---|
| LuCI 应用 | 全量 100+ 个 | `DEVTOOLS_SUFFIX=M`，只留 `LUCI_APPS_KEEP`（含 modemd-pro 页面） |
| 模组支持 | 只有 `kmod-usb-serial-option` + `kmod-usb-wdm` | 额外加 `kmod-usb-net-rndis`、`modemd-pro`、`luci-app-modemd-pro` |

`kmod-usb-net-rndis` 是硬需求：FM350-GL 走 RNDIS（`0e8d:7127`），缺它不会出现 `eth1`。

## 固定点

- openwrt 主干：`28cabc6858b8d3e4f0c6b62fce4cf2ab353bd037`（2026-12-11），6 个上游补丁已逐条验证 `git apply --check` 通过
- `ouyangzq/H29KorH69K-OPENWRT` main
- `modem-pro` / `luci-proto-modem-pro` 的两个 pinned commit（与仓库 `.gitmodules` 一致）

## 手工复现补丁顺序

```bash
git clone --depth 1 https://github.com/ouyangzq/H29KorH69K-OPENWRT.git package/daocaoren
# 子模块另拉（.gitmodules 指向同两个仓库）
for f in package/daocaoren/dts/patches/*.patch;          do git apply -p1 "$f"; done
for f in package/daocaoren/openwrt-patches/patches/*.patch; do git apply -p1 "$f"; done
cp package/daocaoren/dts/kernel-patches/*.patch target/linux/rockchip/patches-6.18/
# kernel-patches-disabled/ 里与上游同名的删掉（屏蔽冲突补丁）
```

上游的 `DevTools/build.sh` 没开源，上面这套是按仓库 `ARCHIVE.md` 的表 1/表 2/表 3 复现的。
