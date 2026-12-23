# iQOO Pad5 Pro 键盘盖触控板 —— 背景、现状问题与修改方案

> [!WARNING]
> **历史文档 / 已被路线 A+ 取代。** 本文记录的是 v1.3.1 之前的自定义 Pogo overlay、本地绝对定位光标、
> 速度自适应和 warp 过滤方案。当前 Pogo 已恢复官方原生系统指针路径：单指移动与物理键流交给官方，
> 仅由 `PogoGestureInjector` 补充轻点与滚动；旧 vendor overlay/vendor handler 不再被 Pogo 调用。本文中的
> “当前实现”“已修复”“下一步”等措辞只属于当时的版本，不能作为当前状态。当前说明见
> [IQOO_POGO_TOUCHPAD.md](IQOO_POGO_TOUCHPAD.md)，接口与事件所有权见
> [docs/POGO_APLUS_ARCHITECTURE.md](docs/POGO_APLUS_ARCHITECTURE.md)。

> 文档目的：把「这块触控板在 Moonlight V+ 里为什么不能用」「我们改了什么」「现在还剩什么问题、
> 证据是什么」完整记录下来，便于继续排查或交给别人接手。
>
> 相关文件：仓库 `230201/moonlightforiqoopad5prokeyboard` 的 `README.md`、
> `IQOO_POGO_TOUCHPAD.md`（面向使用者的说明）、`patches/0001-iqoo-pogo-touchpad.patch`（代码补丁）。

---

## 一、背景

### 1.1 硬件与软件环境

| 角色 | 实际情况 |
| --- | --- |
| 平板 | iQOO Pad5 Pro（iPA2575），Android 17 / OriginOS，分辨率 3096×2064（3:2） |
| 键盘盖触控板 | 设备名 `pogo_touchpad`，`/dev/input/event9`，内核上报 `ABS_MT_SLOT`(0..2)、`ABS_MT_POSITION_X`(0..1600)、`ABS_MT_POSITION_Y`(0..2560)、`ABS_MT_TRACKING_ID` |
| 内核输入属性 | `INPUT_PROP_POINTER | INPUT_PROP_DIRECT | INPUT_PROP_BUTTONPAD`，有 `BTN_MOUSE/BTN_RIGHT/BTN_TOOL_FINGER/DOUBLETAP/TRIPLETAP`，**没有任何 REL 轴** |
| Android 设备信息 | `Sources: TOUCHSCREEN | MOUSE`（0x3002），`Classes: TOUCH | TOUCH_MT | BATTERY | TOUCHPAD`，`vivoTouchPadVersion: VERSION_3` |
| 主机 | Foundation Sunshine 基地版 `v2026.1210.44316`，Windows 11 22H2（22621） |
| 客户端基座 | Moonlight V+ `12.18-rc7` + 分支 `feat/hardware-touchpad-local-cursor`（`35215ef`） |
| 构建产物 | `com.limelight.touchpad`（应用名「Moonlight V+ 触控板」），与非官方/官方客户端共存 |

### 1.2 为什么主机侧方案在本机不可用

基地版自带「原生精密触控板」：客户端把原始触点帧（`LI_TOUCH_EVENT_*`）发给主机，主机用
`CreateSyntheticPointerDevice2` 合成 Windows 精密触控板。但该 API **要求 Windows 11 24H2（build 26100+）**，
本机是 22H2，每次串流都会打印：

```
Warning: Touchpad input requires Windows 11 CreateSyntheticPointerDevice2 support
```

所以**只能把翻译工作放在客户端**：把触控板事件翻译成鼠标位移 / 滚轮 / 按键包发给主机。

### 1.3 这块触控板的三个反直觉特性（本项目的全部难点）

1. **它不声明 `SOURCE_TOUCHPAD`**。设备 source 恒为 `0x3002`，所有按 `SOURCE_TOUCHPAD`
   做判断的既有代码（V+ 的 `isHardwareTouchpadEvent`、`hasCaptureCompatibleInputDevice`、
   `eventHasRelativeMouseAxes` 等）**全部不命中**。
