# 无线电池 (Wireless Battery)

无线鼠标、耳机、键盘和手柄的电量，直接显示在 Windows 任务栏上。

![任务栏上的无线电池](docs/screenshot.png)

> **只想直接用？** 从最新 Release 下载 **[WirelessBattery-Setup](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/releases/latest)**，运行并一路点击下一步即可。
>
> **进阶用户**可以下载便携版 zip，使用[命令行选项](#命令行)，或用 `make` / `build.bat` [从源码构建](#构建)。

- **小巧**：约 350 KB 的程序，占用约 2 MB 内存。纯 C++/Win32，无运行库依赖、无后台服务，几秒即可安装完成，无需管理员权限。
- **无需厂商软件**：它直接与设备通信。G HUB、Synapse、iCUE、GG 和 NGenuity 可以完全关闭（继续运行也不冲突）。
- **品牌众多**：罗技、雷蛇、赛睿、海盗船、HyperX、Glorious、PlayStation 和 Xbox 手柄，以及 Windows 能读到电量的任意蓝牙设备，还有内置 [HeadsetControl](https://github.com/Sapd/HeadsetControl) 支持的所有耳机。

## 显示

**任务栏组件（默认）：** 在通知区域旁边显示 `🎧 30%  🖱 93%`，使用 Windows 图标字体绘制。
- **电量低：** 红色数字表示电量不超过 15%。
- **充电中：** 数字旁会显示蓝色 ⚡。
- **休眠中：** 文字变暗表示设备已休眠，显示的是最后已知数值。
- **主题：** 自动跟随浅色/深色模式和 DPI 缩放。

**托盘图标：** 每个设备一个图标，数字绘制在图标内，电量到 15% 时弹出"电量不足"通知。当任务栏是竖直方向或找不到任务栏时，程序会自动切换到此模式。

悬停查看详情，点击打开菜单：所有设备（点击某项可隐藏或显示）、显示模式、*立即刷新*、*随 Windows 启动*和*退出*。电量每 60 秒刷新一次，设备插入或电脑唤醒时立即刷新。

## 支持的设备

| 厂商 | 设备 | 方式 |
|---|---|---|
| **罗技 (Logitech)** | 通过 Unifying、Bolt、Lightspeed 和 Nano 接收器连接的鼠标和键盘（USB 或蓝牙）；G 系列耳机（G533、G535、G633/G635/G733/G933/G935、G PRO/PRO X） | HID++ 1.0 / 2.0 功能发现：统一电池、电量、电压、ADC |
| **雷蛇 (Razer)** | 无线鼠标、键盘和接收器；BlackShark V3 / V3 Pro 耳机 | 雷蛇特性报告协议；耳机信封协议（每 5 分钟查询一次） |
| **赛睿 (SteelSeries)** | Arctis 1/7/7+/9/Pro/Pro Wireless、Arctis Nova 3P/5/7/7X/7P/Pro Wireless、GameBuds；Aerox 3/5/9 Wireless、Prime Wireless、Rival 3 Wireless (Gen 2)、Rival 650、Rival Pro | 厂商 HID 报告 |
| **海盗船 (Corsair)** | Void / Void Pro / Void Elite / HS70 / HS80 无线耳机；Bragi 设备（Virtuoso、Void V2、HS80 MAX、Slipstream 鼠标和键盘） | 厂商 HID 报告，Bragi `GET`（只读） |
| **酷冷至尊 (Cooler Master)** | MM712、MM731（2.4 GHz 接收器或 USB 线缆） | 厂商 HID 状态报告（只读） |
| **HyperX** | Cloud III Wireless、Cloud III S Wireless、Cloud II Wireless (HP、Kingston、DTS)、Cloud II Core Wireless、Cloud Alpha Wireless、Cloud Alpha 2 Wireless、Cloud Flight、Cloud Flight S | 厂商 HID 报告 |
| **Glorious** | Model O / O- / D / D- Wireless、Model O 2 / D 2 PRO | 厂商特性报告 |
| **Hitscan** | Hyperlight X、Hyperlight N | 厂商特性报告（与 Glorious 相同协议） |
| **Kysona / Pulsar / ATK (VXE) / Hitscan** | Kysona M600 / Mercury、Pulsar 与 ATK VXE 无线鼠标（如 VXE X3 Pro、ATK F1 Extreme）、Hitscan Hyperlight | 共享厂商协议，带校验和应答 |
| **ATK 耳机** | ATK N9 Pro | 虚拟串口协议（必须关闭 ATK 桌面软件） |
| **G-Wolves** | Fenrir、Fenrir Pro / Max / Asym、HTX、HTS、HSK、HTR、HT-S2、Lycan、WARG、VUK 及其 8K 接收器 | 按型号使用 Glorious 或 Kysona 协议 |
| **Keychron 鼠标** | M4 及其他使用 2.4 GHz 接收器的 Keychron 鼠标；8K 鼠标（M5 8K、G6 HE 8K 等）通过 TurboLink 8K 接收器 | 来自 Keychron Launcher 的厂商报告 |
| **LAMZU** | Maya X、Maya、Maya M、Tachi、Inca、Paro、Thorn、Atlantis Mini / OG Champion、Orcus（线缆、1K 和 4K/8K 接收器） | 来自 LAMZU Aurora 的厂商特性报告 |
| **Redragon** | 基于 Compx 的无线鼠标：M916 Pro 1K（已测试）、M913 Impact Elite（三模）、G49（接收器或线缆） | Kysona 协议 |
| **AULA** | 使用 2.4 GHz 接收器的 F75 / F87 Pro / F99 无线键盘 | 报告 0x13 帧、命令 0x4A、求和校验（蓝牙和有线模式未测试） |
| **华硕 ROG** | Strix Scope II 96 (RX)、Azoth、Falchion 键盘；Keris、Harpe、Gladius、Chakram、Spatha、Pugio、Strix Impact 鼠标；Omni 接收器 | ROG HID 电量查询 |
| **ZOWIE** | EC1/EC2/EC3-CW 和 DW 系列（U2-DW、S2-DW 等） | 社区整理的只读厂商命令 |
| **雷柏 (Rapoo) VT** | VT3 Max Gen 2（已测试）；其他暴露相同状态接口的 Nordic 54L VT 鼠标；旧款 VT3 Pro（实验性） | `FF00:0002` 上的被动 HID 状态报告 `07`；旧款 `BB` 仅限 VT3 Pro `1215/4415`。支持接收器和 USB 线缆，含充电状态 |
| **Motospeed / Delux / Ajazz** | Motospeed X6、Delux M900 Pro、Ajazz AJ179 系列；3151 接收器上的 AJ159 及其他 AJ 系列鼠标 | 厂商报告（Delux：被动状态广播；AJ 系列：0xF7 状态轮询 + 特性报告 0x05） |
| **Attack Shark 及其他国产品牌** | Rongyuan 接收器（81 种型号：Attack Shark R3、X82 PRO HE、Ajazz 键盘、部分 MSI 等）；Xenta 接收器（Attack Shark X6 / R1、X11、X3 Max、V3 Pro） | Rongyuan 状态报告；Xenta 被动广播 |
| **索尼 (Sony)** | DualShock 4、DualSense、DualSense Edge（USB、蓝牙、无线适配器）；INZONE H9 II 和 H5 耳机 | 输入报告；INZONE 厂商协议 |
| **GameSir** | 2.4 GHz 接收器上的 Nova Lite、Nova 2、Nova 2 Lite；USB 连接的 Nova 2 Lite | 厂商设备信息查询（usage page FF7A） |
| **Xbox** | 通过 Xbox 无线适配器、USB 或蓝牙连接的手柄；插在手柄上的耳机 | Windows.Gaming.Input 电量报告（真实百分比），XInput 兜底 |
| **蓝牙** | 任何在 *设置 → 蓝牙和其他设备* 中显示电量的设备（耳机、头戴式耳机、BLE 鼠标和键盘） | Windows 设备属性 |
| **通用 HID** | 报告标准 HID *Battery Strength* 用法的设备 | HID usage page 0x06 / 0x85 |
| **HeadsetControl** | [它支持的所有耳机](https://github.com/Sapd/HeadsetControl#supported-headsets)（Audeze、Jabra、索尼 INZONE、较新的罗技等） | 内置；运行 `headsetcontrol -o json` |

**已在真实硬件上测试：** Glorious Model O Wireless、HyperX Cloud III Wireless、酷冷至尊 MM712（接收器）、雷柏 VT3 Max Gen 2（接收器 `24AE:1417` 和 USB 线缆 `24AE:4617`；其他雷柏型号未测试，见[雷柏协议说明](docs/rapoo.md)）以及 Redragon M916 Pro 1K（接收器 `3554:F55D`）。
**根据协议文档和其他项目实现、尚未测试：** 其余设备。如果你有这些设备，请通过[提交 issue](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/issues) 反馈是否能用。

## 安装

[![最新版本](https://img.shields.io/github/v/release/krisgfx9/Wireless-Device-Battery-Monitor?label=latest%20version&style=for-the-badge)](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/releases/latest)

1. 从[最新 Release](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/releases/latest) 下载 **`WirelessBattery-Setup-<version>.exe`**。
2. 运行并一路点击下一步。**无需管理员权限**，**无需安装其他任何东西**：没有运行库、没有驱动、没有厂商软件。HeadsetControl 已内置。

安装程序会添加开始菜单项和卸载器（*设置 → 应用*），并可选在登录时启动。不想用安装程序？下载 `WirelessBattery-<version>-portable.zip`，解压到任意位置后运行 `WirelessBattery.exe`。

**注意：**
- **SmartScreen 警告：** 程序未做代码签名，Windows 可能提示"Windows 已保护你的电脑"。点击*更多信息 → 仍要运行*，或自行构建。
- **Windows 11 的托盘图标：** 新托盘图标会进入 `^` 折叠区。可将它拖到任务栏上，或在*设置 → 个性化 → 任务栏 → 其他系统托盘图标*中开启。

## 命令行

```
WirelessBattery.exe --list   # 打印所有设备及电量，然后退出
WirelessBattery.exe --dump   # 打印所有 HID 集合（申请新设备支持时有用）
WirelessBattery.exe --quit   # 关闭正在运行的实例
```

## 构建

需要 [MinGW-w64](https://www.mingw-w64.org/)，例如来自 [MSYS2](https://www.msys2.org/)（`pacman -S mingw-w64-x86_64-gcc make`）。

```
make            # MSYS2 / 任何带 make 的 shell
build.bat       # 普通 cmd，g++ 和 windres 在 PATH 中
```

要构建安装程序和便携版 zip，请安装 [Inno Setup](https://jrsoftware.org/isinfo.php) 并运行
`powershell -File installer\build-installer.ps1 -Version 1.0.0`。它会下载固定版本的
HeadsetControl release 并校验其哈希。GitHub Actions 会自动完成所有这些工作：推送 `v1.0.0`
这样的 tag 即可发布包含安装程序、便携版 zip 和 HeadsetControl 源码（其 GPL 许可证要求）的 release。

单独的 `WirelessBattery.exe` 也能运行。如果它旁边（或 `PATH` 上）没有 `headsetcontrol.exe`，
只是少了一部分耳机的支持。

## 限制

- **仅主显示器：** 任务栏组件位于主显示器的任务栏上。
- **拥挤的任务栏：** 在非常满的 Windows 11 居中任务栏上，应用按钮可能碰到组件。Windows 10 上会自动收窄任务按钮区域。
- **休眠设备：** 休眠中的设备可能不应答，其最后数值会以变暗样式保留。罗技接收器会把休眠设备从链路中移除，因此其最后数值会保留 30 分钟。
- **Keychron 键盘：** 只通过蓝牙报告电量（经由蓝牙支持显示）；2.4 GHz 接收器模式下固件不暴露电量。Keychron 鼠标已支持。
- **雷柏：** 支持的 VT 鼠标主动推送状态，因此一次刷新对每个匹配接口最多可能等待 4 秒。休眠的鼠标可能以变暗的最后读数保留最多 30 分钟。支持 Nordic 54L 报告 `07` 和旧款 VT3 Pro `BB`；CH584 报告 `08`、办公 MT/M 系列鼠标及其他固件协议不在本驱动覆盖范围内。
- **尚未支持：** MSI 无线鼠标和键盘、雷蛇 Kraken / Barracuda 耳机、HyperX Pulsefire 鼠标、Xbox 适配器上的 Xbox 无线耳机：这些设备的电量协议没有公开文档。Xbox 无线耳机可通过蓝牙使用。需要机主提供 USB 抓包（见 CONTRIBUTING.md）才能添加支持。
- **其他设备：** 部分 2.4 GHz 设备使用未公开的协议，暂不支持。想帮忙添加支持请看 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 工作原理

[`src/drivers/`](src/drivers) 中的每个厂商驱动都通过 USB vendor/product ID 识别自己的设备，并且只发送只读的电量查询。未知设备绝不会被写入。通用兜底（HID 电量用法、蓝牙、XInput、HeadsetControl）只查看没有厂商驱动认领的设备。

任务栏组件是 `Shell_TrayWnd` 的分层子窗口，放在 `TrayNotifyWnd` 左侧。Explorer 重启后会重建。

## 致谢

这些协议来自以下项目的研究：

- [HeadsetControl](https://github.com/Sapd/HeadsetControl)：赛睿、海盗船、HyperX 和罗技耳机
- [OpenRazer](https://github.com/openrazer/openrazer)：雷蛇
- [Solaar](https://github.com/pwr-Solaar/Solaar) 及罗技 HID++ 2.0 文档：罗技
- [rivalcfg](https://github.com/flozz/rivalcfg)：赛睿鼠标（Rival Pro 来自其 pull request #294）
- [glorious-indicator](https://github.com/ikajdan/glorious-indicator) 与 [glorious-ctl](https://github.com/louis4craft/glorious-ctl)：Glorious
- Hitscan 网页配置器（[control.hitscan.com](https://control.hitscan.com)）：Hitscan
- Linux `hid-kysona`（Lode Willems）：Kysona、Pulsar 和 ATK
- ATK 网页配置器（[hub.atk.pro](https://hub.atk.pro)）：ATK 鼠标和 N9 Pro 耳机
- G-Wolves 网页驱动（[mouse.xyz](https://mouse.xyz)）：G-Wolves 型号及其协议
- Keychron Launcher（[launcher.keychron.com](https://launcher.keychron.com)）：Keychron 鼠标
- LAMZU Aurora（[lamzu.net](https://www.lamzu.net)）：LAMZU 鼠标
- [redragon-battery-omarchy](https://github.com/EliottV17/redragon-battery-omarchy) 与 [g49-web-control](https://github.com/pingpingjinping/g49-web-control)：Redragon ID
- [peripheral-battery-tray](https://github.com/SteveWang92/peripheral-battery-tray) / [G-Helper](https://github.com/seerge/g-helper)：华硕 ROG
- [zowie-battery](https://github.com/yleshchuk/zowie-battery) 与 [zowie-battery-tray](https://github.com/IgnacioBarb/zowie-battery-tray)：ZOWIE EC-CW 和 DW
- [LGSTrayBattery-MotospeedX6](https://github.com/Jacobz888/LGSTrayBattery-MotospeedX6)、[omarchy-delux-m900](https://github.com/AeonArcHQ/omarchy-delux-m900)、[aj179-linux](https://github.com/Rockeyxx/aj179-linux)：Motospeed、Delux、Ajazz
- OpenRazer PR #2794 与 [omarchy-blackshark-v3](https://github.com/ReedME/omarchy-blackshark-v3)：BlackShark V3
- [HyperXWM](https://github.com/Medprj/HyperXWM)：HyperX Cloud III Wireless
- [HyperHeadset](https://github.com/LennardKittner/HyperHeadset)：HyperX Cloud III S、Cloud II Core、Cloud Flight S
- [BatteryTray](https://github.com/qu1ncky/BatteryTray)：Rongyuan 和 Xenta 接收器（Attack Shark 等）
- [coolermaster-usb-protocol](https://github.com/syntactic-spice/coolermaster-usb-protocol) 与 [MM731-Controller](https://github.com/riVFerd/MM731-Controller)：酷冷至尊 MM712 和 MM731
- [GamesirBatteryTray](https://github.com/WWWyyy452/GamesirBatteryTray) 与 [Gamesir-Nova-2-Lite-Battery-Detection](https://github.com/AJAY0406/Gamesir-Nova-2-Lite-Battery-Detection)：GameSir Nova
- Linux `hid-playstation`：DualShock 4 / DualSense 报告布局

## 许可证

[GNU General Public License v3.0 或更新版本](LICENSE)。你可以使用、修改和再分发本软件，但基于它分发的任何内容都必须以相同许可证发布，并附带源代码。
