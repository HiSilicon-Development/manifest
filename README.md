# HiSilicon-Development 源码清单与编译指南

本仓库是 **海思 HiSTB / 国科微 / 晨星 MStar** 机顶盒开源项目（Linux `6.18.y` + Trusted Firmware-A `BL31` + HiVXE FFmpeg `9.1`）的 `repo` 统一同步清单。

> 本工作区仅包含公开开源代码与构建脚本，编译与打包产物仅包含**内核与模块**（不会修改目标机 `/lib/firmware`），也不包含整机刷机包（HiTool / MStarUpgrade）或 Debian rootfs。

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
| `scripts/` | `build` | 内核、自定义 `.deb` 与 FFmpeg 构建脚本（根目录自动链接 `build.sh`） |

---

## 2. 编译与打包命令

### 编译内核与模块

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

### 打包自定义内核 `.deb`（推荐，本地未签名）

```bash
# 为指定机型生成自定义 .deb（--format 支持 deb / tar / all，不修改 /lib/firmware）
python3 scripts/updates.py \
  --kernel-output out/kernel \
  --kernel-source kernel \
  --output out/packages \
  --boards 1006,hg680ka,cm311-5s,cm311-3 \
  --format deb
```

生成的自定义 `.deb` 含板型/分区校验、刷前自动备份、`modules.tar.gz` 安全解压（不删当前运行内核的模块）与 SHA-256 回读校验，拷到盒子后执行 `sudo apt install ./xxx-custom_*.deb` 即可安装；如需传统的 `.tar.gz` 脚本包，可将 `--format` 改为 `tar` 或 `all`。

### 编译 HiVXE FFmpeg 9.1

```bash
./build.sh --target ffmpeg
```

---

## 3. 支持机型与产物对照

编译完成后，单板内核/DTB/模块位于 **`out/kernel/<board>/`**，FFmpeg 产物位于 **`out/ffmpeg/`**，`updates.py --format deb` 产出的自定义 `.deb` 如下：

| `--boards` 参数 | SoC | 支持机型 | 自定义 `.deb` 包名 |
| --- | --- | --- | --- |
| `1001` | Hi3798CV200 | 歌华 DVB-IP1001（MxL214） | `dvbip-kernel-1001-custom_<ver>_arm64.deb` |
| `1002` | Hi3798CV200 | 歌华 DVB-IP1002（MxL214C） | `dvbip-kernel-1002-custom_<ver>_arm64.deb` |
| `1004-mxl214` | Hi3798CV200 | 歌华 DVB-IP1004（四路 MxL214） | `dvbip-kernel-1004-mxl214-custom_<ver>_arm64.deb` |
| `1004-r858` | Hi3798CV200 | 歌华 DVB-IP1004（双路 Hi3130+R858） | `dvbip-kernel-1004-r858-custom_<ver>_arm64.deb` |
| `1006` | Hi3798CV200 | 歌华 DVB-IP1006（MxL214C） | `dvbip-kernel-1006-custom_<ver>_arm64.deb` |
| `hg680ka` | Hi3798MV310 | 烽火 HG680-KA（含 `wlan_mt7668.ko`） | `histb-kernel-hg680ka-custom_<ver>_arm64.deb` |
| `hg680kb` | Hi3798MV310 | 烽火 HG680-KB | `histb-kernel-hg680kb-custom_<ver>_arm64.deb` |
| `cm311-5s` | GK6323V100C | 中国移动 CM311-5S-ZG | `linux-kernel-cm311-5s-custom_<ver>_arm64.deb` |
| `cm311-3` | MSO9385 | 中国移动 CM311-3（YST） | `linux-kernel-cm311-3-custom_<ver>_arm64.deb` |

> 使用 `--boards 1004` 会自动同时生成 `1004-mxl214` 与 `1004-r858` 两个变体的产物。

---

## 4. 文档与发布页

- **平台与机型文档**：[Hi3798CV200](https://github.com/HiSilicon-Development/Hi3798Cv200) · [MSO9385](https://github.com/HiSilicon-Development/MSO9385) · [GK6323V100C](https://github.com/HiSilicon-Development/GK6323V100C) · [HiVXE 2.0](https://github.com/HiSilicon-Development/HiVXE-2.0)
- **官方 APT 软件源（内核/头文件与组件更新）**：[HiSilicon-Development/repo](https://github.com/HiSilicon-Development/repo)（`https://hisilicon-development.github.io/repo`，`dvbip-*` 仅限 DVBIP-1001/1002/1004/1006）
- **首次完整线刷包**：[HiSilicon-Development/firmware Releases](https://github.com/HiSilicon-Development/firmware/releases/latest)
