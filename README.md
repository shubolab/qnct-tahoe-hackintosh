# QNCT 黑苹果 · macOS Tahoe 26.7.3

在 QNCT 台式机上实测通过的 OpenCore 1.0.8 Release 配置。显示器从主板 DisplayPort 输出，Intel UHD Graphics 630 支持 Metal 3，BCM943602CS 可以扫描并连接 Wi‑Fi。

| 台式机实拍 | 关于本机 |
| :---: | :---: |
| <img src="docs/images/desktop.png" alt="QNCT 台式机和运行中的 Tahoe 桌面" width="420"> | <img src="docs/images/about-this-mac.png" alt="关于本机显示 macOS Tahoe 26.7.3、UHD 630 和 16 GB 内存" width="420"> |

[带图的排障时间线](docs/troubleshooting.md) · [图文安装实录](https://shubolab.github.io/posts/qnct-tahoe-hackintosh/)

## 硬件与实测

| 项目 | 配置与结果 |
| --- | --- |
| 处理器和主板 | Intel QNCT，技嘉 B360M AORUS ELITE |
| 核显 | Intel UHD Graphics 630，1536 MB 动态显存，Metal 3 |
| 显示 | 主板 DP 直连，2560 × 1440，约 60 Hz。HDMI 实测遇到启动黑屏 |
| 无线 | BCM943602CS，SimpleBCM 1.2.1 Release，已连上 Wi‑Fi |
| 系统盘 | 1 TB NVMe，GPT/APFS |
| 系统和引导 | macOS Tahoe 26.7.3（25G342），OpenCore 1.0.8 Release |

## 准备 EFI

1. 复制仓库的 `EFI/` 到自己的工作目录。用 [OpenCore 的 macserial](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8) 或 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 为 `iMac20,1` 生成自己的 SMBIOS，在 `EFI/OC/config.plist` 的 `PlatformInfo → Generic` 填写 `SystemSerialNumber`、`MLB`、`SystemUUID` 和 `ROM`。`ROM` 使用本机 6 字节 MAC 地址，类型为 Data。
2. 从 [SimpleBCM 1.2.1](https://github.com/laobamac/SimpleBCM/releases/tag/v1.2.1) 下载 RELEASE 包，再从 [IntelMausi 1.0.8](https://github.com/acidanthera/IntelMausi/releases/tag/1.0.8) 下载 RELEASE 包，把 `SimpleBCM.kext` 和 `IntelMausi.kext` 放到 `EFI/OC/Kexts/`。从 [OcBinaryData 的固定版本](https://github.com/acidanthera/OcBinaryData/tree/640e7e9240938f2529e725351e1e1150dc3569db/Drivers) 下载 `HfsPlus.efi` 和 `apfs_aligned.efi`，放到 `EFI/OC/Drivers/`。相关配置项已启用。
3. 用 OpenCore 1.0.8 的 `ocvalidate` 检查 `EFI/OC/config.plist`。先用 U 盘启动核对硬件。确认后把 `EFI/` 复制到 NVMe 的 EFI 分区根目录，关机拔掉 U 盘，再用主板启动菜单验证 NVMe 的 UEFI 启动项。

安装介质可按 [Apple 的启动安装器指南](https://support.apple.com/101578) 制作。首次启动推荐单屏直连主板 DP。

## 组件来源

- [OpenCore 1.0.8](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8)、[Lilu 1.7.2](https://github.com/acidanthera/Lilu/releases/tag/1.7.2)、[WhateverGreen 1.7.1](https://github.com/acidanthera/WhateverGreen/releases/tag/1.7.1)、[VirtualSMC 1.3.8](https://github.com/acidanthera/VirtualSMC/releases/tag/1.3.8)、[IntelMausi 1.0.8](https://github.com/acidanthera/IntelMausi/releases/tag/1.0.8)。
- ACPI 表来自 [Dortania 的预编译 SSDT](https://github.com/dortania/Getting-Started-With-ACPI/tree/60029d4fff6d56e210e5f682f6dd6508c4bb3343/extra-files/compiled)。
