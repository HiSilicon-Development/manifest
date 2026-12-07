# HiSilicon-Development 源码清单与编译指南

本仓库是 **海思 HiSTB / 国科微 / 晨星 MStar** 机顶盒开源项目（Linux `6.18.y` + Trusted Firmware-A `BL31` + HiVXE FFmpeg `9.1`）的 `repo` 统一同步清单。

> 本工作区仅包含公开开源代码与构建脚本，编译产出的 `update-*.tar.gz` 为**不含闭源运行时固件**的纯开源内核/模块更新包，也不包含整机刷机包（HiTool / MStarUpgrade）或 Debian rootfs。

---

## 1. 环境准备与拉取源码

推荐在 **Debian / Ubuntu (x86_64)** 宿主机上操作：

```bash
# 安装 repo 与基础工具
sudo apt update && sudo apt install -y repo git python3

# 创建工作目录并同步全部仓库
mkdir hisilicon-linux && cd hisilicon-linux
repo init -u https://github.com/HiSilicon-Development/manifest.git -b main
repo sync -j$(nproc)

# 安装交叉编译工具链（Clang/LLD、aarch64-linux-gnu-gcc、u-boot-tools、dtc 等）
./scripts/install-deps.sh
```

同步完成后工作区目录结构如下：

| 目录 | 对应仓库 | 用途 |
| --- | --- | --- |
| `kernel/` | `linux-6.18.y` | 统一 Linux 6.18.y 主线内核源码 |
| `tf-a/` | `trusted-firmware-a` | 上游 TF-A `BL31`（Hi3798CV200 / Hi3798MV310 / GK6323V100C 统一 PSCI 1.1 运行时） |
| `drivers-ext/mt7668/` | `mt7668` | HG680-KA 外部无线驱动源码 |
| `ffmpeg/` | `FFmpeg`（`9.1` 分支） | HiVXE / MSO9385 硬件加速 FFmpeg 9.1 |
| `scripts/` | `build` | 编译与在线更新包打包脚本（根目录自动链接 `build.sh`） |

---

## 2. 编译命令

### 编译内核与在线更新包

```bash
# 编译全部支持机型
./build.sh --target kernel --boards all

# 编译指定机型（支持逗号分隔；1004 可直接按射频变体单选）
./build.sh --target kernel --boards 1004-r858
./build.sh --target kernel --boards 1004-mxl214,1002,hg680ka,cm311-3

# 如需同时编译 1004 两个射频变体（共享一次内核编译）
./build.sh --target kernel --boards 1004

# Hi3798CV200 / Hi3798MV310 / GK6323V100C 默认均使用开源 TF-A BL31；如需回退旧版引导
./build.sh --target kernel --boards 1004-r858,hg680ka,cm311-5s --el3 legacy
```

### 编译 HiVXE FFmpeg 9.1

```bash
./build.sh --target ffmpeg
```

---

## 3. 支持机型与输出产物

编译完成后，单板内核/DTB/模块位于 **`out/kernel/<board>/`**，可直接拷到对应盒子执行 `sudo sh update.sh --check && sudo sh update.sh` 的在线更新包位于 **`out/updates/`**，FFmpeg 产物位于 **`out/ffmpeg/`**：

| `--boards` 参数 | SoC | 支持机型 | 在线更新包（`out/updates/`） |
| --- | --- | --- | --- |
| `1001` | Hi3798CV200 | 歌华 DVB-IP1001（MxL214） | `update-1001-<ver>-<date>.tar.gz` |
| `1002` | Hi3798CV200 | 歌华 DVB-IP1002（MxL214C） | `update-1002-<ver>-<date>.tar.gz` |
| `1004-mxl214` | Hi3798CV200 | 歌华 DVB-IP1004（四路 MxL214） | `update-1004-mxl214-<ver>-<date>.tar.gz` |
| `1004-r858` | Hi3798CV200 | 歌华 DVB-IP1004（双路 Hi3130+R858） | `update-1004-r858-<ver>-<date>.tar.gz` |
| `1006` | Hi3798CV200 | 歌华 DVB-IP1006（MxL214C） | `update-1006-<ver>-<date>.tar.gz` |
| `hg680ka` | Hi3798MV310 | 烽火 HG680-KA（含 `wlan_mt7668.ko`） | `update-hg680ka-<ver>-<date>.tar.gz` |
| `hg680kb` | Hi3798MV310 | 烽火 HG680-KB | `update-hg680kb-<ver>-<date>.tar.gz` |
| `cm311-5s` | GK6323V100C | 中国移动 CM311-5S-ZG（另产出 `bl31.bin` 与 `kernel-bundle.uImage`） | `update-cm311-5s-<ver>-<date>.tar.gz` |
| `cm311-3` | MSO9385 | 中国移动 CM311-3（YST） | `update-cm311-3-<ver>-<date>.tar.gz` |

> 使用 `--boards 1004` 会自动同时生成 `update-1004-mxl214-*.tar.gz` 与 `update-1004-r858-*.tar.gz`。

---

## 4. 文档与发布页

- **平台与机型文档**：[Hi3798CV200](https://github.com/HiSilicon-Development/Hi3798Cv200) · [MSO9385](https://github.com/HiSilicon-Development/MSO9385) · [GK6323V100C](https://github.com/HiSilicon-Development/GK6323V100C) · [HiVXE 2.0](https://github.com/HiSilicon-Development/HiVXE-2.0)
- **成品发布页**：[HiSilicon-Development/firmware Releases](https://github.com/HiSilicon-Development/firmware/releases)
