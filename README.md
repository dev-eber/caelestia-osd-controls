# Caelestia OSD Controls

**English** | [Русский](README.ru.md)

Material controls for the Caelestia OSD: one vertical capsule per control group,
with the same Material 3 styling and palette as the rest of the shell.

![Output picker](docs/screenshots/en/output-menu.png)

## Features

- **Volume** — vertical slider.
- **Output device** — white button with the current device icon and a native
  Material menu for PipeWire sinks.
- **Microphone** — level slider and a white button with a `expand_more` arrow
  that opens a native Material menu for PipeWire sources.
- **Brightness** — vertical slider plus two white buttons:
  - theme switch: `light_mode` / `dark_mode`, animated;
  - night mode: `moon_stars`, highlighted with `m3primary` while active.
- Tooltips on every control button.
- Native Material 3 menus, keyboard-dismissable with `Esc`.
- Icon changes are animated; colours come from `Colours.palette`, so they
  follow the launcher colour scheme.
- 52 UI languages, selected from the system locale only.

## Important: OSD core hooks

The Caelestia plugin loader can add bar widgets and popouts, but it has no API
for injecting into the OSD. This plugin therefore needs small, documented core
hooks in `modules/osd/Content.qml`, `modules/osd/Wrapper.qml`,
`modules/drawers/Interactions.qml`, `modules/drawers/ContentWindow.qml` and
`components/controls/FilledSlider.qml`.

The hooks are described in [docs/core-hooks.md](docs/core-hooks.md). Without
them the plugin loads without errors but no controls appear. The hooks are
re-applied after each Caelestia update; `restart` is `true` for this reason.

## Installation

1. Install the plugin from the store or copy the folder to
   `~/.config/caelestia/plugins/caelestia-osd-controls/`.
2. Apply the core hooks from [docs/core-hooks.md](docs/core-hooks.md).
3. Restart the shell:

   ```bash
   systemctl --user restart caelestia-shell
   ```

## Localization

All user-visible strings live in [`i18n.js`](i18n.js). The language is chosen
from `LC_ALL` → `LC_MESSAGES` → `LANG` → `Qt.locale()`, with regional variants
(`pt_BR`, `zh_CN`, `zh_TW`) first and a two-letter fallback. English is the
fallback for missing translations. Every key is present in all 52 languages.

## Requirements

- Caelestia 2.8.0 or newer.
- PipeWire (audio sinks/sources via Quickshell).
- Brightness control for the OSD monitor.
- Night Color (`NightColorBridge` / `HyprSunset` service) for the night button.

## Screenshots

| Output | Output menu |
| --- | --- |
| ![Output](docs/screenshots/en/output.png) | ![Output menu](docs/screenshots/en/output-menu.png) |

| Microphone | Microphone menu |
| --- | --- |
| ![Microphone](docs/screenshots/en/mic.png) | ![Microphone menu](docs/screenshots/en/mic-menu.png) |

![Brightness, theme and night mode](docs/screenshots/en/brightness.png)

## License

MIT. See [LICENSE](LICENSE).