2. **指针一旦被捕获（pointer capture），它彻底停止上报事件**。
   这不是“变慢”或“坐标异常”，而是完全静默 —— 所以「能不能捕获」必须被硬性禁止。
3. **单指与双指走的是两套完全不同的事件流**（见下表）。

---

## 二、实测事件模型（这是所有修改的依据）

### 2.1 单指移动 = 悬停流（hover）

```
ACTION_HOVER_ENTER(a=9) → ACTION_HOVER_MOVE(a=7) × N → ACTION_HOVER_EXIT(a=10)
- source 恒为 0x3002，pointerCount 恒为 1
- getX/getY 是框架维护的“虚拟指针”位置（**会在屏幕边缘被钳制**）
- AXIS_RELATIVE_X / AXIS_RELATIVE_Y 带有框架加速后的相对位移，是**唯一可用的连续位移信号**
```

### 2.2 双指手势 = 触摸流（被框架压成“单指拖拽”）

```
ACTION_DOWN(a=0) → ACTION_MOVE(a=2) × N → ACTION_UP(a=1)
- pointerCount 恒为 1（两个触点被框架合并）
- AXIS_RELATIVE_X/Y 恒为 0
- 坐标连续变化（例：y 从 1694 → 1311），只能靠**位置差分**换算滚动
```

### 2.3 轻点的两种表现

| 场景 | 事件序列 |
| --- | --- |
| 框架未合成点击 | `HOVER_EXIT(10)` → `DOWN(0)` → `UP(1)` → `HOVER_ENTER(9)`，`btn=0x0` |
| 框架合成点击（双指轻点/部分单指轻点） | `HOVER_EXIT(10)` → `DOWN(0,btn=0x1)` → `BUTTON_PRESS(11)` → `BUTTON_RELEASE(12)` → `UP(1)` → `HOVER_ENTER(9)` |

> 也就是说：**右键不由我们判定，框架自己会发 `BUTTON_PRESS/RELEASE`**，我们只要原样转发，
> 并抑制因此产生的左键点击即可。

### 2.4 触摸流坐标比悬停流整体大 161px

实测同一时刻：

```
悬停 a=7  y=218      ← 视图坐标
按下 a=0  y=379 = 218 + 161   ← 触摸流给的窗口坐标
```

161px 正好等于 `StreamView` 在窗口中的上偏移（`0,161 → 3096,1902`）。这条差异是后面
「点击跳光标」问题的核心线索。

### 2.5 屏幕下指纹伪装成鼠标

```
Device 6: vivo_ts_fp   Sources: KEYBOARD | MOUSE   （source 0x2103）
```

V+ 判断「能否捕获指针」的逻辑是：**遍历输入设备，只要发现任何 `SOURCE_MOUSE` 设备就返回 true**。
指纹设备排在设备表前面，于是它让 V+ 认为“有鼠标”，去 `requestPointerCapture()` —— 触控板当场静默。
**这是「五个操作方式全试了光标完全不动」的真正原因。**

---

## 三、修改方式（客户端侧，7 个文件、约 340 行）

补丁基于 `feat/hardware-touchpad-local-cursor`，只改客户端，不碰主机。

### 3.1 设备识别

`binding/input/touchpad/NonRootTouchpadHandler.kt`

```kotlin
const val VENDOR_TOUCHPAD_SOURCE = SOURCE_TOUCHSCREEN or SOURCE_MOUSE   // 0x3002
fun isVendorTouchpadDevice(device) =
    (device.sources and VENDOR_TOUCHPAD_SOURCE) == VENDOR_TOUCHPAD_SOURCE &&
    name 含 "touchpad|trackpad|pogo|vivopad|vivotouchpad"
fun isVendorTouchpadEvent(event) = event.source == 0x3002 && isVendorTouchpadDevice(event.device)
```

