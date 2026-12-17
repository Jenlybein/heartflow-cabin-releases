# 演示标注与录屏 · Presenter & Recorder (`plugin-presenter`)

Heartflow Cabin 原生屏幕演示缩放、全屏画笔白板标注、脚本化演示打字与独立沙箱录屏插件。

## 核心功能 / Features

- **实时缩放放大（LiveZoom）**：支持光标锚定缩放与无障碍减动效瞬时切换，停用时自动还原 `1.0x`。
- **全屏标注舞台（Annotation Stage）**：提供白板/黑板画布、自由画笔、几何标注与屏幕打字工具。
- **脚本化演示打字（DemoType）**：独立后台工作线程执行，停用时通过 `abort_and_join` 完整回收。
- **沙箱硬件录屏（Isolated Recorder）**：通过独立录屏进程执行并在停用时完整收割进程句柄。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `presenter.live_zoom` | 切换实时缩放 / Toggle LiveZoom |
| `presenter.whiteboard` | 打开白板标注 / Open Whiteboard |
| `presenter.blackboard` | 打开黑板标注 / Open Blackboard |
| `presenter.start_demotype` | 启动演示打字 / Start DemoType |
| `presenter.record_region` | 区域录屏 / Record region |
| `presenter.stop_recording` | 停止录屏 / Stop recording |
| `presenter.start_break` | 发起休息倒计时 / Start break countdown |
