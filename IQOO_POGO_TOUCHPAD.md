# iQOO Pad5 Pro 键盘盖触控板（pogo_touchpad）适配说明

本文记录把 **iQOO Pad5 Pro（iPA2575，Android 17 / OriginOS）官方 Pogo 键盘盖触控板**接入
**Moonlight V+（基地版客户端）** 所做的修改、依据和构建方法。

基座：`Jeff114514/moonlight-vplus` 分支 `feat/hardware-touchpad-local-cursor`
（含上游 12.18-rc7），本地分支 `iqoo-pogo-touchpad`。

---

## 1. 运行环境

| 角色 | 实际环境 |
| --- | --- |
| 客户端 | 本仓库构建的 `com.limelight.touchpad`（应用名「Moonlight V+ 触控板」） |
| 平板 | iQOO Pad5 Pro，3096×2064（3:2），Android 17 / OriginOS |
| 触控板 | `pogo_touchpad`，`Sources: TOUCHSCREEN | MOUSE`（0x3002），`/dev/input/event9`，ABS_MT 0..1600 / 0..2560，slot 上限 2 |
| 主机 | Foundation Sunshine 基地版 `v2026.1210.44316`，Windows 11 22H2（22621） |

> 基地版的「原生精密触控板」走 `CreateSyntheticPointerDevice2`，需要 Win11 24H2，
> 本机 22H2 每次串流都会打印 `Touchpad input requires Windows 11 CreateSyntheticPointerDevice2 support`，
> 因此**主机侧注入这条路在本机不可用**，必须在客户端侧把触控板翻译成鼠标包。

---

## 2. 这台触控板的事件模型（实测，关键）

和 HONOR/Huawei 那类 `SOURCE_TOUCHPAD` 触控板完全不同：

1. **不声明 `SOURCE_TOUCHPAD`**，设备 source 恒为 `0x3002`（TOUCHSCREEN|MOUSE）；
2. **一旦指针被捕获（pointer capture）就彻底不再上报事件**——这是所有问题的根源；
3. **单指移动 = 悬停流**：`ACTION_HOVER_ENTER/MOVE/EXIT`，`getAxisValue(AXIS_RELATIVE_X/Y)` 带有
   经过框架加速的相对位移（真正好用的信号就是它）；
4. **双指手势 = 触摸流**：框架把两指压成「单指拖拽」，即 `ACTION_DOWN` → 一串 `ACTION_MOVE`
   （`pointerCount` 恒为 1、`rel` 恒为 0、坐标连续变化）→ `ACTION_UP`。双指上下/左右滑都走这条路；
5. **双指轻点**由框架直接翻译成 `ACTION_BUTTON_PRESS` + `ACTION_BUTTON_RELEASE`（右键语义）；
6. 触摸流的坐标比悬停流**整体大 161px**（正好是 StreamView 在窗口里的上偏移），
   点按时框架会把虚拟指针挪到触点再挪回，产生约 161px 的假位移；
7. **`vivo_ts_fp`（屏下指纹）对外暴露成 `KEYBOARD | MOUSE`**，V+ 原本据此认为
   「有鼠标 → 可以捕获指针」，于是抢走指针，触控板从此哑火。

---

## 3. 改动清单

### 3.1 设备识别
- `binding/input/touchpad/NonRootTouchpadHandler.kt`
  - 新增 `VENDOR_TOUCHPAD_SOURCE = TOUCHSCREEN or MOUSE`、`isVendorTouchpadDevice()`、
    `isVendorTouchpadEvent()`（名称含 `touchpad / trackpad / pogo / vivopad / vivotouchpad`）；
  - `isHardwareTouchpadEvent()` 优先识别这类设备。
- `binding/input/touchpad/HardwareTouchpadDetector.kt`
  - 串流启动时即可判定「有实体触控板」，用于光标策略。

### 3.2 禁止指针捕获（最关键的一条）
- `binding/input/capture/AndroidNativePointerCaptureProvider.kt`
  - `hasCaptureCompatibleInputDevice()` 先做**硬否决**：设备表里出现 vendor 触控板 → 直接 `false`。
    不能写在后面的扫描里，因为扫描遇到任意 MOUSE 设备就会 `return true`（指纹设备正好排在前面）；
  - 新增 `isFingerprintPointer()`，把 `vivo_ts_fp` 这类「指纹伪装成鼠标」的设备排除；
  - `onInputDeviceAdded()`：触控板**迟到枚举**时，如果已被捕获就主动 `releasePointerCapture()`。

