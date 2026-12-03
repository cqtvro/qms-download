# QMS Audio OS · Official Releases & Downloads

> **[English](#english) | [中文说明](#中文说明)**

---

## English

**QMS Audio OS** is a dedicated, bare-metal **x86_64 Linux audio transport OS** built from the ground up for pure music playback—not a stripped-down desktop distro. Powered by a **pure C zero-copy streaming engine** with direct ALSA `hw:` Bit-Perfect output, it turns any x86_64 mini PC (Intel NUC, 2014 Mac mini, HP T620 thin client, etc.) into a headless, low-jitter audiophile streamer.

👉 **Official English Site & Store**: [https://www.284868.xyz/en](https://www.284868.xyz/en)
👉 **Latest GitHub Releases**: [https://github.com/cqtvro/qms-download/releases/latest](https://github.com/cqtvro/qms-download/releases/latest)
👉 **License Activation Portal**: [https://wx.284868.xyz/qms-auth/](https://wx.284868.xyz/qms-auth/)

### Core Highlights
- **Bit-Perfect Pure C Streaming**: Direct ALSA hardware pass-through (`Native DSD64–DSD512` / `DoP`, `PCM up to 768kHz` on XMOS / `384kHz` on Amanero Combo384) with 1-bit Sigma-Delta fallback compatibility.
- **Direct SACD ISO & CUE Playback**: Memory-sector direct reading for `SACD ISO` and `CUE` sheets, plus `FLAC`, `WAV`, `APE`, `DSF`, `DFF`, `AIFF`, `ALAC/M4A`, and `MP3`.
- **64-bit Floating-Point DSP (Bypassable)**: Millisecond hot-switching between `Bypass` and 5 classic tube harmonic profiles (`300B`, `KT88`, `ECC83`, `2A3`, `EL34`), plus a 10-band Studio IIR EQ (`31.25Hz–16kHz`, `±12dB`) with anti-clipping headroom.
- **Zero-Bloat Headless Architecture**: All UI rendering (PC 3-column console with 1024-pt FFT spectrum, Mobile Web UI / iOS PWA with dual RMS VU meters & vinyl platter) runs in your browser—leaving the audio host completely free of GUI overhead.
- **All-in-One Sources & Casting**: Local USB SSD/HDD plug-and-play, LAN `SMB` / `NFS` auto-discovery, `AirPlay` & `DLNA/UPnP` rendering, one-click **Pure Mode** (frees 200MB+ RAM), USB DAC hot-plugging, anti-pop mute guard, and one-click GitHub OTA updates.

---

### Editions, 72h Trial & Purchase (`x86_64`)

Every ISO includes a **72-hour full-featured free trial** after installation—test it on your own hardware and USB DAC before buying.

| Edition | Kernel | Pricing | Direct Purchase (Creem) |
| :--- | :--- | :--- | :--- |
| **QMS Pro** (Monthly) | Linux `6.6.142-0-lts` | **$4.99 / month** | [Subscribe — $4.99/mo](https://www.creem.io/product/prod_54G3tkvFHM76j4QykZJiZS) |
| **QMS Pro** (Lifetime) | Linux `6.6.142-0-lts` | **$49 lifetime** | [Buy Pro Lifetime — $49](https://www.creem.io/product/prod_6ppnYEPyA7cONUuWqecTJp) |
| **QMS-RT** (Lifetime) | `6.6.142-qms-rt` (`PREEMPT_RT`) | **$149 lifetime** | [Buy RT Lifetime — $149](https://www.creem.io/product/prod_WckGCbzTNhgsg8giQhcpG) |
| **Pro → RT Upgrade** | Upgrade for lifetime Pro owners | **$100** | [Upgrade to RT — $100](https://www.creem.io/product/prod_4rZZ4mcuTJ5RYCwurrUJZg) |

> After purchase, redeem your license code at [https://wx.284868.xyz/qms-auth/](https://wx.284868.xyz/qms-auth/) or directly inside your QMS Web UI. More details: [https://www.284868.xyz/en](https://www.284868.xyz/en)

---

### Latest Downloads (`v7.2.10`)

#### 1. Fresh Install ISO Images (Pure Single-OS)
| Edition | Kernel | Size | Download | Checksum |
| :--- | :--- | :--- | :--- | :--- |
| **QMS-RT** (`PREEMPT_RT`) | `6.6.142-qms-rt` | 532 MiB | [QMS-Audio-RT-v7.2.10-Pure-x86_64.iso](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Audio-RT-v7.2.10-Pure-x86_64.iso) | [.sha256](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Audio-RT-v7.2.10-Pure-x86_64.iso.sha256) |
| **QMS Pro** (`LTS`) | `6.6.142-0-lts` | 597 MiB | [QMS-Audio-PRO-v7.2.10-Pure-x86_64.iso](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Audio-PRO-v7.2.10-Pure-x86_64.iso) | [.sha256](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Audio-PRO-v7.2.10-Pure-x86_64.iso.sha256) |

#### 2. Lite OTA Upgrade Packages (`v7.1.0+`)
| Package | Size | Download | Checksum |
| :--- | :--- | :--- | :--- |
| **QMS-RT Lite OTA** | 9.09 MB | [QMS-Upgrade-v7.2.10-Lite-RT.qpkg](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Upgrade-v7.2.10-Lite-RT.qpkg) | [.sha256](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Upgrade-v7.2.10-Lite-RT.qpkg.sha256) |
| **QMS Pro Lite OTA** | 6.40 MB | [QMS-Upgrade-v7.2.10-Lite-PRO.qpkg](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Upgrade-v7.2.10-Lite-PRO.qpkg) | [.sha256](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Upgrade-v7.2.10-Lite-PRO.qpkg.sha256) |

### Quick Start
1. Flash the `.iso` to a USB drive using **balenaEtcher** or **Rufus** (**DD Image mode**).
2. Disable **Secure Boot** in BIOS/UEFI and boot from the USB drive.
3. Open the IP address shown on your screen in any browser on the same LAN, then click **Install to Internal Disk** in the Web UI (remove the USB drive and reboot once complete).
4. Future updates can be installed directly via **Settings → Firmware Update → Online OTA** in the Web UI.

---

## 中文说明

**七木发烧数播操作系统（QMS Audio OS）** 是一款专为纯音乐聆听打造的 x86_64 专用声学操作系统（非通用桌面系统修改版）。底层采用纯 C 语言 Zero-Copy 推流引擎与 Bit-Perfect 硬件直通架构，全面释放 Hi-Fi 解码器潜能。

> **仓库说明**：本公开仓库仅用于托管 QMS Audio OS 官方正式发布的 **安装镜像（`.iso`）**、**系统升级包（`.qpkg`）** 与 **SHA-256 校验文件**。前往下载页面 👉 [**GitHub Releases**](https://github.com/cqtvro/qms-download/releases/latest)

### 核心技术特性
- **Bit-Perfect 源码直出**：纯 C 推流直通 ALSA 硬件层，原生支持 `Native DSD64 ~ DSD512` / `DoP DSD` 与最高 `PCM 768kHz`（XMOS）/ `384kHz`（Amanero Combo384），内置 1-bit Sigma-Delta 硬件兼容性降采样。
- **SACD ISO / CUE 原盘直解**：内存扇区级直读 `SACD ISO` 与 `CUE` 整轨虚拟分轨，支持 `FLAC`、`WAV`、`APE`、`DSF`、`DFF`、`AIFF`、`ALAC/M4A`、`MP3`，并原生融合中文 XML 元数据与专辑封面。
- **6 档经典名胆调音 & 10 段录音室 EQ**：支持 `Bypass` 直通与 `300B`、`KT88`、`ECC83`、`2A3`、`EL34` 偶次谐波毫秒热切换；配备 64-bit 浮点 IIR `10 段 EQ`（`31.25Hz ~ 16kHz`，`-12.0dB ~ +12.0dB`）与智能防削波余量控制。
- **双端视觉控台与 4 款美学主题**：提供黑曜石、黑胡桃、暖橡木、银拉丝四套界面风格；兼备 PC 专业三栏控台（1024 点实时 FFT 频谱）与手机触控端（麦景图双通道 RMS 电平表与黑胶交互）。
- **全场景音源融合与双向投流**：支持本地盘/移动硬盘即插即扫、局域网 `SMB` / `NFS` 自动发现挂载与拖拽传歌、云盘直出、网易云无损直通、`AirPlay` / `DLNA` 双向投流，以及「音乐播不停」无感续航。
- **发烧纯净模式 & 安全可靠架构**：支持一键切换至发烧极简纯净模式（释放 `200MB+` 内存）、USB DAC 热插拔自动识别、硬件防爆音开机静音守护，以及纯净单系统直装、GitHub 一键在线 OTA 升级与 A/B 双槽位保护。

### 最新版本直链下载（`v7.2.10`）

#### 1. 全新装机 ISO 镜像（Pure Single-OS）
| 版本 | 内核 | 大小 | 下载地址 | SHA-256 校验 |
| :--- | :--- | :--- | :--- | :--- |
| **QMS-RT 纯血实时版** | `6.6.142-qms-rt` (`PREEMPT_RT`) | 532 MiB | [QMS-Audio-RT-v7.2.10-Pure-x86_64.iso](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Audio-RT-v7.2.10-Pure-x86_64.iso) | [.sha256](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Audio-RT-v7.2.10-Pure-x86_64.iso.sha256) |
| **QMS Pro 商业标准版** | `6.6.142-0-lts` (`LTS`) | 597 MiB | [QMS-Audio-PRO-v7.2.10-Pure-x86_64.iso](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Audio-PRO-v7.2.10-Pure-x86_64.iso) | [.sha256](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Audio-PRO-v7.2.10-Pure-x86_64.iso.sha256) |

#### 2. 轻量在线 OTA 升级包（`v7.1.0+`）
| 版本 / 适用范围 | 大小 | 下载地址 | SHA-256 校验 |
| :--- | :--- | :--- | :--- |
| **RT 轻量 OTA 包**（`v7.1.0+`） | 9.09 MB | [QMS-Upgrade-v7.2.10-Lite-RT.qpkg](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Upgrade-v7.2.10-Lite-RT.qpkg) | [.sha256](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Upgrade-v7.2.10-Lite-RT.qpkg.sha256) |
| **PRO 轻量 OTA 包**（`v7.1.0+`） | 6.40 MB | [QMS-Upgrade-v7.2.10-Lite-PRO.qpkg](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Upgrade-v7.2.10-Lite-PRO.qpkg) | [.sha256](https://github.com/cqtvro/qms-download/releases/download/v7.2.10/QMS-Upgrade-v7.2.10-Lite-PRO.qpkg.sha256) |

### 官方入口
- 🌐 **官方网站（中文）**：[https://www.284868.xyz](https://www.284868.xyz)
- 🌍 **Official English Store & Pricing**：[https://www.284868.xyz/en](https://www.284868.xyz/en)
- 🔐 **自助兑换 / 授权与升级中心**：[https://wx.284868.xyz/qms-auth/](https://wx.284868.xyz/qms-auth/)
- 📦 **官方安装包下载列表**：[https://github.com/cqtvro/qms-download/releases](https://github.com/cqtvro/qms-download/releases)

---

Copyright © 2026 QMS Audio OS (七木发烧数播团队). All rights reserved.
