# v1.3.2 — 路线 A+：官方原生指针、Pogo 手势旁路与黑边专用本地光标

发布日期：2026-12-24

这是 iQOO Pad5 Pro 官方 Pogo 键盘盖触控板适配的路线 A+ 正式版，目标是把触控板交回 Moonlight V+ 的官方系统指针路径，只用一个小型 Pogo 手势旁路补齐官方路径缺少的轻点与滚动，并解决黑边和双光标问题。

## 相较 v1.3.1 的最新改动

- **恢复官方原生系统指针路径**：单指移动、物理点击、按住拖动、松键后继续移动重新由官方 V+ 路径处理，不再使用客户端自定义的绝对光标/指针重定位/旧 Pogo overlay 状态机。
- **新增 PogoGestureInjector 手势旁路**：只由它处理单指轻点、双指轻点、双指滚动，注入高分辨率滚轮和左/右键；它不发送光标位置、不绘制光标。
- **解决重复点击风险**：无按键的 tap/scroll 接触流和双指轻点 secondary 流由旁路完整消费，不再同时进入官方路径；带 `BUTTON_PRIMARY` 的物理按键流则完整交回官方。
- **移除 Pogo 的强制本地光标/全窗口 overlay**：Pogo 不再被 HardwareTouchpadDetector 当作强制硬件 overlay 触控板，旧 `HardwareTouchpadHandler` 的 Pogo 分支不再被调用。
- **修复进入上黑边时主机光标下跳约 1cm**：黑边内事件与视频内事件统一按 raw display 坐标减 StreamView 屏幕起点归一。
- **解决 PC 小光标 + 平板大箭头双光标问题**：视频区由主机实际绘制 PC 小光标，本地 Android 大箭头隐藏；只有进入上、下黑边才显示本地大箭头。从黑边任意位置返回视频时本地箭头立即隐藏，主机光标位置继续实时更新。
- **完善文档与架构记录**：新增路线 A+ 架构/接口文档与使用说明，旧 overlay 诊断文档标记为历史记录，正确发布仓库中的累计 patch 同步更新。

## 全部功能

| 操作 | 行为 |
| --- | --- |
| 单指在触控板上移动 | 原生系统指针移动；视频区只显示主机 PC 小光标 |
| 单指轻点 | 左键单击 |
| 双指轻点 | 右键单击 |
| 双指上下滑 | 垂直滚动，滚动时指针保持不动 |
| 物理按键按压 | 左键单击 |
| 物理按键按住并移动 | 左键拖动 / 框选（选中文本、拖动文件或窗口） |
| 物理按键松开后手指不抬、继续移动 | 继续移动指针（同一次接触） |
| 单指移入上/下黑边 | 显示平板本地大箭头；主机 PC 小光标停在画面边缘，不跳入画面 |
| 在上下黑边移动后重新进入视频 | 本地大箭头立即消失，主机光标及时回到正确位置 |

其他行为：

- 滚动使用高分辨率滚轮；横向滚轮也会发送，但部分主机应用不消费，Windows 可用 `Shift + 双指上下滑` 替代。
- 单指左键注入的按下保持时间为 50ms。
- 检测到 vendor Pogo 且启用系统指针模式时，本场串流绕过 local cursor mode；即使“低延迟本地光标”设置为开启，视频区光标仍由主机绘制。
- 捕获否决保持不变：Pogo vendor 设备仍被硬性排除在 pointer capture 之外，避免被捕获后静默。
- “触控板指针速度”不再影响 Pogo A+ 的主机光标速度；指针速度/加速使用主机系统设置。滚动继续使用客户端“滚动速度”。

## 必要设置

连接前在 **Moonlight V+ 触控板** 中确认：

1. “主机指针操作模式”使用 **外接鼠标 / 原生鼠标指针** 类模式（`enableNativeMousePointer=true`）。
2. “输入设置 → 适合远程桌面的鼠标模式”开启（`absoluteMouseMode=true`）。
3. 退出当前串流并重新连接。

本次实测配置：`usesSystemMousePointer=true`、`enableLocalCursorRendering=true`、`enableNativeMousePointer=true`、`optimizeHardwareTouchpad=false`、`absoluteMouseMode=true`。官方 V+ 中“适合远程桌面的鼠标模式”也为开启状态。

## 实现架构

```text
Pogo MotionEvent (source 0x3002)
  └─ TouchInputHandler.handleMotionEvent()
       ├─ PogoGestureInjector.handleMotionEvent()
       │    ├─ true  → 消费该事件（手势旁路）
       │    └─ false → 继续官方分派
       ├─ 旧 HardwareTouchpadHandler / handleScrollOnly / optimize-hardware
       │    对 vendor Pogo 显式跳过
       └─ 官方系统指针路径（usesSystemMousePointer=true）
            ├─ updateMousePosition()  → 主机光标位置（含黑边 raw 坐标归一）
            └─ buttonState 变化        → 左/右/中键（物理按键）
```

事件所有权：

