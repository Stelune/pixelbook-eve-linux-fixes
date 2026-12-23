# Arch + Fedora 双系统 GRUB 2.16 引导整理与自动记忆修复

## 背景与遇到的三个问题

### 1. GRUB 2.16 升级后多出一堆 `(EFI BootNext)` 启动项
GRUB `2:2.16-1` 新增了 `/etc/grub.d/31_efi_bootnext` 脚本，重新执行 `grub-mkconfig` 时会自动抓取主板 UEFI NVRAM 里的全部项（如 `Enter Setup`、`UEFI Shell`、`NVMe` 等）并生成 `... (EFI BootNext)` 菜单项。

**关闭方式**：在 `/etc/default/grub` 中追加：
```bash
GRUB_DISABLE_BOOTNEXT=true
```

### 2. 在 Arch 的 GRUB 主菜单中同时展示全部 Arch 与 Fedora 内核版本
Fedora 使用 BLS（Boot Loader Specification），内核条目位于独立 `/boot` 分区的 `/loader/entries/*.conf` 下。虽然 Arch 的 GRUB 2.14+/2.16 已内置 `blsuki.mod`（`blscfg`），但在开启 `GRUB_DEFAULT=saved` + `GRUB_SAVEDEFAULT=true` 时会遇到下面的上游 Bug。

### 3. 上游 GNU GRUB Bug：数字开头的 `machine-id` 导致 Fedora 无法自动记住默认项
反汇编 Arch 上游 GRUB 的 `/boot/grub/x86_64-efi/normal.mod` 可见：
- `blscfg` 使用 BLS 文件名（如 `4868238e...-7.2.15-300.fc45.x86_64`）作为菜单项 `--id`。
- `get_entry_number()` 在匹配 `default="${saved_entry}"` 时直接调用 `grub_strtoul(val, NULL, 0)`，**未检查数字后的尾部字符**。
- 只要 Fedora 的 `machine-id` 以数字 `0–9` 开头（概率高达 10/16 = 62.5%），`grub_strtoul` 就会把前缀数字当成合法菜单序号且不报 `GRUB_ERR_BAD_NUMBER`，跳过按 ID 匹配并因序号越界直接回退到第 0 项。

## 解决方案：`40_fedora` 脚本

使用本目录下的 [`40_fedora`](./40_fedora) 脚本代替直接调用 `blscfg`：

1. 自动以只读方式临时挂载 Fedora 的 `/boot` 分区并解析 `/loader/entries/*.conf`（按版本号倒序排列，`0-rescue` 置底）。
2. 为每个 Fedora 菜单项生成带**字母前缀 `fedora-`** 的 `--id`（例如 `fedora-4868238e...`），彻底规避上游 GRUB `grub_strtoul` Bug。
3. 每个条目自动带上 `savedefault`、`insmod ext2`、对应 UUID 与 `pcie_ports=compat`，与 Arch 条目共享同一套 `GRUB_SAVEDEFAULT=true` 记忆机制。

## 使用方法

1. 查看 Fedora `/boot` 分区的 UUID（ext4 分区）：
   ```bash
   lsblk -f
   ```
2. 编辑 `40_fedora`，将 `FEDORA_BOOT_UUID` 替换为你的 Fedora `/boot` 分区 UUID（若非 Pixelbook 可自行去掉 `EXTRA_KERNEL_OPTS` 中的 `pcie_ports=compat`）。
3. 安装脚本并重新生成 GRUB 配置：
   ```bash
   sudo install -Dm755 40_fedora /etc/grub.d/40_fedora
   echo 'GRUB_DISABLE_BOOTNEXT=true' | sudo tee -a /etc/default/grub
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   ```
4. 检查生成的菜单项：
   ```bash
   grep -E "^[[:space:]]*(menuentry|submenu) " /boot/grub/grub.cfg
   ```

> 注：如果希望保留一条兜底的 Fedora 原始 GRUB 链式引导项，可在 `/etc/grub.d/40_custom` 中添加带字母前缀 ID 的 `menuentry`（注意不要在 `/etc/grub.d/` 下保留带可执行权限的 `.bak` 备份文件，否则也会被 `grub-mkconfig` 加载）。
> 以后 Fedora 安装新内核后，只需在 Arch 下执行一次 `sudo grub-mkconfig -o /boot/grub/grub.cfg` 即可同步菜单。