`binding/input/touchpad/HardwareTouchpadDetector.kt`：串流启动时即可判定“有实体触控板”，
用于决定光标策略。

### 3.2 禁止指针捕获（最关键）

`binding/input/capture/AndroidNativePointerCaptureProvider.kt`

1. `hasCaptureCompatibleInputDevice()` 开头做**硬否决**：设备表里只要出现 vendor 触控板就返回 `false`。
   *必须放在扫描之前*，因为原逻辑遇到任何 `SOURCE_MOUSE` 就 `return true`（指纹设备正好在前面）。
2. 新增 `isFingerprintPointer()`，把 `vivo_ts_fp` 这类「指纹伪装成鼠标」的设备排除。
3. `onInputDeviceAdded()` 改为：若已不满足捕获条件但**已经持有捕获**，主动
   `releasePointerCapture()`（触控板可能比 App 晚枚举，之前抢到的捕获会被一直保留）。

### 3.3 光标 = 悬停流的相对位移 + 绝对定位同步

`binding/input/touchpad/HardwareTouchpadHandler.kt`（新增 `handleVendorTouchpadEvent`）

- 单指：用 `AXIS_RELATIVE_X/Y` 累加光标位置，`sendMousePosition(x, y, w, h)` 以**绝对坐标**同步给主机。
  主机对绝对定位不做指针加速，所以快慢一致、不会漂移。
- 位置累加后按视图尺寸钳制；速度百分比滑块（50–300%，100% = 1:1）作为倍率。

### 3.4 双指 = 触摸流差分 → 高分辨率滚轮

- 触摸流 `ACTION_MOVE` 用位置差分算出位移，累加超过 6px 死区后进入“滚动”状态；
- 每像素 0.7 个滚轮单位 × 滚动速度设置，经 `TouchpadScrollScaler` 累加后发
  `sendMouseHighResScroll/HScroll`；
- 本次手势内抑制左键点击；
- 双指轻点由框架的 `BUTTON_PRESS/RELEASE` 经 `syncButtonState()` 转发为右键。

### 3.5 指针重定位（warp）过滤

框架在点按、抬起、双指落指时会把虚拟指针“瞬移”，产生**与真实手指位移无关的大位移**。
当前实现是三层：

| 机制 | 参数 | 作用 |
| --- | --- | --- |
| 硬上限 | `VENDOR_MIN_WARP_PX = 260px` | 单样本超过即丢 |
| 速度自适应上限 | `max(260, 最近速度 × 4)` | 防止固定阈值削掉真实快滑 |
| 尖峰判定 | 位移 > 120px 且最近速度 < 60px/样本 → 丢一个 | 点按后的单样本重定位 |
| 抬手后丢弃 | 抬手后前 3 个悬停样本 | 指针重新落座 |

> 这套参数是逐步调出来的：早先固定 200px 上限导致「越快越慢」（快滑样本被当成 warp 丢掉），
> 改成速度自适应后手感被确认“刚刚好”。

### 3.6 关闭本地光标渲染

`CursorServiceManager.kt` / `CursorModePolicy`

- 本机基地版**不回传光标形状**（日志：`Cursor: no update received after enabling local mode`），
  进入本地光标模式后会出现「主机光标被隐藏、客户端又画不出来」的隐身状态；
- 因此 `shouldUseLocalMode()` 在检测到 vendor 触控板时直接返回 `false`，让用户看到的始终是**主机光标**；
- 同时保留了 `placeHardwareTouchpadCursor()` 与 `setCursorPosition()`，将来若要接回本地光标可直接用。

### 3.7 已确认可用的功能

