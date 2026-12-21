# W2 · Интерфейсы: протокол панель ↔ loader и все смещения `ParCtl`

Это самая плотная волна: без неё `loader` читается как набор магических чисел, а панель — как список полей без
назначения. Здесь собрано всё, что две стороны говорят друг другу: три блока общей памяти, полная карта смещений,
правила рукопожатия при старте, кодирование слов, автомат оверлея, формат файла клавиш и порядок записей при
смене режима.

Канон раскладки — `loader/par_ctl.h`, его зеркало на C# — класс `Off` в `tools/UnhobbleX/UnhobbleX.cs:263`.
Согласованность обеспечена дважды: 30 проверок `C_ASSERT(offsetof(...))` в `loader/par_ctl.c:10` и совпадающие
константы `Off`. Раскладка меняется только вместе с числом `PARCTL_VERSION`.

## Содержание

1. [Три блока общей памяти](#1-три-блока-общей-памяти)
2. [Карта смещений `ParCtl`](#2-карта-смещений-parctl)
3. [Семантика режимов: один источник правды](#3-семантика-режимов-один-источник-правды)
4. [Смена режима: панель против горячих клавиш](#4-смена-режима-панель-против-горячих-клавиш)
5. [Кольца: как из шагов и кадров получается fps](#5-кольца-как-из-шагов-и-кадров-получается-fps)
6. [Автомат состояния оверлея](#6-автомат-состояния-оверлея)
7. [Файл клавиш `unhobblex_shortcuts.txt`](#7-файл-клавиш-unhobblex_shortcutstxt)
8. [Бюджет усилий и границы значений](#8-бюджет-усилий-и-границы-значений)
9. [Риски и находки](#9-риски-и-находки)
10. [Что отсюда следует для этапа поддержки стенда](#10-что-отсюда-следует-для-этапа-поддержки-стенда)

## 1. Три блока общей памяти

| Блок | Имя | Размер | Владелец | Включается | Что несёт |
| --- | --- | --- | --- | --- | --- |
| Управление | `PhysXParCtl_<pid>` | 32 768 Б | loader создаёт, панель дописывает настройки | всегда | статистика, режимы, кольца кадров и шагов |
| События | `PhysXParTrace_<pid>` | 64 + 24 × 65 536 Б | loader | файл `par_trace.txt` рядом с DLL или `PXPAR_TRACE=1` (`loader/par_ctl.c:174`) | трасса: present, шаги, simulate, cloth |
| Тайминги вызовов | `PhysXParCalls_<pid>` | 128 + 48 × 65 536 Б | loader | только `PXPAR_CALL_TRACE=1` (`loader/par_calls.c:28`) | длительность каждой инвокации по видам `PCALL_*` |

Оба диагностических блока — pagefile-backed mappings, живут только пока жив процесс, и **никто их не читает из
коробки**: внешние поля в заголовке (`magic`, `count`) рассчитаны на внешний сборщик. Это явно сказано в логе:
`uninstrumented internal API calls are not recorded; external collector required` (`loader/par_calls.c:36`).

Блок общего памяти называется по шаблону `"PhysXParCtl_%lu"`, где `%lu` — идентификатор процесса игры,
в котором работает loader (`loader/par_ctl.c:50`). Заголовок `ParCtl` пишется в особом порядке, и это
единственная защита от гонки при старте:

```mermaid
sequenceDiagram
    participant L as loader, par_ctl_init
    participant M as mapping блока PhysXParCtl
    participant P as панель, опрос каждые 1 с

    L->>M: CreateFileMappingA на 32768 Б
    M-->>L: адрес, иначе откат на приватный g_local
    L->>M: memset 0, затем version, pid, enabled, threads, пороги
    L->>M: overlay_status = PC_OVL_SUPPORTED до magic
    L->>M: hw_threads, max_threads, dir
    L->>M: magic = PXPC последним словом
    P->>M: OpenExisting, читает magic и version
    M-->>P: совпало - блок принят, иначе null и ждём дальше
```

Порядок здесь не косметика. `overlay_status` ставится **до** `magic` специально: панель никогда не должна увидеть
блок, где magic есть, а статус оверлея ещё нулевой, иначе ноль читается как «loader старше оверлея»
(`loader/par_ctl.c:64`).

## 2. Карта смещений ParCtl

Строки сгруппированы по направлению данных. `L` — пишет loader, `U` — пишет панель, `LU` — пишут обе стороны.

| Смещение | Поле | Кто | Смысл |
| --- | --- | --- | --- |
| `0x00` | `magic` | L | `PXPC`, валидность блока |
| `0x04` | `version` | L | 4; панель принимает только четвёрку |
| `0x08` | `game` | L | id игры: 0 нет, 1 Metro, 2 BL2, 3 Arkham Asylum, 4 Mirror's Edge, 5 Cryostasis, 6 Mafia II, 7 Arkham City |
| `0x0C` | `hook_ok` | L | хук встал; ставится вместе с `game` в `par_ctl_set_game` |
| `0x10` | `pid` | L | процесс-владелец |
| `0x14` | `heartbeat` | L | счётчик шагов стадии, а не время |
| `0x18` | `enabled` | U | главный выключатель CPU-хуков |
| `0x1C` | `threads` | U | потоков всего, включая вызывающий |
| `0x20` | `min_us` | U | дешевле этого — считаем серийно |
| `0x24` | `target_us` | U | нижний размер задачи |
| `0x28` | `split_min` | U | выше этого частиц — делим всегда |
| `0x2C` | `max_k` | U | максимум кусков на пакет |
| `0x30` | `log_stats` | U | писать статистику в лог |
| `0x34` | `pad0` | — | выравнивание |
| `0x38` | `max_threads` | L | жёсткий потолок loader'а, всегда 32 |
| `0x3C` | `hw_threads` | L | `GetSystemInfo().dwNumberOfProcessors` |
| `0x40` | `calls_par`, `calls_small`, `calls_busy`, `calls_off` | L | сколько шагов ушло в параллель, в серийку из-за размера, застало пул занятым, при выключенном хуке |
| `0x50` | `fluids_sph`, `fluids_nopi`, `fluids_other`, `fluids_hw` | L | методы `createFluid`, в том числе аппаратные |
| `0x60` | `last_packets`, `last_particles`, `last_tasks`, `last_woken` | L | последний параллельный шаг |
| `0x70` | `last_wall_ms`, `last_work_ms`, `last_maxthr_ms`, `last_pred_ms` | L | стенка, суммарная работа, худший поток, прогноз |
| `0x80` | `avg_par_ms`, `avg_off_ms`, `avg_small_ms`, `avg_speedup` | L | сглаженные средние, коэффициент EMA 0.02 |
| `0x90` | `avg_eff`, `peak_work_ms`, `peak_wall_ms` | L | эффективность в процентах, пики |
| `0x9C` | `last_kind` | L | 0 — пакеты флюида, 1 — cloth-объекты |
| `0xA0` | `hist_total` | L | монотонный счётчик, по нему индекс кольца |
| `0xA4` | `cloth_single`, `cloth_below`, `cloth_unsup`, `cloth_shared`, `cloth_noscale` | L | почему cloth остался серийным |
| `0xB8` | `overlay_mode` | LU | 0 выключен, иначе включён |
| `0xBC` | `overlay_status` | L | `PC_OVL_SUPPORTED` или код состояния |
| `0xC0` | `fluid_peak_particles`, `fluid_observations` | L | счётчики нагрузки BL2, включая серийные шаги |
| `0xC8` | `workload_stats_version` | L | версия этих счётчиков |
| `0xCC` | `effects_mode` | U | 0 оригинальные эффекты, 1 расширенные |
| `0xD0` | `effects_status` | L | мост SDK: 0 нет, 1 готов, 2 работает, 3 упал |
| `0xD4` | `effects_multiplier` | L | применённый косметический множитель |
| `0xD8` | `effects_schema`, `effects_backend`, `effects_caps`, `effects_active_caps`, `effects_perf_flags` | L | рукопожатие Mode 3: версия, CPU или GPU или гибрид, возможности, активные bits, что измеряется |
| `0xEC` | `effects_controller_ms`, `effects_apply_ms`, `effects_discover_ms`, `effects_gpu_sim_ms`, `effects_gpu_render_ms` | L | тайминги моста; ноль означает «нет данных», если соответствующий бит `effects_perf_flags` не стоит |
| `0x100` | `effects_sprite_modules`, `effects_goo_lods`, `effects_batch_emitters`, `effects_parameter_writes` | L | счётчики событий, не живые числа частиц |
| `0x110` | `effects_smoothed_frame_ms` | L | вход адаптивного контроллера |
| `0x114` | `bl2_adaptive_mode`, `bl2_adaptive_schema` | LU | Adaptive 60: 0 максимум, 1 адаптив; schema нативного протокола = 1 |
| `0x11C` | `bl2_adaptive_quality` | L | 0..2, выше 1 — richer goo |
| `0x120` | `bl2_adaptive_limit` | L | текущий потолок частиц на пул goo |
| `0x124` | `bl2_adaptive_frame_ms` | L | сглаженный кадр для BL2-адаптации, 0 = нет данных |
| `0x128` | `bl2_adaptive_removed` | L | сколько старых частиц удалено досрочно, накопительно |
| `0x12C` | `sound_schema`, `sound_muted` | LU | schema 1 = звуки режимов принадлежат loader; mute — запрос панели |
| `0x134` | `effects_promax` | U | 1 = Pro Max, читается только вместе с `enabled` и `effects_mode == 1` |
| `0x138` | `overlay_pos` | LU | где сидит карточка; 0 = loader без позиции |
| `0x13C` | `physx_processor` | L | что получила игра при создании SDK |
| `0x140` | `budget_schema`, `budget_mode`, `budget_fixed`, `budget_fps`, `budget_bench` | LU | бюджет усилий cloth и goo |
| `0x154` | `benchmark_mode_lock` | U | пока ненулевое — ручная смена режима запрещена |
| `0x158` | резерв до `0x200` | — | |
| `0x200` | `hist[512]` | L | кольцо шагов: `{float ms; unsigned flags}` |
| `0x1200` | `dir[260]` | L | папка loader'а — нужен панели для «сохранить как default» |
| `0x1304` | резерв до `0x1400` | — | |
| `0x1400` | `fps_src`, `frames_total`, `clock_ms`, `fps_state` | L | состояние счётчика кадров |
| `0x1410` | `frames[2048]` | L | кольцо кадров Present; `0x1410 + 2048×12 = 0x7410`, остаток до `0x8000` — резерв |

### Кодирование слов, где в одном поле несколько смыслов

| Поле | Биты | Значение |
| --- | --- | --- |
| `hist[i].flags` | — | `PC_FLAG_PAR` 1 — шаг в параллели, `PC_FLAG_SMALL` 2 — хук включён, работы мало, `PC_FLAG_OFF` 3 — хук выключен |
| `frames[i].flags` | 31 | маркер метаданных кадра `PC_FRAME_MODE_INFO` |
| | 0 | `enabled` |
| | 1–3 | режим: 0 Off, 1 Exact, 2 Enhanced, 3 Pro Max, 4 GPU |
| | 4–5 | `effects_status & 3` |
| | 8–13 | потоков, маска 63 |
| `overlay_status` | 8 | `PC_OVL_SUPPORTED`; младший байт — код `PC_OVL_*` |
| `overlay_pos` | 31 | `PC_OVL_POS_SET`; 16–30 y, 0–15 x в промилле экрана |
| `physx_processor` | 8 | `PC_PROC_KNOWN`; 0–1 фактический процессор, 4–5 запрос |
| `fps_state` | 0..6 | d3d9 Present перехвачен, DXGI Present перехвачен, попытка хука упала, `par_nofps.txt`, `par_nokeys.txt`, нативная F7, схема F7 и F8; bit 7 — файл клавиш поддерживается |

Сборка флага кадра одним выражением — `loader/par_ctl.c:156`. packing `overlay_pos` в одно слово сделан именно
ради атомарности: читатель не может увидеть x от одной позиции и y от другой (`loader/par_overlay_state.h:19`).

## 3. Семантика режимов: один источник правды

`par_ctl_mode_level` (`loader/par_ctl.h:125`) и панельная `ModeView.From`
(`tools/UnhobbleX/Modes.cs:159`) реализуют одну и ту же таблицу решений; обе читают одни и те же слова блока.

| Условие | Уровень | Как панель это называет |
| --- | --- | --- |
| `physx_processor` знает и равен GPU | 4 | PhysX на видеокарте, NVIDIA путь |
| `hook_ok == 0` | −1 | «PhysX hook not active» |
| `enabled == 0` | 0 | 1 · Original PhysX |
| Exact, если Enhanced игрой не предлагается или `effects_mode == 0` | 1 | 2 · UnhobbleX |
| `effects_promax != 1` или игра без Pro Max | 2 | 3 · UnhobbleX+ |
| `effects_promax == 1` и игра BL2 или Mirror's Edge | 3 | 4 · UnhobbleX Max |

Порядок проверок в функции значим: GPU идёт первым, потому что на GPU внутри игры может лежать свежая сборка
ядра NVIDIA, про которую наши CPU-хуки ничего не знают.

### Порядок записей при выборе режима

Запись трёх полей — не атомарна, поэтому важен **порядок**, и он зафиксирован в одном месте:
`ModeView.Writes` (`tools/UnhobbleX/Modes.cs:115`), а горячие клавиши в игре повторяют его руками
(`loader/par_fps.c:374`).

```mermaid
graph LR
    subgraph UP["Включение Pro Max"]
        A1["enabled = 1"] --> A2["effects_mode = 1"] --> A3["effects_promax = 1"]
    end
    subgraph UP2["Включение Enhanced"]
        B1["effects_promax = 0"] --> B2["enabled = 1"] --> B3["effects_mode = 1"]
    end
    subgraph DOWN["Выключение или Exact"]
        C1["effects_promax = 0"] --> C2["effects_mode = 0"] --> C3["enabled = 0 или 1"]
    end
```

Правило, из которого растёт этот порядок: мост SDK реагирует на связку «`enabled` и `effects_mode == 1`» и сам
сбрасывает `effects_mode`, если такой просьбы нет. Значит пара никогда не должна читаться как
`enabled = 0, effects_mode = 1` — иначе мост отменит запрос на середине. Pro Max включается последним и
снимается первым, чтобы более слабая просьба по дороге не выглядела как Pro Max.

Отдельно: при выборе Enhanced или Pro Max в Borderlands 2 сначала выставляется `bl2_adaptive_mode`
(1 в Enhanced, 0 в Pro Max), и только потом записываются режимы — `loader/par_fps.c:374` и
`ModeView.AdaptiveDefault` (`tools/UnhobbleX/Modes.cs:101`).

## 4. Смена режима: панель против горячих клавиш

```mermaid
sequenceDiagram
    actor U as Пользователь
    participant MS as ModeSwitch в панели
    participant MV as ModeView
    participant BL as Block Write
    participant CTR as ParCtl в процессе игры
    participant KT as key_thread внутри игры
    participant BR as мост SDK и ядро

    U->>MS: клик по сегменту или Space
    MS->>MV: выбор из Choices
    MS->>BL: SelectMode, Writes по смещениям 18 CC 134
    BL->>CTR: три записи в порядке из раздела 3
    U->>KT: F6 в игре
    KT->>CTR: читает mode_level, считает want
    KT->>CTR: пишет те же три поля тем же порядком
    CTR-->>BR: на следующем шаге стадии мост видит новый запрос
    BR->>CTR: effects_status, effects_multiplier, адаптивные поля
    CTR-->>BL: панель опрашивает блок и перерисовывает подпись
```

Клавиши в игре (`loader/par_fps.c:345`): `F5` предыдущий режим, `F6` следующий, `Ctrl+Alt+P` переключатель,
`F8` оверлей, `F7` подробности, `Ctrl+Alt+M` переставить карточку. Поток клавиш опрашивает состояние каждые
15 мс и действует **только когда окно игры в фокусе** — иначе панель перехватывает то же нажатие глобально.

Три условия, при которых клавиша ничего не сделает:

- `hook_ok == 0` — хук не встал, `mode_level` даёт −1;
- игра на GPU PhysX — `par_ctl_on_gpu` истинно, CPU-режимы недоступны;
- `benchmark_mode_lock != 0` — панель ведёт замер с зафиксированным режимом (`tools/UnhobbleX/Benchmarks.cs`
  пишет `0x154`, и та же проверка стоит в панели: `tools/UnhobbleX/UnhobbleX.cs:2259`).

## 5. Кольца: как из шагов и кадров получается fps

`par_ctl_push` (`loader/par_ctl.c:92`) пишет каждый вызов стадии в `hist[i]`, `i = hist_total % 512`, и
обновляет средние экспоненциально с коэффициентом 0.02. `par_ctl_frame` (`loader/par_ctl.c:127`) вызывается из
хуков Present и решает две задачи:

1. **Выбрать главное окно.** До четырёх источников present сравниваются по числу кадров за 2 секунды; победитель
   становится `primary`, и только его кадры идут в кольцо. Это нужно, чтобы оверлей игры или второе окно не
   испортили счётчик fps.
2. **Записать кадр.** `ms` — дельта от предыдущего present этого же окна, `t_ms` — с момента создания блока,
   `flags` — метаданные режима из таблицы выше.

Панель пересчитывает из кольца статистику: fps за последнюю секунду, среднее и 1%-просадку за окно, отбрасывая
кадры длиннее 2000 мс как загрузочные (`tools/UnhobbleX/UnhobbleX.cs:351`).

## 6. Автомат состояния оверлея

Единственное состояние — одно слово `overlay_status`, меняется только interlocked-операциями, поэтому гонка
потоков не может оставить «полуправильное» значение. «Недоступен» выводится из слова, второго флага нет
(`loader/par_overlay_state.h:27`).

```mermaid
stateDiagram-v2
    [*] --> WAITING: ovs_attach ставит SUPPORTED и WAITING
    WAITING --> ACTIVE: отрисована карточка
    ACTIVE --> WAITING: выключен или кадр не идёт
    WAITING --> NO_DXGI: back buffer не принимает карточку
    WAITING --> NO_HOOK: Present не перехвачен
    WAITING --> NO_FPS: par_nofps.txt выключил хуки
    NO_DXGI --> WAITING: кадр пришёл рабочим путём
    NO_HOOK --> WAITING: кадр пришёл другим хуком
    WAITING --> FAILED: исключение или повторяющиеся сбои D3D
    ACTIVE --> FAILED: то же
    FAILED --> [*]: до конца запуска
```

Правило деградации: пока состояние `NO_DXGI`, `NO_FPS` или `NO_HOOK`, loader держит `overlay_mode` в нуле, и
панель показывает переключатель недоступным, а не «выключенным по желанию пользователя»
(`loader/par_overlay_state.h:9`). `FAILED` — финальный: его не перекрывает ни одна другая запись.

Для стенда с гибридной выдаче этот автомат — точка интереса: `NO_DXGI` на практике означает «выбрали не тот
адаптер или формат буфера», и разбор выбора адаптера отнесён в `07-overlay.md`, а проверка на железе — в
этап D4.

## 7. Файл клавиш unhobblex_shortcuts.txt

Формат парсит `par_shortcut` (`loader/par_shortcuts.h:20`), причём читает его и loader, и панель, и мини-игра —
общая часть `par_shortcuts.h` намеренно не содержит ни обращений к игре, ни смещений протокола
(`loader/par_shortcuts.h:1`).

```
UnhobbleX shortcuts 1
flight <0 или 1>
<id> <value>            для id от 0 до 14, строго по порядку
```

Поле `value`: младший байт — виртуальный клавиша, биты 8–10 — модификаторы (Alt 0x100, Ctrl 0x200, Shift 0x400),
`0x10000` — действие включено. Порядок действий фиксирован: `PK_PREV, PK_NEXT, PK_OVERLAY, PK_DETAILS,
PK_TOGGLE, PK_POSITION, PK_RECORD, PK_RISE, PK_DESCEND, PK_BOOST, PK_CANCEL, PK_FORWARD, PK_BACK, PK_LEFT,
PK_RIGHT`. Дефолты — `F5, F6, F8, F7, Ctrl+Alt+P, Ctrl+Alt+M, F9, Alt+Space, Alt+C, Alt+Shift, Alt+Ctrl,
W, S, A, D`.

Валидация жёсткая, файл с любой ошибкой молча игнорируется целиком и остаются дефолты: заголовок обязан
совпасть, `flight` — 0 или 1, id идут по порядку, клавиша не меньше 8, модификаторы разрешены только для
полётных действий, а для `PK_RISE` и выше запрещены одиночные Ctrl, Shift и Alt. Плюс проверка на дубликаты:
две включённые клавиши не могут совпадать с точностью до модификаторов.

Файл перечитывается не чаще раза в 500 мс под SRW-lock, и читается полным путём через `GetModuleFileNameW` —
то есть работает и в папке с пробелами, и в путях длиннее `MAX_PATH` (`loader/par_shortcuts.h:29`).

## 8. Бюджет усилий и границы значений

Выражения, которые калибруют числа с обеих сторон, живут в заголовке, чтобы панель и loader не разъезжались:

- `par_budget_fixed` (`loader/par_ctl.h:118`): приоритет у `budget_bench` (замок бенчмарка), иначе
  `budget_mode == 1` даёт `budget_fixed` с дефолтом 70, иначе 0 = адаптивный режим. Итог всегда в диапазоне
  40..100 процентов.
- `par_budget_fps` (`loader/par_ctl.h:123`): 0 читается как 60, диапазон 30..240.
- `par_ctl_on_gpu` (`loader/par_ctl.h:124`): известен процессор и он GPU.

Панель ограничивает ползунок потоков отдельно: `ThreadLimit = max(2, min(32, hw_threads))`
(`tools/UnhobbleX/UnhobbleX.cs:2530`), где `hw_threads` берётся из блока, а при отсутствии блока —
`Environment.ProcessorCount`. На стороне loader'а потолок жёстче по смыслу, а не по числу: `want` обрезается до
`MAX_WORKERS + 1` = 32 (`loader/par.c:658`, `loader/par_280.c:185`), Cloth-ветка до `MAX_CW + 1`
(`loader/par_cloth.c:1383`), 2.7.3-динамическая — до `DY_MAXW` = 32 (`loader/par_273_dyn.c:380`).

## 9. Риски и находки

| № | Находка | Где | Последствие |
| --- | --- | --- | --- |
| 1 | Четыре пороги читаются заново на каждом шаге, но не всеми путями | `loader/par.c:655`, `loader/par_bl2.c:281`, `loader/par_280.c:217`, `loader/par_cloth.c:1389` | ползунки панели живые; однако `target_us`, `split_min` и `max_k` действуют только на fluid-пути, а 2.8.0-путь и cloth берут лишь `min_us` — одна настройка даёт разный эффект для разных стадий |
| 2 | Панель отвергает любой блок с `version != 4` | `tools/UnhobbleX/UnhobbleX.cs:300` | несборка выглядит как «нет игры»; сообщение не отличается от «block ещё не создан» |
| 3 | `heartbeat` — счётчик вызовов стадии | `loader/par.c:649`, `loader/par_cloth.c:1382` | игра на паузе или в меню, где физика не считается, теряет «живость» для панели |
| 4 | `par_call_end` пишет события только для Mafia II и Metro | `loader/par_calls.c:41` | трасса `PXPAR_CALL_TRACE=1` в других играх остаётся пустой без единого предупреждения |
| 5 | `ParCtl` открыт панелью на запись целиком | `tools/UnhobbleX/UnhobbleX.cs:298` | правка счётчиков статистики возможна и не защищена; риск не злонамеренный, а случайный: опечатка в смещении на панели перезапишет статистику |
| 6 | Ноль в `effects_*_ms` двусмысленен | `loader/par_ctl.h:84` | значение читается как «нет данных» только если проверён соответствующий бит `effects_perf_flags`; панели это приходится помнить |
| 7 | Файл клавиш молча откатывается на дефолты | `loader/par_shortcuts.h:40` | одна неверная строка — и пользователь не понимает, почему его клавиша не работает; лог не пишется |
| 8 | `bl2_adaptive_*` и `budget_*` — две независимые адаптивности | `loader/par_ctl.h:87`, `loader/par_ctl.h:96` | для BL2 переключатель режима живёт в `bl2_adaptive_mode`, а бюджет — в `budget_*`; логика смешивается при чтении UI |

## 10. Что отсюда следует для этапа поддержки стенда

- `hw_threads` и `max_threads` — те самые два поля, через которые железо попадает в интерфейс: панельный
  потолок ползунка и потолок loader'а. На 8 логических процессорах i7-4790K потолок = 8, и эвристики 12
  из `tools/UnhobbleX/Cores.cs` на этом стенде физически неприменимы (этап D1).
- `effects_backend` и `effects_perf_flags` покажут, есть ли GPU-путь на RTX 3060 Ti, и именно по ним решается,
  что оверлей должен выбирать адаптер вывода, а не первый (этап D4).
- `physx_processor` — поле, по которому видно, что настройки NVIDIA поставили игру на GPU и CPU-хуки
  выключились сами; на стенде с PhysX на 3060 Ti это надо проверять отдельным прогоном (этап D5).
