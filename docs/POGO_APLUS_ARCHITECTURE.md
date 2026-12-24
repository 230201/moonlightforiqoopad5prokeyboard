# Pogo 触控板路线 A+：架构、事件所有权与接口

本文对应 `feat/pogo-aplus` 分支，记录 iQOO Pad5 Pro Pogo 键盘盖触控板恢复**官方原生系统指针路径**后的
事件路由、手势旁路接口、坐标约定与验证边界。面向维护者和后续改动的贡献者；面向使用者的操作说明见
[IQOO_POGO_TOUCHPAD.md](../IQOO_POGO_TOUCHPAD.md)。

## 1. 目标与不变量

Pogo A+ 只解决两个问题：

1. 让官方已有的系统指针路径重新处理 Pogo 的**悬停移动**和**带物理键的接触流**；
2. 用最小的 Pogo 专用旁路补齐官方路径没有合成的三种接触手势：
   **单指轻点 → 左键**、**双指轻点 → 右键**、**双指滚动 → 高分辨率滚轮**。

必须保持的不变量：

- **指针位置只来自官方路径**。`PogoGestureInjector` 不调用 `sendMousePosition`，不维护左键移动光标时的位置，
  也不绘制 overlay。
- **带 `BUTTON_PRIMARY` 的物理键流完整交给官方**。物理点击、按住拖动、松键后继续移动不再由 Pogo 状态机模拟。
- **不重复点击**。手势层消费掉整个接触流后，官方不会同时看到 secondary button 或同一串接触位移。
- **捕获否决保持不变**。Pogo 设备仍被 `AndroidNativePointerCaptureProvider.hasCaptureCompatibleInputDevice()`
  硬否决；本路线没有修改捕获 provider。
- **其它输入路径不变**。通用 `SOURCE_TOUCHPAD` 的上述 provider 与 `HardwareTouchpadHandler` 路径保持原有行为。

## 2. 事件流总览

入口是 `TouchInputHandler.handleMotionEvent(view, event)`：

```text
MotionEvent (source 0x3002, device name 含 pogo/touchpad 等)
  │
  ├─ hasStylusTool ──────────────→ trySendPenEvent（未改动）
  │
  ├─ isVendorPogoEvent
  │      └─ PogoGestureInjector.handleMotionEvent(event, game.conn)
  │             ├─ true  → return true（事件归手势层所有）
  │             └─ false → 继续交给既有分派
  │
  ├─ 旧 HardwareTouchpadHandler / handleScrollOnly / optimize-hardware
  │      对 vendor Pogo 均显式跳过（仍服务其它触控板）
  │
  └─ usesSystemMousePointer && SOURCE_CLASS_POINTER && isActualMouse
         ├─ updateMousePosition(view, event)       # 原生系统指针/主机光标
         └─ buttonState 变化 → left/right/middle  # 物理按键
```

`isVendorPogoEvent` 由 `NonRootTouchpadHandler.isVendorTouchpadEvent(event)` 判定：设备名为 Pogo 类键盘盖触控板，
source 为 `SOURCE_TOUCHSCREEN or SOURCE_MOUSE`（`0x3002`）。

`HardwareTouchpadDetector.hasTouchpad()` 不再把 vendor Pogo 计入需要强制本地 overlay 的硬件触控板；
`CursorServiceManager.setHardwareTouchpadPresent(true)` 因此不会因 Pogo 被调用。正常系统指针的显示与否由
`CursorServiceManager` 的 A+ 光标呈现策略决定；另外由 `hasVendorPogoTouchpad()` 单独提供 vendor Pogo 存在信号，
不复用旧的 `hardwareTouchpadPresent`/overlay 路径。

## 3. 事件所有权

### 3.1 实测事件序列

下表来自 iQOO Pad5 Pro / Android 17 的 Phase 0 诊断日志（`source=0x3002`，`toolType=FINGER`，`pointerCount=1`）：