| 操作 | 状态 |
| --- | --- |
| 单指移动 | ✅ 可用，速度/加速度手感已确认“刚刚好” |
| 双指上下滑 | ✅ 可用 |
| 双指左右滑 | ✅ 可用（需横向可滚动场景验证：Excel/表格、放大后的图片查看器、横向网页） |
| 单指轻点 → 左键 | ✅ 可用 |
| 双指轻点 → 右键 | ✅ 可用（由框架 `BUTTON_PRESS/RELEASE` 转发） |
| 物理按压 → 左键 | ✅ 可用 |
| 双指落指时不再跳光标 | ✅ 已修（速度自适应 + 抬手丢弃 3 样本） |
| 快速滑动不“越划越慢” | ✅ 已修（阈值随速度自适应） |

---

## 四、现存问题（按优先级）

### 问题 1（已解决，v1.2.0）：移动后点击，光标跳动

**状态**：已用「位置差分 vs `AXIS_RELATIVE` 一致性校验」修复，实机验证「移动→停→点击」连续 10 次不再跳动。

**修复实现**（`HardwareTouchpadHandler.moveVendorCursor()`）：

```
位移来源 = AXIS_RELATIVE（不变）
见证者   = 悬停指针的位置差分（新增 vendorPtrX/Y 基准）
判据     = |位置差分 − AXIS_RELATIVE| > 12px，且指针不在视图边缘 8px 内
动作     = 判定为重定位：丢弃本样本位移 + 把基准重设为当前位置（不做平滑）
```

关键观察：框架一致时这两个量**逐样本完全相等**（实测 `d=-10.30957`，位置差分 `-10.3097`），
因此 12px 的判据足够灵敏；而重定位时会出现 `位置差分 201 / 相对轴 106`、`位置差分 0 / 相对轴 190`
这类明显不一致。边缘处指针被钳制（位置差分 0、相对轴非 0）属于合法情况，因此**边缘自动关闭校验**。

悬停基准的维护规则：`HOVER_ENTER` 与跳过的样本都更新基准；`DOWN/UP/HOVER_EXIT` 使其失效
（触摸流坐标比悬停流大 161px，不能跨坐标系复用基准）。

**原始现象与证据（保留备查）**：

**现象**：单指移动一段 → 停 → 单指轻点 → 光标跳动；**不移动直接再点则不跳**。

**当时掌握的证据**：

- 点按前后的事件序列（`VD#267~#274`）：
  ```
  spike  d=(-6.2, +190.6)  ← 点按前的重定位样本，被丢弃
  evt a=10 HOVER_EXIT  xy=(2620,1559)
  evt a=0  DOWN        xy=(2620,1720)   ← 触摸流 = 悬停坐标 +161
  evt a=1  UP          xy=(2620,1720)
  evt a=9  HOVER_ENTER xy=(2620,1559)
  apply  d=(0, +106.4)  ← 之后 500ms，指针重新落座并继续移动
  apply  d=(0, +106.4)
  ```
- 抬手后我们只丢弃 **3 个悬停样本**；但重定位可能发生在**数百毫秒之后**（手指真正再次移动时），
  此时丢弃窗口早已过去，`+106 / +202` 这类位移就被当成真实移动应用了。
- 尖峰判定的阈值是 120px，而实测这类分量可能是 **106px**（< 120），因此不触发。

**为什么“再点一次不跳”**：第一次点击后指针已经重定位到触点位置，第二次点击的偏移接近 0。

**当时列出的候选修复方向**（按推荐度，最终采用第 1 条）：

1. **位置一致性校验**：维护“期望指针位置”，用 `位置差分` 与 `AXIS_RELATIVE` 对比；
   若两者差 > 100px，判定为重定位 → 只重定基准、不移动光标。真实快滑时两者一致，不会误杀。
2. **抬手后按时间丢弃**（例如 250ms）并配合“手指静止判定”，而不是只丢 3 个样本。
3. **降低尖峰阈值到 ~60px**，代价是真实快速起步会丢 1 个样本（约 8–16ms）。

### 问题 2（已解决，v1.3.0）：按住物理按键拖动时约 0.5 秒延迟

**状态**：已修复。根因是「物理按键按住期间的触摸流被当成双指滚动处理」——所以只能上下滚动、
不能左右，光标完全不动；松开按键后同一次接触仍在触摸流里，光标要等框架切回悬停流才恢复。