### 3.3 光标与手势翻译
- `binding/input/touchpad/HardwareTouchpadHandler.kt`（新增 `handleVendorTouchpadEvent()` 主路径）
  - **悬停流**：用 `AXIS_RELATIVE_X/Y` 累加光标位置，`sendMousePosition(x, y, w, h)` 绝对同步给主机
    （主机对绝对定位不做指针加速，因此快慢一致、不漂移）；
  - **双指触摸流**：用位置差分换算滚动，`TouchpadScrollScaler` 累加高分辨率滚轮
    （0.7 wheel 单位/像素 × 滚动速度设置），并抑制本次手势内的左键点击；
  - **轻点**：DOWN/UP 且未滚动、未发生按键 → 左键；**双指轻点**：框架发出的
    `BUTTON_PRESS/RELEASE` 经 `syncButtonState()` 原样转发 → 右键；
  - **物理按压**：`buttonState` 变化 → 左/右/中键；
  - **指针重定位过滤**：`丢弃阈值 = max(260px, 最近速度 × 4)`。
    固定阈值会削掉快速滑动的样本（表现为「越快越慢」），速度自适应既挡住 ~161px 的重定位，
    又不限制真实快滑。
- `CursorServiceManager.kt`
  - 新增 `placeHardwareTouchpadCursor(x, y)`（绝对定位），`LocalCursorRenderer` 新增 `setCursorPosition()`；
  - 实体触控板走**本地光标渲染**：`CursorModePolicy.shouldUseLocalMode()` 对 vendor 触控板返回 true，
    请求 `LI_CURSOR_MODE_LOCAL`，主机停止把光标合成进画面；实测基地版会回传光标形状，
    画面内显示与 PC 一致的箭头（I 形/手形也会跟随），没有形状时用按画面比例放大的内置箭头；
  - 触控板存在期间不因形状超时或空闲切回主机光标，避免双光标闪回；
  - Android 12+ 通过覆盖整个窗口的 `hardwareTouchpadWindowOverlay` 绘制光标，光标可在黑边中继续显示；
    API<31 回退到仅覆盖 `StreamView` 的 `cursorOverlay`；
  - 系统指针在 `StreamView`、`cursorOverlay`、窗口 overlay、父容器、`backgroundTouchView`、`rootView` 上
    设为透明，触控板存在时黑边里也不再出现系统箭头；主机位置仍按视频矩形裁剪后发送；
  - 黑边里的 hover 由 Activity 接收（坐标空间在窗口与 StreamView 之间切换），光标状态在窗口范围累积，
    `vendorViewBounds` 允许黑边位移，重定位校验在视频外跳过。`CursorView` 增加兜底箭头尺寸设置。

### 3.4 参数表

| 常量 | 值 | 含义 |
| --- | --- | --- |
| `VENDOR_SCROLL_UNITS_PER_PX` | 0.7 | 双指每像素 → 滚轮单位 |
| `VENDOR_SCROLL_DEAD_ZONE_PX` | 6 | 小于此位移仍算点击 |
| `VENDOR_MIN_WARP_PX` | 260 | 静止时位移超过即判为指针重定位 |
| `VENDOR_WARP_RATIO` | 4.0 | 相对「最近速度」的倍数阈值 |
| 光标速度 | 设置项 50–300%，默认 100% 为 1:1 | `hardwareTouchpadPointerSpeedPercent` |
| 滚动速度 | 设置项 1–500%，默认 100% | `touchpadInputSettings.values.scrollSpeed` |

---

## 4. 已知问题

- **光标停在画面上下边缘时单指点击，主机会光标跳约 161px**：框架点按时把虚拟指针挪到触点
  （触摸流坐标系比悬停流大 161px）再挪回。当前用速度自适应阈值把它压到多数情况下不可见，
  边缘处仍偶发。彻底解法是点按后 120ms 内忽略悬停位移，或改用「视频矩形」坐标系映射
  （本机 StreamView 已等于视频矩形，收益有限），暂未实施。
- 左右滑（横向滚动）只在支持横向滚动的内容里可验证：Excel/表格、图片查看器放大后、
  横向很宽的网页等。
