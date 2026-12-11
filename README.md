# iQOO Pad5 Pro 键盘盖触控板适配 / Moonlight V+ for iQOO Pad5 Pro Keyboard

让 **iQOO Pad5 Pro（iPA2575）官方 Pogo 键盘盖的触控板**在 **Moonlight V+ + Foundation Sunshine（基地版）**
串流里像本地一样用：单指移动光标、双指滚动、单指轻点=左键、双指轻点=右键、物理按压=左键。

> 非官方项目。基于 [Moonlight V+](https://github.com/qiin2333/moonlight-vplus)（GPL-3.0）修改，
> 使用独立的 applicationId `com.limelight.touchpad`，不与任何官方发行版冲突。

## 支持的设备

| 项 | 实测环境 |
| --- | --- |
| 平板 | iQOO Pad5 Pro（iPA2575），Android 17 / OriginOS，3096×2064 |
| 键盘盖触控板 | `pogo_touchpad`，`Sources: TOUCHSCREEN \| MOUSE`（0x3002） |
| 主机 | Foundation Sunshine 基地版（Windows 11） |
| 客户端基座 | Moonlight V+ `12.18-rc7` + 分支 `feat/hardware-touchpad-local-cursor` |

> 其它「pogo / 键盘盖触控板 + `TOUCHSCREEN|MOUSE` 设备」理论上同样适用（按设备名识别），
> 但只在上述机型上验证过。

## 安装

1. 到 [Releases](../../releases) 下载 `MoonlightVPlus-touchpad-iqoo.apk`；
2. 平板安装后打开「**Moonlight V+ 触控板**」，按常规添加主机 / 配对 / 连接 Desktop；
3. 「操作方式」五个预设对实体触控板**没有影响**，推荐「原生鼠标指针」（该模式不请求指针捕获）；
4. 设置 → 触控板里可调「触控板指针速度」与「滚动速度」，**修改后需退出重连串流**。

## 功能

| 操作 | 行为 |
| --- | --- |
| 单指移动 | 光标移动（主机绝对定位，无指针加速，快慢一致） |
| 双指上下滑 | 垂直滚动（高分辨率滚轮，方向与本体一致） |
| 双指左右滑 | 水平滚动（Excel / 图片查看器 / 横向网页等场景可见） |
| 单指轻点 | 左键 |
| 双指轻点 | 右键 |
| 物理按压触控板 | 左键 |

## 原理（为什么需要这个补丁）

这块触控板和常见 `SOURCE_TOUCHPAD` 触控板完全不同：

1. 它**不声明 `SOURCE_TOUCHPAD`**，设备 source 恒为 `0x3002`；
2. **一旦指针被捕获（pointer capture）就彻底停止上报事件**；
3. **单指移动 = 悬停流**（`ACTION_HOVER_MOVE` + `AXIS_RELATIVE_X/Y`，带框架加速后的位移）；
4. **双指手势 = 触摸流**：框架把两指压成「单指拖拽」（`DOWN` → 一串 `MOVE`（`rel=0`）→ `UP`）；
5. **双指轻点**被框架直接翻译成 `BUTTON_PRESS/RELEASE`；
6. **`vivo_ts_fp`（屏下指纹）对外暴露成 `KEYBOARD | MOUSE`**，Moonlight V+ 因此认为「有鼠标 → 可以捕获指针」，
   抢走指针后触控板彻底哑火。

补丁做了三件事：识别这类设备、**彻底禁止指针捕获**（含指纹设备排除与「迟到枚举时释放捕获」）、
把悬停流翻译成绝对定位光标、把触摸流翻译成高分辨率滚动与点击，并用**速度自适应阈值**过滤指针重定位
（`max(260px, 最近速度 × 4)`，既挡住点按产生的假位移，又不会削掉快速滑动）。

完整说明见 [IQOO_POGO_TOUCHPAD.md](IQOO_POGO_TOUCHPAD.md)。

## 从源码构建

```bash
# 1. 取得基座
git clone -b feat/hardware-touchpad-local-cursor https://github.com/Jeff114514/moonlight-vplus.git
cd moonlight-vplus

# 2. 应用本补丁
git apply /path/to/patches/0001-iqoo-pogo-touchpad.patch

# 3. 依赖：递归初始化子模块（含嵌套）
git submodule update --init --recursive
(cd third-party/pyrowave && git submodule update --init --recursive)
(cd framegen/src/main/cpp/lsfg-vk-android && git submodule update --init --recursive)

# 4. 构建（Gradle 9.4.1 / AGP 9.2.1 / NDK 28.2 / JDK 21）
gradle :app:assembleNonRootTouchpad
# 产物：app/build/outputs/apk/nonRoot/touchpad/app-nonRoot-touchpad.apk
```

细节（额外依赖 `moonlight-audio-haptics`、`local.properties`、常见构建坑）见
[IQOO_POGO_TOUCHPAD.md](IQOO_POGO_TOUCHPAD.md)。

## 已知问题

- 光标停在画面上下边缘时单指点击，主机光标仍可能跳约 161px。原因是框架点按时把虚拟指针挪到触点
  （触摸流坐标系比悬停流大 161px）再挪回；当前用速度自适应阈值把多数情况压到不可见，边缘偶发。
  彻底解法（点按后 120ms 内忽略悬停位移 / 视频矩形坐标系）已记录在文档里，尚未实施。

## 授权与致谢

- 本项目遵循 **GPL-3.0**，见 [LICENSE](LICENSE)。补丁衍生于 [Moonlight V+](https://github.com/qiin2333/moonlight-vplus)
  与 [Moonlight](https://github.com/moonlight-stream/moonlight-android)，同样为 GPL-3.0。
- 触控板事件处理思路参考了 Jeff114514 的 `feat/hardware-touchpad-local-cursor` 实现
  （本地光标渲染、手势状态机、指针位移跟踪），针对 vivo/iQOO 这类「悬停流 + 触摸流」设备重新实现。
- 主机端推荐配合 [Foundation Sunshine 基地版](https://github.com/AlkaidLab/foundation-sunshine) 使用。

## English

This repository makes the official iQOO Pad5 Pro **pogo keyboard touchpad** work in Moonlight V+
against a Foundation Sunshine host: single-finger cursor movement, two-finger scrolling,
tap = left click, two-finger tap = right click, physical click = left click.

The patch recognises `TOUCHSCREEN|MOUSE` vendor touchpads by name, **hard-vetoes pointer capture**
while one is attached (the pad stops reporting entirely once captured — and a fingerprint sensor
exposed as `SOURCE_MOUSE` used to trigger capture), maps the hover stream to an absolutely positioned
cursor, translates the touch-style stream into high-resolution scrolling, and filters pointer re-seats
with a speed-adaptive threshold so fast swipes stay fast.

GPL-3.0, unofficial, based on Moonlight V+ 12.18-rc7 (`com.limelight.touchpad`).
