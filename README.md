# Google Pixelbook (Eve) Linux Fixes & Configs

本仓库记录并整理了在 **Google Pixelbook 2017 (`Eve`)**（MrChromebox UEFI 固件 + Arch Linux / Fedora 双系统）上遇到并彻底解决的几项典型系统问题与持久化配置方案。

> 电池区间限充与托盘管理工具已拆分为独立仓库：[Stelune/pixelbook-battery-guard](https://github.com/Stelune/pixelbook-battery-guard)

## 目录

| 目录 | 问题与方案 |
| :--- | :--- |
| [wifi-intel-7265/](./wifi-intel-7265/) | Linux 6.16+/7.x 下板载 Intel Wireless 7265 丢网卡（`pciehp: Slot(0): No device found` / Kernel Bug #220705）的根因分析与永久修复 |
| [grub-arch-fedora/](./grub-arch-fedora/) | GRUB 2.16 关闭冗余 `(EFI BootNext)` 启动项 + Arch/Fedora 双系统多内核统一引导脚本（绕过上游 GRUB 数字开头 `machine-id` 无法自动记忆默认项的 Bug） |
| [rime-flypy-fuzzy/](./rime-flypy-fuzzy/) | 雾凇拼音（`rime-ice`）小鹤双拼 `z/c/s` 模糊音持久化补丁（彻底解决软件包更新或重新部署后配置被覆盖的问题） |

## 适用环境参考

- **设备**：Google Pixelbook 2017（代号 `Eve`，Intel Kaby Lake-Y / Sunrise Point-LP PCH）
- **固件**：MrChromebox Full UEFI ROM（`MrChromebox-2509.4`）
- **系统**：Arch Linux（`linux 7.3.x` / `linux-lts` / `linux-zen`）+ Fedora Workstation 双系统
- **桌面 / 输入法**：KDE Plasma (Wayland) + `fcitx5-rime`（雾凇拼音小鹤双拼）

## License

MIT
