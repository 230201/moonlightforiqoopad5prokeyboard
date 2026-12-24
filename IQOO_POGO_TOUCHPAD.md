# iQOO Pad5 Pro 键盘盖触控板（pogo_touchpad）适配与使用说明

本文对应当前 **路线 A+**：把 Pogo 触控板的单指移动、物理点击、拖动、松键继续和黑边行为交回
**官方原生系统指针路径**，仅用一个小型 Pogo 手势旁路补上官方路径缺少的轻点与滚动。

适用于本仓库 `feat/pogo-aplus` 分支（从 `iqoo-pogo-touchpad` 的 `c737275` 开出）。上一版使用自定义本地
overlay 光标的资料已转为历史记录，见文末链接。

## 1. 环境与范围

| 角色 | 实测环境 |
| --- | --- |
| 客户端 | 本仓库的 `com.limelight.touchpad`（应用名「Moonlight V+ 触控板」） |
| 平板 | iQOO Pad5 Pro（iPA2575），3096×2064（3:2），Android 17 / OriginOS |
| 触控板 | 官方 Pogo 键盘盖，设备名 `pogo_touchpad`，source `0x3002`（TOUCHSCREEN \| MOUSE） |
| 主机 | Foundation Sunshine，Windows 11 22H2 |

其它机型、外接显示以及非 Pogo 键盘盖尚未在这一路线下验证。

## 2. 首次使用前的设置

系统指针路径是否生效取决于触控板版客户端里的输入模式。请打开 **Moonlight V+ 触控板**：

1. 打开设置，进入 **输入**。
2. “主机指针操作模式”使用 **外接鼠标 / 原生鼠标指针** 类模式（`enableNativeMousePointer=true`）。
3. 进入 **输入设置**，打开 **适合远程桌面的鼠标模式**（`absoluteMouseMode=true`）。
4. 退出当前串流并重新连接。设置是在创建串流时读取的。

本次实测的配置为：

```text
usesSystemMousePointer=true
enableLocalCursorRendering=true
enableNativeMousePointer=true
optimizeHardwareTouchpad=false
absoluteMouseMode=true
```

官方 V+ 中“适合远程桌面的鼠标模式”也是开启的；请以相同设置比较两边行为。如果这项关闭，
`usesSystemMousePointer` 会变成 false，A+ 的系统指针路径不会工作。

> 注意：“触控板指针速度”滑块不再影响 Pogo A+ 的指针速度。指针快慢由主机的系统鼠标设置决定；
> 滚动仍使用客户端“滚动速度”设置。该滑块和其它输入模式共享，因此仍保留给其它设备使用。

**光标显示：** 检测到 Pogo 触控板并开启系统指针模式时，视频区域只显示主机实际绘制的 PC 小光标；
平板 Android 的本地大箭头被隐藏。只有指针进入上、下黑边时才显示平板本地大箭头。为此本场串流会绕过
客户端 local cursor mode——即使“低延迟本地光标”设置为开启，Pogo 会话仍由主机绘制视频区光标。

## 3. 手势

| 操作 | 结果 |
| --- | --- |
| 单指在触控板上移动 | 视频区只显示主机 PC 小光标并跟随；平板本地大箭头不显示 |
| 单指轻点 | 左键单击 |
| 双指轻点 | 右键单击 |
| 双指上下滑 | 垂直滚动 |
| 物理按键按压 | 左键单击 |
| 物理按键按住并移动 | 左键拖动 / 框选 |
| 松开物理键但手指不抬起、继续移动 | 指针继续移动（仍是同一次接触） |
| 单指移入上/下黑边 | 显示系统箭头；主机光标停在画面边缘，不跳进画面 |

轻点左键的注入按下时间为 50ms。双指轻点由同一接触流中的 `BUTTON_SECONDARY` 状态识别并由
手势旁路发送右键，不会把 secondary 流再交给官方造成第二次右键。

滚动速度在“设置 → 触控板 → 滚动速度”中调整。滚轮注入使用高分辨率滚轮；横向滚轮（X 轴）也会发送，
但部分主机应用不消费它，是否可用取决于应用和主机。

## 4. 黑边与指针位置

视频区内只显示主机 PC 小光标；即使停止移动超过 3 秒，也不会重新出现平板本地大箭头。

进入上/下黑边时，平板自己的系统大箭头才出现；主机 PC 小光标被夹在画面边缘。离开黑边从任意位置重新进入
视频时，本地大箭头立即隐藏，主机光标从边缘连续回到画面内并保持实时位置更新。

此前版本在移入上黑边时会让主机光标向下跳约 1cm。A+ 修复了坐标参考系：视频内事件和黑边内事件现在
都先换算到同一个 StreamView 坐标，再显示/发送。下黑边和重新进入画面的行为一并保持正常。

