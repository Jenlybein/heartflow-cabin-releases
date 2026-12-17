# 截图与贴图画布 · Capture & Pinned Canvas (`plugin-capture`)

Heartflow Cabin 原生硬件加速截屏、滚动长截图拼接、双引擎 OCR / 二维码识别与置顶悬浮贴图画布插件。

## 核心功能 / Features

- **智能截屏与滚动长图（Capture & Scroll Stitch）**：支持区域、窗口与延时截屏及连续滚动拼接。
- **置顶贴图画布（PinnedCanvas）**：受控 48 MiB 显存预算管理，通过 `screen_capture` 服务响应跨插件贴图请求。
- **沙箱 OCR 与 AI 翻译（OCR & Translation）**：ONNX OCR 子进程与 Tokio 运行时在停用时完整回收并 wait/drop。
- **多端同步呈现（Multi-Surface Contributions）**：驱动灵动岛胶囊、桌面贴图组与快捷指令面板。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `capture.region` | 区域截屏 / Capture region |
| `capture.window` | 窗口截屏 / Capture window |
| `capture.scroll` | 滚动长截图 / Scroll capture |
| `capture.ocr_screen` | 屏幕文字识别 / OCR screen |
| `capture.translate_region` | 区域截屏翻译 / Translate region |
| `capture.pin_clipboard` | 贴出剪贴板内容 / Pin clipboard |
