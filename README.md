# iQOO Pad5 Pro 键盘盖触控板适配 / Moonlight V+ for iQOO Pad5 Pro Keyboard

让 **iQOO Pad5 Pro（iPA2575）官方 Pogo 键盘盖的触控板**在 **Moonlight V+ + Foundation Sunshine**
串流里正常工作：单指移动光标、双指滚动、单指轻点=左键、双指轻点=右键、物理按压=左键，以及完整的
物理拖动、松键继续和黑边行为。

> 非官方项目。基于 [Moonlight V+](https://github.com/qiin2333/moonlight-vplus)（GPL-3.0）修改，
> 使用独立的 applicationId `com.limelight.touchpad`，不与任何官方发行版冲突。

## 当前状态：路线 A+

本仓库的 `main` 已更新到 **路线 A+**：

- **官方原生系统指针负责**单指移动、物理点击、按住拖动、松键继续和黑边定位；
- `PogoGestureInjector` 只补充官方路径缺少的单指轻点、双指轻点和双指滚动；
- Pogo 不再强迫进入旧的全窗口本地 overlay 光标；
- 进入上黑边时主机光标下跳约 1cm 的问题已修复并通过实机确认。
- 视频区域只显示主机绘制的 PC 小光标；平板本地大箭头只在上、下黑边出现。

> [!IMPORTANT]
> **v1.3.1 之后的路线 A+ 正式版是 [v1.3.2](https://github.com/230201/moonlightforiqoopad5prokeyboard/releases/tag/v1.3.2)（2026-12-24）**。
> 请到 [Releases](https://github.com/230201/moonlightforiqoopad5prokeyboard/releases) 下载
> `MoonlightVPlus-touchpad-iqoo.apk`；`com.limelight.touchpad` 可覆盖安装。旧 v1.3.1 仍是
> 自定义本地 overlay 版本，不再推荐。

## 支持的设备

| 项 | 实测环境 |
| --- | --- |
| 平板 | iQOO Pad5 Pro（iPA2575），Android 17 / OriginOS，3096×2064 |
| 键盘盖触控板 | `pogo_touchpad`，`Sources: TOUCHSCREEN \| MOUSE`（0x3002） |
| 主机 | Foundation Sunshine（Windows 11） |
| 客户端基座 | Moonlight V+ `12.18-rc7` + 分支 `feat/hardware-touchpad-local-cursor`（35215ef） |

> 其它「pogo / 键盘盖触控板 + `TOUCHSCREEN|MOUSE` 设备」理论上按设备名识别，但只在上述机型验证过。

## 必要设置

路线 A+ 依赖客户端里的原生系统指针模式。安装并连接前请打开 **Moonlight V+ 触控板**：

1. 设置 → **输入** → “主机指针操作模式”选择**外接鼠标 / 原生鼠标指针**类模式（`enableNativeMousePointer=true`）。
2. 设置 → **输入** → **输入设置** → 打开 **适合远程桌面的鼠标模式**（`absoluteMouseMode=true`）。
3. 退出当前串流并重新连接，偏好才重新加载。

本次实测配置为 `usesSystemMousePointer=true`、`enableLocalCursorRendering=true`、
`enableNativeMousePointer=true`、`optimizeHardwareTouchpad=false`、`absoluteMouseMode=true`。
官方 V+ 的“适合远程桌面的鼠标模式”也是开启的。若该模式关闭，A+ 的原生指针路径不会工作。

- **“触控板指针速度”滑块不再影响 Pogo A+**。指针速度/加速由主机的系统鼠标设置决定；滚动仍使用客户端
  “滚动速度”。
- 修改设置后需要退出并重新连接串流。

检测到 Pogo 触控板且开启系统指针模式时，这一场串流会绕过客户端 local cursor mode：视频区的 PC 小光标
由主机实际绘制，平板 Android 大箭头在视频区隐藏；进入上、下黑边才显示本地大箭头。停止移动超过 3 秒
不会让本地大箭头重新出现。

## 手势

| 操作 | 结果 |
| --- | --- |
| 单指移动 | 视频区只显示主机 PC 小光标并跟随；平板本地大箭头隐藏 |
| 单指轻点 | 左键单击 |
| 双指轻点 | 右键单击 |
| 双指上下滑 | 垂直滚动 |
| 物理按压 | 左键单击 |
| 物理按压 + 拖动 | 拖动 / 框选（选中文本、拖动文件或窗口） |
| 物理按压后松开并继续移动 | 光标继续跟随（不抬指的同一次接触） |
| 移入上/下黑边 | 这时才显示平板本地大箭头；主机光标停在画面边缘，不跳入画面 |

滚动使用高分辨率滚轮。横向滚轮也由客户端发送，但部分主机应用不消费；必要时可用
**Shift + 双指上下滑**作为横向滚动替代。轻点左键的注入按下时间为 50ms。

## 原理

这块触控板不声明 `SOURCE_TOUCHPAD`，设备 source 恒为 `0x3002`（TOUCHSCREEN|MOUSE），
并且**一旦被 pointer capture 就会完全停止上报**。路线 A+ 保留了对它的捕获硬否决以及指纹鼠标排除，
然后把事件按来源分开：

- **悬停流**（`HOVER_MOVE` + `AXIS_RELATIVE_X/Y`）和带 `BUTTON_PRIMARY` 的物理键接触流交给官方
  系统指针路径；
- **无按键的 tap/scroll 接触流**由 `PogoGestureInjector` 独占消费，分别注入左键、右键和高分辨率滚轮；
  它不发送光标位置，也不绘制光标；
- 黑边内事件以 raw display 坐标减 StreamView 屏幕起点归一到同一个坐标系，修复顶部跳动。
- 光标呈现使用独立的 Pogo host-cursor 策略：本场串流不进入 local cursor mode，视频 StreamView 的
  Android `pointerIcon` 设为透明，而其它视图保持默认，所以本地箭头只在上下黑边出现。从黑边回到视频时
  视图切换立即隐藏本地箭头，主机光标的实时坐标更新不受影响。

上一版用 `AXIS_RELATIVE` 累加位置、发送绝对光标或绘制本地 overlay 的 Pogo 实现仍留在
`HardwareTouchpadHandler` 中，但已不再被 Pogo 调用，也没有在本次路线中继续使用。

详细的事件表、所有权规则、`PogoGestureInjector` 接口、坐标约定与验证边界见
[docs/POGO_APLUS_ARCHITECTURE.md](docs/POGO_APLUS_ARCHITECTURE.md)；使用与构建说明见
[IQOO_POGO_TOUCHPAD.md](IQOO_POGO_TOUCHPAD.md)。

## 从源码构建 A+

```bash
# 1. 取得基座
git clone -b feat/hardware-touchpad-local-cursor https://github.com/Jeff114514/moonlight-vplus.git
cd moonlight-vplus

# 2. 应用本仓库的累计补丁（对应路线 A+ 的最终源码）
git apply /path/to/patches/0001-iqoo-pogo-touchpad.patch

# 3. 依赖：递归初始化子模块（含嵌套）
git submodule update --init --recursive
(cd third-party/pyrowave && git submodule update --init --recursive)
(cd framegen/src/main/cpp/lsfg-vk-android && git submodule update --init --recursive)

# 4. 构建（Gradle 9.4.1 / AGP 9.2.1 / NDK 28.2 / JDK 21）
gradle :app:assembleNonRootTouchpad
# 产物：app/build/outputs/apk/nonRoot/touchpad/app-nonRoot-touchpad.apk
```

补丁基于 `feat/hardware-touchpad-local-cursor` 的 `35215ef`，是累计差异，已包含路线 A+ 与之前所有
Pogo 修改。构建环境细节（额外依赖 `moonlight-audio-haptics`、子模块、常见坑）见
[IQOO_POGO_TOUCHPAD.md](IQOO_POGO_TOUCHPAD.md)。

## 已验证

iQOO Pad5 Pro / Android 17 上经过实机逐项确认：单指移动、单指轻点左键、双指轻点右键、双指垂直滚动、
物理点击、按住拖动、松键继续均正常。修复后进入上黑边不再下跳，在上黑边横向滑动回到画面时位置跟随
正常，下黑边没有回归。视频区停止 3 秒以上只留下主机 PC 小光标；上、下黑边显示平板本地大箭头；从黑边
任意位置返回视频时大箭头立即消失，主机光标出现在正确位置。

已知边界：

- 横向滚轮是否生效取决于主机应用或宿主环境；Windows 上可用 Shift + 双指上下滑。
- “触控板指针速度”仍服务其它输入模式，但不作用于 Pogo A+。
- 外接显示模式与其它机型未在本次验证范围内。
- 检测到 vendor Pogo 且系统指针模式开启时，整场串流会绕过 local cursor mode（同一会话的其它鼠标输入也
  使用主机光标）；这是让视频区由主机实际绘制小光标的前提。
- 如果在无按键手势已经开始后才按下物理键，手势旁路从当前事件起交还官方；该极端序列未作为常规用法验证。
- 旧 `HardwareTouchpadHandler` 的 Pogo overlay/vendor 代码作为死代码保留，以免扰动其它通用触控板路径。

v1.3.1 及更早版本的设计/调参调查记录保留在
[IQOO_POGO_TOUCHPAD_DIAGNOSIS.md](IQOO_POGO_TOUCHPAD_DIAGNOSIS.md)，该文已标记为历史文档。

## 授权与致谢

- 本项目遵循 **GPL-3.0**，见 [LICENSE](LICENSE)。补丁衍生于 [Moonlight V+](https://github.com/qiin2333/moonlight-vplus)
  与 [Moonlight](https://github.com/moonlight-stream/moonlight-android)，同样为 GPL-3.0。
- 触控板事件处理思路参考了 Jeff114514 的 `feat/hardware-touchpad-local-cursor` 实现，
  针对 vivo/iQOO 这类「悬停流 + 触摸流」设备重新实现。
- 主机端推荐配合 [Foundation Sunshine 基地版](https://github.com/AlkaidLab/foundation-sunshine) 使用。

## English

This repository contains the patch and documentation for using the official **iQOO Pad5 Pro Pogo keyboard
touchpad** with Moonlight V+ and Foundation Sunshine. The current branch is **route A+**: the official native
system pointer path again handles one-finger hover movement and physical-button contact streams, while a small
`PogoGestureInjector` only adds one-finger tap (left), two-finger tap (right) and two-finger scroll (high-resolution
wheel packets).

Enable **Remote desktop mouse mode** and the external-mouse / native-mouse mode in the touchpad build, then
reconnect the stream. The app-level touchpad pointer-speed setting no longer affects Pogo on route A+; use the
host system mouse settings for pointer speed. The source patch is cumulative and matches route A+. **v1.3.2**
is the published route A+ APK (`MoonlightVPlus-touchpad-iqoo.apk`). See
[docs/POGO_APLUS_ARCHITECTURE.md](docs/POGO_APLUS_ARCHITECTURE.md) for the event ownership contract and interface
reference.

In route A+ the video region shows only the host-rendered PC cursor: local Android pointer rendering is bypassed
for a Pogo session while the system-pointer mode is enabled. The tablet's large local arrow appears only in the
top and bottom letterbox bars and disappears immediately when returning to the video.

GPL-3.0, unofficial, based on Moonlight V+ 12.18-rc7 (`com.limelight.touchpad`).
