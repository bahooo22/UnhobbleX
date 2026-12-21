# Волна W7 — оверлей: портируемое ядро, два слоя рисования и автомат статуса

Документ разбирает экранный счётчик loader'а: как из общего блока `PhysXParCtl` собирается картинка, кто её
пересчитывает, как она попадает в back buffer игры на Direct3D 9 и на Direct3D 10/11, и почему она иногда не
появляется. Оверлей написан так, чтобы не мешать игре: он не создаёт шейдеров, не оставляет ссылок на ресурсы
игры и не ждёт ни одной блокировки на пути рисования.

Исходники волны: `loader/par_overlay.h`, `loader/par_overlay.c`, `loader/par_overlay_gfx.h`,
`loader/par_overlay_gfx.c`, `loader/par_overlay_dxgi.c`, `loader/par_overlay_state.h`,
`loader/par_overlay_state.c`, `loader/par_overlay_font.h`, `loader/par_shortcuts.h` — 9 файлов, 3 148 строк.
Точки вызова — в `loader/par_fps.c` (430 строк, разобран в волне W3), поля протокола — в `loader/par_ctl.h`
(волна W2). Приложение: `loader/par_overlay_font.LICENSE.txt` (62 строки, лицензия Bitstream Vera на формы глифов).

## Содержание