**修复实现**：

```
按住物理键时（BUTTON_PRIMARY 置位）→ 触摸流 MOVE 当作鼠标拖动（移动光标，不发滚轮）
松开按键但同一次接触仍在        → 继续移动光标（不再等待框架切回悬停流）
其余情况                        → 维持双指滚动
```

这样也顺带实现了「物理按压 + 拖动 = 框选」：在文本上按住拖动即可选中文字，在资源管理器里可拖动文件。
拖动期间的位移**不参与**悬停流的一致性校验与 warp 过滤（那套只服务悬停流），因此不会跳光标。

**原始现象**：移动过程中按下物理按键并继续移动，光标约 0.5s 后才恢复响应。


**当前证据（且是最大的疑点）**：

- 一次主机光标采样（每 40ms）显示：`23:19:03.022 → 23:19:03.207`，
  主机光标从 `(1802,416)` 连续移动到 `(734,947)`（约 1000px），
  **而同期 App 日志没有任何一条 `apply`**（最后一条是 `23:19:02.488` 的 `HOVER_ENTER`）。
- 这说明：那段时间里**光标不是由我们的绝对位置包驱动的**，而是走到了另一条输入路径上
  （最可能是 V+ 原生的“相对鼠标”分支，或被抓取指针后的事件），因此我们要么收不到事件、
  要么收到了但 `source` 变了导致走进别的分支。
- 已在该版本加入 `VSRC` 日志（记录每个 pogo 事件的实际 `source`/`rel`/`btn`），**尚未取到复现数据**
  （诊断版安装后用户尚未做该场景测试）。

**候选修复方向**：

1. 先用 `VSRC` 日志确认按键拖动时事件的 `source` 是否从 `0x3002` 变成别的值（例如 `0x2002`）；
2. 若事件变成触摸流（`a=2`，`btn=0x1`），则在“按键按下 + 触摸流移动”时把位移当作**光标拖动**处理
   （而不是滚动），即可消除延迟与失步；
3. 若事件根本没到 App，则是框架在该模式下切换了上报通道，需要在 `onCapturedPointer` 一侧也接住。

### 问题 3（已知，暂不处理）：光标在画面上下边缘时点击，跳约 161px
**成因**：触摸流坐标系比悬停流整体大 161px（等于 `StreamView` 上偏移）。点按时框架把虚拟指针
挪到触点再挪回，边缘处这个方向固定、幅度固定，最容易看见。

**候选修复**：点按后 120–250ms 内忽略悬停位移；或改用“视频矩形坐标系”映射（本机 `StreamView`
已等于视频矩形，收益有限，故暂未实施）。

---

### 补充：水平滚动（横向滚轮）实测结论

客户端**确实在发送**横向滚轮包。一次双指横滑的实测数据：

```
累计位移 dx = -1344 px
累计单位 units = 940 （≈ 7.8 格，1 格 = 120）
dy 全程在 ±5px 以内
```

链路完整：`sendVendorScroll()` → `TouchpadScrollScaler` → `sendMouseHighResHScroll()`
→ `Moonlight.sendMouseHighResHScroll()` → `LiSendHighResHScrollEvent()`（协议里有 `SS_HSCROLL_MAGIC`）。

但在 **墨刀画布** 与 **Excel** 中双指横滑无任何反应，而 **Shift + 上下滑** 可以正常左右滚动。
结论：**主机侧或应用侧不消费横向滚轮包**，与客户端无关，因此维持现状；
横向滚动统一使用 Windows 的等价操作 `Shift + 上下滑`。
## 五、已经排除的假设（避免重复劳动）

