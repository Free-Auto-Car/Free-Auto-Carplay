# Free Auto CarPlay

让 Android 4.0 及以上的车机用上 CarPlay：通过外置 USB 蓝牙接收器或车机自带蓝牙连接 iPhone，不需要改装车机，也不需要 root。

> 本项目基于 [DiPlay](https://github.com/shihabal3amri/DiPlay)（Display）与 [XcertPlay](https://github.com/shilapi/xcertplay) 修改而来，自 2026-10-01 起开发，按 [GPL-3.0](LICENSE) 发布。

## 下载

所有版本都在 [Releases](https://github.com/Free-Auto-Car/Free-Auto-Carplay/releases) 页面，最新正式版为 **v1.5.1**。

从 v1.5.0 起安装包含 32 位（`armeabi-v7a`）与 64 位（`arm64-v8a`）；v1.4.9 及更早只有 32 位。适用于 Android 4.0–9 的车机，旧版车机装不上或黑屏时先升级到最新版本再试。

- v1.1.0、v1.2.2 发布时没有保留安装包（GitHub 上标记为 pre-release），仅供版本记录。
- v1.0.2 为内部修复版，Release 附有三个内部构建包。
- v1.3.0 的 Release 另附《使用说明书》PDF（`FreeAuto-1.3.0-manual.pdf`）；v1.4.5 的 Release 另附两个辅助工具 APK（`HotspotDetective.apk`、`USB-probe.apk`）。

## 支持的连接方式

| 方式 | 说明 |
|---|---|
| 外置 USB 蓝牙接收器 | 车机没有可用蓝牙时使用，插上即可；应用内可查看接收器状态并授权 |
| 车机自带蓝牙 | 车机蓝牙可正常配对 iPhone 时使用 |
| 有线 | 通过 USB 连接 iPhone，不依赖蓝牙 |

连接路线由首次引导选定，之后按「外置蓝牙只走接收器、车机蓝牙只走车机蓝牙」执行。

## 特性

- **首次引导**：检测车机能力、选连接方式、配对、视频、声音、麦克风、USB 供电逐项实测，按结果确定配置。
- **连接流程**：点「连接」后留在主界面，画面就绪自动进入 CarPlay；断开后不自动重连。
- **外置蓝牙**：开启后强制占用接收器，拔插后自动恢复，不影响其他应用的默认设置。
- **在线更新**：应用内检查更新，更新包可不经过完整重新安装直接生效；设置、配对、引导进度、首页图片都会保留。
- **方向盘按键学习**：Android 4.x 车机可用。
- **诊断**：日志导出合成单个文件，断电不丢记录；崩溃自动记录。

## 安装

1. 从 [Releases](https://github.com/Free-Auto-Car/Free-Auto-Carplay/releases) 下载对应版本的 APK。
2. 在车机上安装（需要允许「未知来源」）。
3. 首次启动会进入引导，按屏幕提示逐项完成检测。

## 版本

| 版本 | 日期 | 要点 |
|---|---|---|
| v1.0.0 | 2026-10-08 | 首个版本：新连接流程、外置 USB 蓝牙、应用内升级；10-10 重打包加诊断脱敏与崩溃落盘 |
| v1.0.1 | 2026-10-10 | 修复版：诊断脱敏更稳、崩溃记录落盘、热点改名不再改密码 |
| v1.0.2 | 2026-10-10 – 10-12 | 内部修复版（vc52/54/56），未作为正式版本发布 |
| v1.1.0 | 2026-10-12 | 已连接时重新打开直接进入；启动按 USB 判断路线；外观自动；帧率 60 |
| v1.2.0 | 2026-10-13 | 外置蓝牙强制占用接收器并显示状态；有线链路移植；修 Android 4.1–4.4 导航栏遮挡 |
| v1.2.1 | 2026-10-13 | 外置蓝牙开启时不再提示车机蓝牙配对；更新后清除上一版本数据 |
| v1.2.2 | 2026-10-14 | Android 4.x / 5.x 按系统实际版本选接口，修 4.0 弹窗闪退 |
| v1.2.3 | 2026-10-14 | 按探测到的真实 Android 版本运行，避免误用新接口 |
| v1.2.4 | 2026-10-14 | 外置蓝牙保持连接、授权按钮可点；无线未开 CarPlay 时强制打开 |
| v1.2.5 | — | 由另一条工作线发布（vc64），本仓库无对应提交与说明 |
| v1.3.0 | 2026-10-19 | 首次引导向导；设置分六模块；连接路线强制；修 Android 5.1 无线崩溃 |
| v1.3.1 | 2026-10-20 | 黑屏每 5 秒重试；解码扣帧切软解；有线恢复两步；倒车后声音变小 |
| v1.3.2 | 2026-10-21 | 解码停顿不再误判卡死；有线 IPv4 转换；无线每 3 秒重试；日志合并成一个文件 |
| v1.3.3 | 2026-10-22 | 老 iPhone 有线按型号选 USB 模式；供电改声明 500 mA；引导加 USB 供电测试 |
| v1.3.4 | 2026-10-23 – 10-24 | 无线 10 秒未连自动补 IPv6；引导视频/供电测试细化；音频优先级 |
| v1.4.0 | 2026-10-24 | 通话音频模式撤回修复、外部 Wi-Fi 直连、ADB 一键授权、车标尺寸限制（含当晚重封包） |
| v1.4.1 | 2026-10-26 | 启动不再被蓝牙 / USB 系统调用卡住 |
| v1.4.2 | 2026-10-30 | 麦克风检查改为真正录到数据才算通过 |
| v1.4.3 | 2026-11-02 | 车机 Wi-Fi 被关时不再卡在第二步 |
| v1.4.4 | 2026-11-03 | 在线更新（只在车机版） |
| v1.4.5 | 2026-11-04 | 重装后首次无线连接几秒内完成 |
| v1.4.6 | 2026-11-05 | 在线更新：修复误判「签名不一致」 |
| v1.4.7 | 2026-11-10 | 外置蓝牙：支持 Realtek RTL8761BU |
| v1.4.8 | 2026-11-11 | 外置蓝牙与无线：区分非正品 CSR8510 |
| v1.4.9 | 2026-11-17 | 内置热更新外壳 |
| v1.5.0 | 2026-11-27 | 支持 iOS 10 / iOS 12 无线 CarPlay；有线连接安全加强；声音、按键、画面修复。安装本版会清空数据，需重走引导 |
| v1.5.1 | 2026-12-04 | 缩短连接与回连等待；旧版安卓兼容、通话声音、有线 CarPlay 修复；每次连接记录耗时。安装本版会清空数据 |

每个版本的完整更新说明见对应的 Release。

## 已知限制

- v1.4.9 及更早只提供 32 位安装包；v1.5.0 起为 32 位 + 64 位。
- 需要车机允许安装第三方应用，并允许自启动（部分车机会在熄火后清理后台）。
- 无线连接依赖手机与车机在同一 Wi-Fi 下；车机 Wi-Fi 被关闭时只能走外置蓝牙或有线。

## 许可

本项目以 [GPL-3.0](LICENSE) 发布。

- 基于 [DiPlay](https://github.com/shihabal3amri/DiPlay)（本 README 早期写作 Display）与 [XcertPlay](https://github.com/shilapi/xcertplay) 修改而来，两个上游项目的许可证均为 GPL-3.0；上游版权归各自作者所有。
- 本项目在原项目基础上做了 32 位（`armeabi-v7a`）适配、Android 4.0–9 兼容、外置 USB 蓝牙、应用内在线更新与热更新、方向盘按键学习等修改。
- 使用、修改与再分发请遵守 GPL-3.0；再分发二进制时须保留本许可证与上游署名，并按 GPL-3.0 提供对应的完整源码。上游署名与修改说明见 [NOTICE](NOTICE)。

---

## English

Free Auto CarPlay brings CarPlay to Android 4.0+ car head units. It connects to an iPhone over an external USB Bluetooth receiver, the head unit's own Bluetooth, or a USB cable — no head-unit modification and no root required.

- 32-bit (`armeabi-v7a`) and, from v1.5.0, 64-bit (`arm64-v8a`) builds for Android 4.0–9 head units.
- First-run wizard measures the head unit and picks the connection route for you.
- In-app OTA updates that keep settings, pairing and wizard progress.
- Steering-wheel key learning, single-file log export, crash logging.

Download the latest build from [Releases](https://github.com/Free-Auto-Car/Free-Auto-Carplay/releases).

Based on [DiPlay](https://github.com/shihabal3amri/DiPlay) (referred to as Display in earlier versions of this README) and [XcertPlay](https://github.com/shilapi/xcertplay), both licensed under GPL-3.0. Free Auto CarPlay is licensed under [GPL-3.0](LICENSE); upstream copyrights remain with their respective authors.
