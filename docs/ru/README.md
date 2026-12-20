# Русский аудит UnhobbleX

Полный разбор кода UnhobbleX: что делает каждый модуль, как классы и функции связаны, почему код написан именно
так. Все схемы — mermaid, нарисованы по коду, каждая подпись содержит `файл:строка`. Источник — клон форка
`bahooo22/UnhobbleX`, ветка `main`, коммит апстрима `f2f243a`.

Объём разобранного кода: **49 614 строк в 185 файлах** (`.c .cpp .h .inl .cs .ps1 .py .bat`):
`loader` 26 453, `tools` 11 180, `playground` 8 294, `scripts` 3 900, `release` 294.

## Карта волн

| Волна | Документ | Площадь | Статус |
| --- | --- | --- | --- |
| W1 | [01-architecture.md](01-architecture.md) | весь репозиторий: компоненты, границы привилегий, путь данных, карта модулей | готово |
| W2 | [02-interfaces-and-protocol.md](02-interfaces-and-protocol.md) | `par_ctl.h/.c`, `par_calls.*`, `par_shortcuts.h`, `par_overlay_state.h`, `Modes.cs`, `UnhobbleX.cs`, `Overlay.cs` | готово |
| W3 | [03-loader-core.md](03-loader-core.md) | `physx_loader.c`, `par.c`, `par_ctl.c`, `par_calls.c`, `par_prof.c`, `par_fps.c`, `par_bench.c`, `par_sound.c`, `par_bg.c`, `par_load.h` | готово |
| W4 | [04-loader-physx-versions.md](04-loader-physx-versions.md) | `par_273*.c`, `par_280.c`, `par_283_tri.c`, `city_sph_capture.h` | готово |
| W5 | [05-loader-bl2.md](05-loader-bl2.md) | `loader/par_bl2*.c/.cpp/.h`, `ux_fluid.h`, `ux_fluid_visual.inl`, `bl2_*.h`, `settled_liquid.h`, `par_packet_clone.h` — 25 файлов, 11 014 строк | готово |
| W6 | [06-loader-arc-mafia-metro-me.md](06-loader-arc-mafia-metro-me.md) | `par_cloth.c`, `mafia_*.cpp/.h`, `par_metro_take.c`, `me_*.h`, `par_me_effects.cpp` — 17 файлов, 5 262 строки | готово |
| W7 | [07-overlay.md](07-overlay.md) | `par_overlay.c/.h`, `par_overlay_gfx.c/.h`, `par_overlay_dxgi.c`, `par_overlay_state.c/.h`, `par_overlay_font.h`, `par_shortcuts.h` — 9 файлов, 3 148 строк | готово |
| W8 | [08-panel.md](08-panel.md) | `tools/UnhobbleX/*.cs` — 15 файлов, 9 839 строк: `Program`, `MainForm`, `Block`, `ModeView`, `Installer`, `GameDiscovery`, `SceneLauncher`, `BenchmarksView`, `OverlayConfig`, `ShortcutSettings`, `CpuTopology` | готово |
| W9 | `09-scripts-and-scenes.md` | `scripts/*.ps1`, `tools/*.ps1/.py`, `SceneCatalog.json`, `release/` | готово |
| W10 | [10-playground.md](10-playground.md) | `playground/standalone/*` — 80 файлов, 7 659 строк, `playground/independent/*` — 12 файлов, 635 строк: `phys.h`, `phys_jolt.cpp`, `ip::Fluid`, `ClothSolver`, `WorkerPool`, сцены, self-test | готово |
| W11 | [11-findings.md](11-findings.md) | сводный реестр: 143 находки десяти волн, десять тематических групп, красный список из двенадцати, десять расхождений с README, двенадцать вопросов апстриму | готово |

Отдельные документы поддержки стенда:

| Документ | Содержание | Статус |
| --- | --- | --- |
| `00-build-on-4790k.md` | фактические команды сборки, версии компиляторов, журнал падений на стенде | сбор данных |
| `12-hardware-4790k.md` | параметр стенда → где читается в коде → дефолт апстрима → что изменено → замер | не начато |
| `13-measurements.md` | журналы прогонов «до/после» с командами и сырьём | заблокировано гейтом простоя |

## Как читать

- Порядок волн случайным не кажется: W2 идёт раньше W3 намеренно, потому что без протокола `ParCtl` остальной
  `loader` читается как набор магических чисел.
- Каждый документ заканчивается разделом «Риски и находки»: там то, что стоит править или спрашивать у апстрима.
- Ссылки вида `loader/par.c:658` ведут на файл репозитория и строку этого коммита; номера строк апстрима
  не менялись, форк добавляет файлы поверх.
- Соглашение mermaid: в метках рёбер нет символов `%`, `<`, `>`, `#`, скобки вынесены в прозу под схемой,
  поэтому схемы рендерятся без правок.
