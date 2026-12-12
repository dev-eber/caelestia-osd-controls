# Caelestia OSD Controls

[English](README.md) | **Русский**

Material-контролы для OSD Caelestia: вертикальные капсулы в общем стиле
Material 3 и с цветами из схемы лаунчера.

![Выбор вывода](docs/screenshots/ru/output-menu.png)

## Возможности

- **Громкость** — вертикальный ползунок.
- **Устройство вывода** — белая кнопка с иконкой текущего устройства и
  нативным Material-меню PipeWire-выходов.
- **Микрофон** — ползунок уровня и белая кнопка со стрелкой `expand_more`,
  открывающая нативное Material-меню входов.
- **Яркость** — ползунок и две белые кнопки:
  - тема: `light_mode` / `dark_mode`, с анимацией;
  - ночной режим: `moon_stars`, подсветка `m3primary` при включении.
- Подсказки на всех кнопках.
- Нативные Material 3 меню, `Esc` закрывает.
- Иконки меняются с анимацией, цвета — из `Colours.palette` (схема лаунчера).
- 52 языка интерфейса, выбор только по системной локали.

## Важно: хуки ядра OSD

Plugin loader Caelestia умеет добавлять виджеты бара и popout, но не умеет
встраиваться в OSD. Плагину нужны небольшие документированные хуки в
`modules/osd/Content.qml`, `modules/osd/Wrapper.qml`,
`modules/drawers/Interactions.qml`, `modules/drawers/ContentWindow.qml` и
`components/controls/FilledSlider.qml`.

Хуки описаны в [docs/core-hooks.md](docs/core-hooks.md). Без них плагин
загрузится без ошибок, но контролов не будет. После обновления Caelestia
хуки нужно вернуть; поэтому в манифесте `restart: true`.

## Установка

1. Установи плагин из стора или скопируй папку в
   `~/.config/caelestia/plugins/caelestia-osd-controls/`.
2. Примени хуки ядра из [docs/core-hooks.md](docs/core-hooks.md).
3. Перезапусти оболочку:

   ```bash
   systemctl --user restart caelestia-shell
   ```

## Локализация

Все строки интерфейса — в [`i18n.js`](i18n.js). Язык выбирается по
`LC_ALL` → `LC_MESSAGES` → `LANG` → `Qt.locale()`: сначала полный ключ
региона (`pt_BR`, `zh_CN`, `zh_TW`), затем двухбуквенный, с откатом на
английский. Все ключи присутствуют во всех 52 языках.

## Требования

- Caelestia 2.8.0+.
- PipeWire (выходы/входы через Quickshell).
- Управление яркостью монитора.
- Night Color (`NightColorBridge` / `HyprSunset`).

## Скриншоты

| Вывод | Меню вывода |
| --- | --- |
| ![Вывод](docs/screenshots/ru/output.png) | ![Меню вывода](docs/screenshots/ru/output-menu.png) |

| Микрофон | Меню микрофона |
| --- | --- |
| ![Микрофон](docs/screenshots/ru/mic.png) | ![Меню микрофона](docs/screenshots/ru/mic-menu.png) |

![Яркость, тема и ночной режим](docs/screenshots/ru/brightness.png)

## Лицензия

MIT. См. [LICENSE](LICENSE).
