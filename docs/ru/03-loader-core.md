# Волна W3 — ядро loader'а: подстановка DLL, хуки, пул потоков, наблюдение

Покрытие: [loader/physx_loader.c](../../loader/physx_loader.c) (506 строк), [loader/par.c](../../loader/par.c) (1205),
[loader/par_ctl.c](../../loader/par_ctl.c) (инициализация блока), [loader/par_prof.c](../../loader/par_prof.c) (181),
[loader/par_fps.c](../../loader/par_fps.c) (430), [loader/par_bg.c](../../loader/par_bg.c) (300),
[loader/par_sound.c](../../loader/par_sound.c) (46), [loader/par_bench.c](../../loader/par_bench.c) (46),
[loader/par_load.h](../../loader/par_load.h) (17), [loader/par_calls.c](../../loader/par_calls.c).
Протокол блока `ParCtl` и порядок переключения режимов разобраны в [02-interfaces-and-protocol.md](02-interfaces-and-protocol.md);
здесь — как loader устроен внутри процесса игры.

## Содержание

1. [Что делает эта часть проекта](#1-что-делает-эта-часть-проекта)
2. [Класс-диаграмма: структуры ядра `par.c`](#2-класс-диаграмма-структуры-ядра-parc)
3. [Дерево инициализации и путь поиска ядра](#3-дерево-инициализации-и-путь-поиска-ядра)
4. [`par_install`: распознавание ядра и установка главного хука](#4-par_install-распознавание-ядра-и-установка-главного-хука)
5. [Пул рабочих потоков и решение «дробить или нет»](#5-пул-рабочих-потоков-и-решение-дробить-или-нет)
6. [Точный кэш ответов tree-query](#6-точный-кэш-ответов-tree-query)
7. [Наблюдение: профилировщик PhysX, вызовы, бенчмарк](#7-наблюдение-профилировщик-physx-вызовы-бенчмарк)
8. [Учёт кадров: `par_fps.c`](#8-учёт-кадров-par_fpsc)
9. [Фоновый режим: `par_bg.c`](#9-фоновый-режим-par_bgc)
10. [Звуковые сигналы режима: `par_sound.c`](#10-звуковые-сигналы-режима-par_soundc)
11. [Лог и диагностика](#11-лог-и-диагностика)
12. [Интерфейсы волны](#12-интерфейсы-волны)
13. [Риски и находки](#13-риски-и-находки)
14. [Что волна даёт для этапа D](#14-что-волна-даёт-для-этапа-d)

## 1. Что делает эта часть проекта

Loader — это 32-битная `PhysXLoader.dll`, которую игра грузит вместо настоящего файла NVIDIA. Три вещи происходят
в одном месте:

1. **Проксис экспортов.** DLL отдаёт те же имена, что оригинал: `NxCreatePhysicsSDK`, `NxCreatePhysicsSDKWithID`,
   `NxGetCookingLib` и остальные ([loader/physx_loader.c:403](../../loader/physx_loader.c#L403),
   [:431](../../loader/physx_loader.c#L431), [:439](../../loader/physx_loader.c#L439)). Внутри она находит настоящее
   `PhysXCore.dll` и вызывает его `NpCreatePhysicsSDK`.
2. **Параллелить физику.** Определив версию ядра, loader патчит в памяти процесса одну функцию — цикл раздачи
   пакетов жидкости по адресу `core+0xce60` ([loader/par.c:647](../../loader/par.c#L647)) — и несколько точек
   tree-query, плюс ставит хуки на vtable сцены для наблюдения.
3. **Держать обратную связь.** Считает кадры через `Present` ([loader/par_fps.c:76](../../loader/par_fps.c#L76)),
   отвечает на горячие клавиши, пишет лог `physx_loader.log`, рисует карточку оверлея, озвучивает смену режима.

Граница ответственности проста: панель только пишет в общий блок и читает из него; весь код, трогающий память игры,
живёт здесь, в loader'е, и почти всё обёрнуто в `__try/__except`.

## 2. Класс-диаграмма: структуры ядра par.c

```mermaid
classDiagram
    class ShadowLayout {
        +unsigned head
        +unsigned tail_from
        +unsigned tail_to
        +unsigned bytes
    }
    class Task {
        +void pkt
        +double pred
        +LONGLONG dt
        +unsigned n
        +unsigned pn
        +unsigned owner
        +unsigned k
    }
    class Clone {
        +unsigned char obj[0x48]
        +unsigned char cell[16]
        +unsigned char node[MAX_SHAPES][16]
    }
    class Job {
        +void self
        +void pkts
        +unsigned count
        +float dt
        +int active
    }
    class Worker {
        +HANDLE th
        +HANDLE go
        +HANDLE done
        +unsigned char shadow
        +int slot
        +LONGLONG lat
    }
    class PredEnt {
        +void owner
        +short x
        +short y
        +short z
        +unsigned short n
        +float us
        +unsigned stamp
    }
    class QCEnt {
        +LONG seq
        +unsigned stamp
        +unsigned iid
        +unsigned c_3
        +unsigned w0
        +unsigned w1
    }
    class QIRec {
        +LONG id
        +unsigned model
        +unsigned fp
        +unsigned fin
        +unsigned re[12]
    }
    class QCS {
        +unsigned long long hit
        +unsigned long long miss
        +QCS* next
        +unsigned* buf
        +QCMemo memo
    }
    class QueryMap {
        +int variant
        +unsigned query_rva
        +unsigned ret_rva
        +unsigned char sig[14]
        +unsigned resize_rva
    }
    class LargeShapePlan {
        +unsigned nodes
        +unsigned reason
    }
    Worker "1" --> "1" Job : читает
    Task "1" --> "0..1" Clone : делает копию пакета
    Task ..> PredEnt : предсказание стоимости
    QCEnt "1" --> "1" QIRec : интернованная идентичность
    QCS "1" --> "16" QCMemo : тайник отпечатка меша
    ShadowLayout ..> Worker : тень контекста коллайдера
    QueryMap ..> QCEnt : задаёт адреса кэша
    LargeShapePlan ..> Task : план дробления крупного шейпа
```

Пояснение к схеме. `Worker` — это один поток-помощник: у него своя ручка `go`, своя `done` и своя **тень контекста
коллайдера** (`shadow`), собранная по раскладке `g_layout283 = 88h, 200h, 230h, 240h`
([loader/par.c:47-48](../../loader/par.c#L47)). Тень нужна потому, что исходная функция пишет в поля коллайдера
«найденные контакты» и «временная когерентность»; параллельные потоки не должны зти поля делить. `Clone` — копия
пакета частиц (объект 72 байта, 16 байт ячейки, до `MAX_SHAPES = 128` узлов сцен) для задач, где пакет
модифицируется ([loader/par.c:84](../../loader/par.c#L84)). `PredEnt` — запись обучаемого предсказателя стоимости
(20 байт, таблица `g_pred[16384]`, ключ — владелец плюс координаты ячейки,
[loader/par.c:112-126](../../loader/par.c#L112)). `QCEnt`/`QIRec`/`QCS` — точный кэш ответов tree-query из
[loader/par.c:355-397](../../loader/par.c#L355).

## 3. Дерево инициализации и путь поиска ядра

```mermaid
flowchart TD
    A["Loader.load: игра вызывает LoadLibrary PhysXLoader.dll"] --> B["DllMain PROCESS_ATTACH / loader/physx_loader.c:488"]
    B --> C["создать physx_loader.log и критическую секцию"]
    C --> D["AddVectoredExceptionHandler veh / physx_loader.c:55"]
    D --> E["par_bg_start dir / loader/par_bg.c:262, файл par_bgactive.txt"]
    D --> F["par_bl2_ue3_start dir / только Borderlands 2 по PXPAR_BL2_UE3"]
    D --> G["par_metro_take_start dir / только Last Light по par_metro_take.txt"]
    H["игра вызывает NxCreatePhysicsSDK"] --> I["get_core: найти и загрузить PhysXCore.dll / physx_loader.c:160"]
    I --> J["publish_processor: спросить getHWVersion / стр. 293"]
    J --> K["par_install core dir / par.c:1035"]
    K --> L["par_ctl_init: создать блок PhysXParCtl / par_ctl.c:58"]
    L --> M["par_trace_init и par_calls_init"]
    L --> N["par_fps_start / par_fps.c:389"]
    N --> O["поток fps: хук d3d9 и dxgi / par_fps.c:309"]
    N --> P["поток key: горячие клавиши / par_fps.c:345"]
    N --> Q["par_sound_init / par_sound.c:40"]
    K --> R["распознавание сборки ядра по сигнатурам и CRC"]
    R --> S["установка trampoline на core+0xce60 / par.c:1125"]
    S --> T["установка хука tree-query или кэша / par.c:1141"]
    T --> U["par_cloth_install, par_283_tri_install, ll_debris_install / par.c:1199"]
```

Порядок важен: `DllMain` работает под **loader lock**, поэтому там делаются только те шаги, которые обязаны случиться
до создания окна игрой (`par_bg_start` — до `CreateWindow`). Настоящая установка хуков происходит **лениво**, в момент
первого вызова `NxCreatePhysicsSDK`, когда ядро уже можно прочитать
([loader/physx_loader.c:217](../../loader/physx_loader.c#L217)).

### 3.1 Как ищется `PhysXCore.dll`

Функция `get_core` ([loader/physx_loader.c:160-190](../../loader/physx_loader.c#L160)) перебирает варианты в таком порядке:

1. **Родной файл рядом с loader'ом** — локальная копия ядра, версия должна совпасть с запрошенной игрой.
2. **Закреплённая папка** `UnhobbleX_PhysX\v<версия>` — то, что панель скачала и разложила.
3. **Установленный рантайм NVIDIA**, если `runtime_first()` ответил «да»: проверка идёт по переменной окружения
   `PXPAR_PHYSX_PROCESSOR` и по файлу `physx_core.txt`, а также по настройке NVIDIA
   ([loader/physx_loader.c:272-279](../../loader/physx_loader.c#L272), [:236](../../loader/physx_loader.c#L236)).
4. **Таблица GUID** установленного рантайма PhysXUpdateLoader — поиск по `HKLM`-регистрации
   ([loader/physx_loader.c:342-386](../../loader/physx_loader.c#L342)).

Публикация результата: `publish_processor` пишет в блок поле `physx_processor`, и если ядро отдало GPU,
**принудительно гасит CPU-хук** — `g_ctl->enabled = 0`
([loader/physx_loader.c:293-298](../../loader/physx_loader.c#L293)). Это точка, где «PhysX на видеокарте» из панели
становится фактом для остального loader'а.

## 4. par_install: распознавание ядра и установка главного хука

```mermaid
flowchart TD
    A["par_install core dir / par.c:1035"] --> B["n из physx_par.txt или PXPAR / стр. 1040"]
    B --> C{"PXPAR_NOHOOK равен 1"}
    C -->|да| D["выйти: ядро работает как есть / стр. 1045"]
    C -->|нет| E{"включено ли / enabled"}
    E -->|нет| F["спящий режим: n = min логических, 8; минимум 2 / стр. 1047"]
    E -->|да| G["n из файла или переменной"]
    F --> H["par_ctl_init enabled n stats dir / par_ctl.c:58"]
    G --> H
    H --> I["посеять пороги из PXPAR_MINUS, PXPAR_TARGET, PXPAR_SPLIT, PXPAR_MAXK / стр. 1056"]
    I --> J{"ветка ядра"}
    J -->|Borderlands 2| K["par_bl2_try_install"]
    J -->|2.7.3 Cryostasis| L["слоты сдвинуты на 18 и 4, PC_GAME_CRYO / par.c:1074"]
    J -->|2.8.1 Arkham| M["par_280_install; PC_GAME_ARKHAM / стр. 1115"]
    J -->|2.8.0 Mirror's Edge| N["par_280_install; PC_GAME_MIRRORS / стр. 1116"]
    J -->|2.8.3 legacy| O["цикл по сигнатурам g_variants, сверка CRC файла / par.c:1096"]
    O --> P{"известная сборка 2.8.0 или 2.8.1"}
    P -->|да, без par_allow280.txt| Q["отказ: экспериментальный путь / стр. 1102"]
    P -->|нет| R["trampoline 64 байта, крадём cv steal инструкций / стр. 1125"]
    R --> S["jmp hook_ce60 в начало функции / стр. 1132"]
    S --> T{"есть QueryMap для варианта"}
    T -->|есть и QC включён| U["кэш tree-query: 16 МБ плюс 8 МБ плюс 512 КБ / стр. 1151"]
    T -->|есть и QMEASURE| V["только измерения hook_q или hook_q2 / стр. 1179"]
    T -->|нет| W["измерение и кэш выключены / стр. 1139"]
    U --> X["par_ctl_set_game по имени exe / стр. 1195"]
    V --> X
    W --> X
    X --> Y["параллельные подсистемы: cloth, tri, debris / стр. 1199"]
```

Текстовая часть к схеме.

**Источник числа потоков.** `env_int("PXPAR", -1)` и файл `physx_par.txt` с четырьмя числами «потоки статистика пропуск
qmeasure» ([loader/par.c:1040](../../loader/par.c#L1040)). Если ни файла, ни переменной нет, loader входит в
**спящий режим**: `n = min(dwNumberOfProcessors, 8)`, но не меньше 2, а `enabled` в блоке остаётся нулём
([loader/par.c:1047](../../loader/par.c#L1047)). Хук при этом всё равно ставится, и панель может включить его на лету.

**Идентификация сборки.** Для 2.8.3 путь идёт по таблице `g_variants` (8 вариантов): сверка байт сигнатур, а затем
**whole-file CRC32** `par_core_file_matches` и CRC секций `.text`/`.textnc`. 2.7.3 проверяется тремя размерами и CRC
отдельно, 2.8.1.58 — своей сигнатурой конструктора
([loader/par.c:1085-1103](../../loader/par.c#L1085)). Для 2.8.0/2.8.1 хук коллизий считается экспериментальным и не
ставится без пустого файла `par_allow280.txt` или `PXPAR_ALLOW280=1`.

**Имя функции и игра.** Игра определяется внутри loader'а по имени исполняемого файла: `mafia2.exe` или
тестовая обкладка с `PXPAR_MAFIA_TEST=1` дают `PC_GAME_MAFIA`, ядро 2.8.1 — `PC_GAME_ARKHAM`, иначе
`PC_GAME_METRO` ([loader/par.c:1194-1195](../../loader/par.c#L1194)). То есть «Mafia» — это не настройка панели, а
факт среды; `mafia_debris_poll`, `mafia_benchmark_frame` и `mafia_frame_wait` включаются именно по нему
([loader/par_fps.c:51](../../loader/par_fps.c#L51), [:81](../../loader/par_fps.c#L81)).

**Механика trampoline.** `VirtualAlloc` 64 байта исполняемой памяти, копирование первых `cv->steal` байт функции ядра
(целые инструкции в начале цикла пакетов), `jmp` обратно на `core + fn_rva + steal`, и `E9 rel32` в самое начало
функции с `0x90` в оставшихся украденных байтах
([loader/par.c:1125-1135](../../loader/par.c#L1125)). Такой же приём для tree-query, только крадутся 6 байт и
`qg[5] = 0x90` ([loader/par.c:1157-1165](../../loader/par.c#L1157)).

## 5. Пул рабочих потоков и решение «дробить или нет»

```mermaid
sequenceDiagram
    participant G as Поток игры
    participant H as hook_ce60_impl
    participant P as PredEnt таблица
    participant W as Worker 1..n
    participant C as PhysXCore
    G->>H: цикл пакетов с pkts count dt
    H->>H: heartbeat в блоке, перечитать min_us, target, split_min, max_k
    H->>H: want = enabled и threads иначе 1
    alt занято или мало пакетов или выключено
        H->>C: timed_original
    else путь параллельный
        H->>P: предсказать стоимость каждого пакета
        P-->>H: us по ключу owner и ячейке
        H->>H: если сумма меньше min_us, серия с обучением
        H->>H: план разбиения, ceil, target растёт в 1.5 раза
        H->>H: qsort задач по pred, снапшот FPU и MXCSR
        H->>W: SetEvent go для wake потоков
        W->>W: дождаться go, создать тень, применить FPU
        W->>C: run_tasks через trampoline по одному пакету
        W->>H: SetEvent done
        H->>H: WaitForMultipleObjects, метрики, par_ctl_last_parallel
    end
```

Числа и где они живут:

| Параметр | Дефолт | Где задаётся | Где читается |
|---|---|---|---|
| `MAX_WORKERS` | 31 (плюс поток игры = 32) | [par.c:50](../../loader/par.c#L50) | рост пула, `want` |
| `threads` в блоке | `min(hw, 8)` в спящем режиме, иначе из файла | [par.c:1047](../../loader/par.c#L1047), панель | [par.c:658](../../loader/par.c#L658) каждый шаг |
| `min_us` | 150 | `par_ctl.c:57`, `PXPAR_MINUS` | [par.c:655](../../loader/par.c#L655) |
| `target_us` | 80 | `par_ctl.c:57`, `PXPAR_TARGET` | [par.c:655](../../loader/par.c#L655) |
| `split_min` | 600 частиц | `par_ctl.c:57`, `PXPAR_SPLIT` | [par.c:656](../../loader/par.c#L656) |
| `max_k` | 64 куска | `par_ctl.c:57`, `PXPAR_MAXK` | [par.c:656](../../loader/par.c#L656) |
| `CHUNK` | 300 частиц в задаче | [par.c:87](../../loader/par.c#L87) | план разбиения |
| `g_max_clones` | 4096 | [par.c:77](../../loader/par.c#L77) | `make_clone` |
| стек помощника | 4 МиБ резервирование | [par.c:207](../../loader/par.c#L207) | `CreateThread` |
| `PRED_N` | 16384 записи | [par.c:114](../../loader/par.c#L114) | `pred_lookup` |

Три ветки, где параллелиться **не** начинают: игра ещё не проснулась (`enabled` выключен), предыдущий вызов не
завершён (`busy`), либо суммарная предсказанная стоимость ниже `min_us`
([par.c:661](../../loader/par.c#L661), [:670](../../loader/par.c#L670), [:701](../../loader/par.c#L701)). Последняя
ветка «serial с обучением» важна: предсказатель обновляется и в серийном режиме, поэтому после первых кадров решение
становится точнее.

Для Mafia включается отдельный `large_mode` с планом дробления крупных шейпов и `ParPacketArena`
([par.c:737-757](../../loader/par.c#L737), счётчики защиты — `large_split_guard`,
[:596](../../loader/par.c#L596)).

Состояние пула — простой автомат:

```mermaid
stateDiagram-v2
    [*] --> POOL_EMPTY: par_install ещё не создал потоки
    POOL_EMPTY --> POOL_GROW: ensure_pool видит want больше g_nw
    POOL_GROW --> POOL_RUN: CreateThread и CreateEvent успешны
    POOL_RUN --> POOL_RUN: SetEvent go и ожидание done на каждый шаг
    POOL_RUN --> POOL_SLEEP: want меньше g_nw, лишние потоки ждут и не будятся
    POOL_RUN --> POOL_FAIL: CreateThread вернул NULL, остаются имевшиеся
    POOL_SLEEP --> POOL_RUN: want снова вырос
```

Сжатия пула нет намеренно: `ensure_pool` только растёт
([par.c:199-208](../../loader/par.c#L199)), а «лишние» потоки просто спят на своём `go`. Потоки создаются с
`STACK_SIZE_PARAM_IS_A_RESERVATION`, то есть 4 МиБ — это резерв адресного пространства, а не занятая память, что для
32-битного процесса с потолком в 4 ГиБ принципиально.

## 6. Точный кэш ответов tree-query

Кэш устроен как отдельная подсистема внутри `par.c` и включён по умолчанию
([par.c:355-369](../../loader/par.c#L355)):

```mermaid
flowchart LR
    A["hook_qc видит вызов tree-query"] --> B{"адрес возврата равен g_qret / и нет a4 a5, кэш не погашен"}
    B -->|нет| C["g_origq: оригинальный запрос"]
    B -->|да| D["ключ: центр OBB плюс идентичность меша"]
    D --> E["fingerprint меша в QCMemo, интернирование в QIRec"]
    E --> F{"4-way set с найденным входом"}
    F -->|промах| C2["g_origq затем сохранить ответ"]
    F -->|попадание и возраст до maxage| G["раздать треугольники из кольца"]
    G --> H{"каждый 64-й вызов или режим 2"}
    H -->|да| I["перезапросить и сравнить, расхождение гасит кэш"]
    H -->|нет| J["восстановить флаги и указатели читателям, вернуть 1"]
```

Механика точности: ключ — это не «примерно та же область», а **точный бит-паттерн центра OBB** плюс интернованная
идентичность «меш, отпечаток содержимого, флаги, полуоси и поворот»
([par.c:433-457](../../loader/par.c#L433)). Вход хранит, чей контейнер результат
(свой `+134h` или переданный `*a1`), список треугольников лежит в кольце на 8 МиБ, а защита — seqlock (`seq`
нечётный при записи) плюс проверка, что кольцо уже пересекло голову
([par.c:499-518](../../loader/par.c#L499)). Возраст входа 64–128 шагов (разброс от хеша, чтобы не синхронизировать
устаревание), пауза сцены и выключение режима поднимают `g_qc_floor` и аннулируют всё старое
([par.c:419-430](../../loader/par.c#L419)).

Отчёт `qcreport` печатает долю попаданий, промахов, гонок, отказов разметки, «молодых» вытеснений и переполнения
таблицы идентичностей ([par.c:572-585](../../loader/par.c#L572)); режим `PXPAR_QCACHE=2` перепроверяет **каждое**
попадание, а `PXPAR_QLOCAL=1` включает приватный поток-локальный кэш только пустых ответов
([par.c:386-387](../../loader/par.c#L386)).

## 7. Наблюдение: профилировщик PhysX, вызовы, бенчмарк

`par_prof.c` не меняет симуляцию, а оборачивает слоты vtable `NxScene`
([loader/par_prof.c:142-181](../../loader/par_prof.c#L142)):

```mermaid
flowchart TD
    A["поток fps каждые 100 мс зовёт par_prof_poll"] --> B{"par_prof.txt или PXPAR_PROF=1 / или включён трассировщик"}
    B -->|нет| C["g_done, больше не проверять"]
    B -->|да| D{"ядро распознано"}
    D -->|2.8.3 или 2.8.4| E["слоты simulate 140, check 141, fetch 142, profile 144"]
    D -->|2.7.3 Cryostasis| F["слоты 122, 123, 124, 126, cloth нет"]
    D -->|другое| C
    E --> G{"адреса слотов внутри PhysXCore.dll"}
    F --> G
    G -->|нет| C
    G -->|да| H["VirtualProtect и подмена fetch, sim, check, cloth"]
    H --> I["hook_fetch: раз в 3 с прочитать readProfileData и вывести топ зон"]
```

Три вещи здесь принципиальны. Первое — слоты зависят от версии ядра и сдвигаются на 18 и 4 для 2.7.3
([loader/par_prof.c:27-28](../../loader/par_prof.c#L27), [:154](../../loader/par_prof.c#L154)); проверка `in_physxcore`
страхует от подмены чужой vtable ([loader/par_prof.c:133-139](../../loader/par_prof.c#L133)). Второе — профиль
читается **на потоке игры** внутри `fetchResults`, как того требует документация PhysX, иначе счётчики бессмысленны.
Третье — исключение при чтении снимает хук `fetch` обратно и гасит режим
([loader/par_prof.c:126](../../loader/par_prof.c#L126)). Для Mafia каждый дамп дополнительно вызывает
`mafia_particle_inventory` ([loader/par_prof.c:43](../../loader/par_prof.c#L43)).

`par_calls.c` — кольцевой журнал вызовов (магическое число `0x54435850`, заголовок 128, 65 536 записей по 48 байт), и
он ограничен двумя играми: `par_call_end` выходит сразу, если в блоке стоит не Mafia и не Metro
([loader/par_calls.c:41](../../loader/par_calls.c#L41)). Регистрация идёт по маскам: `PCALL_SCENE_HOOKS` ставят здесь
([loader/par_prof.c:168](../../loader/par_prof.c#L168)), `PCALL_DISPATCH_HOOK` — в `par_install`
([loader/par.c:1128](../../loader/par.c#L1128)).

`par_bench.c` отдаёт панели статистику cloth и fluid по двум экспортам `PhysXParBenchReset` / `PhysXParBenchRead`
([loader/par_bench.c:12-27](../../loader/par_bench.c#L12)). `PhysXParBenchRead` требует **точного** совпадения
размера структуры и обнуляет `g_bench_on`, а перед выгрузкой вызывает `par_cloth_bench_report`
([loader/par_bench.c:20-26](../../loader/par_bench.c#L20)). Версия формата в структуре — 2
([loader/par_bench.c:17](../../loader/par_bench.c#L17)); несовпадение размера панель увидит как «данных нет».

`par_load.h` — единственная чистая формула волны: оценка нагрузки сцены
([loader/par_load.h:5-16](../../loader/par_load.h#L5)). Стенка `wall` считает реальное время, `work` — работу с учётом
ускорения, и серийные вызовы **никогда** не умножаются на ускорение параллельной части. Это то, что панель потом
показывает как «нагрузку».

### 7.1 Layout диагностики: `par_bench.h`

Заголовок открытым текстом держит структуру, которую панель читает целиком, и это единственный случай, когда формат
обмена живёт не в `par_ctl.h`. Первое объявление там же объясняет зачем: отдельный от `ParCtl` блок нужен, чтобы
добавление диагностики никогда не меняло ABI карты интерфейса
([loader/par_bench.h:1-2](../../loader/par_bench.h#L1)). Читать и сбрасывать разрешено только между шагами сцены
([loader/par_bench.h:1](../../loader/par_bench.h#L1)).

| Поле `ParBenchData` | Строки | Смысл |
| --- | --- | --- |
| `version`, `bytes` | [:11](../../loader/par_bench.h#L11) | версия формата и размер структуры — панель сверяет длину до чтения |
| `cloth_original[5]` | [:12](../../loader/par_bench.h#L12) | пять счётчиков «почему ткань осталась на однопоточном пути»: выключено, меньше двух полотен, занято, неподдерживаемый размер, работа ниже порога |
| `cloth_original_us[5]` | [:13](../../loader/par_bench.h#L13) | суммарное время по той же пятёрке причин |
| `fluid_original[3]` | [:14](../../loader/par_bench.h#L14) | три причины для жидкости: выключено или пусто, ниже порога, занято |
| `fluid_original_us[3]` | [:15](../../loader/par_bench.h#L15) | время по этим трём причинам |
| `cloth[5]`, `fluid` | [:16](../../loader/par_bench.h#L16) | пять фаз ткани и одна фаза жидкости типа `ParBenchPhase` |

`ParBenchPhase` — это `calls`, `tasks`, `parallel`, `helpers[32]` и четыре двойных числа времени: `wall_us`,
`work_us`, `wait_us`, `slowest_us` ([loader/par_bench.h:5-9](../../loader/par_bench.h#L5)). Массив `helpers` фиксирован
в 32 слота, то есть диагностика физически не может описать больше тридцати двух работников; если когда-нибудь
`max_threads` поднимут выше, счётчики простаивающих работников не появятся, а новые просто некуда писать.
Функции-экспорты заданы как `__cdecl` указатели `ParBenchResetFn` и `ParBenchReadFn`
([loader/par_bench.h:18-19](../../loader/par_bench.h#L18)), а со стороны loader'а остаются `par_bench_phase` и
`par_bench_original` ([loader/par_bench.h:24-25](../../loader/par_bench.h#L24)) плюс флаг `g_bench_on`
([loader/par_bench.h:23](../../loader/par_bench.h#L23)) — он же гаснет при чтении, см. `par_bench.c` выше.

### 7.2 Журнал вызовов: `par_calls.h`

Здесь четыре безымянных `enum`'а, и все четыре — часть формата записей, а не внутренний стиль. Комментарий
([loader/par_calls.h:1](../../loader/par_calls.h#L1)) фиксирует важное: длительность **включающая** (от входа до
выхода), никогда не «собственное» время потока.

| Enum | Значения | Строки |
| --- | --- | --- |
 | Вид вызова | `PCALL_SIM`, `FETCH`, `CHECK`, `DISPATCH`, `PACKET`, `NATIVE_COLLISION`, `CLOTH`, `FRAME`, `NATIVE_DISPATCH`, `BYPASS`, `PACKET_SHAPES`, `PACKET_SPLIT`, `PACKET_SPLIT_GUARD`, `SLEEP_LOOKUP`, `SLEEP_PREPARE`, `SLEEP_FINISH` — шестнадцать | [:4-8](../../loader/par_calls.h#L4) |
| Причина байпаса | `PCBY_SIZE`, `LEGACY_GUARD`, `TIMESTEP`, `DATA`, `INDEX`, `SHAPE_LIMIT`, `SHAPE_LINKS`, `SCRATCH_ALLOC`, `SCRATCH_BUSY`, `EMPTY` — десять, и значения намеренно не перенумерованы, чтобы старые дампы читались как раньше | [:10-13](../../loader/par_calls.h#L10) |
| Состояние нативной коллизии | `PCOLL_AWAKE`, `SUPPORT`, `MIXED`, `FALLBACK` — проснулся, только поддержка, смешанный, страховочный откат | [:14-15](../../loader/par_calls.h#L14) |
| Маска регистрации хуков | `PCALL_SCENE_HOOKS`, `DISPATCH_HOOK`, `PACKET_HOOK`, `CLOTH_HOOK`, `FRAME_HOOK` — пять бит | [:16-17](../../loader/par_calls.h#L16) |

Три функции и одна встроенная обёртка образуют дешёвый путь трассировки: `par_calls_init` и `par_calls_register` по
маске, `par_call_clock` для снимка, а `par_call_begin` возвращает ноль, когда флаг `g_call_trace_on` выключен, — то
есть при выключенном режиме вызов внутри игрового цикла стоит одну проверку глобальной переменной
([loader/par_calls.h:18-23](../../loader/par_calls.h#L18)). Запись делает `par_call_end` с пяти аргументами: старт,
вид, владелец и два числа — те самые `a`, `b`, `c`, чью расшифровку дают таблицы причин выше.

```mermaid
flowchart LR
    A["хук в игровом потоке"] --> B{"g_call_trace_on"}
    B -->|выключен| C["par_call_begin даёт ноль, дальше одна запись пропускается"]
    B -->|включён| D["par_call_clock: снимок времени"]
    D --> E["работа вызова"]
    E --> F["par_call_end: вид, владелец, три числа"]
    F --> G["кольцо 65536 записей по 48 байт"]
```

## 8. Учёт кадров: par_fps.c

```mermaid
flowchart TD
    A["поток fps, цикл 100 мс / par_fps.c:309"] --> B["clock_ms, par_prof_poll, mafia_debris_poll, par_273_timing_poll, par_overlay_tick"]
    B --> C{"par_nofps.txt"}
    C -->|да| A
    C -->|нет| D{"d3d9.dll уже загружен и прошло 6 с"}
    D -->|да и не залатан| E["hook_d3d9 через одноразовый драйвер / стр. 244"]
    D -->|нет| F{"dxgi.dll и d3d10 или d3d11 и прошло 6 или 15 с"}
    F -->|да| G["hook_dxgi через CreateDeviceAndSwapChain / стр. 270"]
    E --> H["hook_function: hot-patch или чужой detour / стр. 204"]
    G --> H
    H -->|не понял пролог| I["ovs_unavailable NO_HOOK, панель пишет FPS not available"]
```

Способ подстановки (`hook_function`) рассчитан на системные DLL Microsoft, собранные с hot-patching: перед функцией
лежит `8B FF` и пять свободных байт, в них пишется `jmp hook`, а две байты `8B FF` меняются на `EB F9` одним
атомарным `cmpxchg16` ([loader/par_fps.c:208-217](../../loader/par_fps.c#L208)). Если функция уже перехвачена другим
детуром (оверлей Steam, драйвер), loader перенаправляет **его** прыжок и вызывает его цель — цепочка сохраняется
([loader/par_fps.c:219-233](../../loader/par_fps.c#L219)). Иначе пролог считается непонятным, и оверлей уходит в
`NO_HOOK`.

Одноразовые устройства создаются только ради адреса функции: `D3D_DRIVER_TYPE_NULLREF` с флагами без ресурсов
адаптера, а для DXGI — 8x8-цепочка на скрытом окне `STATIC`
([loader/par_fps.c:246-267](../../loader/par_fps.c#L246), [:270-294](../../loader/par_fps.c#L270)). Это нужно, потому
что у каждого устройства своя кучная копия vtable, но сама `Present` одна внутри `d3d9.dll`/`dxgi.dll`.

Что происходит в самом хуке кадров:

- `par_ctl_frame(self)` определяет, главный ли это window-кадр, и обновляет кольцевой журнал и поля блока
  ([loader/par_fps.c:79](../../loader/par_fps.c#L79), [:175](../../loader/par_fps.c#L175));
- для Mafia на Direct3D 9 считается кадр бенчмарка и вызывается **пауза-таймер** лимита FPS — `mafia_frame_wait` с
  high-resolution waitable timer, где медленный кадр сбрасывает шаг, а не догоняет его
  ([loader/par_fps.c:48-74](../../loader/par_fps.c#L48));
- `DXGI_PRESENT_TEST` не считается кадром (в Metro такие вызовы идут рядом с каждым настоящим Present и удваивали
  счётчик) ([loader/par_fps.c:166-174](../../loader/par_fps.c#L166));
- в фоновом режиме `DXGI_STATUS_OCCLUDED` подменяется на `S_OK`, чтобы игра не перестала рисовать
  ([loader/par_fps.c:158-164](../../loader/par_fps.c#L158));
- при статусе `NO_DXGI` или `NO_HOOK` раз в 16 кадров делается повторная проба буфера
  ([loader/par_fps.c:179-182](../../loader/par_fps.c#L179));
- принудительное оконное (`par_window.txt`) исполняется на **150-м кадре**, и если поток Present не владеет окном,
  перелицовка уходит в отдельный поток-помощник — иначе Metro зависал насмерть
  ([loader/par_fps.c:128-154](../../loader/par_fps.c#L128), [:187](../../loader/par_fps.c#L187)).

Клавиши (`key_thread`, цикл 15 мс, только при фокусе окна игры) и порядок записи полей блока при F5/F6 описаны в
[02-interfaces-and-protocol.md](02-interfaces-and-protocol.md#5-смена-режима-клавишами-панелью); сам поток заводится в
[fps-старте](../../loader/par_fps.c#L345), а лимит FPS для Mafia приходит из `PXPAR_MAFIA_FPS_LIMIT`
([loader/par_fps.c:389-424](../../loader/par_fps.c#L389)).

## 9. Фоновый режим: par_bg.c

Модуль обманывает игру в вопрос «активно ли моё окно», чтобы она не сжималась и не останавливалась, когда впереди
другая программа. Включается пустым `par_bgactive.txt` рядом с loader'ом
([loader/par_bg.c:262-268](../../loader/par_bg.c#L262)).

```mermaid
flowchart TD
    A["par_bg_start из DllMain"] --> B{"есть par_bgactive.txt / или PXPAR_SCENE_WINDOWED=1"}
    B -->|нет| Z["выйти"]
    B -->|да| C["patch_import в таблице импорта exe / стр. 166"]
    C --> D["GetActiveWindow, GetForegroundWindow, GetFocus на fake / стр. 40"]
    C --> E["ShowWindow, SetWindowPos, SetCursorPos на мягкие версии / стр. 55"]
    C --> F["par_freemouse.txt: ClipCursor, ShowCursor, SetCursor, SetCapture"]
    D --> G["поток bg: поиск окна раз в 200 мс, subclass процедуры / стр. 219"]
    E --> G
    G --> H{"есть кадры или Present залатан"}
    H -->|да, через 500 мс| I["PostMessage WM_ACTIVATEAPP, WM_ACTIVATE, WM_SETFOCUS / стр. 242"]
    H -->|нет, прошло 15 с| I
    I --> J["активация однократно, лог пар/bg: game window activated"]
```

Три тонкости, зафиксированные прямо в коде. Патчится **только таблица импорта exe**, а не системные DLL: хоткеи
панели и другие потоки продолжают видеть настоящий foreground
([loader/par_bg.c:5-7](../../loader/par_bg.c#L5)). Активация посылается не сразу при появлении окна, а только когда
графика готова (`frames_total` или `fps_state`), иначе Metro 2033 падал в access violation сразу после создания PhysX SDK
([loader/par_bg.c:8-11](../../loader/par_bg.c#L8), [:239-242](../../loader/par_bg.c#L239)). Игра, которая верит, что
она активна, не должна двигать мышь пользователя — `SetCursorPos` возвращается `TRUE`, ничего не делая
([loader/par_bg.c:66](../../loader/par_bg.c#L66)).

## 10. Звуковые сигналы режима: par_sound.c

```mermaid
stateDiagram-v2
    [*] --> POLL: поток sound, цикл 15 мс
    POLL --> SETTLE: уровень режима изменился
    SETTLE --> POLL: прошло меньше 45 мс, ждём устойчивого значения
    SETTLE --> PLAY: значение держится 45 мс, PlaySound ресурса 101 плюс уровень
    PLAY --> POLL
    POLL --> MUTE: sound_muted или нет hook_ok
    MUTE --> POLL: хук установлен
```

Уровень 4 (GPU PhysX) играет как уровень 0, потому что CPU-хук при нём выключен и собственного сигнала нет
([loader/par_sound.c:20](../../loader/par_sound.c#L20)); Pro Max (3) делит сигнал Enhanced
([loader/par_sound.c:30](../../loader/par_sound.c#L30)). Дебаунс в 45 мс нужен ровно для того, чтобы переход
Off → Enhanced не выдал промежуточный Exact: читаются оба управляющих поля, и сигнал берётся только из устойчивой пары
([loader/par_sound.c:22-25](../../loader/par_sound.c#L22)). Звук никогда не идёт с физического потока: свой поток с
`Sleep(15)` ([loader/par_sound.c:34-38](../../loader/par_sound.c#L34)).

Заголовок модуля — четыре строки и одно объявление: `par_sound_init`
([loader/par_sound.h:3](../../loader/par_sound.h#L3)) под include-guard'ом
([loader/par_sound.h:1-2](../../loader/par_sound.h#L1)). Ни состояния, ни настроек через него наружу не отдаётся:
весь режим (мьюто и уровень) читается из общего блока в самом потоке, поэтому вызывающему коду достаточно один раз
запустить инициализацию. Практический вывод для сборки: `par_sound.h` — единственный заголовок ядра, который ничего
не описывает, и его правка не ломает ни ABI, ни панель.

## 11. Лог и диагностика

Лог пишется в `physx_loader.log` в папке loader'а, файл создаётся с `CREATE_ALWAYS` при прикреплении DLL
([loader/physx_loader.c:494-496](../../loader/physx_loader.c#L494)); критическая секция защищает записки одного
процесса. Векторный обработчик исключений регистрируется первым и на access violation печатает контекст регистров,
модуль со смещением и фрагмент стека, а для пакетной синхронизации и шага жидкости выгружает дампы памяти
([loader/physx_loader.c:55-91](../../loader/physx_loader.c#L55)). В дампе участвуют только модули с «PhysX» или
«metro2033» в имени.

## 12. Интерфейсы волны

| Слой | Символ | Файл:строка | Кто зовёт |
|---|---|---|---|
| экспорт DLL | `NxCreatePhysicsSDK` | [physx_loader.c:403](../../loader/physx_loader.c#L403) | игра |
| экспорт DLL | `NxCreatePhysicsSDKWithID` | [physx_loader.c:431](../../loader/physx_loader.c#L431) | игра |
| экспорт DLL | `NxGetCookingLib` | [physx_loader.c:439](../../loader/physx_loader.c#L439) | игра |
| экспорт DLL | `PhysXParBenchReset` / `Read` | [par_bench.c:12](../../loader/par_bench.c#L12), [:20](../../loader/par_bench.c#L20) | панель |
| ядро хук | `hook_ce60` | [par.c:886](../../loader/par.c#L886) | trampoline из PhysXCore |
| ядро хук | `hook_qc` / `hook_q` / `hook_q2` | [par.c:459](../../loader/par.c#L459), [:295](../../loader/par.c#L295), [:260](../../loader/par.c#L260) | trampoline tree-query |
| кадр хук | `hook_present9` / `hook_presentdxgi` | [par_fps.c:76](../../loader/par_fps.c#L76), [:166](../../loader/par_fps.c#L166) | hot-patch d3d9.dll, dxgi.dll |
| сцена хук | `hook_sim` / `hook_check` / `hook_fetch` / `hook_createcloth` | [par_prof.c:83](../../loader/par_prof.c#L83), [:94](../../loader/par_prof.c#L94), [:104](../../loader/par_prof.c#L104), [:60](../../loader/par_prof.c#L60) | vtable NxScene |
| окна хук | `fake_active`, `fake_fg`, `fake_focus`, `fake_show`, `fake_setpos`, `fake_cursor` | [par_bg.c:40-66](../../loader/par_bg.c#L40) | IAT exe |
| поток | `fps_thread`, `key_thread`, `bg_thread`, `sound_thread`, `worker_main` | [par_fps.c:309](../../loader/par_fps.c#L309), [:345](../../loader/par_fps.c#L345), [par_bg.c:219](../../loader/par_bg.c#L219), [par_sound.c:34](../../loader/par_sound.c#L34), [par.c:176](../../loader/par.c#L176) | loader |
| точка входа ядра | `par_install` | [par.c:1035](../../loader/par.c#L1035) | physx_loader.c:217 |
| точка входа блока | `par_ctl_init`, `par_ctl_set_game` | [par_ctl.c:58](../../loader/par_ctl.c#L58), [:76](../../loader/par_ctl.c#L76) | par_install |
| наблюдение | `par_prof_poll` | [par_prof.c:142](../../loader/par_prof.c#L142) | fps_thread |
| формула | `par_load_estimate` | [par_load.h:5](../../loader/par_load.h#L5) | панель и оверлей |

Файлы-маркеры, которые читает эта часть loader'а (все — рядом с DLL): `physx_par.txt`, `physx_core.txt`,
`physx_loader.log`, `par_prof.txt`, `par_nofps.txt`, `par_window.txt`, `par_bgactive.txt`, `par_freemouse.txt`,
`par_frontlaunch.txt`, `par_allow280.txt`, `par_noqcache.txt`, `unhobblex_working.txt`. Переменные окружения:
`PXPAR`, `PXPAR_NOHOOK`, `PXPAR_MINUS`, `PXPAR_TARGET`, `PXPAR_SPLIT`, `PXPAR_MAXK`, `PXPAR_STATS`, `PXPAR_SKIP`,
`PXPAR_QMEASURE`, `PXPAR_QCACHE`, `PXPAR_QLOCAL`, `PXPAR_FIXTARGET`, `PXPAR_PROF`, `PXPAR_ALLOW280`,
`PXPAR_MAFIA_TEST`, `PXPAR_MAFIA_GEOMETRY_CACHE`, `PXPAR_MAFIA_FPS_LIMIT`, `PXPAR_PHYSX_PROCESSOR`,
`PXPAR_BL2_UE3`, `PXPAR_BL2_OWNFLUID`, `PXPAR_BL2_ADAPTIVE_60`, `PXPAR_BUDGET_FIXED`, `PXPAR_SCENE_WINDOWED`,
`PXPAR_SCENE_FREE_MOUSE`.

## 13. Риски и находки

| # | Находка | Место | Риск |
|---|---|---|---|
| 1 | Спящий режим сам считает потоки как `min(логические, 8)`, floor 2; дефолт зашит под 8-поточный CPU | [par.c:1047](../../loader/par.c#L1047) | На 4-ядерном 8-поточном стенде это сразу 8 потоков на 4 физических ядра; точка этапа D1 |
| 2 | `max_threads` блока — константа 32, `hw_threads` только информирует | [par_ctl.c:65](../../loader/par_ctl.c#L65) | Панель и loader ограничены одним числом независимо от железа; проверка D1 |
| 3 | Пороги разбиения перечитываются из блока каждый шаг | [par.c:655-656](../../loader/par.c#L655), [par_bl2.c:281](../../loader/par_bl2.c#L281) | Хорошая черта: ползунки живы. Но путь 2.8.0 и cloth читают только `min_us` ([par_280.c:217](../../loader/par_280.c#L217), [par_cloth.c:1389](../../loader/par_cloth.c#L1389)) — расхождение зафиксировано в W2 |
| 4 | Пул только растёт, никогда не сжимается | [par.c:199-208](../../loader/par.c#L199) | После пикового значения потоки живут до конца процесса: 4 МиБ стека на поток в 32-битном адресном пространстве |
| 5 | Кэш tree-query занимает 16 МиБ + 8 МиБ + 512 КиБ | [par.c:369-374](../../loader/par.c#L369), [:1151-1154](../../loader/par.c#L1151) | В 32-битном процессе с 3 ГиБ это заметно; нехватка памяти гасит кэш, но не восстанавливается в этом запуске |
| 6 | `logf_` пишет в `CREATE_ALWAYS`-файл в папке loader'а | [physx_loader.c:494-495](../../loader/physx_loader.c#L494) | Два процесса игры с одним loader'ом затирают лог друг друга; защита — только критическая секция внутри процесса |
| 7 | `DllMain` открывает файл, ставит VEH и патчит IAT exe | [physx_loader.c:490-500](../../loader/physx_loader.c#L490) | Работа под loader lock: любое зависание здесь = зависание запуска игры; патч IAT — то, что антивирусы видят как инъекцию |
| 8 | Hot-patch `Present` требует `8B FF` плюс свободные `CC/90` перед функцией | [par_fps.c:204-236](../../loader/par_fps.c#L204) | На системе без hot-patching или с чужим длинным детуром FPS-счётчик недоступен; оверлей уходит в `NO_HOOK` |
| 9 | Принудительное оконное и фоновая активация завязаны на счётчики блока | [par_fps.c:187](../../loader/par_fps.c#L187), [par_bg.c:239](../../loader/par_bg.c#L239) | 150 кадров и 15 секунд — магические константы времени: на очень медленном старте окно может не перелицеваться |
| 10 | Игра выбирается по имени exe, а не настройкой панели | [par.c:1194-1195](../../loader/par.c#L1194) | Переименованный исполняемый файл теряет Mafia-специфичные ветки (лимит FPS, debris-опрос, large_mode) |
| 11 | Журнал вызовов работает лишь для двух игр | [par_calls.c:41](../../loader/par_calls.c#L41) | На синтетике и мини-игре стенда трассировка вызовов молчит — это надо помнить при верификации этапа B4 |
| 12 | `par_prof.c` патчит vtable сцены по номерам слотов | [par_prof.c:28](../../loader/par_prof.c#L28), [:162](../../loader/par_prof.c#L162) | Защита `in_physxcore` есть, но для неизвестной сборки PhysX слоты неверны; включение профилировщика на чужом ядре — риск |
| 13 | `PXPAR_BL2_OWNFLUID=1` влияет на обработку access violation | [physx_loader.c:76](../../loader/physx_loader.c#L76) | Исключение используется как управляющий сигнал — путь, который тяжело воспроизвести вне реального запуска |

## 14. Что волна даёт для этапа D

- Дефолт потоков надо менять **в двух местах**, а не в одном: `Cores.cs` панели (уже известно из W2) и спящая ветка
  [par.c:1047](../../loader/par.c#L1047). Иначе игра, запущенная без профиля панели, получит прежние 8.
- Для замеров мини-игры и синтетики стенда полезны переменные `PXPAR`, `PXPAR_MINUS`, `PXPAR_TARGET`,
  `PXPAR_SPLIT`, `PXPAR_MAXK`, `PXPAR_STATS`: они дают воспроизводимость без пересборки (файл `physx_par.txt` —
  то же самое).
- На гибридной выдаче стенда критичен путь [par_fps.c:179-182](../../loader/par_fps.c#L179): повторные пробы
  `NO_DXGI`/`NO_HOOK` идут раз в 16 кадров, и именно здесь решится, увидит ли оверлей на Intel HD 4600 (пункт D4).
- Ограничитель 4 ГиБ 32-битного процесса — учётный фактор для кэша tree-query и размера пула (пункт D5).
