# v1.0.0 — iQOO Pad5 Pro 键盘盖触控板首次可用

## 这个版本解决的问题

iQOO Pad5 Pro 官方 Pogo 键盘盖的触控板（`pogo_touchpad`）在 Moonlight V+ 串流里原本**完全不可用**：
单指能划、但光标乱跳/不动，双指滚动与双指右键全部失效，物理按压时好时坏。

根因是一条被忽略的机制：**这块触控板一旦被 Android 指针捕获（pointer capture）就彻底停止上报事件**，
而 Moonlight V+ 判断「能否捕获」时只看设备里有没有 `MOUSE` 源——平板自己的**屏下指纹 `vivo_ts_fp`
恰好伪装成 `KEYBOARD | MOUSE`**，于是每次串流都会把指针抢走，触控板从此哑火。

## 现在可以做到

| 操作 | 行为 |
| --- | --- |
| 单指移动 | 光标移动，主机绝对定位、无指针加速，快慢一致 |
| 双指上下滑 | 垂直滚动（高分辨率滚轮，方向与平板本体一致） |
| 双指左右滑 | 水平滚动 |
| 单指轻点 | 左键 |
| 双指轻点 | 右键 |
| 物理按压触控板 | 左键 |

## 安装

1. 下载下方 `MoonlightVPlus-touchpad-iqoo.apk`；
2. 安装后打开「**Moonlight V+ 触控板**」（applicationId `com.limelight.touchpad`，可与官方 V+ / Moonlight 共存）；
3. 添加主机 → 配对 → 连接 Desktop；
4. 「操作方式」五个预设对实体触控板没有影响，推荐「原生鼠标指针」；
5. 触控板指针速度 / 滚动速度在设置 → 触控板里调，**改完要退出重连串流**。

## 兼容性

- 平板：iQOO Pad5 Pro（iPA2575），Android 17 / OriginOS，3096×2064
- 主机：Foundation Sunshine 基地版（Windows 11，实测 v2026.1210）
- 客户端基座：Moonlight V+ 12.18-rc7 + 分支 `feat/hardware-touchpad-local-cursor`

> 基地版的「原生精密触控板」需要 Windows 11 24H2 的 `CreateSyntheticPointerDevice2`，
> 在 22H2 上不可用，所以本补丁完全在客户端侧完成翻译。

其它「pogo/键盘盖触控板 + `TOUCHSCREEN|MOUSE` 设备」理论上通用（按设备名识别），但未验证。

## 已知问题

- 光标停在画面上下边缘时单指点击，主机光标仍可能跳约 161px（框架点按时把虚拟指针挪到触点，
  触摸流坐标系比悬停流大 161px）。当前用速度自适应阈值把多数情况压到不可见，边缘偶发。
- 首次安装需要设备解锁；vivo 的安装确认框在锁屏下无法确认。

## 源码与补丁

仓库内 `patches/0001-iqoo-pogo-touchpad.patch` 是相对 Moonlight V+ 分支
`feat/hardware-touchpad-local-cursor`（`35215ef`）的完整补丁，7 个文件、约 340 行；
构建步骤见 README 与 `IQOO_POGO_TOUCHPAD.md`。

## 致谢

- [Moonlight V+](https://github.com/qiin2333/moonlight-vplus)（GPL-3.0）与 [Moonlight](https://github.com/moonlight-stream/moonlight-android)
- 事件模型与本地光标思路参考 Jeff114514 的 `feat/hardware-touchpad-local-cursor`
- 主机端：[Foundation Sunshine 基地版](https://github.com/AlkaidLab/foundation-sunshine)

GPL-3.0，非官方项目。