| 用户动作 | 应用层事件序列 |
|---|---|
| hover 移动 | `HOVER_ENTER(btn=0)` → `HOVER_MOVE(btn=0，AXIS_RELATIVE_X/Y 有值)` ×N → `HOVER_EXIT` |
| 单指轻点 | `HOVER_EXIT(btn=0)` → `DOWN(btn=0)` → `UP(btn=0)` → `HOVER_ENTER` |
| 双指轻点 | `HOVER_EXIT(btn=0x2)` → `DOWN(btn=0x2)` → `BUTTON_PRESS(btn=0x2)` → `BUTTON_RELEASE(btn=0)` → `UP(btn=0)` → `HOVER_ENTER` |
| 双指滚动 | `HOVER_EXIT(cls=3,btn=0)` → `DOWN(cls=3,btn=0)` → `MOVE(cls=3,btn=0)` ×N → `UP(btn=0)` → `HOVER_ENTER` |
| 物理键点击 | `HOVER_EXIT(btn=0x1)` → `DOWN(btn=0x1)` → `BUTTON_PRESS(btn=0x1)` → `BUTTON_RELEASE(btn=0)` → `UP` → `HOVER_ENTER` |
| 物理键拖动 / 松键继续 | 同上，期间持续收到 `MOVE(btn=0x1)`；松键后同一接触流继续到 `UP(btn=0)` |

`cls=3` 是 `CLASSIFICATION_TWO_FINGER_SWIPE`。Pogo 的滚动接触流并不带可依赖的
`AXIS_GESTURE_SCROLL_*_DISTANCE`，所以官方 `handleSystemTouchpadScroll()` 不负责 Pogo 的滚动注入；
Pogo 由手势层对 `MOVE` 的坐标差分自行换算滚轮。

### 3.2 所有权决策

`PogoGestureInjector` 只维护“当前是否拥有一整个接触手势”的布尔状态 `ownsGesture`，以及右键按下、
是否已注入点击、是否进入滚动等子状态。没有跨手势缓存的光标位置。

未拥有手势时：

| 当前事件 | 处理 |
|---|---|
| `HOVER_ENTER` / `HOVER_MOVE` / `HOVER_EXIT` 且 btn 不含 secondary、不含 primary | 放行给官方（悬停移动） |
| `HOVER_EXIT` 且 `BUTTON_SECONDARY` 置位、`BUTTON_PRIMARY` 未置位 | 开始拥有手势；注入右键按下 |
| `ACTION_DOWN` / `ACTION_POINTER_DOWN` 且不含 `BUTTON_PRIMARY` | 开始拥有手势；启动接触分类器 |
| 含 `BUTTON_PRIMARY` 的接触/按钮事件 | 放行给官方（物理点击、拖动、松键继续） |
| 其它事件 | 放行，不改变 Pogo 手势层状态 |

拥有一整个手势期间，**所有事件都由手势层消费**直到 `ACTION_UP`（或 `ACTION_CANCEL`）：

- `buttonState` 的 secondary 位从无到有 → 发送右键按下，并置 `rightTapInjected`；
- secondary 位从有到无 → 发送右键释放；
- `ACTION_DOWN` 重置滚动距离、滚轮累加器并调用 `HardwareTouchpadMotionClassifier.down()`；
- `ACTION_MOVE` 用 `PointerDeltaTracker` 得到本次位移；累计接触距离达到 `6px` 后进入滚动，之后每个位移经
  `TouchpadScrollScaler` 注入高分辨率滚轮。滚动中的手势不会在抬起时再产生左键；
- `ACTION_UP`：若既未滚动、也不包含右键 tap，则按接触分类器结果注入左键或右键；
- `ACTION_CANCEL` / `TouchInputHandler.cancelNonRootTouchpad()` → 调用 `cancel()` 释放所有注入按钮并清掉延迟抬起。