- **黑边跨越后的光标位置仍可能与系统指针基准不同**：1.3.1 已把客户端光标绘制扩展到整个窗口，
  并在触控板存在时隐藏系统指针，目标是消除黑边中“客户端光标 / 系统箭头”的显示分裂；
  但客户端光标仍由相对位移累积，不读取 Android 系统指针的绝对位置，因此进出黑边后仍可能回位偏差。
  下一版计划改为“系统指针负责正常移动、物理键拖拽期间临时本地绘制、松键后绝对重新对齐”的混合方案。

---

## 5. 构建方法

工具链（本机实际使用）：

| 组件 | 版本/路径 |
| --- | --- |
| JDK | 21（`D:\appDSH\tools\jdk21`） |
| Gradle | 9.4.1（`D:\appDSH\tools\gradle-9.4.1`） |
| AGP / Kotlin | 9.2.1 / 2.2.10（由仓库 `libs.versions.toml` 决定） |
| SDK | platform 36 + 36.1，build-tools 36.0.0，cmake 3.22.1 |
| NDK | 28.2.13676358（r28c） |
| 额外依赖 | `AlkaidLab/moonlight-audio-haptics` @ `b3f97c3`，放在 `.deps/moonlight-audio-haptics` |

`local.properties`：

```properties
sdk.dir=D:/appDSH/android-sdk
audioHapticsSdkDir=D:/appDSH/vplus/.deps/moonlight-audio-haptics
```

子模块（仓库 `.gitmodules` 之外的嵌套子模块也必须初始化）：

```bash
git -c http.proxy=http://127.0.0.1:7890 submodule update --init --recursive   # mcc 的 enet/nanors
(cd third-party/pyrowave && git submodule update --init --recursive)          # Granite → vulkan-headers
(cd framegen/src/main/cpp/lsfg-vk-android && git submodule update --init --recursive)
```

构建：

```powershell
$env:JAVA_HOME='D:\appDSH\tools\jdk21'
$env:GRADLE_USER_HOME='D:\appDSH\gradle-home'
$env:TMP='D:\appDSH\tmp'; $env:TEMP='D:\appDSH\tmp'   # Kotlin 编译需要可写临时目录
D:\appDSH\tools\gradle-9.4.1\bin\gradle.bat :app:assembleNonRootTouchpad --console=plain
# 产物：app/build/outputs/apk/nonRoot/touchpad/app-nonRoot-touchpad.apk
```

### 踩过的坑

1. **CMake/ninja 在受限沙箱下会永久挂起**（`ninja --version` 正常、`ninja -n` 正常、真正 spawn 子进程即卡死）。
   必须让构建进程拥有正常进程/管道权限。
2. `usbip-backend` 用 CMake `FetchContent` 从 `codeload.github.com` 拉 asio/libusb/spdlog，
   需要给构建进程设置 `http_proxy/https_proxy`（Clash `127.0.0.1:7890`）。
3. NDK 通过 `sdkmanager` 下载会卡在 0 字节，改为直接下载 `android-ndk-r28c-windows.zip` 解压到
   `ndk/28.2.13676358`。
4. **不要用 PowerShell 的 `Get-Content`/`Set-Content` 批量改含中文的 Kotlin 源文件**：
   默认按 ANSI 读取、按 UTF-8 写回，会把中文注释和全角引号写成乱码，导致一堆
   “Unresolved reference” 的假错误。用编辑器/`edit` 工具做定点修改。
5. 首次安装到平板需要设备解锁（vivo 会弹安装确认），锁屏状态下 `adb install` 返回
   `INSTALL_FAILED_ABORTED: User rejected permissions`。

---

## 6. 使用建议

- 应用：**「Moonlight V+ 触控板」**（`com.limelight.touchpad`），可与官方 V+ / Moonlight 共存；
- 「操作方式」五个预设对实体触控板**没有影响**（我们在事件进入触摸分支之前就接管了），
  任选即可，推荐「原生鼠标指针」——该模式不请求指针捕获；
- 设置 → 触控板：**触控板指针速度**（建议先 100%）、**滚动速度**；
- 修改设置后需要退出重连串流才生效（`PreferenceConfiguration.readPreferences` 在 `Game.onCreate`）。