## 5. 工作原理摘要

- `TouchInputHandler` 先让 `PogoGestureInjector` 有机会消费事件；其余事件继续走官方路径。
- 手势旁路只拥有**无物理键的接触手势**（单指轻点、双指轻点、双指滚动）和双指轻点带有 secondary 的完整流。
  它不发送光标位置、不绘制光标、不保存跨手势的绝对位置。
- 带 `BUTTON_PRIMARY` 的物理键事件流完整放行给官方。按住、移动、松开后继续移动都由官方系统指针路径处理。
- `HardwareTouchpadDetector` 不再把 Pogo 视为需要强制本地 overlay 的硬件触控板，因此不再强迫
  `CursorServiceManager` 进入旧的硬件触控板本地光标分支。
- A+ 另有独立的 Pogo 光标呈现状态：检测到 vendor Pogo 且 `usesSystemMousePointer=true` 时，本场串流不进入
  local cursor mode，视频 StreamView 的 Android `pointerIcon` 设为透明；其它视图保持默认，所以上下黑边继续
  显示系统箭头。它不复用旧的 `hardwareTouchpadPresent` 或 overlay 路径。
- 捕获否决未改：vendor Pogo 仍然被 `AndroidNativePointerCaptureProvider` 硬性排除，不能被 pointer capture 抢走。

完整事件表、所有权规则和接口契约见
[docs/POGO_APLUS_ARCHITECTURE.md](docs/POGO_APLUS_ARCHITECTURE.md)。

## 6. 构建

通用构建环境说明见 [README.md](README.md)。本功能的产物使用 touchpad flavor：

```bash
gradle :app:assembleNonRootTouchpad
# 产物：app/build/outputs/apk/nonRoot/touchpad/app-nonRoot-touchpad.apk
```

本机验证使用 JDK 21、Gradle 9.4.1、Android SDK 36/36.1、NDK 28.2、CMake 3.22.1；需要先按仓库说明初始化
子模块并准备好 `.deps/moonlight-audio-haptics`。构建成功后用本仓库的 touchpad 签名证书安装到平板。
仓库不包含调试用的 `PogoTrace` 日志；正式版本的行为验证记录见架构文档第 5 节。

## 7. 已确认的结果与已知边界

在 iQOO Pad5 Pro / Android 17 上已经过用户实机逐项确认：单指移动、单指轻点左键、双指轻点右键、
双指滚动、物理点击、物理拖动、松键继续、上下黑边均正常；移入上黑边时主机光标约 1cm 的下跳已在
A+ 中修复。此前视频区同时出现主机 PC 小光标和本地大箭头的问题也已修复：视频区只显示主机光标，
停止移动 3 秒以上不会反弹；上/下黑边显示本地大箭头，从黑边任意位置返回视频时箭头立即隐藏且主机
光标位置正确。主机侧指针日志也记录了修复前后的区别。

仍存在的边界：

- 旧 `HardwareTouchpadHandler` 里的 Pogo overlay/vendor 代码作为死代码保留，以避免扰动其它
  通用 `SOURCE_TOUCHPAD` 的路径；Pogo 不会再进入该 handler。
- `hardwareTouchpadPointerSpeedPercent` 和对应 UI 仍供其它路径使用，但不作用于 Pogo A+。
- 外接显示模式没有使用 Pogo raw 坐标归一化，也未在本次验证范围内。
- 检测到 vendor Pogo 且开启系统指针模式时，整场串流会绕过 local cursor mode（包括同一会话的其它鼠标输入）。
  这是让视频区由主机绘制 PC 小光标的前提；`enableLocalCursorRendering` 仍供非 Pogo 会话使用。
- 如果在无按键手势已经开始后才按下物理键，手势旁路会从当前事件起交还官方；该极端序列未作为常规用法验证。
- 横向滚轮仍取决于主机应用是否支持；Windows 的 `Shift + 双指上下滑` 可作为横向滚动替代操作。

上一版的调查与调参记录（速度自适应窗口、overlay 光标、旧绝对定位方案）仅作历史参考：
[IQOO_POGO_TOUCHPAD_DIAGNOSIS.md](IQOO_POGO_TOUCHPAD_DIAGNOSIS.md)。

## 8. 历史版本说明

`v1.3.1` 及更早的版本由客户端自己用 `AXIS_RELATIVE_X/Y` 累计位置并发送绝对光标位置（或绘制本地 overlay
光标）。从路线 A+ 开始，Pogo 单指移动与物理键恢复由 Android 系统指针产生原生事件、由官方 V+ 代码发送给
主机；本仓库不再推荐使用旧 Pogo 手势状态机来处理 Pogo 设备。
