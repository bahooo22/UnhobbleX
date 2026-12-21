# 08 — Панель управления `tools/UnhobbleX/*.cs`

> Волна W8 аудита. Здесь разобрано всё, что написано на C# в папке `tools/UnhobbleX`: как устроен единственный
> процесс `UnhobbleX.exe`, какие классы за что отвечают, как панель находит игры, ставит и снимает loader, запускает
> тест-сцены, пишет замеры и где живёт её состояние на диске. Номера строк даны по коммиту форка, на котором
> закрыта волна; каждый якорь проверяется машинно скриптом гейта.

Содержание:

1. [Что покрывает волна и чего она не заменяет](#1-что-покрывает-волна)
2. [Площадь волны](#2-площадь-волны)
3. [Один MainForm на пять файлов](#3-один-mainform-на-пять-файлов)
4. [Точка входа и стражи запуска](#4-точка-входа-и-стражи-запуска)
5. [Block и Off: окно в общий блок](#5-block-и-off-окно-в-общий-блок)
6. [ModeView: что предлагает игра и в каком порядке писать](#6-modeview-что-предлагает-игра)
7. [Переключатель режима и панель загрузки](#7-переключатель-режима-и-панель-загрузки)
8. [Графики: кто считает и кто рисует](#8-графики-кто-считает-и-кто-рисует)
9. [Вкладки и макет: состояние интерфейса](#9-вкладки-и-макет-состояние-интерфейса)
10. [Installer: модели игры и снимок обнаружения](#10-installer-модели-игры-и-снимок-обнаружения)
11. [Дерево «обнаружение → установка → обновление → удаление»](#11-дерево-обнаружение-установка-обновление-удаление)
12. [GamePaths.ps1: второй путь к тем же папкам](#12-gamepathsp1-второй-путь-к-тем-же-папкам)
13. [GamesView: карточка прогресса и права администратора](#13-gamesview-карточка-прогресса)
14. [SceneLauncher: каталог сцен и запуск](#14-scenelauncher-каталог-сцен-и-запуск)
15. [Путь привилегий: копия скриптов и верификация](#15-путь-привилегий-копия-скриптов-и-верификация)
16. [Benchmarks: выбор, прогон, серия](#16-benchmarks-выбор-прогон-серия)
17. [BenchmarkVideo: кадр, звук и поиск ffmpeg](#17-benchmarkvideo-кадр-звук-и-поиск-ffmpeg)
18. [Оверлей со стороны панели](#18-оверлей-со-стороны-панели)
19. [Горячие клавиши](#19-горячие-клавиши)
20. [UnhobbleX-data: схема папки](#20-unhobblex-data-схема-папки)
21. [Cores.cs как точка правки D1](#21-corescs-как-точка-правки-d1)
22. [Риски и находки волны](#22-риски-и-находки-волны)
23. [Интерфейсы волны и границы](#23-интерфейсы-волны-и-границы)

---

## 1. Что покрывает волна и чего она не заменяет

Панель — это единственный пользовательский процесс проекта. Loader работает внутри чужой игры, мини-игра — отдельным
окном, скрипты — отдельными процессами PowerShell, а панель сидит между ними и делает четыре вещи:

- показывает живые цифры из общего блока `PhysXParCtl_<pid>`: кадры, стоимость физики, загрузку ядер;
- пишет в тот же блок желания пользователя: режим, число потоков, пороги планировщика, состояние и позицию оверлея;
- управляет файлами в папках игр: ставит, обновляет и снимает подставной `PhysXLoader.dll`, делает резервные копии;
- запускает остальное: тест-сцены, бенчмарки, мини-игру, саму игру, и при необходимости PowerShell-скрипты.

Волна W8 описывает код панели. Протокол общего блока и его смещения размечены в W2, поведение loader'а на другой
стороне провода — в W3–W7. Здесь важно то, что панель не «владеет» игрой: она единственный писатель блока, но не
единственный читатель, и часть решений принимает сама игра или драйвер NVIDIA.

```mermaid
flowchart TB
  subgraph PANEL["Процесс UnhobbleX.exe - панель"]
    MF["MainForm - окно и вкладки"]
    BLK["Block - отображение общего блока"]
    INS["Installer - файлы в папках игр"]
    SCN["SceneLauncher - запуск сцен"]
    BEN["BenchmarksView - прогоны и записи"]
    OVL["Overlay.cs - настройка оверлея"]
    SH["Shortcuts.cs - горячие клавиши"]
  end
  subgraph SIDE["Соседние процессы"]
    GAME["Игра с PhysXLoader.dll"]
    PG["Mini-game на Jolt"]
    PS["PowerShell - скрипты сцен"]
    FF["ffmpeg - запись видео"]
  end
  MF --> BLK
  MF --> INS
  MF --> SCN
  MF --> BEN
  MF --> OVL
  MF --> SH
  BLK -->|"общая память PhysXParCtl"| GAME
  SCN --> PS
  PS --> GAME
  BEN --> PS
  BEN --> FF
  MF -->|"встраивание по родительскому окну"| PG
```

## 2. Площадь волны

Пятнадцать файлов, 9 839 строк. Числа сняты `wc -l tools/UnhobbleX/*.cs` в рабочем дереве форка.

| Файл | Строк | Что в нём живёт |
| --- | --- | --- |
| `UnhobbleX.cs` | 2 894 | `Program`, `MainForm` (ядро), карты `Off`, `Block`, все графики монитора, макет, звук, темы |
| `Games.cs` | 2 395 | `Installer`, модели игр, `GameDiscovery`, `ProgressCard`, `GamesView`, `FolderPicker`, `ChoiceDialog` |
| `Benchmarks.cs` | 1 324 | `BenchmarkChoice`, `BenchmarkRun`, `BenchmarkCapture`, `BenchmarkChart`, `ModePlan`, `BenchmarksView` |
| `Scenes.cs` | 833 | `TestScene`, `SceneTake`, `SceneLauncher`, `ScenesView`, `GpuNotice`, `SetupNotice`, `PhysXChip` |
| `Overlay.cs` | 336 | `OvlStatus`, `OvlPos`, `OvlPosView`, `OverlayView`, `OverlayConfig` — вся логика позиции без контролов |
| `MiniGame.cs` | 292 | `MiniGamePackage`, `KeyHintBar`, `MiniGameView`, часть `MainForm` для вкладок мини-игры |
| `BenchmarkVideo.cs` | 283 | `WallClock`, `VideoSegment`, `LoopbackAudio`, `BenchmarkVideo`, поиск `ffmpeg` |
| `RunExplanation.cs` | 270 | `RunExplanation`, `RunExplanationDialog` — «что произошло в прогоне и почему» |
| `Modes.cs` | 265 | `PhysMode`, `GameId`, `EffectsStatus`, `Processor`, `GpuPhysXSupport`, `ModeChoice`, `EffectsTelemetry`, `ModeView` |
| `OverlayPicker.cs` | 231 | `PositionEventArgs`, `OverlayPicker` — картинка экрана с перетаскиваемой карточкой |
| `Shortcuts.cs` | 231 | `ShortcutSettings`, `ShortcutEditor`, часть `MainForm` для регистрации клавиш |
| `Cores.cs` | 143 | `CpuTopology`, `CpuSampler`, `CoresChart` — топология, снимок загрузки, столбики по ядрам |
| `Mafia2Profile.cs` | 134 | `Mafia2Profile`, `Bits`, `Node`, `Value` — чтение и правка `profile.dat` Mafia II |
| `DataFolder.cs` | 107 | `DataFolder`, `AppFiles` — где панель хранит свои файлы и где лежат ресурсы репозитория |
| `LaunchGuard.cs` | 101 | `LaunchGuard` — «панель уже открыта»: найти, попросить закрыться, дождаться |

Компилируется всё это одним `csc` без проекта. `tools/UnhobbleX/build.bat` выбирает компилятор в две строки: если задан
`VSROOT` и на месте Roslyn из каталога Visual Studio — берёт его (`tools/UnhobbleX/build.bat:10`), иначе падает на
Framework-компилятор `v4.0.30319` (`tools/UnhobbleX/build.bat:11`). Замер на стенде опроверг раннюю версию этого
аудита: `tools/vsenv.bat` не содержит `setlocal`, поэтому экспортирует `VSROOT` наружу — прямой вывод дал
`VSCMD_VER` 18.11.3 и `VSROOT`, равный каталогу VS 18 Professional, а Roslyn-компилятор на месте. Значит панель
собирается Roslyn из Visual Studio 18, а Framework-ветка — запасной путь для машины без VS с C++-инструментами.

Ограничение языка при этом остаётся, но по другой причине: код панели написан на C# 5 осознанно, чтобы запасная ветка
работала. Комментарий в `tools/UnhobbleX/OverlayPicker.cs:4` говорит об этом прямо: «Keep this C# 5 compatible like
the rest of the panel». Проверка по коду подтверждает: интерполяции строк в панели нет, expression-bodied членов нет,
`?.` нет; единственное совпадение по знаку `$` — регулярное выражение в `tools/UnhobbleX/Games.cs:612`. Практический
вывод для этапа D: любую правку панели (в том числе D1) надо писать на синтаксисе 2012 года — без интерполяции строк,
без `?.`, без `using static`, без локальных функций.

## 3. Один MainForm на пять файлов

`MainForm` — частичный класс, разложенный по пяти файлам. Это не модульность, а способ не держать три тысячи строк
в одном месте: каждый файл добавляет в класс свою вкладку и свою логику.

```mermaid
classDiagram
  class MainForm {
    Block blk
    int waitingThreads
    int waitingOverlay
    PhysMode demoPhys
    bool sceneSession
    ShortcutEditor shortcutEditor
    GamesView gamesView
    ScenesView scenesView
    BenchmarksView benchmarksView
    MiniGameView miniGameView
    HobblePanel hobble
    FpsPanel fpsPanel
    StepChart stepChart
    OverlayPicker pickOverlay
  }
  class UnhobbleXCs
  class ShortcutsCs
  class MiniGameCs
  class GamesCs
  class ScenesCs
  UnhobbleXCs <.. MainForm : ядро, вкладки, макет
  ShortcutsCs <.. MainForm : создание редактора и регистрация клавиш
  MiniGameCs <.. MainForm : EnsureMiniGame и вкладка мини-игры
  GamesCs <.. MainForm : EnsureGames и доступность запуска
  ScenesCs <.. MainForm : EnsureScenes и ShowScenes
```

Ядро лежит в `tools/UnhobbleX/UnhobbleX.cs:1419` и тянется до `tools/UnhobbleX/UnhobbleX.cs:2811` — полторы тысячи
строк на один класс. Остальные четыре дополнения коротки: `tools/UnhobbleX/Shortcuts.cs:187`,
`tools/UnhobbleX/MiniGame.cs:280`, плюс вкладки, живущие в собственных `UserControl`.

Зачем это читателю: любое поведение окна ищется не «в файле», а в классе. Поэтому дальше по волне якоря важнее
имён файлов: `MainForm.Connect` найдётся в `tools/UnhobbleX/UnhobbleX.cs:2200`, а `MainForm.RegisterShortcuts` —
в `tools/UnhobbleX/Shortcuts.cs:211`, хотя для компилятора это один и тот же тип.

## 4. Точка входа и стражи запуска

`Program.Main` делает четыре проверки до первого кадра и одну после
(`tools/UnhobbleX/UnhobbleX.cs:2828`):

1. `--demo` или `--shot` — превью-режим, запускается сразу и без стражей, чтобы снимки интерфейса не зависели от
   открытой панели (`tools/UnhobbleX/UnhobbleX.cs:2833`);
2. мьютекс `Local\UnhobbleX.PanelStartup` с ожиданием 10 секунд — два процесса не должны стартовать одновременно
   (`tools/UnhobbleX/UnhobbleX.cs:2834`);
3. `LaunchGuard.Prepare()` — а уже запущенная панель должна уступить место
   (`tools/UnhobbleX/LaunchGuard.cs:79`);
4. `DataFolder.CheckAtStartup()` — каталог данных должен быть доступен на запись
   (`tools/UnhobbleX/DataFolder.cs:31`).

Мьютекс освобождается не в блоке `finally`, а по событию `Shown` (`tools/UnhobbleX/UnhobbleX.cs:2853`): окно должно
появиться, прежде чем второй экземпляр перестанет ждать. `ReleaseStartupGate`
(`tools/UnhobbleX/UnhobbleX.cs:2817`) защищён флагом `ownsStartupGate`, поэтому повторный вызов безвреден.

```mermaid
sequenceDiagram
  participant OS as Windows
  participant P as Program
  participant G as LaunchGuard
  participant D as DataFolder
  participant F as MainForm
  OS->>P: Main с аргументами
  P->>P: demo или shot - сразу RunPanel
  P->>P: WaitOne мьютекса PanelStartup
  P->>G: Prepare
  G->>G: FindPanels по заголовку окна
  G->>OS: WM_CLOSE через SendMessageTimeout
  G-->>P: true - можно стартовать
  P->>D: CheckAtStartup
  D-->>P: true - каталог данных пишется
  P->>F: new MainForm demo off
  F-->>P: Shown - ReleaseStartupGate
  P->>F: Application.Run
  F->>F: OnFormClosed - FlushSettings, ReleaseShortcuts
  F->>D: RemoveAdminCopy при выходе
```

`LaunchGuard` находит чужую панель не по имени процесса, а по заголовку окна: `IsPanelTitle` принимает и текущий
`UnhobbleX`, и старый `UnhobbleX · CPU PhysX` (`tools/UnhobbleX/LaunchGuard.cs:13-15`), игнорирует собственный
процесс (`tools/UnhobbleX/LaunchGuard.cs:39`) и служебные окна с битом `WS_EX_TOOLWINDOW`
(`tools/UnhobbleX/LaunchGuard.cs:43`). Решение о замене вынесено в чистую функцию `ReplaceExisting`
(`tools/UnhobbleX/LaunchGuard.cs:66`) с пятью внедряемыми зависимостями — специально, чтобы ветку «окно закрылось,
но процесс ещё жив» можно было тестировать, не закрывая настоящие окна. Это единственный место в панели, где
архитектура подчинена тестируемости, и оно же объясняет цикл из 50 попыток по 100 мс.

Важная деталь порядка: если у старой панели открыт диалог или она работает администратором, `WM_CLOSE` её не
убьёт. Тогда панель показывает «The existing panel process has not exited» и выходит с кодом 1
(`tools/UnhobbleX/LaunchGuard.cs:97`) — то есть двойной запуск на стенде выглядит как «панель не открывается», а не
как ошибка.

## 5. Block и Off: окно в общий блок

`Off` — таблица смещений, зашитых в протокол (`tools/UnhobbleX/UnhobbleX.cs:263-288`), `Block` — её типизированная
обёртка (`tools/UnhobbleX/UnhobbleX.cs:290-315`). Всё общение панели с игрой идёт через десять строк кода:

```mermaid
classDiagram
  class Block {
    MemoryMappedFile mmf
    MemoryMappedViewAccessor view
    int pid
    string dir
    int I(offset)
    float F(offset)
    void Set(offset,value)
    byte[] Bytes(offset,len)
    string Dir()
    bool TryOpen(pid,exe)
  }
  class Off {
    int Magic
    int Version
    int Game
    int Enabled
    int Threads
    int MinUs
    int TargetUs
    int SplitMin
    int MaxK
    int OverlayMode
    int OverlayPos
    int HwThreads
  }
  class FrameLog {
    uint[] times
    int head
    void Add(time)
  }
  class FpsStats {
    int N
    double Avg
    double Low
    Compute()
  }
  Block --> Off : смещения
  Block --> FrameLog : кадры
  FrameLog --> FpsStats : окно усреднения
```

`TryOpen` открывает `PhysXParCtl_<pid>` с правами `ReadWrite`, проверяет магию `'PXPC'` и `Version == 4`
(`tools/UnhobbleX/UnhobbleX.cs:296`). Не совпало — блок не берётся вовсе, то есть панель принципиально не работает
со «старой» памятью: совместимость решается версией протокола, а не попыками угадать layout. `Dir()` возвращает
папку модуля процесса — по ней панель потом ищет `physx_par.txt`, `par_overlay.txt` и маркер
`unhobblex_scene_run.txt`.

`Connect` перебирает десять имён процессов (`tools/UnhobbleX/UnhobbleX.cs:2202`): восемь поддерживаемых игр плюс
`minisim` и `fpstest` — тестовые стенды автора. Первый же успешно открытый блок становится текущим, и панель
сразу применяет сохранённые настройки (`ApplyCurrentSetup`), а не читает их из блока. Порядок односторонний:
пользовательские ожидания первичны, блок — исполнитель.

`Disconnect` (`tools/UnhobbleX/UnhobbleX.cs:2220`) сначала делает `FlushSettings()`, потом освобождает отображение.
Это важно: после `Dispose` запись в блок невозможна, а отложенное сохранение профиля обязано уйти в файл.

`Write` (`tools/UnhobbleX/UnhobbleX.cs:2222`) — единственная точка, где изменение поля помечает «надо сохраниться»:
десять смещений (режим, потоки, четыре порога, статистика, три оверлейных, бюджет) включают `RequestSave()`.
Отсюда находка: любое новое поле протокола, которое пользователь может настроить, обязано попасть в этот список,
иначе настройка поля проживёт только до закрытия окна.

`FpsStats.Compute` (`tools/UnhobbleX/UnhobbleX.cs:336-363`) отбрасывает кадры дороже 2000 мс
(`tools/UnhobbleX/UnhobbleX.cs:345`) и считает «одна минута на худших кадрах» через
`worst = Math.Max(1, N/100)` (`tools/UnhobbleX/UnhobbleX.cs:356`). На стенде с 8 потоками окно в 100 кадров —
это примерно секунда, так что «1% low» панели и `fps_low1` оверлея из W7 — разные множества по построению.

## 6. ModeView: что предлагает игра и в каком порядке писать

`Modes.cs` — самый маленький и самый ответственный файл волны. Он решает, какие режимы вообще кликабельны, и в
каком порядке два слова блока должны быть записаны.

```mermaid
classDiagram
  class PhysMode {
    Off
    Exact
    Enhanced
    ProMax
    Gpu
  }
  class ModeView {
    bool Usable
    bool Warn
    bool OnGpu
    PhysMode Selected
    bool Offers(mode)
    Writes(mode,enabled,fx,promax)
    From(game,enabled,fx,promax,processor)
    AdaptiveDefault(game,mode)
  }
  class ModeChoice {
    PhysMode Mode
    string Text
    bool Enabled
    string Note
  }
  class EffectsTelemetry {
    int Status
    int Active
    bool Working
  }
  class Processor {
    OnGpu(value)
    Request(value)
    IsKnown(value)
  }
  class GpuPhysXSupport {
    CanRun(card,game)
    Blackwell(card)
  }
  PhysMode <.. ModeView
  ModeChoice o-- ModeView
  EffectsTelemetry <.. ModeView
  Processor <.. ModeView
  GpuPhysXSupport <.. ModeView
```

Источник истины — четыре поля блока: `enabled`, `effects_mode`, `effects_promax`, `physx_processor`
(`tools/UnhobbleX/Modes.cs:159`). `ModeView.From` собирает из них представление так же, как `par_ctl_mode_level` в
`loader/par_ctl.h:125` — соответствие проверено в W2 и остаётся единственной машинной гарантией того, что панель и
loader не разошлись в понимании режимов.

Порядок записей задан в `ModeView.Writes` (`tools/UnhobbleX/Modes.cs:104-122`):

- `ProMax` → сначала `enabled`, потом `effects_mode`, потом `effects_promax`;
- `Enhanced` → сначала `effects_promax`, потом `enabled`, потом `effects_mode`;
- остальные → сначала `effects_promax`, потом `effects_mode`, потом `enabled`.

Правило одно и оно задокументировано в комментарии `tools/UnhobbleX/UnhobbleX.cs:2253`: связка loader'а реагирует
на пару «enabled и effects_mode равняется 1», поэтому промежуточное состояние не должно читаться как чужой запрос.
Машинная проверка соответствия — `scripts/test_modes.ps1`, если она есть в репозитории, и `scripts/test_shortcuts.ps1`
для клавиш; панель же полагается только на порядок вызовов `Write`.

`Processor` (`tools/UnhobbleX/Modes.cs:26`) трактует бит 8 как «loader сказал уверенно»: без него значение считается
неизвестным, и панель не врёт о процессоре. `GpuPhysXSupport` (`tools/UnhobbleX/Modes.cs:38`) — прямая точка стенда:
для карт Blackwell 32-битного CUDA нет, поэтому часть игр на RTX 50 GPU-PhysX не запускается, и панель обязана
показать «только CPU», а не предлагать мёртвый режим.

`SelectMode` (`tools/UnhobbleX/UnhobbleX.cs:2256`) защищает запись тремя условиями: блок должен жить, бенчмарк не
должен держать блокировку режима (`Off.BenchmarkModeLock`), и режим обязан входить в `modeView.Offers`. После
записи панель обновляет переключатель сразу, не дожидаясь следующего тика, — единственный способ не моргнуть
старым значением на 250 мс.

## 7. Переключатель режима и панель загрузки

`ModeSwitch` (`tools/UnhobbleX/UnhobbleX.cs:379-552`) — сегментный контрол, нарисованный вручную: каждый сегмент
несёт подпись, состояние «можно/нельзя/выбрано» и собственную подсказку. `HobblePanel`
(`tools/UnhobbleX/UnhobbleX.cs:710-1372`, два фрагмента одного класса) — главный визуальный блок монитора: полоса
времени кадра, доля физики, воркеры, скорость. Внутренняя структура `Geom`
(`tools/UnhobbleX/UnhobbleX.cs:787`) хранит геометрию одного кадра и пересчитывается при каждой перерисовке —
отсюда осторожность с размером: панель при ширине меньше порога уходит в `tight` и `tiny`, теряя подписи.

```mermaid
stateDiagram-v2
  [*] --> Idle: блок не открыт
  Idle --> Connected: Connect нашёл процесс
  Connected --> Locked: BenchmarkModeLock не ноль
  Locked --> Connected: бенчмарк отпустил режим
  Connected --> Chosen: клик по сегменту или горячая клавиша
  Chosen --> Connected: Writes применились
  Connected --> GpuOnly: physx_processor равняется GPU
  GpuOnly --> Connected: настройка NVIDIA вернулась на CPU
  Connected --> Idle: игра закрылась
  Idle --> Demo: флаг demo
```

Состояние `GpuOnly` важно для стенда: переключатель в нём предлагает ровно один сегмент, и клики по нему ничего не
пишут (`tools/UnhobbleX/UnhobbleX.cs:2261`) — решение принимает настройка NVIDIA, панель только докладывает.
`RefreshProcessorInfo` (`tools/UnhobbleX/UnhobbleX.cs:2242`) перечитывает её раз в 3 секунды, потому что панель
не владеет этим параметром.

## 8. Графики: кто считает и кто рисует

Четыре контрола и один семплер, все в `UnhobbleX.cs` и `Cores.cs`:

| Тип | Якорь | Считает | Рисует |
| --- | --- | --- | --- |
| `FpsPanel` | `tools/UnhobbleX/UnhobbleX.cs:553-638` | текст сводки | крупные цифры FPS и стоимости |
| `FpsChart` | `tools/UnhobbleX/UnhobbleX.cs:639-709` | окно кадров | линейный график FPS во времени |
| `StepChart` | `tools/UnhobbleX/UnhobbleX.cs:1373-1408` | распределение шагов | столбцы стоимости шага физики |
| `CoresChart` | `tools/UnhobbleX/Cores.cs:99-143` | нет | столбик на каждый логический процессор |
| `CpuSampler` | `tools/UnhobbleX/Cores.cs:58-96` | загрузка ядер | нет |

`CpuSampler` — единственный источник цифр загрузки, и он не пользуется счётчиками производительности: один вызов
`NtQuerySystemInformation` с классом 8 (`SYSTEM_PROCESSOR_PERFORMANCE_INFORMATION`, шаг 48 байт) на всю выборку
(`tools/UnhobbleX/Cores.cs:60-61`). Разница `kernel + user` и `idle` между двумя вызовами даёт загрузку
(`tools/UnhobbleX/Cores.cs:83`), затем лёгкое сглаживание `новое = старое*0.35 + снимок*0.65`
(`tools/UnhobbleX/Cores.cs:86`), чтобы полоски не дрожали. Любая ошибка Win32 выставляет `Ok = false`, и график
честно пишет «CPU cores unavailable» вместо нулей (`tools/UnhobbleX/Cores.cs:118`).

```mermaid
flowchart LR
  A["Timer 250 мс"] --> B["MainForm.Tick"]
  B --> C["FrameLog.Add из Off.Frames"]
  C --> D["FpsStats.Compute"]
  B --> E["CpuSampler.Update"]
  E --> F["Load по каждому ядру"]
  D --> G["FpsPanel и FpsChart"]
  F --> H["CoresChart"]
  C --> I["StepChart"]
  G --> J["Invalidate без новой записи в блок"]
```

Замечание для замеров: `UpdateRefreshRate` (`tools/UnhobbleX/UnhobbleX.cs:2132`) делает интервал 1000 мс, когда окно
свёрнуто или блок не открыт, 500 мс в компактном режиме и 250 мс иначе. Значит «панель ест CPU» на стенде —
это в основном отрисовка; сами чтения блока в среднем составляют 4 вызова в секунду, и узкое место измерения
производительности — не опрос, а отрисовка графиков при перетаскивании окна.

## 9. Вкладки и макет: состояние интерфейса

Пять вкладок создаются в конструкторе (`tools/UnhobbleX/UnhobbleX.cs:1538` задаёт `LX`, `LW`, `RX`), но `Games`,
`Scenes`, `Benchmarks` и `Mini-game` достраиваются лениво — только при первом открытии (`EnsureGames`,
`EnsureScenes`, `EnsureBenchmarks`, `EnsureMiniGame` в `tools/UnhobbleX/MiniGame.cs:280`). Причина в `OnShown`
(`tools/UnhobbleX/UnhobbleX.cs:2188`): хеши файлов, проверка окружения и перечисление процессов не имеют права
задерживать первый кадр, поэтому при старте запускается только фоновое обнаружение.

```mermaid
stateDiagram-v2
  [*] --> Monitor
  Monitor --> Games: ShowGames
  Games --> GamesBuilt: EnsureGames создал вкладку
  GamesBuilt --> Scenes: ShowScenes
  Scenes --> ScenesBuilt: EnsureScenes
  ScenesBuilt --> Bench: ShowBenchmarks
  Bench --> BenchBuilt: EnsureBenchmarks
  BenchBuilt --> MiniGame: ShowMiniGame
  MiniGame --> MiniGameBuilt: EnsureMiniGame встроил окно
  MiniGameBuilt --> Monitor: возврат на монитор
  GamesBuilt --> Monitor: по закрытию
  state busy_guard {
    GamesBusy --> ScenesDisabled: установка игры
    ScenesBusy --> GamesDisabled: идёт сцена
    BenchBusy --> AllDisabled: серия замеров
    MiniGameBusy --> ScenesDisabled2: мини-игра запущена
  }
```

Взаимная блокировка собрана в одном месте — `UpdateLaunchAvailability`
(`tools/UnhobbleX/UnhobbleX.cs:2171`): четыре флага занятости (`gamesView.IsBusy`, `scenesView.IsBusy`,
`benchmarksView.IsBusy`, `miniGameView.IsBusy`) выключают чужие кнопки, а не свои. Для бенчмарков правило
дополнено делегатом `LaunchAllowed` (`tools/UnhobbleX/UnhobbleX.cs:2163`), который опрашивает все три вкладки сразу.
Закрытие окна во время работы отменяется: обработчик `FormClosing` возвращает вкладку-виновника на передний план и
объясняет причину (`tools/UnhobbleX/UnhobbleX.cs:2143`, `tools/UnhobbleX/UnhobbleX.cs:2167`).

Три режима макета — `compact`, `stacked`, `portrait` — пересобирают монитор целиком: `LayoutUi` читает текущие
высоты, делит свободное место долями 18/45/12 между полосой загрузки, историей и ядрами
(`tools/UnhobbleX/UnhobbleX.cs:2101-2105`), а на GPU-виде забирает место у графика шагов
(`tools/UnhobbleX/UnhobbleX.cs:2107`). Перерисовка идёт через `ControlBoundsBatch`
(`tools/UnhobbleX/UnhobbleX.cs:154`): новые границы копятся и применяются одним `SetBounds`-циклом, чтобы окно не
мельтешило. `ResizeLayoutScheduler` (`tools/UnhobbleX/UnhobbleX.cs:51`) гасит серию событий `Resize` одним
отложенным вызовом, `FramePacer` (`tools/UnhobbleX/UnhobbleX.cs:91`) не даёт встраиваемому окну мини-игры
зависнуть в цикле ресайза.

## 10. Installer: модели игры и снимок обнаружения

Модель данных простая: `GameDef` — статическое описание из `Installer.Defs`
(`tools/UnhobbleX/Games.cs:22`, девять игр), `GameInfo` — снимок конкретной папки на диске
(`tools/UnhobbleX/Games.cs:37`), `LoaderState` — четыре состояния установленного loader'а
(`tools/UnhobbleX/Games.cs:35`), `NoBackupException` — «снять нельзя, резервной копии нет»
(`tools/UnhobbleX/Games.cs:51`).

```mermaid
classDiagram
  class GameDef {
    int Id
    string Exe
    string Folder
    int AppId
    string Store
    string Args
    string LoaderHash
    int Size
    uint Crc
  }
  class GameInfo {
    GameDef Def
    string Dir
    bool Steam
    string Store
    LoaderState State
    bool HasBackup
    bool Running
    bool CoreOk
    bool RuntimeMissing
    bool SetupIncomplete
    string CoreText
    bool Partial
    int Effects
    bool Working
    bool LastRunNoWork
  }
  class BundledPhysX {
    long Size
    long MsiAt
    long MsiLen
    string Core
    long CoreSize
    uint CoreCrc
    string Support
  }
  class GameDiscovery {
    Snapshot cached
    int generation
    long stamp
    Start(worker,request)
    Invalidate()
    Read(force)
    Same(a,b)
  }
  class Snapshot {
    List Games
    bool HasNvidia
    Nullable PhysXOnGpu
  }
  GameDef <.. GameInfo
  GameInfo --> BundledPhysX : версия PhysX из MSI
  GameDiscovery --> Snapshot
```

`GameDiscovery` (`tools/UnhobbleX/Games.cs:919-959`) — общий кэш с пятилетней… нет, пятисекундной живостью:
`now-stamp>5*Stopwatch.Frequency` (`tools/UnhobbleX/Games.cs:941`). Инвалидация — `Interlocked.Increment` на
поколение (`tools/UnhobbleX/Games.cs:934`), а `Same`
(`tools/UnhobbleX/Games.cs:950`) сравнивает четырнадцать полей, чтобы не перерисовывать список без изменения.Тот же снимок используют `GamesView`, `ScenesView` и `BenchmarksView` — три `BackgroundWorker` на один кэш, поэтому
блокировка `gate` держится только внутри `Read`, а переключение вкладки её не ждёт: комментарий
`tools/UnhobbleX/Games.cs:917` формулирует правило прямо.

Побочный эффект обнаружения, который легко проглядеть: внутри `Read` вызывается `ShortcutSettings.SyncGames`
(`tools/UnhobbleX/Games.cs:943`), то есть каждое актуальное сканирование распространяет свежие горячие клавиши по
папкам установленных игр. Значит удаление файла `unhobblex_shortcuts.txt` — это не только настройка, а состояние,
за которым следит фоновый поток.

## 11. Дерево «обнаружение → установка → обновление → удаление»

```mermaid
flowchart TD
  START["Нужно найти игры"] --> REG["Реестр: Steam, GOG, Epic"]
  REG --> DISK["Обход дисков по типовым папкам"]
  DISK --> FOLD["folders.txt пользователя"]
  FOLD --> IDENT["Installer.Identify по exe"]
  IDENT --> INSPECT["Installer.Inspect у каждой игры"]
  INSPECT --> CORE["CheckCore: размер и CRC32 PhysXCore.dll"]
  INSPECT --> RUN["ReadWorking: unhobblex_working.txt"]
  CORE --> STATE{"LoaderState"}
  STATE -->|"Missing"| INSTALL["Install: ставим loader и physx_par.txt"]
  STATE -->|"Original"| INSTALL
  STATE -->|"Outdated"| WRITE["WriteLoader: staged и retired"]
  STATE -->|"Current"| DONE["Готово к запуску"]
  INSTALL --> BAK["Резерв PhysXLoader.dll.orig"]
  INSTALL --> PIN["Распаковка родного PhysX из MSI"]
  BAK --> DONE
  PIN --> DONE
  WRITE --> DONE
  DONE --> REMOVE["Remove: снять loader и вернуть резерв"]
  REMOVE --> WITHOUT{"Есть ли оригинал?"}
  WITHOUT -->|"Нет"| THROW["NoBackupException"]
  WITHOUT -->|"Да"| CLEAN["Удалить copies, маркеры, копию шорткатов"]
  CLEAN --> DONE
```

Обнаружение (`tools/UnhobbleX/Games.cs:323-339`) идёт по четырём источникам: `HKCU\Software\Valve\Steam` и его же
из `HKLM\...\WOW6432Node`, библиотеки из `steamapps\libraryfolders.vdf`, записи `HKLM\...\Uninstall\Steam App
<appid>` и список папок на дисках (`tools/UnhobbleX/Games.cs:280-320`). Пользовательские папки читаются из
`%AppData%\UnhobbleX\folders.txt`, и тот же файл читают скрипты — см. раздел 12.

`CheckCore` (`tools/UnhobbleX/Games.cs:663-743`) распознаёт сборку PhysX по паре «размер и CRC32» для известных
вариантов: 2.7.3.28, 2.7.3.50, 2.7.3.57, 2.8.1.33, 2.8.1.51, 2.8.1.58, семейство 2.8.3.x, плюс отдельные сигнатуры
Borderlands 2, Metro: Last Light, Arkham City и Mirror's Edge. Распознавание по контрольной сумме вместо версии —
единственный доступный способ: правки в `PhysXCore.dll` не меняют строку версии. Отсюда следствие для W4: панель
говорит «какая сборка», а loader внутри игры выбирает хуки по RVA той же сборки, и два независимых распознавания
должны совпасть — иначе `CoreOk` врёт.

`RuntimeMissing` и `SetupIncomplete` — два разных дефекта, которые UI сводит в одну строку предупреждения: первый
значит отсутствие установленного системного PhysX (панель предложит ссылку `Installer.PhysXDownload`,
`tools/UnhobbleX/Games.cs:2258`), второй — «loader стоит, но установка не закончена».

`Install` (`tools/UnhobbleX/Games.cs:864-895`) делает шесть вещей и порядок их важен: резервная копия подставляемой
DLL, запись `physx_par.txt` со значением `DefaultThreads(g.Def)` (см. раздел 21), фиксация версии PhysX
(«pin») — `msiexec /a` распаковывает родной архив игры в `UnhobbleX_PhysX\v<version>`, копирование
`unhobblex_shortcuts.txt`, установка маркера `PhysXLoader.dll.fixphysx-added`, и только потом запись самого loader'а.
`WriteLoader` (`tools/UnhobbleX/Games.cs:834-863`) пишет сначала в `*.staged`, потом переименовывает живую DLL в
`*.retired` и поднимает staged на её место: игра, у которой открыт файл, не даёт перезаписать DLL напрямую, и
staged/retired — способ не потерять и старую, и новую копию одновременно. Откат — обратная цепочка в `catch`.

`Remove` (`tools/UnhobbleX/Games.cs:899-914`) снимает loader, возвращает резерв, убирает маркер, `physx_par.txt`,
копию шорткатов и, если версия была зафиксирована, снимает pin. Отсутствие оригинала — исключение, а не тихий выход.

## 12. GamePaths.ps1: второй путь к тем же папкам

`tools/GamePaths.ps1` (59 строк) — библиотека для сценариев, дублирующая логику `Installer` на PowerShell.
Единственная функция `Find-UnhobbleXGameDirectory` знает семь игр (`tools/GamePaths.ps1:8-16`): имя папки в
библиотеке, подпапку с exe, имя exe и Steam AppId. Порядок кандидатов тот же, что в панели, плюс два отличия.

```mermaid
flowchart LR
  A["Вызов с LibraryRoots"] -->|"есть параметр"| T["Только переданные корни - детерминированный тест"]
  A -->|"нет"| B["HKCU и HKLM Valve Steam"]
  B --> C["steamapps libraryfolders.vdf"]
  C --> D["HKLM Uninstall Steam App AppId"]
  D --> E["folders.txt из AppData - UnhobbleX и FixPhysx"]
  E --> F["Program Files x86 Steam"]
  F --> G["Кандидаты steamapps common"]
  T --> G
  G --> H{"exe существует?"}
  H -->|"нет"| I["Следующий кандидат"]
  H -->|"да"| J{"Mafia2 или Mafia2Demo?"}
  J -->|"да"| K["Размер 24942232 и SHA256 exe"]
  J -->|"нет"| L["Ответ - полный путь"]
  K -->|"совпало"| L
  K -->|"нет"| I
  I --> G
  L --> M["Ничего не найдено: бросаем ошибку с подсказкой"]
```

Отличия, которые стоит помнить при правках:

- скрипт знает семь игр, панель — девять: `Arkham City` и `Cryostasis` в `tools/GamePaths.ps1:8-16` отсутствуют,
  потому что у первой сцена находит папку иначе, а второй не продаётся в Steam;
- различие Mafia II Classic и Public Demo решается не AppId, а размером exe `24942232` и SHA256
  (`tools/GamePaths.ps1:52`) — единственный надёжный способ, демо ставится в ту же библиотеку;
- параметр `LibraryRoots` (`tools/GamePaths.ps1:6`) существует ради тестов: он позволяет проверить поиск, не читая
  реестр машины, и именно через него сценарии запускаются в чужом окружении.

Общая ошибка — «Game not found. Supply -GameDirectory, or add its folder in the control panel.»
(`tools/GamePaths.ps1:58`). Для стенда без Steam это штатный ответ: панель на вкладке «Games» в том же случае
показывает `Installer.Identify` по вручную выбранной папке (`tools/UnhobbleX/Games.cs:2265`).

## 13. GamesView: карточка прогресса и права администратора

`GamesView` (`tools/UnhobbleX/Games.cs:1168-2298`) — самая большая вкладка, и почти вся её сложность — в фоновых
операциях. Внутри пять вспомогательных типов: `BufferedPanel`, `IconRequest`, `StepReport`, `OperationRequest`,
`ScanRequest` (`tools/UnhobbleX/Games.cs:1170-1209`), плюс строки-состояния `Kind`
(`tools/UnhobbleX/Games.cs:1325`: `Ready`, `Working`, `Update`, `Attention`, `NoSpeedUp`, `Running`) и
`RowInfo` (`tools/UnhobbleX/Games.cs:1326`).

`ProgressCard` (`tools/UnhobbleX/Games.cs:965-1126`) нарисован вручную и рисуется сам, поэтому остаётся читаемым,
пока остальная вкладка выключена. Состояния шага — `Waiting`, `Working`, `Done`, `Failed`
(`tools/UnhobbleX/Games.cs:967`), а таймер крутит спиннер и полосу, чтобы шаг в несколько секунд выглядел живым.

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Queued: операция принята, operationBusy
  Queued --> Working: фоновый worker начал
  Working --> Step: ProgressCard.StepState Done
  Step --> Working: следующий шаг
  Working --> Failed: UnauthorizedAccessException
  Failed --> Elevated: пользователь согласился на рестарт
  Elevated --> [*]: новый процесс с runas
  Working --> Idle: отчёт в UI, RefreshGames
  Idle --> [*]: закрытие вкладки при занятости отменено
```

Права — единственная точка, где панель просит повышение у Windows: `OfferElevation`
(`tools/UnhobbleX/Games.cs:2235`) показывает диалог, запускает себя же с аргументом `--games` и `Verb = "runas"`,
затем `Application.Exit()`. Отсюда два следствия:

- повышенная панель открывается сразу на вкладке игр, иначе пользователь потерял бы контекст операции;
- повышенный процесс не наследует незавершённую операцию: резервные копии уже на диске, поэтому повтор `Install`
  безопасен, но «доделать нельзя — только заново».

`VerifyWithSteam` и `Installer.HasNvidiaGpu`, `Installer.PhysXOnGpu` (`tools/UnhobbleX/Games.cs:434-452`) — два
чтения реестра, влияющих на UI: `HKLM\SYSTEM\CurrentControlSet\Services\nvlddmkm` с параметром `NVAPI`-physxGpuId и
`NvCplPhysxAuto`. На стенде с RTX 3060 Ti первая ветка даёт карту, вторая — настройку «авто», поэтому панель
показывает `PhysMode.Gpu` как возможный режим, даже когда физика считается на CPU.

`FolderPicker` (`tools/UnhobbleX/Games.cs:2299-2363`) и `ChoiceDialog` (`tools/UnhobbleX/Games.cs:2364-2395`) —
обёртки над стандартными диалогами; последний нужен, чтобы задать вопрос без нового класса окна, и используется
ветками, где ответ меняет запись в файлы игр.

## 14. SceneLauncher: каталог сцен и запуск

`TestScene` (`tools/UnhobbleX/Scenes.cs:18-26`) — описание сцены: игра, идентификатор, название, вид (`Kind`),
маршрут, описание, проверенность, минимальная длительность, длительность сегмента. `SceneTake`
(`tools/UnhobbleX/Scenes.cs:27-34`) — записанный проход: ресурс `Take.*.json`, вид (`bl2-demo-take`,
`mafia-street-take`, `metro-fire-take`), карта, длительность, режим.

`SceneLauncher.Catalog()` (`tools/UnhobbleX/Scenes.cs:35-97`) читает `SceneCatalog.json` из ресурсов репозитория
через `AppFiles.Need`, а `Takes()` перечисляет `Take.*.json`. Сцены и прогоны — один источник, поэтому вкладка
«Scenes» и «Benchmarks» физически не могут разойтись в том, что существует.

```mermaid
classDiagram
  class TestScene {
    string Game
    string Id
    string Name
    string Kind
    string Route
    string Description
    bool Verified
    int MinimumSeconds
    int SegmentDurationSeconds
  }
  class SceneTake {
    string Resource
    string Kind
    string Map
    double Duration
    string Title
    string ModeSchedule
    int Measured
  }
  class SceneLauncher {
    TestScene[] Catalog()
    SceneTake[] Takes()
    string[] SceneFiles
    Process Start(scene,game,seconds,output,hookMode,previousLauncherPid,previousCleanupReceipt,cleanupReceipt,displayMode,backgroundLaunch,take,segmentStopFile,metroSsaa)
    string LauncherScript()
    bool IsElevated()
    void RemoveAdminCopy()
    string[] DisplayModes
    string PowerShellPath
  }
  class ScenesView {
    Process runner
    string cleanupReceipt
    bool launchPending
    bool IsBusy
    void Launch()
    void PollRun()
    void SelectScene(game,id,start)
  }
  TestScene <.. SceneLauncher
  SceneTake <.. SceneLauncher
  SceneLauncher <.. ScenesView
  TestScene o-- ScenesView
```

Аргументы запуска (`tools/UnhobbleX/Scenes.cs:215-241`) — это и есть контракт панель ↔ скрипт: `-Game`,
`-SceneId`, `-GameDirectory`, `-ControlPanelPid`, `-CloseAfterSeconds`, `-HookMode`, `-RestartRunning`,
`-DisplayMode`, плюс опциональные `-BackgroundLaunch`, `-MetroSsaa`, `-PreviousLauncherPid`,
`-PreviousCleanupReceipt`, `-CleanupReceipt`, `-SegmentStopFile`, `-ReplayTrack`, `-ReplayModes`.
`-ControlPanelPid` даёт скрипту возможность писать в блок панели и понять, что панель жива;
`-CleanupReceipt` — цепочка «кто восстановил чужие правки», и `nextReceipt` в
`tools/UnhobbleX/Scenes.cs:777` делает её проверяемой.

Журнал запускается асинхронно: обработчик `DataReceivedEventArgs` накапливает 24 000 символов, обрезая старые
12 000 (`tools/UnhobbleX/Scenes.cs:786`), и по строке `[scene-launch-ready]` снимает `launchPending`
(`tools/UnhobbleX/Scenes.cs:785`). `PollRun` (`tools/UnhobbleX/Scenes.cs:799`) принципиально не вызывает
`WaitForExit` в UI-потоке: унаследованные ручки stdout живут дольше процесса, поэтому даётся ровно одна секунда на
«дренаж» вывода и только потом фиксируется код выхода (`tools/UnhobbleX/Scenes.cs:811-815`).

`SelectScene` (`tools/UnhobbleX/Scenes.cs:584`) — точка входа для аргументов `--scene` и `--launch-scene`
(раздел 4). Если обнаружение ещё идёт, сцена запоминается в `pendingScene` и запускается по завершении сканирования
(`tools/UnhobbleX/Scenes.cs:537`), иначе бросается `ArgumentException` на неизвестную игру или сцену — опечатка в
аргументах не должна молча запускать «что-нибудь».

## 15. Путь привилегий: копия скриптов и верификация

Панель может работать с правами администратора. Тогда PowerShell, запущенный из повышенного процесса, наследует
повышение, и скрипт получает возможность править файлы в чужих папках. Чтобы повышенный процесс не выполнял код,
который позже сможет перезаписать обычный пользователь, действует правило: **администратор исполняет только копию
скриптов в каталоге, доступном на запись лишь SYSTEM и администраторам**.

```mermaid
flowchart TD
  A["Нужен запуск сцены"] --> B{"Панель повышена?"}
  B -->|"нет"| C["Берём скрипты из репозитория или из ресурсов"]
  C --> D["powershell полным путём из System32"]
  B -->|"да"| E["LauncherScript: каталог ProgramData UnhobbleX scenes по ModuleVersionId"]
  E --> F["EnsureAdministratorsOnlyDirectory - ACL только SYSTEM и Administrators"]
  F --> G["WriteVerified: записали и сверили SHA256"]
  G --> D
  D --> H["Игра и сценарий работают"]
  H --> I["При выходе RemoveAdminCopy"]
  G -->|"хеш не совпал"| J["Исключение, запуск отменён"]
  J --> K["UI показывает причину, elevated-код не исполняется"]
```

Якоря: проверка повышения и построение пути — `tools/UnhobbleX/Scenes.cs:120-160`, каталог
`%CommonApplicationData%\UnhobbleX\scenes\<ModuleVersionId>` — `tools/UnhobbleX/Scenes.cs:132`, верификация хешем —
`tools/UnhobbleX/Scenes.cs:161-176`, удаление при выходе — `tools/UnhobbleX/Scenes.cs:98-110` и вызов из
`tools/UnhobbleX/UnhobbleX.cs:2891`. Каталог выбирается по `ModuleVersionId` сборки, а не по версии продукта:
собранный из исходников exe всегда даёт новое имя папки, поэтому две сборки из одной рабочей копии не исполняют
чужие скрипты.

Полный путь к PowerShell берётся из `Environment.SpecialFolder.System`
(`tools/UnhobbleX/Scenes.cs:181`): `WindowsPowerShell\v1.0\powershell.exe`, а не голое `powershell`. Это прямая
находка для пункта D2: в PATH Git Bash исполнителя `powershell` нет, и если когда-нибудь панель начнёт звать его по
имени — на стенде она упадёт. Сейчас панель так не делает; падает только вызов из командной строки.

Список `SceneFiles` (`tools/UnhobbleX/Scenes.cs:66-90`) перечисляет обязательные скрипты, среди которых
`tools\GamePaths.ps1`, `tools\SceneDisplay.ps1`, `scripts\FixPhysx_SceneLauncher.ps1`. Флаг `REPOSITORY_ONLY` у
`tools\me_quick_launch.ps1` (`tools/UnhobbleX/Scenes.cs:90`) означает: файл нужен только при работе из клона, в
релизе его нет, и его отсутствие не блокирует запуск, а лишь убирает ветку `MEFlyby`
(`tools/UnhobbleX/Scenes.cs:616`, `tools/UnhobbleX/Scenes.cs:640`).

## 16. Benchmarks: выбор, прогон, серия

```mermaid
classDiagram
  class BenchmarkChoice {
    TestScene Scene
    string GameName
    int AppId
    SceneTake Take
    int StandardWarmup
    int StandardWindow
    int MinimumWindow
    int LoadAllowance
    double TakeLeadInSeconds
    int LimitFor(warmup,window)
    int AutoLimitFor(warmup,longest)
    BenchmarkChoice[] Catalog()
  }
  class BenchmarkRun {
    int Schema
    string Id
    string Game
    string SceneId
    string SeriesId
    string RequestedMode
    string Budget
    string GameScore
    string PhysXProcessor
    string GpuName
    int Frames
    double AverageFps
    bool AutoDetect
    bool Detected
    long BenchStartUnixMs
    long BenchEndUnixMs
    string Status
    string Note
    Summarize(frames)
  }
  class BenchmarkFrame {
    uint Time
    float Ms
    int Mode
    int Threads
    int Attach
    Nullable EffectsStatus
  }
  class BenchmarkCapture {
    BenchmarkRun run
    bool Auto
    bool KeepTimeline
    void ClockSample(gameMs)
    void ReadSteps()
  }
  class ModePlan {
    string Text
    string[] Modes
    string[] For(scene,gpu,heavySegment)
    string HookMode(mode)
    bool GpuAvailable(game)
  }
  class BenchmarksView {
    string ResultsRoot
    Func LaunchAllowed
    bool IsBusy
    void StartRun()
    void RecordRun(sender,e)
    BenchmarkRun RecordOne(request,mode,series,index)
    void DeleteRuns(all)
  }
  BenchmarkChoice o-- BenchmarksView
  ModePlan <.. BenchmarksView
  BenchmarkRun --> BenchmarkFrame
  BenchmarkCapture --> BenchmarkRun
```

`BenchmarksView.ResultsRoot` (`tools/UnhobbleX/Benchmarks.cs:731`) — `UnhobbleX-data\benchmarks\panel-runs`, с
возможностью подмены для тестов (`tools/UnhobbleX/Benchmarks.cs:726`). Каждый прогон живёт в папке `<yyyyMMdd-HHmmss>-<8 hex>`
(`tools/UnhobbleX/Benchmarks.cs:973`) и содержит `run.json`, `frames.csv`, `capture.json`, `launcher.log`, при
записи видео — сегменты и `cleanup.txt`.

Серия — это несколько прогонов подряд, по одному на режим. `RecordRun`
(`tools/UnhobbleX/Benchmarks.cs:955-968`) заводит `series` из времени и восьми hex-символов, зацикливает
`q.Modes` и после каждого прогона вызывает `MatchSeriesLength`. Логика уравнивания
(`tools/UnhobbleX/Benchmarks.cs:915-954`) решает тонкую проблему авто-детекции: «медленный» режим (Original PhysX)
начинает считать окно раньше, потому что физика шагает во время загрузки. Поэтому берётся медиана длительности
серии, у выбивающихся прогонов сдвигается начало на избыток (`tools/UnhobbleX/Benchmarks.cs:935-938`), а затем все
обрезаются до коротнейшего измеренного отрезка (`tools/UnhobbleX/Benchmarks.cs:940-945`). В `Note` каждого прогона
остаётся строчка о том, что именно сдвинули — иначе сравнение выглядело бы честнее, чем оно есть.

```mermaid
sequenceDiagram
  participant U as Пользователь
  participant V as BenchmarksView
  participant W as BackgroundWorker
  participant S as SceneLauncher
  participant B as Block
  participant C as BenchmarkCapture
  participant D as Папка замера
  U->>V: StartRun
  V->>V: Installer.Inspect и подтверждение рестарта
  V->>W: Request с режимами, окном и видео
  W->>S: Start с hook из ModePlan.HookMode
  S->>S: запуск PowerShell от имени сцены
  S->>B: игра открыла PhysXParCtl
  W->>C: new BenchmarkCapture
  C->>B: Off.Frames и Off.Steps каждый опрос
  B-->>C: кадры, режим, потоки, effects_status
  C->>D: frames.csv и capture.json
  W->>D: run.json через tmp и замену
  W-->>V: итог по прогонам серии
  V->>V: MatchSeriesLength и Summarize
  V->>U: строка результата с FPS и числом кадров
```

`BenchmarkCapture` (`tools/UnhobbleX/Benchmarks.cs:184-429`) читает кольцевые буферы блока: `ReadSteps`
(`tools/UnhobbleX/Benchmarks.cs:368`) выбирает шаги физики, `ClockSample`
(`tools/UnhobbleX/Benchmarks.cs:282`) связывает игровые миллисекунды с часами панели. Авторежим (`Auto`) стартует
окно измерения, когда начинаются устойчивые шаги, и заканчивает, когда они прекращаются, — то есть зависит от loader'а
новее того, что умел отдавать только фиксированное окно; об этом прямо говорит подсказка
(`tools/UnhobbleX/Benchmarks.cs:783`).

`FindBlock` (`tools/UnhobbleX/Benchmarks.cs:893-905`) решает задачу, которой нет у монитора: нужно найти **именно
тот** процесс, который подняла сцена. Сначала отбрасываются pid'ы, жившие до запуска, затем сравнивается путь
модуля, а если процесс не даёт открыть `MainModule` (Metro 2033 через Steam), блок принимается только когда папка
loader'а совпадает с папкой игры. Без этого прогон мог бы писать настройки в чужую копию той же игры.

## 17. BenchmarkVideo: кадр, звук и поиск ffmpeg

`BenchmarkVideo` (`tools/UnhobbleX/BenchmarkVideo.cs:113-283`) пишет видео через Desktop Duplication (`ddagrab`) и
собирает сегменты с тегом `WALLCLOCK_START` (`tools/UnhobbleX/BenchmarkVideo.cs:13`), чтобы кадр можно было
привязать к тому же моменту, что и `frames.csv`. Звук идёт отдельным процессом WASAPI-loopback
(`tools/UnhobbleX/BenchmarkVideo.cs:24-112`), потому что дублирование экрана звука не даёт.

Кодировщик выбирается из наличия (`tools/UnhobbleX/BenchmarkVideo.cs:127-146`): `hevc_nvenc` или `h264_nvenc` для
NVIDIA, `amf` для AMD, иначе `libx264`. Путь к `ffmpeg` ищется в три ступени: переменная окружения `FFMPEG`
(`tools/UnhobbleX/BenchmarkVideo.cs:134`), перебор каталогов из `PATH` (`tools/UnhobbleX/BenchmarkVideo.cs:135`) и
фиксированный путь `C:\ffmpeg\bin\ffmpeg.exe` (`tools/UnhobbleX/BenchmarkVideo.cs:136`). Если не найдено ничего,
панель не падает: кнопка записи остаётся неактивной
(`tools/UnhobbleX/Benchmarks.cs:856` проверяет `BenchmarkVideo.Ffmpeg != null`), а в качестве причины показывается
строка `Note` (`tools/UnhobbleX/BenchmarkVideo.cs:146`).

На этом стенде первая ступень пуста, вторая не даёт результата — `ffmpeg` не в PATH, — а третья находит файл:
`C:\ffmpeg\bin\ffmpeg.exe`, сборка N-126242-geb0bfa852e от 22.08.2026, с `h264_nvenc`, `h264_amf` и `libx264`.
Значит видеоряд к замеру получить можно, и пункт D5 для панели сводится не к «добавить ffmpeg», а к «показать, какая
ступень поиска сработала»: в успешном случае панель об этом молчит. Ранняя версия этого аудита утверждала обратное —
она проверяла только доступность команды в PATH и не знала про фиксированный путь; ошибка исправлена.

## 18. Оверлей со стороны панели

Логика позиции вынесена в `Overlay.cs`, контрол — в `OverlayPicker.cs`. Так сделано сознательно: комментарий
`tools/UnhobbleX/OverlayPicker.cs:1-3` говорит, что числами ведает `Overlay.cs`, и в нём нет контролов вовсе.

```mermaid
classDiagram
  class OvlStatus {
    int Supported
    string Text(code)
    bool IsSupported(value)
  }
  class OvlPos {
    int Max
    int Set
    int Snap
    int Slack
    int Pack(x,y)
    bool TryUnpack(word,x,y)
    int[] Anchor(name)
    bool Match(x,y,anchor)
    string Name(x,y)
    string FileWords(x,y)
    bool TryParse(text,x,y)
    int Clamp(v)
    Next(x,y,out nx,ny)
  }
  class OvlPosView {
    bool Usable
    int X
    int Y
  }
  class OverlayView {
    bool Usable
    int Mode
    bool Full
    From(status,mode)
  }
  class OverlayConfig {
    string File
    bool Rewrite(lines)
    bool TooLong(text)
    string Save(dir,lines,where)
  }
  class OverlayPicker {
    int px
    int py
    bool usable
    bool full
    bool dragging
    int hotDot
    void SetState(x,y,isUsable,isFull)
    RectangleF Screen()
    SizeF CardSize(s)
    PointF CardOrigin(s,x,y)
    event PositionChosen
  }
  OvlPos <.. OverlayPicker
  OvlPosView <.. OverlayPicker
  OverlayView <.. MainForm
  OvlStatus <.. OverlayView
  OverlayConfig <.. MainForm
```

Позиция оверлея передаётся в блок одним словом: два числа в промилле упакованы с битом `Set = 0x80000000`
(`tools/UnhobbleX/Overlay.cs:19-60`). Восемь якорей (углы и середины сторон) плюс «свободная позиция», прилипание
в 25 промилле к якорю и 40 промилле «слабины» (`tools/UnhobbleX/Overlay.cs:60-115`) дают клавише сдвига путь по
часовой без точного мышления. `OverlayPicker` рисует карточку в настоящих пропорциях loader'а: 272 на 108 для
простой карточки и примерно 272 на 430 для полной (`tools/UnhobbleX/OverlayPicker.cs:23`), а шаг клавиш — 50
промилле (`tools/UnhobbleX/OverlayPicker.cs:24`).

`OverlayConfig.Save` (`tools/UnhobbleX/Overlay.cs:200-334`) пишет `par_overlay.txt` с учётом лимитов loader'а — 2000
символов всего и 500 на строку (`tools/UnhobbleX/Overlay.cs:TooLong` см. `tools/UnhobbleX/Overlay.cs:240`),
терпит UTF-16, BOM и Ctrl+Z и делает атомарную замену через `File.Replace`. Превышение лимита панель показывает
до attempts записи, а не после: loader бы файл прочитал, но обрезал, и пользователь получил бы «тихую» потерю
строк.

`SaveGameDefaults` (`tools/UnhobbleX/UnhobbleX.cs:2551`) — место, где оверлей и потоки уходят в папку игры, причём
для игровой сессии (`sceneSession`) запись запрещена вовсе (`tools/UnhobbleX/UnhobbleX.cs:2553`): сцена сама
возвращает файлы игры, и сохранение после возврата перезаписало бы восстановленные настройки.

## 19. Горячие клавиши

`ShortcutSettings` (`tools/UnhobbleX/Shortcuts.cs:10-90`) хранит пятнадцать записей, где младший байт — виртуальный
код клавиши, а биты 8..10 — Ctrl, Alt, Shift, бит 16 — включено (`tools/UnhobbleX/Shortcuts.cs:12`). Идентификаторы,
модификаторы и значения по умолчанию совпадают с `loader/par_shortcuts.h` — это вторая копия таблицы, живущая в C#.

```mermaid
flowchart TD
  A["Клик по кнопке клавиши"] --> B["Режим захвата, кнопка пишет Press a key"]
  B --> C{"Клавиша нажата"}
  C -->|"Esc"| D["EndCapture, ничего не меняем"]
  C -->|"Mod alone и слот меньше 7"| B
  C -->|"иначе"| E["value = код плюс модификаторы"]
  E --> F{"ShortcutSettings.Valid"}
  F -->|"нет"| G["Заметка Choose a keyboard key"]
  F -->|"да"| H["Копия настроек и Commit"]
  H --> I{"Conflict на паре слотов"}
  I -->|"да"| J["Откат, красная строка и подсказка"]
  I -->|"нет"| K["Save в shortcuts.txt"]
  K --> L["SyncGames: копия unhobblex_shortcuts.txt в папки игр"]
  K --> M["RegisterFKeys и RegisterShortcuts"]
  M --> N{"RegisterHotKey ответил false"}
  N -->|"да"| O["RegistrationWarning и строка о другом приложении"]
  N -->|"нет"| P["WndProc ловит WM_HOTKEY"]
  P --> Q["PerformShortcut по индексу слота"]
```

Правила валидности (`tools/UnhobbleX/Shortcuts.cs:43-48`): для слотов 0..6 модификаторы разрешены, но нельзя
назначить одиночные Ctrl, Alt или Shift; для слотов 7..14 (полёт) модификаторы запрещены вовсе, потому что их
держит игра. `Conflict` (`tools/UnhobbleX/Shortcuts.cs:49-54`) сравнивает пары с разной маской: для игровых слотов —
по 11 битам, для полёта — только по коду клавиши. `Save` бросает исключение при конфликте
(`tools/UnhobbleX/Shortcuts.cs:74`), и `Commit` откатывает настройки, показывая причину
(`tools/UnhobbleX/Shortcuts.cs:156-162`).

Формат файла: `UnhobbleX shortcuts 1`, строка `flight 0` или `flight 1`, затем 15 строк `индекс значение`. Проверка
длины, заголовка и порядка индексов устроена как молчаливый сброс: при любом расхождении возвращаются значения по
умолчанию, а повреждённый файл не мешает запуску панели
(`tools/UnhobbleX/Shortcuts.cs:61-66`). Слот 6 — зарезервированный «recorder»: при загрузке его принудительно
выключают (`tools/UnhobbleX/Shortcuts.cs:68`), а в UI он не создаётся вовсе
(`tools/UnhobbleX/Shortcuts.cs:113`), чтобы сериализация осталась совместимой.

Регистрация — `RegisterHotKey` с модификатором `MOD_NOREPEAT` (`0x4000`) и идентификаторами
`shortcutIds` (`tools/UnhobbleX/Shortcuts.cs:193`): пять служебных (`HOTKEY_F5`…`HOTKEY_ID`) плюс `0x505d`.
Если Windows отказал — в `note` попадает строка «could not be registered; another app or Windows may reserve it»
(`tools/UnhobbleX/Shortcuts.cs:219`). Второй путь — локальные клавиши: `OnKeyDown`
(`tools/UnhobbleX/UnhobbleX.cs:2579`) обрабатывает ту же комбинацию, когда она не зарегистрирована глобально, а
`GameHandlesHotkeys` не даёт панели перехватить то, что игра уже читает сама
(`tools/UnhobbleX/UnhobbleX.cs:2601-2604`).

## 20. UnhobbleX-data: схема папки

`DataFolder` (`tools/UnhobbleX/DataFolder.cs:13-66`) даёт панели пишемое место рядом с exe, с явным обходным
путём в temp, если рядом с exe писать нельзя.

```mermaid
flowchart TD
  ROOT["Каталог панели - рядом с UnhobbleX.exe"] --> DATA["UnhobbleX-data"]
  DATA --> SC["shortcuts.txt"]
  DATA --> PR["profiles - сохранённые настройки"]
  DATA --> BR["benchmarks"]
  BR --> PRS["panel-runs"]
  PRS --> RUN["идентификатор прогона"]
  RUN --> F1["run.json"]
  RUN --> F2["frames.csv"]
  RUN --> F3["capture.json"]
  RUN --> F4["launcher.log"]
  RUN --> F5["cleanup.txt и сегменты видео"]
  DATA --> SR["scene-receipts"]
  SR --> RC["scene-cleanup-guid.txt"]
  ROOT --> FILES["UnhobbleX-files - ресурсы репозитория"]
  FILES --> CAT["SceneCatalog.json и Take файлы"]
  FILES --> SCR["scripts и tools для запуска сцен"]
  ENV["Переменная UNHOBBLEX_DATA"] -->|переопределяет| DATA
```

Правила выбора места (`tools/UnhobbleX/DataFolder.cs:20-30`): переменная окружения `UNHOBBLEX_DATA` перекрывает
всё, иначе — `<каталог exe>\UnhobbleX-data`, а при отказе записи — тот же `UnhobbleX-data` в `%TEMP%`
(`tools/UnhobbleX/DataFolder.cs:60`). `CheckAtStartup` различает три причины отказа и формулирует каждую отдельно:
нет прав, нет места, путь недоступен (`tools/UnhobbleX/DataFolder.cs:31-58`). Для стенда с E:, где свободно 14 ГиБ,
важна вторая причина: папки прогонов с видео растут быстро, а `DeleteRuns(all)`
(`tools/UnhobbleX/Benchmarks.cs:1130-1145`) удаляет только то, что проходит проверку `InResults`
(`tools/UnhobbleX/Benchmarks.cs:1129`) — защита от выхода за пределы корня результатов.

`AppFiles` (`tools/UnhobbleX/DataFolder.cs:73-106`) ищет ресурсы репозитория: сначала `<каталог exe>\UnhobbleX-files`,
затем две папки вверх по признаку `tools\UnhobbleX\build.bat` (`tools/UnhobbleX/DataFolder.cs:85`) — так панель,
запущенная из дерева исходников, видит сценарии без установки. `Holds` и `Need` различают «могут быть» и «обязаны
быть»: отсутствие обязательного файла — исключение, а не тихий пропуск сцены.

## 21. Cores.cs как точка правки D1

Эвристика числа потоков живёт в одном месте панели и в трёх других — и именно поэтому пункт D1 обязан пройтись по
всем точкам синхронно.

```mermaid
flowchart LR
  TOPO["CpuTopology.DetectPhysicalCores"] --> DEF["CpuTopology.DefaultThreads"]
  DEF --> TRK["MainForm.waitingThreads"]
  GAME["Installer.DefaultThreads по GameDef"] --> PAR["physx_par.txt в папке игры"]
  DEF --> SCR["Дефолты PowerShell-сценариев"]
  TRK --> BLK["Off.Threads в блоке"]
  BLK --> LOAD["Loader: пул рабочих потоков"]
  PAR --> LOAD
  DEF --> OC["OvlPopup.threads в оверлее"]
  BLK --> OV["loader/par_overlay_gfx.c читает threads"]
```

Точки, найденные в коде:

| Точка | Якорь | Что делает сегодня | Что даст правка D1 |
| --- | --- | --- | --- |
| Эвристика ядра | `tools/UnhobbleX/Cores.cs:15-18` | 12 потоков только при 16 логических и 8 физических, иначе 8 | расчёт от топологии, SMT и класса памяти |
| Исключение игр | `tools/UnhobbleX/Cores.cs:21-25` | Metro и Cryostasis форсят `min(12, logical)` | пресет «stock» остаётся, но становится выбором |
| Определение физических ядер | `tools/UnhobbleX/Cores.cs:26-54` | `GetLogicalProcessorInformationEx`, при несовпадении — 0 | тот же источник, но используется в формуле, а не только как признак 8 ядер |
| Дефолт при установке | `tools/UnhobbleX/Games.cs:167-174` | `twelve` по трём именам exe | должна совпасть с эвристикой ядра, иначе игра получит другое число |
| Живое значение | `tools/UnhobbleX/UnhobbleX.cs:1446-1447` | `waitingThreads` и `ThreadsForGame` | общий источник для ползунка и для блока |
| Предел ползунка | `tools/UnhobbleX/UnhobbleX.cs:2530` | `max(2, min(32, logical))` | верхняя граница обязана учитывать `max_threads` loader'а |
| Запись в блок | `tools/UnhobbleX/UnhobbleX.cs:1499-1508` | `ApplyCurrentSetup` пишет `Off.Threads` | поле «threads reason» не должно попасть в блок без версии схемы |
| Утилита оверлея | `loader/par_overlay.c:519`, `loader/par_overlay_gfx.c:349`, `loader/par_overlay_gfx.c:357` | показывает число потоков и воркеров | правка D1 обязана синхронно пройтись по этим местам, иначе оверлей продолжит показывать старое число |

На стенде i7-4790K (4 ядра, 8 логических) сегодняшняя формула даёт 8 потоков на 4 физических ядра. Узкое место —
не ядра, а память: DDR3-1600 в двух каналах даёт около 25,6 ГБ/с, а восемь потоков физики конкурируют с игрой за
пропускную способность. Правка обязана остаться обратной совместимой: значения апстрима (12 и 8) остаются пресетом
«stock», чтобы старые замеры (W7, разделы про `budget_bench`) не потеряли сопоставимость.

Отдельная ловушка: `DefaultThreadsFor` (`tools/UnhobbleX/Cores.cs:21`) смотрит на `GameId.Metro`, а
`Installer.DefaultThreads(GameDef)` (`tools/UnhobbleX/Games.cs:167`) — на имена exe `cryostasis.exe`,
`MetroLL.exe`, `metro2033.exe`. Два независимых описания одного и того же правила уже разошлись по механике
(идентификатор против строки), поэтому правка D1 в одном из них оставит другое в силе: игра получит одно число при
установке и другое при запуске панели.

## 22. Риски и находки волны

Присвоена серьёзность: «высокая» — возможно неверный результат или потеря данных; «средняя» — заметное поведение не
как заявлено; «низкая» — шероховатость.

| Номер | Серьёзность | Находка | Якорь |
| --- | --- | --- | --- |
| W8-01 | высокая | Три независимых описания эвристики потоков: идентификаторы игр против имён exe против формулы ядра | `tools/UnhobbleX/Cores.cs:15-25`, `tools/UnhobbleX/Games.cs:167-174` |
| W8-02 | средняя | `Write` помечает сохранение только для десяти смещений; новое настраиваемое поле без правки списка молча теряется при закрытии | `tools/UnhobbleX/UnhobbleX.cs:2222-2224` |
| W8-03 | средняя | «1% low» панели считает по окну в 100 кадров с отсечкой 2000 мс, а оверлей — по своему множеству; сравнение двух чисел методически неверно | `tools/UnhobbleX/UnhobbleX.cs:345-356` |
| W8-04 | высокая | `LaunchGuard` ищет панель по заголовку окна; если пользователь переименовал окно или панель открыта администратором, старт даёт код 1 без объяснения в логе | `tools/UnhobbleX/LaunchGuard.cs:34-47`, `tools/UnhobbleX/LaunchGuard.cs:97` |
| W8-05 | средняя | Повышенная панель не продолжает прерванную операцию, а требует её заново: `OfferElevation` выходит из текущего процесса | `tools/UnhobbleX/Games.cs:2235-2241` |
| W8-06 | низкая | Слот 6 шорткатов выключается при загрузке, но сохраняется в файле; ручной импорт с включённым слотом даёт «фантомную» запись | `tools/UnhobbleX/Shortcuts.cs:68` |
| W8-07 | средняя | `SyncGames` вызывается из фонового сканирования, поэтому правка файла шорткатов в папке игры возможна вне действия пользователя | `tools/UnhobbleX/Games.cs:943`, `tools/UnhobbleX/Shortcuts.cs:32-38` |
| W8-08 | высокая | Распознавание сборки PhysX по CRC32 в панели и по RVA в loader'ах — два независимых механизма, расхождение даёт `CoreOk` при неработающих хуках | `tools/UnhobbleX/Games.cs:663-743` |
| W8-09 | средняя | `FindBlock` принимает процесс по совпадению папки loader'а, когда `MainModule` недоступен; игра, перезапущенная Steam из другой папки, может быть принята неверно | `tools/UnhobbleX/Benchmarks.cs:893-905` |
| W8-10 | средняя | `MatchSeriesLength` молча возвращается при отсутствии `frames.csv`, и серия остаётся несоизмеримой без пометки | `tools/UnhobbleX/Benchmarks.cs:921` |
| W8-11 | высокая | Авто-детекция сдвигает начало прогона на избыток больше секунды и дописывает это в `Note`; число в отчёте меняется без явного следов в `run.json` | `tools/UnhobbleX/Benchmarks.cs:933-938` |
| W8-12 | низкая | Найденный путь к `ffmpeg` нигде не показывается: панель глушит кнопку без объяснения причины. На стенде `ffmpeg` есть в `C:\ffmpeg\bin` и находится запасным путём | `tools/UnhobbleX/BenchmarkVideo.cs:134-146`, `tools/UnhobbleX/Benchmarks.cs:856` |
| W8-13 | низкая | `GamePaths.ps1` знает семь игр против девяти в панели; расхождение молча ломает сцену, если её игра есть только в одном списке | `tools/GamePaths.ps1:8-16`, `tools/UnhobbleX/Games.cs:53-97` |
| W8-14 | средняя | Оверлейный текст лимитируется по символам панели, а loader обрезает по байтам; строки с кириллицей в UTF-8 проходят проверку панели и теряются в loader'е | `tools/UnhobbleX/Overlay.cs:240`, `tools/UnhobbleX/Overlay.cs:200-334` |
| W8-15 | низкая | `CpuSampler` считает загрузку по системе в целом, поэтому цифры панели включают фоновые процессы стенда | `tools/UnhobbleX/Cores.cs:69-95` |
| W8-16 | средняя | `PhysicalCores` становится нулём при частичной топологии, а `DefaultThreads` при нуле не различает «неизвестно» и «одно ядро» | `tools/UnhobbleX/Cores.cs:51`, `tools/UnhobbleX/Cores.cs:15-18` |
| W8-17 | низкая | Компактный и портретный режимы пересобирают монитор долями свободной высоты, поэтому набор подписей зависит от размера окна и мешает сравнению снимков | `tools/UnhobbleX/UnhobbleX.cs:2101-2107` |
| W8-18 | средняя | `ThreadLimit` ограничен тридцатью двумя и логическими процессорами панели, но не `max_threads` loader'а: предельное значение может быть тихо снижено на другой стороне | `tools/UnhobbleX/UnhobbleX.cs:2530` |
| W8-19 | низкая | `PollRun` даёт на «дренаж» вывода ровно одну секунду; медленный диск стенка может обрезать последние строки журнала | `tools/UnhobbleX/Scenes.cs:811-815` |
| W8-20 | средняя | Формат `profile.dat` Mafia II разобран в двух местах (панель и `tools/SceneDisplay.ps1`); изменение игры требует правки обоих | `tools/UnhobbleX/Mafia2Profile.cs:8-14` |

Отдельная методическая находка: панель почти не валидирует то, что читает из блока, кроме магии и версии
(`tools/UnhobbleX/UnhobbleX.cs:296`). Все остальные поля трактуются как достоверные, и loader обязуется их
инициализировать. Это согласуется с W2 («версионное сопряжение»), но означает, что добавление поля в блок без
 bumps `Version` даст чтение мусора как валидных чисел.

## 23. Интерфейсы волны и границы

| Интерфейс | Стороны | Контракт | Якорь |
| --- | --- | --- | --- |
| Общий блок | панель ↔ loader | `PhysXParCtl_<pid>`, магия PXPC, версия 4, 32 768 байт | `tools/UnhobbleX/UnhobbleX.cs:290-315`, `loader/par_ctl.h:125` |
| Файл настроек игры | панель ↔ loader | `physx_par.txt` — потоки и флаг статистики | `tools/UnhobbleX/UnhobbleX.cs:2551-2567` |
| Файл оверлея | панель ↔ loader | `par_overlay.txt`, лимиты 2000 и 500 | `tools/UnhobbleX/Overlay.cs:200-334` |
| Файл шорткатов | панель ↔ loader и мини-игра | `shortcuts.txt`, копия `unhobblex_shortcuts.txt` в папке игры | `tools/UnhobbleX/Shortcuts.cs:14-38`, `loader/par_shortcuts.h` |
| Команда запуска сцены | панель ↔ PowerShell | флаги `-Game`, `-SceneId`, `-ControlPanelPid`, `-HookMode`, `-CleanupReceipt` | `tools/UnhobbleX/Scenes.cs:215-241` |
| Каталог сцен | панель ↔ репозиторий | `SceneCatalog.json`, `Take.*.json` | `tools/UnhobbleX/Scenes.cs:35-97`, `tools/UnhobbleX/DataFolder.cs:73-106` |
| Запись результата | панель ↔ диск | `run.json`, `frames.csv`, `capture.json`, `cleanup.txt` | `tools/UnhobbleX/Benchmarks.cs:947-952` |
| Видео | панель ↔ ffmpeg | `ddagrab`, loopback, тег `WALLCLOCK_START` | `tools/UnhobbleX/BenchmarkVideo.cs:13-146` |
| Мини-игра | панель ↔ Jolt-процесс | `--parent-window`, класс `UnhobbleXPlayground`, свойство готовности, `WM_APP` плюс 32 | `tools/UnhobbleX/MiniGame.cs:16-35`, `tools/UnhobbleX/MiniGame.cs:73-291` |
| Профиль Mafia II | панель ↔ игра | `profile.dat`, битовое поле со стартом в 640 | `tools/UnhobbleX/Mafia2Profile.cs:8-41` |

Границы привилегий по итогам волны: панель пишет в свою папку, в `UnhobbleX-data` и в папки игр (без повышения —
если права позволяют), исполняет PowerShell либо из репозитория, либо из админской копии в `%ProgramData%`, и
читает реестр `HKCU`, `HKLM\...\Valve\Steam`, `...\Uninstall\...`, `...\services\nvlddmkm`. Никаких правок реестра
в волне не найдено — установка игр остаётся чисто файловой, что совпадает с выводом W1.

Что волна даёт этапу D: D1 — раздел 21 с восемью точками; D2 — `tools/UnhobbleX/Scenes.cs:181` подтверждает, что
панель резолвит PowerShell полным путём, то есть правка нужна только для ручных вызовов и для перехода на `pwsh`;
D4 — панель оверлей на гибридной выдаче не настраивает вовсе, она только пишет позицию и текст, значит правка
остаётся на стороне `loader/par_overlay_dxgi.c`; D5 — раздел 17 (`ffmpeg` на стенде есть, но панель не показывает
найденный путь) и W8-13, W8-15 про отсутствующий Steam и системную загрузку в цифрах.
