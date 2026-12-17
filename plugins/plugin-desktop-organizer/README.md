# 桌面文件整理 · Desktop File Organizer (`plugin-desktop-organizer`)

Heartflow Cabin 预览优先桌面整理工作台与可选自动整理插件，提供可自定义的类别/扩展名归类规则、安全分类器、SHA-256 校验可撤销批次历史，并在禁用时干净停止目录监听并 join 稳定性协调线程。

## 核心功能 / Features

- **预览优先整理工作台（Preview-First Workbench）**：先生成待移动清单并支持单条目排除或目标覆盖，再原子提交执行。
- **安全分类器与零破坏撤销（Safety Classifier & Verified Undo）**：自动跳过云端占位符、系统/隐藏文件与超限文件；每次执行均记录 SHA-256 校验历史以支持整批撤销。
- **稳定性校验自动整理（Opt-In Auto Organizer）**：通过宿主 `fs_watch` 监听桌面新增文件，并在独立协调线程中完成连续静默窗口校验后再归类。
- **确定性线程回收（Deterministic Teardown）**：`cabin_plugin_disable` 停止监听、唤醒并 join 稳定性协调线程后方才返回。

## 快捷指令 / Commands & Shortcuts

| 指令 ID (`CommandNode`) | 说明 / Description |
| --- | --- |
| `desktop-organizer.preview` | 生成桌面整理预览方案 / Generate organize preview plan |
| `desktop-organizer.execute` | 执行最新预览整理方案 / Execute latest organize plan |
| `desktop-organizer.undo-last` | 撤销最近一次整理批次 / Undo last organize batch |
| `desktop-organizer.toggle-auto` | 开关自动整理监听 / Toggle automatic organizer |
| `desktop-organizer.open-workbench` | 打开桌面整理工作台 / Open organize workbench |

## C-ABI 集成与事件 / C-ABI Boundary & Events

导出符号：`cabin_plugin_abi_version`、`cabin_plugin_manifest_json`、`cabin_plugin_create`、`cabin_plugin_enable`、`cabin_plugin_disable`、`cabin_plugin_destroy`、`cabin_plugin_handle_event_json`、`cabin_plugin_free_buf`。

支持事件（`AbiEvent`）：`desktop_organizer.get_snapshot`、`desktop_organizer.update_config`、`desktop_organizer.preview`、`desktop_organizer.execute`、`desktop_organizer.undo_last`、`desktop_organizer.toggle_auto`、`fs_watch.changed`、`command.invoke`。
