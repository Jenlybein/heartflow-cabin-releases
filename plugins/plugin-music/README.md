# 音乐与同步歌词 (`plugin-music`) / Music & Lyrics Plugin

Heartflow Cabin 的官方动态音乐与同步歌词插件（`DynamicPluginBundle`），通过统一 C-ABI（`cabin-plugin-abi` v1）以独立原生动态库（`plugin_music.dll`）运行，在 **灵动岛 (Dynamic Island)**、**桌面组件 (Desktop Widgets)** 与 **快捷指令浮层 (Quick-Command Overlay)** 之间共享同一份播放状态与后台工作线程。

Official dynamic Music & Lyrics plugin (`DynamicPluginBundle`) for Heartflow Cabin. Compiled as an independent native shared library (`plugin_music.dll`) over `cabin-plugin-abi` v1, sharing one canonical playback store and cooperative worker across **Dynamic Island**, **Desktop Widgets**, and **Quick-Command Overlay**.

---

## 核心特性 / Features

- **灵动岛四态常驻胶囊 / Four Resident Chip States**
  - **PlayingHigh (`300 px`, `high`)**：封面缩略图 + 自适应单行同步歌词 + 五柱动态频谱（偏好为高优先级且正在播放时）。
  - **PlayingNormal (`40 px`, `normal`)**：五柱动态频谱（偏好为普通优先级且正在播放时，与时钟/天气等普通胶囊并列）。
  - **Paused (`40 px`, `normal`)**：五柱静态均衡器。
  - **Idle (Hidden)**：无媒体或已停止播放时自动退出胶囊栏。
- **灵动岛展开自绘卡片（v3 `CardPaintPage`） / Self-Painted Expanded Island Card**
  - 支持播放/暂停、上一曲/下一曲、进度条拖拽跳转（`Seek`）、分栏自适应同步歌词（`LyricPane`）、`[岛上歌词]` 开关（`IslandLyrics`）以及垂直音量/静音浮层（`Volume` / `VolumeSlider` / `VolumeMute`）。
- **宿主桥接与零阻塞 / Host-Bridged Media, Artwork & Lyrics**
  - SMTC / 网易云等播放器会话轮询与传输指令通过 `HostVTable::host_service_call_json`（`service = "media_session"`）路由。
  - 专辑封面上传与驱逐通过 `HostVTable::host_service_call_json`（`service = "artwork"`）复用宿主共享 `QuantizedTexturePool`。
  - 远程同步歌词（LRCLIB）查询通过 `HostVTable::http_request_json` 路由，本地 `.lrc` 侧车文件优先。
- **确定性卸载 / Deterministic Lifecycle**
  - `cabin_plugin_disable` 会立即唤醒、停止并 `join` 后台媒体/卡拉 OK 帧工作线程，并驱逐插件封面纹理，确保 `FreeLibrary` 后可即时无锁卸载或替换 DLL。

---

## C-ABI 集成与事件 / C-ABI Boundary & Events

- **导出符号 / Exported Symbols**：`cabin_plugin_abi_version`、`cabin_plugin_manifest_json`、`cabin_plugin_create`、`cabin_plugin_enable`、`cabin_plugin_disable`、`cabin_plugin_destroy`、`cabin_plugin_handle_event_json`、`cabin_plugin_free_buf`。
- **支持事件 / Handled `AbiEvent` Kinds**：
  - `PlayPause` / `Next` / `Prev` / `Seek` (`{ "position_ms": u64 }`) / `ToggleMute` / `SetVolume` (`{ "volume": f32 }`)
  - `ToggleLyricPane` / `ToggleIslandLyrics` / `ToggleVolumePopover`
  - `SetChipTier` (`{ "tier": "high" | "normal" }`)
  - `CardRegion` (`{ "region": usize, "action": ..., "fraction": Option<f32>, "point": [f32; 2], "phase": "invoked" | "dragged" | "cancelled" }`)：`point` 是页面自身坐标系里的指针位置，垂直音量滑块据此把它换算为 `0..=1`（顶部为 `1.0`）。 / `point` is the pointer in the page's own coordinates; the vertical volume slider derives its `0..=1` value from it (top is `1.0`).
  - `SettingsChanged` / `Refresh`