1. [Разрез волны — ядро, два слоя, один автомат](#1-разрез-волны--ядро-два-слоя-один-автомат)
2. [Граница модулей: par_overlay.h и парные структуры](#2-граница-модулей-par_overlayh-и-парные-структуры)
3. [Конечный автомат статуса и его interlock-переходы](#3-конечный-автомат-статуса-и-его-interlock-переходы)
4. [Кто пишет режим: панель, клавиши, конфигурация](#4-кто-пишет-режим-панель-клавиши-конфигурация)
5. [Кольцо кадров и ovl_stats](#5-кольцо-кадров-и-ovl_stats)
6. [Позиция карточки: permille-слово, якоря и ovl_place](#6-позиция-карточки-permille-слово-якоря-и-ovl_place)
7. [Растеризатор глифов: контуры, signed-area и gamma](#7-растеризатор-глифов-контуры-signed-area-и-gamma)
8. [Кэш глифов и вывод текста](#8-кэш-глифов-и-вывод-текста)
9. [Простая карточка: три ряда и авто-размер шрифта](#9-простая-карточка-три-ряда-и-авто-размер-шрифта)
10. [Попап режима: строки по играм и кривые раскрытия](#10-попап-режима-строки-по-играм-и-кривые-раскрытия)
11. [Полная карточка: лента, бары, график шагов, блок SCENE](#11-полная-карточка-лента-бары-график-шагов-блок-scene)
12. [Фоновый поток: par_overlay_tick как конвейер](#12-фоновый-поток-par_overlay_tick-как-конвейер)
13. [Источники чисел: процессор, ядра, оценка нагрузки, шаги](#13-источники-чисел-процессор-ядра-оценка-нагрузки-шаги)
14. [Слой Direct3D 9: текстура, state block, порядок вызовов](#14-слой-direct3d-9-текстура-state-block-порядок-вызовов)
15. [Слой DXGI: запись в back buffer без ресурсов](#15-слой-dxgi-запись-в-back-buffer-без-ресурсов)
16. [Выбор адаптера: чего в коде нет и что это значит для стенда](#16-выбор-адаптера-чего-в-коде-нет-и-что-это-значит-для-стенда)
17. [Отказоустойчивость: SEH, счётчики неудач, порядок освобождения](#17-отказоустойчивость-seh-счётчики-неудач-порядок-освобождения)
18. [Интерфейсы волны](#18-интерфейсы-волны)
19. [Рубильники: файлы-маркеры, конфигурация и клавиши](#19-рубильники-файлы-маркеры-конфигурация-и-клавиши)
20. [Риски и находки](#20-риски-и-находки)
21. [Что волна даёт для этапа D](#21-что-волна-даёт-для-этапа-d)

---

## 1. Разрез волны — ядро, два слоя, один автомат

Волна кажется «одним файлом про оверлей», потому что самый длинный модуль — `loader/par_overlay.c` (1 153 строки).
На деле код разделён на четыре части с ровно одной осмысленной границей между каждой, и перепутать их опасно:
у каждой свои потоки, свои ресурсы и свои способы отказать.

| Часть | Файлы | Поток | Что знает об игре |
| --- | --- | --- | --- |
| Портируемое ядро | `loader/par_overlay.c`, `loader/par_overlay.h`, `loader/par_overlay_font.h` | любой, кто вызвал | ничего: только структуры `OvlInfo`, `OvlPopup`, `OvlFull` |
| Конечный автомат | `loader/par_overlay_state.c/.h` | три потока пишут, два читают | слова `overlay_mode`, `overlay_status`, `overlay_pos` общего блока |
| Игровой слой | `loader/par_overlay_gfx.c/.h` | фоновый поток + render thread | Direct3D 9, back buffer, `ParCtl` целиком |
| Слой DXGI | `loader/par_overlay_dxgi.c` | render thread | свапчейн `IDXGISwapChain` и его device |

Ядро не содержит ни одного вызова Windows, кроме `malloc`/`free`, `qsort` и `GetTickCount`-подобных аргументов:
оно собирается и в тестовом билде `gcc`/`clang`, и в 32-битном loader'е. Именно поэтому все размеры карточки
приходят в пикселях как параметр `scale`, а положение — как permille (тысячные доли) свободной области: ядро
ничего не знает о разрешении экрана.

```mermaid
flowchart LR
  subgraph BG["фоновый поток loader-а, шаг 100 мс"]
    TK["par_overlay_tick"]
    SMP["sample: fps, cpu,PhysX,шаги"]
    RD["ovl_render_full или ovl_render_simple"]
    SH["g_shared: картинка и ImgLayout"]
  end
  subgraph CORE["портируемое ядро par_overlay.c"]
    ST["ovl_stats"]
    TX["растеризатор глифов"]
    PL["ovl_place"]
  end
  subgraph RT["render thread игры"]
    D9["par_overlay_draw9"]
    DX["par_overlay_draw_dxgi"]
  end
  OVF["hook_present9 в par_fps.c"] --> D9
  OVG["hook_presentdxgi в par_fps.c"] --> DX
  TK --> SMP --> RD --> SH
  SMP --> ST
  RD --> TX
  D9 --> SH
  D9 --> PL
  DX --> SH
  DX --> PL
  CTL["блок PhysXParCtl"] --> SMP
  ST --> CTL
```

Разделение по потокам здесь принципиально: **рисование происходит на потоке игры**, а **содержимое карточки
считается на потоке loader'а**. Render thread не имеет права ни на один долгий вызов (ни `Sleep`, ни waits,
ни `LoadLibrary`), и потому все тяжёлые вещи — `GetSystemTimes`, `NtQuerySystemInformation`, сортировка кольца
кадров, растеризация глифов — уходят на фоновый поток `fps_thread` (`loader/par_fps.c:309`).

## 2. Граница модулей: par_overlay.h и парные структуры

`loader/par_overlay.h` — единственный заголовок, который видит ядро. Он объявляет режимы
(`loader/par_overlay.h:9-11`): `OVL_MODE_OFF` = 0, `OVL_MODE_SIMPLE` = 1, `OVL_MODE_FULL` = 2, где полный режим —
простая карточка плюс строка информации о режиме, лента «stickmen», бары по каждому логическому процессору и
график шагов физики.

Опасное место границы — кольцевой буфер кадров. Ядро хочет читать ring-буфер Present-ов, а владеет им `ParCtl`.
Решение: `OvlFrame` (`loader/par_overlay.h:14`) объявлена **параллельно** `ParFrame` (`loader/par_ctl.h:107`), и
совпадение проверяется на этапе компиляции (`loader/par_overlay_gfx.c:31-34`):

```c
C_ASSERT(sizeof(OvlFrame) == sizeof(ParFrame));
C_ASSERT(offsetof(OvlFrame, ms) == offsetof(ParFrame, ms));
C_ASSERT(offsetof(OvlFrame, t_ms) == offsetof(ParFrame, t_ms));
C_ASSERT(offsetof(OvlFrame, flags) == offsetof(ParFrame, flags));
```

Так же закреплены совпадения кодов клавиш с `loader/par_shortcuts.h` (`loader/par_overlay_gfx.c:35`) и идентификаторов
игр с `PC_GAME_*` (`loader/par_overlay_gfx.c:36`). Без этих assert'ов ядро читало бы чужие байты вместо времён кадров.

```mermaid
classDiagram
  class OvlStats {
    int valid
    double fps_now
    double frame_ms
    double fps_avg
    double fps_low1
    double fps_on
    double fps_off
    int n
    int n_on
    int n_off
  }
  class OvlInfo {
    int hook_ok
    int enabled
    int enhanced
    int promax
    int gpu
    int keys_disabled
    unsigned threads
    double physx_ms
    double cpu_total
    double cpu_game
    double cpu_top
    double game_cores
    OvlKeys keys
    OvlStats st
  }
  class OvlPopup {
    unsigned game
    int level
    unsigned threads
    int adaptive
    int budget_fixed
    int budget_fps
    int budget_bench
    int keys_disabled
    OvlKeys keys
  }
  class OvlFull {
    OvlInfo in
    OvlPopup mode
    float* cpu
    int cpu_n
    float* step_ms
    unsigned char* step_flags
    int step_n
    OvlHaul* haul
    int threads
    double load_ms
    int workers
  }
  class OvlConfig {
    int mode
    int pos
    int pos_x
    int pos_y
    float scale
    unsigned interval_ms
    int full
    int states
    unsigned popup_ms
  }
  class OvlHaul {
    int primed
    double phase
    double load
  }
  OvlInfo *-- OvlStats
  OvlInfo *-- OvlKeys
  OvlPopup *-- OvlKeys
  OvlFull *-- OvlInfo
  OvlFull *-- OvlPopup
  OvlFull *-- OvlHaul
```

Три детали, которые легко потерять:

- `OvlInfo.gpu` (`loader/par_overlay.h:54`) — не «есть ли видеокарта», а «физику считает GPU»: значение даёт
  `par_ctl_on_gpu` (`loader/par_ctl.h:124`), читающая `physx_processor`. В этом режиме таймингов CPU-хука нет, и
  карточка рисует другую строку C (`loader/par_overlay.c:507`).
- `OvlPopup.level` принимает `-1..4`, где `-1` — хука нет, `4` — PhysX на GPU (`ovl_level`,
  `loader/par_overlay.c:448`). Это не режим панели, а **уровень вывода**, и строки попапа выбираются по нему.
- `OvlFull` (`loader/par_overlay.h:200`) ссылается на буферы, а не содержит их: массив загрузок ядер и массив
  шагов живут в статиках игрового слоя (`loader/par_overlay_gfx.c:281`), ядро только читает.

## 3. Конечный автомат статуса и его interlock-переходы

Состояние оверлея — одно 32-битное слово `overlay_status` по смещению `0xBC` (`loader/par_ctl.h:79`), где старший
бит `PC_OVL_SUPPORTED` (`loader/par_overlay_state.h:10`) отличает «loader без оверлея» (слово равно 0) от
«поддерживается, но ждёт», а младший байт несёт код из `loader/par_overlay_state.h:11-16`.

| Код | Значение | Кто ставит | Отменяется ли |
| --- | --- | --- | --- |
| `PC_OVL_WAITING` | карточка ещё не рисовалась | `ovs_attach`, `ovs_tick`, `undo_unavailable` | переход штатный |
| `PC_OVL_ACTIVE` | карточка хотя бы раз легла в back buffer | `ovs_drawn` (`loader/par_overlay_state.c:160`) | да, при выключении |
| `PC_OVL_NO_DXGI` | back buffer Direct3D 10/11 не принимает карточку | `par_overlay_draw_dxgi` (`loader/par_overlay_dxgi.c:178`) | да, кадром D3D9 или успешной пробой |
| `PC_OVL_NO_FPS` | Present-хуки выключены файлом `par_nofps.txt` | `par_fps_start` (`loader/par_fps.c:408`) | нет до перезапуска игры |
| `PC_OVL_NO_HOOK` | хук Present не установлен и ни один кадр не прошёл | `hook_failed` (`loader/par_fps.c:306`) | да, кадром через другой путь |
| `PC_OVL_FAILED` | исключение или серии неудач Direct3D | `ovs_fault` (`loader/par_overlay_state.c:162`) | нет, это на весь запуск |

```mermaid
stateDiagram-v2
  [*] --> WAITING: ovs_attach при старте
  WAITING --> ACTIVE: ovs_drawn после первой карточки
  ACTIVE --> WAITING: ovs_tick видит выключенный режим
  WAITING --> NO_DXGI: back buffer не принимает карточку
  WAITING --> NO_FPS: файл par_nofps.txt найден
  WAITING --> NO_HOOK: хук Present не установлен
  NO_DXGI --> WAITING: кадр D3D9 или удачная проба
  NO_HOOK --> WAITING: кадр пришёл через другой хук
  NO_FPS --> NO_FPS: отмены нет
  ACTIVE --> FAILED: исключение или тридцать неудач подряд
  NO_DXGI --> FAILED: то же
  FAILED --> FAILED: только перезапуск игры
```

Переходы защищены атомарно. `move_status` (`loader/par_overlay_state.c:31`) делает compare-exchange по всему слову
и возвращает 1, только если слово было ровно в ожидаемом состоянии, поэтому два потока не могут одновременно
увести один и тот же статус в разные стороны. `unavailable_status` (`loader/par_overlay_state.c:35`) — цикл CAS,
который **не перетирает** `PC_OVL_FAILED`: если оверлей уже погас из-за исключения, более поздний вердикт
«back buffer не подходит» его не воскресит.

Отдельная тонкость — порядок записи в `ovs_unavailable` (`loader/par_overlay_state.c:135`): сначала режим уходит в
`OVL_MODE_OFF`, прежнее значение сохраняется в `g_saved`, и лишь потом меняется статус. Комментарий в коде говорит
почему: статус — это то, что разрешает `ovs_frame9` действовать, и он должен застать сохранённый режим на месте.
Функция `undo_unavailable` (`loader/par_overlay_state.c:147`) при отмене вердикта достаёт `g_saved` одним
`XCHG`, чтобы возврат режима не произошёл дважды при двух кадрах одновременно.

```mermaid
sequenceDiagram
  participant FX as fps_thread
  participant RT as render thread
  participant OV as ovs в par_overlay_state.c
  participant PB as панель
  FX->>OV: ovs_unavailable с NO_HOOK, кадров не было
  OV->>OV: g_saved равен прежнему режиму, режим в OFF
  RT->>OV: ovs_frame9 кадр Direct3D 9 пришёл
  OV->>OV: move_status NO_HOOK в WAITING, XCHG g_saved
  OV-->>RT: режим вернулся как был
  PB->>OV: STORE overlay_mode 2 полный
  RT->>OV: ovs_drawn WAITING в ACTIVE
```

## 4. Кто пишет режим: панель, клавиши, конфигурация

Слово `overlay_mode` (`loader/par_ctl.h:78`) помечено как «UI <-> loader, оба могут писать» — то есть это не
команда и не ответ, а общее намерение. Три источника пишут его по-разному.

1. **Панель** пишет слово напрямую; loader замечает это на тике: `ovs_tick` (`loader/par_overlay_state.c:164`)
   сравнивает слово с `g_seen` и печатает строку `par/overlay: ... (panel)`. Тот же тик гасит запрос, который не
   может работать: если статус `FAILED` или «inert», режим принудительно возвращается в `OVL_MODE_OFF`
   (`loader/par_overlay_state.c:169`).
2. **Клавиши внутри игры** идут через `ovs_toggle` (`loader/par_overlay_state.c:112`) и `ovs_hotkey`
   (`loader/par_overlay_state.c:122`). Переключаясь из выключенного состояния, они восстанавливают `g_last_on` —
   предпоследний непустой режим, а не «simple» (строка `loader/par_overlay_state.c:118`). `ovs_hotkey` — это
   переключатель simple/full по F7, и он намеренно **не включает** оверлей: при выключенном режиме клавиша ничего
   не делает (`loader/par_overlay_state.c:128`), потому что базовая карточка остаётся под управлением панели.
3. **Конфигурация** читается один раз при старте и применяется через `ovs_config_mode`
   (`loader/par_overlay_state.c:107`), а положение — через `ovs_config_pos` (`loader/par_overlay_state.c:73`).

Клавиши ловит отдельный поток `key_thread` (`loader/par_fps.c:345`), а не панель: так они работают при любом
integrity level панели и при любой игре. Он опрашивает состояние каждые 15 мс и только когда окно фокуса
принадлежит этому процессу (`loader/par_fps.c:352-354`). Вызовы — `par_overlay_toggle` (`loader/par_fps.c:379`),
`par_overlay_cycle` (`loader/par_fps.c:380`), `par_overlay_move` (`loader/par_fps.c:383`).

```mermaid
sequenceDiagram
  participant KT as key_thread
  participant PS as par_shortcut_down
  participant GF as gfx в par_overlay_gfx.c
  participant OV as ovs
  participant CK as par_overlay_tick
  KT->>PS: PK_OVERLAY
  PS-->>KT: клавиша нажата, модификаторы точные
  KT->>GF: par_overlay_toggle
  GF->>OV: ovs_toggle меняет overlay_mode
  CK->>OV: ovs_tick видит новое слово
  OV-->>CK: карточка нужна, статус WAITING
  CK->>CK: sample и растеризация, публикация g_shared
```

Важное следствие: hotkey-поток пишет слово режима, а фактическую карточку пересчитывает **следующий** тик
фонового потока. Значит между нажатием и первым кадром проходит до 100 мс, и если оверлей ещё не видел back
buffer (`g_bb_known`, `loader/par_overlay_gfx.c:45`), карточка не появится вовсе, пока render thread не опубликует
размер через `par_overlay_backbuffer` (`loader/par_overlay_gfx.c:415`).

## 5. Кольцо кадров и ovl_stats

`ovl_stats` (`loader/par_overlay.c:42`) — единственная функция, которая превращает кольцо `ParCtl.frames`
(`loader/par_ctl.h:107`, `PARCTL_FRAMES` = 2048 — `loader/par_ctl.h:16`) в числа на карточке. Вход: указатель на
кольцо, его размер, счётчик `frames_total`, «сейчас» в мс и окно наблюдения. Игровой слой зовёт её с окном 30 000 мс
(`loader/par_overlay_gfx.c:290`).

Правила отбора кадров, каждое из которых может обнулить показатель:

- кольцо короче 64 слотов или `total == 0` — результат пустой, `valid` не выставлен (`loader/par_overlay.c:48`);
- читаются самые свежие записи, движение от `total - 1` назад; при **полном** кольце 32 старых слота отбрасываются
  (`loader/par_overlay.c:50`), потому что loader может писать в них прямо во время чтения;
- `age = now - t_ms` отрицательный считается нулём (`loader/par_overlay.c:55`): часы игры и loader'а могут разойтись;
- кадр старше `max(window_ms, 1000)` обрывает цикл (`loader/par_overlay.c:56`) — кольцо упорядочено по времени;
- `ms <= 0` отбрасывается, и это же отсекает NaN (`loader/par_overlay.c:57`); `ms > 2000` не считается (загрузочные
  экраны и паузы, `loader/par_overlay.c:59`).

Четыре показателя считаются из разных множеств, и это легко упустить:

| Поле | Окно | Смысл |
| --- | --- | --- |
| `fps_now` | последние 1000 мс | просто число кадров за секунду (`loader/par_overlay.c:64`) |
| `frame_ms` | последние 1000 мс | средняя длительность кадра (`loader/par_overlay.c:65`) |
| `fps_avg` | окно наблюдения (30 с) | `1000 / среднее` |
| `fps_low1` | окно наблюдения | `1000 / среднее` по худшим `n/100` кадрам |
| `fps_on` / `fps_off` | окно наблюдения | средние по кадрам с флагом bit0 и без него |

`fps_now` — это **не** среднее, а счётчик: сколько Present-ов попало в последнюю секунду. Отсюда «1% low» красится
янтарём только если худшие кадры заметно ниже среднего за то же окно (`loader/par_overlay.c:492` в составе
простой карточки), а не когда `fps_now` мал.

```mermaid
flowchart TD
  A["кольцо ParCtl.frames и frames_total"] --> B{"total больше нуля и кольцо не короче 64"}
  B -- нет --> Z["пустой результат, valid ноль"]
  B -- да --> C["идём назад от самого свежего слота"]
  C --> D{"возраст кадра"}
  D -- "больше окна" --> E["стоп: дальше только старее"]
  D -- "меньше секунды" --> F["копка для fps_now и frame_ms"]
  D -- "в окне" --> G{"длительность от нуля до 2000 мс"}
  G -- нет --> C
  G -- да --> H["tmp и сумма, плюс деление на on и off по флагу"]
  H --> I["qsort по tmp, худшие одна сотня"]
  F --> J["fps_now как счётчик, frame_ms как среднее"]
  I --> K["fps_low1"]
```

Сортировка `qsort` (`loader/par_overlay.c:71`) идёт по буферу `tmp[4096]`, поэтому верхняя граница выборки — 4096
кадров (`loader/par_overlay.c:51`). На 30-секундном окне при 144 fps это 4096 из 4320: самые старые кадры окна
просто не попадают в «1% low». Это незаметно на экране, но значит, что **1% low оверлея и 1% low панели считаются
по разным множествам**, и сверять их напрямую нельзя (находка W7-07).

## 6. Позиция карточки: permille-слово, якоря и ovl_place

Положение — второе общее слово, и оно тоже может быть испорчено наполовину. Решение: одна 32-битная запись
`overlay_pos` по смещению `0x138` (`loader/par_ctl.h:94`), упакованная как `PC_OVL_POS_SET | y << 16 | x`
(`loader/par_overlay_state.h:22`), где `x` и `y` — тысячные доли свободной области (0..1000), а старший бит
означает «значение записано осознанно». Проверка валидности — `PC_OVL_POS_VALID`
(`loader/par_overlay_state.h:25`): бит установлен **и** обе координаты не больше 1000. Так читатель никогда не
увидит `x` от одного перетаскивания вместе с `y` от другого.

`ovs_pos_tick` (`loader/par_overlay_state.c:89`) делает три вещи на каждом тике фонового потока:

- невалидное слово (нулевое или мусор) лечится одним CAS: прежнее хорошее значение возвращается на место, и это
  не затирает слово, которое панель успела обновить (`loader/par_overlay_state.c:92-96`);
- каждое увиденное валидное слово запоминается в `g_pos_good` (`loader/par_overlay_state.c:97`);
- строка в лог печатается только когда значение **наблюдено дважды подряд** (`loader/par_overlay_state.c:99`),
  поэтому одно перетаскивание в панели даёт одну строку, а не двадцать.

Якоря положения живут в ядре: `ovl_pos_anchor` (`loader/par_overlay.c:154`) переводит код `OVL_POS_*` в пару
permille, `ovl_pos_match` (`loader/par_overlay.c:162`) ищет, совпадает ли свободная позиция с одним из якорей,
`ovl_pos_next` (`loader/par_overlay.c:168`) обходит цикл «углы и середины сторон» для Ctrl+Alt+M, а
`ovl_pos_name` (`loader/par_overlay.c:185`) даёт человекочитаемое имя для лога. Направление «выше/ниже» экрана
считает `ovl_pos_above` (`loader/par_overlay.c:194`) — от него зависит, раскрывается попап вверх или вниз.

`ovl_place` (`loader/par_overlay.c:202`) превляет permille в пиксели с учётом размера back buffer и размера
карточки; отступ берётся из пропорции экрана (`bh / 90`, но не меньше 6 пикселей), а вспомогательная `share`
(`loader/par_overlay.c:196`) округляет долю с половиной в сторону от нуля и умеет отрицательную «комнату» — это
случай, когда карточка шире окна и комната отрицательна.

```mermaid
flowchart LR
  CFG["ovl_parse_config pos и x y"] --> AN["ovl_pos_anchor в permille"]
  HOT["Ctrl+Alt+M"] --> NX["ovl_pos_next по кругу якорей"]
  PNL["панель OverlayPicker"] --> WR["STORE overlay_pos одним словом"]
  AN --> WR
  NX --> WR
  WR --> TK["ovs_pos_tick: валидность, лечение мусора, лог по двум наблюдениям"]
  TK --> PL["ovl_place с учётом margin и fixed_h"]
  PL --> PIX["координаты x y на back buffer"]
```

## 7. Растеризатор глифов: контуры, signed-area и gamma

Текст оверлей рисует сам. Формы глифов — сгенерированная таблица `loader/par_overlay_font.h` (файл помечен
`GENERATED by tools/gen_overlay_font.py` на строке 1), 95 печатных ASCII от DejaVu Sans Mono, regular и bold,
в единицах шрифта `OVLF_UPM` = 2048, с моноширинным шагом `OVLF_ADVANCE` = 1233
(`loader/par_overlay_font.h:8-13`). Кодировка потока операций: `0 x y` — начало контура, `1 x y` — отрезок,
`2 cx cy x y` — квадратичная кривая, `3` — замыкание.

Растеризация (`rasterize`, `loader/par_overlay.c:320`) не использует растеризатор Windows и не строит полигоны:
она накапливает **алгебраическую площадь** в плавающем поле `acc` шириной `w + 2` (шаг со строкой-зазором),
покрываемую затем в одноканальную маску.

```mermaid
flowchart TD
  OPS["поток операций глифа в единицах шрифта"] --> BB["обход: минимум и максимум координат"]
  BB --> BOX["left, top, w, h с запасом по пикселю и отсев чужих размеров"]
  BOX --> ACC["аккумулятор acc по строкам stride"]
  ACC --> LN["acc_line для отрезков контура"]
  ACC --> QD["acc_quad для квадратичных кривых"]
  LN --> RUN["бегущая сумма по x"]
  QD --> RUN
  RUN --> CL["модуль суммы, ограниченный сверху единицей"]
  CL --> GM["степень 0.8 как гамма и умножение на 255"]
  GM --> MSK["одноканальная маска глифа"]
```

Два приёма, которые стоит понимать при доработке:

- `acc_line` (`loader/par_overlay.c:263`) добавляет вклад отрезка в **все** пиксели строки от его левого края —
  это классический трюк signed-area: после суммирования по x накопление равно по модулю покрытию, а по знаку —
  направлению обхода контура.
  Сглаживание выполняется с шагом флаттенинга 0.1 пикселя, поэтому кривые не «лесенят» на малых кеглях.
- `acc_quad` (`loader/par_overlay.c:302`) разбивает квадратичную кривую на отрезки на лету, без явных кривых Безье
  в растере.
- Гамма 0.8 (`loader/par_overlay.c:363`) поднята специально: тонкие светлые штрихи на тёмной карточке иначе
  исчезают.

Пиксели маски наносятся на карточку `blend_px` (`loader/par_overlay.c:239`), где `a` — это покрытие 0..255, а
карточка **непрозрачна**: альфа-смешивания с фоном игры нет ни в каком из слоёв (см. раздел 15).

## 8. Кэш глифов и вывод текста

`glyph_get` (`loader/par_overlay.c:370`) — прямой кэш из 1024 слотов (`GCACHE`, `loader/par_overlay.c:317`) с
4-слотовым зондированием. Ключ — `(bold ? 0x1000000 : 0) | (px << 8) | ch`, то есть **кегль входит в ключ**:
каждый размер растеризуется один раз, а не масштабируется на лету. Слот выбирается смесью
`ch * 2654435761 ^ px * 40503 ^ bold * 0x9E37` (`loader/par_overlay.c:377`) — числа золотого сечения Фибоначчи,
разнесённые по разным множителям, чтобы соседние коды символов и соседние кегли не сталкивались.

```mermaid
sequenceDiagram
  participant DT as draw_text
  participant GG as glyph_get
  participant GC as g_cache из 1024 слотов
  participant RS as rasterize
  DT->>GG: bold, px, ch
  GG->>GG: ключ и стартовый слот по смеси хешей
  GG->>GC: смотрим четыре соседних слота
  GC-->>GG: ключ совпал, маска готова
  GG-->>DT: глиф без растеризации
  Note over GG,RS: нет ни совпадения, ни свободного слота в окне
  GG->>GC: берём первый слот окна и затираем его
  GG->>RS: ops и off для нужного начертания, масштаб px на UPM
  RS-->>GG: маска и метрика x0 y0 w h
```

Если все четыре слота окна заняты, вытесняется **первый** (`loader/par_overlay.c:383`), а не давно используемый:
кэш простой, и это осознанный компромисс. Кегль зажат границами 4..400 (`loader/par_overlay.c:374-375`), а символ
вне диапазона печатной ASCII заменяется на `?` (`loader/par_overlay.c:373`) — так таблица не выходит за пределы 95
записей.

Метрика текста: `adv_of` (`loader/par_overlay.c:400`) пересчитывает шаг из единиц шрифта в пиксели с округлением,
`text_w` (`loader/par_overlay.c:401`) умножает её на длину строки (моноширинный шрифт позволяет), `cap_of`
(`loader/par_overlay.c:402`) даёт высоту заглавной буквы над базовой линией как `0.729 * px` — этой константой
выравниваются подписи над числами в рядах карточки. `draw_text` (`loader/par_overlay.c:404`) обходит символы и
смешивает маску в позицию `x + x0`, `base + y0`, возвращая `x` после последнего символа — отсюда строится
«пара метка/значение» (`pair`, `loader/par_overlay.c:440`).

## 9. Простая карточка: три ряда и авто-размер шрифта

`ovl_render_simple` (`loader/par_overlay.c:450`) рисует базовую карточку `272 x 88` проектировочных пикселей при
`scale` = 1 (`CARD_W`, `CARD_H`, `loader/par_overlay.c:428-429`), где масштаб зажат 0.5..6
(`clamp_scale`, `loader/par_overlay.c:431`). Все внутренние отступы проходят через макрос `U(v)` — умножение на
масштаб с округлением, поэтому карточка масштабируется целиком, без отдельных констант.

Палитра взята из панели (комментарий `loader/par_overlay.c:417`): `C_BG` = 0x181A1E, `C_BORDER` = 0x3C4048,
`C_TEXT` = 0x969CA6, `C_BRIGHT` = 0xEBEEF2, `C_ON` = 0x46C878, `C_OFF` = 0xEB5A50, `C_ENHANCED` = 0x7A54BE,
`C_PROMAX` = 0xD66E1E, `C_GPU` = 0x568C14, `C_AMBER` = 0xEBBE46. Рамка — это залитый прямоугольник цветом границы,
поверх которого на 1 пиксель внутрь залит фон (`loader/par_overlay.c:463-464`).

```mermaid
flowchart TB
  A["ряд A: название уровня режима и подсказки клавиш"] --> B["ряд B: крупные FPS, 1 LOW, FRAME MS"]
  B --> C["ряд C: доля физики, самый загруженный процессор, число потоков"]
  A2["полоса цвета режима под текстом ряда A"] --> A
  B1["средняя за последнюю секунду и янтарь при провалах"] --> B
  C1["ветка GPU PhysX вместо долей CPU"] --> C
```

Ряд A (`loader/par_overlay.c:466-481`) — единственное место, где карточка объясняет себя: подпись режима даёт
`ovl_mode_label` (`loader/par_overlay.c:537`), цвет — `ovl_mode_colour` (`loader/par_overlay.c:541`), а тёмная
полоса под текстом — это тот же цвет режима, сдвинутый вправо на бит (`(mode_col & 0xFEFEFE) >> 1`,
`loader/par_overlay.c:468`). Подсказки строятся каскадом из реально назначенных клавиш (`loader/par_overlay.c:471-479`):
если влезают обе — «F5/F6: MODE», если одна — «F6: NEXT MODE», если ничего — «KEYS: EXTRA SETTINGS». Для GPU-PhysX
подсказка режима бессмысленна, и там печатается «F7: INFO» (`loader/par_overlay.c:474`).

Ряд C (`loader/par_overlay.c:516-522`) — три величины, и каждая может быть `--`:

- доля кадра, которую занимает физика: `physx_ms / frame_ms`, и только если хук установлен, оценка получена и
  `frame_ms > 0` (`loader/par_overlay.c:518`);
- загрузка самого занятого логического процессора (`loader/par_overlay.c:520`), янтарём при 90 и выше;
- число потоков физики, но **не меньше двух** (`loader/par_overlay.c:521`): одинарный поток показывается как 1,
  а значение 0 или 1 из блока не показывается как 1 там, где физика многопоточная.

Авто-уменьшение шрифта — цикл `while (px > 7 && text_w(px, "самая широкая строка") > доступная ширина) --px`
(`loader/par_overlay.c:522`, та же форма на `loader/par_overlay.c:510`): размер выбирается по худшему возможному
набору цифр, поэтому ряд не «прыгает» при смене значений.

## 10. Попап режима: строки по играм и кривые раскрытия

Попап — это короткий («что сейчас происходит») развернутый блок под карточкой: он открывается сам, когда режим
меняется, и живёт `HOLD_MS` = 4000 мс, раскрываясь за `UNFOLD_MS` = 220 мс и сворачиваясь за `FOLD_MS` = 260 мс.

Содержимое строит `ovl_popup_lines` (`loader/par_overlay.c:600`): до `LINES` = 12 строк по
`OVL_POPUP_COLS` = 40 символов (`loader/par_overlay.h:139`), каждой — вид `OVL_LINE_FEATURE` /
`OVL_LINE_KEY` / `OVL_LINE_NOTE` (`loader/par_overlay.h:144-146`). Текст собирается через вариадический `add_line`
(`loader/par_overlay.c:547`), имена клавиш вставляются `pack_key`/`add_keys`
(`loader/par_overlay.c:556`, `loader/par_overlay.c:564`), а бюджет BL2 добавляет отдельная
`add_bl2_budget` (`loader/par_overlay.c:592`). Набор строк выбирается по паре «игра × уровень», поэтому
в `ovl_popup_lines` семь ветвей: BL2, MIRRORS, MAFIA, METRO, ARKHAM, ARKHAM_CITY, GPU.

```mermaid
stateDiagram-v2
  [*] --> Closed
  Closed --> Unfolding: уровень режима реально сменился
  Unfolding --> Hold: кривая раскрытия дошла до единицы
  Hold --> Folding: четыре секунды прошли
  Folding --> Closed: сворачивание завершено
  Unfolding --> Folding: новый режим пришёл на середине раскрытия
  Hold --> Unfolding: панель просит полный режим, попап гасится
```

Три вещи в этом блоке сделаны неочевидно:

- **Раскрытие — кубическая кривая** (`ovl_popup_reveal`, `loader/par_overlay.c:685`), а не линейная: сначала строки
  появляются быстро, в конце притормаживают; та же форма у сворачивания, только с другим знаком.
- **Полный режим гасит попап** (`ovs_hotkey` -> `InterlockedExchange(&g_popup_until, 0)`,
  `loader/par_overlay_gfx.c:320`): в полной карточке информация о режиме открыта постоянно, и дублировать её
  всплывающим блоком нельзя.
- **Уровень режима должен наблюдаться дважды**: `popup_tick` (`loader/par_overlay_gfx.c:126`) хранит
  `g_level_seen` и `g_level_pending` (`loader/par_overlay_gfx.c:125`) и открывает попап только когда новое значение
  уровня увидено два тика подряд. Это защита от промежуточного состояния блока, когда панель уже записала запрос,
  а loader ещё не применил его (поля `enabled`, `effects_mode`, `effects_promax` пишутся раздельно).

`popup_info` (`loader/par_overlay_gfx.c:188`) наполняет `OvlPopup` из `ParCtl`, а заголовок блока выбирается в
`ovl_render_popup` (`loader/par_overlay.c:719`): когда карточки нет (например, попап единственный), рисуется
шапка с названием режима — `header` 1 или 2 в зависимости от направления раскрытия
(`loader/par_overlay_gfx.c:365`).

## 11. Полная карточка: лента, бары, график шагов, блок SCENE

`ovl_render_full` (`loader/par_overlay.c:1114`) рисует простую карточку и добавляет под неё блок высотой
`FULL_EXTRA_H` = 280 проектировочных пикселей (`loader/par_overlay.c:880`) с четырьмя зонами: лента-«stickmen»
начинается на `FULL_STRIP_TOP` = 42, бары ядер — на `FULL_CPU_TOP` = 122, график шагов — на `FULL_STEP_TOP` = 188
(`loader/par_overlay.c:881-883`), а подписи — кеглем `FULL_NOTE_PX` = 9 с принудительной подгонкой `fit_px`
(`loader/par_overlay.c:878`).

```mermaid
flowchart TB
  SC["простая карточка: ряды A B C"] --> ST["лента движущихся фигур: кто тянет команду физики"]
  ST --> CB["бары по каждому логическому процессору, группировка по классам"]
  CB --> SH["график шагов физики с пунктиром бюджета"]
  SH --> SE["блок SCENE: счётчики из сцены игры"]
  SC --> PU["строки информации о режиме, открыты постоянно"]
```

**Лента** (`render_strip`, `loader/par_overlay.c:948`) — уменьшенная копия полоски «hobble meter» из панели:
фигурки-«потягушки» рисуются `puller` (`loader/par_overlay.c:839`), тележки — `cart` (`loader/par_overlay.c:861`),
состояния берутся из `OvlHaul`, который обновляет `ovl_haul_step` (`loader/par_overlay.c:810`). Физика модели:
`effort_of` (`loader/par_overlay.c:792`) переводит fps в «усилие» (спокойно около 100, четверть при 60, половина
при 40, полное при 15), `pos_of` (`loader/par_overlay.c:800`) — в положение фигуры по горизонтали, `team_of`
(`loader/par_overlay.c:808`) — в число фигур (1..12), `class_of` (`loader/par_overlay.c:791`) — в класс
по порогам `k_class_ms`. Подписи ленты объясняют вывод прямыми словами: «1 THREAD DRAGS», «TOO SMALL TO SPLIT»,
«%d OF %d THREADS SHARE» (форматные строки в коде, `loader/par_overlay.c:948` и далее). Для GPU-PhysX есть
своя ветвь `render_strip_gpu` (`loader/par_overlay.c:918`) с `gpu_hauler` (`loader/par_overlay.c:887`) и
`gpu_cart` (`loader/par_overlay.c:909`) — там вместо усилия фигур показывается нагрев.

**Бары ядер** (`render_cpu`, `loader/par_overlay.c:1019`) берут массив загрузок и рисуют по полосе на логический
процессор, окрашивая по той же шкале, что и панель (`heat`, `loader/par_overlay.c:833` — зелёный -> янтарный ->
красный). Если доступная ширина мала относительно числа баров (`aw / bars < 2`), соседние бары делят одну полосу:
блок не превращается в кашу на маленьком окне.

**График шагов** (`render_steps`, `loader/par_overlay.c:1052`) читает кольцо `ParCtl.hist`
(`loader/par_ctl.h:103`, `PARCTL_HIST` = 512 — `loader/par_ctl.h:15`) и рисует вертикальные штрихи: `OVL_STEP_PAR`
(многопотобный шаг), `OVL_STEP_SMALL` (слишком маленький для дробления), `OVL_STEP_OFF` (хук выключен). Шкала
держится до 20 мс, но расширяется, если не меньше 2 % шагов выше (`loader/par_overlay.c:1052`), а пунктиром
нанесён бюджет кадра `1000 / hz`.

**Блок SCENE** (`render_scene`, `loader/par_overlay.c:1098`, высота — `scene_block_h`
`loader/par_overlay.c:1092`) печатает построчно пары «метка/значение» из `OvlSceneStat`
(`loader/par_overlay.h:198`, до `OVL_SCENE_MAX` = 24) — то, что сцена игры сообщает через экспорты волны W6
(например, инвентарь Mafia II).

## 12. Фоновый поток: par_overlay_tick как конвейер

`par_overlay_tick` (`loader/par_overlay_gfx.c:325`) — сердце волны. Он вызывается из `fps_thread`
(`loader/par_fps.c:318`) после `Sleep(100)` и проходит десять стадий строго в таком порядке:

1. `ovs_tick()` — разрешение на работу (лог изменения режима, гашение невозможного запроса);
2. `ovs_pos_tick()` — положение;
3. `ovs_pos` + `ovl_pos_above` — направление раскрытия;
4. `full_transition` (`loader/par_overlay_gfx.c:313`) — анимация simple/full;
5. `popup_tick` — попап (только когда полной карточки нет);
6. ранний выход: нет карточки и нет попапа, **или** render thread ещё не показал back buffer
   (`loader/par_overlay_gfx.c:337`);
7. сборка ключа макета `key` — по нему решается, нужен ли новый рендер;
8. `sample()` (`loader/par_overlay_gfx.c:286`) — числа;
9. растеризация в `g_work` (`loader/par_overlay_gfx.c:367-374`);
10. публикация в `g_shared` под блокировкой (`loader/par_overlay_gfx.c:377-380`).

Ключ макета устроен из битов (`loader/par_overlay_gfx.c:338-340`): карточка, полнота, попап, его `t0`, направление,
а при идущей анимации — ещё и `g_full_t0`, пропущенный через число золотого сечения. Смысл: любая смена, которую
пользователь увидит, должна дать новую картинку **немедленно**, а не через `interval_ms`. Перестроение кадра под
другое направление (вверх/вниз) тоже входит в ключ (`loader/par_overlay_gfx.c:340`) — иначе карточка осталась бы
разложенной для прошлого края экрана.

```mermaid
sequenceDiagram
  participant FP as fps_thread
  participant TK as par_overlay_tick
  participant GB as g_bb_known и g_bb_w
  participant WA as ovs
  participant SH as g_shared под g_lock
  participant RT as render thread
  FP->>TK: каждые сто миллисекунд
  TK->>WA: ovs_tick, ovs_pos_tick
  TK->>GB: нужен ли рендер вообще
  GB-->>TK: нет размера: выход без растеризации
  TK->>TK: ключ макета и интервал
  TK->>SH: TryEnter, memcpy, Increment g_shared_gen
  RT->>SH: TryEnter, memcpy в g_stage, запомнить gen
  SH-->>RT: новый gen — карточка обновлена
  Note over TK,RT:TryEnter с обеих сторон: кто не взял, тот рисует прошлую карточку
```

Блокировка `g_lock` (`loader/par_overlay_gfx.c:111`) берётся **только** через `TryEnterCriticalSection` — и с
фоновой стороны (`loader/par_overlay_gfx.c:377`), и со стороны render thread (`loader/par_overlay_gfx.c:494`).
Под ней только `memcpy`, ни одного вызова Direct3D. Поэтому:

- render thread никогда не ждёт фонового потока (а значит, игра не тормозит из-за оверлея);
- фоновый поток никогда не ждёт игры;
- в худшем случае кадр игры получает предыдущую карточку, что при 100 мс интервале не видно.

Публикация считается по счётчику поколений `g_shared_gen` (`loader/par_overlay_gfx.c:114`), а не по времени:
`stage_card` (`loader/par_overlay_gfx.c:492`) копирует, только если `g_staged_gen != g_shared_gen`, а
`ovl_stats`-подобная проверка «сменилась ли картинка» на render thread даёт и DXGI-слой: `par_overlay_card`
(`loader/par_overlay_gfx.c:445`) возвращает `gen`, и DXGI-слой по нему решает, нужен ли переконвертация в
`R8G8B8A8` (`loader/par_overlay_dxgi.c:136`).

Три статических буфера, между которыми ходит картинка, стоит запомнить: `g_work` (цель растеризации фонового
потока, `loader/par_overlay_gfx.c:112`), `g_shared` (опубликованная, `loader/par_overlay_gfx.c:113`) и `g_stage`
(частная копия render thread, `loader/par_overlay_gfx.c:405`). Лишняя копия в `g_stage` нужна затем, чтобы
upload в текстуру (`LockRect`/`UnlockRect`) не шёл под блокировкой и не зависел от того, что фоновый поток
перерисовывает кадр в ту же память.

## 13. Источники чисел: процессор, ядра, оценка нагрузки, шаги

Четыре функции игрового слоя дают все числа на карточке; каждая со своими границами честности.

`sample_cpu` (`loader/par_overlay_gfx.c:202`) считает две величины через `GetSystemTimes` и `GetProcessTimes`
(доля времени процесса и машины целиком) и сглаживает их экспоненциально: новая доля входит с весом 0.35, старая
с 0.65. Без сглаживания число на 100-миллисекундном тике прыгало бы от 0 до 100.

`sample_cores` (`loader/par_overlay_gfx.c:224`) берёт **попроцессорные** загрузки из
`NtQuerySystemInformation` с классом 8 (`SYSTEM_PROCESSOR_PERFORMANCE_INFORMATION`, структура `CpuPerf` на
48 байт, `loader/par_overlay_gfx.c:223`): сумма `idle`, `kernel`, `user`, `dpc`, `interrupt`. Функция вызывается
без объявления через `GetProcAddress`-подобную связку (`NtQsiFn`, `loader/par_overlay_gfx.c:222`) — отсюда
безопасная деградация: если вызов не удался, баров просто нет.

`physx_per_frame` (`loader/par_overlay_gfx.c:246`) — единственная оценка доли физики, и она **не** берётся из
готового среднего блока. Она снимает счётчики `calls_par`, `calls_small`, `calls_off`, `frames_total`, ждёт
полной секунды (`loader/par_overlay_gfx.c:256`) и передаёт приращения в `par_load_estimate` вместе со скользящими
средними `avg_par_ms`, `avg_small_ms`, `avg_off_ms`, `avg_speedup` (`loader/par_ctl.h:73`). Результат — две
величины: `wall_pf` (стена кадра на физику) и `work_pf` (сколько работы физики приходится на кадр). Оценка
сбрасывается при смене `enabled` (`loader/par_overlay_gfx.c:252`), иначе переключение режима выглядело бы как
всплеск нагрузки.

`read_steps` (`loader/par_overlay_gfx.c:266`) читает кольцо `hist`, но **оставляет последние 16 слотов**
(`loader/par_overlay_gfx.c:268`) — их loader может писать прямо сейчас. Флаги берутся по двум младшим битам, то
есть `OVL_STEP_*`.

```mermaid
flowchart LR
  GS["GetSystemTimes и GetProcessTimes"] --> SC["sample_cpu через сглаживание 0.35"]
  NQ["NtQuerySystemInformation класс 8"] --> SK["sample_cores на каждый логический процессор"]
  CN["счётчики вызовов и avg-средние ParCtl"] --> PE["physx_per_frame раз в секунду"]
  HI["hist кольца шагов без последних шестнадцати"] --> RS["read_steps"]
  FR["frames кольцо Present-ов"] --> OS["ovl_stats с окном тридцать секунд"]
  SC --> IN["OvlInfo"]
  SK --> IN
  PE --> IN
  OS --> IN
  SK --> AR["массив загрузок ядер для баров"]
  RS --> GR["график шагов и workers"]
  IN --> CARD["карточка целиком"]
  AR --> CARD
  GR --> CARD
```

Последние две строки `sample` (`loader/par_overlay_gfx.c:300-305`) дают то, что панель показывает иначе:
`cpu_top` — максимум по массиву ядер (`loader/par_overlay_gfx.c:301`; простая карточка показывает именно его,
поэтому «одна нить на пределе» видна сразу), а `game_cores` — доля процесса, умноженная на число логических
процессоров
(`GetActiveProcessorCount(ALL_PROCESSOR_GROUPS)`), то есть «процессоров в кавычках». Для стенда 4c/8t это значит,
что 100 % одного ядра — это 0.125 от `game_cores`, а не 0.5: знаменатель здесь — все логические процессоры всех
групп, а не физические ядра.

Ещё одна деталь тика, влияющая на достоверность: полная карточка перерисовывается каждые `FULL_FRAME_MS` = 100 мс
(`loader/par_overlay_gfx.c:284`), а не каждые `g_interval_ms` (по умолчанию 250 мс,
`loader/par_overlay_gfx.c:42`), и условие использует `-20` мс запаса (`loader/par_overlay_gfx.c:341`,
`loader/par_overlay_gfx.c:345`), чтобы тик таймера не «промахнулся» на несколько миллисекунд и лента не
дёргалась.

## 14. Слой Direct3D 9: текстура, state block, порядок вызовов

Direct3D 9 — старший путь (`loader/par_overlay_gfx.c:385` и далее). Карточка кладётся в текстуру
`D3DFMT_A8R8G8B8` в пуле `D3DPOOL_MANAGED` с размером, округлённым до степени двойки
(`pow2_at_least`, `loader/par_overlay_gfx.c:410`; `CreateTexture` — `loader/par_overlay_gfx.c:515`), и рисуется
одним `DrawPrimitiveUP` в виде triangle strip с четырьмя вершинами `OVL_VERTEX` (FVF = transformed + diffuse +
texcoord, `loader/par_overlay_gfx.c:385`). Текстура отпускается, как только оверлей гаснет (`drop_texture`,
`loader/par_overlay_gfx.c:459`), потому что ресурсы D3D9 держат устройство живым.

```mermaid
sequenceDiagram
  participant HK as hook_present9
  participant D9 as par_overlay_draw9
  participant TE as g_tex и g_stage
  participant SB as state block
  participant DV as устройство игры
  HK->>D9: device игры, кадр главного окна
  D9->>D9: par_overlay_showing и par_overlay_busy_enter
  D9->>DV: TestCooperativeLevel
  DV-->>D9: OK или потерян: выход без рисования
  D9->>DV: GetBackBuffer и GetDesc
  D9->>D9: par_overlay_backbuffer публикует размеры
  D9->>TE: card_ready, то есть CreateTexture и LockRect при новом gen
  D9->>DV: GetRenderTarget текущей цели
  D9->>SB: save_state: CreateStateBlock ALL или BeginStateBlock и запись twice
  D9->>DV: SetRenderTarget back buffer, если игра рисовала в другую цель
  D9->>DV: BeginScene
  D9->>DV: set_card_states и DrawPrimitiveUP strip
  D9->>DV: EndScene, SetRenderTarget обратно, Apply, Release
```

Порядок восстановления состояния — единственное место, где ошибка стоит зависшей игры, и он зафиксирован в
`frame_finish` (`loader/par_overlay_gfx.c:467`): **отпустить блокировку карточки → разблокировать текстуру →
закрыть незавершённую запись state block → `EndScene` → вернуть render target и поверхность глубины → `Apply`
state block → `Release` захваченных ссылок**. Комментарий объясняет, почему `Apply` идёт после
`SetRenderTarget`: установка цели рисования сама сбрасывает viewport, а блок состояний его возвращает.

Функция `set_card_states` (`loader/par_overlay_gfx.c:541`) — точный список того, что карточка меняет: viewport и
scissor на размер back buffer, пустые шейдеры, `OVL_FVF`, обнулённые stream 0 и индексы, `StreamSourceFreq` = 1,
`NPatchMode` = 0, solid/Gouraud, без depth и stencil, без alpha test, без culling, альфа-смешивание
`SRC_ALPHA`/`INVSRCALPHA`, без scissor test, включённое отсечение и ноль плоскостей, без fog/specular/lighting,
полная маска мультисемплинга, запись во все четыре канала всех четырёх целей, `sRGB` выключен, stage 0 =
`MODULATE(TEXTURE, DIFFUSE)` и для цвета, и для альфы, stage 1 выключен, sampler 0 = clamp/point/point/none без
sRGB, и текстура карточки.

Ключевой приём `states=min` (`save_state`, `loader/par_overlay_gfx.c:576`): `BeginStateBlock` **записывает** все
вызовы состояний, не применяя их, поэтому `set_card_states` вызывается дважды (`loader/par_overlay_gfx.c:584` и
`loader/par_overlay_gfx.c:632`) — один раз под записью, один раз по-настоящему. Так список «что сохраняем» и
«что трогаем» физически не может разойтись. После `EndStateBlock` идёт `Capture`
(`loader/par_overlay_gfx.c:594`), который подставляет в блок настоящие значения игры; viewport и scissor
записываются на размере **текущей** цели (`rw x rh`), потому что на размере back buffer запись могут отвергнуть,
когда привязана меньшая поверхность.

`visible_rows` (`loader/par_overlay_gfx.c:426`) считает, сколько строп опубликованной картинки показать в этом
кадре: при анимации разворота это растущая или убывающая часть (`ovl_detail_reveal`), при попапе — фиксированная
высота тела плюс раскрывающаяся часть, а при нижнем положении картинка обрезается **сверху** (`r0 = g_stage_h - vis`,
`loader/par_overlay_gfx.c:441`) — то есть в текстуру попадают нижние строки, и карточка не «уезжает» за край.

Текстура привязывается к устройству: при смене устройства старая текстура отпускается (`loader/par_overlay_gfx.c:509`),
а `g_dev` хранит **без** ссылки на устройство (комментарий `loader/par_overlay_gfx.c:402`) — иначе loader держал бы
игровое устройство живым после его уничтожения.

## 15. Слой DXGI: запись в back buffer без ресурсов

Для Direct3D 10/11 оверлей вообще не использует graphics API: карточка пишется прямо в back buffer одним
`UpdateSubresource` (`loader/par_overlay_dxgi.c:151` для D3D11, `loader/par_overlay_dxgi.c:157` для D3D10). Нет
шейдера, нет состояния, нет ресурсов, живущих дольше вызова — следовательно, ничего не нужно сохранять и
восстанавливать, а `ResizeBuffers` игры не находит нашей ссылки на back buffer (она бы сорвала resize в
 exclusive fullscreen).

Цена такого решения — три ограничения, и каждое даёт `PC_OVL_NO_DXGI` с текстом причины в лог
(`loader/par_overlay_dxgi.c:123-125`):

- **нет смешивания**: карточка непрозрачна, фон под ней затирается;
- **мультисемплинг не принимается**: `samples > 1` — отказ (`loader/par_overlay_dxgi.c:123`);
- **только 8-битные RGBA/BGRA**: `px_kind` (`loader/par_overlay_dxgi.c:50`) принимает
  `B8G8R8A8_TYPELESS/UNORM/UNORM_SRGB`, `B8G8R8X8_*` (три варианта) и `R8G8B8A8_*` (три варианта); всё остальное —
  отказ с числом `DXGI_FORMAT` в строке лога.

```mermaid
flowchart TD
  PR["Present через DXGI, не TEST"] --> SB["par_overlay_busy_enter: один рисунок за раз на любой API"]
  SB --> AC["dx_acquire: GetDevice сначала как D3D10, потом как D3D11"]
  AC --> GB["GetBuffer ноль как текстуре"]
  GB --> DS["GetDesc: ширина, высота, формат, число сэмплов"]
  DS --> OK{"samples равна единице и формат восьмибитный RGBA или BGRA"}
  OK -- нет --> ND["NO_DXGI с причиной, лог один раз"]
  OK -- да --> CD["par_overlay_card: копия картинки под блокировкой"]
  CD --> CV{"формат RGBA"}
  CV -- да --> CN["ovl_convert_card в g_conv, только при смене gen или размера"]
  CV -- нет --> PP["ovl_place даёт x y"]
  CN --> PP
  PP --> BOX["D3D_BOX на область карточки и stride равна cw на четыре"]
  BOX --> UP["UpdateSubresource в back buffer"]
  UP --> FN["dx_finish: снять предикацию обратно, отпустить ссылки"]
```

Порядок опроса устройства **не** алфавитный: `dx_acquire` (`loader/par_overlay_dxgi.c:86`) спрашивает
`ID3D10Device` первым (`loader/par_overlay_dxgi.c:89`), и только при неудаче — `ID3D11Device`
(`loader/par_overlay_dxgi.c:100`). Комментарий (`loader/par_overlay_dxgi.c:82-84`) объясняет: на современном
Windows устройство D3D10 отвечает и как D3D11 (проверено `fpstest -Mode d3d10`), а обратное неверно — и если
спросить сначала D3D11, карточка, записанная через «D3D11-путь», до back buffer не долетает. Это классическая
ловушка: оба вызова успешны, разница видна только на картинке.

Идентификаторы интерфейсов вписаны литералами (`loader/par_overlay_dxgi.c:25-28`), а не взяты из `dxguid.lib` —
по той же причине, по которой loader не линкует `d3d11.lib`: 32-битный DLL не должен зависеть от библиотек SDK.
Использованы макросы `CINTERFACE`/`COBJMACROS` (`loader/par_overlay_dxgi.c:16-18`), и `d3d11.h` подключается
**раньше** `d3d10.h` — Windows SDK отказывается отдавать `d3d10.h` раньше `d3d10_1.h`, который тянет `d3d11.h`
(комментарий `loader/par_overlay_dxgi.c:19`).

`ID3D11Predicate`/`ID3D10Predicate` — единственное игровое состояние, которое DXGI-слой трогает: включённая
предикация с ложным условием **пропустила бы** запись (`loader/par_overlay_dxgi.c:149`), поэтому она снимается и
обязательно возвращается в `dx_finish` (`loader/par_overlay_dxgi.c:69-72`), в том числе после исключения.

## 16. Выбор адаптера: чего в коде нет и что это значит для стенда

Здесь волна поправляет предпосылку этапа D. В плане D4 написано, что «`loader/par_overlay_dxgi.c` выбирает
DXGI-адаптер». Проверено иначе: **выбора адаптера в коде loader'а нет ни в одном модуле**. Поиск по
`CreateDXGIFactory`, `EnumAdapters`, `DXGI_ADAPTER` даёт совпадения только во внешнем
`playground/build/.../joltphysics-src/TestFramework/Renderer/DX12/RendererDX12.cpp`; ни `loader/`, ни
`tools/UnhobbleX/` этих вызовов не содержат.

Что происходит на самом деле:

- DXGI-слой **не** создаёт свапчейн и **не** создаёт устройство. Он получает их у игры:
  `IDXGISwapChain_GetDevice` (`loader/par_overlay_dxgi.c:89`, `loader/par_overlay_dxgi.c:100`) и
  `IDXGISwapChain_GetBuffer` (`loader/par_overlay_dxgi.c:93`, `loader/par_overlay_dxgi.c:104`). Адаптер тот, что
  выбрала сама игра при создании свапчейна.
- Хуки ставятся на **машинные** функции: `hook_d3d9` (`loader/par_fps.c:244`) создаёт одноразовое устройство на
  адаптере 0 с флагами `D3DCREATE_SOFTWARE_VERTEXPROCESSING | D3DCREATE_DISABLE_DRIVER_MANAGEMENT`
  (`loader/par_fps.c:255`, константы `0x20 | 0x100 | 0x800`, с запасным вариантом `HAL` без управления драйвером на
  `loader/par_fps.c:256`), а `hook_dxgi` (`loader/par_fps.c:270`) — одноразовый свапчейн
  `D3D_DRIVER_TYPE_HARDWARE` с падением на `D3D_DRIVER_TYPE_WARP` (`loader/par_fps.c:280-281`), и в обоих вызовах
  адаптер передаётся `NULL` — его выбирает сам DXGI по окну вывода. Эти устройства
  нужны **только** чтобы узнать адрес функции `Present` в `d3d9.dll`/`dxgi.dll` и патчить её; окно — невидимая
  `STATIC` 16x16 (`loader/par_fps.c:239-242`), размеры буфера 8x8, `NULLREF`-устройство в D3D9 создаётся специально,
  чтобы не мешать fullscreen-игре (комментарий `loader/par_fps.c:255`).
- Значит, оверлей на стенде с гибридной выдачей (Intel HD 4600 держит экран, RTX 3060 Ti считает физику) попадает
  в тот же back buffer, в который пишет игра. Никакой «второй адаптер» оверлею не нужен и не создаётся — и
  потому падение в `NO_DXGI` на таком стенде может быть вызвано **не** адаптером, а форматом или мультисемплингом
  буфера, который игра взяла от другого адаптера.

Точек отказа в этом слое четыре, и ни одна не про адаптер: устройство свапчейна не отвечает ни как Direct3D 10, ни
как Direct3D 11 (`loader/par_overlay_dxgi.c:111`); back buffer мультисэмплирован
(`loader/par_overlay_dxgi.c:123`); формат вне списка восьми 8-битных RGBA и BGRA, которые знает `px_kind`
(`loader/par_overlay_dxgi.c:50-58`, отказ на `loader/par_overlay_dxgi.c:124-125`); и серия упавших вызовов —
`DX_MAX_FAILS` это 30 кадров подряд (`loader/par_overlay_dxgi.c:30`, ветка `loader/par_overlay_dxgi.c:180-183`,
которая зовёт `ovs_fault()`). Первые три дают код `-2`: статус уходит в `NO_DXGI` один раз со строкой
`the Direct3D 10/11 back buffer cannot take the card (...)` (`loader/par_overlay_dxgi.c:175-179`), и счётчик
упавших кадров обнуляется. Четвёртый путь накопительный и выключает оверлей до конца запуска.

Практический вывод для этапа D: править в этом слое нечего, надо диагностировать. Все четыре причины уже видны в
`physx_loader.log` без изменения кода — формат печатается в строке отказа (`loader/par_overlay_dxgi.c:125`),
число выборок читается из `SampleDesc.Count` (`loader/par_overlay_dxgi.c:96`, `loader/par_overlay_dxgi.c:107`),
а отказ устройства — из строки `loader/par_overlay_dxgi.c:111`. Понятие «адаптер вывода» существует в коде ровно
в одном служебном месте: фиктивный свапчейн хука с `NULL`-адаптером (`loader/par_fps.c:280`), и в его back buffer
никто не рисует. Поэтому «первый адаптер» и «адаптер вывода» — не одно и то же, и для карточки на гибридной
выдаче не используется ни то, ни другое.

## 17. Отказоустойчивость: SEH, счётчики неудач, порядок освобождения

Оверлей работает внутри чужого процесса, поэтому каждая точка входа со стороны игры обёрнута в SEH, а сама
функция — без исключений внутри: `par_overlay_draw9` и `par_overlay_draw_dxgi` не содержат `__try`, обёртку даёт
вызывающий (`loader/par_overlay_gfx.h:9`, `loader/par_overlay_gfx.h:20`).

```mermaid
flowchart TD
  IN["Present игры"] --> BUSY["par_overlay_busy_enter через InterlockedExchange по g_busy"]
  BUSY -- уже рисуем --> LEAVE["выход, этот кадр пропускается"]
  BUSY -- взяли --> DRAW["рисование"]
  DRAW --> R{"результат"}
  R -- "нарисовано" --> OK["g_fail в ноль, ovs_drawn"]
  R -- "нечего рисовать" --> NE["g_fail не меняется"]
  R -- "back buffer не принимает" --> ND["ovs_unavailable с причиной, лог один раз"]
  R -- "вызов упал" --> CF{"неудач подряд больше тридцати"}
  CF -- нет --> RT["пробуем в следующем кадре"]
  CF -- да --> FL["ovs_fault: гасим оверлей на весь запуск"]
  R -- "исключение" --> EX["внешний __except вызывает par_overlay_fault или par_overlay_dxgi_fault"]
  EX --> FIN["освобождение в безопасном порядке"]
  FIN --> LV["busy_leave всегда выполняется"]
```

Счётчики неудач: `MAX_FAILS` = 30 в D3D9-слое (`loader/par_overlay_gfx.c:39`) и `DX_MAX_FAILS` = 30 в DXGI-слое
(`loader/par_overlay_dxgi.c:30`). Сбрасываются они и при успехе, и при вердикте «back buffer не подходит»
(`loader/par_overlay_dxgi.c:176`), то есть серии осмысленных отказов не приводят к `FAILED`.

Освобождение ресурсов построено вокруг приёма «сначала вынеси, потом отпускай». `dx_finish`
(`loader/par_overlay_dxgi.c:63`) копирует `g_dx` в локальную структуру и обнуляет статик
(`loader/par_overlay_dxgi.c:66-68`), поэтому повторный вызов (возможный, если исключение случится внутри одного из
`Release`) ничего не находит и не отпускает ссылку дважды. Осознанная цена: если `Release` упал, всё, что шло
после него, остаётся unreleased — утечка лучше двойного освобождения в процессе игры. Тот же приём у
`par_overlay_dxgi_fault` (`loader/par_overlay_dxgi.c:197`) с вложенным `__except`
(`loader/par_overlay_dxgi.c:202`), который на втором отказе просто зануляет `g_dx` и отпускает блокировку карточки.

Третья линия защиты — «не оставлять следов»: `par_overlay_card` никогда не ждёт (`loader/par_overlay_gfx.h:32`),
`stage_card` и публикация идут через `TryEnter` (раздел 12), текстура отпускается при выключении
(`loader/par_overlay_gfx.c:602`), а `busy_enter` гарантирует, что две точки входа (D3D9-Present и DXGI-Present в
игре, показывающей оба API) не рисуют одновременно в одни статики.

## 18. Интерфейсы волны

| Интерфейс | Объявление | Кто вызывает | Направление |
| --- | --- | --- | --- |
| `par_overlay_init` | `loader/par_overlay_gfx.h:6` | `par_fps_start` (`loader/par_fps.c:403`) | чтение `par_overlay.txt`, `PXPAR_OVERLAY` |
| `par_overlay_tick` | `loader/par_overlay_gfx.h:7` | `fps_thread` (`loader/par_fps.c:318`) | фон: числа -> картинка |
| `par_overlay_wanted` | `loader/par_overlay_gfx.h:8` | `hook_present9` (`loader/par_fps.c:84`) | рисовать ли сейчас |
| `par_overlay_showing` | `loader/par_overlay_gfx.h:30` | `par_overlay_draw9`, `par_overlay_draw_dxgi` | карточка или попап |
| `par_overlay_draw9` | `loader/par_overlay_gfx.h:9` | `hook_present9` (`loader/par_fps.c:85`) | D3D9, render thread |
| `par_overlay_fault` | `loader/par_overlay_gfx.h:10` | `__except` (`loader/par_fps.c:86`) | гашение после исключения |
| `par_overlay_draw_dxgi` | `loader/par_overlay_gfx.h:20` | `hook_presentdxgi` (`loader/par_fps.c:183`) | DXGI, render thread |
| `par_overlay_dxgi_probe` | `loader/par_overlay_gfx.h:21` | `hook_presentdxgi` (`loader/par_fps.c:181`) | возврат после `NO_DXGI` |
| `par_overlay_dxgi_fault` | `loader/par_overlay_gfx.h:22` | `__except` (`loader/par_fps.c:185`) | гашение после исключения |
| `par_overlay_status` | `loader/par_overlay_gfx.h:17` | `hook_presentdxgi` (`loader/par_fps.c:178`) | код статуса |
| `par_overlay_unavailable` | `loader/par_overlay_gfx.h:14` | `par_fps_start` (`loader/par_fps.c:408`) | вердикт `NO_FPS` |
| `par_overlay_frame9` | `loader/par_overlay_gfx.h:16` | `hook_present9` (`loader/par_fps.c:83`) | отмена `NO_DXGI`/`NO_HOOK` |
| `par_overlay_toggle` / `cycle` / `move` | `loader/par_overlay_gfx.h:11-13` | `key_thread` (`loader/par_fps.c:379-383`) | клавиши F8/F7/Ctrl+Alt+M |
| `par_overlay_busy_enter` / `leave` | `loader/par_overlay_gfx.h:25-26` | оба слоя | один рисунок за раз |
| `par_overlay_backbuffer` | `loader/par_overlay_gfx.h:27` | оба слоя | размер для масштаба |
| `par_overlay_origin` | `loader/par_overlay_gfx.h:28` | оба слоя | `ovl_place` в пикселях |
| `par_overlay_card` | `loader/par_overlay_gfx.h:31` | оба слоя | картинка + `gen` |
| `par_overlay_unlock` | `loader/par_overlay_gfx.h:33` | обработчики исключений | отпустить блокировку |
| `ovs_*` | `loader/par_overlay_state.h` | конфигурация и оба слоя | автомат статуса и положения |
| `ovl_*` ядра | `loader/par_overlay.h` | игровой слой | статистика, макет, растер |
| `par_shortcut_down` | `loader/par_shortcuts.h:66` | `key_thread` | назначенные клавиши |

## 19. Рубильники: файлы-маркеры, конфигурация и клавиши

| Рубильник | Где читается | Эффект |
| --- | --- | --- |
| `par_overlay.txt` рядом с loader'ом | `par_overlay_init` (`loader/par_overlay_gfx.c:69`) | `mode=`, `pos=`, `x=`, `y=`, `scale=`, `interval=`, `states=`, `popup=`, `off|simple|full` |
| `PXPAR_OVERLAY` | `loader/par_overlay_gfx.c:69` | тот же текст из переменной окружения, читается после файла |
| `par_nofps.txt` | `par_fps_start` (`loader/par_fps.c:404-409`) | Present-хуки выключены -> `PC_OVL_NO_FPS`, оверлея нет до перезапуска |
| `par_nokeys.txt` | `par_fps_start` (`loader/par_fps.c:422-428`) | игровой поток клавиш не создаётся, `fps_state` бит4 |
| `unhobblex_shortcuts.txt` | `par_shortcut` (`loader/par_shortcuts.h:20`) | 15 назначений плюс строка `flight 0|1` |
| `ovl_parse_config` | `loader/par_overlay.c:99` | парсер текста: `#` начинает комментарий, строки без `=` игнорируются |
| F7 / F8 / Ctrl+Alt+M | `loader/par_shortcuts.h:10-12`, `loader/par_fps.c:379-383` | full/simple, вкл/выкл, перестановка к краю экрана |
| `states=min` | `loader/par_overlay_gfx.c:43` | экономный state block вместо `D3DSBT_ALL` (экспериментально) |
| `popup=off` | `loader/par_overlay_gfx.c:46` | попап не открывается при смене режима |

Формат файла клавиш жёстко проверяется (`loader/par_shortcuts.h:37-52`): первая строка обязана быть
`UnhobbleX shortcuts 1` (`loader/par_shortcuts.h:40`), далее ровно `PK_COUNT` = 15 строк «id значение» в порядке
возрастания id, в значении разрешены только биты `0x107ff`, код клавиши не меньше 8, чистые модификаторы как
«клавиша действия» запрещены (`loader/par_shortcuts.h:45-46`), а для нелётных действий (ранее `PK_RISE`)
модификаторы не допускаются вовсе. Конфликты проверяются попарно (`loader/par_shortcuts.h:50-52`) с учётом флага
`flight`: в лётном режиме действия `PK_RISE`/`PK_DESCEND`/`PK_BOOST`/`PK_CANCEL` могут совпадать по клавише.
Перечитка — не чаще раза в 500 мс, под `SRWLOCK`, а дефолты (`loader/par_shortcuts.h:14`) включают
`VK_F9` для записи и Ctrl+Alt-комбинации для режимов.

Ещё один «невидимый» рубильник — `DXGI_PRESENT_TEST` (`loader/par_overlay_dxgi.c:170`): кадры проверки
видимости окна не рисуются, и их же не считает `hook_presentdxgi` (`loader/par_fps.c:170-174`). В Metro Last Light
таких Present-ов по одному на каждый настоящий, и без проверки счётчик fps был бы вдвое выше.

Наконец, поведение при нехватке места: если карточка шире или выше back buffer, кадр просто не рисуется
(`loader/par_overlay_gfx.c:615`, `loader/par_overlay_dxgi.c:130`) без всякого отказа в статусе — маленькое окно
игры не делает оверлей недоступным, он возвращается, когда окно вырастет.

## 20. Риски и находки

Формат: номер, серьёзность (высокая / средняя / низкая), место, что не так, воспроизводимость.

- **W7-01, средняя — отсутствующий документ.** `loader/par_overlay_gfx.h:2`, `loader/par_overlay_gfx.c:2` и
  `loader/par_overlay_dxgi.c:2` ссылаются на `docs/OVERLAY.md` как на источник дизайна и лимитов, но файла в
  репозитории нет. Воспроизводимо: `git ls-files docs` не даёт его.
- **W7-02, средняя — отсутствующий тестовый каталог.** `loader/par_overlay.h:3` и `loader/par_overlay_state.h:3-4`
  ссылаются на `minisim/overlay_preview.c` и `minisim/overlay_state_test.c`; каталога `minisim/` в форке нет.
  Значит, портируемая сборка ядра и тесты автомата статуса в апстрим не включены, и проверка правок оверлея
  средствами проекта невозможна — это прямая задача для этапа B/D.
- **W7-03, высокая — предпосылка «выбор адаптера» неверна.** См. раздел 16: перечисления адаптеров в `loader/`
  и `tools/` нет, устройство и буфер берутся у игры. Пункт D4 нужно переформулировать.
- **W7-04, средняя — отсутствие смешивания в DXGI-пути.** Карточка затирает пиксели игры, включая alpha-часть
  целей с `B8G8R8X8` (формат принимается, `loader/par_overlay_dxgi.c:54`), а в D3D9-пути смешивание есть
  (`loader/par_overlay_gfx.c:555`). Одна и та же карточка на двух API выглядит по-разному; причина — метод
  записи, а не настройки.
- **W7-05, средняя — «1% low» и «fps_now» из разных множеств.** См. раздел 5: `fps_now` — счётчик последней
  секунды, а окно `ovl_stats` — 30 с с отсечкой по 4096 кадрам. Показатели рядом в одном ряду карточки
  (`loader/par_overlay.c:483-503`) сравнивать напрямую нельзя.
- **W7-06, средняя — приоритет D3D10 над D3D11 требует комментария в коде.** `dx_acquire`
  (`loader/par_overlay_dxgi.c:86`) делает это правильно, но причина описана только в комментарии; правка
  «починить порядок запросов» выглядит улучшением и молча ломает картинку в D3D10-играх.
- **W7-07, средняя — `hist` читается с отсечкой последних 16 слотов** (`loader/par_overlay_gfx.c:268`). На
  быстром шаге физики это заметная часть окна: график шагов всегда отстаёт от текущего шага, и «самый свежий пик»
  на карточке появляется с задержкой.
- **W7-08, низкая — `ovl_stats` использует `tmp[4096]` на стеке** (`loader/par_overlay.c:44`), 16 КиБ. Функция
  вызывается на фоновом потоке с стеком 256 КиБ (`loader/par_fps.c:419`), поэтому запас есть, но перенос вызова на
  render thread или в поток с малым стеком даст переполнение.
- **W7-09, средняя — `g_conv` освобождается без обнуления `g_conv_cap`.**
  `loader/par_overlay_dxgi.c:134` делает `free(g_conv)` и выделяет заново, а при неудаче `malloc` оставляет
  прежний `g_conv_cap` (`loader/par_overlay_dxgi.c:134`); путь возвращает -1 и повторит попытку, так что двойного
  освобождения нет, но чтение `g_conv` при `g_conv == NULL` должно исключаться именно этим возвратом — при
  доработке легко потерять.
- **W7-10, средняя — статик `g_dx` на один кадр** (`loader/par_overlay_dxgi.c:40`). DXGI-слой не поддерживает два
  свапчейна одновременно: если игра показывает два окна (загрузчик и основную сцену), второй Present затирает
  состояние первого. Защита — `busy_enter` (`loader/par_overlay_dxgi.c:171`), но она сериализует, а не разделяет
  кадры.
- **W7-11, средняя — предикация снимается даже при probe** (`loader/par_overlay_dxgi.c:150`,
  `loader/par_overlay_dxgi.c:156` в общем коде `dx_draw`, который вызывается и из
  `par_overlay_dxgi_probe`, `loader/par_overlay_dxgi.c:191`). Проба каждый 16-й кадр
  (`loader/par_fps.c:179-181`) трогает состояние игры, хотя рисовать ничего не должна; возврат в `dx_finish`
  корректен, но сам факт записи в устройство вне кадра с карточкой — риск для игр, чувствительных к вызовам.
- **W7-12, низкая — `g_logged` в DXGI-слое это маска двух API** (`loader/par_overlay_dxgi.c:44`,
  `loader/par_overlay_dxgi.c:159`), поэтому «first card drawn» печатается максимум дважды за запуск. Это задумано,
  но строка не различает resize: после смены режима на другой формат и обратно в лог ничего не вернётся.
- **W7-13, средняя — состояние D3D9 «in_scene» и «recording» восстанавливаются только в правильном порядке.**
  `frame_finish` (`loader/par_overlay_gfx.c:467`) обрабатывает оба, но `set_card_states` под записью
  (`loader/par_overlay_gfx.c:584`) и по-настоящему (`loader/par_overlay_gfx.c:632`) должны остаться одинаковыми по
  составу вызовов: любое расхождение молча даёт несохранённое состояние игры.
- **W7-14, средняя — нет ссылки на устройство.** `g_dev` хранится как «сырой» указатель
  (`loader/par_overlay_gfx.c:402`), корректность держится на `TestCooperativeLevel`
  (`loader/par_overlay_gfx.c:606`) и на том, что Present приходит с живым устройством. Это разумно, но любой
  перенос рисования вне Present (например, из таймера) станет висячим указателем.
- **W7-15, низкая — UTF-16 в конфиге обрабатывается как низшие байты.** `apply_config`
  (`loader/par_overlay_gfx.c:54`) рассчитывает на BOM PowerShell-редиректа, то есть ASCII-настройки из
  `>`-редиректа читаются, а не-ASCII имена положений — нет. Для этапа D это значит: конфиг писать в ASCII.
- **W7-16, средняя — `PC_OVL_FAILED` необратим намеренно, а `NO_FPS` необратим по файлу.** Разница
  (`loader/par_overlay_state.h:14-16`, `loader/par_overlay_state.c:145`) видна только в комментариях; пользователю
  обе ситуации выглядят одинаково («оверлей не появился»), и в логе строка про `par_nofps.txt` появляется в другой
  секунде.
- **W7-17, низкая — размер карточки зависит от `g_bb_h`, а не от ширины**
  (`current_scale`, `loader/par_overlay_gfx.c:274`), с зажимом 0.75..4. На очень широком низком окне (RDP
  1360x768) карточка получается мельче, чем ожидается, и подсказки клавиш уходят в «KEYS: EXTRA SETTINGS»
  (`loader/par_overlay.c:478`).
- **W7-18, средняя — оверлей не переключается сам при смене back buffer между API.** Статус `NO_DXGI` снимается
  кадром D3D9 (`ovs_frame9`, `loader/par_overlay_state.c:156`) или успешной пробой (`ovs_dxgi_ok`,
  `loader/par_overlay_state.c:157`), но `ACTIVE -> WAITING` происходит только когда режим выключен
  (`loader/par_overlay_state.c:170`): счётчик «нарисовано» не сбрасывается при смене режима работы GPU, и панель
  продолжает показывать ACTIVE там, где последний Present был давно.
- **W7-19, низкая — ключ макета не включает размер back buffer.** `key` в `par_overlay_tick`
  (`loader/par_overlay_gfx.c:338`) собран из флагов и таймеров, но не из `g_bb_w`/`g_bb_h`; пересчёт масштаба
  происходит из-за того, что `current_scale()` меняется, а не из-за ключа. После resize картинка может пережить
  один тик со старым масштабом.
- **W7-20, средняя — `ovs_hotkey` намеренно не включает оверлей** (`loader/par_overlay_state.c:128`). Поведение
  документировано комментарием, но в `README` апстрима и в отсутствующем `docs/OVERLAY.md` его нет, и пользователь
  считает это отказом клавиши.

## 21. Что волна даёт для этапа D

- **D4 переписывается.** «Выбрать адаптер вывода» в оверлее нечего: адаптер выбирает игра, loader пишет в её back
  buffer (`loader/par_overlay_dxgi.c:86`). Заменяем пункт на диагностику: снять для стенда строку отказа
  `the Direct3D 10/11 back buffer cannot take the card (...)` (`loader/par_overlay_dxgi.c:177`), в которой уже есть
  `DXGI_FORMAT` и причина, и проверить три сценария — Intel HD 4600 как окно игры, RTX 3060 Ti как окно игры,
  RDP-адаптер как окно игры. Если формат окажется `R16G16B16A16_FLOAT` или `B8G8R8X8_UNORM` при MSAA, принять
  ограничение и документировать его.
- **Три сценария разобраны по коду 2026-12-21; прогон остался невозможен.** На стенде нет ни Steam, ни установленной
  игры, а все три сценария — это один и тот же путь loader'а: адаптер не выбирается loader'ом
  (`loader/par_overlay_dxgi.c:86`), поэтому различие сценариев не в коде, а в том, какой back buffer приносит игра.
  Все три проходят или падают по одним и тем же четырём точкам отказа. Смотреть в `physx_loader.log` три строки:
  успех — `first card drawn (Direct3D %d): %dx%d at (%d,%d) on a %ux%u back buffer (DXGI_FORMAT %d)`
  (`loader/par_overlay_dxgi.c:161`); отказ — `the Direct3D 10/11 back buffer cannot take the card (%s)`
  (`loader/par_overlay_dxgi.c:177`) с подстановкой причины из `loader/par_overlay_dxgi.c:111`, `:123` или `:125`;
  выключение — `Direct3D 10/11 calls keep failing (%d frames in a row)` (`loader/par_overlay_dxgi.c:182`) либо
  `exception %08X while drawing in a Direct3D 10/11 game` (`loader/par_overlay_dxgi.c:200`).
- **Оконный, фоновый и fullscreen-режимы различаются в соседнем слое — в хуке `Present`.** Оконный режим игры может
  делать `DXGI_PRESENT_TEST` рядом с каждым кадром, и они не считаются кадрами (`loader/par_fps.c:170-174`, лог
  `loader/par_fps.c:172`). Фоновый режим (`par_bgactive.txt`) превращает `DXGI_STATUS_OCCLUDED` в `S_OK`, чтобы игра
  не останавливала рисование за другими окнами (`loader/par_fps.c:158-164`, лог `loader/par_fps.c:162`) — это и есть
  путь замеров на RDP-стенде через `par_bg.c`. Эксклюзивный fullscreen и alt-tab не требуют особой заботы: запись в
  back buffer через `UpdateSubresource` не требует шейдера, состояния рендера, вида и ресурса, переживающего вызов,
  игровое состояние не сохраняется и не восстанавливается, а `ResizeBuffers` игры никогда не найдёт нашей ссылки на
  back buffer (`loader/par_overlay_dxgi.c:4-8`). В состоянии `NO_DXGI` back buffer смотрится заново каждый 16-й кадр
  (`loader/par_fps.c:179-182`, счётчик `probe_tick` с маской `& 15`), поэтому resize или смена режима, которые чинят
  буфер, возвращают оверлей без правки кода.
- **Формулировка «правка одна» требует поправки: путь через смешивающий offscreen-буфер — это смена метода, а не
  одна правка.** Смешивание требует шейдера, состояния рендера и ресурса, переживающего вызов, то есть сохранения и
  восстановления состояния игры — ровно от чего комментарий `loader/par_overlay_dxgi.c:4-8` отказался намеренно.
  Формат `R16G16B16A16_FLOAT` отпадает дважды: `px_kind` знает только восемь 8-битных форм
  (`loader/par_overlay_dxgi.c:50-58`), а конвертер карточки работает с `OVL_PX_RGBA8`
  (`loader/par_overlay_dxgi.c:132-141`, вызов `ovl_convert_card`). Значит остаётся два честных исхода: принять
  ограничение и документировать его, либо отдельный проект с рендер-проходом — и это правка кода, которая ждёт
  явного слова хозяина.
- **Проверка правок оверлея требует переносимого билда.** Находки W7-01 и W7-02 означают, что `minisim/` нужно
  восстановить (или написать свой `overlay_preview.c`): ядро намеренно без Windows-вызовов
  (`loader/par_overlay.c`), поэтому карточку можно рендерить в PPM/BMP вне игры и сравнивать до/после без запуска
  игры. Это даёт и верификацию W7, и замену отсутствующему документу.
- **Границы честности чисел надо учитывать в `13-measurements.md`.** `physx_per_frame` обновляется раз в секунду
  (`loader/par_overlay_gfx.c:256`), `sample_cpu` сглажен коэффициентом 0.35 (`loader/par_overlay_gfx.c:202`),
  `read_steps` отбрасывает 16 последних слотов (`loader/par_overlay_gfx.c:268`), а `ovl_stats` отбрасывает кадры
  тяжелее 2000 мс и 32 старых слота полного кольца (`loader/par_overlay.c:50-59`). Для замера «до/после» на
  4c/8t надёжнее читать `ParCtl` из панели (поля `avg_*` и `frames[]`) или писать кольцо в файл, чем снимать
  значения с экрана оверлея.
- **Точки правки эвристик потока в UI оверлея** — `thr` в `loader/par_overlay.c:519` и
  `loader/par_overlay_gfx.c:349` (обе: `in->threads > 2 ? in->threads : 2`) и `workers` в
  `loader/par_overlay_gfx.c:357` (последний параллельный шаг + `last_woken`). На стенде с 8 логическими
  процессорами карточка «THREADS 12» из пресета апстрима будет врать по определению, поэтому правка D1 обязана
  синхронно пройтись по этим двум местам, иначе оверлей продолжит показывать старое число.
- **Оверлей как индикатор работы на RDP.** Строка `first card drawn (Direct3D %d): ... on a %ux%u back buffer`
  (`loader/par_overlay_dxgi.c:161`) даёт фактический размер буфера в момент замера — это самый дешёвый способ
  подтвердить, что игра на стенде рендерится в реальное окно, а не в нулевой buffer при сворачивании, что важно
  для замеров через `par_bg.c` (волна W6).
- **Мелочи, которые стоит чинить сразу** (дешёвые, не требуют замера): не включать пересчёт карточки при
  probe-кадре (W7-11), добавить `g_bb_w`/`g_bb_h` в ключ макета (W7-19), отличать в логе повторный успех после
  смены режима от первого (W7-12), вернуть `g_conv_cap` в ноль при неудаче `malloc` (W7-09).