| 假设 | 结论 |
| --- | --- |
| “主机 Windows 指针加速导致快滑过快” | 与本次现象无关；当前用绝对定位，主机不做加速 |
| “V+ 的本地光标渲染能降低延迟” | 本机基地版不回传光标形状，进入后反而**看不见光标** |
| “双指被框架吞掉、App 收不到任何事件” | 错，双指会以 `DOWN/MOVE/UP` 形式到达，只是 `ptr=1`、`rel=0` |
| “右键需要自己判定双指轻点” | 错，框架会直接发 `BUTTON_PRESS/RELEASE` |
| “固定位移阈值足够过滤重定位” | 不够，固定阈值会削掉真实快滑（“越快越慢”），必须速度自适应 |
| “触控板捕获后仍能收到事件” | 错，捕获即静默，必须硬性禁止捕获 |

---

## 六、复现与排查命令（给下一位接手者）

```bash
# 1) 确认设备与 source
adb shell dumpsys input | grep -A6 "Device .*: pogo_touchpad"

# 2) 确认没有被指针捕获（关键）
adb shell dumpsys input | grep "Current Window with Pointer Capture"

# 3) 抓事件明细（诊断版 tag）
adb logcat -G 32M
adb logcat -v time | grep -E "VD#|VJUMP|VSRC|Cursor:"

# 4) 抓主机（Windows）真实光标轨迹，与日志时间对齐
#    PowerShell:
Add-Type -AssemblyName System.Windows.Forms
while ($true) { "$((Get-Date).ToString('HH:mm:ss.fff')) $([System.Windows.Forms.Cursor]::Position.X) $([System.Windows.Forms.Cursor]::Position.Y)"; Start-Sleep -Milliseconds 40 }
```

日志标记含义：

| 标记 | 含义 |
| --- | --- |
| `VD#n apply/spike/cap` | 单个悬停样本的处理结果与当时的阈值/速度 |
| `VJUMP: step=…` | 我们发给主机的光标位置相对上一次的跨度（>40px 才记） |
| `VSRC#n a=… src=… rel=… btn=…` | 每个 pogo 事件的原始类型/source/相对轴/按键状态 |
| `CAPCHK` | 捕获判定（诊断期版本） |

---

## 七、构建

见 `IQOO_POGO_TOUCHPAD.md` 第 5 节。要点：

- JDK 21 + Gradle 9.4.1 + AGP 9.2.1 + SDK 36/36.1 + NDK 28.2（r28c）；
- 需要 `AlkaidLab/moonlight-audio-haptics`（`b3f97c3`）放在 `.deps/`，`local.properties` 指向它；
- 三层嵌套子模块必须递归初始化（mcc 的 enet/nanors、pyrowave 的 Granite→vulkan-headers、lsfg 的 toml11/volk）；
- `usbip-backend` 用 CMake `FetchContent` 联网下载 asio/libusb/spdlog，需要给构建进程设置代理；
- CMake/ninja 在受限沙箱下会**永久挂起**（spawn 子进程即卡死），必须让构建进程拥有正常进程权限；
- **不要用 PowerShell 的 `Get-Content`/`Set-Content` 批量改含中文的 Kotlin 源文件**（默认 ANSI 读写会把
  中文和全角引号写成乱码，制造大量假的 “Unresolved reference”）。

---

## 八、结论

- **可用性**：这块触控板在 Moonlight V+ 里已经“能用且手感接近本体”——六项操作全部通过，快滑不再变慢，
  双指落指不再跳。
- **剩余缺陷**：两处 —— ①「边缘点击约 161px 跳动」（触摸流与悬停流的坐标系差异，见问题 3）；
  ②「按住物理键拖动」的约 0.5s 延迟（已布好 `VSRC` 日志，只差一次复现数据）。
- **已修复**：「移动后点击跳光标」在 v1.2.0 通过「位置差分 vs `AXIS_RELATIVE` 一致性校验」解决
  （做法见问题 1），实机连续 10 次「移动→停→点击」不再跳动。
- **下一步**：优先拿 `VSRC` 数据定位问题 2；问题 3 可用「点按后 120–250ms 内忽略悬停位移」缓解。