拥有手势期间若出现 `BUTTON_PRIMARY`，说明用户在接触开始后才按下物理键：手势层在当前事件立即结束所有权并
放行，此后官方接管物理键与指针流。物理键在接触前就已按下（常规路径）时，手势层从一开始就不会拥有该接触流。
若拥有期间出现 `HOVER_ENTER` / `HOVER_MOVE`（正常接触手势不应出现），同样结束所有权并放行，防止异常序列卡住。

### 3.3 为什么不是把全部 Pogo 事件直接放给官方再旁路注入

Phase 0 日志显示：

- 双指轻点的 `BUTTON_SECONDARY` 出现在 `HOVER_EXIT`、`DOWN`、`BUTTON_PRESS`。如果全部放行，官方原生路径也会
  处理这个 secondary 流，和手势层注入的右键重复。
- 单指轻点和滚动的无按键接触流，在官方系统指针路径中会按接触坐标调用 `updateMousePosition()`，造成主机光标
  与原生系统指针的额外跳动/漂移。

因此最终采用**消费式所有权**：tap/scroll 的接触流不进入官方路径；hover 与物理键流则完整进入官方路径。

## 4. 接口参考

### 4.1 `PogoGestureInjector`

路径：`app/src/main/java/com/limelight/binding/input/touchpad/PogoGestureInjector.kt`

```kotlin
internal class PogoGestureInjector(private val game: Game) {
    fun handleMotionEvent(event: MotionEvent, conn: NvConnection?): Boolean
    fun cancel(conn: NvConnection?)
}
```

契约：

- `handleMotionEvent(event, conn)`：只应传入 `isVendorPogoEvent(event) == true` 的事件。返回 `true` 表示
  “事件已被手势层消费，调用方必须直接返回、不得继续走官方分派”；返回 `false` 表示“事件仍归官方路径处理”。
  对非 vendor 事件直接返回 `false`。
- `conn == null` 时不发送任何按钮/滚轮，但仍维持所有权状态，以便连接恢复和取消时状态一致。正常串流中
  `conn` 为当前 `NvConnection`。
- `cancel(conn)`：立即取消当前拥有的手势，移除待执行的左键松开回调，向当前连接释放所有已按下的注入按钮。
  用于 `TouchInputHandler.cancelNonRootTouchpad()`（例如串流停止、输入取消）。
- 注入按钮使用 `MouseButtonPacket.BUTTON_LEFT` / `BUTTON_RIGHT` 与 `NvConnection.sendMouseButtonDown/Up`；
  滚轮使用 `sendMouseHighResScroll` / `sendMouseHighResHScroll`。
- 所有按钮/滚轮发送都在 `TouchInputHandler` 的调用线程（主线程）执行；左键按住时间由主线程
  `Handler(Looper.getMainLooper())` 的延迟回调控制，默认 `TAP_HOLD_MS = 50` ms。
- 该接口不接收也不转发 `View`，因此不可能修改光标位置或指针图标。

内部关键常量：

| 常量 | 值 | 用途 |
|---|---:|---|
| `TAP_HOLD_MS` | 50 ms | 注入左键的按下保持时间；到点后自动释放 |
| `VENDOR_SCROLL_UNITS_PER_PX` | 0.7 | 每个接触像素对应的滚轮单位（再乘滚动速度设置） |
| `VENDOR_SCROLL_DEAD_ZONE_PX` | 6 px | 小于此累计位移仍按 tap 处理 |

滚动速度取 `game.touchpadInputSettings.values.scrollSpeed.coerceIn(1, 500) / 100f`。滚动注入同时保留 X/Y 两个
方向（X 使用与旧 Pogo 实现一致的负号约定）；横向滚轮是否被某个主机应用消费，仍取决于该应用和主机。

### 4.2 `TouchInputHandler` 集成点

路径：`app/src/main/java/com/limelight/TouchInputHandler.kt`

