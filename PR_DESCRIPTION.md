## Add Caelestia OSD Controls

### What it does

Adds Material 3 controls to the right-hand Caelestia OSD:

- volume slider and output-device picker (native Material menu);
- microphone level and input picker (native Material menu);
- brightness slider, light/dark theme switch and night mode;
- tooltips, animated icon swaps, palette colours from the launcher scheme;
- 52 UI languages selected from the system locale.

### Screenshots

All screenshots are in the plugin README and under `docs/screenshots/`.

### Validation

- `python scripts/validate.py` — **OK: 10 plugin(s) validated**.
- `python scripts/check-i18n.py` — **OK: 52 languages x 10 keys, 0 missing**.
- `python scripts/check_safety.py` — no findings for this plugin.
- Live test on Caelestia 2.8.0: shell restarted, controls scrolled/dragged,
  output and input menus opened/selected, theme and night mode toggled.
  No `createObject failed`, `Required property`, or QML syntax errors in
  `journalctl --user -u caelestia-shell`.

### Important limitation: OSD core hooks

The plugin loader can register bar widgets/popouts, but it has no API for
injecting into the OSD. This plugin therefore requires the small documented
hooks in:

- `modules/osd/Content.qml`
- `modules/osd/Wrapper.qml`
- `modules/drawers/Interactions.qml`
- `modules/drawers/ContentWindow.qml`
- `components/controls/FilledSlider.qml`

They are described in `docs/core-hooks.md`. Without them the plugin loads but
shows no OSD controls. The hooks must be re-applied after shell updates, hence
`"restart": true`. I am happy to adjust the approach if the store cannot accept
a plugin that depends on core hooks.

### Requirements

- Caelestia 2.8.0+
- PipeWire audio through Quickshell
- Brightness service
- Night Color / `HyprSunset`

### Localization

All user-visible strings are in `i18n.js` (flat dictionary). Language selection:
`LC_ALL` → `LC_MESSAGES` → `LANG` → `Qt.locale()`, regional key first
(`pt_BR`, `zh_CN`, `zh_TW`), then two-letter, English fallback. Every key is
present in all 52 supported languages.
