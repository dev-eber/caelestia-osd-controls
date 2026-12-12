## Add Caelestia OSD Controls

### What it does

A Material bar widget and popout for Caelestia:

- volume slider and output-device picker (native Material menu);
- microphone level and input picker (native Material menu);
- brightness slider, light/dark theme switch and night mode;
- tooltips, animated icon swaps, palette colours from the launcher scheme;
- 52 UI languages selected from the system locale.

### Store compatibility

The plugin registers a bar widget (`caelestiaOsdControls`) and a popout, so it
works after installation without shell patches. The same components can
optionally be embedded in the OSD using the hooks in `docs/core-hooks.md`; that
is documented but not required for the store install.

### Validation

- `python scripts/validate.py` — **OK: 10 plugin(s) validated**.
- `python scripts/check-i18n.py` — **OK: 52 languages x 13 keys, 0 missing**.
- `python scripts/check_safety.py` — no findings for this plugin.
- Live test on Caelestia 2.8.0: bar widget registered, popout opened, sliders
  dragged, output/input menus opened, theme and night mode toggled.
  No `createObject failed`, `Required property`, or QML syntax errors in
  `journalctl --user -u caelestia-shell`.

### Requirements

Caelestia 2.8.0+, PipeWire audio, Brightness, Night Color (`HyprSunset`).

### Localization

All user-visible strings are in `i18n.js` (flat dictionary). Language selection:
`LC_ALL` → `LC_MESSAGES` → `LANG` → `Qt.locale()`, regional key first, then
two-letter, English fallback. Every key is present in all 52 supported
languages.