- 字段：`private val pogoGestureInjector = PogoGestureInjector(game)`。
- `handleMotionEvent(view, event)`：计算 `isVendorPogoEvent` 后，若不是 stylus，则先调用
  `pogoGestureInjector.handleMotionEvent(event, game.conn)`；返回 `true` 时直接 `return true`。
- 旧 `HardwareTouchpadHandler.handleMotionEvent`、`hardwareTouchpadHandler.handleScrollOnly` 与
  `hardwareTouchpadGesture.dispatch` 的 vendor Pogo 条件已加 `!isVendorPogoEvent`，避免旧 overlay/本地光标
  状态机再处理 Pogo。非 Pogo 的 `isHardwareTouchpadEvent` 路径保持不变。
- `cancelNonRootTouchpad()` 增加 `pogoGestureInjector.cancel(game.conn)`。
- `updateMousePosition(view, event)`：对 vendor Pogo 且非外接显示的活动，使用
  `event.rawX - activeStreamView.getLocationOnScreen()[0]`、`event.rawY - getLocationOnScreen()[1]` 作为
  StreamView 局部坐标，再按视频尺寸夹取。其它路径维持原有 `event.getX()/getY()` 逻辑。

#### 黑边坐标约定

Pogo 在视频区域内的事件是 StreamView 局部坐标；经过上/下黑边时，事件由 Activity 的
`onGenericMotionEvent()` 交付，`getY()` 仍是窗口坐标。`getMotionEventTargetView()` 返回的是 active
StreamView，而 `getLocationOnScreen()` 给出的上偏移是 `161px`（本机 3096×2064 全屏时）。旧逻辑直接用
`getY()` 会把顶部黑边内的窗口 Y（0–161）当作视频内坐标发送，主机光标因此向下跳约一厘米；底部因
`coerceIn(0, height)` 恰好被夹到底边而不明显。改用 raw display 坐标减视图屏幕起点后，顶部黑边得到负值并
被夹到 0，离开黑边进入画面时的 0→2→4……坐标连续；底部仍夹到画面底边。

该归一化只在 `game.externalDisplayManager?.isUsingExternalDisplay() != true` 时启用。外接显示路径、
非 Pogo 鼠标/触摸路径未改动。

### 4.3 设备检测

路径：`app/src/main/java/com/limelight/binding/input/touchpad/HardwareTouchpadDetector.kt`

`hasTouchpad()` 仅统计支持 `SOURCE_TOUCHPAD` 的通用硬件触控板，不再包含 vendor Pogo 的提前返回。
这是为了移除 Pogo 的“强制硬件触控板本地 overlay”信号，使 `CursorServiceManager` 能按正常系统指针设置显示
系统箭头。Pogo 的识别仍由 `NonRootTouchpadHandler.isVendorTouchpadDevice()` 提供。

### 4.4 配置前提

Pogo A+ 的系统指针分支要求 `PreferenceConfiguration.usesSystemMousePointer == true`。当前
`ExternalMouseMode.resolve(...)` 下，本次实测通过以下设置得到：

```text
主机指针操作模式：外部/原生鼠标指针类模式（enableNativeMousePointer = true）
适合远程桌面的鼠标模式：开启（absoluteMouseMode = true）
```

最终设备日志中的配置行为：

```text
CONFIG usesSystemMousePointer=true enableLocalCursorRendering=true
       enableNativeMousePointer=true optimizeHardwareTouchpad=false
       absoluteMouseMode=true
```

修改这些设置后，应退出当前串流并重新连接，让 `Game.onCreate` / 偏好读取重新生效。

- 此模式选择与官方 V+ 的系统指针路径一致；测试时官方 V+ 的“适合远程桌面的鼠标模式”也是开启的。
- `hardwareTouchpadPointerSpeedPercent` 仍属于其它输入模式（以及旧通用硬件路径）的共享设置；
  A+ 的 Pogo 路径不读取它。要让 Pogo 跟随主机系统指针速度/加速，应调整主机系统设置。
