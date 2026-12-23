# Pixelbook (Eve) Linux 7.x 下 Intel 7265 无线网卡丢失修复

## 症状

在 Google Pixelbook 2017 (`Eve`, MrChromebox UEFI) 上从 Linux 6.15 升级到 Linux 6.16+ / 7.x 后：

- `lspci` 中完全看不到板载无线网卡 `01:00.0 [8086:095a]`（Intel Dual Band Wireless-AC 7265），蓝牙 USB 侧（`8087:0a2a`）仍可见。
- 内核日志（`journalctl -k -b 0`）出现典型序列：

```text
pci 0000:01:00.0: [8086:095a] type 00 class 0x028000 PCIe Endpoint
...
pcieport 0000:00:1c.0: pciehp: Slot #0 ... HotPlug+ Surprise+ ...
pcieport 0000:00:1c.0: pciehp: Slot(0): Card not present
pcieport 0000:00:1c.0: pciehp: Slot(0): Card present
pcieport 0000:00:1c.0: pciehp: Slot(0): Link Up
pcieport 0000:00:1c.0: pciehp: Slot(0): No device found
```

- 即便在旧内核（如 `6.15.9`）下勉强开机识别，日常使用中也频繁触发 `AER: Correctable error ... [0] RxErr` 导致 `pciehp` 掉卡重连。

## 根因分析

1. **固件误标热插拔**：Pixelbook Eve 的 Intel 7265 无线网卡（`00:1c.0`）和三星 BGA NVMe SSD（`00:1c.4`）均为**主板直接焊接**，全机并无任何可热插拔 PCIe 槽位；但固件将 `00:1c.0` 标记为 `HotPlug+ Surprise+`，导致内核加载 `pciehp` 并在开机瞬间误判 `Card not present` 强行卸载网卡。
2. **ASPM L1 兼容性回归（Kernel Bugzilla #220705 / Intel Sunrise Point-LP PCH Erratum 47）**：Linux 6.16+ 调整 PCIe ASPM L1 子状态配置后，在 Sunrise Point-LP + Intel 7265 上触发链路退出不稳定，导致 `pciehp` 卸载后重新枚举失败（`No device found`）。

## 永久修复方案

### Arch Linux (GRUB)

1. 备份并编辑 `/etc/default/grub`，在 `GRUB_CMDLINE_LINUX_DEFAULT` 中加入 `pcie_ports=compat pcie_aspm=off`：

```bash
GRUB_CMDLINE_LINUX_DEFAULT="loglevel=5 modprobe.blacklist=iTCO_wdt quiet splash pcie_ports=compat pcie_aspm=off"
```

- `pcie_ports=compat`：关闭 PCIe 根端口原生 `pciehp` 热插拔与 AER 服务（Pixelbook 两个 PCIe 端点均为板载焊接，无副作用）。
- `pcie_aspm=off`：规避 Sunrise Point-LP 的 ASPM L1 `RxErr` 物理层误码掉线问题。

2. 重新生成 GRUB 配置并重启：

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

3. （可选）补齐无线法规数据库，避免 `cfg80211: failed to load regulatory.db` 警告影响部分 5 GHz 信道：

```bash
sudo pacman -S wireless-regdb
```

### Fedora (BLS / grubby)

在 Fedora 中同样只需补上 `pcie_ports=compat` 和 `pcie_aspm=off`：

```bash
sudo grubby --update-kernel=ALL --args="pcie_ports=compat pcie_aspm=off"
```

## 验证方法

重启后执行：

```bash
cat /proc/cmdline
lspci -nnk -s 01:00.0
nmcli device status
```

正常应看到：
- `Kernel driver in use: iwlwifi`
- `wlp1s0` 接口正常就绪
- `journalctl -k -b 0 | grep -iE 'pciehp|RxErr'` 无报错
