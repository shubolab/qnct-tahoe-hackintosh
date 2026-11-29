# QNCT 安装 macOS Tahoe 26.7.3 的排障时间线

安装发生在 **2026 年 11 月 27 日晚至 28 日凌晨**，下文使用北京时间。时间来自会话、照片和操作日志。现场照片保留当时的画面，标注为「记录图」的图片由相应日志或会话记录整理。

**实测机器**为 Intel QNCT、技嘉 B360M AORUS ELITE、Intel UHD Graphics 630、BCM943602CS、16 GB 内存和 1 TB NVMe。RX 580 已经拆除。最终系统为 **Tahoe 26.7.3（25G342）**，引导为 **OpenCore 1.0.8 Release**。

## 1. 11 月 27 日 17:31–17:52 · 定版本和生成首启 EFI

选择 Tahoe 26.7.3 作为实际安装目标。用 OpCore Simplify 生成 QNCT 首启配置，以旧 EFI 为固件设定参考，按 UHD 630 单核显输出配置，SMBIOS 用 `iMac20,1`。组件用固定版本，`config.plist` 通过对应版本的 `ocvalidate`。从 Apple 取得的 26.6.2 恢复镜像经过验签，用于验证恢复环境。正式安装使用 26.7.3 完整安装器。 [OpCore Simplify](https://github.com/lzhoang2801/OpCore-Simplify) · [OpenCore 1.0.8](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8)

![记录图，首启 EFI 与恢复镜像及实际安装版本](images/troubleshooting/build-efi.svg)

## 2. 18:38–19:51 · U 盘制盘遇到权限错误

获准清空 31.5 GB 的安装 U 盘后，分为 EFI 和安装器卷。第一次从非交互环境执行 `createinstallmedia`，写入 `.IAPhysicalMedia` 标记遇到 `Operation not permitted`。后续改用 Mac 的 Terminal 执行，成功完成制盘，再将 OpenCore 写入单独的 EFI 分区。第一轮验收做了 275 段读回比对和两个分区的文件系统检查。这个结果只证明盘上数据与当时使用的源载荷一致。 [Apple 制作启动安装器](https://support.apple.com/101578)

![记录图，制盘权限错误与 Terminal 制盘结果](images/troubleshooting/create-usb.svg)

## 3. 20:10–20:18 · 首次黑屏与 USB 枚举告警

从 U 盘选 `Install macOS Tahoe` 后，屏幕先走了一段日志，接着提示无信号。备份原 EFI 后，只在诊断配置中加入 WhateverGreen 的 `-igfxvesa`，让安装阶段暂时用基础显示。建议从主板背面的 USB 口直插以减少变量。 [WhateverGreen 核显参数](https://github.com/acidanthera/WhateverGreen#intel-hd-graphics)

![记录图，首次黑屏及写入临时 VESA 配置](images/troubleshooting/vesa-diagnostic.svg)

下一次启动过程停在 `AppleUSBHostPort::createDevice: failed to create device`，随后出现 `persistent enumeration failures`。约一分钟后仍继续打印日志，最后进了安装界面。本次启动里那条错误是暂时的枚举告警，具体是哪个 USB 设备未定位。画面里的 AHCI 端口日志也不能单独用来判断 NVMe 状态。

![现场照片，AppleUSBHostPort 枚举失败后继续启动](images/troubleshooting/usb-verbose.jpg)

## 4. 20:19–20:20 · 将 1 TB NVMe 设为 Tahoe 目标盘

在「磁盘工具 → 显示所有设备」核对 1 TB 内置 NVMe，抹掉原来的 Windows 11，建立 GUID 分区图与 APFS 卷 `hackintosh`。照片拍于抹盘后。后续恢复终端的 `diskutil list` 也确认物理盘的 GPT 与 APFS 容器关系。

![现场照片，磁盘工具显示 hackintosh 为 APFS 卷](images/troubleshooting/disk-utility-apfs.jpg)

## 5. 20:22–21:35 · 安装器提示损坏，修正 SharedSupport

安装器接受目标卷后报 `Installation cannot proceed because the installer is damaged`。检查 Apple 安装包结构后发现，第一次组装时放入 `Contents/SharedSupport/SharedSupport.dmg` 的是提取后的内层镜像。完整安装器要求该位置使用完整、已签名的 Apple 容器。换回 **26.7.3（25G342）** 的 Apple 完整包后，重新挂载 U 盘，读回全部 **18,388,869,343 字节**，SHA-256 与签名原包一致。

![现场照片，安装中止并提示安装器已损坏](images/troubleshooting/installer-damaged.jpg)

![记录图，更换 SharedSupport 后的写入与全量读回](images/troubleshooting/repair-shared-support.svg)

本次 Apple 原包的 SHA-256：

```text
3d9551b7a18c1fa2f86e7002a132ec3db34d7915fa842cb1e890480b51be4ef3
```

## 6. 22:26–22:41 · 第一次重启出现禁止符号

新介质进入安装后，第一次重启从 U 盘进 OpenCore，选内置 NVMe 上的 **`macOS Installer`** 续装，屏幕显示禁止符号。菜单里的 **`Install macOS Tahoe (external)`** 用来进入 U 盘的初始安装环境。这个案例中，选择续装入口是正确的。 [OpenCore 安装流程](https://dortania.github.io/OpenCore-Install-Guide/installation/installation-process.html)

![现场照片，选内置 macOS Installer 后出现禁止符号](images/troubleshooting/prohibitory-symbol.jpg)

保留已写入的内容，从 U 盘进入安装环境的终端检查。内置盘存在 `hackintosh`、`Preboot`、`Recovery` 和 `VM`，`hackintosh` 已有约 20.7 GB 安装数据。挂载目标卷后，能看到 `macOS Install Data` 下的 `BaseSystem.dmg`、`BaseSystem.chunklist`、`UpdateBundle` 等内容。可以据此确认安装已进入续装阶段，具体启动故障仍需看日志和固件状态。

![现场照片，diskutil list 显示内置 NVMe 的 APFS 卷角色](images/troubleshooting/apfs-staging.jpg)

![现场照片，已写入内置盘的 macOS Install Data 文件](images/troubleshooting/staged-install-files.jpg)

## 7. 22:43–23:15 · 开启 DEBUG、检查 BIOS，再进入设置助理

将 OpenCore DEBUG 写到安装 U 盘，保留当时可出画面的 `-igfxvesa`。旧日志中的 UEFI 变量写入 `Invalid Parameter` 是固件方向的线索。核对过的方向包括 UEFI/CSM、Fast Boot、XHCI Hand-off、Internal Graphics 和 DVMT。调整 BIOS 后，`macOS Installer` 越过了禁止符号并显示进度条，随后进入设置助理。会话里没有保存调整前后的 BIOS 值，无法把恢复归因于某一个开关。 [Dortania Coffee Lake 固件设置](https://dortania.github.io/OpenCore-Install-Guide/config.plist/coffee-lake.html#intel-bios-settings)

此时鼠标拖动和界面动画明显卡顿。随着安装完成，接下来需要恢复核显加速，BCM943602CS 的 Wi-Fi 也待单独验证。

![记录图，从 DEBUG 配置到 BIOS 调整、进入设置助理](images/troubleshooting/bios-and-setup.svg)

## 8. 23:33–23:48 · 加速开启后 HDMI 再黑，拆开变量

第一次桌面版切回 OpenCore Release，去掉 `-igfxvesa` 并加载 SimpleBCM 1.2.1。选 `hackintosh` 后，主板 HDMI 再次黑屏。随后保留加速设置，仅暂停 SimpleBCM 注入，读回校验后用主板 **DP** 直连显示器。DP 能直接进桌面。

当时没有继续复测相同配置下的 HDMI，所以实测结论是 **DP 在这套 EFI 下可以工作**。具体 HDMI 映射问题留待之后验证。 [WhateverGreen 的 Intel framebuffer 说明](https://github.com/acidanthera/WhateverGreen/blob/master/Manual/FAQ.IntelHD.en.md)

![记录图，Release 双改动复现黑屏，随后拆开测试](images/troubleshooting/graphics-isolation.svg)

## 9. 23:51 · 用 Metal 报告验证核显加速

在已经进入桌面的台式机上运行 `system_profiler SPDisplaysDataType`。报告显示 **Intel UHD Graphics 630**、**1536 MB 动态显存**、**Metal 3**，DP 正在以 **2560 × 1440、约 60 Hz** 输出。这一步确认了加速和实际显示链路。

![现场照片裁切，终端显示 UHD 630、Metal 3 和 DP 输出](images/troubleshooting/metal-3-dp.png)

## 10. 23:53–23:57 · 只恢复 Wi-Fi 驱动并验证联网

继续用已能启动的 DP 配置，只启用 `SimpleBCM.kext` 1.2.1 RELEASE。U 盘 EFI 的 21 个文件与旧备份读回一致。启动后确认 **BCM943602CS 能连上 Wi-Fi**。本次验收覆盖 Wi-Fi 连接，蓝牙和隔空投送没有单独验证。 [SimpleBCM 1.2.1](https://github.com/laobamac/SimpleBCM/releases/tag/v1.2.1)

![记录图，SimpleBCM 恢复、EFI 读回和实际 Wi-Fi 连接](images/troubleshooting/wifi-reenabled.svg)

## 11. 11 月 27 日 23:57–28 日 00:19 · 把 EFI 迁到 1 TB NVMe

挂载安装 U 盘和内置 NVMe 的 EFI 分区，把 U 盘根目录中的整个 `EFI/` 目录复制到 NVMe 的 EFI 分区。目标目录应能看到 `EFI/BOOT/BOOTx64.efi` 和 `EFI/OC/config.plist`。这一阶段按容量区分磁盘，设备编号以现场的 `diskutil list physical` 为准。后续通过 UU 连接时，远程终端确认机器只有一块 1 TB 物理 NVMe，运行的系统卷为 `hackintosh`。 [OpenCore 迁移到系统盘](https://dortania.github.io/OpenCore-Post-Install/universal/oc2hdd.html)

![记录图，复制 EFI 到 NVMe 与独立启动后的盘符核对](images/troubleshooting/nvme-efi.svg)

## 12. 11 月 28 日 00:55 · 通过 UU 隐藏 OpenCore 菜单

在 UU 远程终端确认默认启动卷后，备份 NVMe 上的旧 `config.plist`，只把 `Misc → Boot → ShowPicker` 改成 `false`。重新挂载 EFI 后读回为 `false`，文件 SHA-256 与已通过 `ocvalidate` 的版本一致。需要叫出 OpenCore 菜单时可在开机阶段按 `Esc` 或 `0`。 [OpenCore 1.0.8 配置文档](https://github.com/acidanthera/OpenCorePkg/blob/1.0.8/Docs/Configuration.tex)

![记录图，默认卷、ShowPicker 与 NVMe EFI 读回结果](images/troubleshooting/showpicker.svg)

## 13. 01:16–01:19 · 无显示器启动时的蜂鸣

拔掉显示器和键盘后，开机时主板蜂鸣。插入 **DP 诱骗器** 后不再报警，现象指向主板开机时的显示器检测。蜂鸣停止已经实测。无键盘、无实体显示器的完整冷启动后，UU 能否自动上线并连进桌面，记录中没有确认结果。 [AMI Aptio 5.x 蜂鸣码](https://www.congatec.com/fileadmin/user_upload/Documents/Others/AMI_Aptio_5.x_Status_Codes_PUB_Rev.2.0_20140410.pdf)

![记录图，DP 诱骗器消除主板开机蜂鸣的反馈](images/troubleshooting/headless.svg)

## 参考

- [本仓库的脱敏 EFI、依赖和硬件说明](../README.md)
- [图文安装实录](https://shubolab.github.io/posts/qnct-tahoe-hackintosh/)