- `optimizeHardwareTouchpad` 和 `enableLocalCursorRendering` 在本次实测中分别为 false/true；不过 A+ 在
  检测到 vendor Pogo 且 `usesSystemMousePointer=true` 时会让本场串流绕过 local cursor mode，因此
  `enableLocalCursorRendering` 不决定 Pogo 的光标由本地绘制。详见 4.5。

### 4.5 光标呈现：视频区主机光标 / 黑边区本地箭头

在加入该策略前，`usesSystemMousePointer=true` 会让 `CursorModePolicy.shouldUseLocalMode()` 返回 true，串流进入
local cursor mode。但 Pogo 的原生鼠标路径不调用 `noteLocalPointerInput()`，2 秒空闲计时到达后会执行：
`Cursor: idle, switching back to host cursor` → 请求主机回到 VIDEO 光标模式 → `restoreDefaultCursor()` 把
StreamView 的 `pointerIcon` 设为 `TYPE_ARROW`。结果主机小光标和平板默认大箭头同时出现。

方案 A 的最终行为：

| 位置 | 可见光标 |
|---|---|
| 视频区域内 | 仅主机绘制的 PC 小光标；Android 系统大箭头始终隐藏 |
| 上/下黑边内 | 平板本地大箭头；主机 PC 小光标停在画面被夹取的边缘 |
| 从黑边重新进入画面 | 本地大箭头立即消失，主机光标继续按实时坐标更新 |

实现点：

- `HardwareTouchpadDetector.hasVendorPogoTouchpad()` 识别 vendor Pogo 是否存在（与只统计 `SOURCE_TOUCHPAD` 的
  `hasTouchpad()` 分开）。`Game` 在创建 `CursorServiceManager` 后调用
  `setPogoTouchpadPresent(hasVendorPogoTouchpad())`。该信号不设置 `hardwareTouchpadPresent`，也不创建 overlay。
- `CursorModePolicy.shouldUseLocalMode(..., pogoHostCursorMode = true)` 直接返回 false。
  `CursorServiceManager.shouldUseLocalMode()` 只在 `pogoTouchpadPresent && usesSystemMousePointer` 时传入 true；
  因此 Pogo A+ 不会请求 `LI_CURSOR_MODE_LOCAL`，主机从头到尾绘制视频区的小光标。
- `CursorServiceManager.isPogoHostCursorMode()` 判断当前是否处于这个模式（有 vendor Pogo、启用系统指针、未使用
  外接显示）。`restoreDefaultCursor()` 在该模式下执行：
  - `restoreSystemPointer()`：把 parent、`backgroundTouchView`、root 等非视频视图的 `pointerIcon` 恢复为默认，
    使上/下黑边能显示 Android 系统箭头；
  - `applyTransparentPointer(streamView)`：只在视频 StreamView 上隐藏 Android 默认大箭头；
  - 隐藏 `cursorOverlay` 的 host cursor。
- `onConnectionStarted()` 在该模式下调用 `postApplyCurrentCursor()`；`refreshCursorMode()` 对已连接的串流也会
  应用当前光标状态。这样即使 `localModeActive` 始终为 false，首次连接、布局同步和设置刷新都会把视频区
  `pointerIcon` 设为透明。

边界与取舍：

- 只要检测到 vendor Pogo 且 `usesSystemMousePointer=true`，**整场串流的 local cursor mode 被绕过**；其它鼠标
  输入也使用主机绘制光标。`enableLocalCursorRendering` 设置仍保留给非 Pogo 会话/其它输入模式。
- 未检测到 vendor Pogo、`usesSystemMousePointer=false` 或使用外接显示时，不进入该策略，原有路径不变。
- 黑边区系统箭头依赖 Android 按当前视图解析 `pointerIcon`；本次实测从上下黑边任意位置返回视频区均能立即
  隐藏箭头并更新主机光标。
