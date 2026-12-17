# Calendar, Lunar & Clock (`plugin-calendar`)

**日历与日程提醒** — A native Heartflow Cabin dynamic plugin bundle (`DynamicPluginBundle`) delivering unified Gregorian & Chinese Lunar calendars, 24 Solar Terms, multi-face desktop clocks, read-only calendar synchronization, and advance meeting reminders across Dynamic Island, Desktop Widgets, and the Quick-Command Overlay.

---

## Features / 核心功能

- **Gregorian & Chinese Lunar Calendar / 公历与农历对照**
  - Off-UI-thread 42-cell month grid generation with traditional Chinese Lunar dates, Heavenly Stems & Earthly Branches (天干地支), Zodiac animals, and 24 Solar Terms (二十四节气).
  - WCAG AA (`>= 4.5:1`) contrast-verified typography and fixed-advance tabular numerals.
- **Three-Surface Integration / 三端统一呈现**
  - **Dynamic Island**: Collapsed resident Gregorian/Lunar date & next-meeting countdown metrics (`calendar.resident-date`, `calendar.next-meeting`), plus an expanded monthly calendar & daily timeline page (`calendar.island-page`).
  - **Desktop Widgets**: Multi-instance Clock & Glance (`digital_tabular`, `minimal_analog`, `dual_timezone`, `glance_agenda`) and Monthly Calendar widgets.
  - **Quick-Command Overlay**: Clock & Agenda HUD card and quick month-navigation / jump-to-today commands.
- **Read-Only Multi-Provider Sync & Reminders / 只读同步与会前提醒**
  - Supports RFC 5545 `.ics` parsing/recurrence, mail invite bridging, and read-only CalDAV / EAS synchronization with credential isolation.
  - Cooperative background reminder worker with bounded deduplication and deterministic `FreeLibrary`-safe teardown.

---

## C-ABI Events & Persistence / C-ABI 事件与配置持久化

`plugin-calendar` communicates with the Heartflow Cabin host over `cabin-plugin-abi` (`abi_version = 1`):

| Event `kind` | Payload | Behavior |
| --- | --- | --- |
| `calendar.next_month` | `{}` | Advances view month by `+1` and refreshes Island card paint. |
| `calendar.prev_month` | `{}` | Moves view month by `-1` and refreshes Island card paint. |
| `calendar.step_month` | `{ "delta": <i32> }` | Shifts view month by `delta` months. |
| `calendar.jump_today` | `{}` | Resets view & selection to today's local date. |
| `calendar.update_config` | `{ "week_starts_monday"?: bool, "use_24h"?: bool, "show_lunar_in_resident"?: bool, "show_solar_terms"?: bool }` | Updates preferences and persists to `<AppData>/plugin-data/plugin-calendar/config.json` via `HostVTable`. |

---

## License

MIT — Heartflow Cabin.
