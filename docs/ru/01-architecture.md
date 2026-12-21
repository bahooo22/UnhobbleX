# W1 · Архитектура: из чего состоит UnhobbleX и как части связаны

Документ отвечает на три вопроса: какие компоненты вообще существуют, где проходит граница между «нашей» и
чужой памятью, и какой путь проходит одна команда пользователя — от щелчка по вкладке режимов до физической
работы, выполненной в восьми потоках вместо одного.

## Содержание

1. [Что проект делает, одной фразой](#1-что-проект-делает-одной-фразой)
2. [Контекстная диаграмма](#2-контекстная-диаграмма)
3. [Границы привилегий](#3-границы-привилегий)
4. [Путь данных одной команды: включить UnhobbleX+ в Borderlands 2](#4-путь-данных-одной-команды-включить-unhobblex-в-borderlands-2)
5. [Карта модулей](#5-карта-модулей)
6. [Три сквозных механизма, на которых держится всё](#6-три-сквозных-механизма-на-которых-держится-всё)
7. [Риски и находки](#7-риски-и-находки)
8. [Что читать дальше](#8-что-читать-дальше)

## 1. Что проект делает, одной фразой

Игры 2009–2012 годов вызывают PhysX SDK 2.7.x–2.8.4 через `PhysXLoader.dll`. UnhobbleX подставляет **свой**
файл с этим именем: он остаётся совместимым по экспортам, но дополнительно патчит код `PhysXCore.dll`
в памяти запущенного процесса, чтобы часть стадий физики считалась в несколько потоков. Панель
`UnhobbleX.exe` управляет этим из другого процесса и показывает результат; всё общение идёт через именованный
блок общей памяти (W2) и файлы рядом с loader.

Ключевое следствие: **никакого драйвера, никакой инжекции извне, никаких прав отладчика**. Механизм подстановки
DLL работает потому, что игра сама ищет `PhysXLoader.dll` в своей папке.

## 2. Контекстная диаграмма

```mermaid
graph TB
    USER["Игрок или разработчик"]
    subgraph PANELPROC["Процесс UnhobbleX.exe, 64-бит, WinForms .NET Framework 4.x"]
        UI["Вкладки: Games, Modes, Scenes, Benchmarks, Overlay"]
        BLK["Класс Block - отображение блока PhysXParCtl"]
        SCR["Запуск PowerShell-сцен и мини-игры"]
    end
    subgraph GAMEPROC["Процесс игры, 32-бит, например Borderlands2.exe"]
        LD["PhysXLoader.dll - наш loader, par_ctl.c, par.c, par_bl2.c и др."]
        CORE["PhysXCore.dll - ядро NVIDIA, патчится в памяти"]
        OV["Оверлей: par_overlay.c поверх Present"]
    end
    subgraph DISK["Диск: папка игры и папка панели"]
        INI["конфиги и INI игр"]
        MARK["файлы-переключатели: physx_par.txt, par_nofps.txt, par_overlay.txt, par_trace.txt"]
        LOG["physx_loader.log, unhobblex_working.txt, статистика прогонов"]
    end
    NV["Настройки NVIDIA: PhysX processor - CPU или GPU"]
    GFX["Графическая подсистема D3D9 или DXGI"]

    USER --> UI
    UI --> BLK
    BLK -->|"общая память, имя PhysXParCtl"| LD
    UI --> SCR
    SCR -->|"старт процесса"| GAMEPROC
    UI -->|"установка и удаление файлов"| DISK
    LD --> CORE
    CORE --> NV
    LD --> OV
    OV --> GFX
    LD --> LOG
    LD --> MARK
    SCR --> INI
    UI -->|"читает логи и working.txt"| LOG
```

Что здесь важно: стрелка `Block → loader` — единственная живая связь между процессами, и она односторонне
доверительная. Loader владеет статистикой, панель владеет настройками, и ни одна сторона не проверяет другую
на разумность значения, кроме обрезки на границах в самих читателях (см. W2, раздел владения).

## 3. Границы привилегий

```mermaid
graph LR
    subgraph L1["Уровень 1 - панель, обычный пользователь"]
        A1["чтение и запись файлов в папке игры"]
        A2["открытие чужого shared memory"]
        A3["запуск powershell и мини-игры"]
    end
    subgraph L2["Уровень 2 - loader внутри процесса игры"]
        B1["векторный обработчик исключений veh"]
        B2["патч байтов PhysXCore.dll в памяти"]
        B3["своё окно-оверлей и хуки Present"]
        B4["пул рабочих потоков процесса игры"]
    end
    subgraph L3["Уровень 3 - код ядра NVIDIA"]
        C1["родные однопоточные стадии PhysX"]
    end
    L1 -->|"подстановка DLL, только файлами"| L2
    L2 -->|"trampoline и hook на RVA"| L3
```

Граница L1/L2 проходится **только файлами**: панель кладёт `PhysXLoader.dll` в папку игры и переименовывает
родной загрузчик в `PhysXLoader.dll.orig` (`tools/UnhobbleX/Games.cs:878`), а при удалении возвращает его
обратно. Прямого `WriteProcessMemory`, `CreateRemoteThread` или отладочных привилегий в проекте нет — если бы
панель пыталась писать в память игры, ей понадобился бы тот же уровень доступа, что и у процесса игры, и
запуск от администратора для защищённых папок.

Граница L2/L3 — самая опасная: `par_install` правит исполняемый код чужой DLL по относительным адресам
(например `loader/par.c:222` описывает таблицы `g_qmaps`, где первые шесть байт — целые инструкции,
которые копируются в trampoline). Отсюда требование апстрима: ядро должно быть **именно той сборки**, иначе
адрес не совпадёт. Проверка сборки ядра сделана по размеру файла и контрольной сумме —
`loader/par.c:1196` использует `par_core_file_matches(core, 3032416, 0xB25965F1u)`.

## 4. Путь данных одной команды: включить UnhobbleX+ в Borderlands 2

```mermaid
sequenceDiagram
    participant U as Пользователь
    participant P as Панель UnhobbleX.exe
    participant D as Диск папка игры
    participant G as Процесс игры
    participant L as PhysXLoader.dll
    participant C as PhysXCore.dll

    U->>P: установка Games / install
    P->>D: кладёт PhysXLoader.dll, сохраняет оригинал как PhysXLoader.dll.orig
    P->>D: кладёт UnhobbleX_PhysX с закреплённой сборкой ядра
    U->>P: запуск игры
    G->>L: LoadLibrary по имени PhysXLoader.dll
    L->>L: DllMain: лог, veh, par_bg_start, par_bl2_ue3_start
    G->>L: NxCreatePhysicsSDK версии из игры
    L->>C: load_module: локальный, закреплённый, затем системный runtime
    L->>L: par_install: хуки по RVA, чтение physx_par.txt и PXPAR
    L->>C: NpCreatePhysicsSDK
    L->>L: publish_processor: что выбрало ядро, CPU или GPU
    L->>P: блок PhysXParCtl: magic, game, hook_ok, threads, min_us
    U->>P: выбор режима UnhobbleX+
    P->>L: writes по смещениям 0x18 0xCC 0x134
    C->>L: вызов хука стадии, например hook_ce60
    L->>L: разбивает пакеты на задачи, будит пул, считает время
    L->>P: par_ctl_push, par_ctl_last_parallel, кольцо hist
    P->>P: пересчёт fps, график, подпись режима
```

Три факта, которые из этой схемы следуют и которые легко упустить:

- `par_install` вызывается **один раз**, при первой загрузке ядра (`loader/physx_loader.c:217`): хуки вставляются
  один раз на весь запуск. Пороги разбиения при этом читаются заново на каждом шаге
  (`loader/par.c:655`, `loader/par_bl2.c:281`), так что ползунки `MinUs`, `TargetUs`, `SplitMin`, `MaxK` живые, а
  переменные `PXPAR_*` задают лишь начальные значения блока (`loader/par.c:1056`).
- Если ядро выбрало GPU, loader сам выключает свои хуки: `publish_processor` пишет
  `g_ctl->enabled = 0` (`loader/physx_loader.c:298`). На GPU PhysX проект ничего не ускоряет, только измеряет.
- Панель может не увидеть блок, если игра запущена с более высоким уровнем доступа: `Block.TryOpen` ловит любое
  исключение и возвращает `null` (`tools/UnhobbleX/UnhobbleX.cs:303`), и интерфейс остаётся в состоянии
  «Waiting for a game» без объяснения причины.

## 5. Карта модулей

### loader — 26 391 строка кода в 74 файлах, 32-битная DLL

```mermaid
graph TD
    subgraph ENTRY["Точка входа и сервис"]
        E1["physx_loader.c 506 строк - экспорты, поиск ядра, CPU или GPU, veh, лог"]
        E2["par_ctl.c 204 строки - блок ParCtl, кольцо кадров, трасса событий"]
        E3["par_calls.c - пофазные замеры времени вызовов"]
        E4["par_sound.c - звуковые подсказки режимов"]
    end
    subgraph COREH["Ядро многопоточности"]
        H1["par.c - Task, Clone, Job, Worker, пакеты, пул, хуки hook_ce60, hook_q, hook_qc"]
        H2["par_273.c и par_273_nbr.c, par_273_dyn.c, par_273_coll.c - PhysX 2.7.3"]
        H3["par_280.c, par_283_tri.c - 2.8.0 и 2.8.3, треугольные коллизии"]
    end
    subgraph GAMES["Игровые надстройки"]
        G1["par_bl2.c, par_bl2_scene.c, par_bl2_sph.c, par_bl2_live*.c, par_bl2_ownfluid.cpp, par_bl2_liquid.cpp"]
        G2["par_cloth.c - плащи Arkham, Mafia II, Arkham City"]
        G3["mafia_cloth_policy.h, mafia_update_policy.h, mafia_debris_sleep.cpp, mafia_particle_inventory.cpp"]
        G4["me_*.h, par_me_effects.cpp - Mirror's Edge: стекло, punches, carpet, flight"]
        G5["par_metro_take.c - scripted firing для бенчмарка Metro"]
    end
    subgraph OBS["Наблюдение"]
        O1["par_fps.c - хуки Present, поток клавиш, окно, лимит FPS"]
        O2["par_overlay.c, par_overlay_gfx.c, par_overlay_dxgi.c, par_overlay_state.c - карточка в игре"]
        O3["par_prof.c - профилирование simulate, fetchResults, checkResults"]
        O4["par_bench.c - снимок метрик для бенчмарков"]
        O5["par_bg.c - работа игры в фоне, мышь и окно"]
    end
    E1 --> E2
    E1 --> H1
    E1 --> G1
    E1 --> G5
    H1 --> E2
    H1 --> E3
    H1 --> H2
    H1 --> H3
    G1 --> G2
    G2 --> G3
    G1 --> G4
    H1 --> O1
    O1 --> O2
    E2 --> O1
    O3 --> H1
    O4 --> E2
```

Правило зависимостей в `loader` простое и выдержано: **игровые надстройки не знают друг о друге**, они знают
`par_ctl.h` и `par.c`. Поэтому файл вроде `par_bl2_live_embers.c` можно выключить из сборки без расчёта
побочных эффектов; `build.bat` перечисляет все единицы перевода явно.

### tools — 11 180 строк: панель и вспомогательные скрипты

| Файл | Строк | Роль |
| --- | --- | --- |
| `tools/UnhobbleX/UnhobbleX.cs` | 2 894 | окно, `Off` со смещениями, `Block`, графики, ползунки, сохранение настроек |
| `tools/UnhobbleX/Games.cs` | 2 395 | каталог игр, поиск установок, установка и удаление loader, конфиги, `Installer.DefaultThreads` |
| `tools/UnhobbleX/Benchmarks.cs` | 1 324 | прогоны, запись метрик, блокировка режима на время замера |
| `tools/UnhobbleX/Scenes.cs` | 833 | тест-сцены, кнопка «прогнать сценарий» |
| `tools/UnhobbleX/Overlay.cs` | 336 | переключатель и позиция оверлея на стороне панели |
| `tools/UnhobbleX/BenchmarkVideo.cs` | 283 | склейка видео замера, находит `ffmpeg` в трёх ступенях |
| `tools/UnhobbleX/RunExplanation.cs` | 270 | объяснение, почему прогон не получился |
| `tools/UnhobbleX/Modes.cs` | 265 | чистая логика режимов: что игра предлагает, что пишет в блок |
| `tools/UnhobbleX/OverlayPicker.cs`, `Shortcuts.cs` | 231 + 231 | выбор позиции карточки, редактор клавиш |
| `tools/UnhobbleX/MiniGame.cs` | 292 | сборка аргументов и запуск мини-игры |
| `tools/UnhobbleX/Cores.cs` | 143 | топология ЦП, эвристики числа потоков, виджет ядер |
| `tools/UnhobbleX/Mafia2Profile.cs`, `DataFolder.cs`, `LaunchGuard.cs` | 134 + 107 + 101 | профиль Mafia II, каталог данных, защита двойного запуска |
| `tools/release.py`, `tools/audit_public_release.py`, `tools/GamePaths.ps1`, `tools/SceneDisplay.ps1` | — | сборка релиза, проверка приватности, поиск путей игр |

### playground, scripts, release

- `playground/standalone` — 80 файлов, мини-игра на Jolt с собственными решателями: это и верификация, и стенд
  для замеров без игры. `playground.cpp` — 2 048 строк.
- `playground/independent` — 12 файлов: тот же физический слой без ассетов, собирается CMake и Ninja, тянет Jolt
  из сети, содержит `fluid_bench.cpp` — источник чисел для этапа поддержки стенда.
- `scripts/` — 22 файла: 13 сценариев PowerShell, два теста на Python, тест на C, тест на C#, один `.bat` и четыре
  JSON-манифеста прогонов — тест-сцены игр, лаунчер с фиксированными настройками, тесты клавиш и релизных проверок.
- `release/` — allowlist публичного экспорта и проверки; `SceneCatalog.json` в корне — контракт
  «игра → id → пути → сцены» между панелью и скриптами.

## 6. Три сквозных механизма, на которых держится всё

1. **Файл-переключатель вместо настройки в реестре.** Поведение loader выбирается наличием файла рядом с DLL:
   `physx_par.txt` (потоки и пороги), `par_nofps.txt`, `par_nokeys.txt`, `par_trace.txt`, `par_overlay.txt`,
   `physx_core.txt`, `unhobblex_shortcuts.txt` (`loader/physx_loader.c:267`, `loader/par_fps.c:406`,
   `loader/par_ctl.c:174`). Плюс те же вещи переменными окружения `PXPAR*` — для сценариев.
2. **Общий блок как единственный живой контракт.** `ParCtl` на фиксированных смещениях, синхронизируется
   двумя способами одновременно: `C_ASSERT(offsetof(...))` на стороне C и константами `Off.*` на стороне C#.
   Подробно — W2.
3. **Хук с «родной» копией инструкции.** Каждая подстановка сохраняет сброшенные байты в trampoline и
   возвращает управление в ядро, поэтому Exact-режим обещает те же результаты, что и оригинал. Там, где
   результат меняется сознательно, это уже Enhanced или Pro Max, и отдельная ветка логики.

## 7. Риски и находки

| Находка | Где | Серьёзность | Комментарий |
| --- | --- | --- | --- |
| Панель принимает только `version == 4` | `tools/UnhobbleX/UnhobbleX.cs:300` | средняя | Совместимость по смещениям держится числом версии, но диалога «мой loader новее» нет: пользователь видит «Waiting for a game» и не понимает, что несборка |
| Пороги разбиения применяются не всеми путями одинаково | `loader/par.c:655`, `loader/par_280.c:217`, `loader/par_cloth.c:1389` | средняя | `target_us`, `split_min`, `max_k` читаются только на fluid-пути; 2.8.0-путь и cloth учитывают лишь `min_us`, поэтому одна настройка меняет поведение не везде |
| Игра с повышенным уровнем доступа молча остаётся без блока | `tools/UnhobbleX/UnhobbleX.cs:303` | низкая | `catch (Exception)` гасит и `AccessDenied`, и «нет такого файла»; подсказка про запуск от администратора есть в `RunExplanation`, но не в этом месте |
| Патч по RVA без проверки байтов перед записью | `loader/par.c:222`, `loader/par.c:1196` | высокая по последствиям | Защита есть, но частичная: сверка ядра по размеру и контрольной сумме выполняется не для всех путей, а для отдельных вариантов |
| Двойной источник истины для «живости» | `ParCtl.heartbeat` инкрементируется в `loader/par.c:649`, `loader/par_280.c:165`, `loader/par_bl2.c:267`, `loader/par_cloth.c:1382` | низкая | Счётчик вызовов стадии, а не время: игра на паузе выглядит как «нет связи», хотя процесс жив |

## 8. Что читать дальше

- Протокол и смещения — [02-interfaces-and-protocol.md](02-interfaces-and-protocol.md).
- Ядро loader: инициализация, пул, хуки — `03-loader-core.md` (W3).
- Версии PhysX и чем отличается Exact — `04-loader-physx-versions.md` (W4).