- 如果物理拖动/其它输入依赖 `cursorOverlay` 的本地绘制，需使用非 Pogo 会话或关闭“适合远程桌面的鼠标模式”。

## 5. 已验证行为（iQOO Pad5 Pro，Android 17）

| 项目 | 结果 |
|---|---|
| 单指悬停移动 | 正常；视频区只显示主机绘制的 PC 小光标，不再叠加本地大箭头 |
| 视频区停止 3 秒以上 | 仍只有主机小光标，不因 local cursor idle timeout 重新出现大箭头 |
| 物理按键点击 | 正常 |
| 物理按住拖动 | 正常 |
| 松键后不抬指继续移动 | 正常 |
| 单指轻点 | 左键正常 |
| 双指轻点 | 右键正常 |
| 双指上下滚动 | 正常，滚动时指针保持不动 |
| 上黑边进入 / 横向滑动 / 重新进入 | 修复后不再下跳，位置跟随正常 |
| 下黑边进入 / 重新进入 | 无回归；主机光标保持在画面底边后连续回到画面 |
| 系统箭头在黑边内 | 可见；只有黑边内显示平板本地大箭头 |
| 从黑边任意位置返回视频区 | 本地大箭头立即隐藏，主机光标及时出现在正确位置 |

主机指针日志对顶部修复的客观验证：修复前进入上黑边时主机 Y 出现 `47 -> 93` 的跳变；修复后到达顶部后保持
`Y=0`，横向移动期间只改变 X，重新进入画面时才按 `2、4、7…` 连续变化。底部期间主机 Y 保持在底边
（日志中为 `1151`），离开底边后连续回到画面内。

## 6. 历史代码与未改动范围

- `HardwareTouchpadHandler.kt` 中仍含上一版 Pogo overlay/vendor 实现（约 300 行）及其字段。
  A+ 之后它不再被 `TouchInputHandler` 对 vendor Pogo 调用；通用 `SOURCE_TOUCHPAD` 的代码仍在使用该
  handler，所以本次没有做大规模删除，避免扰动其它实体触控板。
- `hardwareTouchpadPointerSpeedPercent` 与“触控板指针速度”的 UI 仍服务其它输入路径；它不再影响 Pogo A+
  的主机指针速度。删除共享设置会影响非 Pogo 路径，因此保留。
- `AndroidNativePointerCaptureProvider` 的 vendor Pogo 硬否决与指纹鼠标排除均未修改。
- 上一版自定义本地光标/重定位过滤/旧手势状态的调查记录见
  [IQOO_POGO_TOUCHPAD_DIAGNOSIS.md](../IQOO_POGO_TOUCHPAD_DIAGNOSIS.md)；该文是历史材料，不应当作现行实现说明。

## 7. 排查与测试提示

- 先确认使用的是 A+ 版本：视频区只应出现主机 PC 小光标；平板 Android 大箭头只应在上/下黑边出现，不应出现旧的
  全窗口本地 overlay 光标。
- 确认偏好：`usesSystemMousePointer=true`。如果 Pogo 只响应轻点/滚动但没有光标移动，先检查“适合远程桌面的
  鼠标模式”是否开启，以及是否在修改后重新连接。
- 检查 vendor Pogo 事件是否在进入 `TouchInputHandler` 时被识别：`NonRootTouchpadHandler.isVendorTouchpadEvent()`。
  最终提交不包含临时 `PogoTrace` 诊断日志；需要重新排查时，可在自己的调试构建中记录事件字段，但不要把
  日志提交进正式版本。
- 测试事件序列是否仍符合第 3.1 节：若双指轻点出现重复右键，先检查是否同时放行了
  `HOVER_EXIT(btn=2)`/`DOWN(btn=2)` 给官方路径；若物理拖动卡住，检查是否在无按键手势开始后才出现 primary。
- 本文件描述的验证环境是 iQOO Pad5 Pro（3096×2064，Android 17）与 Foundation Sunshine 主机；其它机型或
  外接显示场景尚未验证。