- **手势旁路**拥有无按键的 tap/scroll 接触流，以及从带 secondary 的 `HOVER_EXIT` 开始的双指轻点完整流；直到 `ACTION_UP` 由它消费。它在 `DOWN/MOVE/UP` 上累计位移，达到 6px 后进入滚动，0.7 滚轮单位/像素 × 滚动速度设置注入高分辨率滚轮；轻点在抬起时触发，默认 50ms 后释放。
- **官方路径**拥有 hover 流和带 `BUTTON_PRIMARY` 的物理键流。若物理键在无按键手势开始后才按下，手势旁路从当前事件起结束所有权并交给官方。
- **捕获层**：vendor Pogo 仍由 `AndroidNativePointerCaptureProvider` 硬否决，指纹鼠标（如 `vivo_ts_fp`）被排除。
- **光标呈现**：`CursorModePolicy.shouldUseLocalMode()` 在 vendor Pogo 存在且系统指针开启时返回 false，整场串流不进入 local cursor mode。`CursorServiceManager.restoreDefaultCursor()` 只把视频 StreamView 的 `pointerIcon` 设为透明，parent/background/root 等非视频视图保持默认；于是视频区只剩主机 PC 小光标，上下黑边显示 Android 默认大箭头。回到视频时视图从 StreamView 以外的区域移回，图标隐藏由视图切换完成，主机坐标继续按 A+ 的实时更新发送。
- **黑边坐标**：视频内的 `event.getY()` 是 StreamView 局部坐标；黑边内事件以窗口坐标到达。A+ 对 vendor Pogo 用 `event.rawX/rawY - activeStreamView.getLocationOnScreen()` 计算坐标，再按视频尺寸夹取，修复顶部跳变，底部保持夹到画面底边。
- **设备识别**：`HardwareTouchpadDetector.hasTouchpad()` 只统计 `SOURCE_TOUCHPAD` 的通用硬件触控板；`hasVendorPogoTouchpad()` 单独识别 vendor Pogo，不触发旧 overlay，仅用于选择 A+ host-cursor 呈现。

详细的接口约定、事件表、坐标和边界说明见
[路线 A+ 架构/接口文档](https://github.com/230201/moonlightforiqoopad5prokeyboard/blob/main/docs/POGO_APLUS_ARCHITECTURE.md)；
使用与构建说明见 [IQOO_POGO_TOUCHPAD.md](https://github.com/230201/moonlightforiqoopad5prokeyboard/blob/main/IQOO_POGO_TOUCHPAD.md)。

## 已验证

在 iQOO Pad5 Pro（Android 17，3096×2064）与 Foundation Sunshine（Windows 11 22H2）上逐项验证：

- 单指移动与系统箭头正常；
- 单指轻点左键、双指轻点右键、双指上下滚动正常且滚动时指针保持不动；
- 物理点击、按住拖动、松键后继续移动正常；
- 上、下黑边进出位置正确，进入上黑边不再下跳；
- 视频区停止 3 秒以上不出现平板大箭头；上、下黑边才显示本地大箭头；从黑边任意位置返回视频时大箭头立即消失，PC 小光标位置及时正确；
- 主机侧光标日志验证：上黑边修复前 Y `47 -> 93` 跳变，修复后到达顶部保持 Y=0，横向移动期间只改变 X，回画面后按 2、4、7…连续变化；底部黑边主机 Y 保持 1151，返回画面连续。

## 已知边界

- 外接显示模式与其它机型未在本次验证范围内；该模式不使用本版 Pogo raw 坐标归一化。
- 检测到 vendor Pogo 且系统指针模式开启时，整场串流绕过 local cursor mode（同一会话的其它鼠标输入也会使用主机光标）。这是视频区由主机实际绘制小光标的前提；`enableLocalCursorRendering` 仍供非 Pogo 会话使用。
- 横向滚轮是否生效取决于主机应用/环境；Windows 可用 `Shift + 双指上下滑`。
- 旧 `HardwareTouchpadHandler` 中的 Pogo overlay/vendor 代码作为死代码保留，避免扰动其它通用 `SOURCE_TOUCHPAD` 路径；Pogo 不再走该路径。
- 如果在无按键手势才开始后才按下物理键，手势旁路从当前事件起交还官方；该序列未作为常规用法验证。

## 安装

- 应用包名：`com.limelight.touchpad`（可与官方 V+ 共存）
- 覆盖安装即可，应用数据保留。
- 下载文件：`MoonlightVPlus-touchpad-iqoo.apk`（对应本地文件 `Aplus-final-20261224-hostcursor.apk`）
- 大小：27099360 bytes
- SHA-256：`A7D63899F9CAD7FCC0D5EBC12B786553AD304DDACF33E61BF5A3362BE1980D00`
- 安装包内 `versionName` 为 `12.18-rc7-tp`、`versionCode` 为 `121531019`（沿用 touchpad 构建变体）；GitHub Release 版本为 `v1.3.2`。

## 源码与补丁

- 基座：Moonlight V+ `12.18-rc7` + Jeff114514 fork 的 `feat/hardware-touchpad-local-cursor` 提交 `35215ef`。
- 本仓库 `main` 的累计补丁：`patches/0001-iqoo-pogo-touchpad.patch`（基于 `35215ef`，包含路线 A+ 最终源码）。
- 注意：实际 fork 基线与官方 v12.18.11 tag 并非同一提交；详尽差异和软件著作权申请注意事项见仓库内文档。

本次 Release 对应 `main` 当前的源码补丁与架构文档；随后只在 `main` 增加了本发行说明和 README 的下载入口。
